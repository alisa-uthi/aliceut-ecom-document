# Auth & JWT Design

**Status:** Complete  
**Source of truth:** [BRD v1.4](../phase-1/requirements/BRD.md), [api-design](../phase-1/technical-design/api-design.md)

---

## Summary

- [1. JWT payload structure](#jwt-payload-structure)
- [2. Seller portal auth constraints](#seller-portal-auth-constraints)
- [3. Admin portal auth constraints](#admin-portal-auth-constraints)
- [4. Auth guards](#auth-guards)
- [5. Rate limiting](#rate-limiting)
- [6. Security headers](#security-headers)
- [7. Password hashing](#password-hashing)
- [8. Email verification token design](#email-verification-token-design)
- [9. Password reset token design](#password-reset-token-design)
- [10. Token revocation — immediate status enforcement](#token-revocation)
- [11. Design Decisions](#design-decisions)

<a id="jwt-payload-structure"></a>
## 1. JWT payload structure

### 1.1 Access token (short-lived)

```json
{
  "sub": "01930abc-...",
  "roles": ["BUYER"],
  "email_verified": true,
  "account_type": "B2C",
  "seller_kyc_status": "APPROVED",
  "seller_suspension_status": "ACTIVE",
  "iat": 1724000000,
  "exp": 1724000900
}
```

| Claim | Type | Notes |
|-------|------|-------|
| `sub` | `string` (UUIDv7) | `identity.user.id` — never exposes email or PII |
| `roles` | `string[]` | Always an array. Values: `BUYER`, `SELLER`, `ADMIN`. A user may hold `BUYER` + `SELLER` simultaneously; `ADMIN` is never co-held with others. |
| `email_verified` | `boolean` | `true` after email verification or OAuth login (OAuth = pre-verified). |
| `account_type` | `"B2C" \| "B2B" \| null` | Buyer account classification. `null` when user is not a buyer. |
| `seller_kyc_status` | `"PENDING_KYC" \| "APPROVED" \| "REJECTED" \| null` | `null` when user is not a seller. Immutable after a final KYC decision. |
| `seller_suspension_status` | `"ACTIVE" \| "SUSPENDED" \| null` | `null` when user is not a seller. Independent of `seller_kyc_status`. Both claims embedded so guards avoid a DB lookup per request. |
| `iat` | `number` | Issued at (Unix seconds). |
| `exp` | `number` | Access token TTL: **15 minutes** from issue. |

**Signing:** `HS256` using `JWT_SECRET` env var (min 32 bytes, generated per environment). Tokens carry `iss` (`JWT_ISSUER`, default `aliceut-ecom-api`) and `aud` (`JWT_AUDIENCE`, default `aliceut-ecom`); the guard requires both, tolerates 5 s of clock skew on `exp`, and rejects an `iat` more than 5 s in the future. `JWT_ALGORITHM=HS256` is the V1 default; RS256 requires key rotation infrastructure deferred to V2.

### 1.2 Refresh token (long-lived)

The refresh token is an **opaque** random string (32 bytes, `crypto.randomBytes(32).toString('hex')`). It is never a JWT. Only its `SHA-256` hash is stored in `identity.refresh_session.token_hash`.

| Property | Value |
|----------|-------|
| TTL | **7 days** from issue |
| Storage | `identity.refresh_session` (hashed) |
| Rotation | Every `/auth/refresh` call issues a new pair and revokes the old session atomically: `revoked_at = now()`, `replaced_by_id = <new session id>` |
| Revocation on password reset | Every session for the user is soft-revoked (`revoked_at = now()`) |
| Revocation on password change | Every session except the current one is soft-revoked |
| Row retention | Rows are **never deleted** on rotation, logout, or revocation — retention is what makes reuse detection possible (§1.4) |
| Expired row cleanup | Scheduled job in the `workers` service — see [cleanup-refresh-sessions](../phase-1/technical-design/cleanup-jobs.md#cleanup-refresh-sessions). It deletes only rows whose `revoked_at` is older than the refresh TTL plus `REFRESH_SESSION_CLEANUP_BUFFER_DAYS` (default 7) |

### 1.3 Token storage (client side)
- `accessToken`: in-memory (JavaScript variable, not localStorage). Reduces XSS token theft surface.
- `refreshToken`: `HttpOnly; Secure; SameSite=Strict` cookie OR `localStorage` with content-security-policy mitigation — **[DESIGN DECISION]** using `HttpOnly` cookie for refresh token. Cookie path `/api/v1/auth` to minimize CSRF surface — the auth routes and nothing else. The path carries the global prefix and the version segment because there is no unversioned alias: a cookie scoped to `/auth` would never be sent to `POST /api/v1/auth/refresh`, and rotation would fail on the first attempt in every environment.

### 1.4 Reuse detection

Because revoked sessions are retained, a stolen refresh token is detectable. `POST /auth/refresh` looks the presented token's hash up in `identity.refresh_session`:

| Row state | Outcome |
|-----------|---------|
| Not found | `401` — unknown token. |
| `revoked_at IS NULL` and not expired | Normal rotation: revoke this row, issue and link a new one. |
| `revoked_at IS NOT NULL` | **Reuse — treated as token theft.** |

On reuse the server:

1. Soft-revokes every session in that user's family (`UPDATE identity.refresh_session SET revoked_at = now() WHERE user_id = $1 AND revoked_at IS NULL`) — the `replaced_by_id` chain keeps the family walkable for investigation.
2. Bumps `auth:revoke_before:{userId}` in Redis (§10) so the access tokens already issued to both the legitimate user and the attacker stop passing `JwtAuthGuard` on their next request.
3. Returns `401`. Both parties are forced to re-login; only the one holding the password gets back in.

Reuse of an *expired* revoked session is handled the same way — expiry does not make a replayed token benign.

---

<a id="seller-portal-auth-constraints"></a>
## 2. Seller portal auth constraints

The seller portal uses **email/password only**. No OAuth. Reasons:
- KYC process requires a verified local identity with a set password.
- OAuth-only accounts must call `POST /auth/set-password` before applying as a seller (enforced in the `POST /seller/register` guard).

---

<a id="admin-portal-auth-constraints"></a>
## 3. Admin portal auth constraints

- Email/password only. No registration endpoint.
- Admin accounts are **seeded in the database** (`npm run seed:dev`); no self-service sign-up.
- Admin session TTL: same 15-min access / 7-day refresh, but `roles: ["ADMIN"]` is never mixed with BUYER or SELLER.
- No **admin** password reset UI in V1; an admin password change is a direct DB update. Buyer and seller self-service reset is unaffected — it exists (US-B-13, US-S-12) and its token design is [§9](#password-reset-token-design).

---

<a id="auth-guards"></a>
## 4. Auth guards

### 4.1 Guard definitions

| Guard name | Implementation | Check |
|------------|---------------|-------|
| `JwtAuthGuard` | NestJS `AuthGuard('jwt')` + Redis revocation check | Validates signature + expiry of Bearer token; then checks `auth:revoke_before:{sub}` in Redis — rejects if `iat < revokeTimestamp` |
| `RolesGuard` | Custom decorator + guard | Checks `decodedToken.roles` contains required role(s) |
| `EmailVerifiedGuard` | Custom guard | Checks `decodedToken.email_verified === true` |
| `SellerApprovedGuard` | Custom guard | Checks `decodedToken.seller_kyc_status === 'APPROVED'` |
| `SellerNotSuspendedGuard` | Custom guard | Checks `decodedToken.seller_suspension_status !== 'SUSPENDED'` |

Every guard above except `JwtAuthGuard` is a pure synchronous check on the decoded JWT payload — the claims it reads are already in the access token (§1.1), so no guard queries Postgres or fetches a profile. `JwtAuthGuard` is the one exception, and its extra read is a single Redis `GET` (§10).

Guards are applied via decorators:
```typescript
@UseGuards(JwtAuthGuard, RolesGuard, EmailVerifiedGuard)
@Roles('BUYER')
```

### 4.2 Guard evaluation matrix

Maintained alongside each phase's API spec, since it references phase-specific endpoints. For Phase 1: [api-design.md § 1.1](../phase-1/technical-design/api-design.md#11-guard-application-matrix).

---

<a id="rate-limiting"></a>
## 5. Rate limiting

NestJS `@nestjs/throttler` with per-endpoint overrides.

| Endpoint | Limit | Window |
|----------|-------|--------|
| `POST /auth/register` | 5 requests | 15 minutes per IP |
| `POST /auth/login` | 10 requests | 15 minutes per IP, **and** 10 per 15 minutes per account (`sha256(lower(trim(email)))`), **and** a global ceiling (`AUTH_LOGIN_GLOBAL_PER_MINUTE`, default 600) |
| `POST /auth/forgot-password` | 3 requests | 1 hour per email (extracted from body) |
| `POST /auth/resend-verification` | 3 requests | 1 hour per authenticated user |
| `POST /auth/reset-password` | 5 requests | 1 hour per token |
| `GET /auth/google`, `GET /auth/facebook` | 20 requests | 1 minute per IP |
| Default API | 100 requests | 1 minute per IP |

Rate limit headers returned: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After` (on 429).

**Client address.** "Per IP" is `request.ip`. The API trusts no proxy by default (`X-Forwarded-For` is ignored); `TRUST_PROXY` (a hop count 1-10, or a list of proxy IPs/CIDRs, never `true`) states how many proxies sit in front. IPv6 is counted on the `/64`. If the counter store (Redis) cannot be read, the limiter fails closed (`503`).

---

<a id="security-headers"></a>
## 6. Security headers

Applied globally via `helmet()` in NestJS bootstrap. Every `/auth` response additionally carries `Cache-Control: no-store`, because it carries a token or a `Set-Cookie`:

| Header | Value |
|--------|-------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self'` |
| `Referrer-Policy` | `no-referrer` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `X-XSS-Protection` | `1; mode=block` (legacy browsers) |

CORS: origin restricted to `BUYER_APP_URL`, `SELLER_APP_URL`, `ADMIN_APP_URL` env vars. `credentials: true` to support cookie-based refresh token.

---

<a id="password-hashing"></a>
## 7. Password hashing

- Algorithm: **argon2id** (`@node-rs/argon2` or `argon2` npm package)
- Parameters: `memoryCost: 65536` (64 MiB), `timeCost: 3`, `parallelism: 4`
- Concurrency: at most `AUTH_HASH_CONCURRENCY` (default 2) hashes or verifications run at once, behind a bounded wait queue (`AUTH_HASH_QUEUE_LIMIT`, default 32); beyond it `503` with `Retry-After`. Peak hashing memory is `AUTH_HASH_CONCURRENCY` x 64 MiB, and the libuv pool is raised (`UV_THREADPOOL_SIZE=16`) so hashing cannot starve the process's other pool users.
- Hash stored in `identity.user.password_hash`; raw password never logged or persisted
- OAuth-only accounts: `password_hash` is `NULL`; login via local password returns 401 with message "Invalid Credentials."

---

<a id="email-verification-token-design"></a>
## 8. Email verification token design

- Token: `crypto.randomBytes(32).toString('hex')` — 64-hex-char string
- Storage: hashed in a dedicated `identity.email_verification_token` table (or as a column on `identity.user`)
- TTL: **24 hours**, single-use
- On verify: set `user.email_verified = true`, delete token row
- On resend: invalidate previous token (delete row), generate new token

**[DESIGN DECISION]** Token stored separately from the user row to avoid locking the user row during verification. A table `identity.email_verification_token (user_id, token_hash, expires_at)` with a unique index on `user_id` (one active token per user).

---

<a id="password-reset-token-design"></a>
## 9. Password reset token design

- Token: `crypto.randomBytes(32).toString('hex')`
- Storage: table `identity.password_reset_token (user_id, token_hash, expires_at, used_at)`
- TTL: **60 minutes**, single-use
- On use: consume the token with `DELETE ... RETURNING` (`used_at` stays unused), update `user.password_hash`, delete the user's other reset tokens, soft-revoke every refresh session for the user (§1.2) and bump `auth:revoke_before`, in one transaction under the per-user lock (the bump follows the commit)
- One active token per user and portal; a token is valid only at the portal that minted it, and a wrong-portal use is the same generic 400 as an unknown token
- Token inclusion in email: `${BASE_URL}/reset-password?token=<raw_token>`

---


<a id="token-revocation"></a>
## 10. Token revocation — immediate status enforcement

Redis per-user revocation timestamp ensures `seller_kyc_status` and `seller_suspension_status` changes take effect on the next API request, without waiting for the 15-min access token to expire.

### 10.1 Mechanism

**Redis key:** `auth:revoke_before:{userId}` → Unix timestamp in seconds  
**TTL:** 960 s (access token max lifetime 900 s + 60 s clock-skew buffer)

**On status change** — write the revocation timestamp:
```typescript
// Called by SellerService.updateKycStatus() and updateSuspensionStatus()
await redis.set(
  `auth:revoke_before:${userId}`,
  Math.floor(Date.now() / 1000),
  'EX',
  960,
);
```

**JwtAuthGuard extended check** — runs after signature, expiry, issuer and audience validation:
```typescript
const revokeTs = await redis.get(`auth:revoke_before:${payload.sub}`);
if (revokeTs && payload.iat <= Number(revokeTs)) {
  throw new UnauthorizedException('Invalid or expired token.');
}
```

**Why `<=`, and how a legitimate token issued after a bump still passes.** `iat` and the revocation timestamp both have one-second resolution. With `iat < revokeTs` a token issued in the *same second* as the bump would pass: a thief who rotated a refresh token and received an access token in that second keeps a working token for up to 15 minutes. So the check is `<=`: a token minted at or before the bump is revoked.

The cost is that a token legitimately issued in that same second would be rejected too, for example the re-login that follows a reuse detection, or a `/auth/refresh` that races a `logout-all`. The signer therefore stamps `iat = max(now, revokeTs + 1)` whenever the user has a bump key (it reads the key at issue time, before any database write). The stamp is at most one second ahead of the clock, inside the guard's 5 s future tolerance, and strictly greater than every timestamp the bump could have produced, so every token issued after the bump passes and every token issued before it is revoked. When the key has expired (960 s) or never existed, `iat` is the wall clock. Millisecond precision was rejected: a numeric-date claim is whole seconds by RFC 7519, and a private `iat_ms` claim would need a second comparison in every guard in every app.

**Failure policy.** If Redis cannot be read the guard answers `503` (fail closed) rather than letting a possibly revoked token through, and the signer refuses to issue (`503`) rather than stamp an `iat` it cannot check. Every defect of a presented access token (bad signature, expired, wrong issuer or audience, revoked) is the same `401` with the message `Invalid or expired token.`; the reason is not the client's business. A corrupt value in the key is read as "revoke everything".

**On next `/auth/refresh`** — server re-reads `seller_kyc_status` and `seller_suspension_status` from DB and embeds fresh values in the new access token. New token's `iat > revokeTimestamp`, so it passes the check.

### 10.2 Revocation triggers

| Event | Redis write | Notes |
|-------|-------------|-------|
| Admin suspends seller | Yes | Blocks seller routes immediately |
| Admin lifts suspension | Yes | Forces token refresh so fresh `ACTIVE` claim is embedded |
| KYC approved | Yes | Token refresh embeds `APPROVED` claim immediately |
| KYC rejected | Yes | Blocks seller routes immediately |
| Admin force-logout user | Yes | Paired with soft-revoking every refresh session for the user |
| `POST /auth/logout-all` | Yes | After every session of the caller is soft-revoked; access tokens already issued, the caller's own included, stop passing at once |
| Refresh-token reuse (§1.4) | Yes | After the family is soft-revoked |
| `POST /auth/logout` | **No** | One device signing out must not invalidate the access tokens of the user's other devices; its own access token lapses within 15 minutes |

**Write reliability.** The bump follows the Postgres revocation, which is the source of truth. It is retried 3 times with a short backoff; if every attempt fails the response already decided is still returned, the failure is counted on `aliceut_auth_revocation_bump_failures_total` and logged by user id (no tokens), and the access tokens in flight live out their remaining lifetime (at most 15 minutes). A durable marker, a table row the guard falls back to when Redis loses the key or the write failed, is a recorded follow-up; until then a Redis outage during a bump is a bounded gap, not a silent one.

### 10.3 Performance

Redis `GET` on every authenticated request. Key is absent for the vast majority of requests (happy path = cache miss, no revocation). Redis round-trip ~0.1–0.5 ms within same datacenter. Key auto-expires — no manual cleanup required.

### 10.4 Refresh flow interaction

The Angular `auth` interceptor already handles 401 → `POST /auth/refresh` → retry. When a revoked token returns 401:
1. Interceptor calls `/auth/refresh` with the `HttpOnly` refresh token cookie.
2. Server re-reads user record from DB and builds a new access token with current `seller_kyc_status` / `seller_suspension_status`.
3. New `iat` > Redis revoke timestamp → passes future checks.
4. If the seller is now suspended/rejected, the new access token embeds the new status → `SellerApprovedGuard` / `SellerNotSuspendedGuard` rejects on the retry, returning 403.

---

<a id="design-decisions"></a>
## 11. [DESIGN DECISIONS]

- **[DESIGN DECISION]** `seller_kyc_status` and `seller_suspension_status` are both embedded in the JWT as independent claims, replacing the previous single `seller_status` field. This allows guards to check each independently (e.g. a seller can be KYC-approved but suspended, or KYC-rejected regardless of suspension). Status changes take effect immediately via Redis per-user revocation — see [§10](#token-revocation).
- **[DESIGN DECISION]** Refresh token stored as `HttpOnly` cookie on path `/api/v1/auth` — the whole auth namespace, so logout and rotation both receive it, and still narrower than `/`. The Angular `auth` interceptor handles 401 → refresh → retry automatically.
- **[DESIGN DECISION]** Session rows are soft-revoked (`revoked_at`, `replaced_by_id`) and retained, never deleted on rotation or logout. A deleted row is indistinguishable from a token that never existed, which makes theft undetectable; a retained revoked row makes replay unambiguous. Cost: the table grows until the cleanup job prunes rows past the refresh TTL plus buffer.
- **[DESIGN DECISION]** Reuse detection: presenting a refresh token whose session is already revoked is treated as theft — the whole family is revoked, `auth:revoke_before:{userId}` is bumped, and both parties must re-login (§1.4). Tradeoff: aggressive but safe.
- **[DESIGN DECISION]** Token revocation uses a per-user Redis timestamp (`auth:revoke_before:{userId}`) rather than a per-token JTI blocklist. Rationale: status changes (KYC, suspension) affect the user, not a specific token — invalidating all in-flight tokens for that user is the correct semantic. JTI blocklist would require storing one key per issued token; user-timestamp requires one key per revocation event. Redis key TTL matches the access token TTL (≤ 15 min), so no unbounded growth.
