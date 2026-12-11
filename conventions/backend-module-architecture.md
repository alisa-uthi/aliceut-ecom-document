# Module Architecture

**Status:** Complete
**Source of truth:** [architecture-overview §10](../architecture-overview.md), [BRD v1.4](../phase-1/requirements/BRD.md)
**Layout:** one NestJS app per domain, in the `aliceut-ecom-backend` monorepo. This replaces the module tiers and the single `apps/workers` process this document used to describe; see [ADR-0038](../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md). The backend repo's `CLAUDE.md` ("Where code goes") is the short form of §1–§3 and §10 and must agree with them.

---

## Summary

| Section | Description |
|---------|-------------|
| [1. Repository structure](#1-repository-structure) | Monorepo layout: one app per domain, `apps/api`, `apps/outbox-relay`, and the shared libs |
| [2. Domain app layout](#2-module-tiers) | The folders inside `apps/<domain>/src` and what goes in each |
| [3. Dependency rules](#3-layer-dependency-rules) | Allowed and forbidden imports, enforced by ESLint |
| [4. CQRS-lite pattern](#4-cqrs-lite-pattern) | Query and command classes with plain handlers, no `@nestjs/cqrs` |
| [5. Persistence and repositories](#5-repository-interface-pattern) | `persistence/`, raw SQL through `DataSource`, when a port is allowed |
| [6. Outbox integration pattern](#6-outbox-integration-pattern) | Transactional outbox writes in the same transaction as the change |
| [7. Cross-domain rules](#7-module-dependency-rules) | Cross-domain access: `libs/contracts` interfaces and Kafka |
| [8. OpenAPI contract generation](#8-openapi-contract-generation) | Swagger generation pipeline to the Angular client |
| [8.1. API versioning](#81-api-versioning) | URI versioning with `VersioningType.URI` |
| [9. The API composition root](#9-module-wiring-in-the-api-composition-root) | `AppModule` imports and the shared bootstrap |
| [10. Entry points](#10-workers-composition-root) | Schedulers, the consumer entry and the outbox relay: one image each |
| [11. Shared libraries](#11-shared-library-libsshared) | `libs/shared`, `libs/platform`, `libs/integrations`, `libs/contracts` |
| [12. Elasticsearch index design](#12-elasticsearch-index-design) | Index ownership and the rules over the `products` mapping |
| [13. \[DESIGN DECISIONS\]](#13-design-decisions) | Architectural choices with rationale |

<a id="1-repository-structure"></a>
## 1. Repository structure

```
aliceut-ecom-backend/
├── apps/
│   ├── api/                          The one HTTP image: global guards, filters, OpenAPI, health. Mounts each domain's http/ module
│   ├── outbox-relay/                 The single outbox relay, for every domain's rows (not per domain)
│   ├── pricing/                      Domain app: http/, schedulers/fx-refresh/, persistence/, domain/, config/
│   ├── search/                       Domain app: http/, consumers/, index/, writer/, config/
│   └── <domain>/                     catalog, orders, inventory, cart, identity, seller, admin, notifications: created when built
├── libs/
│   ├── shared/                       Technical primitives: errors, money, logging, pagination, guards, bootstrapEntry()
│   ├── platform/                     Outbox, idempotency, health, metrics, the consumer runtime, the scheduler job lock
│   ├── integrations/                 Adapters to external systems, one folder per provider
│   └── contracts/                    Avro schemas, generated event types, cross-domain interfaces, OpenAPI JSON
├── migrations/phase-1/               Raw-SQL migrations (see database-migrations.md)
├── tools/                            CI scripts, boundary-lint tests, Avro and OpenAPI generators
└── Dockerfile, docker-compose.yml    One Dockerfile; compose selects an entry with a build arg
```

**Built today:** `apps/api`, `apps/outbox-relay`, `apps/pricing`, `apps/search`. The other eight domains of the Phase 1 inventory ([module inventory](../phase-1/technical-design/backend-module-architecture.md#module-summary-table)) have no code yet. Each is created as `apps/<domain>` when it is built, and its name is then added to the lint patterns in `eslint.config.mjs`.

**Processes and images.** Every runtime process is one image built from the one `Dockerfile` (`--target entry --build-arg ENTRY_IMAGE=<image>`), discovered from the file tree by `tools/ci/list-entries.mjs`:

| Entry file | Image | What it runs |
|------------|-------|--------------|
| `apps/api/src/main.ts` | `api` | Every domain's HTTP controllers |
| `apps/outbox-relay/src/main.ts` | `outbox-relay` | The outbox relay, for all domains |
| `apps/<domain>/src/schedulers/<job>/main.ts` | `<domain>-<job>` (today `pricing-fx-refresh`) | One scheduled job |
| `apps/<domain>/src/consumers/main.ts` | `<domain>-consumer` (today `search-consumer`) | One Kafka consumer group, chosen by `CONSUMER_GROUP` |

Every process reads its listen port from the single env var `PORT`, serves `GET /api/v1/health`, and exposes metrics outside the API prefix. The names and local ports of the entries live in `PORTS` in `tools/ci/list-entries.mjs`; a new entry without one fails discovery and CI. See §10 for how each kind of entry is built.

---

<a id="2-module-tiers"></a><a id="2-domain-app-layout"></a>
## 2. Domain app layout

The old three-tier classification (full hexagonal, simplified service, thin) and its `domain/` → `application/` → `infrastructure/` layering are retired. Every domain app has the same folders, and a folder is created only when the domain needs it:

```
apps/<domain>/src/
├── http/<feature>/        controller, dto, service or handler. No main.ts: apps/api mounts it
├── http/index.ts          exports <Domain>HttpModule, the only file apps/api imports
├── schedulers/<job>/      one folder per cron job, with its own main.ts (own image)
├── consumers/main.ts      the one consumer entry (image <domain>-consumer)
├── consumers/registry.ts  the list of consumer groups
├── consumers/<topic>/     <topic>.consumer.ts: group id, topic and handler. No main.ts
├── persistence/           TypeORM entities or raw-SQL repository, shared inside the domain
├── domain/                pure logic only: no NestJS, TypeORM or class-validator imports
└── config/                env schema shared by the domain's entries
```

Which file do I touch?

| Task | Where |
|------|-------|
| New endpoint | `apps/<domain>/src/http/<feature>/` |
| New cron job | `apps/<domain>/src/schedulers/<job>/`, with its own `main.ts` and its own `bootstrapEntry()` call |
| New Kafka consumer group | `apps/<domain>/src/consumers/<topic>/<topic>.consumer.ts` plus one line in `consumers/registry.ts` |
| New table or column | A raw-SQL migration plus the entity or repository in `persistence/` |
| New event | An Avro schema in `libs/contracts`, written through the outbox from `persistence/` |
| New external-system adapter | `libs/integrations/<provider>/` with an `index.ts`; domain logic built on it stays in the domain app |

Two real examples:

```
apps/pricing/src/                          apps/search/src/
├── http/                                  ├── http/
│   ├── effective-price/                   │   ├── search/          controller, dto, query builder,
│   │   ├── dto/                           │   │                    service, Elasticsearch search client
│   │   ├── pricing.controller.ts          │   ├── search-http.module.ts
│   │   └── get-effective-price.handler.ts │   └── index.ts
│   ├── display-rate/                      ├── consumers/
│   ├── pricing-http.module.ts             │   ├── main.ts, registry.ts
│   └── index.ts                           │   ├── search-consumer.ts, search-consumer.module.ts
├── schedulers/fx-refresh/                 │   └── <topic>/<topic>.consumer.ts   (one folder per group)
│   ├── main.ts, fx-refresh.module.ts      ├── index/    products index mapping, start-up check, lock
│   ├── fx-rate.scheduler.ts               ├── writer/   product index writer, Painless scripts
│   └── refresh-fx-rates.handler.ts        ├── config/, database/, health/
├── persistence/  raw-SQL repository       └── testing/  fake writer, event fixtures
├── domain/       price resolver, FX pairs
└── config/
```

**Each app owns its entry points' wiring.** A domain's `config/` holds the env schema its entries share; each entry builds its own root module (its config, logger, health, DataSource, metrics). The things every entry needs, `bootstrapEntry()`, the health module and the metrics route, come from `libs/shared` and `libs/platform` (§10, §11).

**Duplication across consumer folders is intended.** Each `consumers/<topic>/` owns its handler. Two handlers that differ by one boolean (`seller-suspended` and `seller-reinstated`) stay two files, so a change to one consumer never touches another. Only the wiring is shared, through the registry.

**Repository interfaces and NFR-18.** NFR-18 was amended on 2026-12-12 to match this layout: database access is confined to each domain's `persistence/` folder, `domain/` is framework-free, and a repository interface exists only where a test needs a fake (§5). The BRD no longer refers to module tiers.

---

<a id="3-layer-dependency-rules"></a>
## 3. Dependency rules

ESLint `no-restricted-imports` enforces these, and `tools/lint-boundaries.spec.ts` has a fixture proving each ban fires.

```
apps/api ──────► <domain>/http/index.ts   (the barrel only: no deep imports)

http, schedulers, consumers ──► persistence ──► domain (pure)
            │
            └──► libs/shared, libs/platform, libs/integrations, libs/contracts
```

Allowed:
- `http/`, `schedulers/` and `consumers/` use `persistence/` and `domain/` of their own app.
- Any app imports `libs/shared`, `libs/platform`, `libs/integrations` and `libs/contracts`. A lib's public surface is its `index.ts` (or its provider's `index.ts`, for integrations).
- `apps/api` imports each domain only through `http/index.ts`.

Forbidden:
- A domain app importing another domain app. Cross-domain calls go through an interface in `libs/contracts` (§7) or through Kafka events.
- Any `libs/*` importing `apps/*`.
- `domain/` importing anything from a framework (NestJS, TypeORM, class-validator). It stays pure and unit-testable.
- A domain app importing another domain's lib. Domains share only `libs/shared`, `libs/platform`, `libs/integrations` and `libs/contracts`.
- `libs/integrations` importing `libs/platform` or `apps/*`, one provider importing another, or any code outside the lib importing `@lib/integrations/_http` or a deep provider path (§11).

Schemas: one shared Postgres instance, one schema per domain, and no cross-schema joins or foreign keys in application code.

---

<a id="4-cqrs-lite-pattern"></a>
## 4. CQRS-lite pattern

Queries and commands are plain classes; handlers are plain `@Injectable()` classes with one `execute` method. There is no CQRS library and no bus: a controller (or a service wrapping it) calls the handler directly, so the pattern stays extractable later. A handler lives next to the feature that calls it.

```typescript
// apps/pricing/src/http/effective-price/get-effective-price.handler.ts
export class GetEffectivePriceQuery {
  constructor(public readonly offerId: string, public readonly currency: string) {}
}

@Injectable()
export class GetEffectivePriceHandler {
  constructor(
    @Inject(PRICING_REPOSITORY) private readonly repository: IPricingRepository,
    @Inject(PRICING_OPTIONS) private readonly options: PricingOptions,
    @Inject(PRICING_CLOCK) private readonly clock: PricingClock,
  ) {}

  async execute(query: GetEffectivePriceQuery): Promise<EffectivePrice> {
    const offer = isUuid(query.offerId) ? await this.repository.findOffer(query.offerId) : null;
    if (offer === null || offer.status !== 'ACTIVE') throw new OfferNotFoundError(query.offerId);
    // ... resolve the live price in domain/ (pure), render money with Money.toWire(scale)
  }
}
```

A command handler is the same shape: it writes through the repository and, when the change propagates, appends an outbox row in the same transaction (§6). Pure rules (price resolution, FX pair derivation) are functions in `domain/` that the handler calls.

---

<a id="5-repository-interface-pattern"></a>
## 5. Persistence and repositories

`persistence/` holds the domain's database access, and nothing outside the domain imports it.

**No repository interface or port unless a test needs a fake.** Without that need, inject the TypeORM repository (or the `DataSource`) directly. When a handler's unit test does need a fake, define the interface and an injection token in `domain/repositories/`, keep TypeORM types out of the interface, and bind the implementation in the app's http module. `apps/pricing` does this for `IPricingRepository`:

```typescript
// apps/pricing/src/http/pricing-http.module.ts
providers: [
  { provide: PRICING_REPOSITORY, useClass: PricingTypeOrmRepository },
  GetEffectivePriceHandler,
  // ...
]
```

**Raw SQL through `DataSource`.** The schema comes from the raw-SQL migrations alone (`synchronize` is `false`). Each process's `DatabaseModule` provides one `DataSource` with `entities: []`, so a repository names its tables in explicit SQL, and `NUMERIC` columns arrive as strings. `numericStringTransformer` in `libs/shared` is for the cases that do use an entity. Each process sets `applicationName`, a bounded pool, and per-session `statement_timeout` and `idle_in_transaction_session_timeout`, so one hung statement cannot hold a pooled connection or a lock.

**One transaction, one schema's rows plus the outbox row.** A write that must propagate runs inside `dataSource.transaction(async (manager) => ...)` and passes `manager` to `OutboxService.append` (§6).

---

<a id="6-outbox-integration-pattern"></a>
## 6. Outbox integration pattern

Every domain state change that must propagate externally writes to `platform.outbox_event` inside the **same PostgreSQL transaction** as the domain change. Nothing in application code publishes to Kafka; only the outbox relay does.

`OutboxService` (`libs/platform`, injected by the `OUTBOX_SERVICE` token) takes the caller's open transaction. It has no variant that opens its own transaction, and an append without one is refused:

```typescript
// apps/pricing/src/persistence/pricing.typeorm-repository.ts
return this.dataSource.transaction(async (manager: EntityManager) => {
  for (const pair of pairs) {
    await manager.query(UPSERT_FX_RATE, [pair.base, pair.quote, pair.rate, asOf, provider]);
  }
  for (const event of events) {
    await this.outbox.append(event, manager);   // same transaction
  }
  return true;
});
```

A `DomainEvent` carries `aggregateType`, `aggregateId` (the Kafka partition key), `topic`, `eventType`, `eventVersion` and `payload`; `correlationId` and `occurredAt` default to the current correlation id and now. The service inserts every NOT NULL column explicitly (there is no entity class) with `publication_status = 'PENDING'`. The Avro schema for the topic is in `libs/contracts/avro`, and `libs/contracts` holds the generated payload types.

**The relay is its own app, `apps/outbox-relay`**, one image for every domain's rows. It polls `platform.outbox_event WHERE publication_status = 'PENDING'`, serialises to Avro through the Schema Registry client, publishes to Kafka and marks the row `PUBLISHED`. It holds a Postgres advisory lock, so a second replica only idles, and it never republishes a row already marked `PUBLISHED`. The relay code lives in `libs/platform` (entry `@lib/platform/relay`); no other app hosts one.

**Consumers dedupe on `event_id`.** `handleOnce` and the processed-event store in `libs/platform` check `(consumer_group, event_id)`, run the side effect, then record it, and skip a redelivery; a failed side effect writes no row, so a dead-letter replay is not skipped. Offsets commit after the side effect, and each group has its own dead-letter topic ([kafka-events.md](kafka-events.md)).

---

<a id="7-module-dependency-rules"></a>
## 7. Cross-domain rules

A domain app never imports another domain app, and never reads another schema's tables from application code except where the ERD permits it ([data-model-erd.md](../phase-1/technical-design/data-model-erd.md), section 6); pricing's read of `catalog.offer.native_currency_code` is one. Everything else goes through one of two channels:

| Need | Allowed approach |
|------|------------------|
| Domain A needs data or a decision owned by domain B, now | An interface and injection token in `libs/contracts`. Domain B's http module provides it, and `apps/api` binds it in-process. Example: `PRICING_DISPLAY_RATE_READER`, provided by `apps/pricing` and consumed by `apps/search`'s http module |
| Domain A needs to react to domain B's state change | Subscribe to B's Kafka topic from A's own consumer entry |
| Search needs product data | Consume `product.changed` and `offer.changed` events |
| A domain needs an external API | A port in `libs/contracts`, implemented by an adapter in `libs/integrations` (§11). Example: `FxRateProvider`, implemented by the `open-er-api` adapter |
| Checkout needs price and stock | Synchronous calls to the owning domain's interface; the order snapshots the result into `FulfillmentItem` and never re-derives it |

A cross-domain interface exposes methods and view types only: no entity, repository, table name or SQL. The provider's module exports the token, not the class behind it.

The synchronous calls exist where the other side must be atomic or authoritative at that moment (stock reservation at checkout, the currency scale for rendering money). They are seams, recorded in §13, that become a saga or a Kafka-published read model if a domain is ever extracted.

---

<a id="8-openapi-contract-generation"></a>
## 8. OpenAPI contract generation

```
NestJS controllers (with @ApiOperation, @ApiResponse, @ApiTags, @ApiBearerAuth)
    +
Transport DTOs (with @ApiProperty decorators)
    │
    ▼
SwaggerModule.createDocument()  (apps/api/src/openapi/)
    │
    ▼
libs/contracts/openapi/aliceut-v1.json   (committed, CI-verified)
    │
    ▼
openapi-generator-cli (typescript-angular)
    │
    ▼
aliceut-ecom-frontend/libs/api-client/   (generated, do not edit manually)
```

### OpenAPI tagging conventions
Every controller method is tagged by its module:
```typescript
@ApiTags('Identity')
@Controller('auth')
export class AuthController { ... }
```

### OperationId conventions
Format: `<Module>_<verb><Resource>` → `Identity_register`, `Orders_placeOrder`, `Seller_createOffer`  
These become generated Angular service method names: `identityService.register(...)`, `ordersService.placeOrder(...)`.

### CI enforcement
A CI step runs `SwaggerModule.createDocument()` in a test environment and diffs against the committed `aliceut-v1.json`. A diff → build failure. This prevents undocumented API drift.

A second CI step runs `openapi-generator-cli` and diffs the generated Angular client against `libs/api-client/` in `aliceut-ecom-frontend/`. A diff → build failure.

---

<a id="81-api-versioning"></a>
## 8.1. API versioning

URI versioning via NestJS built-in `VersioningType.URI`. All routes served under `/api/v{N}/...`.

### Bootstrap setup

```typescript
// main.ts
import { VersioningType } from '@nestjs/common';

app.setGlobalPrefix('api');
app.enableVersioning({
  type: VersioningType.URI,
  defaultVersion: '1',   // controllers without @Version() are treated as v1
});
```

`defaultVersion: '1'` means existing controllers need no annotation for V1 — add `@Version('2')` only when introducing a breaking change.

### Controller convention

Version at the controller class level (not per-method) unless surgically bumping one endpoint:

```typescript
// no annotation needed for v1
@ApiTags('Identity')
@Controller('auth')                         // served at /api/v1/auth/*
export class AuthController { ... }

// When introducing a breaking v2 variant, add a new controller file:
@ApiTags('Identity')
@Controller({ path: 'auth', version: '2' }) // served at /api/v2/auth/*
export class AuthV2Controller { ... }
```

Wire both controllers in the same NestJS module. Old `AuthController` continues unchanged.

### OpenAPI impact

`SwaggerModule.createDocument()` picks up the version segment automatically — `/api/v1/auth/login` appears in the generated spec. As long as only V1 exists, `aliceut-v1.json` is the committed spec. When V2 endpoints are introduced, generate a combined spec (all versions in one document) and rename the file to `aliceut-api.json`.

Swagger UI endpoint: `api/docs` (no version prefix — serves all versions).

### Rules
- Never bake a version into `setGlobalPrefix` (the old `api/v1` approach makes all routes always v1 and version bumping requires renaming the prefix).
- Do not use Header or Media-Type versioning — URI versioning is visible in logs, CDN rules, and client code.
- A new controller version requires a new DTO file (e.g. `register-user-v2.dto.ts`) — never mutate a v1 DTO shape.

---

<a id="9-module-wiring-in-the-api-composition-root"></a>
## 9. The API composition root

`apps/api/src/app.module.ts` imports shared infrastructure and each domain's HTTP module:

```typescript
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true, envFilePath: API_ENV_FILE_PATHS, validationSchema: apiEnvSchema, validationOptions: API_ENV_VALIDATION_OPTIONS }),
    AppLoggerModule.forRoot(),
    DatabaseModule,                  // the API's one DataSource: global, no entities
    HealthModule.forApi(),
    MetricsModule,
    PricingHttpModule,
    SearchHttpModule.register({ displayRates: [PricingHttpModule] }),
  ],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer.apply(CorrelationMiddleware).forRoutes('*path');
  }
}
```

A new domain's `http/index.ts` is imported here and nowhere else in `apps/api`. A cross-domain token (`displayRates`) is passed at registration, so the consuming module does not import the provider's app.

The bootstrap (`apps/api/src/main.ts`) builds the app and applies the configuration every HTTP process shares, from `libs/shared`:

- `configureObservability`: the pino logger and correlation handling.
- `configureApp`: global prefix `api`, URI versioning with default version `1`, the global validation pipe, the global exception filter, and CORS (`Content-Type`, `Authorization`, `X-Correlation-ID` and `Idempotency-Key` allowed; `X-Correlation-ID` exposed, so a browser on another origin can read it, [observability.md §4](observability.md)).
- `mountMetricsRoute`: the metrics route, outside the prefix and the version.
- Swagger UI at `api/docs`, outside production only; the committed `libs/contracts/openapi/aliceut-v1.json` is generated separately (§8).
- `enableShutdownHooks()`, then `listen(PORT)`.

The API consumes no Kafka topic and runs no scheduled job. It writes outbox rows and serves HTTP.

---

<a id="10-workers-composition-root"></a><a id="10-entry-points"></a>
## 10. Entry points

There is no `apps/workers`. A scheduler, a consumer group and the outbox relay are each their own process and image, so a failure or a scale-out of one never touches another. Every entry calls `bootstrapEntry()` from `libs/shared`, which sets up the buffered logger, observability, the global app configuration, the metrics route, shutdown hooks and `listen(PORT)`. A process serves HTTP only for `GET /api/v1/health` and its metrics route; what the health endpoint reports is in [api-design/health.md](../phase-1/technical-design/api-design/health.md).

| Entry | Root module builds |
|-------|--------------------|
| `apps/<domain>/src/schedulers/<job>/main.ts` | Config, logger, `HealthModule`, the domain `DataSource`, the job's module |
| `apps/<domain>/src/consumers/main.ts` | The consumer module for the chosen group: config, logger, `HealthModule.forConsumer()`, `DataSource`, `KafkaConsumerModule`, consumer metrics |
| `apps/outbox-relay/src/main.ts` | Config, logger, `HealthModule.forRelay()`, `DataSource`, `OutboxRelayModule`, metrics |

**Schedulers.** A job's cron expression comes from env, so the scheduler registers it from `onModuleInit` (`CronJob.from` plus `SchedulerRegistry`) rather than with a `@Cron()` decorator, whose argument is fixed when the class loads. Each run takes a Postgres advisory lock (`JobLock`, `@lib/platform/scheduler`), and `JobRegistry` records ticks for the health report. The lock is not the only guard for a job that sends or emits ([ADR-0029](../decisions/0029-scheduled-jobs-do-not-rely-on-the-lock-alone.md)). `assertDistinctJobLocks` rejects two jobs sharing a lock key. A job reaches other domains' data through a `libs/contracts` interface, not by reading their tables.

**Consumers.** The runtime (envelope decoder, dedupe, retry, dead-letter sink, the kafkajs group consumer) is `@lib/platform/consumer`, shared by every domain. A domain contributes `consumers/<topic>/<topic>.consumer.ts`, built with its own helper (`defineSearchConsumer(group, topic, handler)` in search), and one line in `consumers/registry.ts`. The single `consumers/main.ts` reads `CONSUMER_GROUP` (for example `search.offer-changed`), looks the group up in the registry, builds that group's root module and calls `bootstrapEntry`. An unknown name fails at start and lists the valid ones. The image is one per domain (`search-consumer`); compose runs one container per group, each with its own `CONSUMER_GROUP`.

**Outbox relay.** See §6. It is a single app, unfiltered and not per domain.

**Adding an entry.**
1. Create its `main.ts` (a scheduler) or its consumer folder and registry line (a consumer).
2. Add the entry's name and port to `PORTS` in `tools/ci/list-entries.mjs`, or discovery throws and CI fails.
3. Add a compose service with its build args and runtime env (for a consumer, copy a sibling and change `container_name`, `SERVICE_NAME` and `CONSUMER_GROUP`) and a Prometheus scrape job; see [docker-compose-topology.md](../phase-1/technical-design/docker-compose-topology.md).
4. CI builds an image for it automatically (`images-check`).

---

<a id="11-shared-library-libsshared"></a>
## 11. Shared libraries

The shared code is in these libs. All of them are technical: none holds a domain entity or business rule, and none imports an app.

### `libs/shared`

| Sub-package | Contents |
|-------------|----------|
| `money` | `Money` value object over `decimal.js`, rendering through `toWire(scale)` |
| `errors` | `AppError`, the shared error classes and their status map, the error envelope |
| `logger` | Pino setup, correlation id (AsyncLocalStorage and middleware), log sanitiser, logging interceptor |
| `pagination` | Cursor encode and decode, `CursorPage<T>`, the pagination query DTO |
| `uuid` | The UUID v7 generator. The folder is named `uuid`, not `uuidv7`, so adopting a newer version changes only this one file |
| `guards`, `decorators` | `RolesGuard`, `EmailVerifiedGuard`, `SellerApprovedGuard`, `SellerNotSuspendedGuard`, the JWT claims types and the revocation-store port; `@Roles()`, `@CurrentUser()`, `@SkipJwtAuth()`, `@ApiMoney()`. The JWT authentication guard itself is not built yet and arrives with `identity` |
| `http`, `bootstrap` | `configureApp`, `configureObservability`, the global exception filter, `joinUrl`, and `bootstrapEntry()` |
| `validation`, `openapi`, `persistence` | The global validation pipe, OpenAPI helper DTOs and the module tag, `numericStringTransformer` |

### `libs/platform`

Runtime infrastructure every process may need: the outbox (`OutboxService`, the relay store), idempotency (`handleOnce`, the processed-event store), health, metrics, and the generic Kafka consumer runtime. The relay, scheduler and consumer parts are separate entry points (`@lib/platform/relay`, `@lib/platform/scheduler`, `@lib/platform/consumer`) kept off the main barrel, so an app that runs no cron job or consumer never loads them.

### `libs/integrations`

Adapters to external systems, one folder per provider, each with a public `index.ts` and imported as `@lib/integrations/<provider>`. The internal `_http/` helper is not importable from outside the lib. Today:

| Provider | What it is | Used by |
|----------|-----------|---------|
| `open-er-api` | open.er-api.com USD rates; implements `FxRateProvider` from `libs/contracts` | `apps/pricing` fx-refresh |
| `elasticsearch` | The generic Elasticsearch HTTP transport and index admin, with no product logic | `apps/search` |

Rules: the lib imports only `libs/shared` and `libs/contracts`; providers never import each other; it never reads `process.env` (each adapter takes its options through a token, so each app owns its env schema); and a domain depends on the port in `libs/contracts`, not on the vendor, so swapping a vendor touches one folder and one module binding. A new adapter that more than one domain could call belongs here; domain logic built on it stays in the domain app.

### `libs/contracts`

Avro schemas (`.avsc`), the generated payload types, the event envelope, the committed OpenAPI JSON, and the cross-domain interfaces and tokens (`PRICING_DISPLAY_RATE_READER`, `FX_RATE_PROVIDER`, the search ports). It is the boundary lib: it imports no domain app.

---

<a id="12-elasticsearch-index-design"></a>
## 12. Elasticsearch index design

The search module owns one index: `products`.

**The mapping is not defined here.** Field names, types and the query strategy belong to [api-design/search.md § Index Mapping](../phase-1/technical-design/api-design/search.md#index-mapping), which owns them alongside the endpoints that query the index and the consumers that write it. A second copy of a mapping is a copy that will disagree with the one Elasticsearch was created from.

Three rules over that mapping are conventions rather than phase-1 choices, and they hold whatever the field list becomes:

- **The mapping is explicit, and the index is created before any consumer writes to it.** Dynamic mapping types the first price it sees as `float`, which breaks FR-P-04 on the first sort or range filter.
- **No arithmetic is ever performed on an indexed monetary value.** Whatever storage type the index uses for amounts, it is a storage and comparison type only: values are read back and re-rendered with `decimal.js`, and API responses serialize them as strings (FR-P-04a, FR-P-04b).
- **The index is written only by Kafka consumers**, never from an API request handler (FR-P-10). A read path that repairs a stale document on the fly is a synchronous write in disguise.

**Where the code lives** ([ADR-0038](../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)). The generic Elasticsearch transport and index admin (HTTP client, error mapping) are in `libs/integrations/elasticsearch`, because any domain may need an Elasticsearch client. Everything that knows the `products` document is in `apps/search`: the mapping and start-up check (`index/`), the product writer and its Painless scripts (`writer/`), the product search client and query builder (`http/search/`). The port types the rest of the system sees are in `libs/contracts/src/search`.

---

<a id="13-design-decisions"></a>
## 13. [DESIGN DECISIONS]

- **[DESIGN DECISION]** URI versioning via `VersioningType.URI` with `defaultVersion: '1'`. `setGlobalPrefix` carries only `'api'` — version segment is injected by NestJS. Reason: baking version into the prefix locks all routes to one version forever; URI versioning lets individual controllers bump independently without touching bootstrap.
- **[DESIGN DECISION]** No `@nestjs/cqrs` dependency in V1. Commands and queries are plain handler classes called by the controller or its service. Removes a framework dependency while retaining the pattern's clarity.
- **[DESIGN DECISION]** TypeORM `synchronize: false` always. Raw SQL migrations are the only schema change mechanism — stored in `migrations/phase-N/` in the `aliceut-ecom-backend` repo and applied via the TypeORM CLI through the `db-migrate.yml` GitHub Actions workflow (`workflow_dispatch`). See [conventions/database-migrations.md](database-migrations.md).
- **[DESIGN DECISION]** One NestJS app per domain, and one image per scheduler, consumer entry and outbox relay; HTTP for every domain is the single `api` image. Reason: a scheduler or consumer can fail, scale and deploy without touching another, while HTTP stays one cheap process. This replaces the module tiers and the single `workers` process (the backend repo's `CLAUDE.md`).
- **[DESIGN DECISION]** A domain's consumers run from one image, selected by `CONSUMER_GROUP` and looked up in a registry, with one container per group; handlers stay duplicated per folder ([ADR-0038](../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)). Reason: the wiring was identical in every consumer folder, while handlers are the part that must stay independent.
- **[DESIGN DECISION]** External-system adapters live in `libs/integrations`, one folder per provider, behind ports in `libs/contracts`; the generic Elasticsearch transport is there and the product-specific code is in `apps/search` ([ADR-0038](../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)). Reason: more than one domain can call the same external API, so an adapter must not belong to the first domain that used it.
- **[DESIGN DECISION]** There are two deliberate cross-domain synchronous seams, each documented as a composition-flow seam rather than an architecture leak: (1) checkout reads price and stock through the owning domain's interface, and the stock reservation is atomic with order creation, not eventually consistent; (2) any domain that renders a monetary amount asks pricing, through its interface, for the currency's `minor_unit_scale`, because the pricing schema owns the authoritative table and no other domain reads it directly (sole-writer rule). Checkout to inventory becomes a two-phase reservation and saga when inventory is extracted; a domain's call to pricing becomes a pricing-published read model when pricing is extracted or the coupling proves unwelcome.
- **[DESIGN DECISION]** `libs/contracts/` holds Avro schemas (`.avsc` files), generated Avro TypeScript types, the OpenAPI JSON and the cross-domain interfaces. It is the boundary lib and never depends on a domain app. Every app may import from it.
