---
title: AI Agent, MCP relay and tools
description: How an external agent drives the live simulator — bridge, localhost relay, rooms, the v1 tool list, schemas, progress, undo and memory. The in-browser panel is not an LLM chat.
outline: deep
---

# AI Agent & MCP Relay

Simulator AI Agent v1 (merged 2026-12-10, `feat/simulator-ai-agent`, plus the
v1-limitations fixes in `b1b52cd1`) lets an **external** agent — for example
the OpenCode agent running on the developer's machine — observe and drive a
live simulator tab through MCP tools. It is MCP-first: the browser panel is
an observer/manual-control surface, **not** an LLM chat box and there is no
in-browser "bring your own key" (BYOK) model call. The external agent brings
its own model and credentials; nothing model-related runs in the page.

## Topology

```
external agent ──MCP──▶ openhw-studio-agent-relay ──WS──▶ AgentBridge (tab)
   (opencode etc.)       ws://127.0.0.1:8765/agent        └─▶ AgentBackend
                                                              └─▶ window.OpenHWAgent (panel)
```

- **Relay:** `openhw-studio-agent-relay` (localhost, dev-only). MCP server +
  WebSocket rooms. Start it with `npm run start` in that repo
  (`node dist/index.js`); `npm run verify` smoke-tests it.
- **Bridge:** `OpenHW-studio-frontend/src/agent/bridge.ts`. Dialled only when
  enabled: `?agent=1` on the simulator URL or
  `localStorage.openhw.agentBridge=1`. Default relay URL
  `ws://127.0.0.1:8765/agent`, overridable with `?agentRelayUrl=` /
  `?relayUrl=`, `VITE_AGENT_RELAY_URL`, or the bridge constructor.
  Auto-reconnects with backoff.
- **Panel:** `src/agent/panel.jsx`, mounted by `SimulatorPage` only when the
  bridge is enabled. Calls `window.OpenHWAgent` directly (no WS hop).

## Rooms (per-client)

A bridge joins one relay *room*; the relay routes MCP calls to the bridge in
that room. Precedence (bridge side, kept in sync with the relay's MCP side):

1. explicit `room` argument to `createAgentBridge`
2. page URL `/simulator?agent=1&room=<name>`
3. `?room=` on the relay URL (explicit argument, `?agentRelayUrl=` page
   param, or `VITE_AGENT_RELAY_URL`)
4. `localStorage.openhw.agentRoom`
5. `dev1` (default)

Room names must match `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`. The resolved room is
sent in `bridge/hello` and stamped on the WS URL.

## Tools (AGENT_TOOLS_VERSION = 1)

Defined in `src/agent/tools.schema.ts` (byte-synced schema copy in the relay),
executed in `src/agent/backend.ts`. The v1 additive tools kept
`AGENT_TOOLS_VERSION` at 1 (wire-compatible), so a v1 relay and v1 frontend
must agree on the schema — the relay refuses to start on a version mismatch.

| Group | Tools |
| --- | --- |
| Canvas | `agent.getProject`, `agent.place`, `agent.move`, `agent.delete`, `agent.setAttr`, `agent.wire`, `agent.unwire`, `agent.validateCircuit`, `agent.readComponent`, `agent.reloadComponents`, `agent.snapshot` |
| Run | `agent.setFirmware`, `agent.run`, `agent.stop`, `agent.interact`, `agent.serialInput`, `agent.startCapture`, `agent.getTrace`, `agent.assert`, `agent.bridgeStatus` |
| Files (v1) | `agent.getFiles`, `agent.readFile`, `agent.writeFile`, `agent.patchFile`, `agent.deleteFile` |
| Compile (v1) | `agent.compile` — compiles via the real `compileCode` path (browser packs or backend fallback); no faked success |
| Components (v1) | `agent.createComponent`, `agent.applyComponent` |
| Telemetry/memory (v1) | `agent.telemetrySummary` (bounded), `agent.memoryRead`, `agent.memoryWrite`, `agent.undoLast` |

Mutating tools (`place`, `move`, `delete`, `setAttr`, `wire`, `unwire`,
`writeFile`, `patchFile`, `deleteFile`, `createComponent`, `applyComponent`,
`memoryWrite`) snapshot project + component-registry state **before** they
run, so `agent.undoLast` can restore. Undo is registry-aware: types injected
since the snapshot (e.g. by `agent.applyComponent`) are unregistered —
built-in and hidden-alias entries are guarded — overwritten entries and the
catalog are restored, and the result reports `unregisteredTypes` /
`restoredTypes`. Snapshot depth is 10.

## Validation, progress and time limits

- **Schemas enforced twice.** The relay validates with its Zod/MCP schemas;
  the frontend re-validates with full `TOOL_SCHEMAS` validation
  (`validateToolCall`: types, enums, nested objects,
  `additionalProperties`) before executing. A name that passes one side and
  fails the other is rejected, never silently coerced.
- **Progress heartbeat.** `agent.run` and `agent.compile` emit
  `tools/progress` (backend phases via `opts.onProgress`, plus a 5 s ticker
  from the bridge). The relay resets its idle timer on progress with a
  10-minute overall cap. `agent.run`'s `capture.budgetMs` is clamped to
  500 ms … 180 s (default 3 s when no budget/`forMs` is given).
- **Memory.** `project/.agent/memory.md`, 32 KB cap, agent-maintained notes
  that survive in the project file store; `project/components/` and
  `project/.agent/` are exempt from the board-file prune/adopt effect so
  agent-created folders survive canvas changes.

## Panel

When enabled, the panel shows: connection status (bridge / relay / room /
tools version), a manual tool palette (run any tool with JSON args, with
example args per tool), the external activity log (relay-driven calls, fed
by the backend call log), trace tables with PASS/FAIL assert chips, and the
memory editor. It polls bridge state and the call log once a second.

## What it is not

- Not an LLM chat and not BYOK: no model API key is entered or stored in the
  simulator. If your agent needs a key, it lives in the agent's own config
  on your machine.
- Not a production/default-on feature: the bridge is off unless `?agent=1`
  (or the localStorage flag) is set, and the relay is localhost dev tooling.

## Verification

The v1 merge was verified with a 26/26 MCP test against a live
relay + Vite + page, plus the `agent-relay` and `agent-e2e-loop` specs; the
limitations fix re-verified schema enforcement, heartbeat timeouts,
registry-aware undo and per-client rooms.
