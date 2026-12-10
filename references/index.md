---
title: "References & Acknowledgements"
---

# References & Acknowledgements

OpenHW Studio is a complex, modern electronics simulation platform that stands on the shoulders of giants. We are deeply committed to the open-source ethos and recognize that building this ecosystem from scratch would not have been possible without the tireless work of developers, maintainers, and researchers across the globe.

In this section, we professionally acknowledge all third-party open-source projects, simulators, libraries, frameworks, emulators, and technologies that OpenHW Studio builds upon or integrates.

## Our Open Source Commitment

We believe in giving back to the community that makes our work possible. By leveraging mature, reliable open-source components, we ensure that OpenHW Studio remains performant, extensible, and accessible. Every piece of software listed in this section has been carefully chosen and integrated into our stack, and we deeply appreciate the communities maintaining these projects.

## What You Will Find Here

Use the sidebar navigation to explore the different technologies powering OpenHW Studio:

* **Simulation Engine:** Core execution environments for AVR, RP2040, and other architectures.
* **Hardware Emulation:** Libraries providing cycle-accurate emulation of hardware peripherals.
* **Arduino Ecosystem:** How we integrate with official Arduino tools and libraries.
* **UI & Frontend Libraries:** The reactive frontend frameworks and component libraries powering the Studio interface.
* **Backend Technologies:** The scalable server-side stack that handles simulation synchronization, storage, and telemetry.
* **Documentation References:** The datasheets, manuals, and specifications we referenced to ensure accuracy.
* **Open Source Licenses:** A consolidated list of licenses for our dependencies.
* **External Resources:** Curated links for further reading, tutorials, and standards.

---

> "If I have seen further it is by standing on the shoulders of Giants." — Isaac Newton

## Open Source Dependencies

OpenHW Studio heavily relies on the following incredible open-source projects for core functionality. We gratefully acknowledge their contributions to the open-source hardware and emulation ecosystem.

### ESP32-Sim (esp32sim, owner engine)

**Description:** Correction (2026-12-10): ESP32/ESP32-S3/C3/C6 emulation in
OpenHW Studio is provided by the owner **esp32sim** bridge WASM
(`src/engines/esp32sim/esp32sim-bridge.wasm`, runner `esp32sc-runner.ts`),
not Espressif's esp-emulator and not the retired legacy `esp32-emu` SAB
engine. It executes merged Arduino-ESP32 flash images in the browser
worker. See [Board catalog](../platform/board-catalog.md).

### Renode — NOT used

**Description:** Correction (2026-12-10): Renode is **not** the STM32
simulation backend and never shipped in that role. STM32F1/F4 boards run on
the owner `stm32f1-emu` / `stm32f4-emu` WASM engines in browser workers.
The earlier Renode plan is stubbed in
[STM32 Architecture](../architecture/stm32.md).
