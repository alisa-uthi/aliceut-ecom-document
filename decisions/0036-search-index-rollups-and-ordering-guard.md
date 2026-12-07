# ADR-0036: The search index picks the lowest offer by a fixed rule, keeps deactivated offers, and guards multi-writer fields by event time

**Status:** Accepted  
**Date:** 2026-12-07  
**Affects:** `phase-1/technical-design/api-design/search.md` (Document composition, the `offer.changed` and `listing.flagged` rows, the ordering-guard and rollup bullets, Index Mapping), `phase-1/technical-design/consumer-field-matrix.md` (§ 3, the `search.offer-changed` and `search.listing-flagged` rows and the three `*_at` bindings)  
**Implemented by:** aliceut-ecom-backend [PR #27](https://github.com/alisa-uthi/aliceut-ecom-backend/pull/27) (`libs/search/src/indexing`, `apps/workers/src/consumers`, issue #245)  

## Context

Twelve consumer groups update one Elasticsearch document per product from events
that other modules own: product fields from Catalog, an offer's price and seller
state from Catalog, stock from Inventory, seller standing from Seller. The spec
said each event writes only its own fields and that the product-level rollups
(`in_stock`, `lowest_offer_*`, `display_prices`) are recomputed from the document's
own `offers[]`. Building the consumers showed four gaps the spec left open:

- **What "lowest" means.** The rollups did not say which offer is the lowest, how an
  offer with no price in the comparison currency ranks, how a tie breaks, or which
  entries count at all. The search query already filters on `seller_active = true`
  and `status = 'ACTIVE'`, so the rollup had to agree with it.
- **What a deactivation does to an entry.** The spec said a non-`ACTIVE`
  `offer.changed` and `listing.flagged` remove the `offers[]` entry. The entry also
  holds `available_qty`, which Inventory owns and which no later event re-sends, so
  reactivating an offer would show it out of stock until the next stock movement.
- **Order between topics.** The twelve groups read separate topics, so Kafka gives
  no order between them. A lagging `offer.changed` carrying `seller_active = true`
  would re-enable a seller that `seller.suspended` had just disabled; a stale
  `status = ACTIVE` would un-flag a flagged offer; two inventory topics can overwrite
  each other's absolute quantity.
- **What a consumer does when it fails.** `kafka-events.md` § 4 says a failure goes
  to `<group>.dlq` but not how long a consumer retries first or what counts as
  retryable.

## Decision

**Lowest offer.** An `offers[]` entry is indexable when `seller_active = true` and
`status = 'ACTIVE'`; only indexable entries feed a rollup. The lowest offer is the
indexable entry with the smallest `display_prices.USD`, compared as a decimal. An
entry with no USD price loses to one that has it, and a tie goes to the smaller
`offer_id`. `lowest_offer_*` and the product-level `display_prices` are that entry's
values, so they always describe one real offer. `in_stock` is true when any indexable
entry has `available_qty > 0`; an entry whose inventory event has not arrived counts
as 0. The consumer resolves the effective price from `payload.prices[]`: a live
`SALE` row, otherwise `LIST`; a payload with no `LIST` row is dead-lettered.

**Deactivated and flagged offers keep their entry.** A non-`ACTIVE` `offer.changed`
and `listing.flagged` set the entry's `status` and leave it in `offers[]`, so the
inventory-owned `available_qty` survives a reactivation. The existing indexable rule
and the search query's nested filter already exclude such an entry from every rollup
and every result. Only `moderation.listing.removed` and `listing.soft_deleted`, which
are permanent, delete the entry.

**Ordering guard.** Three `offers[]` fields have more than one writer on unordered
topics: `seller_active`, `available_qty` and `status`. Each has a sibling date field
(`seller_active_at`, `available_qty_at`, `status_at`) holding the envelope's
`occurred_at` of the event that last wrote it. A write applies only when its
`occurred_at` is greater than or equal to the stored value; an older write is a
silent no-op. ISO-8601 UTC strings with milliseconds compare correctly as text, and
the consumer's decoder already rejects an envelope whose `occurred_at` is not in that
form. `>=` makes a redelivery apply the same values again, so a retried event stays
idempotent. `status` was not listed when the guard was first proposed; it is a
two-writer field once a deactivated entry is kept, so it is guarded the same way.

**Failure handling.** A message is retried in place, with capped exponential backoff,
for up to ten minutes (`SEARCH_CONSUMER_RETRY_WINDOW_MS`) when the failure is
transient: Elasticsearch 429, 409 or 5xx or unreachable, the Schema Registry
unavailable, or any error from the `processed_event` store. It is dead-lettered at
once when it cannot succeed: an undecodable message, a payload the handler rejects,
a mapping or script error. A spent window also dead-letters. A failure never writes a
`processed_event` row, so replaying a dead letter is not skipped. A variant
`attributes` string that is empty after trimming means `{}`; any other non-JSON value
is a non-retryable error.

**Known limits, accepted.** Timestamps cannot close three holes. A seller or status
event consumed before the offer's entry exists leaves no trace, so a later, older
`offer.changed` still wins. A late event after `product.changed` `REMOVED` can
recreate a stub document. Removal drops the entry with its `*_at` markers, so a late
or replayed pre-removal `offer.changed` with status `ACTIVE` can recreate a removed
listing. The last one concerns moderation, so a `removed_at` tombstone is a follow-up.

## Consequences

The search results and the rollups now follow one stated rule that the Painless
scripts, the search query and `search.md` all share. Reactivating an offer needs no
inventory event. A late event can no longer re-enable a suspended seller or un-flag an
offer, which was the compliance-relevant race.

The costs: three date fields join the strict mapping, so an index created before this
change fails the workers' start-up drift check and must be deleted once (the
bootstrap never edits a live mapping). `offers[]` keeps entries for offers that are
no longer live, bounded by the number of distinct offers a product ever had. A
retrying consumer holds its single partition for up to ten minutes, and a long
Elasticsearch outage then sends every message to the dead-letter topics, to be
replayed afterwards. The known limits above remain open.

`search.md` and `consumer-field-matrix.md` § 3 change in the same pass: the mapping
gains the three date fields, and the `offer.changed` and `listing.flagged` rows now
say the entry is kept with its status set.

## Alternatives considered

- **Delete the entry on deactivation, as the spec said.** Rejected: it loses the stock
  that Inventory owns, and no event restores it. Re-sending stock from Inventory on
  every reactivation would make a Catalog status change depend on Inventory.
- **Store a version or sequence number instead of a timestamp.** Rejected: the
  producers are different modules with different aggregates, so there is no shared
  counter; `occurred_at` is already on every envelope.
- **Put the guarded fields on one topic so Kafka orders them.** Rejected: the events
  belong to different modules and different aggregates; merging them into one topic
  couples those modules to the search index.
- **Document the race and leave the fields unguarded.** Rejected for `seller_active`
  and `status`: a suspended seller's listing reappearing, or a flagged listing
  un-flagging, is a moderation exposure even if the window is short.
- **Dead-letter immediately on a transient failure.** Rejected: an Elasticsearch
  restart would send every message in flight to the dead-letter topics. A bounded
  in-place retry rides out a restart and still isolates a bad message.
- **Choose the lowest offer by the buyer's display currency.** Rejected for the
  rollup: the document is shared by every buyer, and the query already converts at
  read time. USD is the one currency every offer is derived into (ADR-0016).
