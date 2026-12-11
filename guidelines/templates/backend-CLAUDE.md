# CLAUDE.md — aliceut-ecom-backend

> Copy this file to the root of `aliceut-ecom-backend/` as `CLAUDE.md` on first clone.
> Full conventions live in sibling repo `../aliceut-ecom-document/`. Read them before proposing architectural changes.

---

## Repo identity

NestJS 11+ monorepo (Nx), one app per domain. Phase 1. One shared HTTP API image (`apps/api`) mounts every domain's `http/` module; each scheduler, Kafka consumer and outbox relay is its own entry point and its own image. Shared code lives only in `libs/shared`, `libs/platform`, `libs/integrations` and `libs/contracts`.

> Migration in progress: `pricing` and `search` are already domain apps (`apps/pricing`, `apps/search`), and the outbox relay is `apps/outbox-relay`. The other domains (catalog, orders, inventory, cart, identity, seller, admin, notifications) have no code yet: each is created as `apps/<domain>` when it is built, and its name is then added to the lint patterns in `eslint.config.mjs` (`DOMAIN_MODULES_PATTERN`, `DOMAIN_LIB_BARRELS_PATTERN`).

## Stack (BRD §12 — the choices currently in force; change one by amending the BRD)

| Layer | Technology |
|-------|-----------|
| Framework | NestJS 11+ |
| Primary DB | PostgreSQL — TypeORM, `synchronize: false`, raw-SQL migrations only |
| Document DB | MongoDB — audit/activity append-only data only |
| Cache | Redis |
| Object storage | MinIO |
| Search | Elasticsearch single-node — updated async from Kafka, never sync |
| Event bus | Apache Kafka + Confluent Schema Registry (Avro, BACKWARD compat) |
| Auth | Passport.js (local + Google + Facebook) + JWT refresh rotation |
| Money | `decimal.js` — never JS `number` for monetary math |
| Deploy | docker-compose (V1) |

---

## Where code goes (app per domain)

The module tiers and the `domain/` → `application/` → `infrastructure/` layering in the sibling doc repo (`conventions/backend-module-architecture.md`) are **superseded** by this section. Where they disagree, this file wins.

```
apps/<domain>/src/
  http/<feature>/            controller, dto, service. No main.ts: apps/api mounts it.
  http/index.ts              exports <Domain>HttpModule, the only thing apps/api imports
  schedulers/<job>/          one folder per cron job, with its own main.ts (own image)
  consumers/main.ts          the ONE consumer entry (image <domain>-consumer); CONSUMER_GROUP picks the group
  consumers/<topic>/         one folder per Kafka topic or group: <topic>.consumer.ts (group, topic, handler); no main.ts
  persistence/               TypeORM entities and repository, shared inside the domain
  domain/                    pure logic only, no framework imports
  config/                    env schema shared by the domain's entries
apps/api/                    composition root: global guards, filters, OpenAPI, health. One image, one port.
apps/outbox-relay/           the single outbox relay image: one relay for every domain's outbox rows (not per domain)
libs/shared/                 errors, money, logging, pagination, guards, bootstrapEntry()
libs/platform/               outbox, idempotency, health, metrics; entry points @lib/platform/relay, @lib/platform/scheduler and @lib/platform/consumer (the generic Kafka consumer runtime)
libs/integrations/           adapters to external systems, one folder per provider (open-er-api, elasticsearch); import `@lib/integrations/<provider>` only (see libs/integrations/README.md)
libs/contracts/              Avro schemas, generated event types, cross-domain interfaces
```

Which file do I touch?
- New endpoint: `apps/<domain>/src/http/<feature>/`.
- New cron job: `apps/<domain>/src/schedulers/<job>/` (own `main.ts`, own `bootstrapEntry()` call).
- New Kafka consumer: `apps/<domain>/src/consumers/<topic>/<topic>.consumer.ts`, registered in `consumers/registry.ts` (no per-topic `main.ts`).
- New table or column: a raw-SQL migration plus the entity or repository in `persistence/`.
- New event: Avro schema in `libs/contracts`, written through the outbox from `persistence/`.
- New external-system adapter (a third-party API or generic transport): `libs/integrations/<provider>/` with an `index.ts` barrel. Product or domain logic built on it stays in the domain app.

Rules (ESLint `no-restricted-imports` enforces them; `tools/lint-boundaries.spec.ts` proves each ban fires):
- Domain apps never import each other, and `libs/*` never imports `apps/*`. Cross-domain calls go through an interface in `libs/contracts` (the API process binds it in-process) or through Kafka events.
- `apps/api` may import only each domain's `http/index.ts` barrel. No deep imports.
- A domain app may not import another domain's lib. Domains share only `libs/shared`, `libs/platform`, `libs/integrations` and `libs/contracts`.
- `libs/integrations` may import only `libs/shared` and `libs/contracts` (never `libs/platform` or `apps/*`). Providers never import each other; they share only the internal `_http/` helper, which nothing outside the lib may import. Consumers import `@lib/integrations/<provider>` only, no deep paths. Domains reach an external API through a port in `libs/contracts` that the adapter implements.
- `domain/` has **zero** framework imports: no NestJS, no TypeORM, no class-validator. It stays pure and unit-testable.
- No repository interface or port unless a test needs a fake. Otherwise inject the TypeORM repository directly.
- One image per scheduler and consumer entry; HTTP for all domains is the single `api` image; the outbox relay is the single `outbox-relay` image (`apps/outbox-relay`), unfiltered and not per domain.
- Database: one shared Postgres instance, one schema per domain, no cross-schema joins or foreign keys.
- Checkout reads price and stock through sync calls to the owning domain; the order snapshots the result into `FulfillmentItem`.
- Auth: every app validates the JWT itself with the `libs/shared` guards.

Entry points and images:
- Add an entry by creating its `main.ts`: `apps/<domain>/src/schedulers/<job>/main.ts`, `consumers/main.ts` (there is no per-domain `outbox/` entry). The relay is the exception: it is the app `apps/outbox-relay` (one `main.ts` at the app root). It gets an image and a CI `images-check` job automatically. Image names: `<domain>-<job>`, `<domain>-consumer`, e.g. `search-consumer` (`api`, `outbox-relay` and `pricing-fx-refresh` are fixed names). A domain's consumer entry (`consumers/main.ts`) is one image for every group: it reads `CONSUMER_GROUP` (e.g. `search.offer-changed`), looks the group up in the app's `registry.ts` (an unknown name fails at start, listing the valid ones), builds that group's root module and calls `bootstrapEntry`. One container per group, all from the same image.
- `node tools/ci/list-entries.mjs` prints every discovered entry (`--format=matrix` is the CI form). The names and ports of the three fixed entries (`api`, `outbox-relay`, `pricing-fx-refresh`) live in `PORTS`, and the port of each domain consumer image (`search-consumer`) live in `PORTS` in that script.
- One `Dockerfile`: `docker build --target entry --build-arg ENTRY_IMAGE=<image> [--build-arg HEALTH_PORT=<n>] .`. `tools/ci/build-entry.mjs --image=<image>` bundles the entry with esbuild into `dist/entries/<image>/main.js` (first-party code bundled, `node_modules` external and supplied by the production-deps layer) plus `externals.json`, the packages the bundle requires. TypeScript is compiled per file with `ts.transpileModule` (`isolatedModules` on) so Nest decorator metadata is emitted; type checking is `npm run typecheck` (`tsc --noEmit`, run in the `typecheck-and-build` CI job). The image holds only that bundle. CI (`images-check`) builds each image and smoke-checks that every external resolves in it.
- `docker-compose.yml` selects an image with `target:` plus `args:` (`ENTRY_IMAGE`, `HEALTH_PORT`); the `target: api|pricing-fx-refresh|outbox-relay` aliases need the same build args (a bare target fails: `ENTRY_IMAGE` is required); consumer services use `target: entry` directly. A new scheduler or app entry needs a `PORTS` entry (`port`, the local default; every process reads it from the one env var `PORT`) in `tools/ci/list-entries.mjs`; the one consumer image of an app (`search-consumer`) has its own `PORTS` entry. Without the entry discovery throws and CI fails. A new compose service also needs its args and runtime env (for search consumers, copy a service and change `container_name`, `CONSUMER_GROUP` and `SERVICE_NAME`; image, build args and the rest come from the `x-search-consumer` anchors).

---

## Core rules — read before writing any code

### Money (every violation is a PR blocker)

- Storage: `NUMERIC(19,4)` + ISO 4217 currency code column. FX rates: `NUMERIC(19,8)`.
- Arithmetic: `decimal.js` or `Money` value object. No `+`, `*`, `/` on monetary values.
- TypeORM column: `type: 'numeric'` + `numericStringTransformer` — stores as string, reads as string.
- DTO wire format: amounts as **strings** (`"99.99"`), never JSON numbers.
- TypeScript: monetary fields typed `string` at boundaries, `Decimal` inside arithmetic. `number` on a monetary field is a lint error.
- V1 seller currencies: `USD`, `THB`, `JPY`, `SGD` only. Reject anything else at DTO validation.

Full patterns: `../aliceut-ecom-document/conventions/backend-coding-standards.md §3`

### Event-driven writes (transactional outbox)

- Every domain state change that propagates externally (product, offer, inventory, order, KYC, moderation) publishes via outbox.
- The `platform.outbox_event` row is written in the **same Postgres transaction** as the domain change.
- No direct Kafka publish from application code — only the outbox relay (`apps/outbox-relay`) publishes to Kafka.
- Elasticsearch updated **async from Kafka events** — never sync from API handlers.
- Email and in-app notifications driven by Kafka consumers — never inline in handlers.
- Every event must have: `event_id` (UUIDv7), `event_type`, `event_version`, `occurred_at`, `correlation_id`, `payload`.
- Consumers: idempotent (dedupe on `event_id`), at-least-once, commit offset after side-effect, DLQ per consumer group.

Full patterns: `../aliceut-ecom-document/conventions/kafka-events.md`

### Order immutability

`FulfillmentItem` snapshots `unit_price`, `currency`, `tax`, `fx_rate_used_at_capture` at checkout. Never re-derive historical amounts from live FX rates or current `Price` rows.

### Auth

Access token in memory only (frontend responsibility). Refresh token in httpOnly cookie only. `JWT_SECRET` ≥ 32 bytes. Never hardcode tokens or secrets.

Full spec: `../aliceut-ecom-document/conventions/auth-jwt-design.md`

### Pricing model

```
Product → Offer (per seller, one currency) → Price (per price_type)
```

Currency lives on the offer (`catalog.offer.native_currency_code`), not on the price row — a second currency means a second offer. Cart and `FulfillmentItem` reference `Offer`, not `Product`. Never store price on `Product`.

### Prohibited categories

No weapons, drugs, adult content. Moderation keyword blocklist enforced at listing time.

---

## Database migrations

- All schema changes are raw SQL files in `migrations/phase-N/`, sequenced by the TypeORM CLI.
- Three files per migration: `{4-digit-seq}_{description}.ts` (a thin `MigrationInterface` shell) + `.up.sql` + `.down.sql`. The SQL is never expressed as schema-builder calls.
- Never use TypeORM `synchronize: true` — it is `false` in every environment, without exception.
- Test locally: `npm run migration:run`, verify, `npm run migration:revert` (one migration per invocation — there is no jump-to-version).
- Applied via the `db-migrate.yml` GitHub Actions `workflow_dispatch` in this repo — never auto-run on deploy, and never from a container entrypoint.

Full rules: `../aliceut-ecom-document/conventions/database-migrations.md`

---

## Subagent routing

Install: `claude plugin install voltagent/awesome-claude-code-subagents` (one-time per machine).

| Task | Agent |
|------|-------|
| Implement backend feature / fix | `voltagent-core-dev:backend-developer` |
| Docker / Compose changes | `voltagent-infra:docker-expert` |
| CI/CD pipeline changes | `voltagent-infra:devops-engineer` |
| Write integration tests / E2E | `voltagent-qa-sec:qa-expert` |
| Local review before push | `voltagent-qa-sec:code-reviewer` + `voltagent-qa-sec:performance-engineer` (run both in parallel) |
| Auth / KYC / financial code | also add `voltagent-qa-sec:security-auditor` |
| Complex migration / query tuning | also add `voltagent-infra:database-administrator` |

Full guide: `../aliceut-ecom-document/guidelines/claude-code-subagents.md`

---

## Full conventions reference

All paths relative to the sibling `aliceut-ecom-document/` repo:

| Concern | File |
|---------|------|
| Outbox pattern (module tiers and layer rules in this file's "Where code goes" win) | `conventions/backend-module-architecture.md` |
| TypeScript config, ESLint, money patterns, DTOs, errors | `conventions/backend-coding-standards.md` |
| Kafka event envelope, Avro, consumer idempotency, DLQ | `conventions/kafka-events.md` |
| JWT claims, refresh token storage, TTLs | `conventions/auth-jwt-design.md` |
| Raw-SQL migrations via TypeORM CLI, rollback rules | `conventions/database-migrations.md` |
| REST naming, response shapes, pagination, auth guards | `conventions/api-conventions.md` |
| Structured logging, correlation ID | `conventions/observability.md` |
| MongoDB usage rules | `guidelines/development-flow.md §8` |
| MinIO usage rules | `guidelines/development-flow.md §9` |
| Git branching, commits, PR template, releases | `guidelines/git-workflow.md` |
| Test pyramid, coverage thresholds, Jest patterns | `guidelines/testing-guidelines.md` |
| Daily dev workflow, local setup | `guidelines/development-flow.md` |

---

## Pre-merge checklist (compact)

Full checklist: `../aliceut-ecom-document/guidelines/development-flow.md §11`

**Domain layer**
- [ ] No NestJS/TypeORM/class-validator imports inside `domain/`
- [ ] Repository interface exposes no TypeORM types

**Money**
- [ ] No `number` type on any monetary field
- [ ] All arithmetic uses `decimal.js` / `Money` VO
- [ ] JSON responses: monetary fields are strings

**Events**
- [ ] Outbox row written in same transaction as domain change
- [ ] Consumer deduplicates on `event_id`
- [ ] All required envelope fields present

**Security**
- [ ] No hardcoded secrets
- [ ] No stack trace / SQL detail in error responses

**Tests**
- [ ] New API endpoint has Supertest integration test
- [ ] New handler or service has unit tests (happy path + error path)
- [ ] New scheduler has its own `main.ts`, env schema and health/metrics port, and builds as its own image
- [ ] New search consumer group is a `consumers/<topic>/<topic>.consumer.ts` plus one line in `consumers/registry.ts` (it runs from the shared `search-consumer` image via `CONSUMER_GROUP`)
