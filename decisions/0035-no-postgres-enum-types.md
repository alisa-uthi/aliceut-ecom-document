# ADR-0035: No PostgreSQL enum types; allowed values live in code

**Status:** Accepted  
**Date:** 2026-12-06  
**Affects:** `phase-1/technical-design/data-model-erd.md` (§ 1, § 4, every status / type / category column), `conventions/database-migrations.md` (§ 5 SQL rules), `conventions/kafka-events.md` (§ 2 enum rules), `phase-1/tasks.csv` (DB-01 removed)  
**Implemented by:** aliceut-ecom-backend (`migrations/phase-1`, `libs/platform` `PublicationStatus`)  

## Context

The ERD declared twenty PostgreSQL custom enum types, created by one migration
(DB-01) before any table. Every status, type and category column used one. The
types are strict in a way that costs more than it protects:

- Adding a value is its own migration (`ALTER TYPE ... ADD VALUE` cannot share a
  transaction with the first use of the value), ordered ahead of every consumer
  and producer by `kafka-events.md` § 2.
- A value can never be removed or reordered without recreating the type and
  rewriting every column that uses it.
- The same value set already exists in code (DTO validation, domain methods,
  Avro enums), so the database held a third copy that had to be kept in step.
- Every raw-SQL write needed a cast (`::platform.outbox_publication_status`).

## Decision

No `CREATE TYPE ... AS ENUM` anywhere. A status, type or category column is
`TEXT`, with no `CHECK` on the value set. Each value set is a code constant: an
`as const` object plus the union type derived from it, in the owning module's
domain layer (for the outbox, `PublicationStatus` in `libs/platform`). The value
sets stay in `data-model-erd.md` § 4 as the specification of those constants.

Validation moves to the code that writes the column: the request DTO, the domain
method that changes state, and the consumer that persists an event field.

Consistency `CHECK`s that tie columns together stay (for example
`removal_category` present exactly when `decision = 'REMOVE'`); they are not a
value-set constraint.

DB-01 (the enum migration) is removed from `phase-1/tasks.csv`, and the tasks
that depended on it depend on IN-06, the migration runner it itself depended on.

## Consequences

Adding a value is a code change with no migration, and the `ALTER TYPE` step
leaves the Avro enum ordering rule. The database no longer rejects a bad value,
so a writer that skips validation can store one: the code vocabulary is the only
guard, and a consumer that meets an unknown Avro symbol (`UNKNOWN`) must still
route it to the DLQ rather than persist it. Reporting queries get no help from
the type system and must use the same constants.

Avro enums are unaffected: they stay, and now mirror a code vocabulary instead of
a Postgres type.

The 0003 enum migration is deleted and 0004-0006 renumbered 0003-0005. This is
safe only because no database has applied those migrations; the same
drop-and-rebuild was used in [ADR-0014](0014-migration-name-suffix-is-the-sequence.md).
Issue #218 (DB-01) is closed as not planned.

The `doc` strings in `libs/contracts/avro/*.avsc` still name the old Postgres
types; they are comments and change with the next edit of those schemas.
