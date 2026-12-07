# P4-01 — Scripted TCP input and scenario diagnostics

Status: in-progress
Agent: Claude (Sonnet)
Branch: ws/p4-01
Depends on: Phase 3 (merged)

## Goal

Headless scenarios deliver their scripted control lines inside the lockstep protocol, at the exact tick, instead of writing to the firmware over loopback TCP and relying on timing. When a scenario fails or leaves input undelivered, its result says why. A few HAL robustness gaps from P1-C are closed along the way.

## Owned paths

`packages/sim-protocol/`, `packages/hal/`, `packages/sim-core/src/bridge/`, `packages/sim-core/src/scenario/`, `scenarios/`, and this brief's Handoff.

`packages/sim-protocol/` is a contract. This brief pre-approves the `STEP.tcpInput` change described below. Any other contract change still goes through a Contract change request.

## Read first

- `packages/sim-protocol/SPEC.md`, `src/protocol.ts`, `src/codec.ts`, `vectors/`
- `packages/hal/README.md`, `src/protocol.cpp`, `src/wifi.cpp`
- `packages/sim-core/src/bridge/README.md`, `control-script.ts`, `firmware-source.ts`
- `packages/sim-core/src/api/{actuator-source,scenario}.ts`: `FirmwareSourceOptions.startupTimeoutMs` and `ScenarioResult.diagnostics` were added on `main` for this task.
- The P1-H Handoff (`docs/tasks/P1-H-firmware-bridge.md`), especially the review round 2 note on loopback delivery and the "Merged" contract decisions. The P1-C Handoff "Merged" follow-ups.

## Requirements

1. **`STEP.tcpInput`.** Add an optional STEP field that carries bytes a scripted client sends to a firmware TCP server during the tick, addressed by the firmware's port.
   - hal delivers the bytes to the firmware as one connected client of that server, at their timestamps, as it does for `gpioEdges`.
   - Define in SPEC.md when that virtual client connects, how it closes, and what happens to the firmware's replies to it. Pick the smallest design that keeps runs deterministic.
   - Bump `PROTOCOL_VERSION`. Update the TS codec, the golden vectors and hal's decoder together; the vectors stay the reference.
   - `STEP.netFaults` apply to this input as they do to a real client, so `scenarios/network-dropout` still proves the failsafe.
2. **Scripted control uses it.** `ControlledSource` (`--control`) sends its entries through `STEP.tcpInput` and no longer opens a loopback connection. Remove the loopback-only machinery and the 32 KiB per-tick bound if nothing else needs them. Live desktop control keeps using real TCP and is unchanged.
3. **Diagnostics.** `runScenario` fills `ScenarioResult.diagnostics` with a line for each failed assertion (metric, expected, actual) and for control entries never delivered. A scenario that ends with control entries undelivered fails. The CLI prints the diagnostics.
4. **Startup timeout.** `createFirmwareSource` honours `FirmwareSourceOptions.startupTimeoutMs` from the contract. `BridgeOptions` stops redeclaring it.
5. **HAL build cache.** In `scripts/build-cache.mjs`, judge a temp directory's age by its newest mtime or a lock file, so a long cold build is never removed mid-build. Ignore cleanup errors that aren't about the build being run.
6. **HAL connect test.** Replace the unroutable-address connect-timeout test with a loopback listener whose backlog is full, so it exercises the shared time allowance on any host.
7. If `scenarios/v1.expected.json` or a golden hash changes, explain why in the Handoff.

## Acceptance

All of these, checked by the orchestrator before merge:

- [ ] `pnpm verify` passes.
- [ ] Codec round-trip and golden-vector tests cover `tcpInput`, and hal decodes the new vector bytes exactly with both GCC and Clang.
- [ ] A test proves a scripted line reaches the firmware in the tick its `tUs` falls in, the same in every run, with no loopback socket opened.
- [ ] `scenarios/v1` and `scenarios/network-dropout` still pass. Their results are identical across two runs with the same seed.
- [ ] A scenario with a failing assertion and one with undelivered control entries each report the reason in `diagnostics` and on the CLI.
- [ ] Tests cover the build-cache age rule, the tolerated cleanup error, and the full-backlog connect timeout.

## Out of scope

Desktop changes, the control-protocol package, and any change to live (non-scripted) networking.

## Handoff

_Worker fills this in before finishing._

- **Built**:
- **Deviations from the brief**:
- **Contract change requests**:
- **Open questions**:
