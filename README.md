# AliceUT E-Commerce (Amazon Clone) — Global Multi-Vendor Marketplace

**Documentation repository**

AliceUT E-Commerce is a learning and portfolio project: a production-grade Amazon-inspired multi-vendor
marketplace built to demonstrate full-stack engineering patterns.

---

## What is in this repository

Design documentation only — no source code. The documents capture:

- An agreed Business Requirements Document (BRD v1.4), revisable by amendment
- User stories across all roles (buyer, seller, admin, platform)
- Full data model (PostgreSQL ERD + MongoDB collections)
- REST API contracts for all endpoints across modules, with sequence diagrams
- Kafka event catalog — topics, full Avro schemas, consumer groups, DLQ topology
- Docker Compose topology — every V1 service fully specified
- NestJS module architecture — three tiers, CQRS-lite, transactional outbox pattern
- UI screen specifications — screens across three Angular portals + shared component library
- Flow diagrams — buyer journey, seller lifecycle, fulfillment state machine, auth portals
- Cross-phase conventions (auth/JWT, API standards, database migrations, design system, event envelope, observability)
- Developer guidelines (git workflow, testing pyramid, local setup, Claude Code subagent routing)

---

## Repository structure

```
aliceut-ecom-document/
├── CLAUDE.md                          Claude Code instructions for this repo
├── PROGRESS.md                        Daily progress log (newest entry on top)
├── architecture-overview.md           Project-level architecture and evolution path
│                                      (cross-phase reference; read this first)
├── architecture-overview.html         Standalone interactive system-architecture diagram
├── event-dataflow.html                Standalone interactive outbox/event-flow diagram
│                                      (Archify exports, hand-regenerated — no build step)
│
├── conventions/                       Stable cross-phase technical decisions
│   ├── api-conventions.md             REST naming, money serialization, pagination, error shape
│   ├── auth-jwt-design.md             JWT access/refresh token spec, OAuth flows, guard matrix
│   ├── backend-coding-standards.md    TypeScript config, ESLint, money patterns, DTOs, errors
│   ├── backend-module-architecture.md Hexagonal tiers, CQRS-lite, outbox integration
│   ├── data-lifecycle.md              Scheduled cleanup and retention convention (cross-phase)
│   ├── database-migrations.md         Raw-SQL migration conventions (TypeORM CLI)
│   ├── design-system.md               Angular Material theme, 8px grid, shared component specs
│   ├── frontend-coding-standards.md   Angular project structure, state, forms, routing, performance
│   ├── kafka-events.md                Event envelope, Avro BACKWARD compat rules
│   └── observability.md               Structured logging, correlation ID, Grafana Alloy stack
│
├── guidelines/                        Developer process documentation
│   ├── development-flow.md            Developer onboarding, local setup, daily workflow (start here)
│   ├── git-workflow.md                Branching, commits, PR template, releases
│   ├── testing-guidelines.md          Test pyramid, coverage thresholds, Jest/Playwright patterns
│   ├── claude-code-subagents.md       Claude Code subagent routing — which agent for which task
│   └── templates/
│       ├── backend-CLAUDE.md          CLAUDE.md template — copy to aliceut-ecom-backend/ on clone
│       └── frontend-CLAUDE.md         CLAUDE.md template — copy to aliceut-ecom-frontend/ on clone
│
├── phase-1/
│   ├── requirements/
│   │   ├── BRD.md                     Business Requirements Document v1.4 (agreed 2026-08-19)
│   │   └── user-stories/
│   │       ├── README.md              Story index, dependency graph, sprint plan
│   │       ├── buyer.md               Buyer stories (US-B-*) — counts in the story index
│   │       ├── seller.md              Seller stories (US-S-*)
│   │       ├── admin.md               Admin stories (US-A-*)
│   │       ├── platform.md            Platform / cross-cutting stories (US-P-*)
│   │       └── email-templates.md     ET-01 – ET-21 transactional email specs
│   │
│   ├── diagrams/                      Cross-cutting flow diagrams for Phase 1
│   │   ├── 01-buyer-journey.md        Buyer purchase flow (browse → cart → checkout → fulfillment)
│   │   ├── 02-seller-lifecycle.md     Seller account and KYC lifecycle
│   │   ├── 03-fulfillment-lifecycle.md Order fulfillment state machine
│   │   ├── 04-admin-moderation.md     Admin KYC and moderation decision flow
│   │   ├── 05-pricing-model.md        Product → Offer → Price pricing model
│   │   └── 06-auth-portals.md         Auth flows across buyer/seller/admin portals
│   │
│   ├── technical-design/
│   │   ├── api-design.md              Module index + guard matrix (entry point for API specs)
│   │   ├── api-design/                Per-module endpoint specs with sequence diagrams
│   │   │   ├── auth.md                Registration, login, OAuth, token rotation, password flows
│   │   │   ├── profile.md             Profile read/update, address book CRUD
│   │   │   ├── catalog.md             Category tree, product list/detail, public offer listing
│   │   │   ├── pricing.md             Effective price resolution, FX rate cache
│   │   │   ├── search.md              Full-text search with facets (Elasticsearch)
│   │   │   ├── cart.md                Cart CRUD, guest cart merge
│   │   │   ├── orders.md              Checkout (transactional), order list/detail
│   │   │   ├── seller.md              KYC, offer/inventory/product management, seller order ops
│   │   │   ├── admin.md               KYC decisions, seller suspension, moderation queue
│   │   │   ├── notifications.md       In-app notification list, mark read
│   │   │   └── health.md              Liveness/readiness probe
│   │   ├── backend-module-architecture.md  Phase 1 module inventory and tier assignments
│   │   ├── cleanup-jobs.md            Phase 1 scheduled cleanup job implementations
│   │   ├── consumer-field-matrix.md   Every consumer group, the fields it writes, and their source event field
│   │   ├── data-model-erd.md          Full PostgreSQL ERD (module schemas, constraints, indexes)
│   │   ├── data-model-mongodb.md      MongoDB collections (audit logs, activity events)
│   │   ├── docker-compose-topology.md Service spec, volumes, networks, .env.example
│   │   └── kafka-events.md            Topics, Avro schemas, consumer groups, DLQ topology
│   │
│   ├── ui-design/
│   │   ├── buyer-portal.md            Storefront screens — home, search, PDP, cart, checkout, orders, auth
│   │   ├── seller-portal.md           Seller screens — dashboard, listings, orders, inventory, KYC
│   │   ├── admin-portal.md            Admin screens — dashboard, KYC queue, moderation, seller mgmt
│   │   ├── navigation-routing.md      Route trees, auth guards, guard matrix, TitleStrategy
│   │   └── shared-components.md       libs/ui/ Angular component library spec
│   │
│   └── screens/                       Design mock exports referenced by the UI design docs
│       └── AliceUT_Buyer_Portal.png   Buyer portal mock (source of truth is the Figma file)
│
├── scripts/
│   └── github-issues/                 Issue import tooling for new phases (a seed lives at phase-N/tasks.csv while in use)
│       ├── import-issues.sh           Creates/updates issues, links them to the Project board
│       ├── validate-tasks.sh          Checks a seed: fields, ids, deps, spec files and anchors
│       ├── TEMPLATE.md                Row contract, Definition of Done, new-phase procedure
│       ├── tasks.template.csv         Starter to copy to phase-N/tasks.csv
│       └── README.md                  Usage, board field setup, re-run semantics
│
└── phase-2/                           Planned, not yet on disk — V2 scope: K8s, real payments, reviews, analytics
```

`conventions/` holds decisions that apply to every phase. `guidelines/` holds developer process docs. `phase-N/` directories hold requirements and design for that specific delivery. Numeric prefix sorts phases by delivery order.

### Sibling repositories

The running system is built from four repositories, conventionally cloned under one parent folder:

| Repo | Contents |
|------|----------|
| `aliceut-ecom-document` | This repo — requirements, technical design, UI design, conventions, guidelines |
| `aliceut-ecom-backend` | NestJS Nx monorepo — one app per domain (`apps/api`, `apps/outbox-relay`, `apps/pricing`, `apps/search`, more as built) and `libs/shared`, `libs/platform`, `libs/integrations`, `libs/contracts`, plus the local `docker-compose.yml` |
| `aliceut-ecom-frontend` | Angular Nx monorepo — `apps/buyer-app`, `apps/seller-app`, `apps/admin-app`, plus the portal nginx compose |
| `aliceut-ecom-utility-pipeline` | dev / sit / uat compose, env config, deploy and CI utility workflows |

Each code repo runs its own local compose and no bind mount leaves its repo ([ADR-0028](decisions/0028-compose-lives-in-the-code-repos-infra-repo-retired.md)), so the sibling layout is a convention, not a requirement. [`guidelines/development-flow.md` §1](guidelines/development-flow.md#1-repository-overview) has the full clone list.

---

## Technology stack

All choices come from BRD §12. Change one by amending the BRD.

| Concern | Choice |
|---------|--------|
| Frontend | Angular 22+ + Angular Material |
| Backend | NestJS 11+ (modular monolith, microservice-ready) |
| Primary database | PostgreSQL — transactional source of truth |
| Audit / activity | MongoDB — append-only, event-fed |
| Cache + short-lived token store | Redis — the instance holding single-use tokens (the 60s OAuth authorization code) runs `noeviction`; an eviction-enabled cache must be a separate instance |
| Search | Elasticsearch / OpenSearch (self-hosted, single-node in V1) |
| Event bus | Apache Kafka + Confluent Schema Registry (Avro, BACKWARD compat) |
| Kafka management | `provectus/kafka-ui` |
| ORM | TypeORM with raw-SQL migrations + repository interfaces |
| Auth | Passport.js — local + Google + Facebook; JWT with refresh rotation |
| Object storage | MinIO (S3-compatible) — `product-images`, `kyc-documents`, `user-assets` |
| Money arithmetic | `decimal.js` — JS `number` is forbidden for monetary values |
| Email (V1) | Mailpit — local SMTP sink with web inbox; no mail leaves the machine |
| Observability | Grafana Alloy → Loki + Prometheus, both queried in Grafana |
| V1 deployment | Docker Compose — service count in [`architecture-overview.md` §10](architecture-overview.md#deployment-topology) |
| V2+ deployment | Kubernetes + Istio; Kafka via Strimzi |

---

## Project goals

| Objective | Success indicator |
|-----------|-------------------|
| Demonstrate full-stack marketplace competency for portfolio | Deployable demo with all four personas usable end-to-end |
| Learn production patterns (auth, search, microservice-ready structure) | Codebase passes security and performance NFRs |
| Support 10,000+ products without redesign | Architecture validated by load test on seeded 100-product catalog |
| Provide realistic marketplace behavior for demo | Buyer can search → cart → checkout; seller can list → fulfill; admin can moderate |

---

## New developer start

1. Read [`architecture-overview.md`](architecture-overview.md) — project-level architecture.
2. Read [`phase-1/requirements/BRD.md`](phase-1/requirements/BRD.md) §12 — resolved decisions.
3. Follow [`guidelines/development-flow.md`](guidelines/development-flow.md) — local setup, daily workflow.
4. Install Claude Code subagents: [`guidelines/claude-code-subagents.md`](guidelines/claude-code-subagents.md).

---

*Solo developer project. Quality over speed.*
