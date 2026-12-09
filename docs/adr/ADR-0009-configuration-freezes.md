# ADR-0009: Configuration and setup freezes

**Status:** Accepted (four items); one item deferred to ADR-0010
**Date:** 2026-12-08

## Context

configuration.md deliberately left several behaviors unresolved ("its syntax
is a proposal, not a frozen parser contract"). ADR-0001's milestone calendar
requires the TOML surface to be frozen before foundational implementation.
Four items were decided 2026-12-08; the `classify = false` grouping semantics
was deliberately deferred to the mentor discussion on 2026-12-10 and has its
own decision brief ([ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md)).

## Decision

1. **`to-be-deleted` provisioning.** Initial setup (CLI, and TUI if it ships)
   creates `<XDG Downloads>/to-be-deleted`. The exclusion itself is
   **path-based**, not existence-based: if the user deletes the folder,
   nothing changes — files at that path are excluded whenever the subtree
   exists, and pending-work revalidation at execution time never depends on
   the folder having been provisioned.

2. **Parent creation is single-level.** One group plan may create exactly one
   missing child under an **existing, known, authorized** parent —
   `group_plans.parent_directory_id` is non-null while the plan is active
   (Revision 9, ADR-0007; set NULL at terminalization with
   `parent_path_snapshot` retained, ADR-0016). Multi-level creation is
   future work and already structurally unrepresentable. This also settles
   technical-design §11.3's open question ("whether one plan may create
   multiple missing parent levels" — no).

3. **Bootstrap ownership is an advisory file lock.** An `flock` on a lockfile
   at the XDG runtime location: the daemon holds it while running;
   `lzyflow setup` with the daemon stopped takes the lock and writes
   configuration directly; with the daemon running, setup refuses with a
   message directing changes through `lzyflow config`. This implements
   technical-design §5's "defined ownership mechanism so configuration
   writes do not race" without inventing a protocol. The daemon's side of the
   bargain remains mtime-triggered validated hot reload (§19).

4. **The 60-second grace period is a product constant in V1.** Not a
   configuration key. The agreed behavior is one minute; a future setting can
   be added without breaking anything, and the evaluation does not vary it.
   This settles technical-design §10's "whether the minute is configurable"
   (no, in V1).

**Deferred:** `classify = false` semantics for later dynamic grouping —
see the decision brief
[ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md); nothing else is
blocked by the deferral.

Cleanup policies remain `never` / `on_startup` with `after_days` deferred,
unchanged from the configuration document.

## Consequences

- The TOML validation surface shrinks by one key (no grace setting) and the
  setup flow gains one action (provision the temporary folder).
- The group-plan executor validates exactly one new label against one known
  parent; "arbitrary absolute parent paths from model output" remain
  unrepresentable twice over (contract ADR-0008 and schema ADR-0007).
- The bootstrap lockfile is user-scoped and disappears with the XDG runtime
  directory; no cross-boot state is required.
- configuration.md and technical-design.md now point at the ADRs that
  settled the questions named here (reconciled 2026-12-08 by
  [ADR-0013](ADR-0013-post-review-reconciliation.md) and
  [ADR-0014](ADR-0014-second-audit-reconciliation.md)). Deferred decisions
  carrying standing briefs: the `classify` item
  ([ADR-0010](ADR-0010-NEEDS-DECISION-classify-flag-grouping-semantics.md))
  and the cleanup-provenance and replacement-identity items
  ([ADR-0015](ADR-0015-NEEDS-DECISION-cleanup-provenance-and-replacement-identity.md));
  further deliberately open items (other-watch temporary-folder
  equivalents, naming calibration) are tracked in technical-design §3.3
  and configuration.md "Open choices"; adoption exclusions, rescans, and
  post-setup changes are decided
  ([ADR-0019](ADR-0019-v1-runtime-remainder.md)).
