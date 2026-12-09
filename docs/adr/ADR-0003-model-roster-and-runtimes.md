# ADR-0003: Model roster, hosted Jev disposition, and runtimes

**Status:** Accepted
**Date:** 2026-12-08
**Supersedes:** the open model selection in ai-research.md (candidate
catalogue remains as background)

## Context

ai-research.md lists ~17 candidate methods and names a Jev-style decision model
an "explicit primary candidate" while requiring that any local counterpart be
separately verified. Research performed 2026-12-08:

- TypeSafe AI has published **no technical paper** for Jev; the confidence
  formula and RLCD training method are undisclosed. An independent benchmark
  exists: Deußer, Ramamurthy, Sparrenberg & Sifa, *Evaluating and Benchmarking
  the System One Model Jev* (arXiv:2609.37647) — Jev is well calibrated,
  supports selective prediction, and **degrades on fine-grained rubric
  judgments and lower-resource languages** (the LzyFlow task profile).
- Open-weight Jev-style models exist (Kev 0.8B–27B, Intern-Decision, and
  others; benchmarked in arXiv:2610.03935), but the only competitive sizes are
  multi-billion-parameter models, incompatible with the low-resource
  constraint; the 0.8B tier scores ~50% overall.
- Jev itself is **hosted-only** (TypeSafe API / OpenRouter, `jev-1.14.0`,
  ~$0.042/Mtok). It is not verified as available through the author's OpenCode
  configuration; the experiment harness will call the TypeSafe/OpenRouter API
  directly with a pinned model ID (never the `jev-latest` alias).

The author chose to **evaluate Jev for this use case** rather than exclude it.

## Decision

**Roster.** Four product-candidate variants plus one evaluation-only reference:

| Key | Variant | Status |
| --- | --- | --- |
| `b0_root` | Deterministic category-root routing, no semantics | Product candidate (floor) |
| `b1_rules` | Rules + filename/extension heuristics for existing folders | Product candidate |
| `b2_semantic` | Frozen multilingual sentence encoder + similarity/prototypes + threshold policy | Product candidate |
| `b3_hybrid` | Same frozen encoder + trained compact scorer (logistic regression or small MLP) with calibrated acceptance | Product candidate |
| `b4_jev` | Hosted TypeSafe Jev, pinned `jev-1.14.0`, mapped onto the §25 decision contract (Choice over candidate destinations including a "none fit" option; Noul for relatedness; Score for name acceptability) | **Evaluation-only reference** — never deployable |

**Conditions on `b4_jev`:**

1. Only public/synthetic corpus content (ADR-0004) may be sent to the hosted
   API; never personal files.
2. security.md must be narrowly amended: hosted Jev is authorized for the
   public evaluation corpus only, explicitly marked non-deployable.
3. `b4_jev` is reported in its own table, excluded from local-resource
   metrics, and never competes for the product backend slot.
4. The pinned version ID is recorded in every result; the alias is forbidden.

**Shared machinery (not variants):** clustering for group proposals
(HDBSCAN/agglomerative), extractive naming (cTF-IDF-class representative
phrases), the shared decision contract, and one execution policy across all
variants.

**Encoder family:** a multilingual sentence encoder in the MiniLM class
(e.g. `paraphrase-multilingual-MiniLM-L12-v2` or a newer small multilingual
model), exported as int8-quantized ONNX (~30–45 MB). Exact model finalized
during corpus construction (ADR-0004).

**Runtimes.** No C++ anywhere in the project. The experiment harness is
**Python** (sentence-transformers, scikit-learn, HDBSCAN) and stays Python
permanently; the harness is never "migrated to .NET." What crosses runtimes is
the versioned decision contract (normalized evidence, action intent,
provenance), not code. The selected product model ships as ONNX and runs in
the .NET daemon via ONNX Runtime.

## Consequences

- If hosted Jev clearly beats local variants, the thesis gains a
  future-work section on local decision models; if the compact local `b3`
  matches it, that is a headline low-resource result. Both outcomes are
  reportable.
- The ONNX export path must be validated early (multilingual MiniLM → ONNX →
  OnnxRuntime numerics parity) rather than in April.
- security.md and ai-research.md require the amendment and status update
  described above (documentation debt).
