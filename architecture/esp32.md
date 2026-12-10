# ESP32 Emulation Architecture

> **Status (2026-12-10): the QEMU/`SimulatorBridge` design described in
> earlier revisions of this page is retired and removed.** There is no
> `qemu-system-xtensa` subprocess, no `esp32_worker.py`, no shim-header
> `>GPIO:pin:val<` serial protocol and no `BackendProxyRunner` ESP32 path in
> the current tree (the only surviving mention is a stale comment in
> `protocolObserver.js`).

## Current architecture

All ESP32 boards — `openhw-esp32` (legacy hidden shell), `openhw-esp32sc`,
`openhw-esp32-cam`, `openhw-esp32s3`, `openhw-esp32c3`, `openhw-esp32c6` —
boot in the browser worker on **esp32sim**:

- Routing: `src/worker/execute.ts` sends every `esp32*` type to
  `Esp32ScRunner` (`src/worker/runners/esp32sc-runner.ts`); families/limits
  live in `src/worker/boards-registry.ts` (`esp32`, `esp32_cam`, `esp32sc`,
  `esp32s3`, `esp32c3`, `esp32c6`).
- Engine bytes: `/wasm/esp32sim-bridge.wasm` (byte-identical copies under
  `src/engines/esp32sim/` and `public/vendor/board-engines/esp32sim/`), mask
  ROMs in `public/firmware/`. There is no JS glue import and no SAB engine;
  the legacy `esp32-emu` files were deleted on retirement.
- Firmware: merged flash image only (`esp32sim_load(kind=5)`, bootloader
  @0x1000 + partitions @0x8000 + app @0x10000) or Intel HEX; MicroPython is
  not bridged.
- ESP32-CAM: the `esp32cam` chip preset selects board arg `ai-thinker-cam`,
  attaching the engine's OV2640 SCCB/DVP model; the runner loads a
  deterministic kind-7 host still before boot. Classic/S3/C3/C6 presets have
  no camera sensor model.
- Limits (registry): `no-onewire-rmt-bridge` (no RMT/one-wire capture;
  DHT22/DS18B20/NeoPixel cells skip), `no-wifi-gateway` (opt-in gateway
  relay via `gateway:1`/`gatewayUrl`, off by default).

See [Board catalog](../platform/board-catalog.md),
[Known gaps](../platform/known-gaps.md) and
[Browser compilation](../guides/browser-compile.md) (ESP32 FQBNs are four of
the 16 browser packs). The historical QEMU design is preserved in git
history of this file.
