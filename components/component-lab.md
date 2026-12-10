---
title: Component Lab
description: Documentation for the custom component authoring interface.
outline: deep
---


  Home &gt; 
  Components &gt; 
  General &gt; 
  component-lab


# component-lab
component-lab

## Component Preview


  
    
  
  
  
  
  
  
  componen..

    component-lab
  
  
    component-lab
    
      General
      Component
    
  


# Component Lab (`ComponentLab.jsx`)

> **Reconciliation note (2026-12-10):** the Component Lab still exists at
> route `/alignment-lab` (`src/pages/simulationpage/ComponentLab.jsx`,
> 15px `GRID_SIZE` pin grid below), but it is **not** the primary
> custom-component flow. Since Dec 2026 the primary in-simulator authoring
> path is the [Component Creator](../guides/component-creator.md) (palette
> starter → designer panel → Apply/Test from inside a simulation project).
> Use the Lab for pixel-alignment tuning; use the Creator to ship a
> component. The AI Agent can also create/apply components headlessly
> (`agent.createComponent` / `agent.applyComponent`).

The Component Lab is a dedicated developer tool within OpenHW Studio that allows advanced users to design and manifest custom electronic components.

## Authoring Features
* **Visual Sizing:** Users can define the physical `width` and `height` of the component on a 15px grid system (`GRID_SIZE = 15`).
* **Pin Mapping:** Users can drop interactive pins onto the component chassis, defining the exact `x`/`y` coordinates, `id`, and spacing.
* **Manifest Generation:** The lab automatically serializes the visual layout into a standardized JSON Manifest. 
* **Exporting:** Users can copy the generated code to their clipboard or download it directly as `manifest.json` for submission to the backend Component Registry.