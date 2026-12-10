---
title: Component Creator (in-simulator)
description: Create, shape and test a custom component without leaving the simulator — placement starter, designer panel, Apply/Test and publish.
outline: deep
---

# Component Creator

The Component Creator is the in-simulator custom-component flow (v1, merged
2026-12-10 as `feat/component-creator`). It replaces the old standalone
Component Editor page as the primary authoring path. The older Component Lab
at `/alignment-lab` still exists for pixel-alignment work; see
[Component Lab](../components/component-lab.md).

## Place the starter

1. In the palette, place **Create Component** (`openhw-create-component`, a
   dashed placeholder entry).
2. Placing it auto-creates `project/components/my-component/` in the editor
   store — `manifest.json`, `ui.tsx`, `logic.ts`, `validation.ts`,
   `index.ts`, `schematic.ts` and `doc/index.html` — places a placeholder
   instance bound to that folder by `attrs.creatorFolder`, and opens
   `manifest.json`. A second placement uses `my-component-2`, and so on.
3. The file explorer shows a **Components** section
   (`project/components/<type>/`) with a folder menu: **Apply/Test**,
   **Export ZIP**, **Delete folder**.

Code: `src/pages/simulationpage/utils/componentCreatorStarter.js` (starter
file-set), `useComponentPlacement.js` (placement side effects).

## Designer panel

Opening an active component file (lazy-loaded, to the right of the Monaco
editor, `ComponentCreatorPanel.jsx`) gives four tabs:

| Tab | What it does |
| --- | --- |
| **Visual** | Debounced live preview of `ui.tsx` (SVG `String.raw` mode and plain React mode). Edit `ui.tsx` in the editor and preview here. |
| **Bounds** | Canvas width/height plus numeric `BOUNDS` editing and drag/resize with 24px snapping; writes back to `ui.tsx` / `manifest.json`. |
| **Pins** | Click-place and drag pins on an overlay, or edit the pin table / retake the pin list; writes `manifest.pins`. |
| **Docs** | Renders `doc/index.html` in a sandboxed `srcDoc` iframe. |

**Run Checks** runs the Step-7-style checks (Babel transpile plus a smoke
test of the logic class) and reports issues inline before you apply.

## Apply/Test and publish

- **Apply/Test** uses the shared loader
  `src/pages/simulationpage/utils/componentCreatorRegister.js`
  (transpile → assert → eval → register) — the same code path as ZIP upload
  (`useComponentZipUpload.js`). It swaps the bound starter instance to the
  real component type, preserving id and position. If wires reference pins
  you removed, the instance is kept and a warning is shown.
- **Publish/Submit** submits via the existing `submitCustomComponent`
  service (with the offline enqueue when the backend is unreachable), then
  registers locally.
- **Export ZIP** packages the folder for sharing or for adding to the
  emulator repository by hand.

## Creating components with the AI Agent

The AI Agent can do the same job headlessly: `agent.createComponent`
copies these starter templates into `project/components/<type>/`, and
`agent.applyComponent` runs the same transpile+assert+inject path. See
[AI Agent & MCP](./ai-agent.md).

## Authoring built-in components (developers)

Built-in components still live in `openhw-studio-emulator/src/components/<id>/`
with a manifest, logic, UI, validation and schematic (see
[Adding a component](../platform/developer-guide.md) and the
[component signal API](../protocol-api.md)). The Creator is a user-facing
way to prototype the same shape inside a project; a Creator component only
becomes built-in once it is submitted and merged into the emulator package.

## Verification

`tests/e2e/component-creator.spec.js` covers place → panel → checks →
apply/palette/canvas → second (`-2`) folder → bounds/pins/docs.
