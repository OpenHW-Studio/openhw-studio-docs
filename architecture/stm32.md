# STM32 Emulation Architecture

> **Status (2026-12-10): the Renode/`STM32SimulatorBridge` design described
> in earlier revisions of this page was never the shipping architecture and
> is removed.** There is no `renodeRunner.js`, no `.resc`/`.repl` machine,
> no Renode TCP UART server and no shim-injected `>GPIO:PA5:1<` protocol in
> the current tree (there is no `src/stm32/` module in the backend).

## Current architecture

STM32 boards run in the browser worker on the owner WASM engines:

| Family | Boards | Engine | Runner |
| --- | --- | --- | --- |
| `stm32f1` (+ maple/nucleo/gd32 variants) | `openhw-stm32-bluepill`, `-maple-mini`, `-nucleo-f103rb`, `-gd32f103c8/cb/rb`, F103CB/RC shells | `stm32f1-emu` | `src/worker/runners/stm32f1-runner.ts` |
| `stm32f4`, `stm32f401`, `stm32f411`, `stm32f407ve`, `stm32f429` | `openhw-stm32f4` (default FQBN `DISCO_F407VG`), `-f401`, `-f411`, `-f407ve`, `-f429` | `stm32f4-emu` | `src/worker/runners/stm32f4-runner.ts` |

- Wiring is engine-callback based (GPIO/UART/SPI/I2C taps in the runner),
  not serial-frame shim injection. The F4 runner enables the engine TB
  clock (`tb: true`, `tbMinRun: 600`) with SysTick-paced fine stepping for
  DHT transactions (proven 2026-12-10 in runner comments).
- Firmware comes from the browser compiler for the three packed FQBNs
  (Blue Pill F103C8, Nucleo_F411RE, DISCO_F407VG — see
  [Browser compilation](../guides/browser-compile.md)) or from the backend
  compiler fallback for other variants.
- ESP32-STYLE pin naming still applies at the shell level (PA/PB/PC pins in
  manifests), but events travel as typed runner callbacks, not UART frames.

See [Board catalog](../platform/board-catalog.md),
[Known gaps](../platform/known-gaps.md) and
[Engine bytes](../platform/engine-bytes.md). The Renode plan that preceded
this is preserved in git history and in [`esp and stm32.md`]<(../esp and stm32.md)>
(stubbed, superseded).
