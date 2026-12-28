# Anthropic feature-watch state
Known-feature set. Last checked: 2026-12-28 (baseline run; covers Claude Code 2.1.347–2.1.358 and Platform notes 2026-12-01 → 2026-12-22).

## Claude Code
- 2.1.354 — Opus 5.6 (`claude-opus-5-6`) / Sonnet 5.6 (`claude-sonnet-5-6`), 1M context; connector file send/save; `sandbox.filesystem.ask`; MEMORY.md size warning
- 2.1.353 — `earlier_results` in `claude -p --output-format json`; auto mode shows block rules to Claude; Opus 4.1 retirement warnings
- 2.1.352 — `/code-review --stack`; deny/ask rules on single MCP tool parameters; `pluginRedirects`; `sandbox.network.allowLocalPorts`
- 2.1.349 — MCP event subscriptions (opt-in beta); Claude Platform docs-search plugin; `CLAUDE_CODE_WEB_SEARCH_MODEL`; subagent concurrency 64 (`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`)
- 2.1.348 — `attachments` in UserPromptSubmit hook; `/code-review` important-only default; MEMORY.md not strict instructions
- 2.1.347 — `/eval-builder` (beta); auto-mode allow prompt; `/desktop`; destructive-`rm` check; breaking: `CLAUDE_CONFIG_DIR` stops loading ~/.claude, TLS CA-flag strictness, `Bash(rm *)` no longer covers xargs
- 2.1.358 — Windows auto-mode `rm` check in Git Bash

## Claude API / Platform
- 2026-12-22 — Resumable Messages (beta, `resumption-2026-10-08`); Claude Tag API credential/domain mgmt
- 2026-12-21 — Opus 5.6 ($4/$20 per MTok), Sonnet 5.6 ($2/$10, thinking always on, default effort medium); Thinking titles (beta)
- 2026-12-18 — Images from MCP tools (beta, `mcp-client-2026-11-21`); TLS certs move to P-384
- 2026-12-16 — Rust SDK (beta); Sign in with Claude (beta); OpenTelemetry export GA
- 2026-12-09 — Async tools on Messages API (`tool_result` status "running"); Managed Agents custom-tool permission policies
- 2026-12-03/15 — Terraform provider (beta; breaking attribute changes 12-15)
- 2026-12-01 — Managed Agents on Amazon Bedrock (beta)
