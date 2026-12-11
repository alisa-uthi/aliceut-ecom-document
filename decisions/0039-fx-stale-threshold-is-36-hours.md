# ADR-0039: The FX stale threshold is 36 hours, and there is no stale-rate alert

**Status:** Accepted  
**Date:** 2026-12-12  
**Affects:** `phase-1/requirements/user-stories/platform.md` (FX rate refresh, US-P-19), `phase-1/technical-design/api-design/pricing.md`, `phase-1/technical-design/api-design/catalog.md`, `phase-1/technical-design/data-model-erd.md` (`pricing.fx_rate`), `phase-1/diagrams/05-pricing-model.md`, `phase-1/ui-design/shared-components.md`  
**Implemented by:** aliceut-ecom-backend [PR #38](https://github.com/alisa-uthi/aliceut-ecom-backend/pull/38) (commit aae7b86)  

## Context

The spec said `FX_STALE_AFTER_HOURS` defaults to 24. The code says 36: `apps/api/src/config/env.validation.ts`
and `apps/pricing/src/schedulers/fx-refresh/fx-refresh.env.ts` both declare `.default(36)`, and `docker-compose.yml`
and both apps' `.env.example` use 36. The mismatch was found during the layout-docs audit.

Staleness is measured from the provider's publish time (`as_of`), not from the time of our last fetch. The
provider, open.er-api.com, publishes once a day, so a 24-hour window flagged rates as stale whenever the daily
publish came late, even though the refresh job was healthy. The same backend change removed the `FxRatesStale` and
`FxRefreshMetricMissing` Prometheus alerts. Of `docker/prometheus/rules.yml`, only `OutboxRelayLockMissing` and
`ConsumerNotAssigned` remain. Scheduler health is covered by the Request Trace dashboard instead.

## Decision

`FX_STALE_AFTER_HOURS` defaults to **36** whole hours and stays overridable by env (integer, at least 1). A rate
whose `now() - as_of` exceeds it is still returned and converted with, marked `fxStale: true`, and the UI shows it
as indicative.

The `FxRatesStale` alert is not defined. Staleness reaches buyers through `fxStale: true`, not through an alert.

## Consequences

The spec and the code agree on 36. The false stale flags caused by a late daily publish stop.

Downsides: a rate up to 36 hours old is shown without the indicative label, and nothing pages anyone when the
refresh job dies. The only signal is the Request Trace dashboard. The US-P-19 acceptance criterion that asked for an
alert on a stale rate is therefore not implemented; the story now says so rather than dropping the requirement.
The `aliceut_fx_rate_age_seconds` gauge is still exported, so an alert can be added later without a code change.

## Alternatives considered

- **Keep 24 and tolerate false flags.** Rejected: the provider publishes daily, so a late publish marks healthy
  rates stale and trains buyers to ignore the label.
- **Poll the provider more often.** Rejected: it does not help, because `as_of` is the provider's publish time and
  does not advance between publishes.
- **Keep the alert and raise only its threshold.** Not adopted: the backend removed the rules, and the dashboard is
  the agreed coverage for schedulers.
