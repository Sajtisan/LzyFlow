# ADR-0016: Contract-to-durability closure (third-audit repairs)

**Status:** Accepted
**Date:** 2026-12-08
**Implements:** the highest-value change recommended by
[docs/audits/2026-12-08-independent-documentation-audit.md](../audits/2026-12-08-independent-documentation-audit.md)
(71/100): "demonstrate that initial placement, abstention, existing-folder
regrouping, fixed approval, and interrupted execution each have a
representable envelope, retained provenance, version evidence, and recovery
transition. Then align the authoritative documents with those demonstrated
guarantees."

## Context

The third cold audit found that the two reconciliation passes (ADR-0013,
ADR-0014) had repaired the enumerated shallow defects, but that the frozen
contract could not represent behavior its own prose promised, required
provenance lacked its claimed durable mapping, recovery guarantees exceeded
their mechanisms, one safety-neutrality claim was unsound, and residual stale
sentences survived outside the prior audits' enumerations. The root cause
was process: list-driven patching against incomplete lists. This closure
was therefore executed in small, exactly-specified, machine-verified passes,
with the sweep driven by search rather than enumeration.

## Decision

1. **Contract semantic closure** (Decision Contract v1, Errata item 6):
   `none_fits` is permitted for both kinds including `group_action`;
   `regroup` may target an existing folder (non-null `directory_id`) as well
   as a new subgroup, making technical-design §11.2's reuse behavior
   representable; `place` requires `target`; group-action constraints are
   enforced per target variant; `raw_scores` is bounded (≤ 16 properties) and
   `reason_codes` bounded (≤ 8 codes of ≤ 64 characters); `management_scope`
   gains `discovered` for initial-placement eligibility; the input
   fingerprint's canonicalization is pinned to RFC 8785 (JCS) for
   cross-runtime reproducibility; and the membership-equality rule
   (`intent.plan_members` ≡ `context.group.member_file_ids`) is declared
   caller-validated, since JSON Schema cannot express it. **Machine-verified
   with ajv 8 / draft 2020-12: 19/19 assertions**, including regressions on
   every prior repair.

2. **Durable provenance closure** (Revision 9 amendment): `classifications`
   gains `policy_profile`, `raw_scores_json` (canonical JSON serialization of
   the bounded score object), `evidence_text_chars`, and
   `evidence_text_sha256` — the contract's provenance mapping is now
   column-true, and the text itself is never stored. `file_operations` gains
   `classification_id`, the link to the stored decision an operation
   executes.

3. **Recovery journal semantics**: `operation_status` gains `in_progress`.
   Operation rows are journaled — with their staleness snapshots — at
   **authorization time** (approval or confident auto-execution), before any
   filesystem mutation; startup recovery reconciles `in_progress` rows. The
   staleness snapshots are therefore decision-time by construction, closing
   the audit's "no decision-time version snapshot / no journal state" gap.
   `source_size` and `source_mtime_at_record` are NOT NULL, so every journal
   row carries its snapshot by schema enforcement.

4. **Terminal-plan purge resolution**: `group_plans.parent_directory_id` is
   non-null while the plan is active and set NULL at terminalization,
   retaining `parent_path_snapshot`; `created_directory_id` retains the
   identity of the directory a plan created. This resolves the audit's
   SQLite-verified foreign-key failure for purge-with-terminal-plans and
   the "created directory identity not retained" gap. The
   `created_directory_id` link is historical, not authoritative: it becomes
   NULL at directory purge (ON DELETE SET NULL), so a created directory
   remains purgeable once its plans are terminal.

5. **Stale-sentence sweep completed by search**: sixteen reconciled
   locations across the six main documents (the audit's C1–C16 family,
   including §14's online-rename semantics now aligned with ADR-0006's
   delete+new), plus repair of 19 broken relative ADR links in
   technical-design §20.

6. **Overclaim corrections**: ADR-0014 item 2's "preserves safety" and
   ADR-0015 Part 2's "safety is not affected" are replaced by the bounded
   statement — staleness revalidation catches size/mtime changes, and a
   replacement preserving **both** attributes evades it without content
   hashing. ADR-0015 Part 2 gains option **A′** (a bounded content hash in
   the staleness snapshot) so the 2026-12-10 mentor discussion sees the
   full option space. The correction is visibly dated in the brief, not
   laundered.

7. **Calendar and metric clarifications**: ADR-0001's Apr 12–30 TUI window
   is the explicit, sole exception to the Apr 10 code freeze; ADR-0005's
   "≥ 2/3 raters" means a strict majority of the seated raters (2 of 3, or
   3 of 4).

8. **Accepted residual**: forward wall-clock jumps can shorten the realized
   grace window; accepted as bounded (execution still revalidates
   eligibility, and monotonic clocks do not survive restart). Documented
   here rather than silently ignored.

## Deliberately not decided here

- [ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md)
  (`classify` semantics) and
  [ADR-0015](ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md)
  (cleanup provenance; replacement identity, now with options A/A′/B/C)
  remain deferred to the 2026-12-10 mentor discussion.
- The b4_jev failure protocol and the labeling rubrics remain January
  corpus-plan work; the token lifecycle is now decided
  ([ADR-0019](ADR-0019-v1-runtime-remainder.md)).
- Structural consolidation of technical-design's overlapping
  decision-status sections (§3.3/§20/§31) remains optional editorial work;
  they are now mutually consistent in content.

## Consequences

- The decision contract's guarantees are schema-true rather than
  prose-asserted; the durable state now backs every provenance and recovery
  claim the contract makes.
- All repairs were applied via exactly-specified edit passes and
  machine-verified where applicable; an independent verification pass
  follows this record.
- **Process rule for all future repair work**: sweeps must be search-driven
  (grep over the full corpus), never enumeration-driven — list-driven
  patching against incomplete lists was the failure mode of ADR-0013 and
  ADR-0014, twice.
- The independent verification pass (2026-12-08) reported REPAIR INCOMPLETE
  on one criterion — the unqualified safety claims surviving in ADR-0014
  item 2's body and ADR-0015's S1–S3 scenarios — plus the stale
  `parent_directory_id NOT NULL` reference in ADR-0009, the
  `created_directory_id` purge foreign key, and nullable staleness
  snapshots. All of these were fixed in the follow-up pass and re-verified
  (verdict: REPAIR COMPLETE); decisions 3 and 4 above reflect the enforced
  state.
- The next cold audit's resolution table should show audit 3's findings
  resolved; anything it independently rediscovers is repair work, not
  surprise.
