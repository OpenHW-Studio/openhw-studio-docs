# Developer guide

Local workflow for the frontend, emulator, gateway and this documentation
repository. Paths below are relative to the workspace root
(`~/Documents/simulator`) unless stated.

[Back to the platform index](./README.md).

## Services and ports

| Service | Directory | Command | Endpoint |
| --- | --- | --- | --- |
| Frontend (Vite dev) | `OpenHW-studio-frontend/` | `npm run dev` | `http://localhost:5173` |
| Backend API / compiler | `openhw-studio-backend/` | repository's normal start script | `http://localhost:5000/api` — health check `http://localhost:5000/api/health` |
| Unified IoT gateway | `openhw-unified-gateway/` | `./openhw-gw` (or `go run .`) | `127.0.0.1:5030`, WebSocket `/api/network-gateway`; `GATEWAY_PORT` overrides |
| This documentation site | `openhw-studio-docs/` | `npm run docs:dev` | `http://localhost:5174` (VitePress, `base: /docs/`) |
| AI Agent relay (optional, dev-only) | `openhw-studio-agent-relay/` | `npm run start` (`node dist/index.js`) | MCP server + `ws://127.0.0.1:8765/agent` rooms; simulator bridge enabled with `?agent=1` — see [AI Agent & MCP](../guides/ai-agent.md) |

The frontend README's environment table lists `VITE_API_BASE_URL` default
`http://localhost:5001/api`, while its sample `.env` uses `http://localhost:5000/api`.
Local runs in this workspace use **:5000**; keep `.env` and the live backend in
agreement. Board attributes select the gateway explicitly (for example
`gateway:1`, `gatewayUrl`, or `--gateway ws://127.0.0.1:5030/api/network-gateway`).

Check the services before every e2e run:

```sh
curl -s -o /dev/null -w '%{http_code}\n' localhost:5173
curl -s -o /dev/null -w '%{http_code}\n' localhost:5000/api/health
```

If one is dead, relaunch it detached (for example
`setsid nohup <command> >/tmp/<service>.log 2>&1 &`). The gateway process
should be listening on :5030; WiFi/Ethernet/BLE-room cells require it.

## E2E rules (non-negotiable)

- Run **serially per file**: `npx playwright test <spec> --workers=1`. Run
  different files in separate shells with staggered starts if you need
  parallel batches.
- Point all temp directories at the repo's own folder:
  `TMPDIR=$PWD/.tmp-vitest TEMP=$PWD/.tmp-vitest TMP=$PWD/.tmp-vitest`.
- **No source edits mid-run.** Vite HMR reloads pages and destroys the
  evaluate context; that produces navigation flakes that look like engine
  failures. Several specs use a no-HMR static server for this reason.
- Prefer a warm page and two back-to-back measurements for performance cells.
  Report dips and timeouts instead of hiding them; do not weaken an assertion
  to make a run green.
- Verify the repo-pinned bytes before claiming a cell proves anything:
  `npm run check:engine-bytes` must report the repo side OK.
- `npm run build` must stay green; revert the build's `public/version.json`
  noise (`git checkout -- public/version.json`) before committing.

```sh
cd OpenHW-studio-frontend
TMPDIR=$PWD/.tmp-vitest TEMP=$PWD/.tmp-vitest TMP=$PWD/.tmp-vitest \
  npx playwright test tests/e2e/<spec>.spec.js --workers=1
```

## Adding a board

1. **Emulator repo** (`openhw-studio-emulator/`): add
   `src/components/<id>/` with a `manifest.json` (unique `type`, `group:
   Boards`, pin list and board metadata), the board artwork and a
   `schematic.ts` exporting `{ width, height, refPrefix, pins, body, source }`.
   Export the symbol from `src/components/index.ts` (`SCHEMATICS`). Stubs can
   be regenerated with `node scripts/gen-schematics.mjs`; add the
   `HAND-WRITTEN OVERRIDE` marker to keep a custom symbol. See
   `docs/schematic-view.md` in the frontend for how symbols are consumed.
2. **Frontend registry**: add a `BOARD_FAMILIES` entry in
   `src/worker/boards-registry.ts` with exact match tokens (specific before
   generic), `railVoltage`, `engine`, `runner`, `capabilities`, `firmware`,
   `language` and explicit `limits`. If the board needs a new engine, add its
   resolution to `src/worker/execute.ts` and an `importEngine`/Vite alias
   entry; do not scatter deep relative imports into owner folders. Keep
   aliases (for example `openhw-pi4` → rp4a) in the catalog, pin map and
   board-language resolver too.
3. **Assets**: commit firmware/ROM/WASM into the repo mirrors
   (`src/engines/<engine>/`, `public/vendor/board-engines/<engine>/`,
   `public/wasm/`, `public/firmware/`) and record provenance/hashes next to
   them.
4. **Tests and tracker**: write a host-truth e2e spec (assert what the host or
   engine observed, not a guest "OK"), add the engine's hashes to
   `matrix.md`, and update the [board catalog](./board-catalog.md) and
   [verification status](./verification.md) here.
5. **Docs navigation**: if you add a page to this repository, add its link to
   `.vitepress/config.mts` (`nav`/`sidebar`) and to the
   [platform index](./README.md).

## Adding a component

- **In-simulator (users / prototypes):** the Component Creator places a
  starter folder under `project/components/<type>/` and live-applies it via
  Apply/Test — no emulator-repo edit needed. See
  [Component Creator](../guides/component-creator.md).
- **Built-in (developers):** create
  `openhw-studio-emulator/src/components/<id>/manifest.json` plus the
  model implementation; export any schematic symbol from
  `src/components/index.ts`. The frontend attaches `SCHEMATICS` to
  `COMPONENT_REGISTRY` in
  `src/pages/simulationpage/utils/emulatorLoader.js`; components without a
  symbol still get a deterministic manifest-derived rectangle.
- Keep autowiring data in sync: `npm run check:autowiring-pins` in the frontend
  (generator `scripts/gen-autowiring-pins.mjs`).
- Prove the component with a cell that inspects the live host model and a
  guest needle. Note that UI/SVG work is owned by another agent: report
  UI-side bugs rather than taking over those files.
- Document the component in `openhw-studio-docs/components/` if user-facing,
  and record any engine limitation in
  [known gaps](./known-gaps.md).

## Refreshing engine bytes

Follow [Engine bytes: pinning and refresh](./engine-bytes.md) in full. The
short form is: check before → confirm the owner build is clean → copy glue +
wasm + facade from **one** build into every repo mirror → check after →
`npm run build` (revert `version.json`) → `npx vitest run` → re-run that
engine's e2e cells → update the hash tables. Never take files one at a time
from a folder whose glue and wasm have different mtimes.

## Branch and push policy

- Work on branch `md`. **Do not push** unless the user explicitly says so.
- Keep `npm run build` green and remove build-only noise from
  `public/version.json` before committing.
- Commit documentation changes locally in the docs repository with a clear
  `docs(...)` message. This subagent's scope is limited to
  `openhw-studio-docs/`; other repositories are read-only for research.

[Back to the platform index](./README.md).
