# LzyFlow Documentation Audit — Evidence-Based Score

**Audit date:** 2026-12-08
**Auditor role:** independent documentation reviewer (cold review; no stake in the project)
**Scored artifact:** the documentation set only — reviewed as a specification, decision-record corpus, and research plan. Implementation progress was explicitly **not** scored, per the project's specification-first framing.

## Scope

Reviewed files (and only these; `src/` and `tests/` were not opened):

1. `README.md`
2. `docs/technical-design.md`
3. `docs/configuration.md`
4. `docs/security.md`
5. `docs/development.md`
6. `docs/ai-research.md`
7. `docs/database/schema.dbml`
8. `docs/contracts/decision-contract.v1.md`
9. `docs/contracts/schemas/decision-v1.schema.json`
10. `docs/adr/README.md` and every ADR it lists — the on-disk index lists **ADR-0001 through ADR-0013** (ADR-0013 is cited by the DBML and the decision contract, so it was read even though the original review brief said 0001–0012)
11. `.github/` templates (supporting process documentation)

**Verification method notes:**

- The key claim that the JSON Schema fails to enforce the decision contract's
  null-semantics was **machine-verified** with a live JSON Schema validator
  (ajv 8, draft 2020-12): `place` with `directory_id: null` validates; a
  group action with null `parent_directory_id` and null `folder_label`
  validates; `folder_label` correctly rejects `a/../../etc`, `..`, `/`,
  backslashes, and U+0000–U+001F/U+007F; `none_fits` with all other fields
  absent validates.
- CI claims were checked against `.github/workflows/ci.yml`; they match
  `development.md` §"Continuous integration" exactly (restore → format
  verification → Release build → test). The PR template and the documentation
  issue template (`.github/ISSUE_TEMPLATE/docs.yml`) are consistent with the
  documentation-first process.
- External claims that could not be verified within the set — the arXiv IDs
  (2609.37647, 2610.03935), TypeSafe/Jev hosted-only status and pricing, the
  Enron "standard 7-user subset," HippoCamp, Bergman et al. CHI 2019 — are
  treated as **unverified context** and did not move any score.

---

## 1. Verdict

This is a genuinely disciplined, decision-record-driven specification set whose strongest artifacts — the ADR corpus, the Revision 9 DBML, and the evaluation protocol — are rigorous to a degree unusual for a BSc project, and whose honesty infrastructure (uniform "this is not implemented" disclaimers, plus ADR-0013 publishing a prior 81/100 review against itself) is exemplary. However, the set **fails its own reconciliation bar**: ADR-0013 claims to have fixed "remain open" claims in technical-design, development.md, and ai-research.md, yet roughly fifteen residual stale or contradictory sentences survive, including two within-file contradictions, several in the very sections ADR-0013 names as reconciled. Separately, the decision contract's central safety claim ("an arbitrary absolute path from a model is *unrepresentable*, not merely rejected") is **overstated**: machine-verified, the JSON Schema accepts `place` intents with `directory_id: null` and group actions with null `parent_directory_id`/`folder_label`. The weighted result lands at the bottom edge of the 75–84 band, held there by internal consistency (64) and technical soundness (72); it does not yet meet that band's "minor flaws only" description.

## 2. Dimension table

| Dimension | Weight | Score | Justification |
|---|---|---|---|
| Coverage of stated scope | 15 | **88** | Product behavior, architecture, config, security, and evaluation are fully specified; residual gaps are mostly self-declared (token lifecycle, rubrics) or silent (cleanup-policy provenance). |
| Internal consistency | 15 | **64** | All structural floor-checks pass (DBML↔ADR-0007 exact; pointers resolve; folder_label rejects traversal — machine-verified), but ~15 stale/contradictory prose sentences survive, some inside ADR-0013's claimed reconciliation scope. |
| Decision quality & traceability | 20 | **84** | Real context, alternatives, costs, honest statuses, amendment pointers; ADR-0010 is a model quarantined brief; docked for ADR-0013's overclaimed reconciliation scope and thin alternatives in ADR-0009/0011. |
| Technical soundness | 20 | **72** | Strong concurrency guards and recovery design, but three genuine enforcement gaps: schema null-holes (machine-verified), unrepresentable cleanup "matching policy" provenance, and undetectable same-name replacement. |
| Epistemic honesty | 15 | **83** | Uniform implemented/planned/open/cut distinctions everywhere hunted; ADR-0013 self-publishes a hostile review; docked for ADR-0009's "only unresolved question" overclaim and the reconciliation overclaim. |
| Evaluation & reproducibility rigor | 10 | **85** | Pre-declared targets, declare/calibrate/freeze/test-once protocol, declared denominators, executable corpus plan with an external-validity track; rubrics and b4 failure protocol admittedly unwritten. |
| Organization & readability | 5 | **79** | Clear entry path and authority pointers (DBML header, ADR index), but the 850-line technical design has three overlapping decision-status sections whose stale text can give a searching reader the *wrong* answer (e.g., §9.1). |

## 3. Five most significant flaws

1. **The JSON Schema does not enforce what the contract's safety claim rests on — machine-verified.** *(High)*
   `decision-contract.v1.md` ("Intent semantics"; errata item 3) states `place` **requires** `directory_id`, group actions require a "known existing authorized parent" plus a "single validated path segment," and ADR-0008 calls arbitrary paths "unrepresentable in the schema, not merely rejected." But in `decision-v1.schema.json`, the base `intent` types allow null (`"directory_id": {"type": ["integer","null"]}`) and the `then` branches only enforce key *presence*, never non-nullness. Live ajv validation: `{"action":"place","target":"existing_folder","directory_id":null}` → **VALID**; `{"action":"create_group","target":"new_folder","parent_directory_id":null,"folder_label":null,"plan_members":[1]}` → **VALID**. Safety here is re-checkable, not by-construction; the docs claim by-construction.

2. **A cluster of stale "open" sentences contradict decided ADRs — including sections ADR-0013 claims it reconciled.** *(High)*
   Examples with the deciding record: technical-design §9.1 ("The precise persistence/state representation of completion time and grace eligibility is **not finalized**") vs ADR-0007 Decision 1 (decided: two durable columns, timestamp-compare recovery); technical-design §10 last paragraph ("implementation must determine what completion/grace information needs durability") vs the same; development.md:217 ("Numeric performance targets and the final metric roster **remain to be selected**") vs development.md:175 and ADR-0005's pre-declared table; ai-research.md:33 ("scheduling **are open**… a quiet period **is a proposal, not an agreed timer**") vs ADR-0012's frozen dev-v0 knobs and ai-research.md:161's own "Resolved" list. ADR-0013 point 5 explicitly lists technical-design §10/§18, development.md, and ai-research.md as reconciled — the reconciliation is incomplete as shipped.

3. **ADR-0009 (as amended) overclaims exclusivity of the open-question set.** *(Medium-High)*
   ADR-0009 Consequences: "the **only** deliberately unresolved product question is the deferred `classify` item." But configuration.md "Open choices" and technical-design §3.3 list additional deliberately open product questions: fine-grained destination exclusions, adoption rescans, post-setup adoption changes, temporary-folder equivalents for other watches, and naming-transform calibration. A decision record asserting the completeness of its own openness is a traceability error.

4. **Cleanup "matching policy" provenance is unenforceable in the Revision 9 schema.** *(Medium)*
   technical-design §13 and security.md "Cleanup" both limit deletion to "files placement history **proves LzyFlow placed under a matching policy**." The durable state (schema.dbml: `files.origin = 'placed'`, `origin_destination_key`; `file_operations` columns) can prove *who placed* a file but records **no cleanup-policy or configuration identity at placement time** — policies live in mutable TOML (ADR-0007 Decision 3). No query over Revision 9 can distinguish a file placed under `cleanup = never` from one under `on_startup`. The invariant is stated but not representable.

5. **The "same-named new file receives fresh identity" promise is undetectable in the designed mechanism, and the milestone hours arithmetic doesn't reproduce.** *(Medium)*
   ADR-0007 Decision 2: "a same-named new file at the same path receives fresh identity." With polling-only detection (ADR-0006) and **no size/mtime columns on `files`** (only `last_seen_at`; staleness snapshots exist solely on `file_operations` at record time), a replacement that occurs within one poll interval (5 s) is indistinguishable from a modification of the old file — the sweep can only mint a `missing` row if it observes an absent poll. Separately, ADR-0001's amended derivation ("21–28 nominal hours/week at 70–80% efficiency across ~17.5 weeks") yields ≈257–392 productive hours; the claimed 290–340 requires unstated cross-pairing (21×0.8≈294, 28×0.7≈343) and does not follow from the stated formula.

## 4. Five strongest aspects

1. **ADR-0010 is an exemplary quarantined decision brief, and the quarantine holds everywhere.** Status "NEEDS DECISION — deferred"; worked scenarios (S1–S4); a comparison table; a composable Option C; mentor questions; and a deferral-cost analysis ("Deferral cost is therefore zero"). No other document silently decides it: technical-design §13 and configuration.md both point to the brief without choosing, and ADR-0013 explicitly re-verified the quarantine.

2. **The DBML↔ADR-0007↔ADR-0013 chain is exact.** All seven tables present; every one of ADR-0007's seven key decisions is traceable to specific columns/indexes (`completed_at`/`grace_eligible_at`, `missing` + partial index excluding it, `origin`/`origin_destination_key`, `resolved_by_user`, the active-plan partial unique index, `undo_of_operation_id`, `source_size`/`source_mtime_at_record`), and both ADR-0013 amendments (one-pending-plan-per-file unique index; conditional unreferenced-only purge resolving the `files.directory_id NOT NULL` impossibility) are in the DBML. The seven-table claim is true.

3. **Pre-registered evaluation discipline.** ADR-0005 freezes a declare→calibrate→freeze→evaluate-once→report-curves protocol with six numeric targets *before any model was run*, explicitly distinguishes policy thresholds from acceptance targets, and (via ADR-0013 point 6) declares every denominator — targets 1 and 6 are jointly satisfiable (e.g., auto 0.65 / review 0.30 → review rate 31.6% ≤ 40%). ADR-0004 grounds the corpus in cited gap research and adds the Enron sanity track precisely to answer "was the corpus designed to flatter the system?"

4. **Epistemic honesty is structural, not decorative.** README status note ("implementation targets, not a claim"); technical-design §1 ("it does not claim those features are implemented"); configuration.md:3; security.md:7 ("describes required behavior, not evidence that all safeguards are implemented"); development.md:173; ai-research.md:3 ("No benchmark results are claimed"); and above all ADR-0013 publishing a prior cold review that scored the set 81/100 with nineteen contradictions, then carrying amendment pointers in five ADR headers. No sentence was found claiming runtime capability the set elsewhere disclaims.

5. **The decision contract's core design is sound where it is specified.** Machine-verified: `folder_label` rejects `a/../../etc`, `..`, `/`, backslashes, and control characters; `none_fits` first-class existence (against §26's forced-choice warning) is structurally present; `policy_outcome` is a computed, non-emitted field; provenance is required and maps one-to-one onto the `classifications` columns; group membership is identity-only with executor-computed path snapshots (ADR-0013 errata 2 — the strongest of the errata fixes).

## 5. Every contradiction found

Format: **File A says X; File B says Y.**

1. **technical-design §9.1** ("persistence/state representation of completion time and grace eligibility is not finalized") vs **ADR-0007 Decision 1** (decided: two durable columns; "No timer state exists to recover").
2. **technical-design §10** (final para: "implementation must determine what completion/grace information needs durability") vs **ADR-0007 Decision 1** (already determined).
3. **development.md:217** ("Numeric performance targets and the final metric roster remain to be selected") vs **development.md:175** ("numeric targets are selected… ADR-0001 through ADR-0005") and **ADR-0005** — within-file contradiction.
4. **ai-research.md:33** ("scheduling are open… quiet period is a proposal, not an agreed timer") vs **ADR-0012** (15-minute quiet period, size/rate/depth/single-file knobs frozen as dev-v0) and **ai-research.md:161** ("Resolved… grouping limits and activity policy as the dev-v0 profile") — within-file contradiction.
5. **ADR-0009 Consequences (amended)** ("the only deliberately unresolved product question is the deferred classify item") vs **configuration.md "Open choices"** and **technical-design §3.3** (exclusions, rescans, adoption changes, other-watch temporary-folder equivalents, naming calibration all open).
6. **technical-design §11.4** ("no creation threshold or trained model is selected") vs **ADR-0012** (dev-v0 acceptance thresholds 0.75/0.80/0.05 "now owned by this profile") and **ADR-0003** (roster including trained b3_hybrid selected).
7. **technical-design §11.3** ("extractive versus generative naming are unresolved") vs **ADR-0012** ("Extractive only… no generative naming in V1").
8. **technical-design §27.4** ("The final thesis metric roster and numeric targets remain a scope decision") vs **ADR-0005**, which explicitly supersedes that very sentence — the sentence was never edited.
9. **technical-design §30** ("Exact acceptance targets and the final thesis test roster remain to be selected") vs **ADR-0005** target table and **technical-design §3.3**.
10. **technical-design §20 bullet list** (still lists "Final assessed thesis subset and numeric targets," "Grace configurability," "Exact noninteractive commands, output/error formats, bootstrap ownership" as open) vs the same section's preamble plus ADR-0001/0005/0009/0011 — the preamble says most are decided but leaves the contradictory bullets standing.
11. **README:42** ("Exact command flags and output formats remain implementation decisions") vs **ADR-0011** (`--config-file`, `--output text|json`, versioned JSON envelope, exit-code table all frozen).
12. **README:28** ("The exact grouping algorithm, action criteria, and limits remain open") vs **ADR-0012** (knobs and dev-v0 values frozen as a tunable profile) and **technical-design §11.2** (which correctly cites them).
13. **security.md "Models, names, and grouping"** ("exact criteria and numeric limits remain open") vs **ADR-0012**.
14. **security.md "Completion, grace, and temporary downloads"** ("Exact watcher cancellation, file identity, restart timing, and behavior when files move back out require implementation design") vs **ADR-0007** (file identity, restart timing via timestamp comparison, and move-back-out = fresh discovery all decided) and **ADR-0006** (no watcher exists to cancel).
15. **technical-design §14** ("Active directory paths must be unique, **preferably** through a partial SQLite unique index… purge **may** use ON DELETE SET NULL; this is finalized in the migration audit") vs **schema.dbml / ADR-0013 point 3** (both decided: partial index and conditional SET-NULL purge, written as raw SQL per ADR-0006).
16. **decision-contract.v1.md** ("place requires directory_id"; "an arbitrary absolute path… is unrepresentable"; "parent_directory_id is a known existing authorized directory identity") vs **decision-v1.schema.json** (machine-verified: `place` validates with `directory_id: null`; group actions validate with null `parent_directory_id` and null `folder_label`). Softer variant: the doc says `none_fits` "nulls all other intent fields" while the schema only constrains them to null *if present* — absence also validates.
17. **ADR-0013 point 5** (claims technical-design §10/§18, development.md, and ai-research.md "remain open" claims were reconciled) vs the on-disk state (contradictions 2, 3, 4 survive) — the reconciliation record itself overclaims.
18. **ADR-0001 (amended header)** ("290–340 productive hours… derives from 21–28 nominal hours/week at 70–80% efficiency across ~17.5 weeks") vs arithmetic (that formula yields ≈257–392 h; the endpoints require unstated cross-pairings). The *calendar dates* themselves are coherent: 2026-12-08 → 2027-04-10 is ~17.5 weeks, and every checkpoint precedes the 2027-05-22 submission.

### Cross-checks that passed (for balance)

- DBML contains **exactly** what ADR-0007 decides (all seven decisions plus both ADR-0013 amendments, enumerated in §4.2 above).
- `folder_label` schema pattern rejects separators, backslashes, control characters, and `.`/`..` — machine-verified.
- Every "decided in ADR-X" pointer in README/technical-design/configuration/security/ai-research resolves to an ADR that actually decides that thing (checked: ADR-0007, 0009, 0011, 0012 pointers in technical-design §3.3/§5/§17.1/§25; configuration.md's pointer block; security.md's ADR-0003 narrow hosted-Jev exception matching ADR-0003's condition 2).
- The 60-second grace is uniform everywhere (README:9; technical-design §3.1/§10/§18; configuration.md:36/46; security.md:31; ADR-0009 item 4), and ADR-0012 correctly distinguishes the 15-minute quiet period from it.
- Port 5274, `127.0.0.1` binding, and token location are uniform (technical-design §6/§7; configuration.md; security.md; README layout).
- CI pipeline description matches `.github/workflows/ci.yml` step-for-step.
- ADR-0013's amendment pointers are present in ADR-0001, ADR-0005, ADR-0007, ADR-0008, and ADR-0011 headers as claimed.

## 6. Final score

| Dimension | Weight | Score | Weighted |
|---|---|---|---|
| Coverage | 15% | 88 | 13.20 |
| Internal consistency | 15% | 64 | 9.60 |
| Decision quality & traceability | 20% | 84 | 16.80 |
| Technical soundness | 20% | 72 | 14.40 |
| Epistemic honesty | 15% | 83 | 12.45 |
| Evaluation & reproducibility | 10% | 85 | 8.50 |
| Organization & readability | 5% | 79 | 3.95 |

## **Weighted final score: 79 / 100**

This sits at the floor of the 75–84 band. The set does not yet satisfy that band's "minor flaws only" criterion: the residual contradictions (items 1–15 above) and the machine-verified schema enforcement gap are factual, not judgment calls. The two lowest dimensions — consistency (64) and soundness (72) — are what hold it out of the 85+ range the ADR corpus, honesty discipline, and evaluation protocol would otherwise justify.

**The single change that would raise it the most:** finish what ADR-0013 point 5 claims to have done — a systematic, per-file sweep of every "remain open / remain to be selected / not finalized / is a proposal" sentence in README (lines 28, 42), technical-design (§9.1, §10, §11.3, §11.4, §14, §20 bullets, §27.4, §30), development.md:217, ai-research.md:33, and security.md ("Models, names, and grouping"; "Completion, grace…"), each replaced with the ADR pointer that decides it (or genuinely re-marked open with a decision brief like ADR-0010). That one pass eliminates roughly twelve of the eighteen contradictions, makes ADR-0013's own record true, and moves internal consistency from 64 toward the high 70s (+2 to +3 weighted points).

**Runner-up (+2):** tighten the schema's `then` branches (`directory_id`, `parent_directory_id`, `folder_label` to non-null for their respective actions) so the contract's "unrepresentable" claim becomes factually accurate.
