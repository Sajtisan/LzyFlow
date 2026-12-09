# ADR-0010 (NEEDS DECISION): Semantics of `classify = false` for later dynamic grouping

**Status:** **NEEDS DECISION — deferred.** Nothing here is decided. Mentor
discussion scheduled 2026-12-10. When decided, this document's status flips to
Accepted with the chosen semantics recorded in §"The two candidate
semantics"; a contrary choice later requires a new ADR. Until then this
document is a decision brief, not a record of product behavior.

## 1. The question, in one paragraph

A rule with `classify = false` routes files to their category root
deterministically, with no semantic placement decision — that much is agreed.
The open question is whether such files may later be pulled into adaptively
created groups by the dynamic-mode regrouping pass, or whether the flag
exempts them from every semantic decision for the lifetime of the product.
This brief exists so the decision can be made deliberately, with the mentor,
rather than inferred from the flag's name.

## 2. Where the flag lives today

- [configuration.md](../design/configuration.md): *"`classify = false` selects
  deterministic root routing. `classify = true` permits semantic refinement
  consistent with the global mode. Whether this flag also opts out of later
  grouping must be defined explicitly; do not silently overload it into
  another consent mechanism."*
- [technical-design.md §13](../design/technical-design.md): *"Whether this flag also
  opts out of later grouping is unresolved and must not be inferred from its
  name."* The same section states: *"Files LzyFlow places can participate in
  later dynamic grouping."*
- Setup does not ask about this flag; it is per-rule configuration.

## 3. What is already agreed (identical under both candidates)

- `classify = false` = deterministic root routing at placement time; no
  semantic placement, no semantic folder selection, ever.
- In **static mode the two candidates are indistinguishable**: static mode has
  no adaptive grouping, so nothing differs there at all. The decision affects
  **dynamic-mode users only** — which, per ADR-0001, is the flagship feature.
- Safety is unaffected by either choice: no-overwrite, review routing,
  execution-time revalidation, and undo apply identically. This is a
  **consent-semantics question, not a safety question**.
- The file's durable provenance is identical either way: the daemon performs
  the move, so `files.origin = 'placed'` and a `file_operations` row exists.
  The question is what the *regrouping candidate query* does with that
  provenance.

## 4. The two candidate semantics

### A — Fully deterministic

The rule's files are exempt from **all** semantic decisions forever: root
routing at placement, and never eligible for the later regrouping pass, even
in dynamic mode, even at an adopted destination.

### B — Routing-only

The flag governs the placement decision only. Grouping eligibility follows
the documented placement/adoption provenance: a rule-routed file *was*
placed by LzyFlow, so it may participate in later dynamic grouping like any
other placed file.

### Where they differ

| Situation | A | B |
| --- | --- | --- |
| Static mode, any file | identical — no grouping exists | identical |
| Dynamic mode, initial placement | identical — deterministic root routing in both | identical |
| Dynamic mode, later regrouping | exempt — never a candidate | eligible like any placed file |
| Rule-routed files inside an adopted destination | exempt files punch **holes** in the grouping candidate set | uniform eligibility, no holes |

## 5. Worked scenarios

**S1 — Invoices.** A `documents` rule with `classify = false`. Over a
semester, 15 invoice PDFs accumulate at the Documents root. Under A they stay
there until the user files them manually — arguably exactly what was asked
for. Under B the regrouping pass may propose "Q1 invoices" and, if confident
within policy limits, create it — which is also a plausible reading of "the
AI shouldn't *classify* invoices, but it's welcome to keep my root tidy."

**S2 — Legal documents.** A user sets `classify = false` intending "the AI
never touches these." Under B they may later be grouped. This is the strongest
intuition supporting A. Under B the honest answer to that user is a future
explicit `grouping = false` rule key (§7), because their intent is real but
the flag they used doesn't say what they mean.

**S3 — Mixed destination (the cluster-hole problem).** A destination with
`include_existing_files = true` (adopted) also receives rule-routed
`classify = false` files. Under A the grouping pass sees a candidate set with
exempt files punched out of it: related documents sit next to each other on
disk, one is invisible to the grouper, and the resulting group boundaries
fragment around the holes — the failure mode the anti-fragmentation invariants
exist to prevent. Under B eligibility is uniform and clusters are coherent.

**S4 — The study.** Under A those files are inert for the adaptive-grouping
experiments (smaller denominators, one fewer scenario type). Under B,
"deterministically routed files later coalescing into a group" is a real user
story the sequential corpus can exercise.

## 6. Comparison

| Dimension | A: Fully deterministic | B: Routing-only |
| --- | --- | --- |
| Consistency with the documented consent model | Requires **amending §13's sentence** ("Files LzyFlow places can participate in later dynamic grouping") with a carve-out | Requires **no amendment**; behavior already matches the sentence |
| Meaning of each config knob | `classify` answers two questions at once (placement + eternal grouping exemption) — an overloaded key | Clean trichotomy: `mode` = "is adaptive structure on?", adoption = "may existing files join?", `classify` = "is placement semantic or deterministic?" |
| User surprise | Least surprise for the S2 user: "don't classify" means "never touch" | Surprise risk is real but bounded: the user explicitly chose dynamic mode in setup, whose documented promise is adaptive structure; uncertainty still routes to review |
| Grouping quality | Holes in candidate sets (S3) | Uniform, hole-free clusters |
| Thesis richness | Inert files, smaller study denominators | An extra real scenario; larger eligible mass |
| Implementation cost | One extra filter in the regrouping candidate query (trivial) | No extra filter (trivial) |
| Documentation change | Amend §13 + configuration.md carve-out | Clarify configuration.md's trichotomy wording only |

## 7. Option C — an explicit `grouping` key (composable with either)

Regardless of A or B, the need in S2 ("never group these, ever") is real and
deserves its own honest config key — e.g. a per-rule `grouping = false` —
rather than being an overloading of `classify`. C is not mutually exclusive
with A or B: it can ship later as a two-line addition. The decision at hand
is only what `classify` alone means. Notably, C also serves as the principled
tie-breaker: *if* the mentor conversation does not resolve A vs B, the
fallback is B's no-carve-out reading plus an explicit `grouping` key — making
every exemption explicit rather than overloaded.

## 8. Thesis impact

- The decision contract (ADR-0008) does not change: the caller
  scope-filters candidates before any decision maker sees them; the
  eligibility filter is caller-side either way.
- The schema (ADR-0007) does not change: provenance exists identically.
- The corpus can be authored to cover both behaviors until the decision; only
  the regrouping candidate query and one sentence in configuration.md await
  the choice.
- **Deferral cost is therefore zero** — nothing else in Tier B or the
  milestone calendar is blocked by waiting until 2026-12-10.

## 9. Questions for the mentor

1. Reading only the rule (`classify = false`, destination Documents) — with
   no documentation — what would you *expect* happens three weeks later to
   those files at the root in dynamic mode?
2. Is consent cleaner with one axis (placement/adoption provenance + global
   mode) or two (provenance + a per-rule flag that overrides it)?
3. Is amending the existing §13 sentence with a carve-out acceptable, or is
   the sentence closer to the original intent?
4. Does the cluster-hole scenario (S3) matter enough on its own to decide?
5. Should "never group these" become an explicit future key (`grouping`)
   regardless of the A/B outcome?
6. For the assessed study, which denominator produces the more defensible
   experiment: inert files (A) or uniformly eligible files (B)?
7. Is there a third semantics this brief has missed?

## 10. Decision criteria

Choose **A** if the conversation lands on: predictability of a per-rule flag
outranks architectural uniformity; the S2 user must be protected by the flag
itself; the §13 amendment is acceptable.

Choose **B** if it lands on: consent lives at mode + adoption level; the flag
should mean exactly and only what it says about placement; §13's existing
sentence should stand; the S2 user gets the explicit `grouping` key instead.

If unresolved: adopt B with the explicit `grouping` key planned as the
escape hatch (§7), and record the reasoning here.
