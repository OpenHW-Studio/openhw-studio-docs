# Engine bytes: pinning and refresh

Every board engine runs on **bytes**, and every byte exists in two places:

| Side | Where | Owner | How fast it moves |
| --- | --- | --- | --- |
| **Repo-pinned snapshot** | `src/engines/<engine>/`, the runtime mirror `public/vendor/board-engines/<engine>/`, and `public/wasm/*.wasm` / `public/firmware/*` | This repository (committed) | Only when a human refreshes it on purpose |
| **Owner build** | The owner's checkout outside this repo (`~/Documents/rp2350/Pico-emu`, `~/Documents/esp32 emu`, `~/Documents/stm32 F4`, `~/Documents/stm32 emu blue pill`, `~/Documents/microbit-v2`, `~/Documents/8086`) | The engine owner | Continuously while CPU work is in flight |

**The repo-pinned snapshot is the deploy artifact.** Vite dev, `npm run build`
(`dist/assets/*`), the Docker/CI container and the `/vendor/board-engines/…`
runtime fallback all read the same committed files. An alias to an owner path
is a hard build failure in CI, which checks out only this repo and
`openhw-studio-emulator`.

[Back to the platform index](./README.md).

## Why a matched set matters

The glue resolves its wasm relative to itself
(`new URL('<engine>_bg.wasm', import.meta.url)`) and the facade calls wasm
exports by name. Mixing a **new wasm with old glue** (or the reverse) either
fails `WebAssembly.instantiate` on a missing export or, worse, instantiates and
then silently misbehaves: lost edge timestamps, a stuck peripheral, a cell
that measures the wrong thing.

Recorded example: on 2026-10-20 the app was resolving a stale npm `stm32f1-emu`
build instead of the owner's, which turned the SoftSerial RX loopback and I2C
RTC cells red — a packaging bug that looked like an engine bug. The matched F1
pair was adopted on 2026-11-29.

## The check tool

`npm run check:engine-bytes` runs
`OpenHW-studio-frontend/scripts/check-engine-bytes.mjs`. It compares committed
bytes with the owner folder **as it is right now** and prints
`engine | pinned (md5) | owner (md5 or MISSING) | verdict`.

| Verdict | Meaning | Failure? |
| --- | --- | --- |
| `SAME` | Pinned and owner bytes are identical | No |
| `DIFFERENT` | Both exist, hashes differ (the owner rebuilt) | No — information |
| `MISMATCHED PAIR` | Glue and wasm changed inconsistently | No, but this is the dangerous state: never hand-copy from it |
| `NOT BUILT` | Owner folder exists but has no build output | No — information |
| `MISSING` | The **repo-pinned** file is absent/unreadable | **Yes** — repo side broken |
| `MIRROR DRIFT` | A repo copy of the same byte set drifted from its pinned primary | **Yes** — repo side broken |
| `OWNER ABSENT` | Owner checkout not on this machine (normal on CI) | No |
| `N/A (no owner)` | Pure-JS npm engine (AVR) or repo-only artefact (OpenHW Pico fork) | No |

Rules: the tool is **READ ONLY**; it checks every committed copy of a byte, not
just the primary; it degrades gracefully when owner folders are absent; and it
exits non-zero **only** when the repo side is broken. Options: `--json`,
`--verbose`, `--repo-only` (the CI form). The engine list and paths are data at
the top of the script, so adding an engine is one entry.

## Engine byte ledger (measured 2026-10-20 to 2026-11-29; reconciled 2026-12-10)

Hashes are abbreviated (md5 unless SHA-256 is stated). The owner column is a
**snapshot**: re-run the tool before trusting it.

> **2026-12-10 reconciliation** (`check-engine-bytes --repo-only`, repo side
> OK, 27 pinned files): the `esp32-emu` row below is **removed** — that
> engine was retired and its SAB pair, `esp_engine_wasm.wasm` and npm dep
> deleted; every ESP32 board runs `esp32sim`. Re-measured md5s superseding
> the November values in the table: `pico-emu` glue `280ab74a` + wasm
> `c7a1d866` (closed-form fused-loop JIT build); `esp32sim` bridge
> `3482123e`, mask ROMs classic `7e333256` / S3 `a434a588` / C3 `e065169f` /
> C6 `840380b5`; `stm32f1-emu` wasm `42220537` (glue/facades unchanged);
> `stm32f4-emu` glue `de9e63ea` + wasm `8c964d5a` + facades
> `5c11a5ce`/`1f36d0ed`; `nrf52833-periph-wasm` glue `5ba8007f` + wasm
> `ec355ec4`; `sbc-emu` wasm `04464be4`, snapshot `843fa327`, SD `b27edc04`
> (md5). `src/engines/esp32-emu/` now contains only a `README.md` tombstone.

| Engine / families | Pinned bytes (repo) | Owner state at last check | Verdict / note |
| --- | --- | --- | --- |
| `avr8js` (Uno, Nano, Mega, ATtiny85) | `node_modules/avr8js` 0.21.0, locked by `package-lock.json` | — | `N/A (no owner)` — pure JS, the package *is* the engine |
| `pico-emu` (Pico, Pico 2, W variants, ETH) | `src/engines/pico-emu/` glue `74392172` + wasm `c29ee528` | Same pair | `SAME` (2026-11-28, RV32 SIO GPIO map fix). One matched `./build_wasm.sh` run copied to all mirrors; owner `ctest` 509/509 |
| Pico OpenHW fork | `public/wasm/picoemu-fork.wasm.wasm` `863559a3` | — | `N/A (no owner)` — deliberately not the owner bytes |
| ~~`esp32-emu` (ESP32, ESP32-CAM)~~ **RETIRED 2026-12-10** | Deleted: `src/engines/esp32-emu/dist/sab/` + `public/wasm/esp_engine_wasm.wasm` removed; only `src/engines/esp32-emu/README.md` remains | — | All ESP32 boards route to `esp32sim` (`execute.ts` → `Esp32ScRunner`); the check tool's esp32-emu entries were removed with the engine. November hashes (`3c5c1866`/`4afe24dd`/`d6d17d79`) are history only |
| `esp32sim` (`openhw-esp32sc`, S3/C3/C6) | bridge wasm md5 `8b65797d`, SHA-256 `c4a02c870cfab4e37686cd42989d10d249c532911f52405bdf4a9604a0043a67`, copied to `src/engines/esp32sim/`, `public/vendor/board-engines/esp32sim/`, `public/wasm/`; mask ROMs in `public/firmware/`: classic `920b7063`, S3 `c0ce0f33`, C3 `19ac22e0`, C6 `788e1d38` | Byte-identical clone build | `SAME` — one ABI for GPIO/I2C/SPI/PWM/ADC/I2S; clocks 240 MHz (classic/S3) or 160 MHz (C3/C6); gateway frame relay is opt-in and off by default |
| `stm32f1-emu` (Blue Pill, Maple, Nucleo, GD32) | `src/engines/stm32f1-emu/pkg/` glue `43c24f16` + wasm `641abe52` + facades `091a0746`/`f2cff22c` | Same matched pair | `SAME` — refreshed 2026-11-29; glue last changed at owner `1e2658b`, wasm rebuilt with it at `6f22bd7` |
| `stm32f4-emu` (F4 family: F401/407/411/429/F4 boards) | `src/engines/stm32f4-emu/` + `public/vendor/board-engines/stm32f4-emu/site/` + `public/wasm/stm32_periph_wasm_bg.wasm`: glue `5df75c9a` + wasm `eaa153aa` + facades `3dcca2e2`/`1f36d0ed` + loader `abd3334f` | Same | `SAME` — owner build refreshed 2026-11-28 (CMP.W + enclosing-loop TB); runner enables `tb: true`, `tbMinRun: 600`. F1 boards use the separate `stm32f1-emu` engine above |
| `nrf52833-periph-wasm` (micro:bit v2) | `public/vendor/board-engines/microbit/` + `public/wasm/nrf52833_periph_wasm_bg.wasm`: glue `112f7ab3` + wasm `d5a0e574` | Same | `SAME`. MicroPython `.hex` is a firmware image, not an engine pair |
| `8086emu` (retro family) | `public/vendor/board-engines/8086emu/multi_cpu_emu.js` `9832e032` + `public/wasm/multi_cpu_emu_bg.wasm` `fa53c0f2` | Same | `SAME` — also byte-equal to npm `8086emu@1.5.1` |
| `pyodide` (Pi 3 / rp4a / Pi 5) | `src/engines/pyodide/` + `public/vendor/board-engines/pyodide/` mirror the owner's `sperte/rpi-pyodide` sources; the Pyodide runtime is loaded through `importEngine`, not vendored | Owner `sperte/rpi-pyodide` | No owner-folder md5 verdict — engine provenance is in `src/engines/pyodide/README.md`; `FIDELITY.md` and `LIBRARIES.md` describe the model |
| `sbc-emu` (rp4b) | `src/engines/sbc-emu/`: WASM SHA-256 `2eeef979…`, snapshot `70289434…`, 32 MiB SD `bdc82019…`; mirrored into `public/vendor/board-engines/sbc-emu/` and `public/wasm/sbc-emu/` | Owner `sperte/sbc-emu` clone `7ea9187` adds generic I2C/SPI/edge/UART exports | Byte-matched; BSD-3/GPL provenance in `PROVENANCE.md` |
| `unkernel` (Pi slots, opt-in) | `public/wasm/unkernel/{unkernel.wasm 10,137,096 B, SHA-256 355ae495…; debian.erofs 77,781,600 B, 8956515f…; debian-py.kwsparse.gz 18,486,421 B, 17d7643e…}` + `public/vendor/board-engines/unkernel/sdk/` | Owner `sperte/unkernel` spike `d633e65` | ~106 MB committed; HTTP Range reads for erofs; SHA-256 and build commands in `PROVENANCE.md` |

Where dev, build and deploy resolve each alias is documented in
`OpenHW-studio-frontend/vite.config.js` (`resolve.alias`) and
`src/worker/runners/arm-runner-base.ts` (`importEngine`, with the
`/vendor/board-engines/…` runtime fallback). Flipping local folders to npm
packages is a root swap in those two places, never a rewrite across runners.

## Refresh recipe

1. **Refresh only from a STABLE owner build.** Owner folders are rebuilt every
   few minutes; a folder mid-rebuild has a new wasm and stale glue. If the
   owner tree is dirty, prefer the committed build (`git -C "$OWNER" show
   HEAD:…`) or wait.
2. **Always take glue + wasm (+ facade) from ONE build.** Copy the whole set in
   one go into `src/engines/<engine>/` **and** every mirror
   (`public/vendor/board-engines/<engine>/`, `public/wasm/*.wasm`). Never mix an
   npm wasm with a folder glue, or the reverse.
3. **Run the check before and after** (`npm run check:engine-bytes`). `MISMATCHED
   PAIR` means: do not copy anything out of that folder.
4. **Re-run that engine's cells.** A refreshed engine with no re-run cell is an
   unverified engine.
5. Record the new hashes in `src/engines/<engine>/README.md`, in the frontend's
   `matrix.md` engine-byte table and in this ledger.

```sh
# 0. where am I?
npm run check:engine-bytes                      # BEFORE

# 1. the owner's build must be CLEAN and STABLE
git -C "$OWNER" status --porcelain              # empty == stable
ls -la "$OWNER"/<build-dir>                     # glue + wasm share an mtime

# 2. copy the WHOLE set (glue + wasm + facade) into src/engines/<engine>/
#    and the runtime mirrors in public/

# 3. prove it
npm run check:engine-bytes                      # AFTER: no MIRROR DRIFT
npm run build && git checkout -- public/version.json
npx vitest run

# 4. re-run this engine's e2e (see developer guide for serial rules)
npx playwright test tests/e2e/<engine>-*.spec.js --workers=1
```

### What the verdict tells you to do next

| Verdict | Next action |
| --- | --- |
| `SAME` | Nothing — the repo snapshot is the owner's current build |
| `DIFFERENT` | Nothing yet; when the owner says a new build landed, refresh the WHOLE set |
| `MISMATCHED PAIR` | Do not copy: the owner is mid-rebuild. Ask for a stable build |
| `NOT BUILT` | Keep the repo snapshot; it is the only thing that runs |
| `OWNER ABSENT` | Normal on CI; nothing to do |
| `MISSING` / `MIRROR DRIFT` | Fix the repo side before shipping |

[Back to the platform index](./README.md).
