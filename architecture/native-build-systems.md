# Native Build Systems: Pico SDK, ESP-IDF and PlatformIO Compilation

> **Status: proposal / future work.** Nothing in this document is implemented
> yet. It records the investigation and the recommended plan so the work can be
> picked up later without re-deriving the reasoning. Audience: implementers,
> reviewers, and the product owner deciding scope.

## Table of contents

1. [TL;DR](#1-tldr)
2. [Background: how compilation works today](#2-background-how-compilation-works-today)
3. [The env submenu today](#3-the-env-submenu-today)
4. [Goals and non-goals](#4-goals-and-non-goals)
5. [Terminology: three things all called "env"](#5-terminology-three-things-all-called-env)
6. [User experience](#6-user-experience)
7. [Board × environment matrix](#7-board-environment-matrix)
8. [Architecture overview](#8-architecture-overview)
9. [Compile API design](#9-compile-api-design)
10. [PlatformIO integration design (recommended first)](#10-platformio-integration-design-recommended-first)
11. [Native Pico SDK design](#11-native-pico-sdk-design)
12. [Native ESP-IDF design](#12-native-esp-idf-design)
13. [Runtime compatibility: the Phase 0 spikes](#13-runtime-compatibility-the-phase-0-spikes)
14. [Frontend changes](#14-frontend-changes)
15. [Backend changes](#15-backend-changes)
16. [Resource plan on the 8-core / 16 GB host](#16-resource-plan-on-the-8-core-16-gb-host)
17. [Build times and caching strategy](#17-build-times-and-caching-strategy)
18. [Testing strategy](#18-testing-strategy)
19. [Phased roadmap](#19-phased-roadmap)
20. [Alternatives considered](#20-alternatives-considered)
21. [Risks and open questions](#21-risks-and-open-questions)
22. [Security and abuse limits](#22-security-and-abuse-limits)
23. [Glossary](#23-glossary)
24. [Decision log](#24-decision-log)

---

## 1. TL;DR

Board components already carry a per-instance `env` attribute with a context
submenu (Arduino C++ today; MicroPython on capable boards). The owner wants
that submenu to also offer **Pico SDK** (Pico boards), **ESP-IDF** (ESP32
boards), and asks whether **PlatformIO compilation** is possible.

Findings:

- **All three are feasible**, and the runtime is *not* the hard part: our
  emulators execute machine code regardless of which framework produced it.
  The work is build tooling in the backend compile workers.
- **PlatformIO-first is the recommended route.** One integration (a
  PlatformIO worker service) covers Arduino-framework builds *and*
  ESP-IDF-framework builds (ESP32) *and* Pico SDK-framework builds (RP2040/
  RP2350) through PlatformIO's platform/framework abstraction. It is the
  fastest path to all three requested menu items working.
- **Native Pico SDK** (direct CMake + pico-sdk) and **native ESP-IDF**
  (`idf.py`) are Phase 2/3 refinements, adopted only where PlatformIO's
  framework support proves immature or limiting (most likely custom
  `sdkconfig` needs on ESP-IDF).
- **Backend-only.** None of the new envs can use the in-browser WASM compile
  packs (full vendor toolchains don't fit the browser model). The env
  submenu badges them "backend compile"; Arduino envs keep today's
  browser/backend tiering untouched.
- **Host fit:** on the current 8-core / 16 GB allocation plan, the compile
  capacity splits into an Arduino worker and a PlatformIO worker
  (§16) without raising totals (8.0 CPU / 12.5 GB caps unchanged).
- **Phase 0 spikes come before any pipeline work:** compile hello-world
  firmware externally for each new env and prove it actually runs in our
  emulators (startup, stdio routing, ROM API surface). A build system whose
  output the emulator can't execute is worthless, and this is the cheapest
  place to discover that.

Decisions needed from the owner before implementation (§24 collects them):
PlatformIO-first approval, backend-only badges, and the resource split.

---

## 2. Background: how compilation works today

Understanding the current pipeline is prerequisite to extending it. Today:

1. **Frontend compile tiers.** The frontend picks browser vs backend
   compilation per board/library situation (`compileCode` tiers; browser
   packs exist for a fixed FQBN list — the "browser-supported FQBNs" in
   `src/compile/browserSupport.js`). Browser mode compiles with bundled
   WASM toolchains in a worker and asserts `compileSource === 'browser'`;
   backend mode POSTs to `/api/compile` (and an async job variant exists).
2. **Backend compile worker.** The compiler-worker container (role
   `compiler`, port 5001 internally) runs `arduino-cli compile` per FQBN,
   with: a fail-fast resource pool (points = MB; pool exhausted → HTTP 503,
   never queued), a result cache keyed by content, ccache acceleration,
   library management from the persistent volume, and per-IP rate limits.
   The main backend proxies and owns auth/projects.
3. **Artifact selection.** `artifactSelector.js` picks the right output
   (hex/bin/uf2/elf-derived payload) per board family; Pico boards already
   flow through UF2 payload handling (`UF2_PAYLOAD_PREFIX` in simulator
   constants) into the emulator's firmware upload path.
4. **Runtime.** Firmware — however produced — is fed to the board's emulator
   (AVR, ESP32 via esp32sim, RP2040 via Pico-emu, STM32 families). The
   runtime does not know or care whether the bytes came from arduino-cli,
   a WASM pack, or (in future) PlatformIO/Pico SDK/ESP-IDF — with the
   startup/stdio caveats in §13.

Everything in this plan plugs into steps 2–3 (new build systems behind the
same queue/pool/cache/artifact machinery) and step 1 (env-driven routing).
Step 4 changes only if a spike (§13) proves a framework's startup path
incompatible — in which case that env is reported blocked, not hacked around.

---

## 3. The env submenu today

Per-board-instance `attrs.env` drives both the UI and compile routing:

- **Board context menu** (right-click a board component) contains an
  *Environment* submenu; the Right Panel's Board Target strip shows the same
  choice as a C++ (Arduino) / Python (MicroPython) toggle on capable boards.
- Values today: `native` (Arduino C++) everywhere; `micropython` where the
  board component declares Python capability (ESP32 family, Pico family,
  STM32F4-class boards via the board-kind check).
- Compile routing reads `env`: MicroPython skips C++ compilation entirely
  (files are shipped as Python); Arduino env goes through the tier logic in
  §2.1.

Gap this plan addresses: there is no way to say "build this ESP32 with
ESP-IDF" or "build this Pico with the Pico SDK", and no PlatformIO anywhere
in the pipeline — even though PlatformIO is what most of our users' desktop
workflows (VS Code extension) already use locally.

---

## 4. Goals and non-goals

**Goals**

- G1. ESP32 boards offer **ESP-IDF** as a working env: sketch-equivalent
  user C/C++ sources compile to a flashable app image that runs in esp32sim.
- G2. Pico boards offer **Pico SDK** as a working env: user C/C++ sources
  compile (CMake/pico-sdk) to UF2 that runs in Pico-emu.
- G3. **PlatformIO** is the first backend implementing G1+G2 (via its
  framework support), so both menu items work with one integration.
- G4. Menu UX stays honest: backend-only envs are badged; ignored Arduino
  libraries produce a clear warning, never a silent wrong build (§6).
- G5. Existing Arduino/MicroPython paths, browser packs, and compile
  guarantees (queue fail-fast, result cache, rate limits) are untouched in
  behaviour.

**Non-goals**

- N1. In-browser compilation for the new envs (toolchains don't fit; §20).
- N2. Full ESP-IDF `menuconfig` UI in the browser (v1: sane `sdkconfig`
  defaults per board; advanced config is file-based via project files later).
- N3. PlatformIO *project* import/export (reading a user's `platformio.ini`
  from a zip) — v1 generates the ini server-side from board+env (§10.4
  considers a later passive import).
- N4. Debugging/JTAG, flashing real hardware — compile-for-simulation only,
  same as today.
- N5. Changing the 2D editor, component model, or runtime emulation scope.

---

## 5. Terminology: three things all called "env"

Confusion here causes real bugs, so the plan fixes vocabulary:

- **Board env (our UI term):** the per-instance `attrs.env` choice shown in
  the context submenu. Proposed values: `arduino`, `micropython`,
  `esp-idf`, `pico-sdk`. (Internal stored value for Arduino is `native`
  today; §14.1 renames display labels only, stored values migrate safely.)
- **Framework:** the vendor SDK/API the code targets (Arduino-ESP32 core,
  ESP-IDF, Pico SDK, MicroPython). `esp-idf`/`pico-sdk` board envs map 1:1
  to frameworks of the same name.
- **PlatformIO env:** a named build configuration inside `platformio.ini`
  (`[env:esp32dev]`). Our backend *generates* these; users never see them.
  In UI copy we never say "PlatformIO env" — users pick a framework/board
  env; PlatformIO is purely the backend engine implementing it.

Where the document says "env" unqualified it means **board env** (§5.1).

---

## 6. User experience

### 6.1 Proposed env submenu per board family

| Board family | Env submenu (proposed) | Compile route |
|---|---|---|
| ESP32 classic / S3 / C3 / CAM | Arduino · MicroPython · **ESP-IDF** | Arduino: current tiers. MicroPython: current. ESP-IDF: backend (PlatformIO ESP-IDF framework; native in Phase 3 if needed) |
| Pico / Pico W | Arduino · MicroPython · **Pico SDK** | Arduino/MicroPython current. Pico SDK: backend (PlatformIO pico-sdk framework; native CMake in Phase 2 if needed) |
| Pico 2 / Pico 2 W (RP2350) | Arduino · MicroPython · **Pico SDK** | As Pico, RP2350 target |
| STM32 families | Arduino · MicroPython where supported (unchanged) | Unchanged in this plan |

Exact board-type strings are resolved at implementation time from the
running catalog (the plan deliberately avoids hard-coding type ids here,
following the lesson that catalogs drift).

### 6.2 Honesty in the UI

- New envs carry a **"backend compile"** badge in the submenu and in compile
  progress text; the compile toast shows the actual builder
  (`backend · platformio/esp-idf`, `backend · pico-sdk`, `backend · arduino`,
  `browser · arduino`) so users (and bug reports) always know which path ran.
- Switching env on a board with Arduino-only libraries (`libraries.txt`
  entries, `#include <...>` Arduino libs) shows a one-time warning naming
  what will be ignored in SDK/IDF builds; the build proceeds with the user's
  own `.c/.cpp/.h` files only.
- Compile failures from the new systems surface the tail of the real build
  log (PIO/IDF errors are verbose; we show the last ~40 lines + a
  "full log in Console" expansion) — same philosophy as today's Arduino
  diagnostics, which separate compile errors from harness noise.

### 6.3 File semantics per env

| Board env | Source files used | Ignored (with warning) |
|---|---|---|
| arduino | `.ino` (board sketch), `.cpp/.c/.h`, `libraries.txt` | `.py` |
| micropython | `.py` | C/C++ sources |
| esp-idf | `.c/.cpp/.h` (own code; entry symbol expectations per §12) | `.ino`, Arduino libraries |
| pico-sdk | `.c/.cpp/.h` | `.ino`, Arduino libraries |

Entry-point expectations differ and the designer must say so: ESP-IDF/Pico
SDK code needs its own `main()` (there is no implicit Arduino `setup()/loop()`
runtime). Template snippets for "first IDF/Pico SDK program" ship in the
docs and in empty-project comments (§14.3) so the first user compile isn't a
linker error about `main`.

---

## 7. Board × environment matrix

Support levels: ✅ supported today · ⬜ this plan · ◐ partial/zombie (compiles
in some form today, not a first-class env) · — not applicable.

| Board | Arduino | MicroPython | ESP-IDF | Pico SDK |
|---|---|---|---|---|
| ESP32 classic | ✅ | ✅ | ⬜ | — |
| ESP32-S3 | ✅ | ✅ | ⬜ | — |
| ESP32-C3 | ✅ | ◐ (verify) | ⬜ | — |
| ESP32-CAM | ✅ | ◐ (verify) | ⬜ | — |
| Pico (RP2040) | ✅ | ✅ | — | ⬜ |
| Pico W | ✅ | ✅ | — | ⬜ |
| Pico 2 / 2 W (RP2350) | ✅ | ◐ (verify) | — | ⬜ |
| STM32 families | ✅ | ◐ (existing) | — | — |

"Verify" cells are Phase 0 audit items: confirm current MicroPython support
per board before printing it in the submenu (a listed-but-broken env is worse
than an absent one).

---

## 8. Architecture overview

```
┌─ Frontend ───────────────────────────────────────────────┐
│ board attrs.env ─► compile request builder (§9)          │
│   arduino ─► existing tiers (browser packs / backend)    │
│   esp-idf ─► backend, system=platformio|esp-idf          │
│   pico-sdk ─► backend, system=platformio|pico-sdk        │
└──────────────┬───────────────────────────────────────────┘
               │  /api/compile (extended) + /api/compile/async
┌─ Backend (main) ─────────────────────────────────────────┐
│ auth, projects, routing by (board, env) ─► worker URL    │
└──────┬──────────────────┬──────────────────┬─────────────┘
       │ arduino-cli      │ platformio       │ (later) native
┌──────▼───────┐  ┌───────▼────────┐  ┌──────▼─────────────┐
│ arduino      │  │ platformio     │  │ pico-sdk / esp-idf │
│ worker       │  │ worker (new)   │  │ workers (Phase 2/3)│
│ pool/cache   │  │ pool/cache/DLs │  │ pool/cache/ccache  │
└──────┬───────┘  └───────┬────────┘  └──────┬─────────────┘
       └──────── artifact selector (§9) ──────┘
                        │  uf2 / bin (+bootloader, partitions)
                        ▼
              emulator firmware upload (unchanged)
```

Shared invariants across all builders: the fail-fast resource pool (§15),
content-hash result cache, per-IP/per-system rate limits, artifact
selection, and the timeout/error mapping the frontend already understands.
A new builder that bypasses any of these is a bug by definition in this plan.

---

## 9. Compile API design

### 9.1 Request extension (backward compatible)

```jsonc
POST /api/compile
{
  "boardId": "esp1",
  "fqbn": "esp32:esp32:esp32",        // existing, arduino only
  "system": "platformio",              // NEW: "arduino" (default) | "platformio" | "pico-sdk" | "esp-idf"
  "framework": "espidf",               // NEW for platformio: "arduino" | "espidf" | "pico-sdk"
  "env": "esp-idf",                    // board env, echoed for logging/badges
  "code": "...",                       // existing (arduino path)
  "files": { "main.c": "...", "helper.h": "..." },  // NEW for non-arduino: explicit file set
  "libraries": ["Servo"]               // existing; ignored+warned for sdk/idf (§6.3)
}
```

Rules:

- Omitting `system` = today's behaviour, byte-for-byte (existing clients,
  specs and browser tiers unaffected).
- `files` is the complete source set for non-Arduino systems — the backend
  never guesses from the sketch; the frontend sends exactly what the board
  folder contains (filtered per §6.3).
- Async job variant (`/api/compile/async`) gains the same fields; job
  results carry `system`/`framework`/`compileSource` extensions.

### 9.2 Response extensions

```jsonc
{
  "ok": true,
  "compileSource": "backend",          // existing values preserved
  "system": "platformio",              // NEW
  "framework": "espidf",               // NEW
  "artifacts": [                       // NEW normalized list (superset of today's single-artifact fields)
    { "role": "app", "fileName": "firmware.bin", "offset": 65536, "encoding": "base64" },
    { "role": "bootloader", "fileName": "bootloader.bin", "offset": 4096, "encoding": "base64" },
    { "role": "partitions", "fileName": "partitions.bin", "offset": 32768, "encoding": "base64" }
  ],
  "diagnostics": [ ... ],              // existing shape; new builder logs mapped in
  "buildLogTail": "..."                // NEW: last lines of raw builder output
}
```

Existing single-artifact fields (`hex`/`uf2`/`bin`…) remain populated for the
primary artifact so current runtime paths don't change; ESP-IDF's
three-part flash image is the first consumer of the multi-artifact list
(esp32sim flash-loading already understands partitioned images — verify in
Phase 0, §13).

### 9.3 Errors

| Condition | HTTP | Frontend behaviour |
|---|---|---|
| Pool exhausted (compile concurrency) | 503 (existing) | "Compile server is full — retry" (existing copy) |
| Rate limit per system | 429 (existing) | Existing rate-limit copy |
| Toolchain/platform download in progress (cold PIO cache) | 202 + job polling | Progress text: "downloading toolchain (first run)" |
| User code compile error | 200 with `ok:false` + diagnostics (existing convention) | Inline diagnostics, unchanged UX |
| Unsupported board×env | 400 with machine-readable code | Submenu shouldn't offer it; defensive copy exists |

---

## 10. PlatformIO integration design (recommended first)

### 10.1 Worker shape

New container service `platformio-worker` (role env `ROLE=platformio`,
internal port 5001-style) running the same Express shell as the compiler
role, executing `pio run` instead of `arduino-cli compile`. Separate service
(rather than a mode of the Arduino worker) because: toolchain downloads are
multi-GB and bursty, PIO's daemon/state is global per home directory, and a
hung PIO download must never starve Arduino compiles.

### 10.2 Project generation (per request, in a temp workspace)

For each compile job the worker materializes:

```
ws-<hash>/
  platformio.ini
  src/
    main.cpp        (from user's .ino/.cpp, §10.3)  or main.c (pico-sdk/idf)
    <user .c/.cpp/.h files…>
  include/          (user headers, if any)
```

`platformio.ini` generation from (board, framework):

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = espidf
monitor_speed = 115200

[env:pico]
platform = raspberrypi
board = pico
framework = pico-sdk
```

Board-mapping table (frontend catalog type → PIO board id) lives in ONE
place (backend config, §15) and is unit-tested against the catalog: every
new-env board must map or be excluded from the submenu.

### 10.3 Source adaptation decisions (spike-verified, §13)

- **Arduino framework via PIO:** the board sketch arrives as `.ino`. PIO's
  Arduino framework handling preprocesses `.ino` (prototype generation is
  done by the platform's builder). Whether to hand it `main.cpp` + explicit
  `#include <Arduino.h>` or a literal `.ino` in `src/` is a Phase 0 spike
  item — either way the user-visible code is unchanged.
- **ESP-IDF framework via PIO:** user `.c/.cpp` placed under `src/`; PIO
  generates the IDF cmake glue. `sdkconfig` customisation in v1 = a small
  passthrough: if the project contains `sdkconfig.defaults`, it's copied in.
- **Pico SDK via PIO:** user `.c/.cpp` under `src/`; framework `pico-sdk`
  pulls the SDK as a platform package. USB vs UART stdio is a compile-time
  choice surfaced as a fixed default (USB CDC to match the Arduino-Pico
  experience users expect in the Serial Monitor) — spike-verified in §13.

### 10.4 Libraries

PIO `lib_deps` are registry names that don't map 1:1 to Arduino Library
Manager names. V1 policy (§6.2): Arduino `libraries.txt` entries are
**ignored with a warning** for esp-idf/pico-sdk envs even under PIO, except a
small allowlist of dual-framework libraries added deliberately later.
PIO-native `lib_deps` become supported only if a future "advanced" surface
exposes them — not in this plan's scope.

### 10.5 Caching

- **Platform/toolchain cache:** PIO home (`~/.platformio`) on the persistent
  volume, warmed lazily per platform (first build downloads; subsequent
  builds offline). Cold-start progress uses job polling (§9.3).
- **Workspace cache:** build directories keyed by content hash of
  (board, framework, files) so repeat compiles of unchanged projects reuse
  object files — critical for IDF/Pico SDK incremental builds (§17).
- **Result cache:** existing content-hash artifact cache sits in front of
  all of the above (unchanged semantics, keys gain `system+framework`).

---

## 11. Native Pico SDK design

Adopted only if Phase 1's PIO pico-sdk framework proves immature for a board
in scope (decision gate in §19).

- **Worker image:** pico-sdk submodule + `arm-none-eabi-gcc` + cmake/ninja in
  the compiler image variant; SDK pinned to a version, recorded in the image
  tag (`openhw-compiler-worker:picosdk-<ver>`).
- **Generated CMake:** top-level `CMakeLists.txt` (`pico_sdk_init()`,
  `add_executable(app <user sources>)`, `target_link_libraries(app
  pico_stdlib …)`, `pico_add_extra_outputs(app)` → `.uf2`), `main.c` from
  user files. Stdio selection mirrors §10.3's decision.
- **Artifact:** `.uf2` → existing UF2 upload path into Pico-emu, unchanged.
- **ccache:** `CMAKE_CXX_COMPILER_LAUNCHER=ccache` with the worker's cache
  dir; measured benefit is large on SDK rebuilds (§17).

## 12. Native ESP-IDF design

Adopted only if PIO's ESP-IDF framework blocks a required board/config.
This is the heaviest integration; the plan keeps it last deliberately.

- **Worker image:** `espressif/idf` toolchain layer (xtensa/riscv gcc,
  ninja, python venv). Image size +2–3 GB over base — acceptable as a
  separate worker image, not worth bloating the Arduino worker.
- **Generated project:** top-level `CMakeLists.txt` (standard IDF boilerplate),
  `main/CMakeLists.txt` (component from user sources), `main/<user files>`,
  `sdkconfig.defaults` generated per board (target, flash size, partition
  table = default 4 MB layout for classic ESP32; S3/C3 variants by board id),
  optional user-supplied `sdkconfig.defaults` project file override.
- **Build:** `source export.sh && idf.py build` in the hashed workspace;
  exit artifacts `bootloader.bin`, `partition-table.bin`, `<project>.bin`
  mapped into §9.2's multi-artifact response with flash offsets.
- **Incremental builds are mandatory** (§17): cold IDF builds are minutes;
  the workspace cache is what makes this usable at all.

---

## 13. Runtime compatibility: the Phase 0 spikes

Before any pipeline code, prove each new env's output *runs*:

| Spike | Compile (externally) | Run in | Pass evidence |
|---|---|---|---|
| Pico SDK hello | Blink + `printf` over stdio (USB CDC variant and UART variant) | Pico-emu (plain Pico) | LED pin toggles in telemetry; Serial text arrives in console |
| Pico SDK RP2350 | Same, Pico 2 target | Pico-emu RP2350 path | As above |
| ESP-IDF hello (classic) | Blink + `ESP_LOGI`/printf | esp32sim | LED toggles; log line in serial |
| ESP-IDF hello (S3, C3) | Same per target | esp32sim family paths | As above |
| PIO variants of the above (1 per framework) | Same sources via `pio run` | Same emulators | As above; also proves §10.3 source adaptation choices |

Known risk areas the spikes must explicitly probe:

- **Startup/bootloader assumptions:** IDF's bootloader + partition table
  flash model vs esp32sim's image loading (multi-artifact §9.2 exists for
  this). Pico SDK's second-stage bootloader in UF2 (expected fine — UF2 is
  the native format).
- **Stdio routing:** Pico SDK USB CDC stdio vs our Serial Monitor path
  (the Arduino-Pico core's Serial1 rewrite does not exist here); IDF UART0
  logging vs esp32sim serial tap.
- **ROM API surface:** Pico SDK `stdio_usb` enumeration timing, IDF
  `esp_log` buffering — both are "does the first print appear within N
  seconds" checks, not deep emulation audits.
- **FreeRTOS tick/idle:** IDF builds run FreeRTOS; esp32sim already executes
  FreeRTOS-based Arduino-ESP32 firmware, so the risk is low but the spike
  confirms scheduler behaviour under our tick model.

Spike outcomes gate the roadmap (§19): a framework that fails its spike is
removed from scope with the evidence recorded, not carried along optimistically.

---

## 14. Frontend changes

### 14.1 One env definition source

Today the env choices are scattered (context submenu, Board Target runtime
toggle, compile routing checks). v1 of this plan consolidates them into a
single board-env table keyed by catalog type:

```js
// boardEnvs: { [catalogType]: [{ value, label, badge?, systems: [...] }] }
{ value: 'native',      label: 'Arduino',    systems: ['arduino'] },
{ value: 'micropython', label: 'MicroPython', systems: ['micropython'] },
{ value: 'esp-idf',     label: 'ESP-IDF',    badge: 'backend', systems: ['platformio'] },
{ value: 'pico-sdk',    label: 'Pico SDK',   badge: 'backend', systems: ['platformio'] },
```

Stored `attrs.env` values for existing envs do not change (`native` stays
`native` in storage; only its display label is "Arduino"). New values are
additive. The context submenu, the board config modal, and the Right Panel
runtime strip all render from this table — one place to add an env forever.

### 14.2 Compile request builder

- `arduino`/`micropython`: untouched paths.
- `esp-idf`/`pico-sdk`: builder assembles `files` (§9.1) from the board
  folder (filtered per §6.3), sets `system`/`framework`, forces backend
  route, and shows builder-specific progress ("PlatformIO · ESP-IDF…",
  first-run download state from job polling).
- **Never silently fall back** from a backend-only env to a browser Arduino
  build: if the backend route fails, the error says so. (Silent tier
  fallback is how users end up debugging the wrong firmware.)

### 14.3 Templates & docs touch-points

- Empty-project starter comments for esp-idf/pico-sdk files contain a
  minimal `main()` template with the board's LED pin prefilled.
- Docs guides updated in the same release: per-env "first program" pages
  (blink + Serial), library-support matrix (§10.4 honesty), and the
  backend-only badge explained.

### 14.4 Persistence & migration

`attrs.env` is already persisted per instance with the project. Migration:
unknown/absent env → `native`. Boards whose stored env is new-valued but
whose submenu entry was removed by a future change fall back to `native`
with a console note (never a broken project load).

---

## 15. Backend changes

### 15.1 Worker topology

- **arduino worker** — unchanged (current compiler role).
- **platformio worker (new)** — §10; own container, own pool, own cache
  volume. Routing in the main backend by `(system, framework)`.
- **native workers (later, conditional)** — §11/§12 as additional roles
  behind the same routing key; frontend/API unchanged when they replace
  PIO for a framework.

### 15.2 Shared machinery (must not be bypassed)

- **Resource pool:** per-worker point pools (§16 sizing). Weights by system:
  arduino ≈ today; platformio/esp-idf and pico-sdk builds weighted ≈1.5–2×
  an Arduino build (RAM spikes during link). Pool-full → 503 fail-fast.
- **Result cache:** key gains `system+framework+filesHash`; hits return
  stored artifacts with zero build.
- **Rate limits:** per-system `COMPILE_RATE_LIMIT_PER_MIN` analogue (env
  `PLATFORMIO_RATE_LIMIT_PER_MIN`, default conservative, e.g. 10/min/IP —
  these builds are expensive; tune from real usage, §17 metrics).
- **Timeouts:** per-system job timeouts (PIO cold download ≫ build; IDF
  cold build minutes). Timeouts surface as diagnostics, not hangs (§9.3).

### 15.3 Board mapping config

Single backend config module: catalog type → {pioBoard, platform,
frameworks[], nativeSystem?}. Unit-tested against the frontend catalog:
every type advertising esp-idf/pico-sdk must have a mapping row, and every
mapping row must correspond to a real catalog type. Drift fails CI, not
user compiles.

### 15.4 Workspace & cache layout (worker-local persistent volume)

```
/cache/
  platformio/            PIO_HOME (platforms, toolchains, packages)
  workspaces/<hash>/     incremental build trees (LRU-evicted, §17)
  ccache/                native builds
  results/               artifact cache (existing, extended keys)
```

Eviction: LRU by bytes with per-area caps; eviction skips workspaces with
in-flight jobs (refcounted by the pool).

---

## 16. Resource plan on the 8-core / 16 GB host

Current production caps (post scaling pass) total 8.0 CPU / 12.5 GB. Adding
a PlatformIO worker requires taking its share from the existing
compiler-worker — Arduino compile capacity drops (it was oversized relative
to the fail-fast pool's actual concurrency), nothing else changes:

| Service | CPU cap | RAM cap | Notes |
|---|---|---|---|
| mongodb | 1.5 | 3 GB | unchanged |
| backend | 2.0 | 2 GB | unchanged (heap 1536 MB) |
| compiler-worker (arduino) | 1.5 | 3 GB | pool 2048 MB ⇒ ~1–2 concurrent Arduino compiles (was 4096 MB pool on 5 GB) |
| **platformio-worker (new)** | **1.5** | **3.5 GB** | pool weighted for IDF/PIO builds; toolchain cache on volume (disk, not RAM) |
| network-gateway | 0.5 | 512 MB | unchanged |
| frontend (nginx) | 0.75 | 512 MB | unchanged |
| health-agent | 0.25 | 512 MB | unchanged |
| **Total** | **8.0** | **12.5 GB** | OS/Docker/page-cache headroom ~3.5 GB as before |

Trade-off acknowledged: Arduino compile concurrency roughly halves
(pool 2048 MB). Mitigations already in place: result cache absorbs repeat
compiles (the common classroom case — same sketch, 30 laptops), browser
packs absorb the browser-capable FQBNs entirely off the backend. If metrics
after rollout show Arduino pool saturation while PIO idles, weights are
env-tunable without redeploying the split.

Native workers (Phase 3+), if adopted, **replace** the PlatformIO worker's
share for their framework rather than adding a ninth service — the host
budget is fixed.

---

## 17. Build times and caching strategy

Expected orders of magnitude (to be replaced by Phase 0/1 measurements;
recorded per system in the rollout report):

| Build | Cold (empty cache) | Warm (workspace cache hit, 1 file changed) | Result-cache hit |
|---|---|---|---|
| Arduino (today) | 5–30 s | 3–10 s | <1 s |
| PlatformIO · Arduino framework | 1–4 min (toolchain DL) | 10–40 s | <1 s |
| PlatformIO · pico-sdk | 2–6 min (SDK + toolchain DL) | 20–90 s | <1 s |
| PlatformIO · esp-idf | 5–15 min (IDF platform DL + full build) | 1–3 min | <1 s |
| Native pico-sdk | 1–3 min | 15–60 s (ccache) | <1 s |
| Native esp-idf | 3–10 min | 1–3 min (ccache) | <1 s |

Caching layers, in hit order: (1) result cache (exact content hash) →
(2) workspace incremental build (same inputs, touched files only) →
(3) ccache (native) / PIO build cache → (4) toolchain/platform caches
(download once per worker lifetime). Classroom reality — thirty identical
sketches — is layer 1 and effectively free after the first compile; the
design optimises for that case first.

First-build UX on a cold worker is the worst moment of the whole feature:
mitigations are (a) image-baked platform pre-warming for the default boards
in the worker image build (download at image build time, not first user
request — costs image size/pull time, trades against §9.3's 202 state),
(b) honest progress copy during downloads. Decide from Phase 1 metrics.

---

## 18. Testing strategy

- **Phase 0 spike matrix (§13):** externally compiled hello-worlds per
  framework×board family, run in emulators, serial/LED evidence captured.
  Gate: no pipeline work until spikes pass or scope is cut with evidence.
- **Backend unit/integration:** board-mapping vs catalog drift test (§15.3);
  project-generation golden files (given board+env→exact `platformio.ini`/
  CMake output); pool weight accounting per system; result-cache key
  separation (same files, different framework ⇒ different artifacts — a
  correctness-critical test).
- **E2E per system (browser-driven, backend compile):** for each new env:
  blink + Serial print + one interaction (button→LED, or sensor read),
  asserting compileSource/system/framework fields, serial needles, and
  telemetry pin states in-emulator. Existing Arduino/MicroPython suites
  must pass unchanged (regression gate).
- **Load sanity:** repeat the 4000-user profile's compile slice against the
  split workers: Arduino pool saturation yields 503s (by design), PIO pool
  behaves likewise, no cross-worker starvation (Arduino compiles still
  succeed while PIO downloads run).
- **Screenshot iteration** for submenu/badge/progress UI at desktop and
  narrow widths (same loop as recent panel work) — these are user-facing
  surfaces where a clipped badge is a real defect.

---

## 19. Phased roadmap

**Phase 0 — spikes & audit (days).** §13 matrix + current-env audit (§7
"verify" cells) + board-mapping draft. Exit: written go/no-go per framework
with runtime evidence. *No production code changes.*

**Phase 1 — PlatformIO backend (1–2 weeks).** Worker service (§10.1),
project generation (§10.2–10.3), API extension (§9), pool/cache wiring
(§15), resource split (§16). Exit: ESP-IDF and Pico SDK hello-worlds compile
through the API and run in emulators; cold/warm timings recorded (§17).

**Phase 2 — frontend env UX (days, overlaps Phase 1 tail).** §14: env table,
submenu entries + badges, request builder, warnings, progress/error copy,
docs. Exit: a user can pick ESP-IDF/Pico SDK from the board menu, compile,
and run — with honest failure surfacing; existing envs behave identically.

**Phase 3 — verification matrix & soak (days).** §18 full pass incl. load
sanity and result-cache behaviour under classroom duplication. Exit:
§7 matrix cells flip from ⬜ to ✅ with evidence, or are explicitly removed
from the submenu with reasons.

**Phase 4 — native toolchains (conditional, weeks).** §11/§12 triggered per
framework only on Phase 1 evidence (PIO immaturity, missing sdkconfig
control, build-time wins). Each is independently adoptable behind the same
API (§9), so frontend work is ≈zero when a native backend replaces PIO.

Dependencies: Phase 2 needs Phase 1's API shape frozen (§9); Phases 3–4 are
gated on Phase 0/1 evidence. Nothing here blocks the current Arduino/
MicroPython roadmap.

---

## 20. Alternatives considered

| Option | Verdict |
|---|---|
| **PlatformIO-first (chosen)** | One integration covers ESP-IDF + Pico SDK frameworks; mature ESP32 support; Pico SDK framework support is the risk item Phase 0 must verify. |
| Native-only (Pico SDK + ESP-IDF from day one) | Best fidelity, roughly 3× the integration work, two heavy toolchain images. Deferred to Phase 4 where evidence justifies it. |
| Browser-side toolchains (WASM gcc/cmake in tab) | Rejected: multi-hundred-MB toolchains, minutes-long WASM builds, and IDF/Pico SDK build graphs don't fit the browser-pack model that works for Arduino cores. |
| External CI compile service (third-party API) | Rejected: sovereignty/latency/cost; builds are the product's core path and must work offline-of-third-parties. |
| User compiles locally, uploads UF2/bin | Already possible manually; doesn't satisfy "pick ESP-IDF in the menu and press Run". Kept as the fallback story in docs. |
| Do nothing (Arduino/MicroPython only) | Rejected by product direction: ESP-IDF and Pico SDK are the primary professional workflows for these boards; advanced catalogue projects increasingly assume them. |

---

## 21. Risks and open questions

1. **PIO pico-sdk framework maturity** (top risk). If RP2350/Pico W support
   lags in the raspberrypi platform, Phase 1 ships RP2040-only and RP2350
   waits for native Pico SDK (Phase 4 pulled forward for that family).
2. **ESP-IDF via PIO limitations** — custom partition tables, advanced
   sdkconfig, and IDF-component ecosystem are constrained vs native. Mitigation
   is the §10.3 passthrough (user `sdkconfig.defaults`) plus Phase 4 escape.
3. **Cold-build latency** (§17): first-ever ESP-IDF compile on a fresh worker
   could be 10+ minutes. Pre-warming in the image (§17) trades image size for
   first-user experience; decide from Phase 1 metrics, not taste.
4. **Library expectation gap:** users will select ESP-IDF/Pico SDK with
   Arduino libraries in `libraries.txt` and hit warnings (§6.2). The warning
   copy and docs must be genuinely helpful, or support load follows.
5. **Runtime gaps:** whatever Phase 0 finds (stdio routing, ROM APIs,
   FreeRTOS behaviour) becomes emulator work items in the engine repos —
   scoped there, not hidden in this plan.
6. **Open questions for the owner:**
   - PlatformIO-first acceptable, or is native ESP-IDF a hard requirement
     for launch? (§24 D2)
   - Backend-only badges acceptable product-wise? (§24 D3)
   - Resource split in §16 (Arduino pool 4096→2048 MB) acceptable, or does
     the host grow? (§24 D4)
   - Should a user's own `platformio.ini`/`sdkconfig` project files be
     honoured when present in the board folder? (Recommended: `sdkconfig.
     defaults` passthrough in Phase 1; full PIO ini import — no.)

---

## 22. Security and abuse limits

- Compile workers already execute untrusted user code in containers with
  CPU/RAM caps, timeouts, and no network egress by default. **PlatformIO
  breaks the "no egress" property** (toolchain/library downloads): policy is
  an egress allowlist (PlatformIO registry + platform download hosts) enforced
  at the container network level, downloads only during cache-miss builds,
  and the workspace has no route to the backend database network.
- Per-system rate limits (§15.2) run *below* the global compile limit so a
  flood of IDF builds can't starve Arduino compiles (and vice versa).
- Disk quotas: per-workspace cap + LRU eviction (§15.4); toolchain cache is
  shared and read-mostly, sized in §16's volume plan.
- Uploaded project files for native builds are source-only by construction
  (the builder receives the §6.3 filtered set, never arbitrary paths);
  generated build files come from our templates, not user input.
- All new toolchains are permissively licensed (ESP-IDF Apache-2.0, Pico SDK
  BSD-3, PlatformIO Apache-2.0, GCC/binutils GPL-with-runtime-exception as
  shipped by the platforms) — no licence blocker to redistributing worker
  images, but keep the SBOM updated when images grow.

---

## 23. Glossary

- **Artifact** — a compiled output file (hex/bin/uf2/app image) consumed by an emulator.
- **Board env** — the per-instance UI choice (`attrs.env`): arduino / micropython / esp-idf / pico-sdk (§5).
- **Builder** — the backend component that turns sources into artifacts for one system (arduino-cli worker, PlatformIO worker, native workers).
- **ESP-IDF** — Espressif's official SDK/framework for ESP32-family chips (FreeRTOS-based, CMake/`idf.py`).
- **Framework (PIO sense)** — PlatformIO's per-platform build framework (`arduino`, `espidf`, `pico-sdk`).
- **FQBN** — Fully Qualified Board Name (arduino-cli board identifier, e.g. `esp32:esp32:esp32`).
- **MicroPython** — Python runtime env, compiled/shipped differently (no C++ compile).
- **Pico SDK** — Raspberry Pi's C/C++ SDK for RP2040/RP2350 (CMake, `pico_stdlib`).
- **Platform** — PlatformIO's per-silicon-family package (`espressif32`, `raspberrypi`) providing board definitions + framework toolchains.
- **PlatformIO** — OSSIoT build ecosystem (`pio run`) wrapping toolchains behind `platformio.ini`.
- **Pool (resource points)** — the compile worker's fail-fast concurrency budget measured in MB (§15.2).
- **Result cache** — content-hash artifact cache in front of all builders (§9/§17).
- **UF2** — USB Mass Storage firmware file format used by RP2040/RP2350 bootloaders.
- **Workspace cache** — persistent per-hash build directory enabling incremental rebuilds (§15.4).

---

## 24. Decision log

| # | Decision | Status / rationale |
|---|---|---|
| D1 | Runtime compatibility is spiked before pipeline work (Phase 0) | Cheapest place to kill an infeasible env (§13) |
| D2 | PlatformIO-first for ESP-IDF + Pico SDK | One integration, both frameworks; native paths conditional (§10, §19) |
| D3 | New envs are backend-compile only, badged in UI | Browser toolchains infeasible for SDK/IDF class builds (§6.2, §20) |
| D4 | Split compile capacity: Arduino worker 1.5c/3G (pool 2048) + PlatformIO worker 1.5c/3.5G; totals unchanged 8.0c/12.5G | Fits the 8c/16GB host without new hardware (§16) |
| D5 | Arduino libraries are ignored-with-warning in SDK/IDF envs (v1) | Honest failure > silent wrong build (§6.2, §10.4) |
| D6 | API extension is additive (`system`/`framework`/`files`/`artifacts[]`) | Existing clients, tiers and specs unaffected (§9) |
| D7 | Native Pico SDK / ESP-IDF only on Phase 1 evidence | Avoids two heavy toolchain integrations speculatively (§11–12, §19) |
| D8 | No user `platformio.ini` import in v1; `sdkconfig.defaults` passthrough only | We generate build config; user config surface is a later, separate feature (§21 Q5) |

*End of plan. Pick up at Phase 0 (§19) when scheduled.*


