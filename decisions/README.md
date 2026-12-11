# Architecture Decision Records

The technical design under `phase-1/technical-design/` and the conventions under
`conventions/` are **canonical**. Code follows them. When code and spec
disagree, that is a defect in the code until a decision says otherwise — and a
decision means an ADR in this directory.

## The rule

> Never change the code to diverge from the spec, and never change the spec to
> describe whatever the code happens to do. Change both in the same pass, and
> record why in an ADR.

Concretely, when you find code that does not match the design:

1. **Default: fix the code.** No ADR needed — the spec already said what to do.
   Reference the spec section in the commit message.
2. **If the spec is wrong or no longer the better choice:** write an ADR,
   update the spec to match the decision, and change the code in the same pass.
   All three land together, and the ADR is linked from the spec section it
   changes.
3. **If you cannot decide yet:** open a GitHub Issue describing the divergence
   or the gap in the design. Never leave a silent mismatch. There is no
   checked-in register: `phase-1/technical-design/spec-compliance.md` was
   deleted on 2026-11-21, because implementation restarts from the specs and its
   entries described code that is not being carried forward. Earlier ADRs cite
   it as history.

A spec edit that is purely editorial — fixing a typo, clarifying wording that
changes no behaviour — needs no ADR.

## Numbering and status

Files are `NNNN-kebab-case-title.md`, numbered sequentially and never renumbered.
Status is one of:

| Status | Meaning |
|---|---|
| `Proposed` | Written, not yet agreed |
| `Accepted` | Agreed and in force; the spec and code reflect it |
| `Superseded by ADR-NNNN` | Replaced; kept for the record, never deleted |

Supersede rather than edit an accepted ADR: the history of why something changed
is the point of keeping these.

Copy [`0000-adr-template.md`](0000-adr-template.md) to start one.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-auth-session-responses-are-not-data-wrapped.md) | Auth session responses are not data-wrapped | Accepted |
| [0002](0002-variant-label-lives-in-attributes.md) | `variantLabel` is persisted inside `product_variant.attributes` | Accepted |
| [0003](0003-product-image-upload-endpoint.md) | Product images are uploaded through `POST /seller/products/images` | Accepted |
| [0004](0004-orphaned-product-image-sweep.md) | Orphaned product images are swept by a scheduled job with a grace window | Accepted |
| [0005](0005-search-category-filter-is-a-slug.md) | The search `category` filter is a category slug | Accepted |
| [0006](0006-seller-profile-patch-writes-address-columns.md) | `PATCH /seller/profile` writes the business address columns | Accepted |
| [0007](0007-seller-register-collects-business-details.md) | `POST /seller/register` collects the business details the seller profile requires | Accepted |
| [0008](0008-api-amounts-round-half-up.md) | API amounts round half-up to the currency's `minor_unit_scale` | Accepted |
| [0009](0009-seller-profile-get-returns-business-address.md) | `GET /seller/profile` returns the business address | Accepted |
| [0010](0010-search-sort-tiebreak-is-product-id.md) | Search sort tie-break is `product_id`, not `_id` | Accepted |
| [0011](0011-null-preferred-currency-resolves-from-accept-language.md) | A null preferred currency resolves from Accept-Language everywhere | Accepted |
| [0012](0012-avro-subjects-registered-by-ci-and-schema-init.md) | Avro subjects are registered by a CI job and, locally, by a `schema-init` one-shot | Accepted |
| [0013](0013-offer-requires-variant.md) | Every offer must reference a variant; omitting variantId creates a default variant | Accepted |
| [0014](0014-migration-name-suffix-is-the-sequence.md) | A migration's `name` ends in a 13-digit form of its sequence, and every CREATE TABLE is guarded | Accepted |
| [0015](0015-seller-register-sends-verification-email.md) | `POST /seller/register` sends the verification email | Accepted |
| [0016](0016-fx-pairs-derived-from-usd-quotes.md) | Every seller-currency FX pair is derived from one USD-based quote | Accepted |
| [0017](0017-seller-price-input-respects-minor-unit-scale.md) | A seller price may not have more decimals than its currency's `minor_unit_scale` | Accepted |
| [0018](0018-money-renders-through-towire.md) | `Money` renders through `toWire(scale)`, not `toJSON(scale)` | Accepted |
| [0019](0019-locale-currency-table-partial-placement-duplicate-sku.md) | Locale-to-currency table, `PARTIALLY_PLACED` on skipped lines, duplicate SKU is `422` | Accepted |
| [0020](0020-confirmed-prices-mandatory-on-checkout.md) | `confirmedPrices[]` is mandatory on every `POST /orders` submission | Accepted |
| [0021](0021-submit-kyc-accepts-a-rejected-seller.md) | `POST /seller/kyc` accepts a new application from a seller whose latest one was `REJECTED` | Accepted |
| [0022](0022-refund-reason-travels-on-the-refunded-event.md) | The seller's refund reason is stored on the fulfillment and carried on `fulfillment.refunded` | Accepted |
| [0023](0023-event-logos-carry-an-object-key-the-consumer-presigns.md) | Event logos carry an object key; the consumer presigns at send time | Accepted |
| [0024](0024-retention-job-run-limits-and-fk-safe-deletes.md) | Retention jobs are throttled and capped, and deletes are foreign-key safe | Accepted |
| [0025](0025-fulfillment-events-carry-product-id.md) | `fulfillment.*` items carry `product_id`, and `fulfillment.refunded` items carry `offer_id` | Accepted |
| [0026](0026-inventory-stock-holds-product-id.md) | `inventory.stock` holds `product_id` | Accepted |
| [0027](0027-postgresql-18.md) | PostgreSQL 18 is the Phase 1 database version | Accepted |
| [0028](0028-compose-lives-in-the-code-repos-infra-repo-retired.md) | Local compose lives in the code repos; `aliceut-ecom-infra` is retired | Accepted |
| [0029](0029-scheduled-jobs-do-not-rely-on-the-lock-alone.md) | Scheduled jobs that send or emit do not rely on the advisory lock alone | Accepted |
| [0030](0030-error-field-is-an-upper-snake-code.md) | The `error` field of an error response is an upper-snake code | Accepted |
| [0031](0031-compose-images-loki-probe-and-alloy-scope.md) | Compose image pins, the Loki readiness probe and Alloy's scope follow what actually runs | Accepted |
| [0032](0032-one-log-line-per-http-call-with-request-and-response-bodies.md) | One log line per HTTP call, inbound and outbound, with `requestBody` and `responseBody` | Accepted |
| [0034](0034-avro-envelope-fields-have-no-defaults.md) | Avro envelope fields have no defaults | Accepted |
| [0035](0035-no-postgres-enum-types.md) | No PostgreSQL enum types; allowed values live in code | Accepted |
| [0036](0036-search-index-rollups-and-ordering-guard.md) | The search index picks the lowest offer by a fixed rule, keeps deactivated offers, and guards multi-writer fields by event time | Accepted |
| [0037](0037-search-and-workers-folders-are-split-by-role.md) | `libs/search` and `apps/workers` are split into role-based folders | Accepted |
| [0038](0038-external-adapters-in-libs-integrations-and-one-search-consumer-image.md) | External-system adapters live in `libs/integrations`, and search consumers run from one image | Accepted |
| [0039](0039-fx-stale-threshold-is-36-hours.md) | The FX stale threshold is 36 hours, and there is no stale-rate alert | Accepted |
