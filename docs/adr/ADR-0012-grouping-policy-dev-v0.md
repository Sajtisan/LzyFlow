# ADR-0012: Grouping policy — provisional profile `dev-v0`

**Status:** Accepted as the starting tunable profile; final values are
calibrated under the ADR-0005 protocol
**Date:** 2026-12-08
**Freezes:** the existence of the policy knobs and their dev-v0 starting
values, from the open grouping-policy questions in technical-design §11/§20

## Context

Technical-design §11 deliberately leaves grouping criteria, limits, and
values open ("no universal minimum file count", "a quiet-period strategy is a
proposal, not an agreed timer"). But implementation requires concrete
numbers to build against, and ADR-0005's protocol already governs how
numbers change: tune on the development split, freeze before the held-out
evaluation. This ADR therefore fixes the *knobs* and their *starting values*
as the versioned policy profile **`dev-v0`** — nothing here is a final,
calibrated value.

## Decision — profile `dev-v0`

| Knob | dev-v0 value |
| --- | --- |
| Regrouping evaluation trigger | Quiet period of **15 minutes** with no new eligible arrival at a destination; also at daemon startup and after config reload |
| Max new folders per parent per pass | **2** |
| Minimum cluster size (group proposal) | **4 files** — fewer remain at the root awaiting evidence |
| Single-file group creation | **None automatically** in dev-v0; single-file placement only via review resolution |
| Subdivision consideration threshold | Group has **≥ 8 members** |
| Folder label policy | Extractive only (cTF-IDF-class representative phrase), **≤ 48 characters**, source-language tokens preserved (EN/HU); no generative naming in V1 |
| Creation depth limit | **≤ 3 levels** beneath the category root (ADR-0005 target 4) |
| Acceptance thresholds | lightweight **0.75** / semantic **0.80** / minimum margin **0.05** — the inherited provisional examples, now owned by this profile |

## Governance

- Profile identity `dev-v0` is recorded in decision provenance
  (`policy_profile`, ADR-0008).
- All values are tuned **only on the development split** during February
  calibration; the resulting `dev-v1` (or later) is frozen before the
  held-out run per ADR-0005.
- Depth ≤ 3 is also an acceptance target (ADR-0005) and changes only with a
  target revision, not silently during calibration.
- A negative calibration result (e.g., no threshold achieving target 1's
  precision/coverage) is reportable per ADR-0005's consequences.

## Consequences

- The grouping machinery, clustering parameters, and quiet-period scheduler
  can be implemented immediately against these numbers.
- Configuration never exposes these as user-facing keys in V1; the profile is
  an internal policy identity, consistent with "configuration is user
  intent" (principle 5).
- Adding a new knob (e.g., a single-file exception rule) requires a profile
  version bump and an ADR note, so the February calibration has a stable
  before/after story.
