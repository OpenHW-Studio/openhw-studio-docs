# OpenHW Emulator - Simulation Engine

> The core simulation engine and component registry for the OpenHW Studio platform. It provides circuit validation logic and shared component manifests; CPU/board emulation is provided by the frontend workers over multiple engines (`avr8js`, `pico-emu`, `esp32sim`, `stm32f1-emu`, `stm32f4-emu`, `8086emu`, Pyodide/unkernel/sbc-emu for Pi boards — see [Board catalog](../platform/board-catalog.md)).

---

## Overview

The Emulator package is a shared library that defines how components behave and how the simulation runs. It is consumed by both the **Frontend** (as a Web Worker) and can be run as a standalone **Node.js server** for validation or remote simulation services.

### Key Responsibilities:
- **CPU Emulation**: the emulator package defines component *models*; the
  CPUs they attach to run in frontend runners. AVR boards wrap `avr8js`
  (ATmega328P/2560); Pico uses `pico-emu` (fused-loop JIT build), all ESP32
  boards use `esp32sim` (the old `esp32-emu` engine is retired), STM32F1/F4
  use `stm32f1-emu`/`stm32f4-emu`, retro boards use `8086emu`.
- **Component Registry**: Defines the JSON manifests for all supported components (LEDs, LCDs, Motors, etc.).
- **Circuit Validation**: Implements a graph-based validation engine to detect wiring errors (e.g., short circuits, missing resistors) before simulation starts.
- **Pin Logic**: Handles the digital and analog signal mapping between the CPU and virtual components.

### Runtime Notes (March 2026; updated Dec 2026)
- Dec 2026: legacy `esp32-emu` retired (all ESP32 on esp32sim, CAM via the
  `ai-thinker-cam` preset); Pico fused-loop JIT; STM32F4 TB-clock/DHT
  fine-stepping; `DISCO_F407VG` is the 16th browser-compile FQBN.
- Custom components can now be authored inside the simulator project via
  the [Component Creator](../guides/component-creator.md) (or the AI
  Agent's `agent.createComponent`) — built-in components still live in
  this package under `src/components/<id>/`.
- RP2040/Pico simulation paths now use validated firmware vector loading to avoid invalid-memory execution loops from malformed firmware payloads.
- Frontend code explorer supports per-file disable/enable via `.disabled` suffix; disabled files are ignored during source selection.

---

## Project Structure

```
openhw-studio-emulator/
├── src/
│   ├── components/         # Manifests and logic for all virtual components (Entry Point)
│   │   └── index.ts        # Library exports
│   ├── circuit-validation/ # Graph-based wiring safety checker
│   ├── avr/               # AVR CPU orchestration logic
│   └── server.js          # Standalone WebSocket/HTTP simulation server
├── package.json
└── README.md
```

---

## Usage

### In the Frontend
The frontend links to this package via `npm link` and imports component definitions. The simulation execution loop runs inside a Web Worker (`simulation.worker.ts`) using the logic exported from here.

### Standalone Server
You can run a standalone simulation server that accepts hex files and streams pin states via WebSockets:

```bash
npm install
npm start
```
The server will start on port `8080` (default).

---

## Development & Linking

To use this local package in the frontend during development:

1. **Register the link**:
   ```bash
   cd openhw-studio-emulator
   npm link
   ```

2. **Link from frontend**:
   ```bash
   cd ../OpenHW-studio-frontend
   npm link @openhw/emulator
   ```

---

## Deployment Note (Vercel & Docker)

When deploying to **Vercel** or other cloud platforms, ensure that you are using the package version from GitHub (e.g., `"@openhw/emulator": "github:OpenHW-Studio/openhw-studio-emulator#develop"`) in your `package.json`.

For **Docker** environments, you can mount the local emulator folder to the container and set the `EMULATOR_PATH` environment variable in your `docker-compose.yml`:

```yaml
services:
  backend:
    environment:
      - EMULATOR_PATH=/usr/src/openhw-studio-emulator
    volumes:
      - ./openhw-studio-emulator:/usr/src/openhw-studio-emulator
```

---

*Part of the OpenHW Studio platform. See also: [OpenHW-studio-frontend](../OpenHW-studio-frontend) and [openhw-studio-backend](../openhw-studio-backend).*



