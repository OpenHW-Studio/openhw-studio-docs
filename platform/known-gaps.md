# Known gaps and limitations

A gap is either **ABSENT** (the hardware/engine does not have it), **NONE**
(the capability exists but no cell proves it), **PARTIAL**, or **BLOCKED** on an
upstream C ABI. This page records the load-bearing ones as of **2026-11-29**,
reconciled **2026-12-10** (esp32-emu retired → all ESP32 on esp32sim; Pico
fused-loop JIT; F4 TB-clock/DHT fine-stepping — see inline notes).
Full per-board detail stays in `OpenHW-studio-frontend/matrix.md`
(its pre-retirement esp32-emu rows are dated history, not current routing).

[Back to the platform index](./README.md).

## Model boundaries

| Area | Status | Exact limit |
| --- | --- | --- |
| Pyodide Pi 3 / rp4a / Pi 5 | **ABSENT** | No Linux kernel, no ARM CPU, no boot firmware, no real device tree blob and no C device drivers. `config`/`sysfs`/device tree are small deterministic models on the Pyodide FS. Time is virtual: `time.sleep()` advances an in-process clock instantly; threads and IRQs are cooperative callbacks, not OS preemption |
| unkernel on Pi slots | **PARTIAL** | A **generic aarch64 Linux profile** in a Pi board slot, not an emulated BCM2837/BCM2711/BCM2712/RP1 SoC. No device tree, VC4/DRM, RPi OS line numbering, IRQ edge timing, I2C clock stretching or electrical timing. Guest line *N* maps to board GPIO *N* on a synthetic 32-line gpiochip |
| unkernel host hooks | **PARTIAL** | Five SDK hooks exist (GPIO, I2C, SPI, PWM, ADC); only **GPIO** is bridged to host component models. The others work with default chardev behaviour. `gpiozero` 1.6.2 in Debian trixie has no gpiod pin factory (`BadPinFactory`) — use `gpiod` directly |
| unkernel runtime cost | **LIMIT** | ~106 MB committed assets (10.1 MB kernel, 77.8 MB erofs distro, 18.5 MB prepared disk, ~1.5 MB SDK); the worker needs JSPI and refuses to boot without it. A guest process releases GPIO lines on exit, so a script must hold a line while telemetry is sampled |
| sbc-emu boards | **LIMIT** | Only Pi 4 B (`rp4b`) has host hooks. Pi 3 was never started upstream; there is no BCM2712/RP1 Pi 5 machine, no firmware/DTB/snapshot. Orange Pi, Tinker Board, Jetson and ESP32-S31 were evaluated and not added (no host hooks / experimental browser build / different ISA) |
| Sbc-emu guest persistence | **BLOCKED** | A 32 MiB FAT SD image is pinned and readable, but upstream `a881bf5` exports `sbc_restore` with **no `sbc_save` and no overlay dumper**; `WebDisk.overlay()` is private. Guest writes stay in the in-memory overlay and do not survive a worker restart |
| Pyodide / unkernel file persistence | **LIMIT** | Pyodide keeps files on its in-memory FS; unkernel's prepared data disk is memory-only. Nothing is written to the host disk outside the test harness |

## BLE / GATT status per chip

| Board / chip | Status | What is actually proven |
| --- | --- | --- |
| Pico W / Pico 2 W (`pico-emu`) | **PASS** | HCI bridged to the unified gateway/Bumble (`:9544`/`:9545`); real external-central ATT read/write on both boards (`CENTRAL_READ1:5069636f2d656d`, `WRITE:aabbccdd`, `READ2:aabbccdd`); internal GATT cell and internal BLE room cell also green. The external GATT DB is the engine's **static host-side DB** (handles `0x0011`/`0x0012`), not a BTstack DB created inside the guest |
| Pico 2 W RV32 BLE GATT | **PASS** | Internal real LE connection sequence `GATT_CONN → GATT-MTU-OK → GATT-READ-OK → GATT-WRITE-OK → GATT-DONE` with the owner's `wifi_ble_gatt_rv32.uf2` |
| ESP32-S3 / C3 / C6 (`esp32sim`) | **ENGINE EVIDENCE ONLY** | Owner clone proves WiFi association/DHCP/DNS/TCP/HTTP and BLE scan/connect/ATT read/write for all three chips. The **frontend** WiFi/BLE host cells remain `test.skip` — the clone's `openhw-*-evidence.json` is not claimed as browser proof |
| Classic ESP32 (`esp32sim`, `openhw-esp32sc`) | **ENGINE EVIDENCE ONLY** | Direct classic ABI WiFi and BLE (LE) proofs are green; frontend WiFi/BLE cells are skipped. One-wire/RMT, camera and MicroPython are not bridged on this runner |
| ESP32-S31 `mosaico`, P4+C6 ESP-Hosted | **BLOCKED** | Association/DHCP and the guests' own network checks are real, but their pinned images open no TCP/UDP socket beyond the gateway — every NAT counter is 0, so app-level NAT is not claimed. `esp32sim_ble_virtual` returns rc 1 with `BLE is unsupported on this chip` |
| ESP32-P4 standalone | **ABSENT** | No radio on the die: `esp32sim_wifi` and `nat_relay` both return 1 with `this chip has no WiFi`. Only the P4+C6 co-processor variant has WiFi |
| ESP32 classic (`esp32sim` via `openhw-esp32sc`; legacy `esp32-emu` retired 2026-12-10) | **PARTIAL** | The retired esp32-emu TWAI-RX-proven / TX-needs-ACK-peer row no longer routes anywhere. On esp32sim the runner carries an opt-in TWAI (`can:1`) gateway relay (`esp32sim_can_*`); the esp32sim virtual HCI is **LE-only**, BR/EDR mode 2 commands return `Unknown HCI Command`. TODO verify: classic TWAI TX cell status on esp32sim |
| micro:bit v2 | **PASS (fixed bin) / BLOCKED (MicroPython)** | `microbit-ble`, `-ble-bumble` (real Bumble air, GATT read/write, pairing/RSSI), `-ble-phy` and `-ble-multipath` specs exist. MicroPython BLE stays blocked: no `bluetooth` module in the v2.1.2 port. The engine has a full BLE model but no cell drives some extras (e.g. the nRF52833 CRCC accelerator) |
| unkernel / rp4b | **OUT OF SCOPE** | No BLE claim on either Linux engine; the four/five hooks are GPIO/I2C/SPI/PWM/ADC |

## SPICE-like analogue limits

The Pi/Pyodide lane has a deterministic modified-nodal-analysis solver (ideal
sources, R/L/C, switches, PWL diodes/BJTs, level-1-style square-law MOS,
finite-gain op-amp, `.SUBCKT`/`.MODEL`/`.PARAM`/`.TRAN`), with BE/TRAP
integration, tolerance corners, seeded Monte Carlo and seeded pseudo-noise.
It is **not** SPICE:

- No Gummel-Poon or BSIM physics, no device geometry or temperature dependence,
  no PWL temperature curves, no body diode and no distributed parasitics beyond
  explicit lumped L/C.
- No parasitic extraction, AC small-signal or pole-zero analysis; no tolerance
  distributions beyond uniform corners/Monte Carlo and no physical noise
  spectra (the noise is deterministic 4kT-style pseudo-current).
- The op-amp has no slew rate, bandwidth limit, input offset or common-mode
  range; MOS saturation uses constant gm with optional `lambda`, not real
  channel-length modulation. TRAP can ring on LC circuits.
- Unspecified constructs (`.AC`, `.DC`, `.NOISE`, `.MEASURE`, behavioural `B`
  sources, transmission lines) raise clear errors. Traces are numerical
  samples driven by virtual time, never measured hardware waveforms.
- Other board lanes do **not** have this solver: they use logic thresholds,
  RC-style settling and deterministic dither. Schematic View is a wiring
  symbol diagram, **not** a SPICE netlist.

## RF and physical limits

- All radios are virtual: AP/DHCP/DNS/TCP peers and nearby BLE devices live in
  the emulator and host process. No over-air, silicon, range, power or QoS
  measurement is claimed.
- esp32sim's original full-product correlation goal (real firmware from reset,
  real-time browser execution, tiered hardware correlation) is explicitly
  **not achieved**; its slow radio numbers include one-off JIT setup and a
  loaded host and are not chip rankings.
- HC-SR04, IR decode and servo input on ESP32 are `PARTIAL`/skipped on
  esp32sim: there is no RMT/one-wire transaction capture export in the
  esp32sim bridge (`esp32sim_bridge_gpio_schedule` exists but stock-timing
  DHT22/DS18B20 decode is unproven in-engine), so the registry limit
  `no-onewire-rmt-bridge` keeps those cells `test.skip`, never weakened.
  (The pre-retirement esp32-emu wording — `pollGpioChanges()` without
  per-edge timestamps drifting the echo width — described the deleted SAB
  engine and no longer routes.)
- Sensor values on Pyodide follow a shared behavioural environment, not real
  calibration curves, bus arbitration, jitter or device quirks; camera frames
  are deterministic test patterns.

## Other open areas

| Area | Status |
| --- | --- |
| Pico 2 RV32 ILI9341 | Real engine-side large SPI frame stall (`ILI_RDY` only, host `writeCount=0`); skipped with an exact reason, not weakened |
| Pico W family coverage | Only seven representative components were re-swept on each W board; full-family chunks were not |
| ESP32 NeoPixel (WS2812) | `PARTIAL`/skipped on esp32sim: Adafruit transmits over RMT and the esp32sim bridge has no RMT/one-wire capture export (`no-onewire-rmt-bridge`), so NeoPixel cells stay `test.skip`. (Pre-retirement esp32-emu "one word per `show()`" runner-tap note is history.) |
| ESP32-CAM LAN | `FLAKY` (pre-retirement esp32-emu cell): the second board sometimes never joins; server side completes. On esp32sim the CAM preset runs the OV2640 model with a kind-7 host still; a cam-board gateway/LAN cell is not yet proven — TODO verify |
| sbc-emu component breadth | 20 of 141 manifests have host truth; 121 explicit skips. PWM and 1-Wire are blocked on real µs timing; no logic solver; no generic bus reply on the stock upstream ABI (the clone `7ea9187` adds I2C/SPI/edge/UART exports) |
| Retro | 8086 PIC / 8237 DMA and 8051 timers beyond Timer0 mode 1 have no cell |
| ATtiny85 | Routes to the AVR runner but has no live ATtiny-specific verification |
| F4 one-wire / DHT22 | DHT22 on F4: runner fine-stepping (512-instr slices, mid-chunk DHT poll) proven 2026-12-10 in `stm32f4-runner.ts` (first `DHT_READ 24.00/50.01`); engine TB-clock sync (`e2326406`, mid-step SysTick pend + phase-preserving fire) and `tbMinRun: 600` are in. DS18B20/1-Wire: `matrix.md` still lists the `SysTick->VAL` latch patch as delivered-not-applied (cell RED) — TODO verify: whether the December engine sync closed the 1-Wire cell or only DHT22 |
| Pi speed pill | `pi-all-boards-matrix.spec.js` covers all four Pi identities, but no per-cell pass count is retained in the repo |

## Stale and superseded documents

| Document | Problem | Current source |
| --- | --- | --- |
| `OpenHW-studio-frontend/docs/pi-engine-selector.md` and `tests/e2e/pi-engine-selector.spec.js` | Describe **approach B**: unkernel selectable but `NOT WIRED`, Pyodide fallback and a banner. The code now resolves unkernel to `engine='unkernel', wired=true` and instantiates `UnkernelRunner` | `docs/pi-unkernel.md`, `matrix.md` (approach A), `src/worker/{boards-registry,execute}.ts` |
| `openhw-studio-docs/gapEsp32.md`, `gapPico.md`, `gapStm32f1.md`, `gapStm32f4.md`, `gapRetro8086.md` | Dated **2026-10-02/03 owner fill-in notes**. Several checkboxes are now resolved (Pico WiFi/Ethernet and BLE, ESP32 WiFi, retro 8086 integration) | `matrix.md`, the per-engine READMEs and this section |
| One system-block row in `matrix.md` | Still says no cell drives micro:bit BLE, while the board table and `microbit-ble*` specs show green cells | Board table in `matrix.md`; `tests/e2e/microbit-ble*.spec.js` |
| `guides/implementation-v2-5.md`, `grading/engine-status.md`, `guides/page-validation.md`, `grading/overview.md`, `telemetry/overview.md` (this repository) | First heading is a shell command or a stale revert note (`# Revert to v2.4`, `# show git status …`, `# With UI`, `# Install (choose one):`) — legacy scratch content, not a document title. Flagged for cleanup by this repo's owner; not rewritten by this documentation pass | Their body content, cross-checked against current code before use |

[Back to the platform index](./README.md).
