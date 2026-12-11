# ADR-0038: External-system adapters live in `libs/integrations`, and search consumers run from one image

**Status:** Accepted  
**Date:** 2026-12-11  
**Affects:** `conventions/backend-module-architecture.md` (§ 1 repository structure, § 2.3 Tier 3, § 10 composition roots, § 12 Elasticsearch index design), `phase-1/technical-design/docker-compose-topology.md` (search consumer services)  
**Implemented by:** aliceut-ecom-backend [PR #45](https://github.com/alisa-uthi/aliceut-ecom-backend/pull/45) (`libs/integrations`), [PR #44](https://github.com/alisa-uthi/aliceut-ecom-backend/pull/44) (consumer registry)  

## Context

Two things made the backend hard to extend and hard for a new developer to read.

**External adapters sat in `libs/platform`.** The Open-ER FX provider, the Elasticsearch
clients and the outbound HTTP helper lived in `libs/platform/src/outbound/`, each with a hand-registered
sub-entry file and path alias. `libs/platform` is the runtime for outbox, relay, idempotency, health, metrics,
consumers and schedulers, so unrelated concerns shared one lib. Product-specific Elasticsearch code (Painless
scripts, the product index writer, the product search client) sat next to the generic transport. More than one
domain can call the same external API, so an adapter must not belong to the first domain that used it.

**Every search consumer was its own entry and image.** Twelve folders under `apps/search/src/consumers/` each held
`main.ts`, `<topic>.module.ts`, `<topic>.group.ts` and `<topic>.handler.ts`, and compose repeated four per-service
fields for each. The wiring was identical in all twelve. Adding a consumer meant copying five files and a compose
service, and a reader could not tell the folders apart.

The backend repository's `CLAUDE.md` ("Where code goes") already supersedes this repo's module-tier and
`apps/workers` layout with app-per-domain. This ADR records the two changes made on top of it. It does not
rewrite the older sections.

## Decision

**`libs/integrations`.** One folder per external system, each with a public `index.ts`: `open-er-api` and
`elasticsearch` today, with an internal `_http` helper that is not importable from outside the lib. Any domain
imports `@lib/integrations/<provider>` through one wildcard path alias. Rules, enforced by ESLint and proven in
`tools/lint-boundaries.spec.ts`:
- `libs/integrations` may import only `libs/shared` and `libs/contracts`, never `libs/platform`, a domain lib or an app.
- Providers do not import each other; the one shared piece is `_http`.
- Consumers may import `@lib/integrations/<provider>` only, never a deep path or `_http`.
- The lib never reads `process.env`. Each adapter takes its config by token and options object, so each app owns its env schema.
- A provider-neutral port stays in `libs/contracts` (for example `FxRateProvider`), the adapter in `libs/integrations`, and a domain depends on the port.

**Elasticsearch split.** The generic transport (client, HTTP layer, index admin) is in
`libs/integrations/elasticsearch`. Product-specific code (`painless.ts`, `http-product-index-writer.ts`,
`product-search.client.ts`) stays in `apps/search`.

**One `search-consumer` image.** Each `apps/search/src/consumers/<topic>/` holds one `<topic>.consumer.ts` (the group
definition and its handler). `consumers/registry.ts` lists every group and `consumers/main.ts` is the single entry.
The process picks its group from `CONSUMER_GROUP` (for example `search.seller-suspended`) and fails at start, listing
the valid names, if it is unknown. Handlers remain duplicated per folder: consumers own their logic. Group names,
topics, `SERVICE_NAME`, metric labels and the `SEARCH_CONSUMER` env prefix are unchanged. Compose still runs one
container per group, all from the one image, differing only in `CONSUMER_GROUP`. Entry discovery
(`tools/ci/list-entries.mjs`) names the image `<app>-consumer`.

## Consequences

A new external system is one folder in `libs/integrations`, with no `tsconfig` alias edit. A new search consumer is
one folder plus one registry line plus a compose service of a few lines. Failure and scale isolation are unchanged,
because each group still runs in its own container.

The costs: `joinUrl` now exists in both `libs/integrations/_http` and `libs/platform` health adapters, so integrations
does not depend on platform. An image is no longer one-to-one with a topic, so any dashboard or alert that keyed on
`search-<topic>-consumer` image names must use the compose service name or the `group` label instead. A typo in
`CONSUMER_GROUP` fails at process start rather than at build time. Compose services share one build and one image tag;
the single build has not been confirmed by an actual `docker build`. Other consumers (`pricing`, a future domain)
still follow the per-topic entry rule until they have enough groups to justify a registry.

Docs that still describe per-topic consumer images, `search-<topic>-consumer` image names, `CONSUMER_PORTS`, or
adapters in `libs/platform/src/outbound` are superseded by this ADR.

## Alternatives considered

- **Move adapters into the owning app** (`apps/search`, `apps/pricing`). Rejected: a second domain calling the same
  API would copy or cross-import the adapter, which the boundary rules ban.
- **Keep adapters in `libs/platform`.** Rejected: the lib keeps growing and mixes runtime plumbing with vendor code.
- **Put all Elasticsearch code in the lib.** Rejected: Painless scripts and the product document mapping are search's
  own business, and catalog or admin must not query Elasticsearch directly.
- **Keep one image per consumer and generate the wiring.** Rejected: twelve images of the same bundle cost CI time and
  registry space, for handlers of one to three lines.
- **One process running every consumer group.** Not adopted for production: one failure would affect every group. It
  is feasible as a dev-only mode (the single entry makes it easy; the fixed health port needs one port per child).
