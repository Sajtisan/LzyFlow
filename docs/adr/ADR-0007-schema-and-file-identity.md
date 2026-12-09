# ADR-0007: Durable state schema (Revision 9) and V1 file identity

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0013](ADR-0013-post-review-reconciliation.md):** pending plan membership is unique per file (cross-plan competing-move guard), and directory purge is conditional on being unreferenced.
**Deferred qualification 2026-12-08 ([ADR-0015](ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md)):** Decision 2's same-named fresh-identity promise is subject to the one-poll-interval replacement limitation; accepting it versus adding identity-break signals is open.
**Supersedes:** the five-table Revision 8 baseline in technical-design §17.1
(the DBML there remains as the historical reference; the authoritative schema
is [database/schema.dbml](../database/schema.dbml), Revision 9)

## Context

Technical-design §17.3 requires durable representation for adoption
provenance, completion/grace state across restart, nested-parent intent, fixed
group membership with partial multi-file execution, review snapshots and
provenance, and the concurrency/purge/index behaviors — and states that the
file-only baseline schema is insufficient. ADR-0006 fixed EF Core as the access
strategy, which fixes where partial indexes and purge behavior live (raw SQL
inside generated migrations). ADR-0001 cut rename/merge plans, so no schema
work is done for them.

## Decision

**Schema (Revision 9).** Seven tables: the Rev 8 five extended, plus
`group_plans` and `group_plan_members`. The authoritative definition is
[database/schema.dbml](../database/schema.dbml). Key decisions behind it:

1. **Grace durability is two columns, not a state machine.**
   `files.completed_at` and `files.grace_eligible_at` are durable; restart
   recovery is a timestamp comparison. No timer state exists to recover, and
   no grace-related enum value is invented (technical-design §9.1). Stability
   counters remain transient per §10. Wall clock is accepted (NTP backward
   jumps can only delay mutation, never hasten it).

2. **Externally-removed files get a first-class status.** `file_status =
   'missing'` plus `files.last_seen_at`; a same-named new file at the same
   path receives fresh identity while the missing row keeps its history. The
   partial unique index on `(directory_id, file_name)` excludes `missing`
   rows. This is the single enum extension, made as the design decision §9.1
   requires, for lifecycle rather than grace.

3. **Provenance without duplicating TOML (principle 5).** No
   watches/rules/destinations tables. `files.origin`
   (discovered/placed/adopted) plus `origin_destination_key` records who
   authorized management; cleanup queries `origin = 'placed'` so adoption is
   never deletion provenance (invariant 13). Current config is consulted at
   execution time per §18; orphaned destination keys after config changes are
   inert.

4. **User resolutions stay in the provenance chain.** A review resolution is a
   classification row with `status = 'resolved_by_user'`; approval executes
   the stored intent and never reclassifies (§9.4).

5. **Concurrent duplicate plans are prevented by the database.** Partial
   unique index on `group_plans(parent_directory_id, proposed_folder_name)`
   restricted to active statuses (pending/approved/executing). Collision with
   a user-created directory remains an execution-time check per §8.

6. **Undo is an immutable-history link.** Undo writes a fresh reverse
   operation row with `undo_of_operation_id`; the original row is never
   mutated. Plan undo is per-member; partial completion is a
   `member_status` count, satisfying §15.1.

7. **Staleness revalidation uses snapshots.** `file_operations.source_size`
   and `source_mtime_at_record` capture the file's stats at record time;
   execution revalidation compares current stats against them ("a stale
   target or changed file invalidates the stored action", §15).

**File identity (B6): path-relative, plus staleness snapshots; no cross-move
tracking in V1.**

- The `to-be-deleted` cancellation is path-relative: a pending operation
  revalidates its source path at execution; a manual move fails that check;
  the copy in the excluded subtree is never ingested. No inode/hash identity
  is needed for the agreed behavior.
- It also answers an open question from technical-design §10 for free: a file
  moved back out of `to-be-deleted` is a fresh discovery and re-enters the
  full pipeline with new identity.
- This is consistent with §14's accepted semantics that unattributable
  renames are treated as delete+new.
- Cross-move identity (inode/hash) is recorded as future work for
  "keep managing user-relocated files" and is explicitly not a V1 feature.

## Consequences

- The sweep loop (ADR-0006) must maintain `last_seen_at` and drive
  `missing` transitions during reconciliation.
- EF Core migrations carry raw SQL for both partial unique indexes
  (directories.path, files(directory_id, file_name), group_plans active
  duplicate guard) and the purge `ON DELETE SET NULL` behavior; these are
  reviewed in the migration tests, not just the model.
- Technical-design §17/§31 documentation must reference this ADR and the
  Revision 9 DBML instead of presenting the Rev 8 baseline as current
  (documentation debt, folded into the next design revision).
- The seven-table schema is a floor for durability, not a ceiling; anything
  further (e.g., stored rename/merge plans) requires a new ADR.
