---
title: Browser compilation (16 FQBNs)
description: Which boards compile in the browser with no backend round-trip, how the gate works, and when the backend compiler is used instead.
outline: deep
---

# Browser Compilation

Since the wasm-compiler packs landed, the simulator can compile sketches
**in the browser** (clang/lld in a Web Worker, `arduino-compiler-wasm`) for
16 board FQBNs. Everything else — and any library that is not packed for
that exact board — falls back to the backend compiler
(`openhw-studio-backend`, `POST /api/compile`) with the reason shown; a
failed browser compile is never silently reported as success.

Code: `OpenHW-studio-frontend/src/compile/browserSupport.js`
(`BROWSER_COMPILE_FQBNS`, `checkBrowserSupport`), `browserCompile.js`,
`compileClient.js` (`compileCode`).

## The 16 browser FQBNs

| Family | FQBNs |
| --- | --- |
| AVR | `arduino:avr:uno`, `arduino:avr:nano:cpu=atmega328old`, `arduino:avr:mega:cpu=atmega2560`, `arduino:avr:leonardo` |
| RP2040/RP2350 | `rp2040:rp2040:rpipico`, `rp2040:rp2040:rpipicow`, `rp2040:rp2040:rpipico2`, `rp2040:rp2040:rpipico2w`, `rp2040:rp2040:rpipico2:arch=riscv` |
| STM32F1 | `STMicroelectronics:stm32:GenF1:pnum=BLUEPILL_F103C8` |
| STM32F4 | `STMicroelectronics:stm32:Nucleo_64:pnum=NUCLEO_F411RE`, `STMicroelectronics:stm32:Disco:pnum=DISCO_F407VG` |
| ESP32 | `esp32:esp32:esp32`, `esp32:esp32:esp32s3`, `esp32:esp32:esp32c3`, `esp32:esp32:esp32c6` |

`DISCO_F407VG` (STM32F407G-DISC1 Discovery) was the **16th** FQBN added to
the browser gate (frontend `375e5da5`, pack in
`/home/danish1075/Pictures/wasm-compiler` on the `fix/disco-pack` branch at
verification time). Verified end-to-end against the worktree assets:
`compileSource=browser`, no fallback, ~3.2 s total, artifact `bin`, booting
on stm32f4-emu with serial proof. The board shell is `openhw-stm32f4`
(default FQBN above, `simulatorConstants.js`).

## How the gate works

1. **FQBN gate.** `checkBrowserSupport(fqbn)` must pass: the exact FQBN
   string is in the frozen 16-entry list. Anything else throws
   `BrowserCompileError(E_BROWSER_UNSUPPORTED_FQBN)` → backend fallback.
2. **Pack gate.** The board must have a verified core pack in the compiler
   registry manifests (`/manifests/fqbns.json`, `board-runtime.json`,
   `libraries-index.json`, `core-libraries.json`, fetched per
   `loadCompilerRegistry()`), with `repoPath`, `sha256` and `bytes`.
   RP2040 packs are layered (delta pack referencing the family pack carrying
   `Arduino.h`); the layers are forwarded verbatim or every RP2040 browser
   compile dies on the missing core headers.
3. **Library gate.** Every library in the sketch's `libraries.txt` must
   resolve to a **packed** catalog row for that exact board (catalog rows
   plus family `extensions` — core-bundled libraries such as RP2040
   WiFi/lwIP_CYW43 and ESP32 HTTPClient). An uploaded ZIP with the same
   name shadows the catalog row. A versioned request
   (`name@version`) must match a packed pack version, or the backend ZIP is
   fetched and used as an upload; otherwise the compile fails with
   `E_BROWSER_UNSUPPORTED_LIBRARY` and falls back.
4. **Modes.** `buildBrowserConfig` maps family → worker mode
   (`generic-avr`, `generic-rp2040`, `stm32`, `esp32`) and ESP32 arch →
   toolchain triple (`xtensa-esp-elf` for classic/S3, `riscv32-esp-elf` for
   C3/C6).

`compileCode` logs which path ran (`compileSource=browser|backend`) and
surfaces the fallback reason in the UI; `agent.compile` returns the same
fields to the AI Agent.

## Relation to the backend compiler

The backend compiler (Express + isolated `arduino-cli` workspaces, weighted
queue — see [Compiler Backend](../architecture/compiler-backend.md) and
[Compilation Caching](../architecture/compilation-caching.md)) remains the
path for non-packed FQBNs (e.g. most STM32F1/F4 variants other than Blue
Pill / Nucleo-F411RE / DISCO-F407VG, Pico W6300, GD32 aliases compiled as
their closest F103 part) and for unpacked libraries. Local dev uses
`:5000` (`http://localhost:5000/api`, health
`http://localhost:5000/api/health`); some older pages say `:5001` — that is
the env-configurable default in older frontend READMEs, not a second
compiler.
