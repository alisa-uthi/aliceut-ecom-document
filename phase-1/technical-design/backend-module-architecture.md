# Phase 1 — Module Inventory

**Status:** Complete  
**Source of truth:** [conventions/backend-module-architecture.md](../../conventions/backend-module-architecture.md)

Repository layout (app per domain, entries and images, lint boundaries): see the backend repository's `CLAUDE.md` ("Where code goes") and [ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md). Outbox integration, OpenAPI generation and the shared libraries: see [conventions/backend-module-architecture.md](../../conventions/backend-module-architecture.md), where the backend `CLAUDE.md` wins on any disagreement over module tiers and layering.

Topic partition keys, Avro schemas and per-consumer-group side effects: see [kafka-events.md](./kafka-events.md). Tables per Postgres schema: see [data-model-erd.md](./data-model-erd.md#postgresql-schema-map).

---

## Summary

- [Processes](#processes)
- [Module summary table](#module-summary-table)
- [Ownership boundaries](#ownership-boundaries)
- [Scheduled tasks](#scheduled-tasks)
- [Outbox relay and consumer wiring](#outbox-and-consumers)

<a id="processes"></a>
## Processes

The backend (`aliceut-ecom-backend`) is an Nx NestJS monorepo with **one app per domain**: `apps/<domain>/src/{http,schedulers,consumers,persistence,domain,config}`. There is no single `workers` process. The deployable processes are:

- **`api`** (`apps/api`): the one HTTP image. It is the composition root for global guards, filters, OpenAPI and health, and mounts each domain's `http/index.ts` barrel (for example `PricingHttpModule`, `SearchHttpModule`). It writes outbox rows, consumes no Kafka topic and runs no scheduled job.
- **`outbox-relay`** (`apps/outbox-relay`): the single relay image, one relay for every domain's `platform.outbox_event` rows. It is not per domain.
- **One image per scheduler**: `apps/<domain>/src/schedulers/<job>/main.ts`, image `<domain>-<job>`.
- **One consumer image per domain**: `apps/<domain>/src/consumers/main.ts`, image `<domain>-consumer`. The process reads `CONSUMER_GROUP`, looks the group up in `consumers/registry.ts` and fails at start if it is unknown. One container runs per group, all from the one image.

Every process reads its listen port from the env var `PORT` and serves `GET /api/v1/health`. Libraries are `libs/shared` (errors, money, logging, guards), `libs/platform` (outbox, idempotency, health, metrics, the Kafka consumer runtime, the scheduler job lock), `libs/integrations` (external-system adapters, [ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)) and `libs/contracts` (Avro schemas, cross-domain interfaces). Domain apps never import each other; a cross-domain call goes through an interface in `libs/contracts` that the `api` process binds in-process, or through a Kafka event. Layout rules: backend `CLAUDE.md` ("Where code goes"); the module tiers T1/T2/T3 and the `domain/` -> `application/` -> `infrastructure/` layering are retired.

| Process / image | Entry | Status |
|---|---|---|
| `api` | `apps/api` (default port 3000) | Built. Mounts `PricingHttpModule` and `SearchHttpModule`; other domains' http modules are planned. |
| `outbox-relay` | `apps/outbox-relay` (port 3003) | Built. |
| `pricing-fx-refresh` | `apps/pricing/src/schedulers/fx-refresh/` (port 3002) | Built. The only scheduler entry today. |
| `search-consumer` | `apps/search/src/consumers/` (port 3010) | Built. One container per `search.*` group. |
| Other scheduler images (`<domain>-<job>`), see [Scheduled tasks](#scheduled-tasks) | `apps/<domain>/src/schedulers/<job>/` | Planned. |
| `<domain>-consumer` for `inventory`, `orders`, `notifications` | `apps/<domain>/src/consumers/` | Planned, with each domain app. |

Domain apps built today: `pricing`, `search` (plus `api` and `outbox-relay`). Planned, each created as `apps/<domain>` when built: `catalog`, `orders`, `inventory`, `cart`, `identity`, `seller`, `admin`, `notifications`. The `platform.audit` projection group has no app assigned yet. The Kafka consumer column below names the domain that **owns** the handler.

Deployment topology: [docker-compose-topology.md](./docker-compose-topology.md#service-inventory).

---

<a id="module-summary-table"></a>
## Module summary table

The first column is the domain app (`apps/<domain>`). Status is **built** (the app exists in the backend repo) or **planned**; the http module name is given only where built. The module tiers T1/T2/T3 are retired.

The Postgres schema column is the domain's **sole-writer** claim: no other domain writes those tables, and no domain reads another domain's tables (see [Ownership boundaries](#ownership-boundaries)).

| Domain app | Status | Postgres schema | HTTP controllers | Kafka producers | Kafka consumer groups |
|------------|------|--------------|----------------|-----------------|----------------|----------------------|
| `catalog` | planned (`CatalogModule`) | `catalog` | `CategoriesController`, `ProductsController` | `product.changed`, `offer.changed` (**sole producer** — a seller listing edit reaches it through `CatalogApplicationService`), `listing.soft_deleted` | — |
| `pricing` | built (`PricingHttpModule`) | `pricing` | `PricingController` | `fx_rate.updated` (written by `PricingApplicationService.refreshRates()`, invoked by the pricing FX scheduler entry `pricing-fx-refresh`) | — |
| `inventory` | planned (`InventoryModule`) | `inventory` | — (seller-facing inventory routes live on `SellerController`, which calls `InventoryApplicationService`) | `inventory.changed`, `inventory.low_stock`, `inventory.reservation_expired` (via the inventory reservation-expiry scheduler entry) | `inventory.fulfillment-placed` (`fulfillment.placed`), `inventory.fulfillment-shipped` (`fulfillment.shipped`), `inventory.fulfillment-cancelled` (`fulfillment.cancelled`), `inventory.fulfillment-refunded` (`fulfillment.refunded` **and** `fulfillment.refund_suspended_seller`) |
| `cart` | planned (`CartModule`) | `cart` | `CartController` | — | — |
| `orders` | planned (`OrdersModule`) | `orders` | `OrdersController` | `fulfillment.placed`, `fulfillment.shipped`, `fulfillment.refunded`, `fulfillment.cancelled`, `order.finalized`, `order.completed`, `fulfillment.delivered` (via the orders delivery-mock scheduler entry), `fulfillment.refund_suspended_seller` (via the orders auto-refund scheduler entry) | `orders.delivery-tracker` (`fulfillment.delivered` → completion check → `order.completed`) |
| `identity` | planned (`IdentityModule`) | `identity` | `AuthController`, `ProfileController` | `auth.email_verification_requested`, `auth.password_reset_requested`, `auth.password_changed` | — |
| `seller` | planned (`SellerModule`) | `seller` | `SellerController` (`POST /seller/register` is PUBLIC — see [Ownership boundaries](#ownership-boundaries)) | `seller.kyc.submitted`, `seller.profile_changed`, `seller.suspension_expired` (via the seller suspension-expiry scheduler entry) | — |
| `admin` | planned (`AdminModule`) | `admin` | `AdminController`, `KeywordBlocklistController` | `seller.kyc.decided`, `seller.suspended`, `seller.suspension_amended`, `seller.reinstated`, `listing.flagged`, `moderation.listing.removed` | — |
| `search` | built (`SearchHttpModule`) | — (owns the Elasticsearch `products` index, no Postgres tables) | `SearchController` | — | `search.product-changed`, `search.offer-changed`, `search.inventory-changed`, `search.reservation-expired`, `search.seller-suspended`, `search.seller-reinstated`, `search.suspension-expired`, `search.listing-flagged`, `search.listing-removed`, `search.listing-soft-deleted`, `search.seller-profile-changed`, `search.fx-rate-updated` |
| `notifications` | planned (`NotificationsModule`) | `notifications` | `NotificationsController` | — | `notification.kyc-submitted` (ET-14 seller + ET-21 admin), `notification.kyc-decided`, `notification.seller-suspended`, `notification.seller-reinstated`, `notification.suspension-expired` (ET-11 + `SUSPENSION_EXPIRED` in-app), `notification.fulfillment-placed`, `notification.fulfillment-seller-alert`, `notification.fulfillment-shipped`, `notification.fulfillment-delivered`, `notification.fulfillment-refunded`, `notification.fulfillment-cancelled` (ET-16 + `FULFILLMENT_CANCELLED` in-app), `notification.refund-suspended-seller-buyer` (ET-13), `notification.refund-suspended-seller-seller` (ET-13b), `notification.order-summary`, `notification.order-completed`, `notification.low-stock`, `notification.listing-flagged` (ET-08), `notification.listing-removed`, `notification.email-verification` (ET-18), `notification.password-reset` (ET-19), `notification.password-changed` (ET-20) |
| `platform` | `libs/platform` + built `apps/outbox-relay` (not a domain app) | `platform` | — (each process serves its own `GET /api/v1/health`, [api-design/health.md](./api-design/health.md)) | — (the outbox relay, `apps/outbox-relay`, publishes every topic on behalf of the producing domain) | `platform.audit` (no app assigned yet) — the single audit projection group; subscribes to every topic in [kafka-events.md §1](./kafka-events.md#topic-summary) except the two that are deliberately not persisted, and writes MongoDB `audit_logs` / `activity_events` / `pii_access_logs` |

**Ten domains plus the platform libs.** `libs/contracts` (Avro schemas, cross-domain interfaces), `libs/shared` (money, errors, logger, guards) and `libs/integrations` (external-system adapters) are support libraries and own no domain state; `libs/platform` holds the outbox, idempotency, health, metrics, consumer runtime and scheduler job lock, and owns the `platform` schema. Of the apps, `api`, `outbox-relay`, `pricing` and `search` are built.

**Every consumer group is named in the last column.** Each runs in its domain's consumer image (one container per group, `CONSUMER_GROUP` selects it), on `inventory`, `orders`, `search`, `notifications` and `platform`; only the `search` groups are built today. That column is the list of dead-letter topics to expect, since a DLQ is per group ([Outbox relay and consumer wiring](#outbox-and-consumers)) — it is not the event-topic count, because two groups subscribe to more than one topic: `platform.audit` to nearly every topic, and `inventory.fulfillment-refunded` to both refund topics.

**The audit group is named `platform.audit`, once, everywhere.** `consumer_group` is half the primary key of `platform.processed_event` ([data-model-erd.md](./data-model-erd.md#table-platform-processed-event)) and it names the DLQ topic, so two spellings are not two names for one group but two groups: each would keep its own dedupe rows and its own offsets, so every event would be projected into MongoDB twice, and the dead-letter topic one of them wrote to would be a topic nothing consumed and no operator was watching. The short form `audit` is not an alias.

Every process (`api`, `outbox-relay`, each scheduler and consumer image) serves `GET /api/v1/health` on its own `PORT`, built from the health module in `libs/platform`; the checks differ per process (the relay reports its lock and backlog, for example). The earlier `WorkersHealthController` / `PORT_WORKERS` no longer exist.

---

<a id="ownership-boundaries"></a>
## Ownership boundaries

Cross-module rules come from [conventions §7](../../conventions/backend-module-architecture.md#7-module-dependency-rules): a domain may call another domain's service, and may react to another domain's Kafka topic, but never touches another domain's tables. Under the app-per-domain layout, domain apps never import each other: the `XxxApplicationService` seams named below are interfaces in `libs/contracts` that the `api` process binds in-process, and a scheduler or consumer entry in another image reaches the same seam through its own binding or a Kafka event (the exact binding is decided when each domain is built). Six boundaries carry enough weight to state explicitly.

**The seller module owns `seller` and writes nothing else.** Every seller-facing listing, pricing and stock route lives on `SellerController` and every one of them addresses a table another module owns, so each is a call to that module's application service rather than SQL. The services and the signatures the seller routes use:

| Owning module | Application service | Methods the seller routes call |
|---|---|---|
| `catalog` | `CatalogApplicationService` | `createOffer(dto, sellerProfileId, tx): OfferView`, `setOfferStatus(offerId, status, sellerProfileId, tx): OfferView`, `createProduct(dto, sellerProfileId, tx): ProductView`, `updateProduct(productId, dto, sellerProfileId, tx): ProductView`, `withdrawSellerListings(productId, sellerProfileId, tx): WithdrawalResult`, `getProductForListing(productId): ProductListingView`, `getOfferForSeller(selector, sellerProfileId): OfferView \| null`, `listOffersForSeller(filter, sellerProfileId): Page<OfferView>` |
| `pricing` | `PricingApplicationService` | `upsertOfferPrice(offerId, priceType, dto, tx): PriceView`, `deactivateOfferPrice(offerId, priceId, tx): PriceView`, `deactivateOfferPrices(offerIds, tx): void`, `listLivePrices(offerId): PriceView[]`, `assertSellerPriceableCurrency(code): void`, `toDisplayPrices(amount, nativeCurrencyCode): Record<string, string>` |
| `orders` | `OrdersApplicationService` | `hasPendingFulfillmentsForProduct(productId, sellerProfileId): boolean` — the read that replaces the `orders.fulfillment_item` → `catalog.offer` join in the seller's product-withdrawal guard. The same service owns the order-completion check the `orders.delivery-tracker` consumer calls. |
| `inventory` | `InventoryApplicationService` | `openStock(offerId, onHandQty, lowStockThreshold, tx): StockView`, `adjustStock(offerId, dto, sellerProfileId, tx): StockView`, `adjustStockBulk(rows, sellerProfileId, tx): BulkResult`, `getStock(offerId): StockView` |
| `catalog` (SKU resolution, suspension reactivation) | `CatalogApplicationService` | `resolveSkuForSeller(sku, sellerProfileId): SkuOfferView \| null`, `republishOffer(offerId, tx): void` — the second is how a price or seller-profile change reaches `offer.changed` without a second producer — and `reactivateSuspendedOffers(sellerProfileId, tx): string[]`, called by the suspension-expiry scheduler |
| `admin` | `ModerationApplicationService` | `screenListingContent(content): ScreeningResult`, `getOpenCaseForOffer(offerId): ModerationCaseView \| null`, `flagListing(offerId, source, matchedTerms, tx): ModerationCaseView` |

`ScreeningResult` is `{ outcome: 'CLEAN' \| 'FLAG' \| 'BLOCK', matchedTerms: string[], prohibitedCategory: boolean }`. `outcome` is the strictest tier among everything that matched — one `BLOCK` term outranks any number of `FLAG` ones, and a prohibited taxonomy node is always `BLOCK` — so the caller branches on a single value and never has to rank the matches itself. The two tiers are defined on [`admin.keyword_blocklist.enforcement`](./data-model-erd.md#table-admin-keyword-blocklist); `matchedTerms` is what the `moderation_case` stores in `matched_terms` and what the dismissed-term suppression rule queries, so it is returned on a `FLAG` and on a `BLOCK` alike even though only the `FLAG` path persists it.

Each method takes the caller's transaction handle and writes its own module's rows **and its own outbox row** inside it, which is what keeps the producer of every topic the schema owner: `catalog.offer` and `offer.changed` move together, `inventory.stock` and `inventory.changed` move together. The seller module writes `seller.seller_profile`, `seller.kyc_application` and the `seller.kyc.submitted`, `seller.profile_changed` and `seller.suspension_expired` outbox rows, and nothing further.

**The rule binds the module's schedulers, not only its routes.** The suspension-expiry sweep ([cleanup-jobs.md](./cleanup-jobs.md#lift-expired-suspensions)) runs as the seller app's scheduler entry (its own image) and touches two schemas it does not own, so it takes the same two seams: `CatalogApplicationService.reactivateSuspendedOffers(sellerProfileId, tx): string[]` sets the suspension-deactivated offers back to `ACTIVE` and returns their ids, which the sweep publishes as `seller.suspension_expired.offer_ids`; `IdentityApplicationService.getUsersByIds(userIds): UserView[]` supplies the `id`, `email` and `full_name` the payload carries, replacing the `seller.seller_profile` → `identity.user` join the sole-writer rule forbids. A scheduler that wrote `catalog.offer` directly would be the same violation as a controller that did, and it is the harder one to notice, because no request ever fails.

**The admin module reaches the same service for its one product cascade.** A moderation `REMOVE` that takes the last non-`REMOVED` offer off a product calls `CatalogApplicationService.removeProductIfNoOffersRemain(productId, tx): boolean`, which counts the survivors, sets `catalog.product.status = REMOVED` when there are none, writes the `product.changed` (`change_type: REMOVED`) outbox row in the caller's transaction, and returns whether it fired. The cascade cannot sit in the admin handler: the payload carries `category_path`, `title`, `variants[]` and `images[]`, which only catalog can assemble, and the event is what deletes the product's Elasticsearch document — the removal event deletes no document by design ([api-design/admin.md](api-design/admin.md#decide-moderation-case)).

The three-foreign-schema write at listing creation — `catalog.offer`, `pricing.offer_price`, `inventory.stock` — becomes an orchestration rather than a joint transaction: `SellerService.createOffer()` opens one transaction, calls `CatalogApplicationService.createOffer()`, then `PricingApplicationService.upsertOfferPrice()` per price row, then `InventoryApplicationService.openStock()`, and commits. The transaction boundary is the caller's; the writes inside it are each their owner's. That is the shape Phase 2 extracts: the same call sequence over process boundaries becomes three service calls and a saga, and the atomicity V1 gets from one database is the property the extraction has to replace — which it can only do if the seam is already where the extraction would cut it.

**Inventory is the only writer of `inventory.*`.** Four fulfillment transitions move stock — shipment, ordinary refund, suspension refund and seller cancel — and in every one of them the Orders module updates `orders.fulfillment` and writes the outbox event, then stops: it does not touch `inventory.stock` or `inventory.stock_reservation`. Three consumer groups owned by Inventory are the single writers of those changes:

| Transition | Topic | Consuming group |
|---|---|---|
| Shipment | `fulfillment.shipped` | `inventory.fulfillment-shipped` |
| Refund | `fulfillment.refunded` | `inventory.fulfillment-refunded` |
| Refund of a suspended seller's order | `fulfillment.refund_suspended_seller` | `inventory.fulfillment-refunded` (same group, second topic) |
| Seller cancel | `fulfillment.cancelled` | `inventory.fulfillment-cancelled` |
| **Delivery** | `fulfillment.delivered` | **none — delivery moves no stock** |

The two refund topics share one group deliberately. The suspension refund restores stock by exactly the rule the ordinary refund uses, so a second group would duplicate the branch, the `processed_event` row and the dead-letter topic without changing behaviour. Delivery is the opposite case and is listed to make the absence explicit rather than look like an omission: the `on_hand_qty` decrement happens at **shipment**, so by the time a fulfillment is delivered the stock has already left and there is nothing left to write. No group consumes `fulfillment.delivered` on Inventory's behalf, and none should be added.

Every inventory write is therefore eventually consistent, bounded by consumer lag; available-stock reads may lag a fulfillment status change briefly. All three groups dedupe on `event_id`, so a redelivered `fulfillment.cancelled` cannot restore stock twice and a redelivered `fulfillment.shipped` cannot decrement twice. Checkout is the one synchronous exception the convention grants: it calls `InventoryApplicationService.reserveStock()` inside the checkout transaction.

**Shipment is where stock actually leaves.** `inventory.fulfillment-shipped` closes the ownership gap that moving the `on_hand_qty` decrement to ship time created: without it nothing subscribed to `fulfillment.shipped`, reservations of shipped fulfillments would stay `ACTIVE` for the life of the offer, and availability would stay understated forever. The handler does four things in one transaction: sets that fulfillment's `ACTIVE` reservations to `CONSUMED` (scoped `WHERE fulfillment_id = :fulfillment_id`), decrements `on_hand_qty` by the shipped quantity, decrements `reserved_qty` by the same quantity, and writes an `inventory.changed` outbox row whose payload carries `change_reason = 'SHIPMENT'`. `change_reason` is a payload field only: `inventory.stock` has no reason column and no PostgreSQL enum type defines the value, so `SHIPMENT` is added to the `inventory.changed` Avro schema in [kafka-events.md](./kafka-events.md#topic-summary) and nowhere in the migration set. The two decrements move together, so `available = on_hand - reserved` does not change and buyer-facing availability does not move at shipment. The event still fires even though availability is unchanged: the stock trail lives in the MongoDB audit stream, which is fed by events, so omitting it would leave the on-hand decrement with no audit record anywhere — and the seller portal's on-hand display reads it.

**The keyword blocklist belongs to `admin`.** `admin.keyword_blocklist` is an admin-editable Postgres table with CRUD endpoints on `KeywordBlocklistController` (ADMIN role only, every mutation audited) — not a constant in code. The listing-time guard that Catalog and Seller run on create and edit reads an in-process cache of the active terms, refreshed on a TTL (`KEYWORD_BLOCKLIST_CACHE_TTL`, default 60 s); it must not query per save. Prohibited **categories** are a separate mechanism — `catalog.category.is_prohibited`, owned by Catalog.

**Seller registration is public.** `POST /seller/register` carries no `JwtAuthGuard`: it is the account-creation entry point and cannot require an account. It is two-step — registration, then `POST /seller/kyc`, which requires JWT + SELLER role but neither KYC approval (circular) nor email verification. `SellerApprovedGuard` applies to listing, inventory, pricing and fulfillment routes only.

**The outbox relay is `platform`'s, the events are not.** `platform` owns `outbox_event` and `processed_event` (runtime in `libs/platform`), and the single relay image `apps/outbox-relay` publishes every topic. The event's *meaning* and its payload contract belong to the producing module in the table above; the relay is transport and never interprets a payload.

---

<a id="scheduled-tasks"></a>
## Scheduled tasks

Every scheduled job in Phase 1 runs as its own scheduler entry, one folder `apps/<domain>/src/schedulers/<job>/` with its own `main.ts` and its own image (`<domain>-<job>`); none runs in `api`. Of the jobs below only `pricing-fx-refresh` is built today; the rest are planned and appear with the domain that owns them. There is **no in-database scheduler**: Postgres is the stock `postgres:18-alpine` image with no `pg_cron` and no scheduling extension. A scheduler uses the job runtime in `libs/platform` (`@lib/platform/scheduler`) and reaches data owned by another domain only through that domain's service interface, never a table directly ([conventions §10](../../conventions/backend-module-architecture.md#10-workers-composition-root), superseded by the app-per-domain layout).

Every interval, TTL and batch size is env-configurable, and the env var name is in the table below beside the default it overrides — no schedule literal is hardcoded anywhere in the set. Each job acquires a `pg_advisory_lock` keyed on the job name (`JobLock` in `libs/platform`) before doing work and releases it at the end, so a second replica of a scheduler image is safe by construction rather than by deployment convention. The lock is the first guard, not the only one ([ADR-0029](../../decisions/0029-scheduled-jobs-do-not-rely-on-the-lock-alone.md)): the delivery mock and the auto-refund make their status change conditional on the prior status and write the outbox row only when a row was updated, and the digest claims its rows with `FOR UPDATE SKIP LOCKED` inside the transaction that sends and deletes them. The lock keys for all fifteen jobs are listed in [cleanup-jobs.md § Job conventions](./cleanup-jobs.md#job-conventions).

| Scheduler entry | Owning domain | Cron / interval | Purpose |
|---|---|---|---|
| `apps/notifications/src/schedulers/digest/` (planned) | `notifications` | `0 23 * * *` (23:00 UTC) — `NOTIFICATION_DIGEST_CRON` | ET-09 listing-removed daily digest: aggregate `notifications.pending_listing_removal_digest` per seller profile, send, delete the processed rows |
| `apps/pricing/src/schedulers/fx-refresh/` (built, image `pricing-fx-refresh`) | `pricing` | `0 * * * *` (hourly, UTC) — `FX_RATE_REFRESH_CRON` | FX rate refresh from exchangerate.host: one USD-based call, derive the 12 ordered pairs between the four seller currencies, upsert `pricing.fx_rate` in place and emit one `fx_rate.updated` per base currency, four per refresh ([ADR-0016](../../decisions/0016-fx-pairs-derived-from-usd-quotes.md)) |
| `apps/orders/src/schedulers/delivery-mock/` (planned) | `orders` | `@Interval()` — default 60 s (`DELIVERY_MOCK_INTERVAL_MS`) | Poll SHIPPED fulfillments where `eta <= now()`; emit `fulfillment.delivered` (V1 mock — no real carrier) (US-P-15) |
| `apps/orders/src/schedulers/auto-refund/` (planned) | `orders` | `@Interval()` — default 3600 s (`AUTO_REFUND_INTERVAL_MS`) | US-P-16: poll PENDING fulfillments where the seller is SUSPENDED and `placed_at + fulfillment_window_days < now()`; emit `fulfillment.refund_suspended_seller` |
| `apps/inventory/src/schedulers/reservation-expiry/` (planned) | `inventory` | `@Interval()` — default 5 min (`RESERVATION_EXPIRY_INTERVAL_MS`) | Release `ACTIVE` reservations past `expires_at` that never reached a fulfillment (`fulfillment_id IS NULL`); mark them EXPIRED and emit `inventory.reservation_expired`, all in one transaction |
| `apps/seller/src/schedulers/suspension-expiry/` (planned) | `seller` | `0 * * * *` (hourly, UTC) — `SUSPENSION_EXPIRY_CRON` | Lift suspensions whose `suspended_until` has passed; emit `seller.suspension_expired` |
| `apps/catalog/src/schedulers/product-image-cleanup/` (planned) | `catalog` | `40 3 * * *` — `CLEANUP_PRODUCT_IMAGES_CRON` | Delete `product-images` objects no `catalog.product_image` row references and older than `PRODUCT_IMAGE_ORPHAN_GRACE_HOURS` ([ADR-0004](../../decisions/0004-orphaned-product-image-sweep.md), [cleanup-jobs.md](./cleanup-jobs.md#cleanup-orphaned-product-images)) |
| `apps/<domain>/src/schedulers/<job>/` per retention target (planned; the `platform` jobs have no app assigned yet) | `identity`, `inventory`, `orders`, `platform`, `notifications` | per job — see [cleanup-jobs.md](./cleanup-jobs.md) | Retention deletes for expired refresh sessions, credential tokens, terminal stock reservations, idempotency keys, published outbox rows, processed-event rows and read in-app notifications |

All cron expressions are UTC. The per-job schedule, retention window, env var name and advisory-lock key are recorded with each job in [cleanup-jobs.md](./cleanup-jobs.md); this table is the ownership view.

**More registered jobs than table rows.** The table above lists *entries*; the retention row stands for one job per retention target, while every other row is a single job. The entry names and the split of the retention jobs across entries are planned, not yet built. `health.md` describes a `registeredJobs` figure for the former `workers` health endpoint ([api-design/health.md § Checks](./api-design/health.md#workers-health-check), not yet rewritten for per-entry health), so that figure was larger than this table's row count and the two were not a mismatch. [cleanup-jobs.md § Summary](./cleanup-jobs.md) is the retention and lifecycle view and omits the jobs that schedule domain work rather than deletes — the digest, FX refresh, delivery mock and auto-refund jobs, which are documented here and with their owning module.

---

<a id="outbox-and-consumers"></a>
## Outbox relay and consumer wiring

Envelope, partition-key, DLQ and BACKWARD-compatibility rules: [conventions/kafka-events.md](../../conventions/kafka-events.md). The Phase 1 wiring commitments are:

**Producing side.** Every domain state change writes its `platform.outbox_event` row in the *same* Postgres transaction as the change — there is no publish-after-commit path. Each insert populates `aggregate_type`, `aggregate_id`, `topic`, `key`, `event_type`, `event_version`, `payload`, `correlation_id`, `occurred_at`, `created_at` and `updated_at`; all eleven are `NOT NULL`, so an insert naming only a topic and a payload fails at the database rather than at the relay. `key` **is** the aggregate id rendered as text, which is what keeps every event about one aggregate on one partition and preserves per-aggregate ordering. `correlation_id` is the value from the inbound `X-Correlation-ID` header, or one the API generated when the header was absent; a scheduled job with no inbound request generates its own.

**Relay.** The relay, the single `apps/outbox-relay` image, polls `WHERE publication_status = 'PENDING'` every `OUTBOX_POLL_INTERVAL_MS` (default 500 ms), serializes to Avro through the Schema Registry client, publishes, and sets `publication_status = 'PUBLISHED'`. It never republishes a row already marked PUBLISHED. Relay lag — the age of the oldest PENDING row — is reported on the relay's `GET /api/v1/health` and alerts above 30 s ([docker-compose-topology.md §12](./docker-compose-topology.md#operations-and-alerting)).

**Consuming side.** Every consumer group in the table above runs in its domain's consumer image (one container per group, selected by `CONSUMER_GROUP`; the runtime is `@lib/platform/consumer`) and:

- dedupes on `platform.processed_event (consumer_group, event_id)` before executing its side effect;
- commits its Kafka offset **after** the side effect and the `processed_event` insert, never before — at-least-once delivery with idempotent handlers, not at-most-once;
- has its own dead-letter topic, `<consumer_group>.dlq`, carrying the original envelope plus `error_type`, `error_message`, `failed_at` and `attempt_count`. Any non-empty DLQ is an alert condition.

No consumer reads another module's tables to enrich an event. If a handler needs a field, the field belongs in the payload — and which handler needs which field is recorded, field by field, in [consumer-field-matrix.md](./consumer-field-matrix.md). That matrix is the enforcement artifact for this rule: a consumer with a field no event supplies has nowhere legitimate to get it, so the gap has to be visible before the code is written rather than discovered when the handler is.
