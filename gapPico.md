# gapPico.md — pico-emu@1.0.3 integration gaps (owner fills in)

> **Reconciliation note (2026-12-10):** the Pico W BLE item below is no
> longer deferred — Pico W / Pico 2 W BLE is wired (8 cells green together:
> internal/external GATT, real-Bumble advertising, fake-controller and
> internal-room cells; see [Verification](./platform/verification.md)).
> The runner now loads the closed-form fused-loop JIT wasm (Dec 2026
> mirror, with `_picoemu_set_jit(1)` where available) and a speed-aware
> per-tick budget cap. The 2026-10-02 probe notes below are history;
> re-derive current gaps from `matrix.md` + [Known gaps](./platform/known-gaps.md).

Probed 2026-10-02: `pico-emu@1.0.3` (`picoemu.wasm.js` Emscripten, `_picoemu_*` × ~90).
Verified live: init/step/load_uf2/load_elf/write_uart/read_uart/set_gpio/get_gpio_out/is_halted/set_clock,
2× Module instances isolated, hello_world.uf2 boots (37B UART), micropython_rp2040.uf2 REPL works
(`print(1+2)` → `3`).

## What the runner needs (OpenHW side implements)

- [ ] Decide UF2 source for Arduino sketches: arduino-pico core in compiler image?
      Dockerfile.compiler already installs `rp2040:rp2040` core — confirm it emits `.uf2`.
- [ ] Decide micropython UF2 distribution: bundle `micropython_rp2040.uf2` (~650K)
      in frontend `public/firmware/` or fetch from backend `/compile/pico/micropython-uf2`?
- [ ] Confirm ADC pin mapping GP26/27/28 + PWM slice mapping for runner GPIO bridge.
- [ ] Confirm 2nd UART (uart1) pins used by default Arduino Serial1 config.
- [x] WiFi (CYW43): `_picoemu_wifi_enable(0)` stub-mode wired this change for
      Pico W / Pico 2 W (`openhw-pico-w`, `openhw-pico-2-w`, FQBN rpipicow/
      rpipico2w) + `wirelessMode` attr. Fake DHCP/DNS in-emulator; live
      gateway socket (`--gateway` path) stays deferred.
- [x] Ethernet (W5500): `_picoemu_board_eth(1, live=0, spi)` wired this change
      for `openhw-pico-eth` / `openhw-pico-2-eth` (FQBN wiznet_5500_evb_pico[_2],
      CSn17/RSTn20/INTn21, `boardSpi` attr 0/1). Live proxy socket
      (`--board-live`/`--net-w5500`) stays deferred.
- [x] BLE: wired since this probe — HCI bridged to the unified gateway/Bumble (see reconciliation note above; external GATT uses the engine's static host-side DB, handles `0x0011`/`0x0012`).
- [ ] W6300 (pico-w6300): package board exists but arduino-pico has NO W6300
      board entry (only W5500 `wiznet_5500_evb_pico[_2]`) — no compile target,
      so no `openhw-pico-w6300` shell. Needs core support or custom FQBN.

## Package gaps (needs package author or workaround)

- [ ] No TypeScript types: `main: picoemu.wasm.js` has no `.d.ts`. Runner uses
      `any`-typed dynamic import (fine), but confirm `_picoemu_*` names are stable API.
- [ ] Multi-instance: verified 2× `Module()` isolated. Threads build
      (`picoemu.wasm.threads.js`) untested — runner uses single-thread build only.
- [ ] `_picoemu_load_elf` exists but CLI only accepts `.uf2`. Confirm ELF load path
      works for arduino-pico `.elf` (runner probes: UF2 first, ELF fallback).
- [ ] No `.bin/.hex` support — arduino-cli must output `.uf2`/`.elf` (it does).

## Wiring checklist (runner implements, no gaps)

`_picoemu_init(arch)` → `_malloc` + `HEAPU8.set` + `_picoemu_load_uf2/_load_elf` →
`_picoemu_reset` → loop `_picoemu_step(n)` + drain `_picoemu_read_uart(0)` →
`_picoemu_write_uart(b)` RX, `_picoemu_set_gpio/_get_gpio_out` GPIO,
`_picoemu_is_halted` stop, `_picoemu_get_core_state` pc/sp.
