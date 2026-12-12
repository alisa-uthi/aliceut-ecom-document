# Auth API — Identity & Auth

**Status:** Complete  
**Module:** `Identity` / `Auth`  
**Parent:** [API Design Index](../api-design.md)  
**Source of truth:** [BRD v1.4](../../requirements/BRD.md), [auth-jwt-design](../../../conventions/auth-jwt-design.md), [ERD](../data-model-erd.md)  
**Conventions:** [api-conventions.md](../../../conventions/api-conventions.md) — `operationId` naming (`<Module>_<verb><Resource>`), response envelope, cursor pagination, error shape, money-as-string. Correlation-ID propagation, the error envelope and rate-limit headers apply to every endpoint in this document and are stated once in [api-design.md § 1 Conventions](../api-design.md#conventions).

> **Log masking.** Passwords, tokens, cookies and authorization headers are masked out of every log line by the sanitizer's `DEFAULT_SENSITIVE_KEYS` ([observability.md](../../../conventions/observability.md#nestjs-logger)).

---

## Summary

- [Portal scoping](#portal-scoping)
- [Endpoint Index](#endpoint-index)
- [DB Mapping](#db-mapping)
- [Endpoints](#endpoints)

<a id="portal-scoping"></a>
## Portal scoping

AliceUT serves three portals from one identity store: buyer (`/login`), seller (`/seller/login`) and admin (`/admin/login`). Separation is enforced **server-side**, not by the UI hiding a button.

Every credential-bearing request carries a `portal` field — `"BUYER" | "SELLER" | "ADMIN"` — in its body. One endpoint per operation, one discriminator, rather than three parallel paths: the role check and the token scope are then identical wherever the operation is invoked from, and a new portal cannot silently inherit an unguarded route.

| Portal | Accepted when the account holds | Auth methods |
|--------|--------------------------------|--------------|
| `BUYER` | `BUYER` | Email/password, Google, Facebook |
| `SELLER` | `SELLER` | Email/password only |
| `ADMIN` | `ADMIN` | Email/password only |

Rules, applied to `POST /auth/login`, `POST /auth/forgot-password` and `POST /auth/reset-password` alike:

- A credential valid for the account but presented at a portal whose role the account does not hold is **`403`**, not `401`. The distinction matters: `401` invites a password retry, while the password was correct and retrying cannot help. Message: "This account cannot sign in from this portal."
- An account holding both `BUYER` and `SELLER` signs in at either portal; the issued token carries both roles, and `portal` does not narrow the `roles` claim. `ADMIN` is never co-held, so an admin account is reachable from `/admin/login` only (US-A-00b).
- OAuth is buyer-only. `GET /auth/google` and `GET /auth/facebook` have no `portal` parameter and always redirect to the buyer app ([diagram 06](../../diagrams/06-auth-portals.md), [auth-jwt-design § 2](../../../conventions/auth-jwt-design.md#seller-portal-auth-constraints)).
- Password-reset tokens are scoped to the portal that issued them and are **not cross-usable**: a token minted at `/seller/forgot-password` opens `/seller/reset-password` and is rejected at `/reset-password`, and the reverse (US-S-12).

---

<a id="endpoint-index"></a>
## Endpoint Index

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | [`/auth/register`](#registration) | PUBLIC | Register new buyer account and open a session |
| `POST` | [`/auth/login`](#login-local) | PUBLIC | Portal-scoped login with email + password |
| `POST` | [`/auth/refresh`](#refresh-token) | PUBLIC | Rotate refresh token pair |
| `POST` | [`/auth/logout`](#logout) | PUBLIC (refresh cookie) | Revoke current session; authenticated by the refresh-token cookie, so it works with an expired access token |
| `POST` | [`/auth/logout-all`](#logout-all-sessions) | JWT | Revoke all sessions |
| `POST` | [`/auth/verify-email`](#email-verification) | PUBLIC | Consume email verification token |
| `POST` | [`/auth/resend-verification`](#resend-verification-email) | JWT | Re-send verification email |
| `POST` | [`/auth/forgot-password`](#forgot-password) | PUBLIC | Request portal-scoped password reset link |
| `POST` | [`/auth/reset-password`](#reset-password) | PUBLIC | Consume reset token + set new password |
| `PATCH` | [`/auth/change-password`](#change-password-authenticated) | JWT | Change password while authenticated |
| `GET` | [`/auth/google`](#oauth--google-buyer-only) | PUBLIC | Initiate Google OAuth |
| `GET` | [`/auth/google/callback`](#oauth--google-buyer-only) | PUBLIC | Google OAuth callback — redirects with a one-time code |
| `GET` | [`/auth/facebook`](#oauth--facebook-buyer-only) | PUBLIC | Initiate Facebook OAuth |
| `GET` | [`/auth/facebook/callback`](#oauth--facebook-buyer-only) | PUBLIC | Facebook OAuth callback — redirects with a one-time code |
| `POST` | [`/auth/oauth/exchange`](#exchange-oauth-authorization-code) | PUBLIC | Exchange the one-time OAuth code for a session |
| `POST` | [`/auth/set-password`](#set-local-password-oauth-only-account) | JWT | Link local password to OAuth-only account |

### Rate limits

The per-endpoint limits and their throttle keys are defined once in [auth-jwt-design § 5](../../../conventions/auth-jwt-design.md#rate-limiting), and each throttled endpoint restates its own on its `Rate limit:` line below. Unthrottled `/auth` routes fall to the 100-request-per-minute-per-IP default. Throttled endpoints return `X-RateLimit-Limit`, `X-RateLimit-Remaining` and, on `429`, `Retry-After`.

### Client address, proxies and the login limits

Every per-IP limit keys on `request.ip`. That is the socket peer unless the API is told which proxies to trust, so the deployment sets **`TRUST_PROXY`**: unset or `0` trusts no proxy and `X-Forwarded-For` is **ignored** (a client cannot choose its own address); a positive integer is the number of trusted proxy hops in front of the API (`1` for one load balancer, `2` for a CDN plus a balancer); a comma-separated list of proxy IPs or CIDR ranges trusts only those. `true` is refused at boot, because it trusts the whole header. IPv6 clients are counted on their `/64` prefix, so one subscriber cannot rotate through 2^64 addresses.

`POST /auth/login` has three independent counters, all answering the same generic `429` with `Retry-After`, and all failing **closed** (`503`) if Redis cannot be read:

1. per IP: 10 per 15 minutes (a guard, before the body is read);
2. per account: 10 per 15 minutes, keyed on `sha256(lower(trim(email)))` so no address is stored in Redis, and applied whether or not the account exists (checked in the handler after body validation and before any password hashing);
3. global: `AUTH_LOGIN_GLOBAL_PER_MINUTE` (default 600), a coarse flood ceiling across every IP and account.

The per-account counter is **not** an account lockout (it expires with its window and is the same size as the IP budget), but a caller who knows an email can spend that account's budget for the window. That is the accepted cost of throttling credential stuffing spread across many IPs.

Password hashing is bounded: at most `AUTH_HASH_CONCURRENCY` (default 2) argon2id operations run at once, up to `AUTH_HASH_QUEUE_LIMIT` (default 32) callers wait, and beyond that the answer is `503` with `Retry-After`. Peak hashing memory is `AUTH_HASH_CONCURRENCY` x 64 MiB.

The routes that authenticate with the refresh cookie (`/auth/refresh`, `/auth/logout`) additionally refuse, with `403`, a request whose `Origin` header is present and not in `ALLOWED_ORIGINS`; an absent `Origin` is allowed (non-browser clients). All `/auth` responses carry `Cache-Control: no-store`.

### The four session routes are not data-wrapped

`POST /auth/register`, `POST /auth/login`, `POST /auth/refresh` and `POST /auth/oauth/exchange` return `{accessToken, user}` at the **top level**, not inside the `data` envelope that [api-conventions.md](../../../conventions/api-conventions.md) applies everywhere else. This is a deliberate, recorded exception: it is the shape the API has always served and the shape every client reads, and it is what the OpenAPI spec declares as `AuthSessionDto`. Nothing else in this document is exempt — `PATCH /auth/change-password` is data-wrapped like any other route.

Registration also returns no `message` field. "Verification email sent" is implied by the 201 and is not carried in the body.

---

<a id="db-mapping"></a>
## DB Mapping

| Endpoint | Primary DB | Tables / Notes |
|----------|-----------|----------------|
| `POST /auth/register` | Postgres | `identity.user`, `identity.email_verification_token`, `identity.refresh_session` (insert) + `platform.outbox_event` (verification email event) |
| `POST /auth/login` | Postgres | `identity.user` (read), `identity.refresh_session` (insert) |
| `POST /auth/refresh` | Postgres | `identity.refresh_session` (rotate: soft-revoke old, link new) |
| `POST /auth/logout` | Postgres | `identity.refresh_session` (soft-revoke one) |
| `POST /auth/logout-all` | Postgres | `identity.refresh_session` (soft-revoke all for user) |
| `POST /auth/verify-email` | Postgres | `identity.email_verification_token` (consume), `identity.user` (set `email_verified`) |
| `POST /auth/resend-verification` | Postgres | `identity.email_verification_token` (upsert) + `platform.outbox_event` |
| `POST /auth/forgot-password` | Postgres | `identity.password_reset_token` (insert, portal-scoped) + `platform.outbox_event` |
| `POST /auth/reset-password` | Postgres | `identity.password_reset_token` (consume), `identity.user` (hash), `identity.refresh_session` (soft-revoke all) + `platform.outbox_event` |
| `PATCH /auth/change-password` | Postgres | `identity.user` (hash), `identity.refresh_session` (soft-revoke others) + `platform.outbox_event` |
| `GET /auth/google`, `GET /auth/google/callback` | Postgres + **Redis** | `identity.user` (upsert), `identity.oauth_identity` (upsert); callback writes the one-time authorization code to Redis |
| `GET /auth/facebook`, `GET /auth/facebook/callback` | Postgres + **Redis** | `identity.user` (upsert), `identity.oauth_identity` (upsert); callback writes the one-time authorization code to Redis |
| `POST /auth/oauth/exchange` | Redis + Postgres | Consumes the one-time code from Redis; `identity.refresh_session` (insert) |
| `POST /auth/set-password` | Postgres | `identity.user` (`password_hash`) |

> **Guard-layer Redis access:** All JWT-guarded endpoints (marked `JWT` in the Endpoint Index) execute a Redis `GET auth:revoke_before:{userId}` inside `JwtAuthGuard` before the handler runs — not reflected in the Primary DB column above. See [auth-jwt-design § 10](../../../conventions/auth-jwt-design.md#token-revocation).

> **Session rows are retained.** No path in this document deletes an `identity.refresh_session` row. Rotation, logout, password reset and password change all set `revoked_at`; rotation additionally sets `replaced_by_id` on the row it supersedes, so the family stays walkable. Retention is what makes reuse detection possible ([auth-jwt-design § 1.2](../../../conventions/auth-jwt-design.md#jwt-payload-structure)). Rows are pruned only by the scheduled cleanup job in the `workers` service, and only once `revoked_at` is older than the refresh TTL plus a configurable buffer.

> **Outbox rows.** Every `INSERT platform.outbox_event` below is written inside the same Postgres transaction as the domain change and populates all required columns: `aggregate_type`, `aggregate_id`, `topic`, `key` (= `aggregate_id`), `event_type`, `event_version`, `payload`, `correlation_id`, `occurred_at`, `created_at`, `updated_at`, `publication_status='PENDING'`. The sequences abbreviate the argument list to `topic` and `payload` for legibility; the full column set is never optional.

---

<a id="endpoints"></a>
## Endpoints

### Registration

```
POST /auth/register
Tag: Auth
Auth: PUBLIC
Rate limit: 5 attempts per IP per 15 min
```
**Request body**
```json
{
  "email": "string (email)",
  "password": "string (min 8)",
  "fullName": "string",
  "accountType": "B2C | B2B"
}
```
**Response 201**
```json
{
  "accessToken": "string (JWT, 15 min)",
  "user": {
    "id": "uuid",
    "email": "string",
    "fullName": "string",
    "roles": ["BUYER"],
    "emailVerified": false,
    "accountType": "B2C | B2B"
  }
}
```
**Cookie set:** `Set-Cookie: refreshToken=<opaque>; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=604800`

Registration **opens a session** — US-B-01 requires the account to be created *and* logged in. The account is unverified: it may browse and hold a cart, and `POST /orders` rejects it until `email_verified` is `true` (the `EmailVerifiedGuard` row in the [guard matrix](../api-design.md#11-guard-application-matrix)). Issuing the session at registration is what makes the resend-verification endpoint reachable, since that route is `JWT`-guarded.

**Errors:** 400 validation, 409 Conflict "Email already registered"

**Field rules** (US-B-01). `password`: 8 to 128 characters with at least one letter and one number (the 128 cap bounds the argon2 input). `email`: trimmed, at most 254 characters, stored lower-case. `fullName`: trimmed, 1 to 100 characters, no control characters. `accountType`: `B2C` or `B2B`. Unknown properties are a 400 (the global pipe whitelists), so a `roles` field cannot be smuggled in. `preferred_currency` is left `NULL` ("Auto", [ADR-0011](../../../decisions/0011-null-preferred-currency-resolves-from-accept-language.md)): registration takes no currency or locale, and the display currency resolves from `Accept-Language` at read time.

**Unverified accounts are replaceable (pre-hijack defence).** The spec said a taken email is always a 409. That lets an attacker register a victim's address first with a password the attacker chose, wait for the victim to verify or sign in with Google, and keep the password. So a registration for an address whose account is **unverified, active, buyer-only, password-holding and not OAuth-linked** *replaces* it in one transaction (under a per-email then per-user advisory lock): new password hash, name and account type; the old verification token and any password-reset tokens deleted; every old session revoked; `auth:revoke_before` bumped so the first registrant's access token dies; a new token, session and `auth.email_verification_requested` event written. The account id is kept. A **verified**, OAuth-linked, suspended, seller or dual-role account still answers `409 "Email already registered"`, as does the loser of a race (the unique index on `LOWER(email)` decides).

**Account enumeration, timing and limits.** The 409 is the spec'd behaviour and an accepted enumeration surface. It is bounded by 5 per IP per 15 minutes, **3 per address per hour** (`rl:auth-register:email:{sha256(lower(email))}`, so an attacker cannot churn one victim's address) and a coarse global ceiling (`AUTH_REGISTER_GLOBAL_PER_MINUTE`, default 120). The password is hashed **before** the lookup, so the 409 path costs the same argon2 time as a success. Registration hashing has its own lane (`AUTH_REGISTER_HASH_CONCURRENCY`, default 1, queue `AUTH_REGISTER_HASH_QUEUE_LIMIT`, default 8; beyond it `503` with `Retry-After`), so a register flood cannot starve login verification.

**Residual risk (documented, not closed).** The verification email text is identical whether the account is new or replaced, so a victim who receives a link for an address they never registered cannot tell it from a normal one. A copy-neutral email ("someone used this address; if it was not you, ignore this") is a notification-consumer follow-up. `verify-email` deliberately does **not** revoke the account's other sessions (that would log out legitimate users); the replace path above is what removes a squatter's access.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant KO as Kafka Outbox
    participant KR as Kafka Relay

    C->>A: POST /auth/register {email, password, fullName, accountType}

    A->>A: Rate limit check (5 req / IP / 15 min)
    alt rate limit exceeded
        A-->>C: 429 Too Many Requests
    end

    A->>A: Validate body (email format, password min 8, fullName, accountType enum)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: register(dto)
    IS->>PG: SELECT identity.user WHERE LOWER(email) = LOWER($1)
    alt email already registered
        IS-->>A: ConflictException
        A-->>C: 409 Conflict "Email already registered"
    end

    IS->>IS: argon2id.hash(password)
    IS->>IS: crypto.randomBytes(32) → raw_token — SHA-256(raw_token) → token_hash
    IS->>IS: crypto.randomBytes(32) → refreshToken (opaque) — SHA-256(refreshToken) → session_token_hash
    IS->>IS: Sign JWT accessToken (sub, roles=['BUYER'], email_verified=false, account_type, seller_kyc_status=null, seller_suspension_status=null, exp=NOW()+15min)

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: INSERT identity.user (email, password_hash, full_name, roles=['BUYER'], email_verified=false, account_type, status='ACTIVE')
    IS->>PG: INSERT identity.email_verification_token (user_id, token_hash, expires_at=NOW()+24h)
    IS->>PG: INSERT identity.refresh_session (user_id, token_hash=session_token_hash, expires_at=NOW()+7d, device_metadata)
    IS->>PG: INSERT platform.outbox_event (aggregate_type='identity.user', aggregate_id=user_id, key=user_id, topic='auth.email_verification_requested', event_type='auth.email_verification_requested', event_version=1, correlation_id, occurred_at=NOW(), created_at=NOW(), updated_at=NOW(), payload={user_id, email, full_name, verification_token, expires_at, portal='BUYER'})
    Note over IS,PG: payload carries the raw single-use token — the notification consumer builds the email link from it&#59; the audit consumer masks it before writing MongoDB
    Note over IS,PG: full_name is the value just written to identity.user — ET-18 greets with it and the notification consumer may not read identity.user (kafka-events § 2.22)
    IS->>PG: COMMIT

    IS-->>A: {accessToken, refreshToken, user}
    A-->>C: 201 { accessToken, user } + Set-Cookie: refreshToken (HttpOnly&#59; Secure&#59; SameSite=Strict&#59; Path=/api/v1/auth)

    Note over KO,KR: async — runs after TX commit, outside request cycle
    KR->>PG: Poll platform.outbox_event WHERE publication_status='PENDING'
    KR->>KO: Publish to auth.email_verification_requested topic
    KR->>PG: UPDATE platform.outbox_event SET publication_status='PUBLISHED'
    Note right of KO: notification.email-verification consumer sends ET-18 to user
```

---

### Login (local)

```
POST /auth/login
Tag: Auth
Auth: PUBLIC
Rate limit: 10 attempts per IP per 15 min
```
Rate limiting is the only throttle. There is **no account lockout** in V1 ([auth-jwt-design § 5](../../../conventions/auth-jwt-design.md#rate-limiting)) — a lockout needs a duration, a reset rule and an unlock path, none of which V1 defines, and an unauthenticated lockout is itself a denial-of-service lever against a known email.

**Request body**
```json
{ "email": "string", "password": "string", "portal": "BUYER | SELLER | ADMIN" }
```
`portal` is required and names the portal the credentials were entered at — see [Portal scoping](#portal-scoping). A correct password presented at a portal whose role the account does not hold is `403`, not `401`.
**Response 200**
```json
{
  "accessToken": "string (JWT, 15 min)",
  "user": {
    "id": "uuid",
    "email": "string",
    "fullName": "string",
    "roles": ["BUYER"],
    "emailVerified": true,
    "accountType": "B2C | B2B"
  }
}
```
**Cookie set:** `Set-Cookie: refreshToken=<opaque>; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=604800`  
The refresh token is delivered exclusively as an HttpOnly cookie — it is never present in the JSON response body, and no endpoint ever accepts it in a request body.

**Cookie path is `/api/v1/auth`, not `/api/v1/auth/refresh`.** Logout and change-password both need to identify the caller's session, and a cookie scoped to the refresh path alone is never sent to them — which is what made those two endpoints unimplementable. The path is still narrow enough that the cookie never accompanies a catalog, cart or checkout request, so the CSRF surface stays confined to the five `/auth` routes that read it.

**Errors** (the `error` field is the upper-snake code, [ADR-0030](../../../decisions/0030-error-field-is-an-upper-snake-code.md)):

| Status | `error` | `message` | When |
|--------|---------|-----------|------|
| 400 | `BAD_REQUEST` | `Validation failed` | Body fails validation, including an unknown `portal`. `errors[]` never echoes the submitted password. |
| 401 | `UNAUTHORIZED` | `Invalid credentials` | Unknown email, wrong password, or an OAuth-only account (`password_hash IS NULL`). One body for all three, and the server always runs a full argon2id verification (against a throwaway hash when there is none), so neither the body nor the response time tells them apart. |
| 403 | `ACCOUNT_SUSPENDED` | `Account suspended` | `status` is `SUSPENDED` or `BANNED`, and only after the password verified. |
| 403 | `PORTAL_MISMATCH` | `This account cannot sign in from this portal.` | Password verified, account `ACTIVE`, but it does not hold the portal's role. |
| 429 | `TOO_MANY_REQUESTS` | `Too many requests. Try again later.` | More than 10 attempts per IP in 15 minutes. `Retry-After` is set. |
| 503 | `SERVICE_UNAVAILABLE` | `The service is temporarily unavailable.` | The rate-limit store (Redis) cannot be read. The throttle fails **closed**. |

**Check order is fixed:** password (401), then account status (403), then portal role (403). A caller without the password therefore learns nothing about the account's status or roles.

**Unverified accounts sign in.** `email_verified = false` does not block login: the session is issued with `emailVerified: false` and the `email_verified` claim `false`, which is what lets the client show the verification-pending prompt with its resend action ([US-B-00](../../requirements/user-stories/buyer.md#us-b-00--login-and-session-management)) and makes the JWT-guarded resend route reachable (see [Registration](#registration)). What an unverified account cannot do is enforced by `EmailVerifiedGuard` on the routes that need it, not at login.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres

    C->>A: POST /auth/login {email, password, portal}

    A->>A: Rate limit check (10 req / IP / 15 min)
    alt rate limit exceeded
        A-->>C: 429 Too Many Requests
    end

    A->>A: Validate body (email, password, portal enum required)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: login(email, password, portal, deviceMetadata)
    IS->>PG: SELECT identity.user WHERE LOWER(email) = LOWER($1)
    alt user not found
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Invalid credentials"
    end

    IS->>IS: argon2id.verify(password, user.password_hash)
    alt password mismatch or password_hash IS NULL (OAuth-only account)
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Invalid credentials"
    end

    alt user.status = 'SUSPENDED' or 'BANNED'
        IS-->>A: ForbiddenException
        A-->>C: 403 Forbidden "Account suspended"
    end

    IS->>IS: Check user.roles contains the role required by portal (BUYER / SELLER / ADMIN)
    alt required role not held
        IS-->>A: ForbiddenException
        A-->>C: 403 Forbidden "This account cannot sign in from this portal."
        Note right of C: 403 not 401 — the password was correct&#59; retrying it cannot help
    end

    IS->>IS: crypto.randomBytes(32) → refreshToken (opaque) — SHA-256(refreshToken) → token_hash
    IS->>IS: Sign JWT accessToken (sub, roles, email_verified, account_type, seller_kyc_status, seller_suspension_status, exp=NOW()+15min)
    Note over IS: roles claim carries every role the account holds — portal gates entry, it does not narrow the token

    IS->>PG: INSERT identity.refresh_session (user_id, token_hash, expires_at=NOW()+7d, device_metadata)

    IS-->>A: {accessToken, refreshToken, user}
    A-->>C: 200 { accessToken, user } + Set-Cookie: refreshToken (HttpOnly&#59; Secure&#59; SameSite=Strict&#59; Path=/api/v1/auth)
```

---

### Refresh token

```
POST /auth/refresh
Tag: Auth
Auth: PUBLIC (refresh token read from HttpOnly cookie)
```
**Request body:** None. The refresh token is read automatically from the `refreshToken` HttpOnly cookie sent by the browser.  
**Response 200** — `{ accessToken, user }` + new `refreshToken` HttpOnly cookie (replaces prior cookie). Old refresh token immediately invalidated.  
**Errors:** `401 UNAUTHORIZED` for a missing, malformed, unknown, expired or revoked token (message `Token expired` for an expired one, `Invalid refresh token` otherwise). Every 401 also clears the `refreshToken` cookie (`Max-Age=0`, same `Path=/api/v1/auth`) so a dead token is not sent again; a `5xx` (for example `503` while Redis is down) does **not** clear it, because it says nothing about the token. `403` for a foreign `Origin`. Rate limit: the default 100 requests per IP per minute. A user that is no longer `ACTIVE` cannot refresh: the family is revoked, `auth:revoke_before:{userId}` is bumped and the answer is `401`.

**Transaction shape.** The seller KYC and suspension standing and the access token's `iat` are read **before** the transaction (a non-locking lookup of the token's owner comes first); the transaction then takes the per-user advisory lock, locks the presented row, checks it still belongs to that owner and that the account's roles still match what was read, and writes. It holds one pooled connection and calls nothing else, so a failure of the seller port or of Redis can neither strand a rotated session nor exhaust a small pool.

**Concurrency.** The presented session row is read `FOR UPDATE` inside the rotation transaction, so two simultaneous requests carrying one token serialise: the first rotates, the second finds the row revoked and is treated as reuse (family revoked, `401`).

**Reuse caveat.** A token revoked by `POST /auth/logout` is also a revoked row, so replaying it is reuse and revokes the family. That is the intended reading of [auth-jwt-design § 1.4](../../../conventions/auth-jwt-design.md#jwt-payload-structure) ("`revoked_at IS NOT NULL`").

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant R as Redis

    C->>A: POST /auth/refresh (no body&#59; refreshToken HttpOnly cookie sent automatically by browser)

    A->>IS: rotateRefreshToken(refreshToken from cookie)
    IS->>IS: SHA-256(refreshToken) → token_hash
    IS->>PG: SELECT identity.refresh_session WHERE token_hash = $1

    alt session not found (token never issued)
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized
    end

    alt session found AND revoked_at IS NOT NULL (token reuse — treated as theft)
        IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW() WHERE user_id=$1 AND revoked_at IS NULL
        Note right of PG: soft-revoke every remaining active session in the family&#59; no row is deleted, replaced_by_id keeps the chain walkable
        IS->>R: SET auth:revoke_before:{userId} = NOW() EX 960
        Note right of R: access tokens already issued to both the legitimate user and the attacker stop passing JwtAuthGuard on their next request
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized
        Note right of C: Full re-login required — only the party holding the password gets back in
    end

    alt session found AND expires_at <= NOW()
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Token expired"
    end

    IS->>PG: SELECT identity.user WHERE id = session.user_id
    IS->>IS: crypto.randomBytes(32) → newRefreshToken — SHA-256 → new_token_hash
    IS->>IS: Sign new JWT accessToken (sub, roles, email_verified, account_type, seller_kyc_status, seller_suspension_status, exp=NOW()+15min)

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: INSERT identity.refresh_session (user_id, new_token_hash, expires_at=NOW()+7d, device_metadata) RETURNING id
    IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW(), replaced_by_id=:newSessionId WHERE id=$1
    Note right of PG: soft revoke — the superseded row is retained and now points at its replacement
    IS->>PG: COMMIT

    IS-->>A: {accessToken, newRefreshToken, user}
    A-->>C: 200 { accessToken, user } + Set-Cookie: refreshToken (new HttpOnly cookie&#59; replaces old)
```
**Reuse detection:** rotation sets `revoked_at` — the same column reuse detection reads — so presenting a rotated token a second time is unambiguously reuse. The server then soft-revokes every remaining session in that user's family, bumps `auth:revoke_before:{userId}` in Redis so in-flight access tokens stop passing `JwtAuthGuard`, and returns `401`. Both the legitimate user and the attacker must re-login; only the one holding the password succeeds.

Detection depends on the revoked row surviving. **No path deletes it**: rows are pruned only by the scheduled cleanup job in the `workers` service, and only once `revoked_at` is older than the refresh TTL plus a configurable buffer. Reuse of an *expired* revoked session is handled identically — expiry does not make a replayed token benign.

---

### Logout

```
POST /auth/logout
Tag: Auth
Auth: PUBLIC (authenticated by the refreshToken cookie)
Rate limit: default (100 per IP per minute)
```
**Request body:** None. The session to revoke is identified **server-side** from the `refreshToken` HttpOnly cookie, which reaches this route because the cookie path is `/api/v1/auth`.

**The route does not require an access token.** The access token lives 15 minutes and the refresh token 7 days, so a user whose access token has just expired must still be able to sign out; requiring a valid `Authorization` header would answer `401` exactly when the user most needs the call to work. The refresh cookie is the credential: possessing it already allows rotation, so letting it revoke its own session grants nothing more. The cookie is never read from a body and the `Origin` check above applies.

**Response 204** — soft-revokes the session that cookie names (`UPDATE ... WHERE token_hash = $1 AND revoked_at IS NULL`) and clears the cookie. Idempotent: no cookie, a malformed one, an unknown one and an already-revoked one are all `204`; there is nothing for the caller to correct and nothing about an unknown token is revealed.

Logout does **not** write `auth:revoke_before`: signing out one device must not invalidate the access tokens of the user's other devices. The signed-out device's access token simply lapses within 15 minutes; `POST /auth/logout-all` is the call that revokes access tokens immediately.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres

    C->>A: POST /auth/logout (no body&#59; refreshToken HttpOnly cookie, access token optional and ignored)
    A->>A: Origin check (absent or in ALLOWED_ORIGINS, else 403)
    A->>A: Rate limit check
    A->>IS: logout(refreshToken from cookie)
    alt refreshToken cookie absent or malformed
        Note over IS: nothing to revoke — logout is idempotent
        A-->>C: 204 No Content
    end
    IS->>IS: SHA-256(refreshToken) → token_hash
    IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW() WHERE token_hash=$1 AND revoked_at IS NULL

    IS-->>A: success
    A-->>C: 204 No Content + Set-Cookie: refreshToken=&#59; Max-Age=0&#59; Path=/api/v1/auth (clears the cookie)
```

---

### Logout all sessions

```
POST /auth/logout-all
Tag: Auth
Auth: JWT
```
No request body. Soft-revokes **all** refresh sessions for the authenticated user, the caller's own included.  
**Response 200** `{ "data": { "sessionsRevoked": number } }`

The `refreshToken` cookie is cleared on the response, like `/auth/logout`. Rate limit: the default 100 per IP per minute.

After the sessions are revoked the server writes `auth:revoke_before:{userId}` (retried 3 times; a final failure is counted on `aliceut_auth_revocation_bump_failures_total` and logged, and the `200` is still returned because the sessions are already revoked in Postgres), so the access tokens already issued — the caller's own included — stop passing `JwtAuthGuard`. A caller that signs in again in the same second receives a token stamped after the bump ([auth-jwt-design § 10.1](../../../conventions/auth-jwt-design.md#token-revocation)). A durable marker that survives a Redis outage is a recorded follow-up.

`logout-all` and the rotation of a refresh token take the same per-user lock (`pg_advisory_xact_lock(hashtext(user_id))`), so a `logout-all` can never miss a session a concurrent refresh is inserting.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JwtGuard
    participant R as Redis
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres

    C->>G: POST /auth/logout-all (Bearer accessToken)
    G->>G: Verify JWT signature + expiry
    alt token missing or invalid/expired
        G-->>C: 401 Unauthorized
    end
    G->>R: GET auth:revoke_before:{sub}
    alt iat < revokeTimestamp (token revoked)
        G-->>C: 401 Unauthorized "Token revoked"
    end
    G->>A: proceed with decoded JWT {sub, roles, ...}

    A->>IS: logoutAll(userId)
    IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW() WHERE user_id=JWT.sub AND revoked_at IS NULL
    Note right of PG: returns count of rows updated

    IS-->>A: {sessionsRevoked: count}
    A-->>C: 200 { data: { sessionsRevoked: count } }
```

---

### Email verification

```
POST /auth/verify-email
Tag: Auth
Auth: PUBLIC
```
**Request body**
```json
{ "token": "string (single-use, 24h TTL)" }
```
**Response 200** `{ "data": { "message": "Email verified" } }`  
**Errors:** 400 invalid/expired token, 409 already verified, 429 rate limited

Rate limit: 20 per IP per 15 minutes (the spec named none; the token is 256 bits, so this only bounds a flood of garbage tokens). **Stale claim.** The access token the client already holds still says `email_verified: false` after a successful verification (claims are fixed at issue). The client calls `POST /auth/refresh` (or signs in again) to pick up `true`; until then `EmailVerifiedGuard` still refuses `POST /orders`. A token that is not 64 lower-case hex characters is the same 400 as an unknown one, with no database read. The owner is read, the **per-user advisory lock is taken first** (the same order as resend and the OAuth takeover, so the three cannot deadlock), then the token row is consumed with a single `DELETE ... WHERE token_hash = $1 AND expires_at > now() RETURNING user_id`, so of two concurrent presentations exactly one succeeds. The 409 is reachable only when the account was verified by another route while its token row still existed (for example the OAuth takeover below deletes the row, so it is a 400 there).

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres

    C->>A: POST /auth/verify-email {token}

    A->>A: Validate body (token required)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: verifyEmail(token)
    IS->>IS: SHA-256(token) → token_hash
    IS->>PG: SELECT identity.email_verification_token WHERE token_hash = $1

    alt token not found or expires_at <= NOW()
        IS-->>A: BadRequestException
        A-->>C: 400 Bad Request "Invalid or expired token"
    end

    IS->>PG: SELECT identity.user WHERE id = token.user_id
    alt user.email_verified = true
        IS-->>A: ConflictException
        A-->>C: 409 Conflict "Email already verified"
    end

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: DELETE identity.email_verification_token WHERE user_id = $1
    IS->>PG: UPDATE identity.user SET email_verified=true WHERE id = $1
    IS->>PG: COMMIT

    IS-->>A: success
    A-->>C: 200 { data: { message: "Email verified" } }
```

---

### Resend verification email

```
POST /auth/resend-verification
Tag: Auth
Auth: JWT
Rate limit: 3 per hour per authenticated user
```
**Response 202** `{ "data": { "message": "Verification email queued" } }`  
**Errors:** 409 already verified, 429 rate limited

The 3 per hour per user budget is counted **before** anything is read, so a 409 spends budget too (a verified account cannot probe for free). A per-IP ceiling of 20 per hour sits in front of it, and a **per-address limit of 1 per 5 minutes** (`rl:auth-resend:email:{sha256(lower(email))}`) stops mail to one victim being multiplied across the accounts that name it. A resend that runs after a verification committed finds the account verified and answers 409 without writing or queueing anything. The user row is locked (`FOR UPDATE`) and the event's email, full name and portal are built from the locked row, never from the caller. A suspended account is a 401, and an account holding neither `BUYER` nor `SELLER` (an admin) is a 403: it has no verification email.

The buyer and seller portals both call this route, and it takes no body. The event's `portal` is derived from the account, not the caller ([ADR-0015](../../../decisions/0015-seller-register-sends-verification-email.md)): `BUYER` if `identity.user.roles` contains `BUYER`, otherwise `SELLER`. An account holding both gets the buyer link. Either link verifies the same account.

| `portal` | Link in ET-18 |
|---|---|
| `BUYER` | `${BUYER_APP_URL}/verify-email?token=<raw>` |
| `SELLER` | `${SELLER_APP_URL}/seller/verify-email?token=<raw>` |

[`POST /seller/register`](seller.md#register-as-seller) also emits this topic, with `portal = 'SELLER'`, for a new account.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JwtGuard
    participant R as Redis
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant KO as Kafka Outbox
    participant KR as Kafka Relay

    C->>G: POST /auth/resend-verification (Bearer accessToken)
    G->>G: Verify JWT signature + expiry
    alt token missing or invalid/expired
        G-->>C: 401 Unauthorized
    end
    G->>R: GET auth:revoke_before:{sub}
    alt iat < revokeTimestamp (token revoked)
        G-->>C: 401 Unauthorized "Token revoked"
    end
    G->>A: proceed with decoded JWT {sub, email, ...}

    A->>A: Rate limit check (3 req / user email / 1 hour)
    alt rate limit exceeded
        A-->>C: 429 Too Many Requests
    end

    A->>IS: resendVerification(userId)
    IS->>PG: SELECT identity.user WHERE id = JWT.sub
    alt user.email_verified = true
        IS-->>A: ConflictException
        A-->>C: 409 Conflict "Email already verified"
    end

    IS->>IS: crypto.randomBytes(32) → raw_token — SHA-256(raw_token) → token_hash

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: DELETE identity.email_verification_token WHERE user_id = $1
    IS->>PG: INSERT identity.email_verification_token (user_id, token_hash, expires_at=NOW()+24h)
    IS->>PG: INSERT platform.outbox_event (aggregate_type='identity.user', aggregate_id=user_id, key=user_id, topic='auth.email_verification_requested', event_type='auth.email_verification_requested', event_version=1, correlation_id, occurred_at=NOW(), created_at=NOW(), updated_at=NOW(), payload={user_id, email, full_name, verification_token, expires_at, portal})
    Note over IS,PG: email and full_name come from the identity.user row read above — the same payload shape as registration, because both feed ET-18. portal = 'BUYER' if user.roles contains BUYER, otherwise 'SELLER' (ADR-0015)
    IS->>PG: COMMIT

    IS-->>A: success
    A-->>C: 202 { data: { message: "Verification email queued" } }

    Note over KO,KR: async — runs after TX commit
    KR->>PG: Poll platform.outbox_event WHERE publication_status='PENDING'
    KR->>KO: Publish to auth.email_verification_requested topic
    KR->>PG: UPDATE platform.outbox_event SET publication_status='PUBLISHED'
    Note right of KO: notification.email-verification consumer sends ET-18 to user
```

---

### Forgot password

```
POST /auth/forgot-password
Tag: Auth
Auth: PUBLIC
Rate limit: 3 per hour per email address
```
**Request body**
```json
{ "email": "string", "portal": "BUYER | SELLER" }
```
`portal` names the forgot-password form the request came from — `/forgot-password` sends `BUYER`, `/seller/forgot-password` sends `SELLER`. It is stored on the token row and decides three things: which role the account must hold for a token to be minted at all, which path the emailed link points at, and which portal will later accept that token.

**As built.** Limits, all counted for known and unknown addresses alike and all failing closed (`503`) when Redis cannot be read: 10 per IP per hour (a guard), 3 per hour per address (`sha256(lower(trim(email)))`, no address in Redis) and a global ceiling `AUTH_FORGOT_GLOBAL_PER_MINUTE` (default 300). To keep the three cases indistinguishable the handler mints and hashes a token for every request, the repository runs the same statements against a random id when the address is unknown, and the response is held to a floor of `AUTH_FORGOT_MIN_RESPONSE_MS` (default 250 ms). The per-address counter is checked before the global one, so a request refused for its address does not burn global budget. A suspended or banned account is treated like a missing role (silent no-op).

**Residual risk (accepted, per auth-jwt-design section 5).** The 3 per hour per address limit is kept as specified, so anyone who knows an address can spend its budget for the hour, and every accepted request replaces the previous token for that user and portal: a victim who has not yet clicked loses the older link. The raw token is not stored (only its hash), so a still-valid token cannot be re-sent; the replacement is the price of one active token per user and portal. Mitigation is the per-IP and global limits; a CAPTCHA on a global trip is a follow-up.

**Event exposure (follow-up, not built).** `auth.password_reset_requested` carries the raw token, so read access to the topic, the outbox table or a payload log is account takeover for 60 minutes. Needed: a topic ACL limited to the notification consumer, short retention, nulling `reset_token` in the outbox row once published, audit masking. The notification consumer MUST HTML-escape every payload field it renders and build the link from its own configured base URL only (never from the payload). `full_name` is capped at 100 characters in both events and in the registration DTO. One active token per user **and portal**: a new request deletes the previous token for that pair in the same transaction; the other portal's token is untouched.

`ADMIN` is not accepted. V1 has no admin password-reset UI; an admin password is changed by direct database update ([auth-jwt-design § 3](../../../conventions/auth-jwt-design.md#admin-portal-auth-constraints)).

**Response 202** `{ "data": { "message": "If the email exists, a reset link has been sent" } }`

The response is byte-identical whether the email is unregistered, registered but without the portal's role, or registered with it — the three cases must not be distinguishable, or the endpoint enumerates sellers (US-S-12). ET-19 is dispatched only in the third case.

**Link destination**, set by the notification consumer from the event payload:

| `portal` | Link |
|----------|------|
| `BUYER` | `${BUYER_APP_URL}/reset-password?token=<raw>&mode=reset\|set` |
| `SELLER` | `${SELLER_APP_URL}/seller/reset-password?token=<raw>` |

`mode` is a display hint for the buyer portal only, carried so the SPA can render the "Set password" variant for an OAuth-only account without a round trip (US-B-13). It selects a form label, nothing more: the server validates the token and applies the same update either way, so a tampered `mode` changes no behaviour. Seller accounts always have a local password (US-S-12), so the seller link carries no `mode`.

**Durable revocation (follow-up, not built).** `auth:revoke_before` is written after the commit and retried for about a second (5 attempts, 100 ms steps) on reset and change; if Redis is still down the route answers 200 (the password did change), counts `aliceut_auth_revocation_bump_failures_total` and logs the user id, and access tokens issued before the change live out their remaining lifetime (at most 15 minutes). Follow-up: a `password_changed_at` column that the guard also reads.

**Hashing lanes.** Reset and change hash on their own lane (`AUTH_RECOVERY_HASH_CONCURRENCY` default 1, `AUTH_RECOVERY_HASH_QUEUE_LIMIT` default 8), so a registration flood cannot 503 a reset and the reverse. Change-password's current-password verification stays on the login lane. A reset whose hash queue is full answers 503 and gives its per-token attempt back.

**Login race.** A local login verifies the password before it writes the session. The session insert is ONE statement, `INSERT ... SELECT ... FROM identity."user" WHERE status = 'ACTIVE' AND password_hash = <verified hash> FOR SHARE`, so it waits for a concurrent reset or change that holds the row and re-evaluates against the committed row; no row, no session. The hash predicate is specific to the password login; the OAuth code exchange re-checks `ACTIVE` only. A login that loses to a concurrent reset or change answers the generic `401`; one that loses to a suspension answers `403 ACCOUNT_SUSPENDED` as it would have a moment earlier. `POST /auth/logout` takes the per-user advisory lock before its update, like every other session writer.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant KO as Kafka Outbox
    participant KR as Kafka Relay

    C->>A: POST /auth/forgot-password {email, portal}

    A->>A: Rate limit check (3 req / email / 1 hour)
    alt rate limit exceeded
        A-->>C: 429 Too Many Requests
    end

    A->>A: Validate body (email format required, portal in {BUYER, SELLER})
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: forgotPassword(email, portal)
    IS->>PG: SELECT identity.user WHERE LOWER(email) = LOWER($1)

    alt user found AND user.roles contains the role required by portal
        IS->>IS: crypto.randomBytes(32) → raw_token — SHA-256(raw_token) → token_hash
        IS->>PG: BEGIN TRANSACTION
        IS->>PG: INSERT identity.password_reset_token (user_id, token_hash, portal, expires_at=NOW()+60min)
        IS->>PG: INSERT platform.outbox_event (aggregate_type='identity.user', aggregate_id=user_id, key=user_id, topic='auth.password_reset_requested', event_type='auth.password_reset_requested', event_version=1, correlation_id, occurred_at=NOW(), created_at=NOW(), updated_at=NOW(), payload={user_id, email, full_name, reset_token, portal, has_local_password, expires_at})
        Note over IS,PG: payload carries the raw single-use token — the consumer cannot build the link without it&#59; the audit consumer masks it before writing MongoDB
        Note over IS,PG: portal and has_local_password are payload fields, not token-row reads: the notification consumer picks the link path from portal and the mode hint from has_local_password, and may not read identity.password_reset_token (kafka-events § 2.23). full_name is what ET-19 greets with
        IS->>PG: COMMIT
        Note over KO,KR: async — runs after TX commit
        KR->>PG: Poll platform.outbox_event WHERE publication_status='PENDING'
        KR->>KO: Publish to auth.password_reset_requested topic
        KR->>PG: UPDATE platform.outbox_event SET publication_status='PUBLISHED'
        Note right of KO: notification.password-reset consumer sends ET-19&#59; link path chosen from payload.portal, mode from payload.has_local_password
    else user not found OR portal role not held
        Note over IS: no-op — the identical 202 prevents both user and seller enumeration
    end

    IS-->>A: always success
    A-->>C: 202 { data: { message: "If the email exists, a reset link has been sent" } }
```

---

### Reset password

```
POST /auth/reset-password
Tag: Auth
Auth: PUBLIC
Rate limit: 5 attempts per token per hour
```
**Request body**
```json
{ "token": "string (single-use, 60 min TTL)", "newPassword": "string (min 8)", "portal": "BUYER | SELLER" }
```
`portal` is the portal the reset form was served from. It must equal the [`portal`](../data-model-erd.md#table-identity-password-reset-token) column recorded on the token row — `TEXT`, `NOT NULL`, written at mint time — so a token minted at the seller portal and presented at `/reset-password`, or the reverse, is rejected as invalid (US-S-12).

**The mismatch response is indistinguishable from the unknown-token and expired-token responses:** same `400`, same `"Invalid or expired token"` message, no portal-specific wording and no distinct error code. A response that singled the mismatch out would be an oracle — it confirms the token exists and names the portal it belongs to, so anyone holding a leaked buyer link could establish that the same address also has a seller account. That is why the check is specified with its response rather than left to the implementation: a portal comparison written without one is naturally coded as its own error branch.

**As built.** The token is consumed with `DELETE ... RETURNING` (expiry, portal and owner in the predicate), not by setting `used_at`: a spent token is gone, which is the same single-use guarantee and leaves nothing to replay; the column stays unused. Every other reset token of the user (either portal) is deleted in the same transaction, and `auth:revoke_before` is bumped afterwards so access tokens already issued stop passing the guard. The account must still be `ACTIVE` and hold the portal's role at consume time, otherwise the generic 400. A reset **is** email proof (the link reached the mailbox): in the same transaction `email_verified` becomes true, the user's pending email-verification token is deleted and every `oauth_identity` row with `verified_email IS NULL` (a Facebook link that asserted no address) is removed, so whoever pre-created the account on that address cannot keep a way in. No session is issued. Password policy is the registration policy (8 to 128 characters, at least one letter and one digit). The limit is 5 per hour per token, keyed on the SHA-256 of whatever string was presented (garbage included), plus 20 per IP per hour; a wrong-portal attempt spends the same budget and does not spend the token.

**Response 200** `{ "data": { "message": "Password updated. All sessions revoked." } }`

The endpoint serves both the "Enter new password" and the "Set password" cases. An OAuth-only account has `password_hash IS NULL`; the same update writes the first hash and the account gains local auth alongside its OAuth identity (US-B-13). No separate endpoint and no separate token type: the client's form label came from the link's `mode` hint, and the server's behaviour is identical.

**Errors:** 400 invalid, expired, already-used, or wrong-portal token; 400 password fails complexity; 429 rate limited

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant KO as Kafka Outbox
    participant KR as Kafka Relay

    C->>A: POST /auth/reset-password {token, newPassword, portal}

    A->>A: Rate limit check (5 req / token / 1 hour)
    alt rate limit exceeded
        A-->>C: 429 Too Many Requests
    end

    A->>A: Validate body (token required, newPassword min 8, portal enum)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: resetPassword(token, newPassword, portal)
    IS->>IS: SHA-256(token) → token_hash
    IS->>PG: SELECT identity.password_reset_token WHERE token_hash = $1

    alt token not found
        IS-->>A: BadRequestException
        A-->>C: 400 Bad Request "Invalid or expired token"
    end

    alt token.portal != portal
        IS-->>A: BadRequestException
        A-->>C: 400 Bad Request "Invalid or expired token"
        Note right of C: cross-portal reuse — same generic message, so seller accounts are not enumerable
    end

    alt token.used_at IS NOT NULL
        IS-->>A: BadRequestException
        A-->>C: 400 Bad Request "Invalid or expired token"
    end

    alt token.expires_at <= NOW()
        IS-->>A: BadRequestException
        A-->>C: 400 Bad Request "Invalid or expired token"
    end

    IS->>IS: argon2id.hash(newPassword)

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: UPDATE identity.password_reset_token SET used_at=NOW() WHERE id=$1
    IS->>PG: UPDATE identity.user SET password_hash=newHash WHERE id=token.user_id RETURNING email, full_name
    IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW() WHERE user_id=$1 AND revoked_at IS NULL
    Note right of PG: soft revoke — rows retained so a replayed token is still detectable as reuse
    IS->>PG: INSERT platform.outbox_event (aggregate_type='identity.user', aggregate_id=user_id, key=user_id, topic='auth.password_changed', event_type='auth.password_changed', event_version=1, correlation_id, occurred_at=NOW(), created_at=NOW(), updated_at=NOW(), payload={user_id, email, full_name, changed_at, changed_method='PASSWORD_RESET_LINK'})
    Note over IS,PG: the RETURNING clause supplies both recipient fields from the write itself — ET-20 greets with full_name and no second read is needed
    IS->>PG: COMMIT

    IS-->>A: success
    A-->>C: 200 { data: { message: "Password updated. All sessions revoked." } }

    Note over KO,KR: async — runs after TX commit
    KR->>PG: Poll platform.outbox_event WHERE publication_status='PENDING'
    KR->>KO: Publish to auth.password_changed topic
    KR->>PG: UPDATE platform.outbox_event SET publication_status='PUBLISHED'
    Note right of KO: notification.password-changed consumer sends ET-20 confirmation email
```

---

### Change password (authenticated)

```
PATCH /auth/change-password
Tag: Auth
Auth: JWT
```
**Request body**
```json
{ "currentPassword": "string", "newPassword": "string (min 8)" }
```
The caller's own session is identified **server-side** from the `refreshToken` HttpOnly cookie, which reaches this route because the cookie path is `/api/v1/auth`. The client cannot read that cookie, so it could never have supplied its value in the body — which is why there is no `currentRefreshToken` field, and why the "revoke every session except mine" behaviour below is now executable.

**As built.** `PATCH /auth/change-password` is guarded like the cookie routes: an `Origin` outside `ALLOWED_ORIGINS` is `403`. The limit is 10 attempts per user per 15 minutes (the login account budget), spent before the current password is verified, plus 20 per IP per 15 minutes. The new password follows the registration policy; the current password has no policy. The cookie must name an **active session of the caller**, else `401`. The update is a compare-and-set on the hash that was verified, so a reset or change that committed in between yields `401` instead of an overwrite. Pending reset tokens of the user are deleted. `auth:revoke_before` is bumped, so **every access token issued before the change, the caller's included, stops passing the guard**: the client answers the next `401` with `POST /auth/refresh`, which the kept session serves and which returns a fresh access token. No new token is returned by this route. **One message for every credential failure** (`401 "Current password is incorrect"`): wrong password, stale hash, an account that is inactive or has no password, and a refresh cookie that names no active, unexpired session of the caller. The cookie/session and account checks run BEFORE any argon2 work, so a thief holding only a bearer token (not the HttpOnly cookie) cannot use the route as a password-guessing oracle. A missing or malformed cookie keeps its own `401 "Session cookie missing - sign in again"` (it reveals nothing about the password). An OAuth-only account has no current password and gets the same `401` as a wrong one (it uses `reset-password`; `set-password` is a separate story, see below).

**Response 200** `{ "data": { "message": "Password changed. All other sessions revoked." } }`  
**Errors:** 400 validation, 401 current password wrong, 401 refresh cookie missing or already revoked

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JwtGuard
    participant R as Redis
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres
    participant KO as Kafka Outbox
    participant KR as Kafka Relay

    C->>G: PATCH /auth/change-password {currentPassword, newPassword} (Bearer accessToken + refreshToken HttpOnly cookie)
    G->>G: Verify JWT signature + expiry
    alt token missing or invalid/expired
        G-->>C: 401 Unauthorized
    end
    G->>R: GET auth:revoke_before:{sub}
    alt iat < revokeTimestamp (token revoked)
        G-->>C: 401 Unauthorized "Token revoked"
    end
    G->>A: proceed with decoded JWT {sub, ...}

    A->>A: Validate body (currentPassword, newPassword min 8)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: changePassword(userId, currentPassword, newPassword, refreshToken from cookie)
    alt refreshToken cookie absent
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Session cookie missing — sign in again"
    end
    IS->>PG: SELECT identity.user WHERE id = JWT.sub
    IS->>IS: argon2id.verify(currentPassword, user.password_hash)
    alt current password does not match
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Current password is incorrect"
    end

    IS->>IS: argon2id.hash(newPassword)
    IS->>IS: SHA-256(refreshToken from cookie) → current_token_hash

    IS->>PG: BEGIN TRANSACTION
    IS->>PG: UPDATE identity.user SET password_hash=newHash WHERE id=JWT.sub RETURNING email, full_name
    IS->>PG: UPDATE identity.refresh_session SET revoked_at=NOW() WHERE user_id=JWT.sub AND token_hash != current_token_hash AND revoked_at IS NULL
    Note right of PG: soft-revokes every session except the caller's own&#59; rows retained
    IS->>PG: INSERT platform.outbox_event (aggregate_type='identity.user', aggregate_id=user_id, key=user_id, topic='auth.password_changed', event_type='auth.password_changed', event_version=1, correlation_id, occurred_at=NOW(), created_at=NOW(), updated_at=NOW(), payload={user_id, email, full_name, changed_at, changed_method='ACCOUNT_SETTING'})
    IS->>PG: COMMIT

    IS-->>A: success
    A-->>C: 200 { data: { message: "Password changed. All other sessions revoked." } }

    Note over KO,KR: async — runs after TX commit
    KR->>PG: Poll platform.outbox_event WHERE publication_status='PENDING'
    KR->>KO: Publish to auth.password_changed topic
    KR->>PG: UPDATE platform.outbox_event SET publication_status='PUBLISHED'
    Note right of KO: notification.password-changed consumer sends ET-20 confirmation email
```

---

### OAuth — Google (buyer only)

OAuth is available on the buyer portal only. The seller and admin portals are email/password exclusively ([diagram 06](../../diagrams/06-auth-portals.md), [auth-jwt-design § 2–3](../../../conventions/auth-jwt-design.md#seller-portal-auth-constraints)).

<a id="oauth-code-exchange"></a>
#### Code binding (PKCE-style), added

A one-time code in a URL is still a bearer credential for a minute: it reaches history, logs and the next request's `Referer`. So the SPA binds it. Before redirecting the browser it creates a random `code_verifier` (43 to 128 characters of `A-Za-z0-9-._~`), keeps it in memory, and sends only `code_challenge = base64url(SHA-256(verifier))` (43 characters) on `GET /auth/{google|facebook}?code_challenge=...`. The challenge is stored in the single-use state record and copied into the code record (`auth:oauth_code:{code}` -> `{userId, challenge}`). `POST /auth/oauth/exchange` requires `codeVerifier` and compares `SHA-256(verifier)` with the stored challenge in constant time.

**Order matters: the code is spent first (`GETDEL`), then the verifier is checked.** A wrong verifier therefore *burns* the code. Checking first (or reading with `GET`) would give a thief who stole the code, but not the verifier, unlimited guesses against a live code; spending first gives exactly one attempt and no oracle. The cost is that a wrong attempt also burns the legitimate user's code, who simply signs in again. Wrong verifier, malformed verifier, unknown, expired and spent code are one `401 "Invalid or expired authorization code"`. A start request without a well-formed `code_challenge` redirects with `?error=oauth_error` and stores nothing. The OAuth `302`s and the exchange response carry `Cache-Control: no-store` and `Referrer-Policy: no-referrer`.

**Buyer app note.** `/auth/callback` must read `code` from the query string once, immediately call the exchange with the in-memory verifier, and then remove the query from the address bar (`history.replaceState`). It must never log or forward the URL.

#### No token in the redirect URL

The callback **must not** put an access token in the redirect query string. A URL travels into browser history, into the `Referer` header of the next outbound request, into shared links and into any proxy or server log along the way — `conventions/auth-jwt-design.md` § 6 sets `Referrer-Policy: no-referrer` precisely because URLs leak, and NFR-10 forbids credentials in them.

Instead the callback redirects with a **one-time opaque authorization code**, which the SPA immediately exchanges for the session:

| Property | Value |
|----------|-------|
| Form | `crypto.randomBytes(32).toString('hex')` — opaque, not a JWT, carries no claims |
| Storage | Redis key `auth:oauth_code:{code}` → `{ userId }` |
| TTL | 60 seconds |
| Uses | Exactly one. The exchange deletes the key before issuing anything (`GETDEL`), so a replay finds nothing |

A leaked code is worth far less than a leaked token: it expires in a minute, it is single-use, and it is worthless without a request to the exchange endpoint from an allowed origin. The refresh token never appears in a URL at all — it arrives as a `Set-Cookie` on the exchange response.

```
GET /auth/google
Tag: Auth
Auth: PUBLIC
Rate limit: 20 requests per IP per minute
```
The callbacks and `POST /auth/oauth/exchange` carry the same 20 per IP per minute ceiling, under their own counters (the spec named a limit only for the two initiating routes). The provider calls a callback makes are capped (`OAUTH_MAX_INFLIGHT`, default 50; beyond it the callback fails fast with `oauth_error`), run on a keep-alive https agent with a 10 s socket timeout and at most 50 sockets, so a silent provider cannot hold slots.
Redirects to Google OAuth consent screen. Passport.js handles the redirect.

```
GET /auth/google/callback
Tag: Auth
Auth: PUBLIC
```
Google redirects here with an authorization code. On success the server upserts the account, mints a one-time code, and redirects to `${BUYER_APP_URL}/auth/callback?code=<one-time-code>`. No token of any kind is present in that URL.  
**Errors:** on failure the redirect carries `?error=<code>` rather than a JSON body, since the caller is a browser mid-redirect: `oauth_state_invalid`, `oauth_error`, `oauth_email_missing`, `oauth_account_exists`. The buyer app renders the matching message on `/auth/callback`. `oauth_account_exists` is new: the email belongs to an account this provider is not allowed to be linked to (see **Account linking** below), and it carries US-B-01's "This email is registered ... Sign in ... or reset password to link accounts." text.

**Configuration.** `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` (and the `FACEBOOK_*` trio) come from the environment only; the callback URL is never derived from the request `Host`. Production requires real values and an https callback; dev and test accept the compose placeholder `change-me`, and a provider that is unset or a placeholder fails **closed**: both of its routes redirect with `?error=oauth_error` and make no outbound call. The redirect target is `${BUYER_APP_URL}/auth/callback`, and `BUYER_APP_URL`'s origin must also be in `ALLOWED_ORIGINS`; when it is not, OAuth answers 503. No request value (Host, Referer, a `redirect` parameter) ever reaches a `Location` header.

**State (CSRF), as built.** `GET /auth/{provider}` mints a 256-bit nonce and sets cookie `__Secure-oauth_state_{provider}` (plain `oauth_state_{provider}` only when `NODE_ENV` is `development` or `test`, so local Safari works) = `nonce.expiresAt.HMAC-SHA256(key, provider|nonce|expiresAt)` (HttpOnly; Secure; `SameSite=Lax`, because the provider's redirect back is a cross-site top-level GET that Strict would not carry; `Path` = the pathname of the configured `{PROVIDER}_CALLBACK_URL`; 5 minutes). The key is derived from `JWT_SECRET` with a domain label. The callback requires the cookie signature to verify **and** the `state` parameter to equal the cookie's nonce (constant time, so an attacker's state cannot be paired with the victim's cookie) **and** a single-use Redis record `auth:oauth_state:{sha256(nonce)}` (5 minutes, `GETDEL`) naming the same provider and carrying the code challenge. All of that happens before the provider is called and before anything is written. The cookie is cleared on the callback.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant G as Google OAuth
    participant PG as Postgres
    participant R as Redis

    C->>A: GET /auth/google
    A->>A: Rate limit check (20 req / IP / 1 min)
    A->>A: Passport GoogleStrategy generates state nonce — stores in short-lived session cookie
    A-->>C: 302 Redirect to Google consent URL (client_id, redirect_uri, scope, state)

    C->>G: User reviews and consents
    G-->>C: 302 Redirect to /auth/google/callback?code=...&state=...

    C->>A: GET /auth/google/callback?code=...&state=...
    A->>A: Validate state param against session cookie (CSRF check)
    alt state mismatch
        A-->>C: 302 Redirect to buyer-app/auth/callback?error=oauth_state_invalid
    end

    A->>G: Exchange code for access_token + id_token (Passport GoogleStrategy)
    G-->>A: {sub: provider_subject, email, email_verified, name}

    alt OAuth error returned by Google
        A-->>C: 302 Redirect to buyer-app/auth/callback?error=oauth_error
    end

    A->>PG: SELECT identity.oauth_identity JOIN identity.user WHERE provider='GOOGLE' AND provider_subject=$1

    alt existing account — Google already linked
        Note over A,PG: no write needed — the account and link already exist
    else email exists but Google not yet linked
        A->>PG: SELECT identity.user WHERE LOWER(email) = LOWER(google_email)
        A->>PG: BEGIN TRANSACTION
        A->>PG: INSERT identity.oauth_identity (user_id, provider='GOOGLE', provider_subject, verified_email)
        A->>PG: UPDATE identity.user SET email_verified=true WHERE id=$1
        A->>PG: COMMIT
    else new email — create account
        A->>PG: BEGIN TRANSACTION
        A->>PG: INSERT identity.user (email, full_name=google_name, roles=['BUYER'], email_verified=true, password_hash=NULL, status='ACTIVE')
        A->>PG: INSERT identity.oauth_identity (user_id, provider='GOOGLE', provider_subject, verified_email)
        A->>PG: COMMIT
    end

    A->>A: crypto.randomBytes(32) → one-time code (opaque, no claims)
    A->>R: SET auth:oauth_code:{code} = {userId} EX 60
    A-->>C: 302 Redirect to buyer-app/auth/callback?code=&lt;one-time-code&gt;
    Note right of C: no access token and no refresh token in the URL — the SPA exchanges the code next

    C->>A: POST /auth/oauth/exchange {code}
    Note over C,A: see Exchange OAuth authorization code below
```
**State validation:** the `state` param is a CSRF token stored in a short-lived cookie (details above); it is validated on callback before anything is written.

#### Account linking

The three-branch `alt` above is the happy path. These rules bound it, because "link by email" is the classic account-takeover surface:

1. **Link by provider subject first.** A row in `identity.oauth_identity` for `(provider, provider_subject)` logs that user in; the email is not consulted again.
2. **Only a provider-asserted verified email may link to an existing account.** Google asserts it (`email_verified`); a Google profile whose email is not verified is refused (`oauth_error`). Facebook's Graph API returns no such assertion, so a Facebook profile **never** links to an existing account: it answers `oauth_account_exists`. It still creates a new account for an unused email, but **unverified**, and sends it the same verification email as a local registration (portal `BUYER`, same transaction, link row `verified_email = NULL`). This deviates from US-B-01's "OAuth accounts are pre-verified" for Facebook only: Graph returns an email without asserting it is verified, and Facebook lets an account hold an address it has not confirmed, so treating it as proven would let someone create an account on a victim's address and have it pre-verified. Google asserts `email_verified`, so Google accounts stay pre-verified.
3. **The target must be an active BUYER account** whose existing OAuth links (if any) were all provider-asserted (`verified_email IS NOT NULL`). A link made on an unasserted Facebook address must not become a back door for a later Google link to the same account. A seller-only account is `oauth_account_exists`; a suspended or banned account is `oauth_error`.
4. **Unverified local account claimed through the provider.** If the existing account is `email_verified = false`, nobody has proven that whoever typed the address at registration owns it (the pre-hijack attack: an attacker registers the victim's email with a password, the victim later signs in with Google, and the attacker still holds the password). So the link also sets `password_hash = NULL`, deletes its verification token, revokes every refresh session and bumps `auth:revoke_before`; the real owner can set a password afterwards (`POST /auth/set-password`). A verified local account keeps its password.
5. Concurrent first sign-ins, registrations and takeovers for one email serialise on a per-email transaction advisory lock, then the per-user lock (always in that order, and verify-email and resend take only the user lock), so they cannot deadlock and end with one account. A unique violation on the insert (a concurrent writer won) is retried once.
6. The takeover also deletes the owner's password-reset tokens. If `auth:revoke_before` cannot be written afterwards, the callback fails with `oauth_error` and issues **no code** (the takeover itself stays committed: the squatter is locked out either way).
7. A buyer-and-seller account that is taken over loses its password too; the seller must set one again (`POST /auth/set-password`) before signing in at `/seller/login`.
8. Any Postgres, Redis or unexpected error on a callback is the `?error=oauth_error` redirect, never a JSON 500 (the caller is a browser mid-redirect); only the error class name is logged.

`identity.oauth_identity.verified_email` records the address the provider asserted at link time, or `NULL` when it asserted nothing (Facebook). No migration was needed.

**No session is created in the callback.** The refresh session row is inserted by the exchange, not here — so an abandoned callback (the user closes the tab on the redirect) leaves no session behind, only a Redis key that expires in 60 seconds.

---

### OAuth — Facebook (buyer only)

```
GET /auth/facebook
Tag: Auth
Auth: PUBLIC
Rate limit: 20 requests per IP per minute
```
Redirects to Facebook OAuth consent.

```
GET /auth/facebook/callback
Tag: Auth
Auth: PUBLIC
```
Same one-time-code flow as Google. No token appears in the redirect URL.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant FB as Facebook OAuth
    participant PG as Postgres
    participant R as Redis

    Note over C,R: Identical flow to Google OAuth above with provider='FACEBOOK' and the passport-facebook strategy. Profile fields requested: id, email, name.
    C->>A: GET /auth/facebook
    A-->>C: 302 Redirect to Facebook consent URL

    C->>FB: User consents
    FB-->>C: 302 Redirect to /auth/facebook/callback?code=...&state=...

    C->>A: GET /auth/facebook/callback?code=...&state=...
    A->>FB: Exchange code for tokens
    FB-->>A: {id: provider_subject, email (may be absent), name}

    alt no email returned by Facebook
        A-->>C: 302 Redirect to buyer-app/auth/callback?error=oauth_email_missing
        Note right of C: buyer app prompts for an email and restarts the flow — no account is created without one
    end

    Note over A,PG: Same three-branch alt as Google — existing linked, email exists unlinked, new account — with provider='FACEBOOK'
    A->>PG: upsert identity.user, identity.oauth_identity (provider='FACEBOOK')
    A->>A: crypto.randomBytes(32) → one-time code
    A->>R: SET auth:oauth_code:{code} = {userId} EX 60
    A-->>C: 302 Redirect to buyer-app/auth/callback?code=&lt;one-time-code&gt;
```

---

### Exchange OAuth authorization code

```
POST /auth/oauth/exchange
Tag: Auth
Auth: PUBLIC
```
The SPA calls this immediately on landing at `/auth/callback?code=…`. It is the only place an OAuth session is issued.

**Request body**
```json
{ "code": "string (one-time, 60s TTL)" }
```
**Response 200**
```json
{
  "accessToken": "string (JWT, 15 min)",
  "user": {
    "id": "uuid",
    "email": "string",
    "fullName": "string",
    "roles": ["BUYER"],
    "emailVerified": true,
    "accountType": "B2C | B2B"
  }
}
```
**Cookie set:** `Set-Cookie: refreshToken=<opaque>; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=604800`

The access token arrives in the response **body** and the refresh token as a `Set-Cookie` — the same delivery as `POST /auth/login`. Neither has been in a URL at any point.

`emailVerified` is `true` for a Google identity (pre-verified by the provider) and `false` for a new Facebook identity until the verification email is used.

**Request body** also carries `codeVerifier` (see Code binding above); a missing or malformed one is a 400.

**Errors:** 400 code or verifier missing; 401 code unknown, expired, already used or wrongly bound — the three are one response, since distinguishing them tells an attacker whether a guessed code ever existed. The same 401 covers a malformed code (anything but 64 lower-case hex characters, rejected without touching Redis) and an account that was suspended, deleted or stripped of `BUYER` between the callback and the exchange; 403 for an `Origin` header outside `ALLOWED_ORIGINS` (the same `CookieOriginGuard` as refresh and logout, applied **before** the code is spent, so a hostile page cannot burn a victim's code); 429 per IP.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant IS as IdentityService
    participant R as Redis
    participant PG as Postgres

    C->>A: POST /auth/oauth/exchange {code}

    A->>A: Validate body (code required)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: exchangeOauthCode(code)
    IS->>R: GETDEL auth:oauth_code:{code}
    Note right of R: read and delete in one operation — the code is spent before any token exists, so a concurrent replay finds nothing
    alt key absent (unknown, expired, or already spent)
        IS-->>A: UnauthorizedException
        A-->>C: 401 Unauthorized "Invalid or expired authorization code"
    end

    IS->>PG: SELECT identity.user WHERE id = userId
    IS->>IS: crypto.randomBytes(32) → refreshToken (opaque) — SHA-256(refreshToken) → token_hash
    IS->>IS: Sign JWT accessToken (sub, roles, email_verified=true, account_type, seller_kyc_status, seller_suspension_status, exp=NOW()+15min)
    IS->>PG: INSERT identity.refresh_session (user_id, token_hash, expires_at=NOW()+7d, device_metadata)

    IS-->>A: {accessToken, refreshToken, user}
    A-->>C: 200 { accessToken, user } + Set-Cookie: refreshToken (HttpOnly&#59; Secure&#59; SameSite=Strict&#59; Path=/api/v1/auth)
```

---

### Set local password (OAuth-only account)

Called from buyer account settings (US-B-15). It is the route out of the one case seller registration cannot resolve on its own: an OAuth-only account has no password to verify, so `POST /seller/register` refuses to link a SELLER role to it and answers `409 PASSWORD_REQUIRED_FOR_LINK` pointing here ([seller.md § Register as seller](seller.md#register-as-seller)). Once a local password exists the seller registration retry succeeds.

```
POST /auth/set-password
Tag: Auth
Auth: JWT
```
**Request body**
```json
{ "newPassword": "string (min 8)" }
```
**Response 200** `{ "data": { "message": "Local password linked" } }`  
**Errors:** 409 already has local password

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JwtGuard
    participant R as Redis
    participant A as NestJS API
    participant IS as IdentityService
    participant PG as Postgres

    C->>G: POST /auth/set-password {newPassword} (Bearer accessToken)
    G->>G: Verify JWT signature + expiry
    alt token missing or invalid/expired
        G-->>C: 401 Unauthorized
    end
    G->>R: GET auth:revoke_before:{sub}
    alt iat < revokeTimestamp (token revoked)
        G-->>C: 401 Unauthorized "Token revoked"
    end
    G->>A: proceed with decoded JWT {sub, ...}

    A->>A: Validate body (newPassword min 8 required)
    alt validation fails
        A-->>C: 400 Bad Request {errors[]}
    end

    A->>IS: setLocalPassword(userId, newPassword)
    IS->>PG: SELECT identity.user WHERE id = JWT.sub
    alt user.password_hash IS NOT NULL
        IS-->>A: ConflictException
        A-->>C: 409 Conflict "Already has local password"
    end

    IS->>IS: argon2id.hash(newPassword)
    IS->>PG: UPDATE identity.user SET password_hash=newHash WHERE id=JWT.sub

    IS-->>A: success
    A-->>C: 200 { data: { message: "Local password linked" } }
```
