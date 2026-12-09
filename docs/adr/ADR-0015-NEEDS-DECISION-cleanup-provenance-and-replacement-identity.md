# ADR-0015 (NEEDS DECISION): Cleanup-policy provenance and same-name replacement identity

**Status:** **NEEDS DECISION — deferred.** Nothing in this document is a
decision. Both items were surfaced by the second audit
([docs/audits/2026-12-08-documentation-audit.md](../audits/2026-12-08-documentation-audit.md),
flaws 4 and 5) and recorded as open by
[ADR-0014](ADR-0014-second-audit-reconciliation.md). This brief exists so
both can be decided deliberately — ideally at the same mentor conversation as
[ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md)
(2026-12-10). When each part is decided, it gets its own accepted ADR or a
status flip here.

---

## Part 1 — What "placed under a matching cleanup policy" means, durably

### The question

Three documents promise the same thing:

> "Cleanup is limited to files placement history proves LzyFlow placed under
> a matching policy. Adoption alone is not deletion provenance."
> (technical-design §13, security.md "Cleanup", invariant 13)

Revision 9 can prove **who** placed a file (`files.origin = 'placed'`, the
`file_operations` row) but records **nothing about the cleanup policy in
effect at placement time** — policies live in mutable TOML
(ADR-0007 Decision 3). No query over the current schema can distinguish a
file placed under `cleanup = never` from one placed under `cleanup =
on_startup`. The promise is stated but not representable.

### Where the semantics get hard

The real decision is not the column — it is **when "matching" is evaluated**:

- **Placement-time semantics:** only files whose placement occurred under an
  active cleanup policy are ever deletable. A user who runs `never` for six
  months and then switches to `on_startup` keeps the old placements exempt
  forever. Conservative: fewer deletions, no surprises, but the user who
  switched probably *wanted* the old junk gone too.
- **Current-policy semantics:** the destination's *current* policy governs
  deletion; placement history only proves authorship. Simple, matches user
  intent at switch time, but a policy flip retroactively makes six months of
  old placements deletable at next startup — the surprise the "matching"
  wording was written to prevent.

### Candidate options

| | Mechanism | Policy-change semantics |
|---|---|---|
| **A** | `cleanup_policy_at_placement` snapshot column on `file_operations`, written when the move executes | Placement-time matching (conservative) |
| **B** | Snapshot a fingerprint of the applicable rule/config section at placement | Either; most precise provenance |
| **C** | Snapshot the rule identity that placed the file; cleanup queries the rule's *current* policy | Current-policy, one step removed |
| **D** | No schema change: cleanup deletes any `origin = 'placed'` file under the destination's current policy, documented loudly | Current-policy, promise amended honestly |

Tension to weigh for A/B/C: principle 5 says SQLite does not duplicate
configuration — but a *placement-time snapshot is history, not intent*, and
ADR-0007 already stores `origin_destination_key` strings for exactly this
kind of provenance. Option B is likely over-engineering while V1 has only two
policies (`never` / `on_startup`; `after_days` is deferred). Option D is not
free: it amends a stated safety promise rather than implementing it —
acceptable only if done explicitly, in the docs and the thesis.

### Worked scenarios

**S1 — `on_startup` from day one.** All options behave identically: restart
cleans only `origin = 'placed'` files. The choice is invisible.

**S2 — the switch.** Six months under `never`, then `on_startup`. Under A
(placement-time): old placements survive; only new placements are
deletable. Under D (current-policy): next startup deletes everything
LzyFlow ever placed there. This is the scenario that decides the question.

**S3 — adoption.** All options preserve invariant 13: adopted files are
never deletion provenance, regardless of policy.

### Questions for the mentor

1. Reading only the invariant — does "matching policy" mean the policy in
   effect *at placement*, or the destination's *current* policy at deletion
   time?
2. In S2, should six months of prior placements become deletable on the
   flip? Least surprise (no) or user intent (yes)?
3. Is a placement-time policy snapshot acceptable under principle 5, given
   `origin_destination_key` already exists for provenance?
4. With only `never`/`on_startup` in V1, is a config fingerprint (B)
   over-engineering?
5. If simplicity wins, is option D — amending the promise loudly rather than
   implementing it — an acceptable thesis stance?

### Decision criteria

- **A** if the mentor reads "matching" as placement-time and conservatism is
  preferred. Minimal schema delta (one column, additive migration).
- **D** if current-policy semantics are acceptable *and* the docs and thesis
  disclose the amendment prominently. Zero schema change.
- **B/C** only if rule/config-level provenance is judged the "right" record.

**Deferral cost: zero.** Cleanup defaults to `never` in every illustrative
example, nothing in the Jan-31 checkpoint touches deletion, and A would be an
additive migration.

---

## Part 2 — Same-name replacement within one poll interval

*(Corrected 2026-12-08 per audit 3, C23: the earlier "safety is not
affected" claim was overstated — see the bounded statement below and the
new option A′.)*

### The question

ADR-0007 Decision 2 promises: *"a same-named new file at the same path
receives fresh identity while the missing row keeps its history."* With
polling-only detection (ADR-0006, 5 s) and no size/mtime columns on `files`,
a file deleted and replaced by a *different* file of the same name **within
one poll interval** never shows an absent poll — so no `missing` row is
minted and the old row simply continues with new content.

**Safety is bounded, not absolute — corrected 2026-12-08 (audit 3, C23).**
Execution-time revalidation compares the current file against the
operation's recorded staleness snapshot
(`source_size`/`source_mtime_at_record`), so any replacement that changes
size or mtime invalidates pending actions before mutation — §8/§15 working
as designed. A replacement that preserves **both** size and mtime evades
this check; nothing short of content hashing detects it. Only the **row's
identity story** is wrong in the common case: the DB attributes the new
content to the old file's history.

### The asymmetry that decides this question

The obvious fix — add `observed_size`/`observed_mtime` to `files` and treat a
change as an identity break — has a flaw the audit did not spell out:
**it cannot distinguish "replaced" from "edited in place."** A user who
simply opens `report.pdf` in an editor and saves also changes size and mtime.
Under the fix, an ordinary edit would mint `missing` + fresh identity —
detaching the file's origin provenance, grouping membership, and undo
history from a file that never moved. An under-firing identity claim (rare,
cosmetic) would be traded for an over-firing identity break (common,
structural). Without a watcher (excluded by ADR-0006) or inode tracking
(excluded by ADR-0007), the two cases are fundamentally indistinguishable.

### Candidate options

| | Mechanism | Consequence |
|---|---|---|
| **A** | Accept and document: identity is best-effort at poll granularity; the promise gains a stated qualification; safety rests on size/mtime staleness revalidation with its stated bound | Zero schema change; the limitation and its bound are disclosed in the thesis |
| **A′** | Accept the identity limitation **and** strengthen revalidation: record a bounded content hash (e.g., first-N-KB SHA-256) in the operation's staleness snapshot and compare it at execution time | Closes the size/mtime-preserving replacement hole for pending actions, at extraction/hash cost per authorized action; identity remains best-effort |
| **B** | Identity-break signals on `files` (`observed_size`/`observed_mtime`, updated per sweep); change ⇒ `missing` + fresh row | Honest identity *for replacements*, but every in-place edit also breaks identity — provenance detach on ordinary use |
| **C** | Watcher/inode-based replacement detection | Excluded by ADR-0006 and ADR-0007; overturning either requires a new ADR |

### Worked scenarios

**S1 — rapid replace.** `report.pdf` downloaded; 2 s later the user deletes
it and downloads a *different* `report.pdf`. Under A: the row continues; the
next classification reads the new content; any pending action on the old
content is invalidated by staleness (this replacement changes size/mtime).
Under B: identity break; old row `missing`, new row fresh.

**S2 — ordinary edit.** The user opens `report.pdf`, edits it, saves. Under
A: nothing changes except content; pending actions correctly invalidate
(an in-place save changes mtime). Under B: the file's identity breaks — it
silently loses its placement provenance and grouping membership. B's worst
case is everyday behavior.

**S3 — safety.** All options: revalidation catches changes to size or mtime
regardless of row identity; a replacement preserving both attributes is
undetectable without content hashing — option A′ addresses that residual.

### Questions for the mentor

1. Given size/mtime revalidation already bounds the safety exposure, is
   row-level identity honesty within one poll interval worth new columns
   and sweep complexity?
2. Can any signal distinguish in-place edit from replace without a watcher
   or inode identity? (Argue: no.)
3. If B is chosen, is detaching provenance on ordinary edits acceptable?
4. Should the corpus include sub-5-second same-name replacement scenarios —
   or document them as out of scope for identity (testing safety only)?
5. Is option A's disclosure ("identity is best-effort at poll granularity")
   an acceptable thesis limitation, or a defect worth fixing despite the
   trade-off?
6. Is the residual size/mtime-preserving replacement case worth closing
   with a bounded content hash in the staleness snapshot (option A′), or
   is disclosing the bound sufficient for the thesis?

### Decision criteria

- **A** if the mentor agrees edit-vs-replace is indistinguishable and B's
   over-firing on everyday edits is worse than A's rare under-firing. A
   requires only a qualification amendment to ADR-0007 and a limitations
   paragraph in the thesis.
- **A′** if the mentor judges the size/mtime-preserving replacement residual
   worth closing: it combines A's disclosure with a bounded hash in the
   staleness snapshot, at extraction cost per authorized action.
- **B** only if identity integrity is judged to outweigh edit-provenance
   continuity **and** the sweep can bear the added state churn; the corpus
   would then include replacement-identity scenarios.
- **C** stays excluded unless the mentor overturns ADR-0006/ADR-0007 —
   which would require new ADRs.

**Deferral cost: near zero.** The sweep and schema build regardless; B is an
additive migration, A is an amendment. Neither blocks any checkpoint.

---

## After deciding

Each part resolves with its own short accepted ADR (or a status flip here),
and the relevant pointers — technical-design §13 and security.md "Cleanup"
for Part 1, ADR-0007 Decision 2 for Part 2 — are updated to the decided
semantics.
