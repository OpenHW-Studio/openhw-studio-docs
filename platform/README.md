# Engine & Board Platform Documentation

This section documents the **current, source-checked state** of OpenHW Studio's
board engines and their verification. It is a snapshot taken **2026-11-29**
from the code and evidence files in the workspace; where a number is dated,
that date is part of the claim.

> **Source of truth.** The live code, `OpenHW-studio-frontend/matrix.md`, the
> per-engine `README.md` / `PROVENANCE.md` files and the e2e specs are
> authoritative. This documentation set is a readable index into them, not a
> replacement for re-running `npm run check:engine-bytes` or the browser cells.
> Owner folders are rebuilt continuously: a hash in a table is a measurement,
> not a permanent fact.

## Sections

| Section | Covers |
| --- | --- |
| [Engine bytes: pinning and refresh](./engine-bytes.md) | The repo-pinned deploy artifact, the moving owner builds, verdict meanings, and the glue+wasm+facade refresh recipe for every engine. |
| [Board catalog](./board-catalog.md) | All 36 registry families plus the `unknown` fallback: board type, engine, runner, language and the load-bearing limits. Includes the Pi 3 / rp4a / Pi 5 selector and rp4b identity. |
| [Verification status](./verification.md) | What the e2e matrix actually proves, per family: pass / skip counts, evidence standard, infrastructure flakes and the cells that are still absent. |
| [Performance and benchmarks](./performance.md) | STM32F1/F4 ~1x guest-time loop, esp32sim per-chip numbers, rp4b snapshot-boot optimisation, and why Pyodide's `guest/wall` is a virtual-time parameter. |
| [Developer guide](./developer-guide.md) | Services on `:5173` / `:5000` / `:5030` / `:5174`, serial e2e rules, adding a board or component, refreshing bytes, and the no-push policy. |
| [Known gaps and limitations](./known-gaps.md) | No Linux/ARM in Pyodide, generic-aarch64-only unkernel, BLE/GATT status per chip, SPICE-like analogue limits, RF/physical limits, persistence blockers, and stale documents to ignore. |

## At a glance

| Fact | Status | Detail |
| --- | --- | --- |
| Deploy artifact | [OK] | Dev, `npm run build`, the container and the `/vendor` fallback all read the **committed, repo-pinned** engine bytes. Owner folders can never be the deploy artifact. |
| Board engines in use | [OK] | `avr8js`, `pico-emu` (+ OpenHW fork), `esp32-emu`, `esp32sim`, `stm32f1-emu`, `stm32f4-emu`, `nrf52833-periph-wasm`, `8086emu`, `pyodide`, `sbc-emu`, `unkernel`. |
| Pi Linux options | [OK] | Pi 3 / rp4a / Pi 5 choose Pyodide (default) or **unkernel** (real Debian aarch64 in WASM); rp4b is a fixed **sbc-emu** board. |
| Sbc-emu persistence | [BLOCKED] | No `sbc_save` / overlay-export C ABI upstream; guest writes do not survive a worker restart. |
| RF | [LIMIT] | WiFi and BLE are virtual/gateway-backed. No over-air, range, power or QoS claim is made. |
| Documentation hygiene | [WARN] | `OpenHW-studio-frontend/docs/pi-engine-selector.md` describes a **superseded** "not wired" state. See [known gaps](./known-gaps.md#stale-and-superseded-documents). |

## Related sources outside this repository

- `OpenHW-studio-frontend/matrix.md` — the living board × protocol coverage matrix.
- `OpenHW-studio-frontend/docs/{engine-bytes,speed-loop,pi-console,pi-unkernel,sbc-emu-rp4b,schematic-view}.md` — detailed lane notes.
- `OpenHW-studio-frontend/src/engines/*/README.md` and `PROVENANCE.md` — per-engine byte ledger.
- `sperte/{esp32sim,rpi-pyodide,sbc-emu,unkernel}/` — owner engines and their evidence.
- [Back to the documentation portal home](../README.md).
