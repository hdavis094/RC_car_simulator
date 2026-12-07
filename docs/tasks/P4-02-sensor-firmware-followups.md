# P4-02 — Sensor model and starter firmware follow-ups

Status: in-progress
Agent: Codex
Branch: ws/p4-02
Depends on: Phase 3 (merged)

## Goal

Close the non-blocking follow-ups left by P1-B (sensor models) and P1-G (starter firmware). The sensor models then behave correctly at their edges and are tested where an axis or wiring regression would otherwise go unnoticed. The starter firmware reports a failed distance sensor distinctly and is easier to test.

## Owned paths

`packages/sim-core/src/sensors/`, `packages/firmware-template/`, and this brief's Handoff. You may also update golden hash constants in `packages/sim-core/src/run/*.test.ts` and `scenarios/v1.expected.json` when a sensor fix changes them. Explain each change in the Handoff.

## Read first

- The P1-B Handoff "Merged" follow-ups (`docs/tasks/P1-B-sensor-models.md`) and the P1-G Handoff follow-ups (`docs/tasks/P1-G-starter-firmware.md`).
- `packages/sim-core/src/api/{sensors,parts,math}.ts`. `GRAVITY_MS2` now lives in `api/math.ts`.
- `packages/control-protocol/SPEC.md`: `tof_mm` now allows `-1` for a failed sensor.
- `docs/PHYSICS.md` and the part definitions in `packages/schema`.

## Requirements

Sensors (`packages/sim-core/src/sensors/`):

1. **IMU tests.** Assert accelerometer chip X/Y for a yawed and for a pitched placement, so an axis or rotation-order regression fails.
2. **Distance noise.** Use enough samples that the σ check is tight, and add a multi-second accumulator test of the update rate.
3. **HC-SR04 edges.**
   - With only TRIG or only ECHO wired, the sensor reports no reading instead of falling back to ToF.
   - Noise never reports a valid reading beyond `maxRangeM`.
   - A TRIG during a pending echo is ignored.
   - Add tests for stale-edge purging and for pin-based HC-SR04 detection.
4. **Voltage divider.**
   - Read the battery the divider's `IN` pin is wired to, not the first battery on the car.
   - A divider with no battery fails when the run is created, with a clear message, not on the first reading.
   - Replace the dead `updateHz ?? 10` cast with a named constant.
   - Give `voltage.test.ts` the shared test helpers and remove its `as never`.

Starter firmware (`packages/firmware-template/`):

5. **ToF failure.** Report `-1` in `tof_mm` for a distance sensor that fails or times out. `0` keeps meaning "no target in range". Cover both in tests.
6. **Test runner.** `scripts/run-host-tests.mjs` forwards SIGINT and SIGTERM to the detached test process group, so Ctrl-C leaves no orphans.
7. **Watchdog.** Make the host-test watchdog per test case, or raise it to 120 s with a comment saying why.
8. **README.** Document that after a reconnect the first telemetry line arrives on the next 50 ms slot, up to 50 ms after `hello`.

## Acceptance

All of these, checked by the orchestrator before merge:

- [ ] `pnpm verify` passes.
- [ ] Each requirement above has a test that fails without the change, except 7 and 8.
- [ ] Any changed golden hash is explained in the Handoff. The stage-1 and stage-2 determinism tests still compare two runs.

## Out of scope

New sensor types, adding `updateHz` to the part schema (a contract change), physics outside `sensors/`, and desktop changes.

## Handoff

_Worker fills this in before finishing._

- **Built**:
- **Deviations from the brief**:
- **Contract change requests**:
- **Open questions**:
