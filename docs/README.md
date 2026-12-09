# LzyFlow documentation — project hub

This is the navigation center for LzyFlow's documentation. The repository is
specification-first: every load-bearing decision is recorded, dated, and
cross-referenced, and most of what remains open is open **on purpose**, with
a standing brief.

**Current state:** sixteen decisions are recorded and verified; three
questions carry standing briefs for the 2026-12-10 mentor discussion
([ADR-0010](adr/ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md),
[ADR-0015](adr/ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md));
two artifacts (labeling rubrics, the b4_jev failure protocol) are scheduled
January corpus-plan work. The milestone calendar with its binding cut lines
is [ADR-0001](adr/ADR-0001-thesis-slice-and-milestones.md).

## Where to read first, by purpose

- **Mentor / thesis discussion** —
  [ADR-0001](adr/ADR-0001-thesis-slice-and-milestones.md) (assessed slice,
  calendar, cut lines), then the two open briefs:
  [ADR-0010](adr/ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md)
  and
  [ADR-0015](adr/ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md).
- **Examiner** — [ADR-0005](adr/ADR-0005-targets-and-protocol.md)
  (pre-declared targets and the declare→calibrate→freeze→evaluate
  protocol), plus the [independent audits](audits/) with their verified
  repairs in [ADR-0016](adr/ADR-0016-contract-durability-closure.md).
- **Implementer / future maintainer** — the
  [V1 technical design](design/technical-design.md), the
  [decision contract](contracts/decision-contract.v1.md) and its
  [JSON Schema](contracts/schemas/decision-v1.schema.json), the
  authoritative [Revision 9 schema](database/schema.dbml), and the full
  [ADR index](adr/README.md).

## Decision landscape

All records live in [`docs/adr/`](adr/README.md):

| Theme | Records |
| --- | --- |
| Thesis scope, calendar, cut lines | ADR-0001 |
| Research questions, corpus, targets | ADR-0002, 0004, 0005 |
| Model roster & runtime technology | ADR-0003, 0006, 0019 |
| Durable state & file identity | ADR-0007 |
| Decision contract & CLI grammar | ADR-0008, 0011 |
| Grouping policy & concurrency | ADR-0012, 0017 |
| Configuration freezes & collision UX | ADR-0009, 0018 |
| Audit repairs & verification | ADR-0013, 0014, 0016 |
| **Open — mentor meeting 2026-12-10** | **ADR-0010, 0015** |

## Catalog

| Path | Contents |
| --- | --- |
| [`design/technical-design.md`](design/technical-design.md) | The canonical V1 specification: product behavior, architecture, lifecycle, invariants, evaluation design |
| [`design/configuration.md`](design/configuration.md) | The TOML configuration surface, validation rules, and hot-reload behavior |
| [`design/security.md`](design/security.md) | Safety principles, authority model, and the token design |
| [`research/ai-research.md`](research/ai-research.md) | The model-candidate catalogue and evaluation direction |
| [`process/development.md`](process/development.md) | Build, test, and CI conventions |
| [`adr/`](adr/README.md) | Nineteen decision records with context, alternatives, and consequences |
| [`contracts/`](contracts/decision-contract.v1.md) | The frozen decision contract v1 and its machine-validatable JSON Schema |
| [`database/schema.dbml`](database/schema.dbml) | The authoritative Revision 9 durable-state schema |
| [`audits/`](audits/) | Independent cold reviews with machine-verified findings, preserved verbatim |

## Future homes

January's corpus-plan work will land in `research/corpus/` (labeling
rubrics, corpus documentation) and `research/experiments/` (experiment
reports); the directories appear with their first content, not before.

## Notes on the audits

The files in [`audits/`](audits/) are **frozen evidence**: they quote
documentation paths as they existed on 2026-12-08, before the
2026-12-09 reorganization into `design/`, `research/`, and `process/`.
Those references are correct for their date and are deliberately not
repaired.
