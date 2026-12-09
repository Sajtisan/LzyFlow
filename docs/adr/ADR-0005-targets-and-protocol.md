# ADR-0005: Pre-declared numeric targets and evaluation protocol

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0013](ADR-0013-post-review-reconciliation.md):** metric denominators declared — coverage over all eligible decisions; review rate over decided outcomes (auto_executed + needs_review); wait/reject reported separately, never dropped from the eligible denominator.
**Amended 2026-12-08 by [ADR-0016](ADR-0016-contract-durability-closure.md):** target 2's "≥ 2/3 raters" means a strict majority of the seated raters (author plus 2–3 peers: 2 of 3, or 3 of 4); a tied panel is never acceptable.
**Amended 2026-12-09 by [ADR-0018](ADR-0018-collision-review-ux.md):** target 6's review-rate denominator excludes collision conflicts — they are reported separately as namespace outcomes, not decision uncertainty.
**Supersedes:** the open "final thesis metric roster and numeric targets" in
technical-design §27.4 / §31.3

## Context

Technical-design §24 requires hypotheses, measurable targets, and the
selected comparison to be declared before final testing. Targets declared
after results are seen are not falsifiable. The author ratified the targets
below on 2026-12-08, before any model was trained or run.

## Decision

**Protocol (binding):**

1. **Declare** targets (this ADR).
2. **Calibrate** thresholds/policy only on the development split.
3. **Freeze** the calibrated policy before held-out evaluation.
4. **Evaluate once** on held-out courses/topics (closed-loop replay).
5. **Report full curves** (precision/coverage and related trade-offs), not
   only the chosen operating point.

Acceptance targets are distinct from internal policy thresholds: the
configuration document's `0.75`/`0.80`-style numbers are *policy*, tuned in
step 2; the table below is the *acceptance* layer. Every metric's denominator
and correctness definition (action-level vs file-level; multi-file plan
accounting per §26) is declared with the metric.

**Pre-declared targets:**

| # | Dimension | Target |
| --- | --- | --- |
| 1 | Confident placement | Automatic precision ≥ **0.90** at coverage ≥ **0.60** |
| 2 | Naming quality | ≥ **80%** of auto-created folder names rated acceptable/recognizable by ≥ 2/3 raters; unnecessary creation ≤ **15%** of created folders |
| 3 | Resources | ≤ **400 MB** resident (daemon + model, warm); ≤ **2 s** per-file warm decision incl. extraction; ≤ **10 s** cold start; ≤ **100 MB** model artifact (int8 ONNX); measured in Docker with resource caps |
| 4 | Hierarchy stability | Regroup churn ≤ **20%** of files relocated again after initial placement; created depth ≤ **3** levels beneath category root |
| 5 | Learned-component justification | `b3` ≥ `b1` and `b3` ≥ `b2` on automatic precision at matched coverage, held-out |
| 6 | Review as a feature | Review rate ≤ **40%** at target-1 precision |

## Consequences

- Missing a target is a **reportable finding**, not thesis failure; the
  protocol's value is that all results are pre-registered-shaped.
- Target 5 failing is the sanctioned negative result (ADR-0002): the product
  default then falls back to the measured-best local variant.
- Targets 3 and 4 double as product policy anchors (fragmentation limits,
  resource ceilings) for the daemon's own configuration defaults, subject to
  later product tuning.
- b4_jev is exempt from target 3 (hosted service; local-resource metrics do
  not apply) and never subject to target 5.
