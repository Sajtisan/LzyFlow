# LzyFlow documentation audit

**Audit date:** 2026-12-08  
**Auditor role:** independent senior software architect and documentation auditor  
**Scored artifact:** documentation only, as a specification, decision-record set, and research plan  
**Final score:** **71/100**

## 1. Verdict

**71/100.** LzyFlow has a well-scoped thesis plan, unusually explicit safety requirements, and credible distinctions between product requirements, assessed deliverables, and implementation status. However, its documentation is not yet a reliable implementation specification: the frozen contract cannot express several promised decisions, required provenance lacks its claimed database representation, and recovery and identity guarantees exceed their supporting mechanisms. Most exact defects identified in the stored previous audit have been repaired, but contradictory decision-status statements remain—and the reconciliation records overstate their completeness. This belongs in the **60–74 band: solid coverage with several real contradictions and technically unsound claims**, not “minor flaws only.”

### Scope and method

Reviewed:

- `README.md`
- `docs/technical-design.md`
- `docs/configuration.md`
- `docs/security.md`
- `docs/development.md`
- `docs/ai-research.md`
- `docs/database/schema.dbml`
- `docs/contracts/decision-contract.v1.md`
- `docs/contracts/schemas/decision-v1.schema.json`
- `docs/adr/README.md` and every indexed ADR, ADR-0001 through ADR-0015
- After the independent pass: every file then present in `docs/audits/`, consisting of `2026-12-08-documentation-audit.md`

I read the permitted documentation and all 15 indexed ADRs, recorded independent findings and provisional dimension scores, and only then opened `docs/audits/`. I tested the JSON Schema using **Ajv 8, draft 2020-12**, checked relative documentation links, reproduced the relevant foreign-key behavior with an isolated SQLite example, and checked milestone arithmetic. No implementation or tests were inspected. External research claims were not independently verified and did not improve or reduce the score.

The score does **not** penalize unimplemented features or an honestly deferred choice merely for being deferred.

## 2. Dimension scores

| Dimension | Weight | Score | Evidence and concrete limitation |
|---|---:|---:|---|
| Coverage of stated scope | 15 | **85** | Product behavior and architecture are covered in `technical-design.md` §§3–15; evaluation in ADR-0004/0005. However, API setup/group contracts remain unspecified (§19), and token lifecycle is absent beyond location, permissions, and bearer authentication (`security.md`, “Runtime and API”). |
| Internal consistency | 15 | **52** | `configuration.md`, “Validation and hot reload,” still calls bootstrap ownership an implementation decision despite ADR-0009 Decision 3. `technical-design.md` §27.1 leaves corpus choices unselected despite ADR-0004. Surviving previously documented stale-status/reconciliation failures receive double weight. |
| Decision quality and traceability | 20 | **78** | ADR-0001 supplies binding cuts; ADR-0015 presents genuine alternatives and consequences. Against that, ADR-0009/0011 discuss few alternatives, and `technical-design.md` §20 falsely attributes a complete TOML/DTO freeze to ADRs that do not provide one. |
| Technical soundness | 20 | **62** | The DBML supplies seven tables and useful partial uniqueness guards; the schema now enforces non-null destinations and safe labels. Nevertheless, group abstention is forbidden by the schema, and required provenance lacks its claimed durable mapping (`decision-contract.v1.md`, “Mapping to durable state”; DBML `classifications`). |
| Epistemic honesty | 15 | **74** | README’s status note and `security.md`’s introduction correctly disclaim implementation. ADR-0015 openly discloses unresolved design choices. However, its “Safety is not affected” claim and ADR-0014’s completed-sweep assertion are stronger than the evidence supports. |
| Evaluation and reproducibility rigor | 10 | **77** | ADR-0005 predeclares targets and development-only calibration; ADR-0004 specifies topic/course splits and an external sanity track. Sampling allocations, operational rubrics, precise decision units, and the hosted-reference failure protocol remain insufficiently specified for independent execution. |
| Organization and readability | 5 | **71** | README’s documentation links and the ADR index provide a useful entry path; §17.1 clearly identifies the authoritative DBML. But §20 contains **19 broken ADR links**, while §§1, 20, 23, 27, and 31 give conflicting decision-status signals. |

### ADR-by-ADR decision discipline

| ADR | Assessment |
|---|---|
| **0001** | Strong context, assessed/product separation, cost estimates, and binding cuts. The April TUI window needs an explicit exception to “code freeze,” not just to writing capacity. |
| **0002** | Clear primary/secondary questions and legitimate negative-result consequences. Alternatives are mainly inherited from the research-question catalogue. |
| **0003** | Useful roster and deployment/reference separation. Exact encoder selection remains open; external factual claims are unverified within this review. |
| **0004** | Credible constructed-corpus rationale and external sanity track. Construction and rating procedures remain a plan rather than an independently executable protocol. |
| **0005** | Strong preregistration discipline and measurable targets. Some units and denominators remain underdefined despite the claim of comprehensive declaration. |
| **0006** | Real alternatives, explicit technology selections, and acknowledged polling costs. Its online rename semantics contradict the main technical design. |
| **0007** | Concrete schema and identity decisions. Recovery, purge, and staleness mechanisms do not fully establish their associated guarantees. |
| **0008** | A valuable contract-first seam. Universal abstention and one-to-one provenance claims are not satisfied. |
| **0009** | Four understandable decisions with consequences. Alternatives are thin; its exclusivity claim about standing briefs is now stale. |
| **0010** | Clearly deferred, with worked scenarios and alternatives. Other documents do not explicitly select A or B. “Zero” deferral cost is more confident than its lifetime-provenance analysis warrants. |
| **0011** | Useful envelope and exit-code discipline. The grammar remains a skeleton, not the complete flag-level contract claimed by the main documents. |
| **0012** | Good separation of provisional policy from acceptance targets, with explicit calibration governance. Numeric thresholds still lack a fully operational scoring/utility specification. |
| **0013** | Traceable repairs and a candid amendment acknowledging incomplete reconciliation. Its purge repair is incomplete for retained terminal plans. |
| **0014** | The advertised null-enforcement repairs are real. Its broader “completed” stale sweep is not. |
| **0015** | Honest deferred status and useful alternatives. Its assurances that identity ambiguity cannot affect safety are technically false. |

## 3. Five most significant flaws

### 1. The frozen contract cannot represent all promised behavior — High

**Evidence:** ADR-0008, locked property 2; `decision-contract.v1.md`, “Intent semantics”; JSON Schema, top-level `allOf` and `$defs.intent`.

The prose requires **every decision maker** to support `none_fits`. But `kind = group_action` permits only:

```text
create_group | subdivide | regroup
```

Ajv rejects an otherwise valid group envelope containing `none_fits`.

Additionally:

- All three group actions require `target = new_folder`; there is no group-action representation for regrouping into an existing folder, despite the reuse behavior in `technical-design.md` §§9.3 and 11.2.
- A `place` intent **without `target` validates**, although the normative semantics describe placement to a specified target.
- Different or duplicate intent membership validates despite fixed membership in `context.group`. Cross-field equality needs semantic validation, but the contract does not state the necessary equality checks.

This is not a request for more implementation: it is a mismatch in the frozen interface itself.

### 2. Required provenance does not have its claimed durable representation — High

**Evidence:** ADR-0008, locked properties 3 and 5; `decision-contract.v1.md`, “Provenance” and “Mapping to durable state”; DBML `classifications`.

The documents claim provenance maps **one-to-one** onto classification columns. It does not:

- Required `policy_profile` has no column.
- Required `raw_scores` is an object; the database offers scalar `raw_score` and `runner_up_raw_score`, without a specified reduction or serialization.
- The promised retained text length and `text_sha256` have no corresponding classification fields.

Furthermore, the schema accepts arbitrary objects in `raw_scores` and unlimited strings in `reason_codes`. This does not enforce the normative description of bounded score objects and bounded reason codes.

The result is a reproducibility and privacy boundary whose guarantees depend on undocumented additional behavior.

### 3. Fixed approval and interrupted-operation recovery are not fully specified by the schema — High

**Evidence:** `security.md`, “Review and optional restructuring” and “Failure, recovery, and undo”; `technical-design.md` §§9.4 and 15; DBML `classifications`, `file_operations`, and `group_plans`.

Approval must revalidate the **file version associated with the stored decision**. Yet:

- Size/mtime snapshots exist only on operation rows, are nullable, and are described as recorded at operation time.
- There is no specified decision-time version snapshot or operation-to-classification link.
- Operations have only `completed` and `failed` statuses; there is no defined prepared/in-progress journal state for the crash window before an outcome is known.
- Group plans do not retain the identity of the directory actually created, complicating reconciliation after creation but before the first successful move.

These gaps do not prove recovery is impossible. They mean the claimed frozen durability design does not yet define how to achieve it.

### 4. Replacement ambiguity is incorrectly described as safety-neutral — High

**Evidence:** ADR-0015 Part 2, “The question” and S3; ADR-0014, “Deliberately not decided here,” item 2; ADR-0007 Decision 7; DBML `file_operations`.

ADR-0015 says execution revalidation catches **any content change** and that “Safety is not affected.”

The mechanism compares size and mtime. A replacement can preserve both. No inode or content-hash check is selected.

There is also a provenance consequence: if a replacement inherits the old row’s `origin = placed`, later management or cleanup can attribute the replacement to an earlier LzyFlow placement. That is not merely cosmetic history.

The identity choice may remain deferred. The **unqualified safety guarantee cannot**.

### 5. Reconciliation has not produced a single authoritative decision state — High

**Evidence:** ADR-0014 Decision 2 and Consequences; `technical-design.md` §§1, 15, 20, 23.2, 25.2, 27.1, and 28; `configuration.md`, “Validation and hot reload”; `security.md`, “Canonical path validation and nesting.”

Examples still on disk:

- Bootstrap ownership is “an implementation decision,” although ADR-0009 chooses `flock`.
- Multi-level parent creation is “unresolved,” although ADR-0009 rejects it.
- Corpus size and language distribution are “not selected,” although ADR-0004 selects them.
- Group-plan persistence is open in §15 but frozen in §20.
- §20 claims final TOML/DTO contracts are frozen, while the configuration representation remains explicitly illustrative and REST DTOs remain open.

These are factual inconsistencies in the decision record, not editorial preferences.

## 4. Five strongest aspects

1. **The thesis/product distinction is explicit and useful.** README’s status note, ADR-0001’s “Shipped and assessed”/“Cut” lists, and `technical-design.md` §23.2 distinguish roadmap requirements from assessed work. The binding January–March cuts are particularly valuable.

2. **The safety requirements are concrete rather than aspirational.** `security.md`, “No implicit overwrite” and “Failure, recovery, and undo,” specifies collision behavior and all four source/destination recovery observations. `technical-design.md` §28 provides testable invariants.

3. **Policy calibration and acceptance targets are separated.** ADR-0005 fixes targets before evaluation and permits negative results; ADR-0012 identifies provisional knobs and requires development-only tuning before freezing.

4. **The most important prior schema repairs are genuine.** JSON Schema `$defs.intent` now rejects null placement destinations and null group parents/labels, requires explicit null fields for `none_fits`, and rejects separators, traversal labels, and control characters. Its text bound also rejects 4,001-character input. These were mechanically checked.

5. **Deferred choices are prominently disclosed.** ADR-0010 and ADR-0015 clearly label themselves non-decisions, provide alternatives, and show consequences. `technical-design.md` §13 and `security.md`, “Cleanup,” explicitly point to the cleanup-provenance deferral instead of pretending it is solved.

## 5. Contradictions found

The following lists the actual contradictory claims, separately from omissions and underspecified mechanisms.

| # | Claim A | Conflicting claim B |
|---|---|---|
| **C1** | `technical-design.md` §1 says AI architecture, detailed grouping criteria/limits, and final thesis deliverables remain open. | ADR-0001–0005 and ADR-0012 select the assessed deliverable, architecture direction, and provisional limits; §3.3 says so. |
| **C2** | `technical-design.md` §2 principle 5 says TOML defines thresholds. | ADR-0012 Consequences and `configuration.md`, “Classification”/validation, make acceptance thresholds internal and reject user-facing threshold keys. |
| **C3** | `configuration.md`, “Validation and hot reload,” says bootstrap ownership remains an implementation decision. | ADR-0009 Decision 3 selects an advisory `flock`. |
| **C4** | `security.md`, “Canonical path validation and nesting,” says multi-level missing-parent creation is unresolved. | ADR-0009 Decision 2 and `technical-design.md` §11.3 select single-level creation only. |
| **C5** | `technical-design.md` §14 says an observed known-directory rename updates its existing identity’s path. | ADR-0006 selects delete-plus-new identity for online directory/file renames. |
| **C6** | `technical-design.md` §15 says exact group-plan persistence is open. | §20 says lifecycle/plan persistence is frozen; ADR-0007 supplies the authoritative plan tables. |
| **C7** | `development.md`, “Behavior verification to add,” says exact grace recovery and group-plan persistence need design work. | ADR-0007 Decisions 1 and 5–7, and `technical-design.md` §§9.1/20, present those representations as decided. |
| **C8** | `technical-design.md` §25.2 says final adaptive action/plan schemas are not frozen. | §25’s opening freezes exact DTOs as Contract v1; §20 freezes plan persistence. Optional rename/merge remains legitimately outside that freeze, but the sentence also covers baseline adaptive actions. |
| **C9** | `technical-design.md` §28 says precise group-plan and grace-recovery schemas must still be designed. | §§9.1/17.1/20 and ADR-0007 present them as selected. |
| **C10** | `technical-design.md` §23.2 says no frozen encoder or fixed 300–500-item dataset is imposed. | ADR-0003 selects frozen-encoder variants; ADR-0004 selects 300–500 documents. |
| **C11** | `technical-design.md` §27.1 says dataset size and language distribution are not selected. | ADR-0004 selects 300–500 documents and mixed EN/HU. Exact proportions remain open, but size and language selection do not. |
| **C12** | `technical-design.md` §20 says final TOML/DTO contracts are frozen in ADR-0009/0008. | `configuration.md`, “Proposed configuration representation,” retains illustrative syntax; §19 leaves REST DTOs open. Neither cited ADR freezes those complete surfaces. |
| **C13** | `technical-design.md` §5 says flag-level grammar is decided in ADR-0011; README says command flags are frozen. | ADR-0011 supplies a grammar skeleton, including `watch | category | rule (list/add/remove/…)`, not complete flag-level grammar. |
| **C14** | ADR-0009 Consequences says ADR-0010 is the only open question carrying a standing decision brief. | The indexed ADR-0015 is another standing deferred decision brief. |
| **C15** | ADR-0014 Decision 2 says the stale-sentence sweep is completed. | C1–C12 remain on disk, including settled questions still called open. |
| **C16** | ADR-0014 Consequences says the three decision-status sections are mutually consistent. | `technical-design.md` §31.3 still instructs the reader to select assessed scope and targets, immediately before saying those selections are recorded; §20 also overclaims the freeze described in C12. |
| **C17** | ADR-0008 property 2 and the contract’s “Intent semantics” require every decision maker to support `none_fits`. | JSON Schema top-level `allOf` forbids it for `group_action`. |
| **C18** | The contract and ADR-0008 claim one-to-one durable provenance mapping. | DBML `classifications` lacks `policy_profile` and an equivalent representation of the required score object. |
| **C19** | ADR-0008 property 3 and contract normalization say text length/hash are retained. | The authoritative DBML provides no corresponding text-length/hash fields. |
| **C20** | Contract “Provenance” describes bounded score objects and reason codes. | JSON Schema `$defs.provenance` accepts unrestricted objects and unbounded reason strings. |
| **C21** | `technical-design.md` §§9.3/11.2 permit adaptive reuse of existing folders. | Contract group actions uniformly require a new-folder target; no existing-folder group action exists. |
| **C22** | ADR-0013 Decision 3 and the DBML purge comment allow purge when no files or **active** plan references remain. | `group_plans.parent_directory_id` is non-null and retains its FK for completed/failed plans too; no terminal-plan deletion or alternative FK action is specified. |
| **C23** | ADR-0014/0015 say replacement ambiguity cannot affect safety and any changed content invalidates pending work. | ADR-0007/DBML specify size/mtime comparisons, which cannot detect content changes preserving those attributes. |
| **C24** | ADR-0001’s calendar declares April 10 “Code freeze.” | The same ADR schedules TUI implementation April 12–30. Writing overlap is acknowledged, but the code-freeze exception is not explicitly stated. |

### Additional technical checks and limitations

These are **gaps or unsupported guarantees**, not additional literal contradictions:

- **Purge:** An isolated SQLite reproduction retaining a completed plan produced `FOREIGN KEY constraint failed`. This verifies the declared relationship’s consequence, not repository migrations.
- **Initial placement:** DBML uses `origin = discovered` before placement, but schema `context.scope.management_scope` admits only `placed` or `adopted`. Its meaning for first-time ingestion is undefined.
- **Fixed membership:** Ajv accepts mismatched group parents and duplicate/different intent members. Semantic equality checks must be specified outside standard JSON Schema.
- **Clock behavior:** ADR-0007 Decision 1 discusses backward NTP adjustments but does not address forward jumps allowing premature timestamp-based grace expiry.
- **Recovery guards:** The pending-member unique index works as declared, but release/terminalization of pending members after plan invalidation or failure is unspecified (`schema.dbml`, plan/member enums and indexes).
- **Fingerprint reproducibility:** “Sorted keys, no insignificant whitespace” is not a complete cross-runtime canonical JSON specification (`decision-contract.v1.md`, “Normalization”).
- **Evaluation units:** ADR-0013 defines coverage/review formulas, but not how repeated waiting decisions, multi-file actions, and replay opportunities form the counted eligible unit. ADR-0005’s churn target likewise needs an operational counting rule.
- **Rater threshold:** ADR-0004 permits author plus 2–3 peers—three or four raters—while ADR-0005 uses “≥ 2/3 raters.” The four-rater interpretation is not specified.
- **Navigation:** All 19 ADR links in `technical-design.md` §20’s bullet list omit the `adr/` directory and fail to resolve.

**Checks that passed:** seven tables and the seven ADR-0007 structural selections are present; the pending-member uniqueness guard is present; explicit-null `none_fits` works for file placement; null destination/parent rejection works; label traversal rejection works; the text limit works; arbitrary extra intent-path properties are rejected; grace remains uniformly 60 seconds; the 15-minute quiet period remains distinct; localhost address, port, and token location agree; hosted Jev’s public-corpus-only/non-deployable restriction agrees across ADR-0003 and security documentation.

**Calendar arithmetic:** December 8 to April 10 is approximately **17.57 weeks**. The clarified cross-pairing gives about **295 and 344 productive hours**, consistent with the rounded 290–340 estimate. I do **not** retain the prior audit’s arithmetic criticism.

## 6. Prior-audit resolution check

**Source:** `docs/audits/2026-12-08-documentation-audit.md`, the only file in that directory at the time of review.

“Independent” means I found the current issue before opening that audit. For repaired findings, I verified the repair afterward; I did not independently rediscover a defect that no longer exists.

### Numbered contradictions from the prior audit

| Prior finding | Current status | Current evidence | Independent? |
|---|---|---|---|
| **1. §9.1 grace persistence called unfinished** | **Resolved** | `technical-design.md` §9.1 now names `completed_at`, `grace_eligible_at`, timestamp recovery, and ADR-0007. | No surviving exact defect |
| **2. §10 grace durability left undecided** | **Resolved** | §10’s final paragraph explicitly says the durable representation is decided in ADR-0007. | No surviving exact defect |
| **3. Development targets “remain to be selected”** | **Resolved** | `development.md`, final paragraph, now points to ADR-0005 and declared denominators. | No surviving exact defect |
| **4. AI quiet period/scheduling called open** | **Resolved** | `ai-research.md`, “Agreed static and dynamic behavior,” names `dev-v0` and its 15-minute trigger. | No surviving exact defect |
| **5. ADR-0009 says classify is the only unresolved question** | **Partially resolved** | Consequences now says only question with a standing brief, rather than only unresolved question. That narrower assertion is also stale because ADR-0015 exists. | **Yes**, narrowed exclusivity failure |
| **6. §11.4 says no threshold/trained model selected** | **Resolved** | §11.4 identifies `dev-v0` thresholds and selected `b3_hybrid`. | No surviving exact defect |
| **7. §11.3 leaves extractive/generative naming unresolved** | **Resolved** | §11.3 now says extractive-only, ≤48 characters, no generative assistance in V1. | No surviving exact defect |
| **8. §27.4 leaves metric roster/targets open** | **Resolved** | §27.4 now explicitly points to ADR-0005/0013. | No surviving exact defect |
| **9. §30 leaves acceptance targets/test roster unselected** | **Resolved** | §30 now identifies predeclared targets and selected experiment set. | No surviving exact defect |
| **10. §20 retains decided subjects as open bullets** | **Partially resolved** | The old bullets now identify decisions. However, the TOML/DTO bullet overclaims a freeze, other sections still call persistence open, and all 19 bullet-list ADR links are broken. | **Yes**, inconsistent decision-status family |
| **11. README leaves CLI flags/output open** | **Resolved** | README, “Initial setup and integration,” now points to ADR-0011 as frozen. The completeness of that freeze is a separate current defect, C13. | No surviving exact defect |
| **12. README leaves grouping limits open** | **Resolved** | README, “Static and dynamic modes,” now names the tunable `dev-v0` profile. | No surviving exact defect |
| **13. Security leaves criteria/numeric limits open** | **Resolved** | `security.md`, “Models, names, and grouping,” points to ADR-0012. | No surviving exact defect |
| **14. Security leaves watcher cancellation/identity/restart/return open** | **Resolved** | “Completion, grace, and temporary downloads” now states polling-only behavior, path-relative identity, timestamp comparison, and fresh discovery on return. | No surviving exact defect |
| **15. §14 treats uniqueness/purge mechanisms as optional** | **Resolved** | §14 now specifies the partial index and conditional purge. Terminal-plan purge remains a separate technical defect, C22. | **Yes**, separate purge defect |
| **16. Null IDs/labels and omitted none-fit fields validate** | **Resolved** | Ajv now rejects null placement destinations, null group parents/labels, and omitted none-fit null fields. | No surviving exact defect |
| **17. ADR-0013 overclaims its completed reconciliation** | **Partially resolved** | ADR-0013’s amendment explicitly acknowledges its overclaim. ADR-0014 then claims completion, but current stale statements remain—C1–C12. | **Yes**, surviving reconciliation failure |
| **18. Productive-hour formula requires unstated cross-pairing** | **Resolved** | ADR-0001’s amended header explicitly states the cross-pairing; the approximate calendar and totals reproduce. | Independently checked; passes |

### Other findings outside the prior audit’s numbered contradiction list

| Prior finding | Current status | Current evidence | Independent? |
|---|---|---|---|
| **Top flaw 4: cleanup-policy provenance is absent** | **Partially resolved** | `technical-design.md` §13 and `security.md`, “Cleanup,” now disclose the missing representation and link ADR-0015 Part 1. The representation remains absent, deliberately deferred. **No penalty merely for deferral.** | **Yes** |
| **Top flaw 5: same-name replacement cannot always receive fresh identity** | **Partially resolved** | ADR-0007’s header qualifies the promise and points to ADR-0015 Part 2. The limitation is disclosed, but the accompanying safety-neutrality guarantee remains unsound. | **Yes** |
| **Token lifecycle detail missing** | **Unresolved** | `security.md`, “Runtime and API,” specifies location/permissions/authentication but not creation, rotation, revocation, or recovery. ADR-0013 Consequences acknowledges the gap. | **Yes** |
| **Hosted Jev failure protocol unwritten** | **Unresolved** | ADR-0003 specifies permission, pinning, and reporting separation, not timeout/retry/outage handling or failed-run accounting. ADR-0013/0014 acknowledge it as future work. | No |
| **Labeling rubrics unwritten** | **Unresolved** | ADR-0004 Consequences still schedules rubric drafting/piloting for January; no executable rubric appears in the reviewed set. Honestly pending. | **Yes** |
| **Thin alternatives in ADR-0009/0011** | **Unresolved** | Both records state choices and consequences but contain little comparison with rejected approaches. | **Yes** |
| **Overlapping decision-status sections impede authority discovery** | **Unresolved** | `technical-design.md` §§3.3, 20, and 31 remain duplicated; §§1/23/27 add conflicting status statements. ADR-0014 calls consolidation optional but incorrectly claims consistency. | **Yes** |

The earlier **81-point review mentioned in ADR-0013** is not a separate on-disk audit file. Its complete findings cannot be reconstructed from that summary; I have not invented resolution rows for them.

The stored audit’s positive claim that provenance maps one-to-one was also rechecked and does **not** hold on the current set; see C18–C19. Its positive seven-table and label-validation checks do hold.

**Scoring treatment:** repaired exact sentences incur no surviving-flaw multiplier. The remaining stale-status and reconciliation failure families are counted twice in internal consistency. Explicitly deferred cleanup and identity decisions are not treated as contradictions simply because they remain undecided.

## 7. Final score and highest-value change

```text
0.15(85) + 0.15(52) + 0.20(78) + 0.20(62)
+ 0.15(74) + 0.10(77) + 0.05(71) = 70.9
```

### Final score: 71/100

**Single highest-value change:** perform an end-to-end **contract-to-durability closure review**: demonstrate that initial placement, abstention, existing-folder regrouping, fixed approval, and interrupted execution each have a representable envelope, retained provenance, version evidence, and recovery transition. Then align the authoritative documents with those demonstrated guarantees.

That would address the largest technical weaknesses and make the next reconciliation claim verifiable rather than declarative.
