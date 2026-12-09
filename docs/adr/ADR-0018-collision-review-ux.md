# ADR-0018: Collision review UX

**Status:** Accepted
**Date:** 2026-12-09

## Context

The original backlog's item 16: no-overwrite is the correct baseline
(security.md rejects automatic numbered renaming), but a popular filename
like `report.pdf` colliding forever with no resolution path would flood the
review queue with namespace junk and distort ADR-0005's review-rate target.
The baseline promise had no UX behind it.

## Decision

1. **Collisions surface as a distinct conflict review category**, carried
   by reason codes on the classification and by `member_status =
   'conflict'` on plan members. Never a silent skip; never an automatic
   rename. Repeated conflicts remain in the same category with the same
   reason codes — repetition changes nothing automatically.

2. **The review-rate metric excludes collision outcomes.** Review rate
   measures *decision uncertainty*; a conflict is *namespace congestion*.
   Conflicts are reported separately as their own outcome class. This
   amends ADR-0005 target 6's denominator.

3. **`resolve` gains an explicit tie-breaker.** The grammar becomes
   `lzyflow resolve <file-id> --to <destination> [--as <new-name>]`: the
   human may place the file under a new, single-segment-validated name.
   The operation records both paths. ADR-0011's grammar is amended
   accordingly. No other automatic resolution exists, ever.

## Consequences

- security.md's "automatic numbered collision renaming is not part of the
  established V1 baseline" is affirmed and now paired with an actual
  user path instead of a dead end.
- ADR-0005's metric 6 remains meaningful under filename congestion; the
  evaluation reports conflicts as a separate outcome class.
- Tests must cover: collision surfacing, `--as` resolution with segment
  validation, and repeated-conflict stability (no automation triggers).
