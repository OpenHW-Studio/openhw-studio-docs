# Verification status

This is an **honest summary** of `OpenHW-studio-frontend/matrix.md` and the
e2e specs as of **2026-11-29**, reconciled **2026-12-10**. Counts are the
last counts recorded in those sources; they are not a live test run. Infra
flakes are reported, not hidden.

> **Supersession note (2026-12-10):** the `ESP32 (esp32-emu)` row below is a
> pre-retirement record. The `esp32-emu` SAB engine, its runner
> (`esp32-runner.ts`) and camera/I2S pumps were deleted; **all** ESP32 board
> types now route to `Esp32ScRunner` (esp32sim) in `execute.ts`, including
> ESP32-CAM via the `ai-thinker-cam` preset + kind-7 host still. Treat every
> esp32-emu-specific claim (HC-SR04/IR/servo `PARTIAL` via
> `pollGpioChanges()`, NeoPixel one-word-per-`show()`, CAM LAN flake
> signatures) as dated history of the retired engine, not current status.
> TODO verify: re-run counts for the esp32sim CAM/gateway cells.

[Back to the platform index](./README.md).

## Evidence standard

| Value | Meaning | What must accompany it |
| --- | --- | --- |
| `FULL` | Works end to end on that board | A named e2e cell plus the **host-side** observation (injected byte, engine counter, model pixel/level/timing) |
| `PARTIAL` | Part of the feature works | The cell **and** exactly what is missing |
| `NONE` | Silicon can do it, nothing proves it yet | Why there is no cell (engine gap / no fixture / blocked upstream) |
| `ABSENT` | Silicon does not have it | The silicon fact |
| `NO-GO` | Deliberately declined | The reason |
| `RED` | A cell exists and fails | The failing spec and signature |
| `PENDING` | Reserved, not yet surveyed | Reason |

A guest's own `Serial.println("OK")` is **not** proof; proof is what the other
side observed. Timing claims are stated in guest-time quanta, never wall
milliseconds, because wall time moves with host load.

## Per-family results

| Family / engine | Last recorded result | Cell(s) | Caveat |
| --- | --- | --- | --- |
| STM32F1 | **PASS**: `pace` 1/1, `pace-default` 1/1, `i2c-sweep` 8/8, `sweep` 8/8, `usb` 6/6 at the final 500K/10M runner budget | `stm32f1-bench`, `stm32f1-pace`, `i2c-sweep`, `sweep`, `usb` | Cold passes hit Vite navigation/context-destroy flakes from other lanes' rebuilds and passed on isolated no-HMR reruns; no assertion was changed |
| STM32F4 | **PASS** `clock` 1/1, `spi` 1/1, `pace` 1/1; `periph-x` **16/16 before** the engine byte refresh | `stm32f4-bench`, `stm32f4-clock`, `stm32f4-spi`, `stm32f4-pace`, `stm32f4-periph-x` | Post-refresh `periph-x` runs were interrupted by navigation/compile stalls (no assertion failure observed). `stm32f4-1wire` is a documented **NO-GO / 5 failed** (`SysTick->VAL` latch patch delivered, not applied) |
| AVR (Uno/Nano/Mega/ATtiny85) | Survey-verified 2026-10-09, re-swept 2026-10-20; per-cell verdicts in `matrix.md` | `avr-*` specs | No aggregate pass/skip count is recorded in the source; do not invent one |
| Pico / Pico 2 / W / ETH | **PASS 7/7** component truth on each of the five boards (RV32 LED + 1-Wire fixed 2026-11-29); sweeps: M0+ **21 passed / 5 skipped**, RV32 **20 passed / 5 skipped / 1 skipped-with-reason** | `pico-components`, `pico-rv32-pwm`, `pico-wifi-*`, `pico-ble*` | RV32 `ili9341` is a real engine-side large-SPI-frame stall (skipped with reason, not weakened). W-variant full family chunks were not re-swept |
| Pico BLE | **8 cells green together**: internal GATT 1, external GATT 2, real-Bumble advertising 2, fake controller 2, internal room 1 | `pico-ble-gatt`, `pico-ble-gatt-external`, `pico-ble-real`, `pico-ble`, `pico-ble-room` | External GATT uses the engine's static host-side DB (handles `0x0011`/`0x0012`), not a BTstack-created DB inside the guest; the fake-controller cell is labelled separately |
| ESP32 (`esp32-emu`) | A/B **3 passed / 2 skipped**; component table (LED, OLED, ILI9341, DHT22, ADC, inputs, motors, displays…) marked FULL with host needles | `esp32sc-vs-esp32`, `esp32-i2c`, `esp32-spi`, `esp32-adc`, `esp32-pwm`, `esp32-dac`, `esp32-onewire`, `esp32-dht22`, `esp32-camcell`, `esp32-wifi-gateway`, `esp32-displays*` | ESP32-CAM LAN cell is **FLAKY** (second board sometimes never joins). HC-SR04/IR-decode/servo-input are `PARTIAL`: engine `pollGpioChanges()` has no per-edge timestamps. NeoPixel RMT tap returns one word per `show()` |
| ESP32-S3 / C3 / C6 (`esp32sim`) | **10 passed / 3 skipped / 0 failed** final run (catalog, boot, matrix, button per chip) | `esp32sim-chips` | The 3 skips are WiFi/BLE **host** cells: owner clone evidence JSON is engine evidence only, not frontend proof. No one-wire/RMT, camera or MicroPython bridge on this runner |
| ESP32 classic `openhw-esp32sc` | A/B **3 passed / 2 skipped**; OLED host-truth cell green | `esp32sc-vs-esp32`, `esp32sc-oled`, `esp32sc-gateway` | The full gateway cell could not finish in the final window (other agents' builds/reloads destroyed the evaluate context); reported as a blocker, not claimed green. Earlier gateway run was green (association, DHCP, HTTP, frames 18/34) |
| Pi 3 / rp4a / Pi 5 (Pyodide) | `rpi-boards` **4 passed**; `rpi-protocols` **3 passed / 0 skipped** | `rpi-boards`, `rpi-protocols` | GPIO/I2C/SPI/PWM, ADC/UART/1-Wire/DHT22/camera all assert host telemetry. Virtual time only; no Linux/ARM boot |
| Pi unkernel (opt-in) | Three board cells assert Debian banner, guest Python markers and the LED at 3.3 V; two guard cells assert unchanged Pyodide default and rp4b | `pi-unkernel` | Generic aarch64 profile, not a BCM/RP1 SoC. Only the GPIO hook is host-model-bridged; I2C/SPI/PWM/ADC chardevs run with defaults. Requires JSPI |
| Pi Console | Five original read-only cells plus interactive cells for rp4a, rp4b, unkernel and board-targeted input | `pi-console` | Two simultaneous Pyodide guest boots remain an engine limitation, so the multi-board input cell asserts the wire protocol, not two boots |
| rp4b (sbc-emu) | `sbcemu-rp4b` **2 passed / 0 skipped** (7 protocol assertions inside); regression `rpi-boards` + `board-file-extension` **12 passed** | `sbcemu-rp4b`, `rpi-boards`, `board-file-extension` | Guest writes are not persisted (upstream has no save/overlay C ABI). Only four original + additive bridge hooks exist; no Pi 3 / Pi 5 sbc-emu |
| rp4b component sweep | **20 types PASS / 121 explicit skips** over 141 manifests | `sbcemu-components` | Skip categories: 39 boards, 34 protocol/frame, 15 logic, 14 passive, 12 other, 6 timing, 1 analogue-needs-pad. PWM and 1-Wire remain blocked on real µs timing |
| Pi cross-board WebUI matrix | Spec exists for pi3/rp4a/rp4b/pi5 component truth + speed pill; Playwright `.last-run.json` records `status: passed`, no failed tests | `pi-all-boards-matrix` | No per-cell pass count is retained in the repo; do not claim a number |
| micro:bit v2 | Survey-verified 2026-10-09, re-swept 2026-10-20; BLE cells (`microbit-ble`, `-ble-bumble`, `-ble-phy`, `-ble-multipath`) and MP peripheral cells exist in `tests/e2e/` | `microbit-cells`, `microbit-mp-*`, `microbit-ble*`, `microbit-i2s`, `microbit-nfc` | No aggregate pass/skip count recorded. MicroPython BLE stays blocked (no `bluetooth` module in the v2.1.2 port). One older system-block row in `matrix.md` still says "no cell drives BLE" and is stale relative to the board table |
| Retro (8086/8085/8051/6502/Z80/RV32) | Survey-verified 2026-10-09, re-swept 2026-10-20; per-cell verdicts in `matrix.md` | `retro-*` specs | 8086 PIC/8237 DMA and 8051 timers beyond Timer0 mode 1 have no cell; no aggregate count recorded |

## Build and unit state (dated)

From `OpenHW-studio-frontend/docs/speed-loop.md`, recorded **2026-11-28/29**
after the speed loop: `npm run build` green with `public/version.json` build
noise reverted; `npx vitest run` **183/185 tests pass (42/44 files)**. The two
failures are outside that loop — a stale autowiring pin table (another lane's
generated file) and a Pico GPIO/wasm test whose owner file is absent in that
checkout. `npm run check:engine-bytes` reported the repo side OK. Re-run before
quoting these numbers as current.

## What is NOT proven

| Area | Honest status |
| --- | --- |
| RF / over-air | All WiFi/BLE evidence is virtual, gateway-backed or engine-side. No range, power, QoS or silicon correlation |
| Persistence | rp4b guest writes live in sbc-emu's in-memory overlay (no `sbc_save` C ABI); unkernel's data disk is memory-only; Pyodide keeps files on its in-memory FS |
| Real-time analogue | Only the Pi/Pyodide lane has the deterministic MNA solver; its traces are virtual-time numerical samples, not measured waveforms. Other lanes have resistor/capacitor level models, not SPICE |
| esp32sim host radios on chips | S3/C3/C6 WiFi and BLE are proven in the owner clone's evidence, but the **frontend** host cells are `test.skip` |
| Pico RV32 ILI9341 | Real large-SPI-frame stall, skipped with exact reason |
| ESP32 pulse widths | HC-SR04 / IR decode / servo input on esp32sim are `PARTIAL`/skipped until the bridge gains an RMT/one-wire (or per-edge timestamp) capture export — registry limit `no-onewire-rmt-bridge` |
| sbc-emu breadth | 121 of 141 component manifests are explicit skips; PWM, 1-Wire, logic solving and nested boards are unavailable |
| unkernel breadth | Only GPIO is bridged to host models; the other four chardev hooks use defaults. No DT, VC4, RPi OS numbering or IRQ edges |
| A guest's own "OK" | Never sufficient on its own; every `FULL` needs an outside observation |

## Running rules that affect results

- One worker per spec file (`--workers=1`) and
  `TMPDIR/TEMP/TMP=$PWD/.tmp-vitest`; no source edits mid-run because Vite HMR
  destroys the evaluate context. See the [developer guide](./developer-guide.md).
- Cold passes frequently hit navigation/context flakes caused by unrelated
  agents' rebuilds; reruns on a no-HMR server are reported as such. Retries
  never changed an assertion.
- A green cell on a hand-copied engine byte set proves nothing about the
  deployed app — the cell must run on repo-pinned bytes.

[Back to the platform index](./README.md).
