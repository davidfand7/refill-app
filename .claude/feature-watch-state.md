# Claude Code / Claude Agent SDK / Claude API — Feature Watch

Tracks new Anthropic capabilities as discovered by the scheduled feature-watch task.
Stack context: **TanStack Start + Cloudflare Workers + Supabase · med-spa SaaS**.

---

## 2026-12-07 — Initial scan (source: code.claude.com/docs)

> docs.anthropic.com is blocked in this cloud session's network; all features were sourced
> from code.claude.com and its linked pages.

---

### 1. Dynamic Workflows (`/workflows`, `ultracode`)
**What it is:** A JavaScript orchestration layer that fans out dozens-to-hundreds of subagents
from a script Claude writes. Primitives: `agent()`, `pipeline()`, `parallel()`, `phase()`.
Scripts live in `.claude/workflows/` and become slash commands. The `ultracode` keyword in a
prompt (or `/effort ultracode` mode) auto-triggers workflow authoring. Progress tracked via
`/workflows` TUI. Runs are resumable; completed agents replay from cache.

**How we'd use it:**
- Run `ultracode: audit every Supabase RLS policy file for missing tenant-isolation checks` to
  fan out one reviewer per policy file, with adversarial verification, without us writing the
  orchestration.
- Save a `/cf-deploy-audit` workflow that runs type-check, lint, and integration tests in
  parallel before each Cloudflare deploy.
- Use `/deep-research` (built-in workflow) to investigate library choices (e.g. "compare
  Resend vs Postmark for transactional email in Cloudflare Workers").

**Supersedes:** Manual multi-terminal parallel Claude sessions; ad-hoc subagent prompts for
large codebase sweeps.

---

### 2. Cloud Scheduled Tasks (formerly Routines)
**What it is:** Renamed from "routines." A saved Claude Code config (prompt + repos +
connectors) that runs on Anthropic infrastructure automatically. Triggers: **schedule**
(cron-style), **API** (HTTP POST with bearer token), or **GitHub events** (PR opened,
release published, etc.). Keeps running when your laptop is off.

**How we'd use it:**
- Nightly Supabase migration health check: "Scan new migration files for unsafe patterns
  (missing RLS, missing indexes on FK cols) and open a draft PR if issues found."
- Weekly dependency audit: "Check for outdated packages in package.json and raise a PR
  bumping non-breaking updates."
- GitHub trigger: automatically run the `/code-review` skill on every PR that touches
  `src/server/` (Cloudflare Worker code).

**Supersedes:** Manually kicking off Claude sessions for recurring housekeeping.

---

### 3. Channels (Telegram / Discord / iMessage push — research preview)
**What it is:** Plugin-based MCP servers that push events into a running Claude Code session.
Two-way: Claude can reply back through the same channel. Platforms supported: Telegram,
Discord, iMessage (macOS). Installed via `/plugin install <name>@claude-plugins-official`
and started with `claude --channels plugin:<name>@...`.

**How we'd use it:**
- Connect the team's Discord `#alerts` channel so Cloudflare Worker errors (forwarded via
  webhook) land in Claude's session and it can triage/fix without anyone at the terminal.
- Send Supabase Edge Function deploy status from a webhook receiver channel into Claude so it
  can auto-rollback on failure.

**Supersedes:** Manually checking monitoring dashboards and copy-pasting errors into Claude.

---

### 4. Plugins + Marketplaces
**What it is:** A packaging system for skills, agents, hooks, MCP servers, and hooks modules
("mods") bundled together. Plugins live in a `.claude-plugin/` directory, come from
marketplaces (catalogs), and are installed via `/plugin`. The official Anthropic marketplace
(`claude-plugins-official`) is added automatically. Plugins can be scoped to user, project,
or local.

**How we'd use it:**
- Create a `refill-tools` plugin that bundles our custom `/deploy-cf`, `/seed-db`, and
  `/review-rls` skills + our Supabase MCP server config so a new dev gets everything with
  one `/plugin install`.
- Publish it to an internal marketplace for the team (hosted in a private GitHub repo).

**Supersedes:** Manually copying SKILL.md files and `.mcp.json` entries across team members'
machines.

---

### 5. Agent Teams (experimental)
**What it is:** Multiple full Claude Code sessions coordinated as a team: one lead, N
teammates, shared task list, direct inter-agent messaging. Display modes: in-process (agent
panel) or split-panes (tmux/iTerm2). Requires
`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`.

**How we'd use it:**
- Spawn 3 teammates on a large feature: one for the TanStack Start route layer, one for the
  Cloudflare Worker API, one for Supabase schema + RLS — they work in parallel without
  stepping on each other's files.
- Competing-hypothesis debugging: spawn 3 teammates to test different root causes for a
  flaky integration test, have them debate, converge on the fix.

**Supersedes:** Manually splitting work across terminal windows with separate Claude
sessions.

---

### 6. Code Review (automated PR review — Team/Enterprise)
**What it is:** Automatic multi-agent PR review triggered by GitHub events or `@claude review`
comment. Pipeline: find → verify → rank → post inline comments + check run. Three levels:
Quick / Standard / Deep. Reads `REVIEW.md` for per-repo guidance. Separate from the local
`/code-review` skill.

**How we'd use it:**
- Enable for `src/server/` (Cloudflare Worker) and `supabase/migrations/` paths at Deep
  level.
- Add a `REVIEW.md` with med-spa–specific rules: "flag any route that accesses patient data
  without checking `auth.uid()`" and "verify all migration files include `SECURITY DEFINER`
  guards where required."

**Supersedes:** Manual PR review reminders; ad-hoc `@claude review` comments.

---

### 7. Remote Control
**What it is:** Connects claude.ai/code or the Claude mobile app (iOS/Android) to a local
Claude Code session running on your machine. Local filesystem, MCP servers, and tools stay
local. Subagent/workflow progress syncs across devices. `claude --teleport` pulls a web/
mobile-started session into the local terminal.

**How we'd use it:**
- Start a migration refactor in the terminal, then continue reviewing/steering it from an
  iPhone while away from the desk.
- Use `claude --cloud` → mobile to kick off a long Cloudflare Worker deploy verification
  while off-site.

**Supersedes:** Leaving terminal sessions unattended; SSH from phone workarounds.

---

### 8. Agent SDK (Python + TypeScript)
**What it is:** A library that runs the Claude Code binary as a programmable agent in your own
application. Provides: built-in tools (read/write/edit/bash/websearch), hooks, subagents,
MCP, permissions, sessions, skills, and plugins. Different from Managed Agents (which are
Anthropic-hosted). Changelogs on GitHub: `anthropics/claude-agent-sdk-typescript` and
`anthropics/claude-agent-sdk-python`.

**How we'd use it:**
- Embed a Claude Code agent into our CI pipeline as a TypeScript script: on each PR, run a
  custom agent that checks TanStack Start route type safety, Cloudflare Worker env-binding
  declarations, and Supabase migration file naming conventions.
- Build an internal admin tool that lets the team trigger Claude-powered "explain this patient
  record flow" investigations against our codebase without opening a terminal.

**Supersedes:** Shelling out to `claude -p` from scripts; manually wiring headless Claude
sessions in CI.

---

### 9. Managed Agents (Anthropic-hosted)
**What it is:** Anthropic hosts the agent loop in a managed cloud sandbox. Accessible via
`ant` CLI, REST API, or any SDK language. Supports self-hosted sandboxes on your own
infrastructure. Separate product from Agent SDK (which you host).

**How we'd use it (if we move off Cloudflare for heavy background work):**
- Offload long-running "nightly analytics summarization" tasks to Managed Agents instead of
  Cloudflare Durable Objects or cron Workers, keeping them off our infra.

**Flag:** Pricing/quota model differs from API; evaluate before adopting for production
workloads.

---

### 10. Mods (hooks modules / UI extensions)
**What it is:** JavaScript-based hooks modules inside a plugin that can draw panes, add
commands, and react to tool call events. Some are built into Claude Code (e.g. the status
line, background tasks pane). Authored as part of a plugin's `.claude-plugin/` directory.

**How we'd use it:**
- Write a mod that shows a persistent "Supabase query cost" pane when Claude generates SQL,
  surfacing EXPLAIN estimates inline.
- Add a "Cloudflare deploy status" band that updates in real time from our CI webhook.

**Supersedes:** Manual context-switching to Cloudflare dashboard during active sessions.

---

### 11. `subagentPromptCacheTtl` + Workflow Prefix Stagger
**What it is:** Two performance settings for multi-agent runs:
- `subagentPromptCacheTtl: "1h"` — extends the subagent prompt cache from 5 min to 1 hour
  (billed at a higher write rate but saves on repeated prefixes).
- `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` (default 5000ms) — holds fan-out agents briefly
  so all but the first read the leader's cached prefix instead of re-processing it.

**How we'd use it:**
- Set `subagentPromptCacheTtl: "1h"` in `.claude/settings.json` for large workflow runs
  (e.g. the 50-file migration sweeps) where the codebase prefix is re-read by every agent.
- Leave stagger at default; only tune it if fan-out workflows start hitting rate limits.

**Supersedes:** No prior equivalent — net new cost optimization.

---

### 12. Claude Tag (Slack → PR automation — Team/Enterprise)
**What it is:** `@Claude` mentions in a Slack channel or thread spawn a cloud session that
reads the message and can produce a pull request. Available on Team and Enterprise plans.

**How we'd use it:**
- Post a bug report in `#med-spa-bugs` Slack channel and tag `@Claude` to have it
  investigate the codebase and open a draft PR with a fix.

**Supersedes:** Copy-pasting Slack messages into a Claude terminal session manually.

---

### 13. `AGENTS.md` Support
**What it is:** Claude Code now reads `AGENTS.md` as a fallback if `CLAUDE.md` is not
present. Useful for repos shared with other coding agents (Codex, Devin, etc.) that also
read `AGENTS.md`.

**How we'd use it:**
- If we adopt a multi-agent CI setup (e.g. Claude + a linter agent), write one `AGENTS.md`
  that works for all of them instead of maintaining separate instruction files.

---

### 14. Auto Memory
**What it is:** Claude builds persistent memory automatically as it works across sessions,
saving learnings (e.g. discovered architecture decisions, codebase conventions) without
requiring the developer to maintain `CLAUDE.md` manually.

**How we'd use it:**
- Let it accumulate knowledge about our Cloudflare Worker bindings, Supabase table
  conventions, and TanStack Start file structure over time so new sessions start with
  accumulated context.

**Supersedes:** Manually updating `CLAUDE.md` after every significant session.

---

### 15. Cross-session Messaging (`SendMessage`)
**What it is:** `SendMessage` tool lets Claude in one session send a message to another named
Claude Code session. Enables lightweight coordination without full agent teams overhead.

**How we'd use it:**
- Run one "long-horizon refactor" session and a "fast test runner" session side by side;
  the refactor session messages the test session after each file change to run the affected
  tests and report back.

---

### 16. Linux Desktop App (beta, apt/deb)
**What it is:** The Claude Code Desktop app now has a Linux beta, installable via `apt` on
Ubuntu/Debian. Provides visual diff review, multiple side-by-side sessions, scheduled tasks,
and cloud session launching.

**How we'd use it:**
- Dev team members on Ubuntu can now use the Desktop app for visual diff review of Supabase
  migration PRs instead of CLI-only.

---

### 17. Windows Native Support (PowerShell / CMD / WinGet)
**What it is:** Native Windows installer available via PowerShell, CMD, and WinGet
(`winget install Anthropic.ClaudeCode`). Git for Windows recommended for Bash tool.
WSL also supported.

**How we'd use it:**
- Onboard Windows-based team members without requiring WSL setup.

---

### 18. `Ultrareview`
**What it is:** A cloud-sandbox review launched from Claude Code. Separate from automated
Code Review (Team/Enterprise) and the local `/code-review` skill. Requires a claude.ai
account sign-in.

**How we'd use it:**
- Run Ultrareview on release branches before deploy for a deeper cloud-based pass that
  complements our local `/code-review` runs.

---

### 19. Claude Approvals (policy-based PR merges)
**What it is:** A `REVIEW.md`-driven policy file that makes automated Code Review results
count toward GitHub branch protection approvals. Pairs with Code Review (Team/Enterprise).

**How we'd use it:**
- Configure `supabase/migrations/` to require a Claude Approvals pass before merge so no
  migration reaches production without automated RLS/policy review.

---

### 20. `claude --teleport` and `claude --cloud`
**What it is:** `claude --cloud` starts a session in a cloud sandbox (or promotes the current
local session to cloud). `claude --teleport` pulls a task started in the web or mobile app
back into the local terminal. Requires a claude.ai subscription.

**How we'd use it:**
- Kick off a long Cloudflare Worker smoke test from the mobile app (`--cloud`), then
  `--teleport` back into the terminal when back at the desk to review results inline.

---

## Known-feature baseline established: 2026-12-07

Next scan will compare against this list and append only new items.
