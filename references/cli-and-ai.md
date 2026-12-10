---
title: "CLI & Integration"
---

# CLI & Integration

The OpenHW Studio CLI bridges the web-based simulation environment with local development workflows, utilizing modern integration protocols and terminal frameworks.

<div class="ref-card">
  <div class="ref-header">
    <div class="ref-icon">🔌</div>
    <h2 class="ref-title">Model Context Protocol (MCP)</h2>
    <span class="ref-license">MIT License</span>
  </div>
  <div class="ref-desc">
    An open standard that enables AI models to securely interact with local data sources and tools.
  </div>
  <div class="ref-usage">
    <strong>Usage in OpenHW Studio:</strong> The core architecture of the `openhw-studio-cli` is built around the MCP SDK, allowing intelligent agents and local tools to interface with the simulator's hardware models and tests. Separately (2026-12-10), the live simulator itself is agent-driveable: `openhw-studio-agent-relay` exposes MCP tools (`agent.*`, v1) to an external agent over `ws://127.0.0.1:8765/agent` rooms — see <a href="../guides/ai-agent.md">AI Agent &amp; MCP</a>. The in-browser panel is not an LLM chat and holds no model keys.
  </div>
  <div class="ref-actions">
    <a href="https://modelcontextprotocol.io/" target="_blank" class="ref-btn">
      🌐 Official Website
    </a>
  </div>
</div>

<div class="ref-card">
  <div class="ref-header">
    <div class="ref-icon">💻</div>
    <h2 class="ref-title">Commander.js</h2>
    <span class="ref-license">MIT License</span>
  </div>
  <div class="ref-desc">
    The complete solution for node.js command-line interfaces.
  </div>
  <div class="ref-usage">
    <strong>Usage in OpenHW Studio:</strong> Powers the robust terminal interface, argument parsing, and command routing for the OpenHW Studio CLI.
  </div>
  <div class="ref-actions">
    <a href="https://github.com/tj/commander.js" target="_blank" class="ref-btn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
      GitHub
    </a>
  </div>
</div>

<div class="ref-card">
  <div class="ref-header">
    <div class="ref-icon">🔌</div>
    <h2 class="ref-title">SerialPort</h2>
    <span class="ref-license">MIT License</span>
  </div>
  <div class="ref-desc">
    Access serial ports with JavaScript.
  </div>
  <div class="ref-usage">
    <strong>Usage in OpenHW Studio:</strong> Enables the CLI to communicate natively with physical hardware devices, bypassing browser restrictions for local workflows.
  </div>
  <div class="ref-actions">
    <a href="https://serialport.io/" target="_blank" class="ref-btn">
      🌐 Official Website
    </a>
  </div>
</div>
