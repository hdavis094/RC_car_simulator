# P4-04 — 3D World and Network Console follow-ups

Status: in-progress
Agent: Antigravity
Branch: ws/p4-04
Depends on: Phase 3 (merged)

## Goal

Close the non-blocking follow-ups left by P1-F (3D World). Track loads stop rebuilding meshes on every status event and can't land out of order. The Network Console stops leaking listeners and doing work while hidden. The World's renderer tests check what they claim to check.

## Owned paths

`apps/desktop/src/renderer/world/`, and this brief's Handoff.

## Read first

- The P1-F Handoff follow-ups (`docs/tasks/P1-F-world-viewer.md`).
- `apps/desktop/src/shared/` (contract: the `rcsim` API, including `ControlApi`).
- P3-02, P3-04 and P3-06 Handoffs. They changed `WorldRoot.tsx` and `NetworkConsole.tsx` after these notes were written, so check that each item below is still present before fixing it. Note any already-fixed item in the Handoff instead.

## Requirements

1. **Track loads.** `WorldRoot` reloads a track only when the track id changes, not on every run status event. A response that arrives after a newer request is ignored.
2. **Network Console listeners.** The module-level tracker unsubscribes on HMR dispose, so dev reloads don't stack listener sets.
3. **Network Console history.** Store raw lines in the 500-entry history and parse or format them only when the console is visible.
4. **Disconnect.** After the user clicks Disconnect, a drive key doesn't silently reconnect. Reconnecting needs an explicit action, or shows that it is reconnecting and uses the existing backoff.
5. **Frame loop test.** The `frameloop="never"` test asserts that rendering resumes, not only `data-active`.
6. **Cone pixel check.** The Playwright cone check looks in a cone-sized window around the projected point and requires a minimum count of cone-coloured pixels.

## Acceptance

All of these, checked by the orchestrator before merge:

- [ ] `pnpm verify` passes.
- [ ] Requirements 1 to 4 each have a test that fails without the change, or a Handoff note saying it was already fixed and where.
- [ ] No change outside `apps/desktop/src/renderer/world/`. If one is needed, write a Contract change request.

## Out of scope

`ControlApi.state()` and raw-line events on `ControlClient` (declined: the per-API tracker already covers the app), new World features, and the shell, terminal and Workbench (P4-03).

## Handoff

_Worker fills this in before finishing._

- **Built**:
- **Deviations from the brief**:
- **Contract change requests**:
- **Open questions**:
