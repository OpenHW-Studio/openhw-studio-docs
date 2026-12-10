# Performance and benchmark facts

All numbers below are **dated measurements on a shared host**, not guarantees.
Where a source explicitly says a number is noisy or not a ranking, that caveat
is preserved. Ratios are `guest time / wall time` unless stated otherwise:
`1.0` means real time.

[Back to the platform index](./README.md).

## STM32F1 / STM32F4: the ~1x guest-time loop

Target: a compute-bound guest advances **>= 0.95 guest-seconds per 1.0
wall-second**, measured with a fixed instruction budget in a real browser cell.
Guest `millis()` still advances from retired instructions through the runner's
step counter; no assertion was weakened. Source:
`OpenHW-studio-frontend/docs/speed-loop.md` (2026-11-28/29).

| Change | Effect |
| --- | --- |
| F4 benchmark shape A/B | The ordinary counted `for` loop was declined by the translator (0.398). Owner commit `2308b43` added `Item::CmpW` and enclosing-loop latch handling; with the ordinary `forup` default the engine translated the loop. `dowhile` remains an A/B shape via `F4_BENCH_SHAPE` |
| F1 runner budget/cap | The ceiling was the runner's 50K instr/ms rate, not the engine (72 MHz guest cannot exceed 50/72 ≈ 0.69x). Raised in steps to **500K instr/ms and a 10M-per-tick cap** on both runners |
| Closed-loop pace controller | Runner-local wall/sim anchor computes `budget = max(0, 500K*deltaMs + gain*errMs*instrPerGuestMs)`, with `errMs = wall*speed - (getSimulatedTimeMs() - simAnchor)` and a 5 s rebase. F4 gain 0.5 / cap 60M; F1 gain 1.0 / cap 20M. The shared base governor is unchanged and still caps sustained guest time at `speed × wall` |

### Measured ratios

| Setting / window | F4 | F1 | Caveat |
| --- | --- | --- | --- |
| Seven clean single runs at 500K/10M | 1.099 / 0.967 / 1.235 / 1.031 / 1.036 / 0.981 / **1.112** | 1.035 / 1.058 / 1.062 / 1.032 / 1.036 / 1.034 / **1.029** | All >= 0.95 at this point in the loop |
| Ten runs **before** the closed-loop controller | min 0.849 / median 0.990 / max 1.141 (2 timeouts) | min 1.027 / median 1.063 / max 1.072 (2 timeouts) | Shared host |
| After the final controller, 6–12 concurrent CPU-bound compiler jobs | min 0.823 / median 0.946 / max 1.065 | min 0.828 / median 0.903 / max 1.081 | Host load 8–16; dips are CPU starvation, not an engine counter |
| Quieter window, same controller | min 0.874 / median 0.954 (5 runs) | min 0.998 / median 1.022 (6 runs) | Reported alongside the loaded numbers, not instead of them |

`tbStats.translated` counts translated **instructions** (~8.1 M per run), not
module rebuilds: translation is healthy even when a run dips. When the worker
is descheduled for 300–500 ms no instruction-based guest clock can advance, and
a larger budget cannot recover time that was never available. Short benchmark
windows can finish slightly above 1.0 because the wall governor's 120 ms brake
has not engaged yet. `scripts/check-single-run-stability.mjs` runs 10 independent
pages and reports min/median/max (committed thresholds 0.8/0.9; stricter 0.9/0.97
are available via env).

## esp32sim: per-chip numbers

From `sperte/esp32sim/OPENHW_INTEGRATION.md` §10–§13. These are **unpaced
direct-ABI runs on one host**, not browser wall-clock pacing; the upstream
worker deliberately paces to real time. The spread between two runs of the same
chip is measured variability, **not** a chip ranking.

### Component run (stops at `COMP-DONE`; includes one-off driver setup)

| Chip | Emulated s | Wall ms | Instructions | MIPS | Guest/wall |
| --- | ---: | ---: | ---: | ---: | ---: |
| S3 | 0.133 | 1,318.4 | 5,203,469 | 3.95 | 0.10 |
| C3 | 0.138 | 440.9 | 22,000,000 | 49.89 | 0.31 |
| C6 | 0.138 | 263.0 | 22,000,000 | 83.65 | 0.52 |

### Fixed windows, two runs per chip

| Chip | Window | Run | Emulated s | Wall ms | MIPS | Guest/wall |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| S3 | emulated 3 s | 1 / 2 | 3.000 / 3.000 | 477.5 / 343.4 | 8.99 / 12.51 | 6.283 / 8.735 |
| S3 | wall ~3 s | 1 / 2 | 22.025 / 11.017 | 3,456.4 / 3,230.9 | 4.78 / 3.09 | 6.372 / 3.410 |
| C3 | emulated 3 s | 1 / 2 | 3.000 / 3.000 | 3,095.4 / 2,382.3 | 155.07 / 201.49 | 0.969 / 1.259 |
| C3 | wall ~3 s | 1 / 2 | 8.175 / 7.394 | 3,000.0 / 3,001.2 | 436.00 / 394.18 | 2.725 / 2.464 |
| C6 | emulated 3 s | 1 / 2 | 3.000 / 3.000 | 477.5 / 398.0 | 1,005.30 / 1,205.99 | 6.283 / 7.537 |
| C6 | wall ~3 s | 1 / 2 | 24.488 / 16.137 | 3,000.3 / 3,000.6 | 1,305.86 / 860.48 | 8.162 / 5.378 |

A 1 M-cycle slice can overshoot a wall target, which is why a "wall ~3 s" run
ends with far more emulated time on C6 than on S3. The worker's own boot proof
reported `speed` (emulated s / wall s) of **0.9997 (S3), 0.9999 (C3), 1.0011
(C6)**, with an earlier C3 pacing window of 0.890–1.089 — those telemetry
values are not controlled benchmarks either.

### Radio runs (selected guest/wall ratios)

| Chip | WiFi component | WiFi emulated 3 s | BLE server (connect/read/write) |
| --- | ---: | ---: | ---: |
| S3 | 0.50 | 0.57 | 0.87 |
| C3 | 1.70 | 2.04 | 0.87 |
| C6 | 2.44 | 3.33 | 0.87 |

WiFi uses a local HTTP relay, BLE an emulator virtual controller/peer. No RF,
QoS or external-network claim is made. S31 and P4+C6 association/DHCP are green
but their pinned guests open no TCP/UDP socket, so app-level NAT is **not
claimed**; BLE returns `unsupported on this chip` on both.

### Frontend A/B contrast

> **Superseded 2026-12-10:** `esp32-emu` was retired; both shells now boot on
> esp32sim, so this A/B is a historical sample only, not a current
> comparison. At retirement the merged tree measured the classic
> `openhw-esp32` delay sketch at 1.004x guest/wall at the 1x setting and
> `openhw-esp32-cam` at 1.645x at 2x (82.3% of setting) on esp32sim.

Pre-retirement `esp32sc-vs-esp32.spec.js` compared the same sketch on both
engines. One clean run: `openhw-esp32sc` needle at 4,547 ms wall, guest/wall
**0.945**; `openhw-esp32` (esp32-emu) at 5,458 ms, guest/wall **2.607** —
esp32-emu fast-forwards `delay()` idle time, so its ratio can exceed 1. Earlier
runs on the same host measured 14,282 ms / 0.998 and 4,506 ms / 0.732. Treat
the pair as one A/B sample, not a leaderboard.

### Pico: fused-loop JIT and speed-aware budget

The Pico runner now loads the closed-form fused-loop JIT wasm
(`70cab181`, pico-emu mirror of `fix/pico-2x`) with `_picoemu_set_jit(1)`
where available, and caps the per-tick budget speed-aware: the flat
2.5M-instruction cap held a 2x-paced M0+ guest to ~1.5625x, so the cap now
scales with the speed setting (`c2f81f27`; delay-sketch trueRate
1.55 → 2.00 at 2x). Absolute ratios remain host-dependent dated
measurements, not guarantees.

## rp4b (sbc-emu): snapshot boot optimisation

Measured in `OpenHW-studio-frontend/docs/sbc-emu-rp4b.md` (2026-11-29), twice
each with the same spec and a warm no-HMR server:

| Run | Boot to guest needle | Guest/wall | Insns/s |
| --- | ---: | ---: | ---: |
| Before 1 / 2 | 4,708 / 8,006 ms | 2.635 / 2.584 | 662.67 / 659.93 MIPS |
| After 1 / 2 | 3,643 / 4,124 ms | 2.648 / 2.679 | 659.57 / 660.21 MIPS |

Average boot fell from ~6.4 s to ~3.9 s; guest/wall and MIPS are unchanged
within noise. The boot path now fetches only WASM + snapshot; the 32 MiB SD
image is read lazily via a synchronous XHR on first guest disk access;
`sbc_now_ns()` is sampled only with the 2 s stats line; tick interval moved
8 → 12 ms. No snapshot shrink was needed. The matrix records a separate run
with `RP4B_BOOT_MS=4210` to the guest's own `RP4B_BOOT_OK` (a resumed machine,
not a cold boot). Upstream sbc-emu quotes a Pi OS cold boot of 313 s interpreted
vs 160 s with its WASM JIT; the snapshot avoids that entirely.

## Pyodide Pi boards: virtual time, not a clock

| Engine | What the ratio means |
| --- | --- |
| Pyodide (Pi 3 / rp4a / Pi 5) | `time.sleep()`, `time.monotonic()` and `asyncio.sleep()` advance an in-process virtual millisecond clock instantly. Time is fast-forwarded; `guest/wall` is a **model parameter**, not a measurement of real-time execution. There is no instruction emulation |
| sbc-emu (rp4b) | A real guest kernel clock paces the wall; `guestPerWall ≈ 2.67` over a 2.5 s sample comes from fast-forwarding while idle, with brief ~660 MIPS bursts at restore and ~1 MIPS at an idle shell |
| unkernel (Pi slots) | Real guest kernel with JSPI; no throughput target is claimed in the docs |

[Back to the platform index](./README.md).
