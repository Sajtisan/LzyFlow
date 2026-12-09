# ADR-0019: V1 runtime remainder — token, TUI, logging, adoption closure, thesis language

**Status:** Accepted
**Date:** 2026-12-09

## Context

The last stragglers after ADR-0016: the token lifecycle gap the audits
carried as accepted-open; the never-formalized TUI framework; the logging
stack dangling since Rev 8 ("logs initially go to journald" — via what?);
the adoption-exclusions question; and the thesis language (original
backlog item 19). Each was discussed individually with the author on
2026-12-09, including alternatives, before ratification.

## Decision

1. **Token lifecycle (TCP + bearer token, no TTL).** Minted at first
   daemon start (256-bit, XDG data location, `0600`); middleware performs
   constant-time comparison; `401` maps to the CLI's exit code 4
   (ADR-0011). `lzyflow token rotate` is authenticated by the current
   token (possession is authorization), atomically replaces it, and kills
   the old token instantly; `lzyflow token revoke` invalidates without
   replacement (emergency brake; recovery: stop the daemon, delete the
   file, the next start mints fresh). **No TTL**: the threat model is
   loopback-only plus other-local-users, `0600` bounds the latter, and
   same-user compromise is a declared non-goal (security.md) — expiry
   would add clock handling against a class the non-goal already
   excludes. The token never appears in logs (§29).

   **Considered and deferred: a Unix-domain-socket control plane**
   (kernel-enforced auth, no credential on disk). Deferred because it
   revises the frozen REST baseline across four sections to protect
   against the rarest attacker class on a single-user machine; recorded
   here as the hardening path if that calculus changes.

2. **TUI framework: Spectre.Console-class, formalized.** The TUI is a
   wizard (setup + review browsing), built as two independently
   descopable pieces for the April 12–30 window. It is **presentation
   only** over the CLI contract's shared application services (ADR-0011),
   and therefore a replaceable shell by design: a post-thesis
   Terminal.Gui live dashboard drops over the same REST calls and result
   objects, with its own future ADR. Building the dashboard *now* would
   be schedule self-sabotage in the weeks that overlap writing.

3. **Logging: `ILogger` console provider → journald.** The daemon logs to
   stdout/stderr; the systemd user unit captures both into the journal,
   so `journalctl --user -u lzyflow` works as the docs have promised
   since Rev 8, with zero new dependencies. Debug path logging is a log
   level, honoring §29. The provenance database remains the structured
   decision log by design (ADR-0008/0016); duplicating it in text would
   buy nothing. **Serilog is pre-approved as a drop-in `ILogger`
   provider** if analysis ever needs structured events — a composition
   root change, non-breaking.

4. **Adoption closure (close without building).** Adoption stays
   per-destination in V1; post-setup changes go through the config flow;
   `lzyflow reconcile` performs the rescan (the sweep re-derives scope
   from current config on every pass, so a changed adoption choice plus
   reconcile *is* the rescan story). Fine-grained per-file/per-subtree
   exclusions become documented future work — an additive consent layer
   with its own ADR if a real need appears. The weighted analysis
   performed with the author favored this overwhelmingly: the feature
   touches no research question and no metric, costs a week of a
   deadline-bound budget, and adds a second overlapping consent axis the
   security docs warn against.

5. **Thesis language: Hungarian** (author-native); code and repository
   documentation remain English. The ADR-0001 writing reserve is
   therefore comfortable rather than tight. The faculty's formal
   submission requirements are to be confirmed at the 2026-12-10 mentor
   meeting (added to that agenda).

## Consequences

- The audits' token-lifecycle gap closes; the CLI grammar gains
  `lzyflow token rotate|revoke` (ADR-0011 amended).
- No new runtime dependencies beyond Spectre.Console (April window) on
  top of ADR-0006's stack.
- Every engineering decision from 2026-12-09 was discussed individually
  with alternatives and, where contested, weighted analysis — the
  pattern the author required after the batch-question rejection.
