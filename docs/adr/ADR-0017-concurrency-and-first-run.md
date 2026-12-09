# ADR-0017: Concurrency model and first-run ingestion

**Status:** Accepted
**Date:** 2026-12-09

## Context

Technical-design invariant 10 demands serialized ownership per file/action,
but no record ever chose the mechanism (the original backlog's item 17). The
author challenged the initial single-lane proposal with a real worst case
the "handful of files per hour" presumption ignores: a first-time user with
hundreds of unorganized files, and Docker evaluation runs over the full
corpus. That challenge exposed two things: a latency flaw in the naive
single-lane (the sweep stalls during a long classification backlog,
pausing stability detection for new arrivals), and a **spec gap** no audit
caught — security.md's "configuring a watch is not consent to adopt every
existing file" had no corresponding consent question, leaving pre-existing
watch files with no decided handling at all.

## Decision

1. **Observer/executor split.** The sweep is a cheap, idempotent stat-diff
   that runs on its 5-second schedule *unconditionally* — it never waits
   for anything. Extraction and inference are read-only work performed
   outside any lock. Decisions and mutations serialize through **one
   executor lane**. Invariant 10 therefore holds by construction for
   mutations; the DB partial-unique indexes remain the crash truth; and
   execution-time revalidation (§8) remains the race backstop. REST reads
   run concurrently via SQLite WAL; all writes go through the lane.

2. **Burst behavior (the author's worst case).** Stability detection is
   per-file *state* observed in parallel — hundreds of files all complete
   their checks together at ~75 s. The lane then drains FIFO at
   extraction-bound ~2 s/file: ~10 minutes for 300 files, first results
   within ~2 minutes. Extraction results are cached by identity
   (size/mtime/text hash), so re-organization passes never re-parse. The
   observer never blocks, so **new arrivals keep their normal detection
   cadence during a backlog** — the flaw the author's scenario exposed,
   closed by the split.

3. **Sanctioned escalation, not built in V1.** A bounded extraction pool
   (2–4 workers) is pre-approved if Docker measurements demand it:
   extraction is read-only and embarrassingly parallel, and it touches no
   invariant, no schema, no contract. The DB guards were designed for
   multi-writer truth, which is what makes this escalation cheap later.

4. **First-run consent (closing the spec gap).** Setup asks, per watch,
   whether to organize files already present at configuration time,
   **with the observed count displayed**. Watches gain
   `include_existing_files` in TOML, mirroring the destination pattern.
   Backfill semantics: pre-existing watch files flow through the normal
   pipeline — stability completes immediately for unchanged files, grace
   applies, the lane drains FIFO with cached extraction. Never silent;
   the consent principle in security.md finally has its question.

5. **Evaluation coverage.** The corpus scenario list gains the first-run
   backfill case: a watch configured over a large pre-existing collection,
   drained through the normal pipeline.

## Consequences

- Lane tests are deterministic and synchronous; head-of-line blocking is
  bounded by the §25.4 extraction timeout; the ONNX model preloads at
  daemon startup (startup-order step 6) so the lane never eats cold start.
- Experiments report per-file and aggregate drain costs honestly; the
  harness itself is unaffected (extraction is variant-independent and
  cached once per corpus item).
- configuration.md and technical-design gain the per-watch consent field
  and setup question; security.md's adoption principle gains its missing
  question.
