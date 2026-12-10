# STM32 + Renode — Implementation Plan

> **Status (2026-12-10): superseded — do not implement.** This was a plan to
> mirror the (itself retired) QEMU ESP32 backend with a Renode STM32
> backend, `BackendProxyRunner` routing and injected shim headers. None of
> those files exist in the current tree, and the shipped architecture went
> the other way: in-browser WASM engines in the simulation worker.

## What shipped instead

- **ESP32:** esp32sim bridge WASM via `Esp32ScRunner`
  (`src/worker/runners/esp32sc-runner.ts`); every `esp32*` board routes
  there — see [ESP32 Architecture](./architecture/esp32.md) and the
  [board catalog](./platform/board-catalog.md).
- **STM32:** `stm32f1-emu` / `stm32f4-emu` WASM via
  `stm32f1-runner.ts` / `stm32f4-runner.ts` — see
  [STM32 Architecture](./architecture/stm32.md).
- **Compilation:** 16 FQBNs compile in the browser (including
  `DISCO_F407VG`); the rest fall back to the backend compiler — see
  [Browser compilation](./guides/browser-compile.md) and
  [Compiler Backend](./architecture/compiler-backend.md).

The full Renode plan (shim headers, `renodeRunner.js`, file-by-file steps)
is preserved in this file's git history for reference only.
