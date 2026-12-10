# Board catalog

This is the current board → engine map as resolved by
`OpenHW-studio-frontend/src/worker/boards-registry.ts`
(`BOARD_FAMILIES`, checked 2026-11-29, reconciled 2026-12-10). There are
**37 family entries** (36 named families plus the `unknown` fallback, which
resolves to capability-less defaults and the AVR runner). Matchers are
ordered **specific before generic** (for example `openhw-esp32sc` is not
swallowed by the `esp32` family).

> **2026-12-10 reconciliation:** the legacy `esp32-emu` engine is retired.
> The `esp32` and `esp32_cam` families below now resolve to `esp32sim` /
> `esp32sc-runner.ts` exactly like `esp32sc`/`esp32s3`/`esp32c3`/`esp32c6`;
> `src/worker/execute.ts` routes every `esp32*` type to that runner. The
> legacy `openhw-esp32` shell stays registered (hidden) so saved circuits
> resolve — on esp32sim. ESP32-CAM boots the `esp32cam` chip preset
> (classic LX6, `ai-thinker-cam` board arg, 4 MB flash + 4 MB PSRAM) with a
> kind-7 host still for the OV2640 SCCB/DVP model. Shared esp32sim limits:
> `merged-flash-image-only` (merged `.bin` or Intel HEX; no MicroPython),
> `no-onewire-rmt-bridge` (no RMT/one-wire capture export; DHT22/DS18B20/
> NeoPixel cells stay skipped, never weakened), `no-wifi-gateway` (gateway
> relay is opt-in via board attrs `gateway:1`/`gatewayUrl`, off by default;
> proven for classic, not yet for S3/C3/C6 or CAM gateway cells).

[Back to the platform index](./README.md).

## MCU boards

| Family | Board component type(s) | Engine | Runner | Language | Notes |
| --- | --- | --- | --- | --- | --- |
| `arduino_uno` | `openhw-arduino-uno`, `openhw-arduino-nano` | `avr8js` | `runners/avr-runner.ts` | C++ (Arduino sketch) | 5 V rail; Uno/Nano matchers share this family |
| `attiny85` | `openhw-attiny85` | `avr8js` | `runners/avr-runner.ts` | C++ | Routes to the AVR runner; no live ATtiny-specific verification recorded |
| `arduino_mega` | `openhw-arduino-mega` | `avr8js` | `runners/avr-runner.ts` | C++ | 5 V rail; full capability set |
| `rp2040` | `openhw-pico` | `pico-emu` | `runners/pico-runner.ts` | C++ | Pico (RP2040, M0+), `rp2040:rp2040:rpipico` |
| `rp2350` | `openhw-pico-2` | `pico-emu` | `runners/pico-runner.ts` | C++ | Pico 2 (M33); `attrs.arch=rv32` selects the Hazard3/RISC-V variant (`pico_2_rv32`) on the same bytes |
| `pico_w` | `openhw-pico-w` | `pico-emu` | `runners/pico-runner.ts` | C++ | CYW43; WiFi gateway + BLE HCI cells are opt-in |
| `pico_2_w` | `openhw-pico-2-w` | `pico-emu` | `runners/pico-runner.ts` | C++ | Pico 2 W (M33 + CYW43); RV32 variant proven for BLE GATT |
| `pico_eth` | `openhw-pico-eth` | `pico-emu` | `runners/pico-runner.ts` | C++ | W5500; `boardSpi` attr selects SPI0/SPI1 |
| `pico_2_eth` | `openhw-pico-2-eth` | `pico-emu` | `runners/pico-runner.ts` | C++ | W5500 on RP2350 |
| `esp32` | `openhw-esp32` (legacy hidden shell) | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | Xtensa DevKit shell on esp32sim (kept registered so saved circuits/fixtures resolve); merged-bin only, no MicroPython — see reconciliation note above |
| `esp32_cam` | `openhw-esp32-cam` | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | `esp32cam` preset: `ai-thinker-cam` board arg attaches the OV2640 SCCB/DVP model + kind-7 host still (fixed ~10 FPS, RGB565/YUV422 or host baseline JPEG); frame-content cells remain honest skips. No GPIO 21/22 or 25/26 on shell, so several peripherals are `ABSENT` |
| `esp32sc` | `openhw-esp32sc` | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | Classic esp32sim A/B board; same 40-pin map as `openhw-esp32` |
| `esp32s3` | `openhw-esp32s3` | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | Board arg `none`, ROM `c0ce0f33`, 240 MHz |
| `esp32c3` | `openhw-esp32c3` | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | Board arg `esp32c3`, ROM `19ac22e0`, 160 MHz |
| `esp32c6` | `openhw-esp32c6` | `esp32sim` | `runners/esp32sc-runner.ts` | C++ | Board arg `esp32c6`, ROM `788e1d38`, 160 MHz |
| `stm32f1` | `openhw-stm32-bluepill`, `openhw-stm32-maple-mini`, `openhw-stm32-nucleo-f103rb`, `openhw-stm32-gd32f103c8/cb/rb` | `stm32f1-emu` | `runners/stm32f1-runner.ts` | C++ | Matched glue+wasm pin refreshed 2026-11-29 |
| `stm32f4`, `stm32f401`, `stm32f411`, `stm32f407ve`, `stm32f429` | `openhw-stm32f4`, `openhw-stm32f401`, `openhw-stm32f411`, `openhw-stm32f407ve`, `openhw-stm32f429` | `stm32f4-emu` | `runners/stm32f4-runner.ts` | C++ | Per-family clock/chip flags from the engine `CHIPS` table; default `openhw-stm32f4` FQBN is `STMicroelectronics:stm32:Disco:pnum=DISCO_F407VG`, which joined the browser-compile gate as the 16th FQBN (2026-12-10, see [Browser compilation](../guides/browser-compile.md)) |
| `microbit_v2` | `openhw-microbit-v2` | `nrf52833-periph-wasm` | `runners/microbit-runner.ts` | C++ fixed `.bin` or MicroPython `main.py` | One pinned image per run; MicroPython REPL driven by the runner |
| `retro_8086`, `retro_8085`, `retro_8051`, `retro_6502`, `retro_z80`, `retro_rv32`, `retro` | `openhw-8086`, `openhw-8085`, `openhw-8051`, `openhw-6502`, `openhw-z80`, plus RV32/generic retro types | `8086emu` | `runners/retro-runner.ts` | Assembly (templates) | One multi-CPU WASM engine; PIC/DMA beyond polling are unproven |

## Raspberry Pi boards

| Family | Board component type | Default engine | Optional / fixed alternative | Notes |
| --- | --- | --- | --- | --- |
| `pi3` | `openhw-pi3` | Pyodide | `unkernel` via right-click **Engine** menu | Pi 3 B+; peripheral model or generic Linux profile |
| `rp4a` | `openhw-rp4a` (legacy alias `openhw-pi4`) | Pyodide | `unkernel` | Canonical Pi 4 B; `openhw-pi4` remains a backward-compatible alias in the registry, catalog, pin map and language resolver |
| `pi5` | `openhw-pi5` | Pyodide | `unkernel` | Pi 5; RP1-specific PWM/electrical profile |
| `rp4b` | `openhw-rp4b` | `sbc-emu` (fixed) | none | Distinct board identity: real AArch64 Linux from a 15 MB snapshot, no engine submenu |

### Pi engine resolution

`src/worker/boards-registry.ts:resolveBoardEngineRequest()` is the single
resolution point; `src/worker/execute.ts` instantiates the runner. There is
**no silent fallback** from unkernel.

| Family | `attrs.engine` requested | Engine that runs | Wired? |
| --- | --- | --- | --- |
| `pi3`, `rp4a`, `pi5` | absent or `pyodide` (default) | `pyodide` | Yes |
| `pi3`, `rp4a`, `pi5` | `unkernel` | `unkernel` | Yes — real Debian 13.7 aarch64 in WASM; needs JSPI |
| `rp4b` | fixed `sbc-emu` | `sbc-emu` | Yes |

The choice is stored on the component and survives save/load in
`diagram.json`. The `Console → Pi Console (<family>)` tabs are interactive for
all three engines: input goes through the existing `SERIAL_INPUT` worker
message with `targetBoardId`, never a second protocol. No output-only Pi engine
exists today.

## What the catalog does not say

- A catalog entry is not a proof of a peripheral: see
  [verification status](./verification.md) for cells and
  [known gaps](./known-gaps.md) for the unproven areas.
- `rp4a` and `rp4b` are both Pi 4 B identities but **different engines**; do not
  treat them as aliases of one another.
- Pi 3 and Pi 5 have no sbc-emu machine upstream (Pi 3 was never started; there
  is no BCM2712/RP1 model), so those boards stay Pyodide/unkernel.
- Board artwork/schematic symbols are maintained by the UI/component lane;
  report UI-side issues rather than taking over those files.

[Back to the platform index](./README.md).
