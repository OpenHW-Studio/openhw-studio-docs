---
title: Console, Code/Blocks/Serial tabs and panels
description: Current simulator chrome behaviour — always-labelled right-panel tabs, bottom console tabs (active labelled, inactive icon-only), inline zoom pill and the Explorer toggle.
outline: deep
---

# Console & Panels

Current behaviour of the simulator's tab chrome (frontend commits
`051e6d9b` and `e753783b`, Dec 2026, which restored the pre-experiment
layout):

## Right panel tabs — always labelled

The **Code / Blocks / Serial** tabs in the right panel always show their
names (equal-width, icon + label). They do not collapse to icon-only.
Switching tabs: Code ↔ Blocks is locked by mode (Blocks mode generates
read-only code; editing in Code view-switches back to the Code tab), and
Serial is the per-board serial monitor (`SerialTabPanel` /
`SerialTabBar`, split view for a second board).

The **Explorer** toggle (file explorer beside the editor) also keeps its
label at all times; it does not collapse to an icon outside the Code tab.

## Bottom console tabs — active labelled, inactive icon-only

The bottom simulation console (`SimulationConsole.jsx`) mirrors the right
toolbar pattern: the **active** console tab shows icon + name, **inactive**
tabs show icon only. The name is preserved for assistive technology —
inactive tabs keep their `title` tooltip and `aria-label`, and the Pi
console test ids are unchanged. Console output includes per-Pi tabs
(`Console → Pi Console (<family>)`) for Pyodide / unkernel / rp4b boards;
input goes through the existing `SERIAL_INPUT` worker message with
`targetBoardId` (see [Board catalog](../platform/board-catalog.md)).

## Canvas zoom pill

Zoom is the inline pill (zoom-out button, percentage, zoom-in button,
always visible) from `CanvasBottomControls.jsx` — not a popover control.

> TODO verify: exact console tab set (Serial / Pi / telemetry / agent) can
> change with enabled features; this page records the label behaviour, not
> an exhaustive tab inventory.
