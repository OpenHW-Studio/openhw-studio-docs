# Autowiring v2

> **Status (2026-12-10): stub.** Earlier revisions of this file contained
> the upstream `wasm-pack-template` README verbatim (Rust/WASM template
> boilerplate with Travis/Discord badges) — it never described OpenHW
> autowiring. It has been replaced with this redirect; the template text
> remains in git history.

## Current autowiring

- Worker: `OpenHW-studio-frontend/src/workers/autowiring.worker.ts`, hook
  `src/hooks/useAutowiring.ts`.
- Engine: Rust WASM in `src/wasm/autowiring/openhw_studio_autowiring_engine.*`
  (source repo `openhw-studio-autowiring/` in the workspace; pkg mirrored
  into the frontend). Pins are kept in sync with
  `npm run check:autowiring-pins` (`scripts/gen-autowiring-pins.mjs`) and
  `npm run sync:autowiring-wasm` / `check:autowiring-wasm`.
- Behaviour/support status: see [Autowiring](./autowiring.md).
