# Health API

**Status:** Complete  
**Module:** `Platform`  
**Parent:** [API Design Index](../api-design.md)  
**Source of truth:** [BRD v1.4](../../requirements/BRD.md), [docker-compose-topology](../docker-compose-topology.md)  
**Conventions:** [api-conventions.md](../../../conventions/api-conventions.md) — response envelope and error shape. Correlation-ID propagation, the error envelope and rate-limit headers apply to every endpoint in this document and are stated once in [api-design.md § 1 Conventions](../api-design.md#conventions). Neither probe is paginated and neither returns a monetary amount.

---

## Summary

- [Endpoint Index](#endpoint-index)
- [DB Mapping](#db-mapping) — [`api`](#api), [`outbox-relay`](#outbox-relay), [consumer processes](#consumer-processes), [scheduler processes](#scheduler-processes)
- [Endpoints](#endpoints) — [`api` health check](#health-check), [background-process health checks](#workers-health-check) (`outbox-relay`, consumer, scheduler)

<a id="endpoint-index"></a>
## Endpoint Index

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | [`/health`](#health-check) | PUBLIC | `api` liveness + readiness probe — probes every runtime dependency in parallel |
| `GET` | [`/health`](#workers-health-check) | PUBLIC | `outbox-relay`, consumer and scheduler liveness + readiness probe — each process reports the dependencies it uses plus its own state |

**Path:** the endpoint is mounted under the global prefix, so the absolute path is `/api/v1/health` — the path the compose healthcheck targets. There is no unversioned alias.

**One route name, one probe per process.** The backend is app-per-domain: `api` (port 3000), `outbox-relay` (3003), one image per scheduler (today only `pricing-fx-refresh`, 3002) and one consumer image per domain (today `search-consumer`, 3010, one container per `CONSUMER_GROUP`). Every one of them is a separate container that reads its port from `PORT` and answers `/api/v1/health` under the same global prefix; the ports are in [docker-compose-topology.md](../docker-compose-topology.md). Only the `api` route is proxied by nginx; the background-process routes are reachable on the `aliceut_backend` network only, by the compose healthcheck and by Prometheus. The `api` probe answers "can this process serve a request"; the others answer "can this process do its one background job". There is no longer a single `workers` process, so no `workers` endpoint, `PORT_WORKERS` or `WorkersModule`. The probe sets are built in `libs/platform/src/health/` (`HealthModule.forApi`, `forRelay`, `forConsumer`, `forScheduler`) and each entry owns its own health controller.

**Single endpoint, two questions.** One route answers both liveness and readiness; the caller distinguishes them by the `fatal` flag on each check rather than by hitting a second path:

- **Liveness** — is the process itself alive? Answered by the response arriving at all. No dependency can make the process fail this: a container is never restarted because Elasticsearch is down.
- **Readiness** — can the process serve traffic? `status` is `ok` only when every check marked `fatal: true` is `up`. A non-fatal dependency being `down` yields `status: "degraded"` with HTTP `200`, so the container keeps serving the traffic it still can.

---

<a id="db-mapping"></a>
## DB Mapping

### `api`

| Endpoint | Dependency | Probe | Fatal |
|----------|-----------|-------|-------|
| `GET /health` (`api`) | Postgres | `SELECT 1` | Yes — no request can be served without it |
| | Redis | `PING` | Yes — `JwtAuthGuard` reads `auth:revoke_before:{userId}` on every authenticated request ([auth-jwt-design § Auth guards](../../../conventions/auth-jwt-design.md#auth-guards)) |
| | MongoDB | `db.runCommand({ ping: 1 })` | No — only the audit and activity consumers write to it |
| | Elasticsearch | `GET /_cluster/health` | No — search degrades to unavailable; catalog browse still works from Postgres |
| | Kafka | `admin.listTopics()` | No — the outbox relay retries; API writes still commit |
| | Schema Registry | `GET /subjects` | No — same reasoning as Kafka; the relay cannot serialize until it returns |
| | MinIO | `mc ready` equivalent — `GET /minio/health/live` | No — image and document upload fails; the rest of the API is unaffected |

Seven dependencies are probed. The list is maintained against the service list in [docker-compose-topology.md](../docker-compose-topology.md) — do not state a count anywhere else in this document, so the two cannot drift.

<a id="outbox-relay"></a>
### `outbox-relay`

Built (`apps/outbox-relay`, port 3003). Probe set: `buildRelayProbes` in `libs/platform/src/health/probe-factories.ts`.

| Endpoint | Check | Probe | Fatal |
|----------|-------|-------|-------|
| `GET /health` (`outbox-relay`) | Postgres | `SELECT 1` | Yes — the relay reads and updates `platform.outbox_event` |
| | Kafka | `admin.listTopics()` | Yes — the relay cannot publish without a broker |
| | Schema Registry | `GET /subjects` | Yes — the relay cannot serialize Avro without it, so the outbox drains nowhere |
| | Outbox relay | the relay's advisory-lock state and outbox backlog | No — see the note below |

No MongoDB, Elasticsearch, MinIO or SMTP probe: the process never touches them.

<a id="consumer-processes"></a>
### Consumer processes

Built for `search` only (`apps/search`, image `search-consumer`, port 3010, one container per `CONSUMER_GROUP`). Probe set: `buildConsumerProbes`. Consumer images of the other domains are planned and are expected to use the same `HealthModule.forConsumer()` set; that is not yet built.

| Endpoint | Check | Probe | Fatal |
|----------|-------|-------|-------|
| `GET /health` (consumer) | Postgres | `SELECT 1` | Yes — the `platform.processed_event` dedupe store |
| | Kafka | `admin.listTopics()` | Yes — a consumer with no broker has nothing to do |
| | Schema Registry | `GET /subjects` | Yes — the consumer cannot deserialize Avro without it |
| | Elasticsearch | `GET /_cluster/health` | Yes — the index the search consumer writes; fatal here, non-fatal on `api` |
| | Consumers | every consumer group the process registered has at least one assigned partition | Yes — an unassigned group is a silently stopped consumer |

No MongoDB, MinIO or SMTP probe: the process never touches them. The `consumers` check reports `assignedPartitions` and `lastEventAt` per group; `lastEventAt` never fails the check, because a quiet topic is normal. A process that has registered no group is `down` with reason `not started`.

<a id="scheduler-processes"></a>
### Scheduler processes

Built for `pricing-fx-refresh` only (`apps/pricing/src/schedulers/fx-refresh/`, port 3002). Probe set: `buildSchedulerProbes`. Every other scheduler is planned ([backend-module-architecture.md § Scheduled tasks](../backend-module-architecture.md#scheduled-tasks)).

| Endpoint | Check | Probe | Fatal |
|----------|-------|-------|-------|
| `GET /health` (scheduler) | Postgres | `SELECT 1` | Yes — the job lock and every job's writes use it |

A scheduler-only process reports Postgres alone and carries **no scheduler check**. A `SchedulerProbe` class (last tick of the shortest-interval job against a staleness window) exists in `libs/platform`, but nothing wires it and no environment variable supplies a window, so **a staleness probe is not active**. It was left out on purpose: an hourly job would read as down between ticks and before its first one, and a restart cures neither. The former `WORKERS_SCHEDULER_STALE_MS` variable no longer exists.

The fatal set differs between processes deliberately. `api` can serve catalog reads with Kafka down, so Kafka is non-fatal there; the relay and the consumers exist only to move events, so the same dependency is fatal for them.

**Relay lock is reported, not fatal.** The relay is single-instance by advisory lock. The check reports whether **this** process holds the lock, so at the V1 replica count of 1 a `false` means the relay is not draining. It is non-fatal because the remedy is not to stop answering — a container marked unhealthy is not restarted under `restart: unless-stopped`, and the lock is transaction-scoped (`lockHeld` reads true only while the last pass acquired it), so the useful signal is the alert and the lag gauge below, not a failed probe. `status` is `degraded` in that state, which is visible in `docker compose ps` and scrapeable. The check is also `down` (so `degraded`) when any outbox row is `FAILED`, with the remedy named in `reason` (`npm run outbox:redrive`); it reports `failedCount` and `oldestFailedAgeMs` beside the pending figures.

---

<a id="endpoints"></a>
## Endpoints

### Health check

```
GET /health
Tag: Platform
Auth: PUBLIC
```

**Access:** the route is `PUBLIC` because the container orchestrator probes it without credentials. It is reachable from the internet through the nginx `/api/` proxy, and the response names the platform's datastores. That is accepted for V1: the names are already public in this repository, and no version, host, port or credential is returned. The response body must never grow to include one.

**Probe budget:** every dependency is probed in parallel with a per-probe timeout of `HEALTH_PROBE_TIMEOUT_MS` (env, default 2000 ms) and an overall budget of `HEALTH_TOTAL_TIMEOUT_MS` (env, default 5000 ms) — both inside the 10 s compose healthcheck timeout. A probe that exceeds its timeout is reported `down` with `"reason": "timeout"`; it never leaves the request hanging.

**Response 200** — every fatal check up
```json
{
  "data": {
    "status": "ok",
    "checks": {
      "postgres": { "state": "up", "fatal": true },
      "redis": { "state": "up", "fatal": true },
      "mongodb": { "state": "up", "fatal": false },
      "elasticsearch": { "state": "up", "fatal": false },
      "kafka": { "state": "up", "fatal": false },
      "schemaRegistry": { "state": "up", "fatal": false },
      "minio": { "state": "up", "fatal": false }
    }
  }
}
```

**Response 200** — a non-fatal dependency is down
```json
{
  "data": {
    "status": "degraded",
    "checks": {
      "postgres": { "state": "up", "fatal": true },
      "redis": { "state": "up", "fatal": true },
      "mongodb": { "state": "up", "fatal": false },
      "elasticsearch": { "state": "down", "fatal": false, "reason": "connect ECONNREFUSED" },
      "kafka": { "state": "up", "fatal": false },
      "schemaRegistry": { "state": "up", "fatal": false },
      "minio": { "state": "up", "fatal": false }
    }
  }
}
```

**Response 503** — a fatal dependency is down; the process is alive but not ready
```json
{
  "statusCode": 503,
  "error": "SERVICE_UNAVAILABLE",
  "message": "One or more required dependencies are unavailable",
  "data": {
    "status": "down",
    "checks": {
      "postgres": { "state": "down", "fatal": true, "reason": "timeout" },
      "redis": { "state": "up", "fatal": true },
      "mongodb": { "state": "up", "fatal": false },
      "elasticsearch": { "state": "up", "fatal": false },
      "kafka": { "state": "up", "fatal": false },
      "schemaRegistry": { "state": "up", "fatal": false },
      "minio": { "state": "up", "fatal": false }
    }
  }
}
```

`reason` carries the probe's error text, truncated to 200 characters. It never carries a connection string, credential, or stack trace.

#### Sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API (NestJS)
    participant HS as HealthService
    participant PG as Postgres
    participant R as Redis
    participant MDB as MongoDB
    participant ES as Elasticsearch
    participant KF as Kafka
    participant SR as Schema Registry
    participant MN as MinIO

    C->>API: GET /api/v1/health
    API->>HS: checkAll() — per-probe timeout HEALTH_PROBE_TIMEOUT_MS, overall HEALTH_TOTAL_TIMEOUT_MS
    par probe Postgres (fatal)
        HS->>PG: SELECT 1
        PG-->>HS: ok
    and probe Redis (fatal)
        HS->>R: PING
        R-->>HS: PONG
    and probe MongoDB
        HS->>MDB: db.runCommand({ ping: 1 })
        MDB-->>HS: ok
    and probe Elasticsearch
        HS->>ES: GET /_cluster/health
        ES-->>HS: status green | yellow
    and probe Kafka
        HS->>KF: admin.listTopics()
        KF-->>HS: ok
    and probe Schema Registry
        HS->>SR: GET /subjects
        SR-->>HS: 200 ok
    and probe MinIO
        HS->>MN: GET /minio/health/live
        MN-->>HS: 200 ok
    end
    Note over HS: any probe exceeding its timeout is recorded down with reason "timeout"

    HS-->>API: per-dependency { state, fatal, reason? }
    alt every fatal check up, every non-fatal check up
        API-->>C: 200 { data: { status: "ok", checks } }
    else every fatal check up, some non-fatal check down
        API-->>C: 200 { data: { status: "degraded", checks } }
    else any fatal check down
        API-->>C: 503 { statusCode, error, message, data: { status: "down", checks } }
    end
```

---

<a id="workers-health-check"></a>
### Background-process health checks (`outbox-relay`, consumer, scheduler)

```
GET /health
Tag: Platform
Auth: PUBLIC
Process: outbox-relay (PORT, 3003) | consumer image (PORT, 3010 for search-consumer) | scheduler image (PORT, 3002 for pricing-fx-refresh)
```

**Path.** The absolute path is `/api/v1/health`, exactly as on `api`: every entry applies the same global prefix, so the prefix is not something the `api` process adds on its own. The compose healthcheck targets `/api/v1/health` on the process's own `PORT`, and there is no unversioned alias on any of them. The block above names the route, not the mounted path — the same convention the `api` endpoint follows.

**Why these processes serve HTTP at all.** They have no API surface, but they need a listener for two reasons: the compose healthcheck has nothing else to call, and Prometheus scrapes `METRICS_PATH` (`/metrics`) on them as well as on `api`. One minimal HTTP server carries both routes. None of these ports is published to the host in compose; only `api` is.

**Access:** `PUBLIC` in the same sense as the `api` probe, and materially narrower in reach — these processes are on `aliceut_backend` only and are behind no nginx proxy, so the route is not reachable from the internet at all.

**What "healthy" asserts.** A background process that has silently stopped working looks identical from outside to one that is idle because there is nothing to do. The two state checks below exist to tell those apart; both read in-process state registered by the runtime in `libs/platform`:

| Check | Process | Reports | Healthy means |
|---|---|---|---|
| `consumers` | consumer images | per consumer group: `assignedPartitions` and `lastEventAt` | Every group the process declares is connected and holds an assignment. `lastEventAt` is reported but never fails the check — a quiet topic is normal and must not read as broken. |
| `outboxRelay` | `outbox-relay` | `lockHeld`, `pendingCount`, `oldestPendingAgeMs`, `failedCount`, `oldestFailedAgeMs` | This process holds the relay advisory lock and no row is `FAILED`. `pendingCount` is the count of rows with `publication_status = 'PENDING'`, the same number the gauge exposes. |

There is no `scheduler` check on any process: see [Scheduler processes](#scheduler-processes). The `registeredJobs` figure the former `workers` response carried is therefore not reported.

Consumer groups are not listed here. The authoritative list is in [backend-module-architecture.md](../backend-module-architecture.md); the probe enumerates whatever the process registered at boot, so a group added there needs no edit in this document.

**Probe budget:** the same two env vars as the `api` probe — `HEALTH_PROBE_TIMEOUT_MS` per probe, `HEALTH_TOTAL_TIMEOUT_MS` overall. The consumer and relay checks read in-process state and, for the relay, a single Postgres count.

**Response 200** — `outbox-relay`, every fatal check up (the other processes report the checks in their own table above)
```json
{
  "data": {
    "status": "ok",
    "checks": {
      "postgres": { "state": "up", "fatal": true },
      "kafka": { "state": "up", "fatal": true },
      "schemaRegistry": { "state": "up", "fatal": true },
      "outboxRelay": { "state": "up", "fatal": false, "lockHeld": true, "pendingCount": 0, "oldestPendingAgeMs": 0, "failedCount": 0, "oldestFailedAgeMs": 0 }
    }
  }
}
```

**Response 200** — consumer process, every fatal check up
```json
{
  "data": {
    "status": "ok",
    "checks": {
      "postgres": { "state": "up", "fatal": true },
      "kafka": { "state": "up", "fatal": true },
      "schemaRegistry": { "state": "up", "fatal": true },
      "elasticsearch": { "state": "up", "fatal": true },
      "consumers": { "state": "up", "fatal": true, "groups": [{ "group": "string", "assignedPartitions": 1, "lastEventAt": "ISO8601 | null" }] }
    }
  }
}
```

**Response 200** — the relay is not draining
```json
{
  "data": {
    "status": "degraded",
    "checks": {
      "outboxRelay": { "state": "down", "fatal": false, "lockHeld": false, "pendingCount": 1842, "oldestPendingAgeMs": 92000, "failedCount": 0, "oldestFailedAgeMs": 0, "reason": "advisory lock not held" }
    }
  }
}
```
Only the changed check is shown; the response always carries the full set.

**Response 503** — a consumer group has no partition assigned
```json
{
  "statusCode": 503,
  "error": "SERVICE_UNAVAILABLE",
  "message": "One or more required dependencies are unavailable",
  "data": {
    "status": "down",
    "checks": {
      "consumers": { "state": "down", "fatal": true, "groups": [{ "group": "string", "assignedPartitions": 0, "lastEventAt": null }], "reason": "no partition assigned: string" }
    }
  }
}
```

A scheduler process (Postgres only) returns the same 200 and 503 shapes with the single `postgres` check.

`reason` is truncated to 200 characters and never carries a connection string, credential or stack trace — the same rule as the `api` probe.

**Metrics.** The outbox gauges are exposed on `METRICS_PATH` by the `outbox-relay` process only (the outbox state exists nowhere else), reading the same values the probe reports; the consumer gauge is exposed by each consumer process:

**`METRICS_PATH` is outside the global prefix**, unlike the health route: the default `/metrics` is the whole path, not `/api/v1/metrics`. The Prometheus scrape config carries the path as a literal and performs no variable substitution ([observability.md § Metrics](../../../conventions/observability.md#metrics)), so the environment variable has to name the route in full — with a prefix silently prepended, setting `METRICS_PATH=/foo` would serve `/api/v1/foo` and the variable would no longer name the path it configures. The health route is versioned because its body is a response contract that can change shape; Prometheus exposition format is not a contract this project versions.

| Metric | Type | Meaning |
|---|---|---|
| `aliceut_outbox_pending` | gauge | Rows in `platform.outbox_event` with `publication_status = 'PENDING'` |
| `aliceut_outbox_oldest_pending_age_seconds` | gauge | Age of the oldest such row — the actual lag signal, since a steady small `pending` count with a growing age means the relay is stuck rather than busy |
| `aliceut_outbox_failed` | gauge | Rows with `publication_status = 'FAILED'` |
| `aliceut_outbox_relay_lock_held` | gauge | `1` when this process holds the relay advisory lock, `0` otherwise |
| `aliceut_consumer_assigned_partitions` | gauge | Labelled `consumer_group`; `0` is the stopped-consumer signal |

Label cardinality follows [observability.md § Metrics](../../../conventions/observability.md#metrics). Consumer group is a bounded label set; no metric is labelled by user, order, offer or correlation id.

#### Sequence

The diagram shows the `outbox-relay` and a consumer process together; each process runs only its own subset of the probes (see the tables above), and a scheduler process runs the Postgres probe alone.

```mermaid
sequenceDiagram
    participant HC as Compose healthcheck / Prometheus
    participant W as Process HTTP listener
    participant HS as HealthService
    participant CON as Consumer registry
    participant PG as Postgres
    participant KF as Kafka
    participant SR as Schema Registry
    participant ES as Elasticsearch

    HC->>W: GET /api/v1/health
    W->>HS: checkAll() — per-probe timeout HEALTH_PROBE_TIMEOUT_MS, overall HEALTH_TOTAL_TIMEOUT_MS
    par probe Postgres (fatal)
        HS->>PG: SELECT 1
    and probe Kafka (fatal)
        HS->>KF: admin.listTopics()
    and probe Schema Registry (fatal)
        HS->>SR: GET /subjects
    and probe Elasticsearch (consumer process only, fatal)
        HS->>ES: GET /_cluster/health
    and check consumers (consumer process only, fatal)
        HS->>CON: per group assignedPartitions, lastEventAt
        Note over HS,CON: down when any declared group has 0 assigned partitions&#59; a quiet topic is not a failure
    and check outbox relay (outbox-relay process only)
        HS->>PG: read the relay backlog (pending and failed counts, oldest ages)
        HS->>HS: read relay advisory-lock state for this process
    end

    HS-->>W: per-check { state, fatal, reason?, detail }
    alt every fatal check up, every non-fatal check up
        W-->>HC: 200 { data: { status: "ok", checks } }
    else every fatal check up, some non-fatal check down
        W-->>HC: 200 { data: { status: "degraded", checks } }
    else any fatal check down
        W-->>HC: 503 { statusCode, error, message, data: { status: "down", checks } }
    end
```
