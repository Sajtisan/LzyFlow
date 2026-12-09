# ADR-0011: CLI contract

**Status:** Accepted
**Date:** 2026-12-08
**Amended 2026-12-08 by [ADR-0013](ADR-0013-post-review-reconciliation.md):** approve/resolve operate on the file's current pending decision (`lzyflow approve <file-id>`), aligning with REST `POST /files/{id}/approve|resolve`.
**Amended 2026-12-09 by [ADR-0018](ADR-0018-collision-review-ux.md)/[ADR-0019](ADR-0019-v1-runtime-remainder.md):** the grammar gains `lzyflow token rotate|revoke`, and `resolve` gains the optional `--as <new-name>` for explicit collision tie-breaking.
**Freezes:** the "illustrative capability map" and open CLI grammar/output/exit
codes from technical-design §5 and configuration.md

## Context

Technical-design §5 requires both interactive and fully noninteractive setup
and operation, with structured results and stable exit codes recommended but
left open. The integrating project (future Lzy-Brain host) consumes the CLI
as a machine interface; screenscraping is unacceptable. ADR-0009 already
settled bootstrap ownership (flock) and `to-be-deleted` provisioning.

## Decision

**Grammar.** The technical-design §5 capability map becomes the frozen
command-grammar skeleton:

```text
lzyflow setup [--config-file <path>]        # interactive by default
lzyflow status | review | history
lzyflow approve <file-id> | resolve <file-id> --to <destination>
lzyflow ignore <file-id> | undo <operation-id>
lzyflow watch | category | rule  (list/add/remove/…)
lzyflow config show|path|validate
lzyflow reconcile
lzyflow service install|uninstall|status
```

`resolve` takes its replacement destination explicitly; nothing interactive
hides inside operation commands.

**Output.** `--output text|json` on every command; text is the default.
JSON mode emits a versioned envelope:

```jsonc
{ "lzyflow_cli": "1", "command": "…",
  "result": { … },
  "errors": [ { "code": "VALIDATION_MISSING_CHOICE", "message": "…", "field": "…" } ] }
```

Machine consumers pin `lzyflow_cli` and the exit codes; they never parse
human-readable output.

**Noninteractive setup.** `lzyflow setup --config-file candidate.toml`:
validates the complete candidate atomically (configuration.md's validation
pipeline), provisions `to-be-deleted`, takes the ADR-0009 bootstrap lock, and
either applies the configuration or fails with exit 5 and a JSON error body
listing every missing or invalid choice — no prompts, no TUI. Interactive
setup and the April-window TUI call the same validation and application
services.

**Exit codes (stable):**

| Code | Meaning |
| --- | --- |
| 0 | Success, including empty result sets |
| 1 | Unexpected internal error |
| 2 | Usage error — unknown command/flag, malformed arguments |
| 3 | Daemon unreachable at the loopback API |
| 4 | Authentication failure — token missing or invalid |
| 5 | Validation failure — invalid candidate, missing noninteractive choices |
| 6 | Not found — unknown decision/file/operation id or path |
| 7 | Conflict or invalidation — stale decision, invalidated plan, collision |
| 8 | Partial execution — group plan applied partially; inspect members |

Code 8 exists so technical-design §15.1's "expose partial completion" is a
first-class machine signal, not an inference from output text.

**Service scope.** `install|uninstall|status` only (write the unit file,
enable, report). Start/stop/restart remain `systemctl --user` commands,
documented in the help text; the CLI does not re-wrap systemctl.

## Consequences

- CLI integration tests assert envelope schema and exit codes, not prose.
- The TUI (if the April window allows) reuses the same application services
  and prints from the same result objects — no separate logic path.
- New commands require an ADR only when they change the envelope or exit
  table; ordinary additions extend the grammar freely.
