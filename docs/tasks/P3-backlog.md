# Phase 3 — Backlog

Phase 3 execution was authorized after P2-01 merged. The physical gamepad walkthrough remains open in [P2-01](P2-01-integration.md). Each workstream has an implementation brief.

- **[P3-01 PlatformIO flash + real serial monitor](P3-01-platformio.md)** [Codex]: detect or install PlatformIO on Linux and macOS, `pio run -e esp32dev -t upload`, and a serial port picker covering `/dev/ttyUSB*` and `/dev/ttyACM*` on Linux and `/dev/cu.*` on macOS. Note the CP210x/CH340 USB-serial driver for macOS. Bind the Serial Monitor to the real port.
- **[P3-02 Network fault injection UI](P3-02-network-faults.md)** [Antigravity]: a panel in the 3D World for latency, loss and dropout, sent to hal through `STEP` fault settings; a scenario proving the failsafe fires under dropout.
- **[P3-03 Physics stage 2](P3-03-physics-stage-two.md)** [Claude]: tyre grip and slip, mass and CoG from placed parts, battery sag under load feeding the ADC reading, ESC brake/reverse double-tap.
- **[P3-04 WebSocket transport for the control protocol](P3-04-websocket-control.md)** [Codex]: so a phone browser can drive the car.
- **[P3-05 Packaged apps](P3-05-packaged-apps.md)** [Codex]: electron-builder producing an AppImage for Linux and an unsigned `.dmg` for macOS (arm64 + x64). The app has to find a C++ compiler at run time and send the user to Xcode Command Line Tools if it's missing. Document Gatekeeper's first-launch step.
- **[P3-06 Polish](P3-06-polish.md)** [any]: recent projects, keyboard shortcuts, settings, error-message pass, first-run experience.

## Deferred integration and Phase 1 follow-ups

These are scheduled as Phase 4:

- **[P4-01 Scripted TCP input and scenario diagnostics](P4-01-scripted-input.md)** [Claude]: `STEP.tcpInput`, `ScenarioResult.diagnostics`, `startupTimeoutMs`, and the P1-C HAL build-cache and connect-test fixes.
- **[P4-02 Sensor model and starter firmware follow-ups](P4-02-sensor-firmware-followups.md)** [Codex]: the P1-B sensor edge cases and tests, and the P1-G firmware items, including `tof_mm: -1` for a failed sensor.
- **[P4-03 Desktop shell, terminal and Workbench robustness](P4-03-desktop-shell-workbench.md)** [Codex]: the P1-D and P1-E follow-ups.
- **[P4-04 3D World and Network Console follow-ups](P4-04-world-followups.md)** [Antigravity]: the P1-F follow-ups.

Done on `main` without a brief:

- A shared `GRAVITY_MS2` in the sim-core API, and `-1` in `tof_mm` for a failed distance sensor.
- Determinism on Intel macOS: CI now runs `pnpm verify`, golden hashes included, on `macos-15-intel`.
- node-pty helper permissions at packaging time (P3-05) and the template copy filter (P2-01).

Declined: `ControlApi.state()` and raw send / raw-line events on `ControlClient`. The desktop's per-API tracker and local relay already cover the app as wired.

## Beyond v1 (not scheduled)

Hardware-in-the-loop · `gym-donkeycar` protocol · Raspberry Pi brain · camera sensor · multiple cars · track editor · scripted part behaviors · visual wiring diagram · Windows · signed and notarized macOS app.
