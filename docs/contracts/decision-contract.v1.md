# LzyFlow Decision Contract — v1

**Status:** Frozen (2026-12-08, [ADR-0008](../adr/ADR-0008-decision-contract.md))
**Consumers:** Python experiment harness (b0–b4), the .NET daemon's policy
executor, and the Docker replay runner. All three validate against the JSON
Schema in [schemas/decision-v1.schema.json](schemas/decision-v1.schema.json).
**Versioning:** `contract_version: "1"`. Additive changes extend the schema
without breaking validation; incompatible changes require a new `vN` file and
a superseding ADR. All consumers pin the version they validate against.

The contract is the single seam between decision makers and execution. Its two
guarantees:

1. **Comparability** — every variant (rules, similarity, learned scorer, hosted
   Jev) consumes the same normalized context and emits the same intent shape,
   with provenance that makes runs reproducible.
2. **Safety by construction** — models emit *semantic intent*, never
   executable paths. Destinations are database identities or a known parent
   identity plus one validated label; an arbitrary absolute path from a model
   is unrepresentable in this schema, not merely rejected.

## Normalization (v1)

- **Text evidence**: UTF-8 with U+FFFD replacement for invalid sequences;
  whitespace-normalized; truncated to **4,000 characters**, carried in the
  envelope as `context.file.text` — an empty string when extraction failed
  or is unsupported, contributing uncertainty rather than crashing.
  Consumers persist only `text_sha256` and the length; the text itself is
  never stored or logged (technical-design §29).
- **Filename**: passed through unmodified (UTF-8 bytes as observed); semantic
  encoders handle case and diacritics themselves.
- **Input fingerprint**: `sha256:` + SHA-256 over the canonical JSON
  serialization (RFC 8785 / JCS: sorted keys, UTF-8, minimal escaping, no
  insignificant whitespace) of the complete `context` object, text
  included. Implementations on both runtimes use an RFC 8785-compatible
  serializer; this is the drift-detection and reproducibility key.
- **Candidates**: only active, authorized, in-scope directories are eligible
  context (technical-design §14/§25.1). Unmanaged files and `to-be-deleted`
  subtree contents never appear, however physically nearby.

## Envelope

```jsonc
{
  "contract_version": "1",
  "kind": "file_placement | group_action",
  "context":  { /* file evidence, scope, candidates, and for group_action
                   the fixed group context */ },
  "intent":   { /* what to do, by identity */ },
  "provenance": { /* who decided, from what evidence, with what scores */ },
  "policy_outcome": "auto_execute | review | wait | reject"
}
```

## Intent semantics

`action` is one of:

- `place` — move the file to `target` (`category_root` or `existing_folder`,
  required, identified by non-null `directory_id`). No label, no parent.
- `create_group` / `subdivide` — group actions that create a new folder.
  `target` is `new_folder`; `parent_directory_id` is a *known existing
  authorized directory identity*; `folder_label` is a single validated path
  segment; `plan_members` is the fixed membership **by file identity**.
- `regroup` — a group move into either a new subgroup (`target =
  new_folder`, parent + label as above) or an **existing folder**
  (`target = existing_folder`, identified by non-null `directory_id`) — the
  reuse behavior of technical-design §11.2. Either way, `plan_members` is
  the fixed membership by file identity; path snapshots are computed by the
  executor from durable state at execution time — decision makers never
  emit paths. Membership is frozen at decision time; late joins are invalid.
- Cross-field rule: for group actions, `intent.plan_members` must equal
  `context.group.member_file_ids`, and the intent's parent/directory
  identity must be consistent with the group context. JSON Schema cannot
  express this equality; the **caller validates it before the decision
  reaches the executor**, and the executor revalidates identity at execution
  time (§8).
- `none_fits` — first-class way out. No candidate fits confidently; every
  other field is null. **A decision maker must always be able to say this** —
  forced choice among candidates manufactures false confidence
  (technical-design §26). It maps to the review pathway, not an error. For
  `group_action`, the group context remains present and describes the group
  that was evaluated.

`folder_label` constraints: non-empty, no `/`, no path separators, not `.` or
`..`, no control characters. Validation happens at contract validation time;
the schema pattern enforces the shape, the executor revalidates against the
live filesystem (§8).

## Provenance (required)

Required: `classifier_key` (discriminates `b0_root`…`b4_jev` and `user` for
review resolutions), `classifier_version`, `preprocessing_version`,
`input_fingerprint`, `raw_scores` (bounded score object: ≤ 16 properties,
values in the classifier's declared score space), `reason_codes` (≤ 8 codes
of ≤ 64 characters, no document text), and `policy_profile` (the frozen
profile identity per ADR-0005/ADR-0012).
Optional where meaningless: `runner_up`, `calibrated_confidence` (a bounded
score is not automatically a probability).

## Policy outcome is computed, never emitted

`policy_outcome` is assigned by the policy layer (technical-design §25.3)
from the intent plus provenance under the frozen policy profile — the same
evidence and intent under different profiles must produce comparable
outcomes. Decision makers never set it.

## Mapping to durable state (ADR-0007)

`intent.directory_id` → `classifications.suggested_directory_id`;
`parent_directory_id` → `suggested_parent_directory_id`; `folder_label` →
`suggested_folder_name`; group intents → `group_plans` + `group_plan_members`
(membership identities from `plan_members`; path snapshots are
executor-computed; the created directory's identity is retained on
`group_plans.created_directory_id`); `provenance` maps onto the Revision 9
classifications provenance columns (ADR-0016): `policy_profile` →
`classifications.policy_profile`, `raw_scores` → canonical JSON in
`classifications.raw_scores_json`, and the normalized text's length and hash
→ `classifications.evidence_text_chars` / `evidence_text_sha256` (the text
itself is never stored); the executed operation links back via
`file_operations.classification_id`; `none_fits` maps to
`classification_status = 'needs_review'` with null targets.

## b4_jev note

The hosted Jev reference consumes this same envelope: context serialized as
state, candidate folders (plus an explicit none-fit option) as Choice
options, relatedness as Noul, name acceptability as Score rubrics. Its
provenance carries `classifier_key: "b4_jev"` and the pinned model ID, per
ADR-0003.

## Errata (2026-12-08; [ADR-0013](../adr/ADR-0013-post-review-reconciliation.md), [ADR-0014](../adr/ADR-0014-second-audit-reconciliation.md), [ADR-0016](../adr/ADR-0016-contract-durability-closure.md))

Corrected in place rather than issuing a v2 because no consumer existed when
the flaws were found:

1. `context.file.text` now exists in the schema — the envelope carries the
   normalized text, making the fingerprint definition satisfiable.
2. `intent.plan_members` carries file identities only; path snapshots are
   executor-computed. The "arbitrary absolute paths are unrepresentable"
   guarantee is now structurally true, not merely re-checkable.
3. `place` requires `directory_id`; `kind` is tied to the action set and the
   presence of group context; `none_fits` nulls all other intent fields (the
   schema now permits the nulls this document always specified).
4. Provenance requiredness is aligned: `raw_scores` and `reason_codes` are
   required; `runner_up` and `calibrated_confidence` are optional where
   meaningless.
5. (ADR-0014, second audit) The `then` branches enforce non-nullness:
   `place` requires a non-null integer `directory_id`; group actions require
   a non-null `parent_directory_id` and a pattern-valid `folder_label`;
   `none_fits` requires the other fields **present as null**. The
   "unrepresentable" guarantee is now machine-verifiable, matching this
   document's claims exactly.
6. (ADR-0016, third audit) `none_fits` is permitted for both kinds,
   including `group_action`; `regroup` may target an existing folder
   (`directory_id`) as well as a new subgroup; `place` requires `target`;
   `raw_scores` and `reason_codes` are bounded (≤ 16 properties; ≤ 8 codes
   of ≤ 64 characters); `management_scope` gains `discovered` for
   initial-placement eligibility; the fingerprint's canonicalization is
   pinned to RFC 8785; and the durable provenance mapping is closed against
   the Revision 9 columns.
