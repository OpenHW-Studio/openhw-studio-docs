---
title: "Hardware Emulation"
---

# Hardware Emulation

To bring circuits to life, OpenHW Studio relies on sophisticated hardware emulation libraries that simulate peripheral states, clock cycles, and register interactions. 

<div class="ref-card">
  <div class="ref-header">
    <div class="ref-icon">💻</div>
    <h2 class="ref-title">Microcontroller Peripherals (avr8js / pico-emu / esp32sim / stm32f1-emu / stm32f4-emu)</h2>
    <span class="ref-license">MIT License</span>
  </div>
  <div class="ref-desc">
    The board engines do more than execute instructions; they provide emulation of complex hardware peripherals, including Timers, USART, SPI, I2C (Two-Wire), and Analog-to-Digital Converters (ADC). (Correction 2026-12-10: rp2040js is not used; RP2040/RP2350 run on pico-emu, ESP32 on esp32sim, STM32 on stm32f1-emu/stm32f4-emu — see [Board catalog](../platform/board-catalog.md).)
  </div>
  <div class="ref-usage">
    <strong>Usage in OpenHW Studio:</strong> We hook into these emulated hardware peripherals to synchronize the visual states of components (like LEDs, screens, and motors) with the internal MCU state.
  </div>
  <div class="ref-actions">
    <a href="https://github.com/wokwi/avr8js" target="_blank" class="ref-btn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
      GitHub (avr8js)
    </a>
    <a href="../platform/board-catalog.md" target="_blank" class="ref-btn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
      Board catalog (pico-emu)
    </a>
  </div>
</div>
