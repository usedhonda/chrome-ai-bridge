# Changelog

All notable changes to this project will be documented in this file.

This project began as a fork of [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) by Google LLC. Since v3 it is an independent implementation that shares no runtime code with upstream.

## [3.0.7] - 2026-11-29

### Changed

- The `ask-ai` skill now states, in its description and in a dedicated section, that Gemini cannot read GitHub. Callers pass code with `--context`, paste PR diffs, issues and logs into the request, and do not send Gemini a GitHub URL to inspect. The playbook's Gemini audit step and the README example follow the same rule.

## [3.0.6] - 2026-11-28

### Added

- `skills/ask-ai/references/coding-playbook.md`: coding know-how for calling agents, drafted by ChatGPT Pro and extended with Gemini Carbon's advice. It covers task routing, bounded Pro PR requests, Gemini context selection and answer shape, quick checks on Gemini code, a design-first loop (Gemini designs, the caller checks its assumptions, Pro implements the PR, Gemini audits the diff), review loops, new conversations and final verification.

### Changed

- Gemini prompts: Gemini states its assumptions about unseen code, treats the newest copy of a file as authoritative, returns complete changed blocks anchored to function names instead of whole files or hand-counted hunks, and gives a self-contained answer without leaving work for the ChatGPT Pro workflow.
- A Gemini continuation no longer tells Gemini to check GitHub. Earlier PRs are listed for reference only.
- ChatGPT prompts ask Pro to push an early commit and open a draft PR at the first useful checkpoint on every request, and to separate the commands it ran from checks it only reasoned through.
- The request template gains fields for runtime rules, facts already checked locally, the answer shape, and files changed since the last turn.

## [3.0.5] - 2026-11-28

### Changed

- Gemini requests now require the Carbon model with 思考レベル 高, recorded as both, such as `Carbon, 思考レベル: 高`. Neon and Hydrogen are rejected.
- Gemini prompts now open with its role and limits: a coding agent is consulting it, it cannot read the repository even when public, it should answer from the supplied code and name anything missing, it does not implement or offer PRs (ChatGPT Pro handles those), and it cannot run the project. Callers no longer need to repeat this in each request.

## [3.0.4] - 2026-11-26

### Changed

- Gemini requests now require the Neon model with 思考レベル 高 (High thinking), recorded as both, such as `Neon, 思考レベル: 高`. The former Thinking mode label is no longer accepted, and Hydrogen, Carbon, Auto and lower thinking levels are rejected.

## [3.0.3] - 2026-11-23

### Added

- When the provider says a conversation reached its length limit, `ask-ai` closes the run and continues in a new conversation instead of reusing the old one. With `--new-chat`, the new prompt is self-contained: CAB adds PRs verified in earlier runs, a note that earlier progress is not evidence, and an optional `--handoff-file`.

## [3.0.2] - 2026-11-18

### Changed

- Attribute v3 source files to their author and document the project's independence from upstream chrome-devtools-mcp. No behavior change.

## [3.0.1] - 2026-11-18

First published v3 release. The `v3.0.0` Git tag marks an intermediate commit and was never published to npm.

### Changed (breaking)

- The calling agent (Claude Code or Codex) now operates ChatGPT/Gemini with its own browser tools. `cab` prepares requests, persists per-project conversation URLs and send state, and verifies results (ChatGPT: real GitHub PR; Gemini: final answer).
- Shared `ask-ai` skill works unchanged from both Claude Code and Codex.
- Node.js 22.18+ required. Zero runtime dependencies; tests run TypeScript directly via Node type stripping.

### Removed

- The v2 Chrome extension, relay/daemon, CDP drivers, network interception, MCP tool layer, `plugin-api` export, `cab legacy`, and all related scripts and documents.
- The unrelated Discord read-only collector.

## [2.2.0] - 2026-02-07

### Added

- **Agent Session Isolation**: Per-agent session management for Agent Teams support
  - New `session-manager.ts`: V2 session format with agent-based isolation
  - New `agent-context.ts`: Agent ID generation and connection state management
  - Automatic V1→V2 migration (legacy projects become `legacy-{name}` agents)
  - TTL-based cleanup of stale agent sessions
  - Configurable via `CAI_SESSION_TTL_MINUTES`, `CAI_MAX_AGENTS`, `CAI_CLEANUP_INTERVAL_MINUTES`

### Changed

- Session file format upgraded from V1 (project-based) to V2 (agent-based)
- `getSessionConfig()` now validates environment variables (rejects negative/zero values)

### Removed

- V1 session functions from `fast-chat.ts` (`saveSession`, `loadSessions`, `getPreferredSession`, `clearGeminiSession`)
- Unused `removeAgentConnection()` from `agent-context.ts`

## [2.1.0] - 2026-02-05

### Added

- **Network-Native Stream**: Response extraction via CDP Network domain instead of DOM selectors
  - ChatGPT: Intercepts `delta_encoding v1` SSE stream from `/backend-api/f/conversation`
  - Gemini: Intercepts `StreamGenerate` chunked response with double-encoded JSON
  - Markdown/LaTeX formatting preserved in raw output, stripped for plain text
  - Thinking mode (ChatGPT) content automatically filtered
- `NetworkInterceptor` class for CDP network event capture and protocol parsing
- CDP event listener API (`CdpClient.on()`/`.off()`) for real-time event subscription
- `test:network` script for protocol inspection and debugging

### Changed

- **Response extraction strategy**: Network interception is now the primary source (DOM extraction as fallback)
- Extension version bumped to 2.0.22

### Why this matters

- **No more selector breakage**: UI changes by ChatGPT/Gemini no longer break response extraction
- **Richer output**: Markdown formatting, LaTeX equations, and structured content are preserved
- **More reliable**: Direct protocol parsing vs fragile DOM text extraction
- **100% word overlap**: Network extraction matches DOM extraction with perfect accuracy

## [2.0.1] - 2026-01-30

### Added

- Detailed debug logging to extension for troubleshooting

### Fixed

- Prefer existing tabs for ChatGPT connections
- Add page load wait and debug output
- Auto-copy `src/extension` to `build/extension` on build
- **ChatGPT/Gemini send button**: Use JavaScript `button.click()` instead of CDP coordinate-based click (more reliable)
- **Message count detection**: Get assistant count after send success instead of before loop (fixes empty response issue)
- **Gemini mic button detection**: Add multilingual support (マイク, mic, microphone, voice)

## [2.0.0] - 2026-01-29

### Breaking Changes

- **Removed Puppeteer dependency**: The server no longer launches Chrome directly
- **Extension-only mode**: All browser communication now goes through Chrome extension
- **CLI options removed**: `--headless`, `--loadExtensionsDir`, `--channel`, etc. are no longer supported
- **Tools reduced from 20+ to 5**: Focus on AI consultation, debugging tools only

### Changed

- Architecture switched from Puppeteer to Chrome Extension + CDP
- Connection flow now uses Discovery Server (port 8766) and WebSocket relay

### Added

- `ask_chatgpt_gemini_web` - Query both AIs in parallel (recommended)
- `take_cdp_snapshot` - Debug tool for inspecting page state
- `get_page_dom` - Debug tool for querying DOM elements

## [1.1.24] - 2026-01-28

### Added

- `get_page_dom` tool for querying DOM elements with CSS selectors

## [1.1.23] - 2026-01-27

### Fixed

- Remove noisy polling log from extension

## [1.1.22] - 2026-01-27

### Fixed

- Restore discovery polling on extension startup

## [1.1.21] - 2026-01-26

### Added

- `take_cdp_snapshot` tool for debugging CDP page state

### Fixed

- Simplify background.mjs and add `ask_chatgpt_gemini_web` to FAST_TOOLS
- Clean up relay servers on timeout
- Fix Map proxy error

## [1.1.x] - 2026-01-20 to 2026-01-25

### Added

- Fast CDP architecture for ChatGPT/Gemini web automation
- CDP mouse events for improved send button reliability
- Tab reuse support for Gemini

### Fixed

- ChatGPT send button stability improvements
- Gemini send button reliability

## [1.0.22] - 2026-01-15

### Added

- Auto bring Chrome to front on login detection

## [1.0.21] - 2026-01-14

### Added

- Phase 4: `open -g` + `puppeteer.connect()` for macOS background launch

## [1.0.18] - 2026-01-12

### Added

- `--focus` option for Chrome window focus control

## [1.0.17] - 2026-01-11

### Fixed

- Use innerText + event dispatch for Gemini input

## [1.0.16] - 2026-01-10

### Fixed

- Use Shift+Enter for newlines in Gemini to prevent auto-send

## [1.0.15] - 2026-01-09

### Fixed

- Use Puppeteer keyboard.type() for Gemini text input

## [1.0.14] - 2026-01-08

### Fixed

- Prevent MCP server shutdown on Esc cancel

## [1.0.13] - 2026-01-07

### Added

- Immediate monitoring feedback on login wait start
- 5-minute timeout with progress display for login wait

## [1.0.x] - 2026-01-01 to 2026-01-06

### Added

- Extension Bridge for connecting to existing Chrome tabs
- URL-based tab connection with `--attachTabUrl`
- Multi-language login detection (12 languages)
- Session persistence across tool calls
- Auto-logging to `.local/chrome-ai-bridge/history.jsonl`

### Fixed

- Various Gemini input and response detection improvements
- ChatGPT response extraction reliability

## [0.7.0] - 2025-12-15

### Added

- Dedicated profile architecture
- Bookmark injection system
- `--loadExtension` CLI flag for Chrome extension loading

## [0.6.x] - 2025-12-01 to 2025-12-14

### Added

- Hot-reload development mode (`MCP_ENV=development`)
- Plugin architecture with `MCP_PLUGINS` environment variable

### Changed

- Simplified extension tools (list, reload, debug)

## [0.5.x] - 2025-11-15 to 2025-11-30

### Added

- Initial fork from Chrome DevTools MCP
- `ask_chatgpt_web` and `ask_gemini_web` tools
- Chrome extension development support

---

## Pre-fork History

For changes before this fork, see the [original Chrome DevTools MCP changelog](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/CHANGELOG.md).
