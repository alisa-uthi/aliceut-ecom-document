# Docker Compose Topology — Phase 1

**Status:** Complete  
**Source of truth:** [BRD v1.4 §12](../requirements/BRD.md), [architecture-overview §8](../../architecture-overview.md), [ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)

The runnable truth is `aliceut-ecom-backend/docker-compose.yml`, its `Dockerfile` and `docker/`. This document says what runs, on which port, who waits for whom, who owns which environment variable and how to add a service; it does not copy the compose file. Where a value is volatile (image tags, healthcheck timings, memory limits) read it in the compose file.

---

## Summary

- [1. Repository layout](#repository-layout)
- [2. Service inventory](#service-inventory)
- [3. Networks](#networks)
- [4. Volumes](#volumes)
- [5. Environment](#env-example)
- [6. `docker-compose.yml`](#docker-compose-yml)
- [7. Backend Dockerfile (one parameterized image per entry)](#backend-dockerfile)
- [8. nginx proxy configuration (buyer.conf example)](#nginx-proxy-configuration)
- [9. Startup order and dependency graph](#startup-order)
- [10. Prerequisites and development workflow](#development-workflow)
- [11. Port summary](#port-summary)
- [12. Operations and alerting](#operations-and-alerting)
- [13. Design Decisions](#design-decisions)

<a id="repository-layout"></a>
## 1. Repository layout

Four repositories, no shared compose. Each code repo owns the local stack it defines ([ADR-0028](../../decisions/0028-compose-lives-in-the-code-repos-infra-repo-retired.md)); `aliceut-ecom-infra` is retired. Every `docker compose` command runs from the root of the repo whose file it uses, so every `./` path below resolves inside that repo.

```
aliceut-ecom-document/          requirements, technical design, UI design (this repository)
aliceut-ecom-backend/           Nx monorepo + docker-compose.yml, Dockerfile, docker/     (§6)
aliceut-ecom-frontend/          Nx monorepo + docker-compose.yml, nginx/*.conf, dist/     (§6.1)
aliceut-ecom-utility-pipeline/  dev / sit / uat compose, env config, deploy workflows     (§1.1)
```

Backend `docker-compose.yml` (run from `aliceut-ecom-backend/`):

| Path in compose | Resolves to |
|---|---|
| `.` | build context of every application image (`api`, `outbox-relay`, `pricing-fx-refresh`, `search-consumer`) |
| `./docker/postgres/init` | first-boot Postgres bootstrap, a placeholder directory until roles or grants are needed (§10) |
| `./docker/kafka/create-topics.sh` | `kafka-init` topic provisioning script (§6) |
| `./docker/schema-init/run.sh`, `./libs/contracts`, `./tools` | `schema-init`: wrapper script plus the Avro schemas and `tools/avro/register-schemas.js` it runs (§9) |
| `./docker/minio/init.sh` | `minio-init` bucket and service-account script |
| `./docker/alloy/config.alloy` | Alloy collector config ([observability.md §5](../../conventions/observability.md#alloy-config)) |
| `./docker/loki/loki-config.yaml` | Loki config |
| `./docker/prometheus/prometheus.yml`, `rules.yml` | Prometheus scrape config and alert rules |
| `./docker/grafana/provisioning/` | Grafana datasource and dashboard provisioning |
| `./docker/.env.compose.example` | optional overrides, copied to `.env` (§5) |

Frontend `docker-compose.yml` (run from `aliceut-ecom-frontend/`):

| Path in compose | Resolves to |
|---|---|
| `./dist/{buyer,seller,admin}-app` | built Angular bundles served by the nginx containers |
| `./nginx/{buyer,seller,admin}.conf` | per-portal nginx server blocks |

No path in either file leaves its repo, so the repos need not be cloned as siblings for compose to work. The `./docker/` files are committed, so a clone plus `docker compose up` yields a query-ready Grafana with no manual UI setup.

### 1.1 Environments

Dev, sit and uat are deployed from `aliceut-ecom-utility-pipeline`, which holds the per-environment compose files or overlays, env config, nginx and observability config, and the deploy workflows. The files in the code repos are the base; an environment overrides them and never copies them. Secrets stay in GitHub Secrets.

---

<a id="service-inventory"></a>
## 2. Service inventory

There is no `workers` service. The backend is app-per-domain: one shared HTTP API image, and each scheduler, Kafka consumer and the outbox relay is its own entry point and its own image (backend `CLAUDE.md`, "Where code goes"). Every service below exists in `docker-compose.yml` today; the overview lists them at [architecture-overview.md § 10](../../architecture-overview.md#deployment-topology).

### Application services

All are built from the one backend `Dockerfile` (§7). Every process reads its listen port from the single env var `PORT`, and serves `GET /api/v1/health` and `METRICS_PATH` (`/metrics`) on it.

| Service | Image (`ENTRY_IMAGE`) | Compose target | `PORT` | Host port | Purpose |
|---------|-----------------------|----------------|--------|-----------|---------|
| `api` | `api` | `api` | 3000 | `3000:3000` | The one HTTP API image; mounts every domain's `http/` module (`apps/api`) |
| `outbox-relay` | `outbox-relay` | `outbox-relay` | 3003 | none | The single outbox relay for every domain's `platform.outbox_event` rows (`apps/outbox-relay`); not per domain; single replica (holds a Postgres advisory lock) |
| `pricing-fx-refresh` | `pricing-fx-refresh` | `pricing-fx-refresh` | 3002 | none | FX rate refresh scheduler (`apps/pricing/src/schedulers/fx-refresh`); single replica (advisory lock) |
| `search-<topic>-consumer` (one service per group) | `search-consumer` (one image for all) | `entry` | 3010 | none | One container per search consumer group; profile `search`. See below |

The search consumer services (`apps/search/src/consumers/<topic>/`), each running group `search.<topic>` with `SERVICE_NAME=aliceut-search-<topic>`:

`product-changed`, `offer-changed`, `inventory-changed`, `reservation-expired`, `seller-suspended`, `seller-reinstated`, `suspension-expired`, `seller-profile-changed`, `listing-flagged`, `listing-removed`, `listing-soft-deleted`, `fx-rate-updated`. Service names are `search-<topic>-consumer`, container names `aliceut_search_<topic_with_underscores>_consumer`.

They all share one build and one image tag (`aliceut-backend-search-consumer:local`) and differ only in `container_name`, `CONSUMER_GROUP` and `SERVICE_NAME` ([ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)). They sit behind the compose profile `search`: a plain `docker compose up -d` skips them, `docker compose --profile search up -d` starts them. Each is memory-limited (`mem_limit`, see the compose file), so the opt-in saves one such limit of RAM per consumer container left out.

**Domains with no code yet have no service.** `catalog`, `orders`, `inventory`, `cart`, `identity`, `seller`, `admin` and `notifications` are planned: each is created as `apps/<domain>` when built, its HTTP side is mounted by the existing `api` service, and each scheduler or consumer entry it adds is a new image plus a new compose service (§6, "Adding a service"). Nothing in this file is staged under a placeholder service name.

### Infrastructure services

| Service | Image | Host port | Purpose |
|---------|-------|-----------|---------|
| `buyer-nginx` | `nginx:1.27-alpine` (+ built Angular dist) | `4200:80` | Buyer Angular app (frontend repo compose, §6.1) |
| `seller-nginx` | `nginx:1.27-alpine` (+ built Angular dist) | `4201:80` | Seller Angular app (frontend repo compose, §6.1) |
| `admin-nginx` | `nginx:1.27-alpine` (+ built Angular dist) | `4202:80` | Admin Angular app (frontend repo compose, §6.1) |
| `postgres` | `postgres:18-alpine` | `5432:5432` | Primary PostgreSQL database |
| `mongodb` | `mongo:7` | `27017:27017` | Audit and activity log store |
| `elasticsearch` | `docker.elastic.co/elasticsearch/elasticsearch:8.14.0` | `9200:9200` | Search index |
| `elasticvue` | `cars10/elasticvue:2.0.1` | `9280:8080` | Browser UI for Elasticsearch, development only (the browser calls `localhost:9200` directly, so Elasticsearch enables CORS for `http://localhost:9280` only) |
| `kafka` | `apache/kafka:3.8.0` | `29092:29092` | Kafka broker (KRaft mode); `kafka:9092` in-network, `localhost:29092` from the host |
| `kafka-init` | `apache/kafka:3.8.0` | — | One-shot topic provisioning via `docker/kafka/create-topics.sh`: creates every event topic in [kafka-events.md § 1](./kafka-events.md#topic-summary), one DLQ per consumer group and `email.outbound.dlq`, each with its documented retention, partition count and replication factor |
| `schema-registry` | `confluentinc/cp-schema-registry:7.7.0` | `8081:8081` | Confluent Schema Registry (Community) |
| `schema-init` | `node:22.12.0-alpine` | — | One-shot subject registration through `docker/schema-init/run.sh`, which runs the backend's `tools/avro/register-schemas.js` against every `libs/contracts/avro/*.avsc` at `BACKWARD` ([ADR-0012](../../decisions/0012-avro-subjects-registered-by-ci-and-schema-init.md)); skips cleanly while no schema files exist |
| `kafka-ui` | `provectuslabs/kafka-ui:v0.7.2` | `8080:8080` | Kafka management UI |
| `minio` | `pgsty/minio:RELEASE.2026-08-04T00-00-00Z` (community fork; override with `MINIO_IMAGE`, [ADR-0031](../../decisions/0031-compose-images-loki-probe-and-alloy-scope.md)) | `9000:9000`, `9001:9001` | S3-compatible object storage (product images, KYC docs, user assets) |
| `minio-init` | `pgsty/mc:RELEASE.2026-11-12T00-00-00Z` (override with `MINIO_MC_IMAGE`) | — | One-shot bucket and service-account creation via `docker/minio/init.sh` |
| `redis` | `redis:7-alpine` | `6379:6379` | JWT revocation key store (`auth:revoke_before:{userId}` keys, TTL 960 s) and the 60 s OAuth authorization code |
| `mailpit` | `axllent/mailpit:v1.34.0` | `8025:8025`, `1025:1025` | SMTP sink and web inbox, the target of every `ET-*` email once the notifications domain exists; no current service sends mail |
| `alloy` | `grafana/alloy:v1.19.2` | `12345:12345` | Unified collector: tails container logs, forwards to Loki |
| `loki` | `grafana/loki:3.7.7` | `3100:3100` | Log aggregation and LogQL query API |
| `prometheus` | `prom/prometheus:v3.14.0` | `9090:9090` | Metrics scrape and alert rules, including the outbox and consumer gauges (§12) |
| `grafana` | `grafana/grafana:11.6.16` | `3200:3000` | Dashboards over Loki + Prometheus |

`alloy`, `loki`, `prometheus` and `grafana` are the observability stack specified by [conventions/observability.md §5-6](../../conventions/observability.md#docker-compose); that document owns their configuration and this one owns their wiring. Image tags are pinned to an exact patch release rather than a floating `latest` or `3.x` — a topology whose behaviour changes on `docker compose pull` is not reproducible. `minio-init` is pinned too: the former `latest` exception is withdrawn ([ADR-0031](../../decisions/0031-compose-images-loki-probe-and-alloy-scope.md)), since the upstream `minio/mc` is no longer pullable.

---

<a id="networks"></a>
## 3. Networks

```
aliceut_backend    api, outbox-relay, pricing-fx-refresh, the search-*-consumer services,
                   postgres, mongodb, elasticsearch, elasticvue, kafka, kafka-init,
                   schema-registry, schema-init, kafka-ui, minio, minio-init, redis, mailpit,
                   alloy, loki, prometheus, grafana
```

Every backend service is on `aliceut_backend` and on no other network.  
The portal nginx containers are in the frontend repo's compose project, on that project's own default network (§6.1). They reach the API through its published host port, not through `aliceut_backend`.  
`outbox-relay`, `pricing-fx-refresh` and the search consumers publish no host port: they are reached only by Prometheus and by their own healthcheck, both inside the network.  
`kafka-ui` is not exposed to a browser in production but is published on a host port for development.  
The observability stack shares `aliceut_backend` rather than getting a network of its own: Prometheus must scrape `api:3000`, `outbox-relay:3003`, `pricing-fx-refresh:3002` and each `search-<topic>-consumer:3010`, and Grafana must reach `loki:3100` and `prometheus:9090`. A separate network would need every one of those crossings declared anyway.

---

<a id="volumes"></a>
## 4. Volumes

| Volume | Used by | Purpose |
|--------|---------|---------|
| `postgres_data` | postgres | Persistent PostgreSQL data, mounted at `/var/lib/postgresql` (the 18 image keeps the cluster in `18/docker` below it — [ADR-0027](../../decisions/0027-postgresql-18.md)) |
| `mongodb_data` | mongodb | Persistent MongoDB data |
| `elasticsearch_data` | elasticsearch | Persistent search index |
| `kafka_data` | kafka | Persistent Kafka log segments |
| `minio_data` | minio | Persistent object storage data |
| `loki_data` | loki | Persistent log chunks and index |
| `prometheus_data` | prometheus | Persistent metrics TSDB |
| `grafana_data` | grafana | Grafana's own SQLite: saved dashboards, users, preferences |

`mailpit` and `redis` are deliberately volume-less. Mailpit holds captured mail in memory, so a restart empties the inbox — that is correct for a development sink, where stale verification links are a hazard rather than an asset.

---

<a id="env-example"></a>
## 5. Environment

There is no single root `.env.example` and no shared `.env` that every process reads. Environment is split by who consumes it, and compose supplies each service its own set:

| Where | What it holds | Used by |
|-------|---------------|---------|
| `docker-compose.yml` `environment:` blocks | The values each container actually receives. Every variable has a dev-placeholder default (`${VAR:-default}`), so the stack boots with no `.env` | compose |
| `docker/.env.compose.example` | Optional overrides. Copy to `.env` at the backend repo root (git-ignored). Compose-only variables plus the few shared secrets compose forwards into `api` | compose |
| `apps/<app>/.env.example` | The complete environment schema of one app, for running it **on the host** (`npm run dev:*`). Copy to `apps/<app>/.env` | host mode |

Compose does not set `env_file:` on any service; a container sees only what its `environment:` block lists. The apps' `.env.example` files list more variables (pool sizes, timeouts, health budgets) than compose forwards; those take the app's own defaults inside a container.

### 5.1 Compose-only variables (`docker/.env.compose.example`)

Consumed by the infrastructure images themselves or by compose interpolation, not read by the apps:

| Variable | Used by |
|----------|---------|
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | `postgres` image; also interpolated into every app's `DATABASE_URL` |
| `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD` | `mongodb` image; also interpolated into `MONGODB_URI` |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` | `minio` and `minio-init` only; the application never uses the root credentials |
| `GF_AUTH_ANONYMOUS_ENABLED`, `GF_AUTH_ANONYMOUS_ORG_ROLE`, `GF_SECURITY_ADMIN_PASSWORD` | `grafana` |
| `MINIO_IMAGE`, `MINIO_MC_IMAGE` | image overrides (commented out by default) |

`GF_AUTH_ANONYMOUS_ENABLED=true` is a development-only convenience carried over from [observability.md §6](../../conventions/observability.md#docker-compose) — it makes Grafana query-ready with no login. Any deployed environment must set it to `false` and rely on `GF_SECURITY_ADMIN_PASSWORD`. The anonymous role is **`Viewer`**: opening a dashboard without logging in is the point of a development stack, editing a datasource is not, and on a published port those two are the same permission if the role is `Admin`.

### 5.2 Shared by every application process

Set in every app service (via the `x-app-env` and `x-search-consumer-env` anchors, or inline for the relay and scheduler):

| Variable | Notes |
|----------|-------|
| `NODE_ENV` | `production` in every container, on purpose: with `development` the logger loads `pino-pretty` (a devDependency absent from the image) and emits coloured text instead of the JSON line Alloy parses |
| `PORT` | The one variable every process reads its listen port from (`3000`, `3002`, `3003`, `3010`) |
| `SERVICE_NAME` | `aliceut-<entry>`; Alloy reads it off the JSON log line |
| `LOG_LEVEL`, `LOG_MAX_BODY_BYTES` | Logger. `LOG_SENSITIVE_KEYS` may override the redaction list ([observability.md § 2](../../conventions/observability.md)); an override must keep `password`, `token`, `authorization`, `cookie`, `taxid`, `secret`, `refreshtoken` |
| `METRICS_PATH` | Default `/metrics`; what Prometheus scrapes (a literal in `prometheus.yml`, §10) |
| `DATABASE_URL` | Built from `POSTGRES_*` for the in-network host `postgres:5432` |
| `HEALTH_PROBE_TIMEOUT_MS`, `HEALTH_TOTAL_TIMEOUT_MS`, `HEALTH_CACHE_MS` | Health probe budget; not forwarded by compose, app defaults apply (listed in each app's `.env.example`) |

### 5.3 Per-entry ownership

Each variable belongs to the entry that reads it. Add a variable to the service whose entry reads it, and no other.

| Service | Variables it owns (as set in compose) |
|---------|---------------------------------------|
| `api` | `MONGODB_URI`, `ELASTICSEARCH_NODE`, `KAFKA_BROKERS`, `SCHEMA_REGISTRY_URL`, `REDIS_URL`, `MINIO_ENDPOINT`, `MINIO_PUBLIC_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_PRODUCT_IMAGES_BUCKET`, `MINIO_KYC_DOCS_BUCKET`, `MINIO_USER_ASSETS_BUCKET`, `AES_ENCRYPTION_KEY` (64 hex chars, KYC AES-256), `JWT_SECRET` (at least 32 bytes), `JWT_ACCESS_TTL_SECONDS`, `JWT_REFRESH_TTL_SECONDS`, `GOOGLE_CLIENT_ID/SECRET/CALLBACK_URL`, `FACEBOOK_APP_ID/SECRET/CALLBACK_URL`, `ALLOWED_ORIGINS` (CORS), `BUYER_APP_URL`, `SELLER_APP_URL`, `ADMIN_APP_URL`, `KYC_UPLOAD_MAX_BYTES`, `KYC_UPLOAD_MAX_FILES`, `FX_STALE_AFTER_HOURS` (read-time staleness bound on `pricing.fx_rate`), `IDEMPOTENCY_KEY_TTL_HOURS`. Host mode adds `DB_POOL_SIZE`, `DB_CONNECT_TIMEOUT_MS`, `DB_STATEMENT_TIMEOUT_MS`, `DB_IDLE_IN_TRANSACTION_TIMEOUT_MS` (`apps/api/.env.example`) |
| `outbox-relay` | `DATABASE_URL`, `KAFKA_BROKERS`, `SCHEMA_REGISTRY_URL`, `OUTBOX_POLL_INTERVAL_MS` (compose passes this one; batch size, attempts, retry, pass deadline, Kafka producer timeouts and DB limits take app defaults and are listed in `apps/outbox-relay/.env.example`). No Elasticsearch, MinIO, SMTP or MongoDB |
| `pricing-fx-refresh` | `DATABASE_URL`, `FX_RATE_REFRESH_CRON`, `FX_PROVIDER_URL`, `FX_PROVIDER_TIMEOUT_MS`, `FX_STALE_AFTER_HOURS`, `FX_MAX_MOVE_FACTOR`, `FX_RATE_REFRESH_ON_START`. The provider URL is scheduler-only: nothing on `api` fetches a rate. Only `DATABASE_URL` and `NODE_ENV` are required |
| `search-*-consumer` | `DATABASE_URL`, `ELASTICSEARCH_NODE`, `KAFKA_BROKERS`, `SCHEMA_REGISTRY_URL`, `DB_POOL_SIZE` (compose default `2`, override with `SEARCH_CONSUMER_DB_POOL_SIZE`), `PORT=3010`, and the two per-service values `CONSUMER_GROUP` and `SERVICE_NAME`. Retry and session tuning (`SEARCH_CONSUMER_RETRY_*`, `SEARCH_CONSUMER_SESSION_TIMEOUT_MS`) and dead-letter producer settings are not set by compose; defaults are in `apps/search/.env.example` |
| `kafka-init` | `KAFKA_BOOTSTRAP`, `KAFKA_TOPIC_RETENTION_MS` (7 days), `KAFKA_AUTH_TOPIC_RETENTION_MS` (24 hours for the three `auth.*` topics, whose payloads carry a raw single-use credential token). Raising the first without raising `PROCESSED_EVENT_RETENTION_DAYS` (14) breaks the dedupe ordering the DLQ replay depends on |

Why the pool size matters: the compose comment sizes `DB_POOL_SIZE` against Postgres `max_connections` — the consumer processes times the pool, plus `api`, the relay and the scheduler, and each consumer holds one more dedicated connection for the index-bootstrap lock while it starts.

### 5.4 Variables that no longer exist, and domains that have none yet

- `PORT_WORKERS`, `KAFKA_WORKER_CLIENT_ID` and `WORKERS_SCHEDULER_STALE_MS` belonged to the removed `workers` container. Neither compose nor any `apps/*/.env.example` declares a replacement: every port is `PORT`, and no per-process Kafka client-id variable or scheduler-staleness variable is declared in the files listed above.
- The previous catalogue for domains with no code yet (SMTP, the cleanup crons and retention windows, the digest and expiry crons, inventory, moderation and seed variables) is not in compose. Each is declared in the app and the compose service that runs it, when that domain is built; the per-job names, schedules and retention values stay specified in [cleanup-jobs.md](./cleanup-jobs.md). Two couplings from that catalogue still bind the future values: `PROCESSED_EVENT_RETENTION_DAYS` must be strictly greater than Kafka log retention (compose pins `KAFKA_LOG_RETENTION_HOURS: 168` as a literal, not `${...}`, so an `.env` override cannot break the ordering silently), and `REFRESH_SESSION_CLEANUP_BUFFER_DAYS` is added to `JWT_REFRESH_TTL_SECONDS`, never used alone. `JWT_REFRESH_TTL_SECONDS` and `IDEMPOTENCY_KEY_TTL_HOURS` are already in the shared `x-app-env` block for that reason.
- `FX_STALE_AFTER_HOURS` defaults to `36` in compose and both apps' `.env.example`, and in the env schemas of `api` and the FX refresh scheduler ([ADR-0039](../../decisions/0039-fx-stale-threshold-is-36-hours.md)).

---

<a id="docker-compose-yml"></a>
## 6. `docker-compose.yml`

Lives at `aliceut-ecom-backend/docker-compose.yml` (§1) and is the source for every value; this section describes its structure and the decisions in it. Portal nginx services are in the frontend repo's compose (§6.1). Compose v2, no top-level `version:` key; the project is named `aliceut-backend`, the network `aliceut_backend` (bridge).

### Structure

- **`x-app-env`** anchor: the environment shared by `api` (logger, `METRICS_PATH`, `DATABASE_URL`, `MONGODB_URI`, `ELASTICSEARCH_NODE`, `KAFKA_BROKERS`, `SCHEMA_REGISTRY_URL`, `MINIO_PUBLIC_ENDPOINT`, `JWT_REFRESH_TTL_SECONDS`, `IDEMPOTENCY_KEY_TTL_HOURS`).
- **`x-search-consumer-env`** anchor: environment shared by the consumers (pool size, logger, `PORT: 3010`, `DATABASE_URL`, `ELASTICSEARCH_NODE`, `KAFKA_BROKERS`, `SCHEMA_REGISTRY_URL`).
- **`x-search-consumer`** anchor: profile `search`, the shared build (`target: entry`, `ENTRY_IMAGE: search-consumer`, `HEALTH_PORT: 3010`), the shared image tag, `restart: unless-stopped`, the memory limit, the network, the shared `depends_on` and the healthcheck.
- **Services**, in file order: `api`; the search consumers; `outbox-relay`; `pricing-fx-refresh`; then infrastructure (`postgres`, `mongodb`, `elasticsearch`, `elasticvue`, `kafka`, `kafka-init`, `schema-registry`, `schema-init`, `minio`, `minio-init`, `redis`, `kafka-ui`, `mailpit`, `alloy`, `loki`, `prometheus`, `grafana`).

### Application services

`api`, `outbox-relay` and `pricing-fx-refresh` each name a build `target` alias and pass the build args the aliases need (a bare alias fails because `ENTRY_IMAGE` is required, §7):

```yaml
  outbox-relay:
    build:
      context: .
      dockerfile: Dockerfile
      target: outbox-relay
      args:
        ENTRY_IMAGE: outbox-relay
        HEALTH_PORT: 3003
        SERVICE_NAME: aliceut-outbox-relay
    image: aliceut-backend-outbox-relay:local
    container_name: aliceut_outbox_relay
    restart: unless-stopped
    environment: { NODE_ENV: production, PORT: 3003, ... }   # §5.3
    depends_on: [postgres, kafka, schema-registry: healthy; kafka-init, schema-init: completed]
    healthcheck: node -e GET http://localhost:$PORT/api/v1/health
```

A search consumer service is the anchor plus four per-service fields, nothing else:

```yaml
  search-offer-changed-consumer:
    <<: *search-consumer
    container_name: aliceut_search_offer_changed_consumer
    environment:
      <<: *search-consumer-env
      CONSUMER_GROUP: search.offer-changed
      SERVICE_NAME: aliceut-search-offer-changed
```

The compose comment records two runtime facts worth keeping here. Each consumer creates or verifies the `products` index at start-up under a Postgres advisory lock, so all of them can start together. A group may be scaled only up to its topic's partition count; `kafka-init` creates every topic with one partition, so each group is one container.

### Healthchecks

Every process exposes `GET /api/v1/health` under the global prefix on its own `PORT`; there is no unversioned `/health` alias, so a probe on `/health` would 404 forever and leave the container permanently unhealthy. The probes in compose:

| Service | Probe |
|---------|-------|
| `api` | `wget -q --spider http://localhost:3000/api/v1/health`; 30 s interval, 5 retries, 60 s start period |
| search consumers | `wget -q --spider http://127.0.0.1:3010/api/v1/health`; 30 s interval, 3 retries, 30 s start period |
| `outbox-relay`, `pricing-fx-refresh` | `node -e` HTTP GET on `http://localhost:` + `PORT` + `/api/v1/health`, exit 0 only on status 200; 30 s interval, 3 retries, 30 s start period |

The `Dockerfile` also bakes a `HEALTHCHECK` (busybox `wget` on `HEALTH_PORT`, one timing for every entry); the compose `healthcheck:` overrides it per service. What each process's health response asserts is specified in [api-design/health.md](./api-design/health.md).

### Infrastructure services

| Service | Wiring worth knowing |
|---------|----------------------|
| `postgres` | `postgres:18-alpine`, `--encoding=UTF-8 --lc-collate=C --lc-ctype=C`; `postgres_data` at `/var/lib/postgresql`; `./docker/postgres/init` mounted read-only into `docker-entrypoint-initdb.d` (first boot only, §10); `pg_isready` healthcheck |
| `mongodb` | `mongo:7`, database `aliceut_audit`; `mongosh` ping healthcheck (`$$` defers expansion to the container shell) |
| `elasticsearch` | Single node, `xpack.security` off, 512 MB heap, `memlock` unlimited, CORS enabled for the Elasticvue origin; healthcheck accepts `green` or `yellow` |
| `elasticvue` | Waits on `elasticsearch`; no healthcheck |
| `kafka` | KRaft broker+controller, two client listeners (`INTERNAL://kafka:9092`, `EXTERNAL://localhost:29092`), `KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"`, one partition and replication factor 1 by default, `KAFKA_LOG_RETENTION_HOURS: 168` as a literal |
| `kafka-init` | One-shot (`restart: "no"`), waits on `kafka` healthy, runs `docker/kafka/create-topics.sh` (mounted read-only) with `KAFKA_BOOTSTRAP` and the two retention variables |
| `schema-registry` | `_schemas` store topic, `/subjects` healthcheck |
| `schema-init` | One-shot, waits on `schema-registry` healthy; mounts `./libs/contracts`, `./tools` and `./docker/schema-init/run.sh` (parent directories, not files, so a missing file never makes Docker create a directory in the repo) |
| `minio`, `minio-init` | `mc ready local` healthcheck; `minio-init` is one-shot, runs `docker/minio/init.sh`: creates `product-images` (public read), `kyc-documents`, `user-assets` (logos made private again) and the `MINIO_ACCESS_KEY` service account with the custom least-privilege policy `aliceut-app` (`docker/minio/app-policy.json`: Get/Put/DeleteObject only; `readwrite` is detached; the user is re-added every run so a rotated secret applies). `product-images` gets anonymous `s3:GetObject` only; `kyc-documents` and `user-assets` are set private and asserted |
| `redis` | `--appendonly no --maxmemory 256mb --maxmemory-policy noeviction` |
| `kafka-ui` | Cluster `aliceut-dev`, Schema Registry attached, dynamic config off |
| `mailpit` | `MP_MAX_MESSAGES: 500`, unauthenticated SMTP accepted; healthcheck `/mailpit readyz` |
| `alloy` | Mounts `config.alloy` and only the Docker socket (discovery and tailing both go through the Docker API); no healthcheck |
| `loki` | Mounts `loki-config.yaml` and `loki_data`; no healthcheck (§13) |
| `prometheus` | Mounts `prometheus.yml`, `rules.yml` and `prometheus_data`; `/-/healthy` healthcheck |
| `grafana` | Host 3200 to container 3000; provisioning mounted read-only; waits on `loki` started and `prometheus` healthy |

### `kafka-init`

Topics are created by `docker/kafka/create-topics.sh`: the standard event topics and `STANDARD` list at `KAFKA_TOPIC_RETENTION_MS`, the three `auth.*` topics at `KAFKA_AUTH_TOPIC_RETENTION_MS`, one `<group>.dlq` per consumer group (including every `search.*` group), the three DLQs fed only by `auth.*` consumers at the 24-hour value, and `email.outbound.dlq`. The script is the single owner of these lists; keep them in step with [kafka-events.md](./kafka-events.md). Broker auto-creation is off precisely so this script is the only thing that creates a topic: an auto-created topic would take the broker's 7-day default and silently override the 24 hours the `auth.*` topics are specified at. See §9 for the reasoning on the DLQ lists.

### Adding a service

- **New search consumer group** (`apps/search`): add the Avro schema, the `consumers/<topic>/<topic>.consumer.ts` and its registry line, then one compose service (copy a `search-*-consumer` service and change `container_name`, `CONSUMER_GROUP`, `SERVICE_NAME`), the topic and DLQ in `docker/kafka/create-topics.sh`, a scrape job in `docker/prometheus/prometheus.yml`, and the service name in the Grafana logs dashboard's `service` variable. The full ordered checklist is in `apps/search/README.md` ("Where to add"); no CI matrix edit is needed because it is generated from the file tree.
- **New scheduler** (`apps/<domain>/src/schedulers/<job>/main.ts`, image `<domain>-<job>`): add a `PORTS` entry in `tools/ci/list-entries.mjs` (discovery throws and CI fails without it), a compose service with `target`, `ENTRY_IMAGE`, `HEALTH_PORT`, `SERVICE_NAME` and its own env (§5.3), a scrape job, and a unique local `PORT` so entries can also run side by side on the host.
- **New app or consumer entry in another domain**: the same, with a `PORTS` entry. The three fixed names are `api`, `outbox-relay` and `pricing-fx-refresh`; consumers of other domains still follow the per-topic entry rule until they have enough groups to justify a registry ([ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)).
- **A new domain's HTTP side** needs no compose change: `apps/api` mounts its `http/index.ts` barrel.

`node tools/ci/list-entries.mjs` prints every discovered entry (`--format=matrix` is the CI form).

---

### 6.1 Frontend portal compose

Lives at `aliceut-ecom-frontend/docker-compose.yml`; run from `aliceut-ecom-frontend/`. It starts only the three portals and needs the backend stack's `api` listening on host port 3000.

```yaml
services:
  buyer-nginx:
    image: nginx:1.27-alpine
    container_name: aliceut_buyer_nginx
    restart: unless-stopped
    ports:
      - "4200:80"
    volumes:
      - ./dist/buyer-app:/usr/share/nginx/html:ro
      - ./nginx/buyer.conf:/etc/nginx/conf.d/default.conf:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:80/"]
      interval: 30s
      timeout: 5s
      retries: 3

  # seller-nginx (4201, seller-app, seller.conf) and admin-nginx (4202, admin-app,
  # admin.conf) are identical apart from those three values.
```

There is no `depends_on: api`: the services are in different compose projects. A portal that starts before the API returns 502 on `/api/` until the API is up. During feature work prefer `ng serve` and skip these containers.

---

<a id="backend-dockerfile"></a>
## 7. Backend Dockerfile (one parameterized image per entry)

One `Dockerfile` serves every application image. The image is chosen with build args, not with a per-app target:

```bash
docker build --target entry --build-arg ENTRY_IMAGE=<image> [--build-arg HEALTH_PORT=<n>] .
```

`ENTRY_IMAGE` is required (the build fails with the list command if it is empty); entries come from the file tree (`node tools/ci/list-entries.mjs`). `tools/ci/build-entry.mjs --image=<image>` bundles the entry with esbuild into `dist/entries/<image>/main.js`: first-party code is bundled, `node_modules` stays external and is supplied by the production-deps layer, and an `externals.json` lists the packages the bundle requires. TypeScript is transpiled per file (`ts.transpileModule`, `isolatedModules`) so Nest decorator metadata is emitted; type checking is `npm run typecheck`, run in CI, not in the image build. CI (`images-check`) builds each image and smoke-checks that every external resolves in it.

| Stage | Purpose |
|-------|---------|
| `base` | `node:22.12.0-alpine` (`NODE_VERSION` arg), `WORKDIR /app`, Nx daemon and cloud off |
| `deps` | `npm ci --ignore-scripts` on the lockfile alone, with an npm cache mount |
| `entry-build` | Copies the repo and bundles the one entry named by `ENTRY_IMAGE`; asserts `dist/entries/<image>/main.js` exists |
| `prod-deps` | `npm ci --omit=dev --ignore-scripts`, so devDependencies never reach an image |
| `runtime` | Fresh `node:22.12.0-alpine`, `NODE_ENV=production`, `node_modules` from `prod-deps`, `USER node` |
| `entry` | Adds only the entry's bundle, sourcemap and `externals.json`; sets `HEALTH_PORT` (default `3000`), `HEALTH_PATH` (default `/api/v1/health`), `SERVICE_NAME` (default `aliceut-<ENTRY_IMAGE>`) and `PORT=${HEALTH_PORT}`; `EXPOSE`, a `wget` `HEALTHCHECK`, `CMD ["node", "--enable-source-maps", "dist/main.js"]` |
| `api`, `pricing-fx-refresh`, `outbox-relay` | Aliases of `entry` (`FROM entry AS <name>`) so compose can keep `target: <name>`; they need the same `ENTRY_IMAGE` and health build args, and a bare alias fails |

`HEALTH_PORT` is baked into both the probe and the `PORT` env var every process reads its listen port from, which is why a compose service that publishes or probes a different port passes the same number to `HEALTH_PORT` and `PORT`. The search consumers use `target: entry` directly with `ENTRY_IMAGE: search-consumer`.

---

<a id="nginx-proxy-configuration"></a>
## 8. nginx proxy configuration (buyer.conf example)

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Angular router history-mode fallback
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy API calls to NestJS
    location /api/ {
        proxy_pass http://host.docker.internal:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
    }

    # Gzip static assets
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
    gzip_min_length 1000;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

`seller.conf` and `admin.conf` follow the same pattern with appropriate `server_name`. These files live in `aliceut-ecom-frontend/nginx/`. `api` is not a resolvable name from the frontend compose project, so the upstream is the API's published port on the host (`host.docker.internal:3000`); the frontend compose declares `extra_hosts: ["host.docker.internal:host-gateway"]` so this also works on Linux. In dev, sit and uat the pipeline repo overrides the upstream with the environment's API address.

---

<a id="startup-order"></a>
## 9. Startup order and dependency graph

```
postgres ──────────────────────────────────────────────┐
mongodb ───────────────────────────────────────────────┤
elasticsearch ──► elasticvue                           │
elasticsearch ─────────────────────────────────────────┤──► api ──► buyer-nginx
kafka ──► kafka-init ──────────────────────────────────┤         ├─ seller-nginx
kafka ──► schema-registry ─────────────────────────────┤         └─ admin-nginx
kafka ──► kafka-ui (also waits on schema-registry)     │
redis ─────────────────────────────────────────────────┤
minio ──► minio-init ──────────────────────────────────┘

postgres + kafka + schema-registry + kafka-init + schema-init ──► outbox-relay
postgres ──► pricing-fx-refresh
postgres + kafka + schema-registry + elasticsearch + kafka-init + schema-init ──► search-*-consumer (profile search)
schema-registry ──► schema-init

loki ──► alloy
loki ──┐
       ├──► grafana
prometheus ──┘
```

Waits per service (all `service_healthy` unless noted):

| Service | Waits for |
|---------|-----------|
| `api` | `postgres`, `mongodb`, `elasticsearch`, `kafka`, `schema-registry`, `redis`, `minio`; `minio-init` and `kafka-init` completed. It does not wait on `schema-init`: `api` writes outbox rows and never talks to the registry |
| `outbox-relay` | `postgres`, `kafka`, `schema-registry`; `kafka-init` and `schema-init` completed. The relay looks up each topic's schema id and never registers one, so a subject missing from the registry would fail every publish to that topic until it existed |
| `pricing-fx-refresh` | `postgres` only. It writes outbox rows, which the single relay ships |
| `search-*-consumer` | `postgres`, `kafka`, `schema-registry`, `elasticsearch`; `kafka-init` and `schema-init` completed |
| portal nginx | Nothing: they are in another compose project (§6.1) |

The `api` wait on `minio-init` means the application's MinIO service account and the three buckets exist before the first upload request, and its wait on `kafka-init` means every Kafka topic exists with its own retention before anything publishes or subscribes.

**`kafka-init` runs once and is idempotent.** It creates every event topic in [kafka-events.md § 1](./kafka-events.md#topic-summary) and one dead-letter topic per consumer group [§ 4](./kafka-events.md#dlq-topics), plus `email.outbound.dlq` — the one dead-letter topic that is not a consumer group's, holding emails whose SMTP delivery failed three times — with `--if-not-exists`, one partition and replication factor 1 each, at 7-day retention — except the three `auth.*` topics and the three DLQs fed only by them, which are created at 24 hours because those payloads carry a raw single-use credential token.

**The `AUTH_DLQ` list is why the DLQ loop is two loops.** A dead-lettered message carries the original envelope and payload ([conventions/kafka-events.md § DLQ](../../conventions/kafka-events.md#dlq-topology)), so a `notification.password-reset` failure parks a live `reset_token` in `notification.password-reset.dlq`. Provisioned from `KAFKA_TOPIC_RETENTION_MS` with the rest, that token would sit in the broker log for seven days — on the one path where the notification never reached the user and an operator is therefore going to open the topic and read it, which is the exposure the 24-hour `auth.*` retention exists to close. The rule is a DLQ takes the **longest** of its source topics' retentions ([kafka-events.md § 3](./kafka-events.md#topic-retention)); `notification.email-verification`, `notification.password-reset` and `notification.password-changed` each subscribe to exactly one 24-hour topic, so for them the longest is 24 hours. `platform.audit.dlq` stays at seven days because that group also consumes 7-day topics and a genuine maximum is what the rule asks for. Broker auto-creation is off (§6), so this container is the only thing that creates a topic: with auto-creation on, the first producer to reach an unprovisioned `auth.*` topic would have created it at the broker default of 7 days and held live password-reset tokens in the log for seven times the intended window, with nothing in the topology to notice. Running to completion before the application services start also keeps it clear of the migrations.

**`schema-init` runs once and is idempotent** ([ADR-0012](../../decisions/0012-avro-subjects-registered-by-ci-and-schema-init.md)). It runs the same script CI runs ([conventions/kafka-events.md § 2](../../conventions/kafka-events.md#schema-registry)): per subject it sets `BACKWARD`, skips a schema already registered, tests a changed one against the latest version and refuses it if incompatible, then registers it. `docker/schema-init/run.sh` is a thin wrapper that skips cleanly (exit 0) while `tools/avro/register-schemas.js` or the `.avsc` files do not exist, and otherwise `exec`s the script, so an incompatible schema fails the container and with it every service that waits on it. The schemas and the script are bind-mounted read-only from the backend repo, so the stack registers exactly the files the running build was compiled against. Nothing else writes to the registry, so a stack started without this container publishes nothing. The relay and the search consumers wait on it; `api` and `pricing-fx-refresh` do not.

The observability stack is a second, independent root: `alloy` and `grafana` wait on `loki`, and `grafana` additionally on `prometheus`. Nothing in the application graph waits on any of them, and that is deliberate — a collector outage must not stop the API from booting. The dependency runs the other way: Alloy discovers containers through the Docker API, so it picks up services that started before it without needing to be told about them.

### The Elasticsearch index is not a service in this graph

There is no `elasticsearch-init` container and there will not be one. The search app creates the `products` index itself: every search consumer process runs `ProductsIndexBootstrap` in `onModuleInit`, before its consumer starts, under a Postgres advisory lock (waiters poll `pg_try_advisory_lock` for up to 120 s), so simultaneous starts are safe and no consumer can index a document into a missing or unmapped index. It reads the index, creates it with the mapping if absent, warns on drift if present, and never mutates a live index; a failure (Elasticsearch down, mapping drift) stops the process. A mapping change therefore makes an existing local index fail that check once, and the local index must be deleted after changing the mapping (`apps/search/README.md`).

`minio-init` looks like a precedent and is not one. Buckets must exist before *any* process starts, and several services touch them; this index has one moment it is needed, which is inside the processes that write it. A one-shot init container would instead race the migrations and the app, need its own image carrying an Elasticsearch client, and make the index conditional on someone remembering to include it in their `docker compose up`. `kafka-init` is not the counter-example it looks like: its work is per topic rather than per process, several services depend on its output, and one of its settings is a security control no application code could apply to a topic the broker had already created.

---

<a id="development-workflow"></a>
## 10. Prerequisites and development workflow

### Prerequisite — build the frontend before starting nginx

The three nginx services bind-mount `./dist/<app>` from the frontend repo (§1). Compose does not build the Angular apps. **Build them first**, from `aliceut-ecom-frontend/`:

```bash
npm run build:buyer && npm run build:seller && npm run build:admin
```

Skipping this step is not a build failure — the containers start, mount an empty or missing directory, and every request returns 403 or 404. Rebuild after any frontend change; nginx serves whatever is on disk, so no container restart is needed.

### Prerequisite — the `docker/` config files must exist

`alloy`, `loki`, `prometheus` and `grafana` bind-mount configuration from `aliceut-ecom-backend/docker/` (§1). These are committed files, not generated ones, and each fails differently when absent: Docker creates a **directory** where a missing bind-mounted file was expected, so Alloy starts and exits on a parse error, Prometheus starts with no scrape targets and reports healthy while collecting nothing, and Grafana starts with no datasource so every panel reads "No data". The Alloy config is specified in [observability.md §5](../../conventions/observability.md#alloy-config); Grafana's provisioning directory must declare Loki and Prometheus as datasources so the stack is query-ready on first boot.

`prometheus.yml` has one `scrape_configs` job per process, each with `metrics_path: /metrics` and a literal container-network target: `api:3000`, `outbox-relay:3003`, `pricing-fx-refresh:3002`, and one `search-<topic>-consumer:3010` job per consumer group. Those targets and the path are **literals in `prometheus.yml`, not `${PORT}` and `${METRICS_PATH}`.** Prometheus performs no environment substitution in its config file — the only expansion it ships is `--enable-feature=expand-external-labels`, which applies to `external_labels` and nothing else — so a `${PORT}` in a `targets` list is a parse failure at boot, not a fallback to a default. The duplication with the compose `PORT` values is real and unavoidable: the Nest processes do expand `PORT` and `METRICS_PATH`, so changing either in `docker-compose.yml` without editing `prometheus.yml` by hand leaves Prometheus scraping the old address and reporting healthy while it collects nothing. That is the failure this paragraph exists to make findable. A target reads DOWN whenever its service is not running as a container, including while it runs on the host.

### First run

```bash
# From aliceut-ecom-backend/. Optional: override any dev default
cp docker/.env.compose.example .env

# Start everything except the search consumers: api, outbox-relay, pricing-fx-refresh + infra
docker compose up -d

# ...or add the search consumers (profile "search")
docker compose --profile search up -d

# ...or start only the infra you need and run the apps on the host (see "Host mode" below)
docker compose up -d --no-deps postgres kafka kafka-init schema-registry schema-init elasticsearch redis minio minio-init mongodb

# Snapshot the Postgres volume before applying any schema change (NFR-11)
docker run --rm -v aliceut-backend_postgres_data:/data -v "$PWD/backups:/backup" \
  alpine tar czf /backup/postgres_data_$(date +%Y%m%dT%H%M%S).tar.gz -C /data .

# Apply raw-SQL migrations in filename order (operator-triggered; TypeORM never
# synchronizes schema). 0001_create_extensions runs first and must — see below.
npm run migration:run

# Portals: from aliceut-ecom-frontend/ (separate compose project, needs the API on :3000)
#   npm run build:buyer && npm run build:seller && npm run build:admin
#   docker compose up -d
```

Stop application containers with `docker compose stop api outbox-relay pricing-fx-refresh <search-...-consumer ...>`.

`npm run migration:run` wraps the TypeORM migration CLI over the raw SQL files in `aliceut-ecom-backend/migrations/phase-1/` (BRD §12: TypeORM with raw-SQL migrations; `synchronize` is off in every environment). Migrations are never applied automatically on container start — see [conventions/database-migrations.md](../../conventions/database-migrations.md).

They run in filename order, and that order is load-bearing rather than tidy: `0001_create_extensions` must be a real named migration and must execute **before** the `pricing` schema migration, because `pricing.offer_price`'s `EXCLUDE USING gist` constraint fails at creation time without `btree_gist`. Reordering them, or folding the extension into a later file, breaks `migration:run` on a fresh database — the failure is at `CREATE TABLE` time, not at first use. The next subsection says exactly why the extension is needed.

### Host mode

Each app can run on the host instead of as a container, against the infra containers:

```bash
npm run dev:api               # nx run api:serve, port 3000
npm run dev:outbox-relay      # nx run outbox-relay:serve, port 3003
npm run dev:search-consumer   # one consumer group; optional name: npm run dev:search-consumer -- offer-changed
```

Copy `apps/<app>/.env.example` to `apps/<app>/.env` (read before the repo-root `.env`); the committed values already match the published host ports and dev credentials. Running outside `aliceut_backend` means services are reached through their published host ports: `KAFKA_BROKERS=localhost:29092` (the EXTERNAL listener), `DATABASE_URL` on `localhost:5432`, `MINIO_ENDPOINT` on `localhost:9000`. Host-mode logs go to the terminal, not Loki (Alloy tails containers only), and the corresponding Prometheus targets read DOWN. Stop the container of an app before running it on the host, or its port is already taken. The search consumer helper picks the group with `CONSUMER_GROUP`; an unknown name fails with the valid list.

### What the `docker/postgres/init` mount is not for

`./docker/postgres/init` is mounted into `docker-entrypoint-initdb.d` (§6, `postgres`) and holds **roles and grants only**, and today it holds none (the platform has exactly one database principal, see [database-migrations.md](../../conventions/database-migrations.md)). Never schema. Schema comes exclusively from the TypeORM raw-SQL migrations run above (BRD §12, NFR-18), because those are versioned and recorded in the migration state table. Anything applied through the initdb mount bypasses that table entirely: the objects exist but no migration is recorded, so the next `migration:run` tries to create them again, and a volume that already has data silently diverges from a volume created fresh. Postgres also runs that directory exactly once — when `postgres_data` is empty — so a statement added there later never executes for any existing developer. The directory name invites the mistake; this paragraph is here so the answer is written down.

### Required extension

Migration `0001_create_extensions` exists solely to run `CREATE EXTENSION IF NOT EXISTS btree_gist;`, and it is numbered `0001` so that it precedes the `pricing` migration. The `EXCLUDE USING gist (offer_id WITH =, tstzrange(starts_at, ends_at) WITH &&)` constraint on `pricing.offer_price` ([data-model-erd.md](./data-model-erd.md#table-pricing-offer-price)) splits into two operands. The range half is core — built-in `range_ops` covers `WITH &&`. The `offer_id WITH =` half is not: `offer_id` is `UUID`, core PostgreSQL 18 ships no GiST operator class for `uuid`, and `gist_uuid_ops` comes only from `btree_gist`. Without the extension the migration fails with `data type uuid has no default operator class for access method "gist"`. The ERD carries the same rationale next to the constraint.

**This does not require a custom image.** `btree_gist` is a bundled contrib module already present in the official `postgres:18-alpine` image, and it is trusted in PG13+, so the database owner creates it without superuser — **no custom Dockerfile and no privileged migration step**. The rule it has to satisfy is bundled contrib versus third-party module, not extension versus no extension: that is the same distinction that rejects `pg_cron` in the design-decision list below. NFR-18 portability carries one caveat: a managed Postgres that blocks contrib modules blocks this constraint. No other extension is required in Phase 1.

---

<a id="port-summary"></a>
## 11. Port summary

| Service | Host port | Access URL |
|---------|-----------|------------|
| buyer-nginx | 4200 | http://localhost:4200 |
| seller-nginx | 4201 | http://localhost:4201 |
| admin-nginx | 4202 | http://localhost:4202 |
| api | 3000 | http://localhost:3000/api/v1 |
| pricing-fx-refresh | — | `PORT` 3002, in-network only; probed by its compose healthcheck and scraped by Prometheus. Read it with `docker compose exec pricing-fx-refresh wget -qO- http://localhost:3002/api/v1/health` |
| outbox-relay | — | `PORT` 3003, in-network only; same pattern (`docker compose exec outbox-relay wget -qO- http://localhost:3003/api/v1/health`) |
| search-`<topic>`-consumer (x12) | — | `PORT` 3010 in each container, in-network only (every container has its own network namespace, so they share the number) |
| postgres | 5432 | `psql -h localhost -U aliceut_app aliceut` |
| mongodb | 27017 | `mongosh mongodb://localhost:27017/aliceut_audit` |
| elasticsearch | 9200 | http://localhost:9200 |
| elasticvue | 9280 | http://localhost:9280 |
| kafka | 29092 | `kafka:9092` (INTERNAL), `localhost:29092` (EXTERNAL, host tooling) |
| schema-registry | 8081 | http://localhost:8081/subjects |
| kafka-ui | 8080 | http://localhost:8080 |
| minio (S3 API) | 9000 | http://localhost:9000 |
| minio (console) | 9001 | http://localhost:9001 |
| redis | 6379 | `redis-cli -h localhost` |
| mailpit (web inbox) | 8025 | http://localhost:8025 |
| mailpit (SMTP) | 1025 | `mailpit:1025` in-network; `localhost:1025` for host-mode dev |
| grafana | 3200 | http://localhost:3200 — **not 3000**, which is `api` |
| prometheus | 9090 | http://localhost:9090 |
| loki | 3100 | `logcli --addr=http://localhost:3100` |
| alloy | 12345 | http://localhost:12345 (component health UI, development only) |

Every host port in this table is distinct, and two of them are near-collisions worth stating: Grafana's container port **is** 3000 and is published on 3200 because `api` holds host 3000; Loki's 3100 is not a Grafana port despite the adjacent number. The in-network application ports (3000, 3002, 3003, 3010) are the local defaults from `PORTS` in `tools/ci/list-entries.mjs`; each entry has its own number so entries can also run side by side on the host. A deployed environment such as Kubernetes sets `PORT` itself and may share one number, because every pod has its own IP.

---

<a id="operations-and-alerting"></a>
## 12. Operations and alerting

Logging, correlation-ID propagation and the collector stack are governed by [conventions/observability.md](../../conventions/observability.md). Alloy, Loki, Prometheus and Grafana run in this compose file (§2), so every observation point below is live infrastructure a developer can open, not a future capability. Two conditions must raise an alert in V1.

| Condition | Threshold | How it is observed in V1 |
|---|---|---|
| Outbox relay lag | oldest `PENDING` row in `platform.outbox_event` older than **30 s** | The `outbox-relay` process computes the lag as `now() - min(created_at) WHERE publication_status = 'PENDING'` and reports it on its health endpoint (`GET http://outbox-relay:3003/api/v1/health`, in-network). The same value is exposed as `aliceut_outbox_oldest_pending_age_seconds` on the relay's `METRICS_PATH`, scraped by the `prometheus` service (job `outbox-relay`), so the alert is a threshold rule on that gauge and the history is queryable in Grafana (http://localhost:3200). Age is the gauge the rule fires on, not `aliceut_outbox_pending`: a steady small pending count with a climbing age is a stuck relay, while a large count with a flat age is a busy one, so alerting on depth would page on throughput. Read `aliceut_outbox_pending` beside it for the size of the backlog once the rule has fired. The health endpoint remains the container-level probe: the relay's lock and backlog are non-fatal checks there, while Postgres, Kafka and Schema Registry are fatal. |
| DLQ non-empty | **any** message on any `<consumer_group>.dlq` topic | Kafka UI (http://localhost:8080) → cluster `aliceut-dev` → Topics, filtered to `*.dlq`: any topic with a non-zero message count is a live alert. Consumer lag per group is on the same screen. DLQ naming and the alert requirement come from [conventions/kafka-events.md §5](../../conventions/kafka-events.md). This one is screen-only in V1 and deliberately so: no gauge reports DLQ depth, and the consumer health check passes with an assignment held even while that group is dead-lettering every message, so a green probe is not evidence of an empty DLQ. |

`docker/prometheus/rules.yml` currently carries two alert rules: `OutboxRelayLockMissing` (`absent(aliceut_outbox_relay_lock_held{job="outbox-relay"} == 1)` for 5 minutes) and `ConsumerNotAssigned` (`aliceut_consumer_assigned_partitions{job=~"search-.*-consumer"} == 0` for 10 minutes). A threshold rule on `aliceut_outbox_oldest_pending_age_seconds` at 30 s is not in that file yet; until it is, the lag condition above is read from the gauge and the dashboard.

The `*.dlq` filter is expected to match one topic per consumer group in [backend-module-architecture.md](./backend-module-architecture.md#module-summary-table), plus `email.outbound.dlq`, all of them created by `kafka-init` at start-up rather than on first failure. A dead-letter topic is per *consumer group*, not per event topic, and two groups subscribe to more than one topic — `platform.audit` to nearly every topic, and `inventory.fulfillment-refunded` to both `fulfillment.refunded` and `fulfillment.refund_suspended_seller` — so the DLQ count is deliberately **not** the event-topic count in [kafka-events.md §1](./kafka-events.md#topic-summary) and the two must not be reconciled against each other. `email.outbound.dlq` belongs to no group: it holds the *email* after three failed SMTP attempts, while the event that produced it was processed correctly and is not dead-lettered ([kafka-events.md § 4](./kafka-events.md#dlq-topics)). A group with no `.dlq` topic on that screen is a wiring defect, not a quiet success.

Neither condition is self-clearing. A non-empty DLQ stays non-empty until an operator replays or discards the messages, so the alert is a work queue, not a transient.

### Where the numbers come from

The health response contract is [api-design/health.md](./api-design/health.md); that file still describes the retired `workers` process and is superseded for this topology by this section and the app READMEs until it is rewritten. What matters here is the wiring:

- **The endpoint** is `GET /api/v1/health` on each process's own `PORT`, unpublished to the host for every process except `api`, and called by the compose healthcheck. It sits under the global prefix and has no unversioned alias, which is why the probes target the prefixed path — a healthcheck on `/health` would 404 forever and the container would never become healthy.
- **Healthy means more than "the port answers."** Each entry reports what it exists to do: the relay reports its advisory lock and backlog, and a search consumer reports its Kafka partition assignment alongside Postgres, Kafka, Schema Registry and Elasticsearch (all fatal for a consumer). A running consumer whose partitions were all revoked is visible as `aliceut_consumer_assigned_partitions == 0`, which is what makes a silent consumer visible without reading a screen.
- **The gauges the alert rules evaluate** are on `METRICS_PATH` (`/metrics`) of the process that owns them: `aliceut_outbox_pending`, `aliceut_outbox_oldest_pending_age_seconds`, `aliceut_outbox_failed` and `aliceut_outbox_relay_lock_held` on `outbox-relay`; `aliceut_consumer_assigned_partitions` (labelled by consumer group) on each search consumer. Names are owned by `health.md` and the apps; the `prometheus` service in §6 scrapes them, one job per process.
- **Dashboards and alerts keyed on image names** must use the compose service name or the `group` label, not an image name: all the search consumers share the `search-consumer` image ([ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)).

The division of labour is deliberate: the health endpoint is for the container probe, the metrics path for alert rules and dashboard history.

### Accepted V1 risk — neither Prometheus nor Loki has a retention policy

Both have named volumes (§4) and neither is given a retention flag. That is a decision, not an omission, and it has two different consequences worth knowing before a developer trusts either store:

- **Prometheus silently drops history at 15 days** — its default `--storage.tsdb.retention.time`. A query over a longer window returns a shorter series with no warning, so "the lag was fine last month" is not a question this stack can answer.
- **Loki grows without bound.** The compactor's retention is off by default, so nothing deletes old chunks and the `loki_data` volume expands until the disk fills. The failure surfaces as the whole Docker host running out of space, not as Loki reporting a problem.

Neither is fixed in V1 because a retention policy nobody will observe on a laptop is not worth the config surface, and the cheap mitigation already exists: `docker compose down -v` discards both volumes. No environment variable is introduced for either — a knob implies someone tuned it.

### Accepted V1 risk — KYC uploads are not scanned for malware

No antivirus or scanner sidecar runs in V1. A seller can upload a file that is a valid PDF or JPEG by extension, MIME sniff and size, and still carries a malicious payload; an admin who downloads it and opens it locally is exposed. This is recorded rather than fixed: a scanner is real infrastructure with real operational burden and is not in BRD scope. The mitigations that do exist narrow it to that single path:

- The `kyc-documents` bucket is private. No public URL and no anonymous download policy — contrast `product-images`, which is public-read (`minio-init`, §6).
- Read access is a short-lived presigned GET issued only to an authenticated ADMIN. No buyer, seller or unauthenticated caller can retrieve another party's document.
- Uploads are validated on extension **and** sniffed MIME type **and** size, against an allowlist of PDF, JPEG and PNG only. Extension alone is not sufficient and is not used alone. Size and count are bounded by `KYC_UPLOAD_MAX_BYTES` (10 MB) and `KYC_UPLOAD_MAX_FILES` (5), declared on `api` only (§5.3) — the enforcement is in the multipart request path, and no other process reads the bytes.
- The admin portal never renders a document inline. Documents download, so there is no browser-side execution or preview path.

**V2 remedy:** a scanner sidecar (ClamAV or equivalent) between upload and the document becoming admin-visible, with the object quarantined until it returns clean.

---

<a id="design-decisions"></a>
## 13. [DESIGN DECISIONS]

- **[DESIGN DECISION]** Each code repo owns the local compose for what it defines: the backend repo runs every service except the portals, the frontend repo runs the three nginx portals ([ADR-0028](../../decisions/0028-compose-lives-in-the-code-repos-infra-repo-retired.md)). The former `aliceut-ecom-infra` repo is retired. No bind mount leaves its repo, so a service or config change is one PR. Dev, sit and uat are deployed from `aliceut-ecom-utility-pipeline`, layered over these files.
- **[DESIGN DECISION]** One image per runtime entry, one shared `Dockerfile`, no `workers` container. HTTP for every domain is the single `api` image; each scheduler and consumer entry is its own image and its own compose service; the outbox relay is the single `outbox-relay` image, not per domain. This replaces the earlier single `workers` process that hosted the relay, every consumer and every scheduler: one failing consumer group or job no longer takes the others down, and each entry scales and restarts on its own. Search consumers are the one exception to one-image-per-entry: every search group runs from one `search-consumer` image, one container each, selected by `CONSUMER_GROUP` ([ADR-0038](../../decisions/0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md)).
- **[DESIGN DECISION]** Every process reads its listen port from the one env var `PORT`, and every process serves `GET /api/v1/health` and `METRICS_PATH` on it. There is no per-process port variable. Unpublished processes (`outbox-relay`, `pricing-fx-refresh`, the search consumers) are probed inside the container and scraped inside the network.
- **[DESIGN DECISION]** Kafka uses KRaft mode (no ZooKeeper). `apache/kafka:3.8.0` ships with KRaft; a `CLUSTER_ID` is pre-generated. This removes ZooKeeper as a dependency, reducing the compose service count.
- **[DESIGN DECISION]** Kafka advertises two client listeners, `INTERNAL://kafka:9092` and `EXTERNAL://localhost:29092`. A broker can advertise only one address per listener, and `kafka:9092` is unresolvable from the host while `localhost:29092` is unreachable from inside the network. Publishing host port 9092 is deliberately avoided: a host client connecting there would be redirected to `kafka:9092` and fail confusingly. In-network clients (the application services, `schema-registry`, `kafka-ui`) use `KAFKA_BROKERS=kafka:9092`; host tooling and host-mode development use `localhost:29092`.
- **[DESIGN DECISION]** Postgres stays on the stock `postgres:18-alpine` image. No custom image and no in-database scheduler: all scheduled work runs in scheduler entries (one image per job, for example `pricing-fx-refresh`) via `@nestjs/schedule`. See [backend-module-architecture.md](./backend-module-architecture.md#scheduled-tasks) for the job inventory and [cleanup-jobs.md](./cleanup-jobs.md) for the per-job schedule and env var. The distinction that matters is bundled versus third-party: the official image ships the standard contrib modules, so `btree_gist` is a plain `CREATE EXTENSION` in migration `0001` (§10) and needs no Dockerfile. `pg_cron` is not a contrib module — it would require building or sourcing a different image, which is what this decision rejects.
- **[DESIGN DECISION]** `outbox-relay` and `pricing-fx-refresh` each run as a single instance in V1. The relay holds a Postgres advisory lock, so a second replica would only idle; the scheduler takes a `pg_advisory_lock` keyed on the job name before doing work, so a second replica would only skip its ticks. A second replica is therefore safe by construction rather than by convention, and the compose file sets no replica count. Consumer scale is bounded by partitions: a group scales only up to its topic's partition count, and every topic has one partition today.
- **[DESIGN DECISION]** The three nginx services bind-mount host build output rather than baking the Angular bundles into images. Rebuilding a frontend is then a `npm run build:*` away with no image rebuild and no container restart, which is the right trade for local development. The cost is that the build is a documented prerequisite (§10) rather than something compose guarantees; a clean clone with no `dist/` serves 403/404 until the build runs. V2 (Kubernetes) bakes the bundles into images.
- **[DESIGN DECISION]** `docker/postgres/init` is mounted into `docker-entrypoint-initdb.d` and holds **only** first-boot roles and grants. Postgres runs that directory exactly once, when `postgres_data` is empty. Neither schema nor extensions are placed there: migrations are operator-triggered and versioned, an initdb-executed statement is recorded in no migration state table, and `btree_gist` therefore belongs in migration `0001_create_extensions` (§10) where the ordering against the `pricing` migration is explicit and enforced by filename.
- **[DESIGN DECISION]** The observability stack — `alloy`, `loki`, `prometheus`, `grafana` — is part of the Phase 1 compose file, not a later phase. `conventions/observability.md` specifies structured logging, correlation-ID propagation and a Loki-backed debugging workflow throughout; every one of those is unusable without somewhere for the logs to go, and §12's alert conditions need a real metrics store behind them. The four services are configured from committed files under `docker/`, so the stack is query-ready on first boot rather than after a manual Grafana setup session.
- **[DESIGN DECISION]** Grafana publishes on host **3200**, mapped to its own container port 3000. Host 3000 belongs to `api`. Two services cannot bind the same host port — compose fails the second one at start with `port is already allocated` — so this is a correctness constraint, not a preference. Loki's 3100 and Grafana's 3200 are adjacent by coincidence and are unrelated services.
- **[DESIGN DECISION]** `alloy` carries no healthcheck. Its image ships neither `wget` nor `curl`, and the Alloy binary has no readiness subcommand, so any probe written here would be a guess that either always fails or always passes — the same class of silent bug as a healthcheck against a tool the image does not contain. Alloy's failure mode is visible instead: Loki returns no rows, and Alloy's own UI on `:12345` reports per-component health. Nothing in the graph waits on Alloy, so an unhealthy collector cannot block a boot. `loki` carries none either: `grafana/loki:3.7.7` ships no shell, `wget` or `curl` ([ADR-0031](../../decisions/0031-compose-images-loki-probe-and-alloy-scope.md)); probe it from the host with `curl http://localhost:3100/ready`, which answers 503 for about 15 s after start, then 200. `alloy` and `grafana` use `service_started` for it.
- **[DESIGN DECISION]** Loki publishes 3100 to the host even though only Grafana queries it in normal use, because `observability.md` §7's post-test debugging workflow runs `logcli` from the host against that API. Alloy's 12345 is published for the same reason — component health during config work — and both are development-only exposures.
- **[DESIGN DECISION]** Mailpit (`axllent/mailpit`, pinned in compose) is the V1 SMTP sink: web inbox on 8025, SMTP on 1025. Phase 1 has 21 `ET-*` templates and the notifications consumers need somewhere to send, so email verification, KYC correspondence and low-stock digests are testable end to end. Mailpit accepts unauthenticated plaintext SMTP, so `SMTP_USER` and `SMTP_PASS` stay empty in development while remaining required against a real relay. SMTP configuration belongs only to the notifications consumer entries — notifications are Kafka consumers, never inline in an HTTP handler — so `api` has no mail path at all. No notifications entry exists yet, so no current service sets SMTP variables; Mailpit starts regardless. The inbox is in-memory with `MP_MAX_MESSAGES: 500`: a restart clears it, which is correct when the alternative is a developer clicking a stale verification link.
- **[DESIGN DECISION]** Elasticsearch `xpack.security.enabled=false` for development simplicity. Production deployment must enable TLS and authentication. Elasticvue is published on 9280 and the node allows CORS for that origin only; it is a development tool.
- **[DESIGN DECISION]** The Elasticsearch `products` index is created by each search consumer process at start, under a Postgres advisory lock, not by an init container (§9). The index has one logical writer and one moment it is needed, so the code that writes it is the right owner; `minio-init` exists because buckets must precede every process, which is a different shape of problem.
- **[DESIGN DECISION]** Grafana's anonymous role is `Viewer`, not `Admin`. Anonymous access itself stays enabled — opening a dashboard without a login is the point of a development stack — but an anonymous `Admin` on a published port can edit datasources, and a Grafana datasource is a credentialed connection to Loki and Prometheus. That makes `Admin` a path to repointing where the platform's logs are read from, not merely dashboard vandalism. Editing is what `GF_SECURITY_ADMIN_PASSWORD` is for. Do not restore `Admin` as a convenience.
- **[DESIGN DECISION]** Object storage uses MinIO, in the community-fork image `pgsty/minio` (the upstream `minio/minio` tag is no longer pullable, [ADR-0031](../../decisions/0031-compose-images-loki-probe-and-alloy-scope.md); override with `MINIO_IMAGE`). Three buckets: `product-images` (public read, served via presigned URLs or direct path), `kyc-documents` (private; NestJS generates short-lived presigned GET URLs on demand), `user-assets` (business logos; private, read only through presigned GET URLs). The process that sends the `notification.order-summary` email will need `MINIO_PUBLIC_ENDPOINT`, `MINIO_USER_ASSETS_BUCKET` and `LOGO_URL_TTL_SECONDS` (default 604800 = 7 days) to presign the ET-01 logo from the event's `buyer_business_logo_key` for the public host, since the host is part of the signature and `minio:9000` is unreachable to a recipient ([ADR-0023](../../decisions/0023-event-logos-carry-an-object-key-the-consumer-presigns.md)); that consumer entry does not exist yet, so only `api` receives MinIO variables today. `minio-init` runs `mc anonymous set none local/user-assets/logos` so a volume initialised under the superseded public design is made private again. `minio-init` is a one-shot service that creates the three buckets and the `MINIO_ACCESS_KEY` service account with the custom least-privilege `aliceut-app` policy (no bucket or policy actions); it is idempotent, so re-running compose on an existing volume is a no-op. The application authenticates with that service account, never with the root credentials — the root credentials exist only for `minio-init` and the console. `api` waits on `service_completed_successfully` so no upload can precede the account.
- **[DESIGN DECISION]** Schema Registry uses Community License (`confluentinc/cp-schema-registry:7.7.0`). No commercial license key required. Does not use Schema Linking, exporters, or RBAC security plugin.
- **[DESIGN DECISION]** Redis (`redis:7-alpine`) is ephemeral — no persistent volume. JWT revocation keys (`auth:revoke_before:{userId}`) carry a 960 s TTL (15-min JWT lifetime + 60 s buffer). If Redis restarts in development, the worst-case window for a revoked token is at most 15 minutes until the access JWT expires naturally. Persistent storage is not justified for this TTL. `maxmemory 256mb` bounds growth, with `maxmemory-policy noeviction` — this instance also holds the 60-second single-use OAuth authorization code, which must never be evicted; an eviction-enabled cache belongs on a separate instance. Only `api` depends on Redis; the relay, the scheduler and the consumers process Kafka events or timers and do not validate JWTs.
