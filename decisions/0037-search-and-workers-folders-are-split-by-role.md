# ADR-0037: `libs/search` and `apps/workers` are split into role-based folders

**Status:** Accepted  
**Date:** 2026-12-07  
**Affects:** `conventions/backend-module-architecture.md` (§ 1 repository structure, § 2.3 the Tier 3 tree, § 10 the workers composition root)  
**Implemented by:** aliceut-ecom-backend [PR #28](https://github.com/alisa-uthi/aliceut-ecom-backend/pull/28)  

## Context

After the search index consumers (ADR-0036) landed, two folders had become hard to
navigate, and a reader could not tell which files were finished plumbing and which
were the ones a new feature edits:

- `libs/search/src` mixed three concerns at one level: the read endpoint
  (`product-search.*`, `http/`), the index definition (mapping, bootstrap, mapping
  diff, index admin) and the module. Inside it, `indexing/` put the stable write
  engine (HTTP writer, Painless scripts, Elasticsearch client) next to the per-event
  handlers, the group registry and the test fakes.
- `apps/workers/src/consumers/` mixed the generic consumer runtime with search-specific
  wiring, while a second search folder, `search/`, held the rest of it. The runtime also
  imported five things out of `outbox/` (the publisher port, the kafkajs publisher, the
  infrastructure-error classifier, retry backoff), so `outbox/` was not "the relay only".
- The conventions printed a different layout for a Tier 3 lib: a service, a `consumers/`
  folder of one class per event, and a `dto/` folder. The code had never followed that
  shape, because the consumer plumbing (decode, dedupe, retry, dead letter) is shared by
  every group and cannot live inside each lib.

`apps/workers` is one container that hosts the relay, every consumer family and, later,
the scheduled jobs (§ 10). More consumer families are planned (notifications, inventory,
orders), so how a family is added matters.

## Decision

Folders are split by role, and each is declared stable or growing.

**`libs/search/src`**
- `query/` (grows): the read side, `GET /search/products`: controller, DTOs, client, query
  builder, service.
- `products-index/` (stable): the index definition and its start-up check: mapping,
  bootstrap, mapping diff, index admin.
- `indexing/` is the write side. `search-consumer-groups.ts` at its root is the registry
  (grows: one line per group); `handlers/` (grows: one file per event); `writer/` (stable:
  the writer port, HTTP adapter, Painless scripts, Elasticsearch client, error);
  `testing/` (the fake writer and event fixtures).
- `index.ts` stays the only file other modules import, and exports the same symbols.

**`apps/workers/src`**
- `kafka/` (stable): the shared Kafka plumbing. The `EventPublisher` port is split out of
  `outbox/outbox-relay.ports.ts` into `kafka/event-publisher.port.ts`; the kafkajs
  publisher, the error classifier and retry backoff move here.
- `outbox/` (stable): the relay only.
- `consumers/` (stable): the generic runtime and its two generic tokens.
- `search/` (grows): everything search-specific in workers. A new consumer family is a
  sibling folder with its own module, service and tokens file; it reuses `consumers/` and
  `kafka/` without editing them.
- Dependency direction: `kafka/` imports from none of the others; `consumers/` imports from
  `kafka/` but not from a family folder; `outbox/` imports from `kafka/`.

A Tier 3 lib therefore holds pure handlers and a registry line per consumer group, and does
not own a consumer class; `apps/workers` runs them. The three trees in the conventions are
updated in the same change, and each of the two folders has a README stating the same.

## Consequences

A reader can tell stable folders from the ones a feature edits, and a new feature has an
obvious place: a new consumer group is a handler plus one registry line (and its topic and
schema); a new search filter is a file in `query/`; a new consumer family is a sibling of
`search/`. Moves are `git mv`, so history follows the files, and the lib's public barrel is
unchanged, so no caller outside `libs/search` and `apps/workers` changes.

The costs: import paths changed throughout the two folders, so any branch open against them
must rebase and fix its imports. The "stable" and "grows" labels are a convention kept in two
READMEs and the conventions; nothing enforces them, so they can drift. An ESLint rule on the
dependency direction between `kafka/`, `outbox/`, `consumers/` and the family folders would
enforce the last rule above and is not part of this change. The conventions' § 2.3 now says a
lib does not own a consumer class, which `libs/notifications` (not built yet) will have to
follow instead of the per-class layout it still shows.

## Alternatives considered

- **Keep the layout and add READMEs only.** Rejected: the folders stay mixed, and shared Kafka
  code keeps living under `outbox/`, so a reader still cannot tell what is stable.
- **One container per consumer family.** Not part of this decision: that is a deployment
  choice (V1 deploys one `workers` container). The folder split is what makes it possible
  later, since each family is already a module that a separate composition root could import.
- **Follow the conventions' old Tier 3 layout** (a `consumers/` folder of one class per event
  in each lib). Rejected: the retry, dedupe and dead-letter behaviour would be copied into
  every lib, or imported from `apps/workers`, which libs may not do.
- **Move the generic runtime into `libs/platform`.** Rejected for now: it is only used by
  `apps/workers`, and `platform` is imported by the API too. Revisit if a second app needs it.
