# ADR-0001: Assessed thesis slice, milestone calendar, and cut lines

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0013](ADR-0013-post-review-reconciliation.md), arithmetic clarified by [ADR-0014](ADR-0014-second-audit-reconciliation.md):** the 290–340 productive-hour endpoints pair low hours with high efficiency and high hours with low efficiency (21 h/wk × 80% ≈ 294 h; 28 h/wk × 70% ≈ 343 h) across ~17.5 weeks; the TUI window (Apr 12–30) deliberately overlaps the start of writing (Apr 10), with the Apr 30 hard cut as the guard.
**Amended 2026-12-08 by [ADR-0016](ADR-0016-contract-durability-closure.md):** the Apr 12–30 TUI window is an explicit, sole exception to the Apr 10 code freeze: after Apr 10 only TUI presentation code over shared application services may change, and only while all checkpoints are green; the Apr 30 hard cut remains absolute.
**Amended 2026-12-09 by [ADR-0019](ADR-0019-v1-runtime-remainder.md):** the written thesis is in Hungarian (author-native); the writing reserve is therefore comfortable rather than tight.

## Context

LzyFlow is the author's BSc thesis project. Submission deadline:
**2027-05-22** (confirmed by the author; to be re-verified against the faculty
calendar). The author can commit roughly 3–4 hours per day, yielding
approximately **17 build weeks and 290–340 productive hours** before writing
begins around 2027-04-10.

The committee primarily grades the **written thesis and experiment rigor**;
the working system is supporting evidence. The author's stated priorities,
in order: dynamic mode and adaptive regrouping/subdivision, viability on low
system resources, correct placement, and logical folder naming.

The documented Product V1 (daemon + REST + CLI + TUI + SQLite crash recovery +
adaptive grouping + rename/merge suggestions + per-destination overrides +
noninteractive integration) is estimated at well over 500 productive hours and
does not fit the timeline. The thesis scope must therefore be an explicit,
pre-declared subset.

The "larger integrating project" (Lzy-Brain / embedded host) is a future
personal plan, **not** an assessed thesis requirement.

## Decision

The assessed thesis slice is a **research-first core with a thin product
shell**:

**Shipped and assessed:**

- watch → stability → 60-second grace → `to-be-deleted` exclusion;
- static placement with broad-root fallback, review, fixed approval,
  history, undo, and interrupted-move recovery;
- dynamic mode including coarse group creation **and** adaptive
  regrouping/subdivision — the flagship contribution;
- thin CLI (interactive and fully noninteractive setup);
- localhost REST limited to what the CLI needs; basic notifications;
  one simple `systemd --user` unit.

**Kept at the author's explicit request, scheduled last:**

- TUI setup, implemented over shared application services (Spectre.Console-class
  wizard, estimated 30–40 h), targeted for **2027-04-12..30**, only if all
  prior checkpoints are green. **Hard cut: 2027-04-30.** If cut, the thesis
  documents TUI setup as future product work.

**Cut from thesis scope (product roadmap retains them):**

- rename/merge suggestions and per-destination mode overrides;
- the embedded host (Lzy-Brain);
- installer polish beyond the basic unit file.

**Milestone calendar with pre-declared cut lines:**

| Checkpoint | Must be true, or the cut fires |
| --- | --- |
| 2027-01-31 | Static pipeline end-to-end (watch → grace → placement → review → undo, CLI-driven). Else adaptive regrouping becomes study-only (Docker harness), not shipped. |
| 2027-02-28 | Corpus frozen and labeled; `b2_semantic` produces numbers. Else drop the learned variant (`b3`) and compare b0–b2 only. |
| 2027-03-31 | `b3` trained and calibrated; closed-loop replay complete; dynamic mode works in the daemon. Else freeze with existing results and report honestly. |
| 2027-04-10 | Code freeze. Writing begins. Resource measurements tabulated. |
| 2027-04-30 | TUI hard cut. |
| 2027-05-22 | Submission. |

## Consequences

- The thesis consciously amends the Rev 8 product statement that "both TUI and
  CLI setup are required": the **thesis deliverable** ships CLI only (plus TUI
  if the April window allows). Product V1 keeps both interfaces as roadmap
  requirements. The technical design's own distinction between product
  requirements and thesis scope (§23) covers this.
- Adaptive regrouping may appear in the experiments (Docker replay) even when
  cut from the shipped daemon; no thesis content is lost by a product cut.
- The Jan/Feb/Mar cut lines are binding: they prevent schedule negotiation
  with sunk-cost features in April.
- Follow-up documentation debt: README and technical-design §23 should
  reference this ADR for the assessed slice.
