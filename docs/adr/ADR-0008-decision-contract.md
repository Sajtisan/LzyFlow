# ADR-0008: Decision contract v1

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0013](ADR-0013-post-review-reconciliation.md):** contract v1 corrected in place before any consumer existed (text field added; plan members identity-only; null semantics, kind/action ties, and provenance requiredness aligned).
**Amended 2026-12-08 by [ADR-0016](ADR-0016-contract-durability-closure.md):** the persisted text-metadata columns are named `classifications.evidence_text_chars` / `evidence_text_sha256` (naming per the durable-mapping closure); no text is ever stored.

## Context

Technical-design §25 requires all decision implementations to share
normalized evidence, action semantics, and provenance "so results can be
compared and safely executed," while leaving exact DTOs open. ADR-0003 fixed
the split-runtime layout (Python harness, .NET daemon) and stated that the
versioned decision contract — not code — crosses the boundary. Five decision
variants (b0–b4), the policy executor, and the replay runner must all speak
one shape or the thesis comparison is invalid.

## Decision

Freeze **Decision Contract v1**, delivered as the normative document
[contracts/decision-contract.v1.md](../contracts/decision-contract.v1.md) and
the machine-validatable schema
[contracts/schemas/decision-v1.schema.json](../contracts/schemas/decision-v1.schema.json).
All consumers validate against the schema and pin `contract_version: "1"`.

Locked properties:

1. **Intent, never paths.** Destinations are database identities
   (`directory_id`) or a known authorized parent identity plus one validated
   single-segment `folder_label`. An arbitrary absolute path from model output
   is unrepresentable in the schema, not merely rejected.
2. **`none_fits` is first-class.** Every decision maker must be able to say no
   candidate fits; forced choice manufactures false confidence (§26). It maps
   to the review pathway, not an error.
3. **Text evidence is bounded and never persisted.** Normalized UTF-8,
   truncated to **4,000 characters**; durable state and logs carry only
   `text_chars` + `text_sha256`.
4. **`policy_outcome` is computed by the policy layer** under the frozen
   policy profile (ADR-0005 protocol); decision makers never set it. The same
   evidence + intent under different policy profiles stays comparable.
5. **Provenance is required** and maps one-to-one onto the Revision 9
   classifications columns (ADR-0007); group intents map onto `group_plans` /
   `group_plan_members` with fixed membership.
6. **Candidates are scope-filtered by the caller** before reaching any
   decision maker: active, authorized, in-scope directories only; unmanaged
   files and `to-be-deleted` contents never appear.

## Consequences

- Contract-first development: the schema lands in the repository before any
  decision implementation; harness and daemon each own a validator wired into
  their test suites.
- The 4,000-character bound is a frozen v1 normalization constant; changing it
  changes `input_fingerprint` semantics and requires a contract version bump
  plus re-fingerprinting of any cached results.
- b4_jev integration means serializing this envelope into Jev's
   state/Choice/Noul/Score primitives and carrying the pinned model ID in
   provenance, per ADR-0003.
- The Python harness never needs .NET types and the daemon never needs Python
   types; both need the JSON Schema — which is the point.
