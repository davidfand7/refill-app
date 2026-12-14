# Anthropic Feature Watch — State File

> Tracks Claude Code / Claude Agent SDK / Claude API capabilities for the **refill-app** stack
> (TanStack Start + Cloudflare Workers + Supabase med-spa SaaS).
>
> Each entry: (a) what it is, (b) how WE'd use it, (c) supersedes note if applicable.

---

## First scan: 2026-12-14

Sources consulted: code.claude.com/docs, platform.claude.com/docs, platform.claude.com/docs/en/release-notes/overview, platform.claude.com/docs/en/models/overview

---

### Models

#### Claude Fable 5.2 (launched Nov 9, 2026) — `claude-fable-5-2`
**(a)** Highest-capability Claude model ($8/$40 per MTok input/output). 1M-token context, 128K output, adaptive thinking always-on, `high` default effort. Also available as Claude Mythos 5.2 (limited access via verification program).

**(b)** Use for the most demanding agentic tasks: multi-file refactors, end-to-end feature generation, nightly AI agents. Gate it behind a cost check — only invoke when Opus 5.5 evals fall short.

**(c)** Supersedes Claude Opus 4.x for top-tier capability needs.

---

#### Claude Opus 5.5 (launched Sep 22, 2026) — `claude-opus-5-5`
**(a)** General-purpose flagship ($4/$20 per MTok). 1M-token context, 128K output, adaptive thinking, `medium` default effort. Fast mode available.

**(b)** Default model for all Claude Code sessions in this repo and for any server-side Managed Agent tasks (appointment-flow drafts, intake form analysis, refill logic). Replace `claude-opus-4-x` references in SDK calls.

**(c)** Supersedes Opus 4.8/4.7/4.6 as the everyday workhorse.

---

#### Claude Sonnet 5.5 (launched Sep 28, 2026) — `claude-sonnet-5-5`
**(a)** Speed/intelligence balance ($2/$10 per MTok). 1M context, `high` default effort, adaptive thinking.

**(b)** Use for latency-sensitive server-side Claude calls on Cloudflare Workers (e.g., real-time chat suggestions, inline help popups). Cache read price: $0.10/MTok (5% of input).

**(c)** Replaces Sonnet 4.6 for mid-tier tasks; Sonnet 4.6 on API still works but is an older generation.

---

#### Claude Haiku 5.5 (launched Oct 7, 2026) — `claude-haiku-5-5`
**(a)** Fastest and cheapest ($0.10/$0.50 per MTok from). 1M context, 128K output.

**(b)** Route classification/tagging tasks here: auto-labeling support tickets, detecting refill urgency, routing incoming form submissions. Very cheap enough to call on every request.

**(c)** Supersedes Haiku 4.5 for all bulk/routing tasks.

---

#### New tokenizer (Jun 30, 2026)
**(a)** Claude 5 models use a new tokenizer that packs ~30% more tokens into the same context window vs. the 4.x tokenizer (555k words vs. 750k words in 1M tokens — wait, it's roughly 30% more words per token; i.e., 555k words ≈ 1M tokens on the new tokenizer vs. ~750k words on the old one). Prompt cache reads and costs change accordingly.

**(b)** Re-benchmark prompt costs for existing Claude calls; content that previously hit limits may now fit. Update any hardcoded character/word-to-token estimates.

---

### API Features

#### Adaptive Thinking / Effort parameter (Jun–Sep 2026)
**(a)** Replaces manual extended thinking. Models decide how much to think, steered by an `effort` parameter (`high`/`medium`/`low`). Fable 5.2 and Opus 5.5 always think. Claude 5.5 models all support adaptive thinking. Manual `thinking.type: "enabled"` is deprecated on 4.6+ models.

**(b)** Add `effort: "low"` to latency-sensitive Cloudflare Workers calls; use `effort: "high"` on background scheduled tasks (nightly reports, bulk analysis). No code changes needed if using the new SDK defaults.

**(c)** Supersedes the `thinking: { type: "enabled", budget_tokens: N }` pattern.

---

#### Async Tools (launched Dec 9, 2026 — Messages API; beta for Managed Agents)
**(a)** A tool call can respond immediately with `status: "running"` and deliver the actual result later via a follow-up `tool_result`. Lets Claude continue thinking while slow operations complete.

**(b)** Useful for Supabase DB calls or Cloudflare KV lookups that can be slow: return `status: "running"` immediately, resolve when data arrives, avoid blocking the LLM. Great for real-time patient-intake flows where the AI can keep conversing while a record check runs.

**(c)** New pattern — previously had to block on tool results.

---

#### API version `2026-10-21` + new SDK majors (Oct 21, 2026)
**(a)** New stable API version. Python SDK 2.0.0, TypeScript SDK 1.0.0, Go SDK 2.0.0 — all released under Apache 2.0. Python SDK requires Python 3.10+, migrates from `httpx` v1 to v2.

**(b)** Upgrade `@anthropic-ai/sdk` to v1.x in `package.json`. Pin `anthropic-version: 2026-10-21` in direct API calls. Update CI Python version to 3.10+ if running Python scripts.

---

#### MCP Connector (platform-side) (launched ~Aug 2026)
**(a)** Claude can connect to remote MCP servers server-side — no need to run your own MCP client. Pass a URL and the API connects to the MCP server on your behalf.

**(b)** Connect Claude calls on the Cloudflare Worker to our internal MCP server (Supabase, appointment calendar) without bundling the MCP client library. Reduces cold-start weight.

---

#### Files API + Skills API out of beta (Aug 19, 2026)
**(a)** Files API lets you upload documents/images and reference them across requests. Skills API lets you define reusable agent skill packs.

**(b)** Upload med-spa forms (PDF consent forms, intake questionnaires) once and reference by file ID across chat turns — no re-sending base64 on every request. Package domain skills (refill-eligibility checks, appointment-booking steps) as agent skills.

---

#### Message Threads (beta, Nov 2, 2026)
**(a)** Keeps server-side conversation state across API calls; replaces client-managed `messages[]` arrays.

**(b)** Persist patient chat sessions on the Anthropic side rather than in Supabase — could simplify the chat session table. Beta — evaluate when GA.

---

#### Programmatic Tool Calling / Code Execution (Aug 19, 2026)
**(a)** Code that Claude runs in the code-execution tool can call your other registered tools, enabling multi-step tool chains within a single response.

**(b)** Could power complex "calculate + save" flows: Claude computes a refill schedule in code, then calls a `save_schedule` tool — all in one turn.

---

#### Structured Outputs (generally available)
**(a)** Constrain Claude's response to a JSON schema so the output is always valid and parseable.

**(b)** Use for every Claude call that feeds downstream code: intake form parsing, refill-eligibility decisions, appointment summaries. Eliminates regex parsing of LLM output.

---

#### Prompt Cache reads: Sonnet 5.5 at $0.10/MTok (Oct 7, 2026)
**(a)** Cache read price for Sonnet 5.5 cut to $0.10/MTok (5% of base input price, same as Fable 5.1 is 2.5%). Opus 5.5 cache reads at 5% ($0.20/MTok).

**(b)** For long system prompts (the med-spa context, intake form instructions), prefix with `cache_control: { type: "ephemeral" }` on first call; subsequent calls are ~20x cheaper.

---

### Agent / Orchestration Features

#### Claude Managed Agents (beta since ~Apr 2026; on Amazon Bedrock Dec 1, 2026)
**(a)** Fully managed agent harness: Anthropic hosts the agent loop, tool execution, and sandbox. Create an **agent** (model + system prompt + tools), an **environment** (cloud or self-hosted sandbox), and a **session** (a running task). Supports bash, file ops, web search, MCP, and scheduled deployments. Available on the Claude API, Amazon Bedrock (beta), Claude Platform on AWS, and Google Cloud.

**(b)** For long-running background tasks: nightly refill audit, weekly insurance batch checks, compliance report generation. Define an agent once; fire sessions from a Cloudflare Worker via the REST API. Avoids maintaining our own agent loop and sandbox infra.

**(c)** Supersedes rolling our own tool-loop in the backend.

---

#### Agent SDK — Python & TypeScript (generally available 2026)
**(a)** Library-based alternative to Managed Agents — runs the Claude Code binary as a library in your own process (Python or TypeScript). Full access to Claude Code's tools, sessions, hooks, subagents, MCP, and permissions.

**(b)** For custom CI/automation scripts that need Claude Code's full power without the Managed Agents overhead: local dev workflows, ad-hoc repo analysis, one-off data migrations. Use `@anthropic-ai/claude-agent-sdk` in TypeScript or `anthropic-claude-agent-sdk` in Python.

---

#### Dynamic Workflows (beta, Oct 9, 2026 for Managed Agents; available in Claude Code)
**(a)** `pipeline()` / `parallel()` / `agent()` primitives for orchestrating many subagents in a single workflow script. Claude Code harness runs multiple agents concurrently and merges results.

**(b)** Run parallel code-review agents across our TanStack routes, Workers, and Supabase schema simultaneously. Use for pre-deploy sweeps: each dimension (security, perf, types) fans out to its own reviewer subagent.

---

#### Cloud Scheduled Tasks / Routines (research preview; GA for Enterprise Chat/Cowork)
**(a)** Save a Claude Code configuration (prompt + repos + connectors) as a scheduled task that runs on Anthropic cloud infra, on a cron, via API call, or on GitHub events — even when your laptop is off. Create via `/schedule` in CLI, Web, or Desktop app.

**(b)** Set up a nightly "refill audit" task that scans for patients overdue for follow-up. Set a weekly task to check for Supabase schema drift or unused migrations. Fire tasks from GitHub Actions on PR merge to auto-generate release notes.

**(c)** Supersedes cron-driven bash scripts that require a live machine.

---

#### Self-hosted Claude Managed Agents (request access, Nov 12, 2026)
**(a)** Run the entire Managed Agents service on your own infrastructure for compliance / data-residency requirements.

**(b)** Relevant if our HIPAA BAA requires PHI to never leave our own infra. Flag for future evaluation when it becomes GA.

---

#### Session Budgets for Managed Agents (Aug 7, 2026)
**(a)** Set token/cost budgets per session. Agent stops gracefully when budget is hit.

**(b)** Add `budget` to all production Managed Agent sessions to cap runaway costs — especially important for user-triggered sessions on Cloudflare Workers.

---

### Claude Code Surfaces & Tooling

#### Desktop App (generally available)
**(a)** Standalone app for Mac/Windows (Linux beta). Visual diff review, side-by-side sessions, scheduled tasks, `claude --teleport` to move terminal sessions to desktop.

**(b)** Use for PR review and scheduled task management without the terminal. The `/desktop` command from CLI switches a session in-place.

---

#### Remote Control (generally available)
**(a)** Continue a local Claude Code session from any phone or browser.

**(b)** Useful for monitoring long-running tasks (Managed Agent sessions, scheduled tasks) while away from the desk.

---

#### Channels (generally available)
**(a)** Push events from Telegram, Discord, iMessage, or custom webhooks into a Claude Code session.

**(b)** Could pipe Slack/Discord support notifications directly into a triage agent session. Worth exploring for a "Claude Code on-call" pattern.

---

#### GitHub Code Review (generally available)
**(a)** Automatic inline code review on every PR, powered by Claude Code.

**(b)** Enable on this repo for automated review of Cloudflare Worker and TanStack route changes — catches type errors, security issues, and style regressions without manual triage.

**(c)** Supersedes ad-hoc `/code-review` invocations in PRs.

---

#### GitLab CI/CD Integration (generally available)
**(a)** Run Claude Code jobs in GitLab pipelines similar to GitHub Actions.

**(b)** Not immediately relevant (using GitHub), but worth noting for future migrations.

---

#### `claude --teleport` / `claude --cloud` (requires claude.ai subscription)
**(a)** `claude --cloud` starts a task locally, moves it to cloud. `--teleport` pulls a cloud session back to the terminal.

**(b)** Useful for starting a long background task from a local terminal and then closing the laptop — task continues in cloud.

---

### Observability & Admin

#### OpenTelemetry Export (beta, Oct 14, 2026)
**(a)** Claude API emits OTLP spans for Messages API calls, including Message Batch spans (Dec 10, 2026).

**(b)** Route spans to our existing observability stack (Datadog/Grafana if applicable). Add Claude API calls to distributed traces across the Cloudflare Worker → Claude → Supabase flow.

---

#### Terraform Provider (beta, Dec 3, 2026)
**(a)** Manage Claude Platform resources (agents, environments, MCP servers) as Terraform code.

**(b)** Define Managed Agent configurations in IaC alongside our Cloudflare/Supabase infrastructure. Prevents config drift between environments.

---

#### Linked Billing (beta, Nov 17, 2026)
**(a)** Customers can pay for your app's Claude usage through their own Anthropic organization account.

**(b)** Potentially relevant if we offer a "bring your own API key" tier to clinic operators. Flag for roadmap discussion.

---

#### Admin API IP Allowlist (Dec 9, 2026)
**(a)** Read and replace the IP allowlist for Claude Console/Enterprise via API.

**(b)** Add to Terraform provisioning — lock API access to our Cloudflare Worker IP ranges.

---

#### Cache Diagnostics (out of beta, Sep 23, 2026)
**(a)** Detailed per-request diagnostics showing cache hit/miss rates and fingerprint data.

**(b)** Use to verify our system-prompt caching is actually hitting on repeat Cloudflare Worker calls. Add to our observability dashboard.

---

#### Compaction on Demand (beta, Sep 14, 2026)
**(a)** Programmatically trigger context compaction for a Managed Agent session before it nears its context limit.

**(b)** Add compaction triggers to long-running audit sessions to prevent context-window exhaustion without restarting.

---

### Browser / Computer Use

#### Browser Use Toolset (launched Aug 19, 2026)
**(a)** Claude can browse the web as a first-class toolset (separate from web search). Operates a real browser.

**(b)** Could automate insurance portal lookups for prior authorization status — a frequent manual task at med-spas. Evaluate for a "check PA status" background agent.

**(c)** Complements (but does not replace) web search for structured web automation.

---

#### Computer Use Toolset out of beta (`computer_toolset_20260801`, Aug 19, 2026)
**(a)** Full computer control (screen, keyboard, mouse) now GA.

**(b)** Lower priority for our stack (server-side), but relevant for any desktop automation flows (legacy EHR integrations without an API).

---

## Items to watch / evaluate when GA
- Message Threads (beta) — could simplify Supabase chat-session table
- Self-hosted Managed Agents — HIPAA data-residency path
- Linked Billing — "BYOK" tier for clinic operators
- Claude Mythos 5.2 (limited access via Cyber Verification Program) — high-reasoning variant
- Enterprise Frontier Safeguards (beta, Nov 23) — ZDR option for future compliance needs
- Inference Hooks (Enterprise, beta Aug 5) — intercept tool calls server-side for audit logging
