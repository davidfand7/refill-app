# Anthropic feature-watch state
Baseline run: 2026-12-21 (known-feature set was empty; covers Claude Code 2.1.345–2.1.353 and API notes Oct 21–Dec 18, 2026). Future runs: only add items not listed here.

## Claude Code
- **Skills from MCP servers GA (2.1.353)** — How we'd use: ship Supabase/Cloudflare-specific skills (e.g. RLS-policy review, migration checklist) via an MCP server instead of copying files per repo. Supersedes: hand-copied `.claude/skills`.
- **MCP permission rules per parameter (2.1.352)** — e.g. `mcp__supabase__execute_sql(project_id:<staging>)`; allow staging, block prod. Supersedes: blanket allow/deny of MCP tools.
- **`/code-review --stack` (2.1.352)** — review stacked PR branches in one run; useful for multi-PR feature work. `/eval-builder` (beta, 2.1.347) tests code-review against past PRs, for tuning review on our repo.
- **MCP event subscriptions (2.1.349, beta)** — push events (e.g. Supabase/Cloudflare alerts) into sessions; replaces polling.
- **Claude Platform built-in plugin for API docs (2.1.349)** — use when building any AI features (e.g. patient messaging).
- **`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `CLAUDE_CODE_WEB_SEARCH_MODEL` (2.1.349)** — tuning knobs for cost/parallelism.
- **Cloud env `with-network-secrets` setup-script prefix (2.1.353)** — install private deps (needs secrets + network) in cloud sessions/routines. Check against our setup script.
- **`/workflows` resume with `p` (2.1.345)**; dynamic Workflows — multi-agent orchestration for large refactors/audits (e.g. per-table RLS audit).
- **Auto mode "allow blocked action" prompts (2.1.347)**, sandbox options (`allowNewRepositories`, `allowLocalPorts`), `/desktop` handoff — workflow conveniences.
- **`claude -p --output-format json` `earlier_results` (2.1.353)**; `UserPromptSubmit` hook `attachments` field (2.1.348) — for CI scripting/hooks.
- **Fast mode for Opus 5.5 / Fable on Google Cloud (2.1.352)** — N/A unless we use Vertex.
- **BREAKING to check (2.1.347):** `Bash(rm *)` allow rules no longer cover commands via `xargs`; with `CLAUDE_CONFIG_DIR` set, `~/.claude` instructions no longer load. `/release-notes` renamed `/changelog`.
- **Opus 4.1 retirement warnings (2.1.353).**
- **Cloud scheduled tasks (formerly routines)**, Claude Tag (Slack→PR), GitHub Code Review, Channels, Remote Control — docs overview; Code Review on every PR could replace manual review passes.

## Claude API / platform
- **Models:** Fable 5.2 `claude-fable-5-2` (fast mode via `speed:"fast"`), Mythos 5.2 (verified orgs only), Opus 5.5. **Retired:** Sonnet 4.5 (Nov 30); Opus 4.8 fast mode removed. **Deprecated:** Opus 4.5, retires 2027-01-22 → migrate to Opus 5.5. Action: grep our code/config for old model IDs.
- **Async tools on Messages API (Dec 9)** — long-running tool results delivered later (e.g. slow booking/EHR lookups) without blocking the loop.
- **Message threads (beta, Nov 2)** — server-held conversation; simplifies chat state we'd otherwise store in Supabase.
- **MCP connector: images from MCP tools (beta, Dec 18); Plugins API GA (Dec 14); OpenTelemetry export GA (Dec 16); Sign in with Claude (beta); Rust SDK beta; Terraform provider beta; Usage & Cost Analytics API (beta); API version 2026-10-21 + new SDK majors.**
- **TLS cert moving to P-384; TLS 1.3 will be required** — verify Workers' outbound fetch to api.anthropic.com is fine (Workers support TLS 1.3).
- **Managed Agents:** Bedrock beta, permission policies, workload authorization, stricter `limited` network sandboxing.

_Not read: changelog entries ≤2.1.344 and API release notes before Oct 21 (fetch was truncated)._
