# ADR-0006: V1 runtime technology selections

**Status:** Accepted
**Date:** 2026-12-08

## Context

ADR-0001 fixed a 17-week solo build; ADR-0003 fixed ONNX Runtime for model
inference and excluded C++. Three remaining technology choices gate all
foundational implementation: SQLite access strategy, filesystem change
detection, and document text extraction. All were decided 2026-12-08 after an
explicit comparison of alternatives.

## Decision

**SQLite access: EF Core.**

- Generated migrations and LINQ cover the reconciliation and history queries;
  standard tooling keeps a solo timeline on schedule.
- Bespoke semantics — the partial unique index on active directory paths,
  directory purge `ON DELETE SET NULL` behavior, and similar constraints — are
  written as raw SQL inside the generated migrations, not fought through the
  model builder.

**File arrival detection: polling only. No FileSystemWatcher in V1.**

- The periodic scan-diff-reconcile loop is the **sole** detection mechanism.
- Rationale: stability detection already mandates periodic observation
  (`poll_interval_seconds = 5`, `stable_checks_required = 3`), startup
  reconciliation is mandatory, and every mutation revalidates current state at
  execution time (technical-design §8). A watcher therefore could not improve
  correctness or pipeline latency (floor ~75 s: stability + grace); it could
  only add event-queue failure modes on top of machinery that must exist
  anyway. Filesystem events are hints; scans are truth — and V1 does not need
  the hints.
- Directory/file renames online are handled with the same delete+new identity
  semantics already accepted for offline renames (technical-design §14).
- Known trade-off: constant idle cost (a cached directory scan every poll
  interval) instead of zero-cost event-driven idle. A future optimization may
  lengthen the interval when no candidates are pending; it does not require an
  event subsystem.

**Text extraction: PdfPig + DocumentFormat.OpenXml.**

- PdfPig for PDF, DocumentFormat.OpenXml for DOCX, plain readers for TXT/MD —
  pure managed code, Apache/MIT licenses, no subprocess, consistent with the
  low-resource constraint.
- All formats sit behind one `IDocumentTextExtractor` seam in Infrastructure
  with declared per-format limits: maximum bytes in, maximum characters out,
  timeout, and failure behavior that contributes uncertainty rather than
  crashing classification (technical-design §25.4).
- PDF and DOCX are in scope from the start because the evaluation corpus
  (ADR-0004) is PDF-heavy; a filename-only study would gut the research.

## Consequences

- No `FileSystemWatcher`-related code, tests, or event-dedup machinery in V1;
  the sweep implementation is shared by the poll loop, startup reconciliation,
  and the manual reconcile command.
- EF Core partial-index/purge SQL must be validated in the migration audit
  (ADR-0007 successor work).
- Extraction limits become policy constants with the other threshold policy
  (ADR-0005 protocol governs any tuning).
