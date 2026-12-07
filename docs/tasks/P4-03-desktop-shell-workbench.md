# P4-03 — Desktop shell, terminal and Workbench robustness

Status: in-progress
Agent: Codex
Branch: ws/p4-03
Depends on: Phase 3 (merged)

## Goal

Close the non-blocking follow-ups left by P1-D (app shell and terminal) and P1-E (Workbench). Unsaved edits are never lost to a stale reload or a failed read, background project switches can't leak watchers or report false success, and the app's permission handling and shell environment are complete.

## Owned paths

`apps/desktop/src/main/`, `apps/desktop/src/preload/`, `apps/desktop/src/renderer/shell/`, `apps/desktop/src/renderer/terminal/`, `apps/desktop/src/renderer/workbench/`, and this brief's Handoff.

## Read first

- The P1-D Handoff, "Review round 2 (non-blocking, not fixed in this task)" (`docs/tasks/P1-D-app-shell-terminal.md`), and the P1-E Handoff "Merged" follow-ups (`docs/tasks/P1-E-workbench.md`).
- `apps/desktop/src/shared/` (contract: IPC and the `rcsim` API).
- P3-06's Handoff (`docs/tasks/P3-06-polish.md`). It touched the shell after these notes were written, so check that each item below is still present before fixing it. Note any already-fixed item in the Handoff instead.

## Requirements

Shell and terminal:

1. **Build diagnostics.** A diagnostic whose path is absolute and inside the project navigates like a relative one. A path outside the project is shown as plain text, not as a link that fails with an alert.
2. **Shell locale.** `pty.ts` gives a shell launched from Finder or the Dock a UTF-8 `LANG` when the environment has none.
3. **Project open.** Overlapping `project.ts` `open()` calls leave exactly one watcher, on the project opened last.
4. **Permissions.** Set `setPermissionCheckHandler` so it agrees with the existing `setPermissionRequestHandler`.
5. **Editor reload.** A stale `reload` in `editor-state.ts` can no longer overwrite a later save.

Workbench:

6. **Reload from disk.** If `car.json` can't be read, "Reload from disk" keeps the in-memory edits and shows the read error. It no longer discards them behind a blocking load error.
7. **Races.** Add tests for a late `writeCar`/`readCar` result on the same `api` object after a project switch. After a dropped save, `saving` is `false`.
8. **Catalog error.** A catalog `diskReadError` clears when `catalog.onChange` reports the catalog readable again.
9. **Custom parts.** `createCustomPart` doesn't report `{ok: true}` when its result is dropped after a project switch.
10. **Alerts.** The disk-read-error banner and the external-change banner are never both `role="alert"` at once.

## Acceptance

All of these, checked by the orchestrator before merge:

- [ ] `pnpm verify` passes.
- [ ] Each requirement has a test that fails without the change, or a Handoff note saying it was already fixed and where.
- [ ] No change under `apps/desktop/src/shared/`. If one is needed, write a Contract change request.

## Out of scope

The 3D World and Network Console (P4-04), packaging, and new features.

## Handoff

_Worker fills this in before finishing._

- **Built**:
- **Deviations from the brief**:
- **Contract change requests**:
- **Open questions**:
