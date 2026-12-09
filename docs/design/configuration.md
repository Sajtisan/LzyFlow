# Configuration

LzyFlow uses TOML for user intent. This document follows technical-design **Revision 8** and the requirements review. It describes intended behavior; new fields and setup flows are not implemented by this documentation change.

The default location is:

```text
~/.config/lzyflow/config.toml
```

Setup resolves Downloads through XDG where possible rather than assuming the literal path `~/Downloads`.

## Initial setup

Both TUI and CLI setup are required. Interactive setup asks for supported user-facing choices. The CLI also supports fully noninteractive setup and operation so an integrating application can supply those choices without prompts.

Setup collects watched directories, categories, destinations, routing rules, one global mode, per-destination existing-file choices, and applicable supported notification/API/policy preferences.

Suggested values may be offered. Examples must not silently decide mode or adopt files. Asking about configuration does not mean asking users to select model dimensions, database internals, or unfinished features.

Command-grammar skeleton, output envelope, and exit codes are frozen in [ADR-0011](../adr/ADR-0011-cli-contract.md). Noninteractive setup must report missing required choices without blocking for terminal input.

## Organization mode

| Value | Meaning |
| --- | --- |
| `static` | Use the category root and suitable existing folders; no classifier-driven creation. |
| `dynamic` | Also create useful nested groups and subdivide them adaptively when confident. |

The initial mode is global and selected during setup. No automatic mode default has been agreed. Per-destination overrides are a later optional feature.

Dynamic mode includes confident automatic creation. It does not require a blanket `new_folder_policy = "review"` switch. Uncertain decisions require review; optional rename/merge suggestions always require approval.

## Temporary downloads and grace period

A download receives **60 seconds after completion** before organization. Initial detection of an incomplete file does not start that period. Completion/stability detection and grace expiry are separate eligibility checks.

The user can move temporary files into:

```text
<XDG Downloads>/to-be-deleted
```

This folder is excluded from organization. Pending work rechecks location and eligibility so a manual move there cancels organization. No automatic deletion is implied, including when other cleanup policies exist.

The agreed duration is one minute and it is a fixed product constant in V1 ([ADR-0009](../adr/ADR-0009-configuration-freezes.md)). Setup provisions the folder, and a file moved back out is a fresh discovery re-entering the full pipeline ([ADR-0007](../adr/ADR-0007-schema-and-file-identity.md)). Temporary-folder equivalents for other watches remain open; this revision does not invent keys for them.

## Destinations and pre-existing files

Each destination gets a separate setup choice: include its pre-existing files, or manage only files LzyFlow places or the user explicitly includes.

Configuring a path alone does not adopt existing contents. A shared destination used by multiple rules must have one unambiguous effective adoption choice.

Adoption stays per-destination in V1; later changes go through the config flow, with `lzyflow reconcile` performing the rescan; fine-grained exclusions are documented future work ([ADR-0019](../adr/ADR-0019-v1-runtime-remainder.md)). Watches gain the same shape of question at setup: whether to organize files already present when the watch is configured, with the observed count displayed ([ADR-0017](../adr/ADR-0017-concurrency-and-first-run.md)). Adoption permits organization within the selected scope; it does not grant automatic cleanup or unrestricted rename/merge authority.

## Proposed configuration representation

The following is a coherent **illustrative schema**, not a frozen parser API. Existing general/classification/rule fields are retained where possible. `destinations` records illustrate how independent adoption choices could be stored while rules still name destination paths.

### General

```toml
[general]
poll_interval_seconds = 5
stable_checks_required = 3
stalled_after_seconds = 600
```

These earlier parameters control stability observation. They do not replace the separate post-completion grace period. Poll interval must be positive; required checks must be at least one. Stalling never authorizes a move.

### Classification

```toml
[classification]
mode = "dynamic"
```

`dynamic` is an example user's explicit choice, not a default. Acceptance thresholds are **not user-facing configuration** in V1: they live in the internal policy profile `dev-v0` ([ADR-0012](../adr/ADR-0012-grouping-policy-dev-v0.md)), calibrated under the [ADR-0005](../adr/ADR-0005-targets-and-protocol.md) protocol. A bounded score is not automatically a probability.

Creation needs evidence of a useful coherent group, recognizable naming, a suitable parent, and acceptable uncertainty. Exact group/split criteria and limits exist as the tunable `dev-v0` values ([ADR-0012](../adr/ADR-0012-grouping-policy-dev-v0.md)). There is no universal minimum-file-count gate.

The margin applies in the profile's declared score space. A bounded margin must not be applied directly to arbitrary unbounded logits. See [AI Research Plan](../research/ai-research.md).

### Per-destination choices

```toml
[[destinations]]
key = "documents-root"
path = "~/Documents"
include_existing_files = true

[[destinations]]
key = "pictures-root"
path = "~/Pictures"
include_existing_files = false
```

The booleans illustrate independent user answers. Neither is a default. Field names, identity handling, and migration are implementation proposals; the separate choices are required behavior.

### Categories, watches, and rules

Categories have stable keys and mutable labels. Watches have unique IDs. Rule IDs are unique within a watch; each rule selects a category and authorized destination root.

`classify = false` selects deterministic root routing. `classify = true` permits semantic refinement consistent with the global mode. Whether this flag also exempts those files from later grouping must be defined explicitly; do not silently overload it into another consent mechanism. That open question has a decision brief: [ADR-0010](../adr/ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md), deferred to the 2026-12-10 mentor discussion.

Ambiguous extension mappings within a watch are rejected. These examples use extension rules. Broader content-aware category routing may require an explicit contract extension rather than undocumented precedence.

### API, notifications, and MCP

The standalone API remains localhost-only at `127.0.0.1:5274`. Notifications can be enabled/disabled and initially use immediate delivery. MCP remains optional.

## Complete illustrative example

```toml
# LzyFlow configuration — explicit example user choices

[general]
poll_interval_seconds = 5
stable_checks_required = 3
stalled_after_seconds = 600

[classification]
mode = "dynamic"

[notifications]
enabled = true
mode = "immediate"

[api]
enabled = true
host = "127.0.0.1"
port = 5274

[mcp]
enabled = false

[[categories]]
key = "documents"
label = "Documents"

[[categories]]
key = "images"
label = "Images"

[[destinations]]
key = "documents-root"
path = "~/Documents"
include_existing_files = true

[[destinations]]
key = "pictures-root"
path = "~/Pictures"
include_existing_files = false

[[watches]]
id = "downloads"
path = "~/Downloads"
enabled = true
include_existing_files = true

    [[watches.rules]]
    id = "documents"
    extensions = [".pdf", ".docx", ".txt", ".md"]
    category = "documents"
    destination = "~/Documents"
    classify = true
    cleanup = { mode = "never" }

    [[watches.rules]]
    id = "images"
    extensions = [".png", ".jpg", ".jpeg", ".webp"]
    category = "images"
    destination = "~/Pictures"
    classify = true
    cleanup = { mode = "never" }
```

Examples do not select a mandatory document extractor or visual model. File-type support and evidence sources must be declared by the implementation.

## Cleanup

The earlier V1 plan includes explicit policies `never` and `on_startup`; `after_days` remains deferred. Cleanup affects only files placement history proves LzyFlow placed under an enabled cleanup policy. Adopting existing files is insufficient deletion provenance.

`Downloads/to-be-deleted` remains manually managed regardless of its name. It must not inherit cleanup authority from an enclosing watch or destination. Initial examples use `never`.

## Validation and hot reload

Validate a complete candidate before applying it:

- explicit valid global mode;
- explicit per-destination adoption choices, with no conflicting choices for one effective root;
- explicit per-watch existing-file choices ([ADR-0017](../adr/ADR-0017-concurrency-and-first-run.md));
- unique category keys, watch IDs, and scoped rule IDs;
- consistent category/destination references;
- valid unambiguous extension mappings;
- valid authorized destination roots;
- no user-facing acceptance-threshold keys; the policy identity is internal ([ADR-0012](../adr/ADR-0012-grouping-policy-dev-v0.md));
- known cleanup policies;
- localhost-only API binding;
- temporary-folder exclusion before mutation.

Invalid candidates are rejected entirely and preserve the last-known-good configuration. Pending actions are revalidated against current mode, scope, and authorization.

CLI/TUI changes use shared validation. In standalone deployment they go through the daemon. Setup while the daemon is stopped takes an advisory file lock and writes directly; a running daemon refuses and directs changes through `lzyflow config` ([ADR-0009](../adr/ADR-0009-configuration-freezes.md)).

Database/token locations follow XDG runtime conventions. Logs initially go to journald.

## Open choices

Still open: the `classify` grouping semantics ([ADR-0010](../adr/ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md), deferred to 2026-12-10) and naming-transform calibration; adoption exclusions, rescans, and post-setup changes are now decided ([ADR-0019](../adr/ADR-0019-v1-runtime-remainder.md)). Previously listed as open and now decided: numeric limits exist as the tunable `dev-v0` profile ([ADR-0012](../adr/ADR-0012-grouping-policy-dev-v0.md)); grace is a fixed product constant ([ADR-0009](../adr/ADR-0009-configuration-freezes.md)); temporary-folder return behavior is fresh-discovery ([ADR-0007](../adr/ADR-0007-schema-and-file-identity.md)); CLI grammar/output is frozen ([ADR-0011](../adr/ADR-0011-cli-contract.md)); model choice is selected ([ADR-0003](../adr/ADR-0003-model-roster-and-runtimes.md)) and the durable schema is Revision 9 ([ADR-0007](../adr/ADR-0007-schema-and-file-identity.md)). Remaining open items must not be silently filled in from examples.
