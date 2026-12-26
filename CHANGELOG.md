# Changelog

## 1.1.1 (2026-12-26)

- Descriptions lead with what Adwave does: advertise on many channels from one budget.
- The Cursor manifest asks for the `mcp:read` and `mcp:write` scopes by name.
- README: scopes, Perplexity steps, current ChatGPT and Claude Code steps, and a note
  that sign-up without a browser is for new accounts only.

## 1.1.0 (2026-10-27)

- One plugin for every agent: Agent Plugins 1.0 manifest (ChatGPT and Codex, Cursor,
  VS Code, Copilot CLI, Kiro), Claude Code plugin and marketplace, Cursor Marketplace
  manifest, Gemini CLI extension, and an MCP Registry entry.
- Sign in with OAuth everywhere; no API key to paste. The Cursor manifest uses the
  `cursor-mcp` client, which also covers Grok Bot and grok.com.
- Renamed to Adwave. The MCP server URL is unchanged.
- Codex and ChatGPT workspaces can install from this repo
  (`.agents/plugins/marketplace.json`).
- One skill, `adwave`, that says when to use Adwave, how to connect, and which calls
  spend money and need the person's yes.

## 1.0.0 (2026-08-19)

- First Cursor Marketplace plugin (`waverunner`), API key header.
