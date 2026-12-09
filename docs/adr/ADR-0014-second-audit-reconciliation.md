# ADR-0014: Second-audit reconciliation

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0016](ADR-0016-contract-durability-closure.md):** "Deliberately not decided here" item 2 overstated safety — size/mtime-preserving replacements evade staleness revalidation; the bounded guarantee and a hash-strengthening option are recorded in ADR-0015 Part 2 (corrected).

## Context

A second cold audit
([docs/audits/2026-12-08-documentation-audit.md](../audits/2026-12-08-documentation-audit.md))
scored the set **79/100** and machine-verified (ajv 8, draft 2020-12) two
enforcement gaps, plus a systematic list of residual stale sentences that
ADR-0013 claimed to have reconciled but had not.

## Decision

1. **Schema null-enforcement tightened (machine-verified gap closed).** The
   `then` branches now enforce non-nullness, not key presence:
   `place` requires a non-null integer `directory_id`; group actions require
   a non-null `parent_directory_id` and a pattern-valid `folder_label`;
   `none_fits` requires the other intent fields **present as null**, exactly
   as the contract prose states. The contract's Errata gains item 5. The
   "arbitrary absolute paths are unrepresentable" guarantee is now
   machine-verifiable rather than overstated.

2. **The stale-sentence sweep ADR-0013 claimed is now actually completed.**
   Reconciled with ADR pointers: README (grouping limits; command flags);
   technical-design §9.1 (grace persistence decided), §10 (durability
   decided), §11.3 (extractive-only naming; single-level creation),
   §11.4 (dev-v0 thresholds; selected model), §14 (decided uniqueness and
   conditional purge), §20 bullet list (every decided bullet now cites its
   ADR), §27.4 (metric roster and targets pre-declared), §30 (acceptance
   targets and experiment set); development.md (targets line);
   ai-research.md (quiet period and knobs as dev-v0); security.md (criteria
   and limits as dev-v0; watcher cancellation/file identity/restart timing
   decided).

3. **ADR-0009's "only unresolved product question" overclaim corrected.**
   The `classify` brief is the only open question with a *standing decision
   brief*; other deliberately open items remain tracked in technical-design
   §3.3 and configuration.md "Open choices".

4. **ADR-0013 point 5's scope overclaim acknowledged.** Its amendment
   pointer now records that the completed sweep lives here.

5. **ADR-0001's hour arithmetic cross-pairing stated explicitly:**
   21 h/wk at 80% efficiency ≈ 294 h and 28 h/wk at 70% ≈ 343 h across
   ~17.5 weeks — the endpoints pair low hours with high efficiency and vice
   versa, as the original estimate intended.

## Deliberately not decided here (left to the author)

Both are recorded as open design items. They are **not** silently resolved,
and no document claims they are:

1. **Cleanup-policy provenance.** "Files placement history proves LzyFlow
   placed under a matching cleanup policy" is unenforceable in Revision 9:
   no cleanup-policy identity is recorded at placement time, and policies
   live in mutable TOML. Fixing it requires a design decision — what is
   snapshotted at placement (cleanup mode, rule identity, or configuration
   fingerprint) and how later policy changes interact with old placements.
   Deletion provenance is safety-relevant and deserves the author's (and
   possibly the mentor's) explicit choice.

2. **Same-name replacement within one poll interval.** With polling-only
   detection (ADR-0006) and no size/mtime columns on `files`, a replacement
   occurring inside one 5-second interval is treated as a modification of
   the existing row rather than `missing` + fresh identity. Execution-time
   staleness revalidation **bounds the safety exposure** (a replacement
   changing size or mtime invalidates the stored action); a replacement
   preserving both attributes evades it without content hashing — the
   bounded statement and the hash-strengthening option are in ADR-0015
   Part 2 (corrected). Row identity is affected in every replacement case.
   The choice — accept and document the limitation, add identity-break
   signals, or add a bounded content hash to the staleness snapshot — is a
   schema and sweep-semantics decision for the author.

## Consequences

- Internal consistency and technical soundness are expected to move
  materially on a third cold audit; the audit artifact is preserved verbatim
  in `docs/audits/`.
- The three overlapping decision-status sections in technical-design
  (§3.3, §20, §31) are now mutually consistent; structural consolidation of
  those sections remains optional editorial work, not decided here.
- The self-declared open items (token lifecycle, b4_jev failure protocol,
  labeling rubrics) remain scheduled January corpus-plan work.
