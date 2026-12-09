# ADR-0013: Post-review documentation reconciliation

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0014](ADR-0014-second-audit-reconciliation.md):** point 5's reconciliation scope was overclaimed — the residual stale sentences the second audit enumerated were completed by ADR-0014.

## Context

A cold documentation review (the standardized scoring prompt, 2026-12-08)
scored the set **81/100** and enumerated nineteen contradictions plus
arithmetic/precision nits. The heaviest findings: the decision-contract pair
disagreed with itself (text evidence missing from the schema; free-form plan
paths contradicting the "unrepresentable" safety claim; null-vs-omit
semantics; requiredness drift); four decided behaviors still carried "open"
body text; the CLI and REST identifier models disagreed; and the
directory-purge design was impossible against `files.directory_id NOT NULL`.

Nothing here reverses any ADR decision. This ADR reconciles the record with
the decisions that were already made.

## Decision

1. **Decision contract corrected in place (not v2).** No consumer existed
   when the flaws were found, so v1 is amended with an Errata section in
   [decision-contract.v1.md](../contracts/decision-contract.v1.md) and the
   corrected schema
   [decision-v1.schema.json](../contracts/schemas/decision-v1.schema.json):
   (a) `context.file.text` now exists — the envelope carries the normalized
   text, making the fingerprint definition satisfiable; (b)
   `intent.plan_members` carries file identities only; path snapshots are
   executor-computed, making the "arbitrary absolute paths are
   unrepresentable" guarantee structurally true; (c) `place` requires
   `directory_id`, `kind` is tied to the action set and group context, and
   `none_fits` nulls all other intent fields; (d) provenance requiredness is
   aligned (`raw_scores` and `reason_codes` required; `runner_up` and
   `calibrated_confidence` optional where meaningless). ADR-0008 carries an
   amendment pointer.

2. **CLI identifier model aligned on file identity.** `lzyflow approve
   <file-id>` / `lzyflow resolve <file-id> --to` operate on the file's
   current pending decision (at most one exists per file under the
   serialization invariant), matching REST `POST /files/{id}/approve|resolve`.
   ADR-0011 is amended accordingly; technical-design §5's map matches.

3. **Directory purge is conditional on being unreferenced.** A soft-deleted
   directory is purged only when no file rows and no active plan references
   remain; otherwise it persists indefinitely (retention ~30 days is a
   minimum guideline, not a promise). This resolves the foreign-key
   impossibility against `files.directory_id NOT NULL`. The DBML purge
   comment now states it. ADR-0007 carries an amendment pointer.

4. **Cross-plan competing moves are database-prevented.** New partial unique
   index: `group_plan_members(file_id) WHERE member_status = 'pending'` —
   a file belongs to at most one pending plan. ADR-0007 carries an
   amendment pointer.

5. **Stale body text reconciled.** technical-design §4.3/§7 (no
   `FileSystemWatcher`), §5 (service subcommands; approve/resolve
   identifiers), §10/§18 (grace decided), §11.2 (quiet period = `dev-v0`);
   development.md and ai-research.md "remain open" claims;
   configuration.md (grace/provisioning/return behavior decided; acceptance
   thresholds are internal policy, not user-facing TOML keys; the
   `threshold_profile` example removed from both illustrative TOML blocks;
   validation list updated); and ADR-0009's inaccurate consequence sentence
   about which unresolved language remained.

6. **Metric denominators declared** (fulfilling ADR-0005's promise to
   declare denominators): coverage = auto_executed / all eligible
   decisions; review rate = needs_review / (auto_executed + needs_review) —
   decided outcomes; wait/reject are reported separately and never silently
   dropped from the eligible denominator. Targets 1 and 6 are jointly
   satisfiable with wait/reject occupying the remainder. ADR-0005 carries
   an amendment pointer.

7. **Milestone arithmetic assumptions stated.** ADR-0001's 290–340
   productive hours derive from 21–28 nominal hours/week at 70–80%
   efficiency across ~17.5 weeks; the TUI window (Apr 12–30) deliberately
   overlaps the start of writing (Apr 10) because writing runs at partial
   capacity, with the Apr 30 hard cut as the guard. ADR-0001 carries an
   amendment pointer.

## Consequences

- Known accepted gaps remain open and are **not** fixed here: the API token
  lifecycle detail, the b4_jev network-failure protocol, and the labeling
  rubric drafts — the latter two are January corpus-plan work by design.
- ADR-0001, ADR-0005, ADR-0007, ADR-0008, and ADR-0011 carry one-line
  amendment pointers to this ADR; their original decisions are unchanged
  except where explicitly noted above.
- The standardized documentation review prompt should be re-run cold after
  this reconciliation. The internal-consistency dimension (69/100) and
  technical soundness (74/100) are expected to move materially; any residual
  findings are repair work, not surprises.
- ADR-0010 (`classify` semantics) is untouched by this reconciliation: the
  review verified its quarantine, and it remains deferred to the
  2026-12-10 mentor discussion.
