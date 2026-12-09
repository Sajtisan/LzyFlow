# Architecture and scope decision records

This directory records binding decisions and the reasoning behind them. Each ADR
is immutable once accepted; superseding a decision requires a new ADR that
references the old one.

| ADR | Decision |
| --- | --- |
| [ADR-0001](ADR-0001-thesis-slice-and-milestones.md) | Assessed BSc thesis slice, milestone calendar, and pre-declared cut lines |
| [ADR-0002](ADR-0002-research-questions.md) | Primary and secondary research questions |
| [ADR-0003](ADR-0003-model-roster-and-runtimes.md) | Decision-variant roster, hosted Jev disposition, and experiment/product runtimes |
| [ADR-0004](ADR-0004-evaluation-corpus.md) | Constructed evaluation corpus, labeling protocol, and Enron sanity track |
| [ADR-0005](ADR-0005-targets-and-protocol.md) | Pre-declared numeric targets and the evaluation protocol |
| [ADR-0006](ADR-0006-v1-runtime-technology.md) | SQLite access (EF Core), polling-only detection, and text extraction stack |
| [ADR-0007](ADR-0007-schema-and-file-identity.md) | Revision 9 durable-state schema and path-relative file identity |
| [ADR-0008](ADR-0008-decision-contract.md) | Decision contract v1 (normative doc + JSON Schema) |
| [ADR-0009](ADR-0009-configuration-freezes.md) | Configuration and setup freezes (provisioning, single-level parents, bootstrap lock, fixed grace) |
| [ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md) | `classify = false` grouping semantics — **deferred**, decision brief for the 2026-12-10 mentor discussion |
| [ADR-0011](ADR-0011-cli-contract.md) | CLI contract: grammar skeleton, JSON envelope, noninteractive setup, exit codes |
| [ADR-0012](ADR-0012-grouping-policy-dev-v0.md) | Grouping policy provisional profile `dev-v0` (tunable, ADR-0005-governed) |
| [ADR-0013](ADR-0013-post-review-reconciliation.md) | Post-review reconciliation: contract errata, stale-text sweep, purge semantics, denominators |
| [ADR-0014](ADR-0014-second-audit-reconciliation.md) | Second-audit reconciliation: schema non-null enforcement, completed stale sweep, two design items left open |
| [ADR-0015](ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md) | **Deferred** — decision brief: cleanup-policy provenance and same-name replacement identity (mentor discussion 2026-12-10) |
| [ADR-0016](ADR-0016-contract-durability-closure.md) | Contract-to-durability closure: schema-true contract guarantees, provenance columns, journal semantics, terminal-plan purge, audit-3 sweep |
| [ADR-0017](ADR-0017-concurrency-and-first-run.md) | Concurrency: observer + single mutation executor; first-run per-watch consent and backfill |
| [ADR-0018](ADR-0018-collision-review-ux.md) | Collision review UX: conflict category, metric exclusion, `resolve --as` |
| [ADR-0019](ADR-0019-v1-runtime-remainder.md) | V1 runtime remainder: token lifecycle, TUI framework, logging, adoption closure, thesis language |

ADR-0001 through ADR-0005 were decided together on 2026-12-08 as the thesis
Tier A decision set. They scope the **assessed thesis deliverable**, which is a
subset of the documented Product V1 requirements; they do not remove Product V1
requirements from the product roadmap.
