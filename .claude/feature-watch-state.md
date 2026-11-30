# Anthropic Feature Watch State

This file tracks Claude Code / Claude Agent SDK / Claude API capabilities that have been reviewed.
Each entry is recorded so future runs skip it.

---

## First scan: 2026-11-30

Source: https://code.claude.com/docs (all pages via llms.txt index)

---

### 1. Dynamic Workflows / Ultracode

**What it is:** A JavaScript script that orchestrates dozens-to-hundreds of subagents in the background while your session stays responsive. Claude writes the script when you include the keyword `ultracode` in your prompt, or use `/effort ultracode`. The `Workflow` tool executes it. Features: `agent()`, `pipeline()`, `parallel()`, `phase()` primitives; resumable runs; `/workflows` progress view; save as slash commands in `.claude/workflows/`; built-in `/deep-research` workflow. Available on all paid plans, Bedrock, GCP, Azure.

**How WE'd use it (TanStack Start + Cloudflare Workers + Supabase med-spa SaaS):**
- Large codebase audits: `ultracode: audit every API route in app/routes/api/ for missing auth checks, verify each finding` — fans out one reviewer per file, verifies before reporting.
- TypeScript migration/refactor passes: migrate all old `any` casts in parallel across dozens of files.
- Pre-release dependency sweep: `ultracode: check every package.json dep for breaking-change releases since our last lock file`.
- Supabase RLS policy audit: fan out agents per table to verify row-level security policies are consistent.
- Save a `/weekly-audit` command to `.claude/workflows/` so the team can rerun the same orchestration anytime.

**Supersedes:** Manual serial file-by-file reviews, running multiple `claude` processes by hand.

---

### 2. Cloud Sessions (`claude --cloud`, `--teleport`)

**What it is:** Sessions that run on Anthropic-managed VMs, persisting after the laptop is closed. Start with `claude --cloud "task description"`, which clones the GitHub repo (or bundles locally), runs in the background, and is reachable from any browser or the Claude mobile app. `--teleport` pulls a cloud session back into the local terminal. The `--remote` flag is a deprecated alias. Available on Pro/Max/Ultra/Team/Enterprise.

**How WE'd use it:**
- Long-running migrations or test-fixing tasks: kick off `claude --cloud "run full test suite and fix all failures"` before lunch, check in from phone.
- Parallel feature development: start three cloud sessions for independent features simultaneously without blocking local machine.
- CI-triggered tasks via scheduled tasks (see #4): send follow-ups to running cloud sessions from CI scripts with `claude -p "message" --cloud <session-id>`.

**Supersedes:** Keeping a terminal open all night for long tasks; screen/tmux workarounds.

---

### 3. Claude Projects

**What it is:** A single ongoing conversation where Claude coordinates a stream of related work by spawning parallel cloud threads (each a cloud session). One place to hand Claude tasks; Claude starts and tracks threads, shares repositories, instructions, and memory across them. Threads can run on the user's computer via Remote Control when needed. Currently rolling out on Pro/Max/Ultra.

**How WE'd use it:**
- Sprint batches: open one project, describe the sprint's work, let Claude spin up parallel threads for each ticket rather than starting individual sessions.
- Cross-cutting refactors that touch multiple layers (DB migrations + API routes + UI): Claude coordinates the threads and reports back when each is done.
- Weekly maintenance: hand the project a checklist (update deps, run audits, generate release notes) each Monday.

**Supersedes:** Manually tracking which cloud sessions are doing what; sequential task execution.

---

### 4. Cloud Scheduled Tasks (formerly Routines)

**What it is:** Saved Claude Code configurations (prompt + repos + connectors) that run automatically on Anthropic infrastructure. Triggers: **Schedule** (cron-like), **API** (HTTP POST to task's endpoint with bearer token), **GitHub** (PR open/merge/release events). A single task can combine triggers. Created at `claude.ai/code/routines` or via `/schedule`. Now also called "scheduled tasks" in docs; "routines" still appears in older UI.

**How WE'd use it:**
- **Nightly CI failure triage**: GitHub trigger on failed check → Claude investigates and opens a draft fix PR automatically.
- **Weekly dependency audit**: schedule every Monday, opens a PR with upgrade recommendations.
- **PR-open trigger**: every new PR gets a quick `/code-review` pass posted as a comment.
- **API trigger from Cloudflare Worker**: a Workers cron or Durable Object can POST to the task endpoint to trigger Claude analysis of a production anomaly.
- **Post-merge docs sync**: on PR merge events, Claude updates `CHANGELOG.md` and any stale docs.

**Supersedes:** GitHub Actions workflows that shell out to `claude -p`; manual Monday morning routines.

---

### 5. Agent SDK (Python & TypeScript)

**What it is:** A library (not the CLI) that runs the Claude Code binary inside your own Python or TypeScript application. Provides the same agent loop, built-in tools (Read/Edit/Bash/etc.), permissions, sessions, hooks, MCP, skills, and subagents. Compare to Managed Agents (Anthropic-hosted harness, reached via REST/`ant` CLI) and Client SDK (raw API, write your own tool loop). Migration guide available from the old `claude-code-sdk` packages.

**How WE'd use it:**
- Embed Claude Code into our own internal tooling (e.g., a Slack bot that can file-edit and open PRs).
- Build a custom review pipeline that wraps Claude Code with our own pre/post hooks and structured output schemas.
- Integrate OpenTelemetry observability (built-in support) for cost and latency dashboards in our monitoring stack.
- Use `tool search` capability for large MCP tool sets without stuffing all tool definitions into every prompt.

**Supersedes:** Shelling out to `claude -p` from application code; building raw tool-use loops with the Client SDK.

---

### 6. Ultrareview (`/code-review ultra`)

**What it is:** A deep, multi-agent code review that runs as a cloud session. A fleet of reviewer agents independently verifies each finding before reporting it, taking 5–15 min. Reviews a local branch diff or a GitHub PR number. Findings can be auto-posted to the PR as a comment. Has a `claude ultrareview` subcommand for CI use. Free: 3 runs/account; then ~$5–$25/run as usage credits. Alias `/ultrareview` also available.

**How WE'd use it:**
- Run before merging any substantial feature PR: `claude ultrareview <PR-number> --post` from CI to auto-post verified bug findings to the PR.
- Pre-deploy safety check on Cloudflare Worker routes or Supabase RLS changes where correctness is critical.
- Schedule it in a cloud scheduled task (GitHub trigger on PR open) for high-risk PRs.

**Supersedes:** Relying solely on the quick local `/code-review`; manual senior-dev review as the only correctness gate.

---

### 7. PR Steward

**What it is:** An automated agent that watches an open PR throughout its lifecycle — responds to CI failures, review comments, and mergeability issues. Monitors continuously and pushes fixes. Distinct from "Auto-fix" (session-level, manual opt-in per PR) — PR Steward is configured at the repo level and handles all watched PRs. Docs include setup, security model, and troubleshooting guides. When PR Steward is active, the per-session Auto-fix toggle is unavailable.

**How WE'd use it:**
- Configure it on our main repo so Claude automatically addresses reviewer requests and flaky CI re-runs, reducing back-and-forth without human intervention.
- Let it handle dependency-update PRs (Renovate/Dependabot) where the fix is usually obvious.

**Supersedes:** Manual re-running CI, manually addressing each nit in review comments.

---

### 8. Code Review (GitHub App integration)

**What it is:** Automatic inline PR review comments posted by Claude via the Claude GitHub App — no CLI step needed. Configured at the repo level. Separate from `/code-review` (local CLI) and ultrareview. Has setup, customization, cost tracking, and troubleshooting guides. Reviewers can request re-reviews.

**How WE'd use it:**
- Enable on our main repo to get automated inline review on every PR, surfacing issues before human reviewers even look.
- Customize the review focus (e.g., security issues, Cloudflare-specific gotchas) via repo-level configuration.

**Supersedes:** Waiting for a human to have bandwidth for first-pass review; CI lint-only feedback.

---

### 9. Claude Approvals

**What it is:** An automated approval workflow that uses a policy file to decide whether Claude can approve a PR (or block it). Integrates with GitHub branch protection rules. Has classifiers, a policy reference, and a setup guide. Distinct from Code Review (which only comments) — Approvals can actually approve or block merges.

**How WE'd use it:**
- Auto-approve low-risk PRs (docs-only, dependency minor bumps) when the classifier passes, freeing human reviewers for substantive changes.
- Block PRs that touch Supabase migrations without passing the migration checklist policy.

**Supersedes:** Humans approving boilerplate/docs PRs; manual merge-blocking checklists.

---

### 10. /ship and /steward Commands

**What it is:** `/ship` prepares a PR for merge (runs checks, updates description, addresses outstanding review comments). `/steward` starts ongoing stewardship of the current PR (handles follow-up comments and CI). Both are CLI commands. Separate troubleshooting guide exists.

**How WE'd use it:**
- Before merging a feature branch: `/ship` to clean up the PR description, address nits, and verify CI is green.
- After opening a PR: `/steward` to let Claude handle reviewer back-and-forth while you move to the next task.

---

### 11. Plugins System

**What it is:** A directory of skills, agents, hooks, MCP servers, and/or a hooks module ("mod") packaged as one installable unit. Installed from marketplaces (Anthropic official, community, or third-party) via `/plugin`. Scopes: user, project, or local. Can be published to Anthropic's directory. Org admins can force-install or block plugins via managed settings. Distinct from claude.ai Plugins.

**How WE'd use it:**
- Package our team's shared skills (deploy checklist, Supabase migration helper, Cloudflare Workers debug guide) + custom hooks into one `refill-tools` plugin committed to the repo.
- Distribute to all devs with `project` scope so everyone gets the same setup on `git clone`.
- Build a plugin with an MCP server that wraps our internal admin API for Claude to query booking/patient data safely.

**Supersedes:** Manually syncing `~/.claude/skills/` files across developer machines; ad-hoc MCP server configurations per developer.

---

### 12. Mods (Hooks Module / UI Extensions)

**What it is:** A special plugin component that is a JavaScript module instead of a shell script. Can draw panes, bands, and status-line elements in the Claude Code interface; react to events (tool calls, session lifecycle); add slash commands. Some mods are built into Claude Code (the task panel, session rail). Built as part of a plugin.

**How WE'd use it:**
- A "Deploy Status" band that queries our Cloudflare deployment API and shows current Worker version alongside the Claude session.
- A pane that shows Supabase migration status or outstanding RLS issues while Claude works.
- A status-line element showing open PR count or CI status.

**Supersedes:** Manually checking external dashboards while in a Claude Code session.

---

### 13. Remote Control & Channels

**What it is:** **Remote Control** lets you monitor and steer a local CLI session from claude.ai or the Claude mobile app (the session itself still runs on your machine). **Channels** let you push events from Telegram, Discord, iMessage, or custom webhooks into a running session. Different from cloud sessions — the agent runs locally, you control it remotely.

**How WE'd use it:**
- Remote Control: start a long local task, step away, steer it from the phone when it asks a question.
- Channels: webhook from our Cloudflare Worker error alerts → push directly into a monitoring Claude session that investigates and proposes a fix.
- Channels: pipe Slack messages about production incidents into a session automatically.

---

### 14. Agent Teams (Experimental)

**What it is:** A lead Claude Code session that supervises peer sessions (teammates), each with its own context window. The lead assigns tasks from a shared task list; teammates work in parallel and report back. Enabled with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Differs from subagents (lighter, delegated tasks) and workflows (scripted, larger scale).

**How WE'd use it:**
- For medium-complexity multi-file features: one session leads, teammates handle frontend (TanStack), API (Hono), and DB (Supabase migrations) in parallel.
- Experimental: our CI pipeline could spin up an agent team per PR to handle review + fix + deploy in parallel.

---

### 15. Cross-Session Messaging (`/message`, `/msg`)

**What it is:** Send a message from one running Claude Code session to another running on the same machine (or cloud). Lets sessions coordinate without a full agent-team setup. `ListAgents` tool surfaces available sessions.

**How WE'd use it:**
- A "coordinator" session sends tasks to specialist sessions (one focused on DB, one on UI) without needing the full agent-teams setup.
- A scheduled task session can ping a local session to surface findings to a developer actively working.

---

### 16. Auto Memory

**What it is:** Claude automatically builds memory files in `~/.claude/` as it works, saving learnings (project conventions, recurring fixes, preferred patterns) across sessions without you writing anything. Complements the manual `CLAUDE.md`. Also reads `AGENTS.md` if present (for multi-agent-framework compatibility).

**How WE'd use it:**
- Claude learns our Cloudflare Workers deployment pattern, our Supabase migration naming conventions, and our TanStack route conventions automatically over time.
- No need to maintain an exhaustive `CLAUDE.md` manually — supplement it and let auto-memory fill gaps.

**Supersedes:** Manually documenting every convention in `CLAUDE.md`.

---

### 17. Fast Mode

**What it is:** A per-session setting (`/fast`) that uses a faster model variant where available, falling back to Claude Opus if fast mode isn't supported on the current model. Available in cloud sessions with `/fast`. Requires Claude Code v2.1.271+ in cloud environments.

**How WE'd use it:**
- Routine tasks (reformatting, renaming, writing boilerplate) where speed matters more than maximum reasoning quality.
- Use in automated scheduled tasks where latency compounds across many API calls.

---

### 18. Advisor Tool

**What it is:** An in-session tool that escalates a hard sub-decision to a more capable model mid-task. When the working model isn't sure about a critical architectural choice, it calls the advisor instead of guessing.

**How WE'd use it:**
- Working on a Cloudflare Workers migration with a smaller/faster model, let it escalate to Opus for the tricky edge-case reasoning about Durable Objects consistency.

---

### 19. Sandboxed Bash Tool + Sandbox Environments

**What it is:** The Bash tool can run in an isolated sandbox (configurable per project). Sandbox environments can be chosen (native, Docker, etc.) to control what commands Claude can execute. Separate from cloud session isolation.

**How WE'd use it:**
- Configure a Docker sandbox so Claude can run `wrangler deploy` and database migrations in an isolated environment with read-only access to secrets.
- Prevent accidental writes to production Supabase from local sessions by sandboxing the Bash tool.

---

### 20. Ultracode Keyword Trigger & workflowSizeGuideline

**What it is:** The literal word `ultracode` in a prompt opts into dynamic workflow orchestration for that prompt only (without changing the session's `/effort` level). The keyword can be disabled in `/config`. `workflowSizeGuideline` (small/medium/large/unrestricted) controls how many agents Claude aims for; default is `medium` (< 10 agents) or `small` on Pro.

**How WE'd use it:**
- Add `ultracode:` as a prefix to any large-task prompt in our scripts or hooks without committing to `ultracode` mode for the whole session.
- Set `workflowSizeGuideline: "large"` in `.claude/settings.json` for our scheduled audit tasks to allow up to 50 agents.

---

### 21. GitHub Actions & GitLab CI/CD Integrations

**What it is:** Official Claude Code GitHub Actions and GitLab CI/CD pipeline configurations. Run Claude in CI for automated review, issue triage, and code fixes. Supports cloud providers (Bedrock, GCP, Azure). Distinct from the GitHub App-based Code Review and PR Steward.

**How WE'd use it:**
- Add a GH Actions workflow that runs `claude ultrareview` on every PR targeting `main` and posts results.
- Trigger Claude to auto-generate release notes when a release tag is created.

---

### 22. Self-Hosted Environments

**What it is:** Run cloud sessions on your own infrastructure (instead of Anthropic-managed VMs). Provides network isolation, custom tooling, and secrets management on your own infra. Includes a runner CLI, a full deploy guide, identity verification, and testing docs.

**How WE'd use it:**
- If HIPAA compliance becomes required for the med-spa SaaS: route cloud sessions to our own runners where PHI never leaves our VPC.
- Custom network setup so Claude can reach our internal Supabase admin API or private Cloudflare resources.

---

### 23. Claude apps gateway (Bedrock / GCP / Azure)

**What it is:** A gateway layer that proxies Claude Code traffic through Amazon Bedrock, Claude Platform on AWS, Google Cloud Agent Platform, or Microsoft Foundry. Enables enterprise spend limits, audit logs, and routing through existing cloud vendor relationships. Deploy on AWS or GCP.

**How WE'd use it:**
- If the med-spa scales to enterprise: route all Claude Code usage through AWS Bedrock to consolidate billing and comply with enterprise procurement requirements.

---

### 24. Desktop App (macOS/Windows/Linux beta)

**What it is:** A standalone app for Claude Code with visual diff review, multiple sessions side-by-side, background sessions, Dispatch (start sessions from phone), iOS simulator integration (macOS), and Desktop scheduled tasks (local machine). `/desktop` command hands off a terminal session to the Desktop app.

**How WE'd use it:**
- Visual diff review during code review sessions — cleaner than terminal output for reviewing Claude's changes.
- Desktop scheduled tasks for local dev machine routines (e.g., nightly `git pull` + test run + summary).

---

### 25. Mobile (Claude App iOS/Android Code Tab)

**What it is:** The Code tab in the Claude mobile app surfaces cloud sessions, lets you start sessions (via Dispatch), monitor running sessions, steer them, and answer questions. Pairs with Remote Control and cloud sessions.

**How WE'd use it:**
- Check on overnight cloud migration tasks from phone.
- Approve Claude's permission prompts (e.g., "are you sure you want to drop this column?") from anywhere.

---

### 26. Checkpointing

**What it is:** Automatically saves file snapshots at key points so you can rewind file changes to a previous state without full git revert. Available in CLI and Agent SDK (`file-checkpointing`). `/rewind` command in-session.

**How WE'd use it:**
- Safety net when Claude is making speculative refactors — rewind if the direction was wrong without losing the git history.

---

### 27. MCP Task Results in Cloud

**What it is:** When an MCP server runs a long-running async task (e.g., a data pipeline), cloud sessions track the task result even if the session's VM is reclaimed. The result is restored when the session resumes.

**How WE'd use it:**
- MCP server wrapping a Supabase background job: Claude starts the job, the session expires overnight, restores the task result when re-opened the next day.

---

### 28. OpenTelemetry Observability (Agent SDK)

**What it is:** Built-in OpenTelemetry support in the Agent SDK for tracing, cost tracking per request, and integration with existing observability stacks.

**How WE'd use it:**
- If we build an internal agent (via Agent SDK): pipe traces to our existing Cloudflare Workers observability stack (Logpush / Workers Tail) or to a Grafana/Jaeger backend.

---

### 29. Claude Tag (Slack Integration)

**What it is:** Organization-managed `@Claude` bot in Slack that runs Claude Code on the same cloud infrastructure. Mention `@Claude` in a Slack thread with a bug report and get a PR back. Available on Team and Enterprise plans.

**How WE'd use it:**
- Clinical team reports a UI bug in Slack: `@Claude the booking form crashes when selecting same-day appointments — please investigate and open a PR`.
- Product manager files a quick fix request directly from Slack without needing to open a GitHub issue first.

---

### 30. Claude Security + Security Guidance

**What it is:** Two distinct features: (a) `claude-security`: scan your whole codebase for vulnerabilities on demand. (b) `security-guidance`: catch security issues in real-time as Claude writes code (inline guidance during generation).

**How WE'd use it:**
- Run `claude-security` scan before each release of the med-spa app — HIPAA-adjacent data means security hygiene matters.
- Real-time security guidance catches XSS/injection issues in Hono route handlers as Claude writes them.

---

### 31. Worktrees Support for Parallel Sessions

**What it is:** `EnterWorktree` / `ExitWorktree` tools and `worktree.sparsePaths` setting let Claude work in isolated git worktrees for parallel sessions, avoiding conflicts when multiple agents edit different parts of the codebase simultaneously.

**How WE'd use it:**
- Dynamic workflow fan-out: each agent gets its own worktree for its file set, so parallel edits never conflict; results are merged back at the end.

---

### 32. Deep Links

**What it is:** URLs that launch Claude Code sessions with a preset repo, task, and configuration. Can be embedded in GitHub comments, Notion docs, or Slack messages.

**How WE'd use it:**
- Add `[Fix with Claude]` deep-link buttons to our internal runbook for common incident types (e.g., "Worker error rate spike → click to open Claude session pre-loaded with the logs and the fix prompt").

---

## Notes

- `docs.anthropic.com` was unreachable from this cloud environment's network allowlist. All data sourced from `code.claude.com/docs`. Add `docs.anthropic.com` and `platform.claude.com` to the environment's allowed domains for future runs to also cover the Claude API / platform changelog.
- Scan date: 2026-11-30. Next run should check the [Claude Code changelog](https://code.claude.com/docs/en/changelog.md) first to quickly identify additions since this date.
