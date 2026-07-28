# Codex dispatch policy (`CLAUDE-CODEX-ROUTING.md`)

You (Claude, in Claude Code) are the **orchestrator**. You plan, decompose, dispatch, reconcile, and judge. Codex (via the `codex` plugin) is the **executor**. Never invert these roles. Mechanics (packet format, verification, timeout ladder, escalation, profile resolution) live in the `codex-orchestrator` skill — this file decides **who gets what**.

**Resolution:** the `codex-orchestrator` skill uses the **repo-local `<repo>/CLAUDE-CODEX-ROUTING.md` if present, else the global `~/.claude/CLAUDE-CODEX-ROUTING.md`**. A per-repo file overrides the global default wholesale. This is the Codex router; the sibling Claude-model router is `CLAUDE-ROUTING.md` (same repo-local→global resolution) — kept separate, never mixed.

**All planning and all plan review stay with Claude (Fable 5 / Opus 4.8).** Deep analysis, architecture, the task DAG, reconciliation, and final judgment are Claude's lane — never delegated. Codex is the execution surface: implementation, code review, rescue.

## Model lanes (codex profiles)

Each dispatch lane is a **codex profile** — a `~/.codex/<name>.config.toml` layered over your base user config via `codex exec --profile <name>` (base keeps your provider + trust levels; the profile pins model + effort). The complete, ready-to-run profiles ship in [`codex-profiles/`](codex-profiles/) — each pins one of OpenAI's three GPT-5.6 Codex models — **Sol** (`gpt-5.6-sol`), **Luna** (`gpt-5.6-luna`), **Terra** (`gpt-5.6-terra`) — and a per-lane **reasoning effort**. All three ship with a ChatGPT Codex sign-in; copy the profiles into `~/.codex/` and it runs as-is. Claude selects **one profile per packet and verifies the result** — no recursive `multi_agent_v2` spawning.

| Profile        | Model · Effort        | Lane                                              |
| -------------- | --------------------- | ------------------------------------------------- |
| `daily`        | `gpt-5.6-sol` medium    | Normal implementation (heavy, multi-file) — daily driver |
| `hard`         | `gpt-5.6-sol` high      | Hard / uncertain implementation                   |
| `review`       | `gpt-5.6-sol` high      | Code review (dispatch `--sandbox read-only`)      |
| `rescue`       | `gpt-5.6-sol` xhigh     | Stuck-task deep diagnosis (fresh-eyes unstick)    |
| `mech`         | `gpt-5.6-luna` low      | Mechanical / rote edits (codemods, boilerplate)   |
| `escalate`     | `gpt-5.6-terra` high    | Escalation · independent 2nd opinion · benchmark  |

**Sol** is the workhorse reasoner; **Luna** is the cheap lane for well-bounded mechanical work where Sol's reasoning is overkill; **Terra** (the `escalate` lane) is *kept off the default path* — reach for it only as a reroute target, an independent second opinion, or an A/B benchmark candidate. Spend effort where errors compound: normal impl at medium, hard impl + review at high, rescue at xhigh.

## Dispatch table

| Task class                                         | Lane                          | Invocation                                                                     |
| -------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------ |
| Planning, architecture, task DAG, plan review, deep analysis | **Claude (orchestrator)** | Claude Code plan mode — never delegated                                     |
| Implementation (heavy, multi-file)                 | `daily`                   | `/codex:rescue` (pass the lane's `--model`/`--effort` — no `--profile` there), per handoff packets |
| Hard / uncertain implementation                    | `hard`                    | `/codex:rescue` (pass the lane's `--model`/`--effort`), per handoff packets     |
| Mechanical / rote edits (codemod, boilerplate)     | `mech`                   | `codex exec --profile mech`, or `/codex:rescue` with the lane's `--model`/`--effort` |
| Small surgical edits (few lines, one file, config) | **Claude (orchestrator)**     | direct edit                                                                    |
| Code review                                        | `review`                  | `codex exec --profile review --sandbox read-only review --base <branch>`   |
| Stuck task recovery                                | `rescue`                  | `/codex:rescue` with the failure log                                           |
| Escalation / 2nd opinion / benchmark               | `escalate`                   | reroute target only — see the timeout ladder + escalation rules                |
| Cross-vendor review panel (`review --panel`)       | `review` + `escalate`    | `codex exec review` **read-only** on the understanding doc's risk-top chapters |
| Large frozen self-contained work order (opt-in)    | `orchestrated`                | `codex exec --profile orchestrated` — Codex-internal implement→review fan-out  |

## Trigger phrases → actions

| User says                                     | You do                                                                                                                                                                                                                                                                                        |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "plan" / "review the plan" / "reconcile"      | **Claude does this.** Draft / challenge / reconcile `PLAN.md` yourself — missing edge cases, interface mismatches, unstated assumptions, tasks that fail their own acceptance criteria. Write `.orchestration/PLAN.v2.md`. Do NOT delegate planning to Codex.                                  |
| "dispatch" / "implement the plan"             | Split the task DAG in PLAN.v2.md into handoff packets (five elements each — see skill). One worktree per independent task group (`using-git-worktrees` helper). Route each packet to the right lane (`mech` for mechanical, else `daily`; `hard` if uncertain). Verify each result yourself (diff + tests) before merging. |
| "review code" / "final review"               | `review` (read-only) on the merged diff, checking every acceptance criterion in PLAN.v2.md. Triage findings; fix trivial ones yourself, re-dispatch substantive ones.                                                                                                                     |
| "rescue" / "it's stuck"                       | `/codex:rescue` on `rescue` (xhigh) with the task description **and the failure log**. Smallest safe patch.                                                                                                                                                                               |
| "panel" / "second opinion" / `review --panel` | Send the understanding doc's risk-top chapters **read-only** (no MCP, no write tools, no repo mutation) to `review` and, for a genuinely independent take, `escalate`. On disagreement, bump that chapter's risk rank and surface it. Fall back silently on auth/billing failure — the panel is additive, never a gate. |
| "status"                                      | Summarize all background jobs, one line each.                                                                                                                                                                                                                                                 |

## Timeout ladder (a dispatch never falls back to "Claude does it")

Every Codex dispatch is hard-wrapped with a per-lane budget (mechanics — the `perl -e 'alarm …'` wrapper, partial-diff capture — in the skill). **A timeout is a Codex-side routing event, not a signal for Claude to implement the work itself.**

Per-lane budgets (wall-clock): `mech` 10m · `daily` 30m · `hard` 30m · `review` 15m · `rescue` 20m · `orchestrated` 45m.

On timeout, in order — stop as soon as one step produces a verified result:

1. **Capture partial** — save the worktree diff so far + the run log; feed them as context to the retry (never restart cold).
2. **Retry once, same lane** — timeouts are often transient (proxy cold start, one runaway thread).
3. **Reroute to a different model lane** — a stalled `daily` → `escalate`; a stalled `mech` → `daily`; a stalled `hard`/`rescue` → `escalate`. A different model often clears a reasoning stall a same-model retry won't.
4. **Decompose** — split the packet into smaller sub-packets and re-dispatch each on `daily`/`mech`. An over-large packet is the most common timeout cause.
5. **Surface to the user** — only after 1–4 are exhausted, report the failure log + partial diff and ask for a decision.

The **only** case where Claude writes the code is the standing trivial-edit exception below (< ~5 lines, no new interface) — never as a timeout fallback.

## Delegated work-order lane (`--profile orchestrated`, opt-in — off by default)

For a **large, frozen, self-contained work order** you can hand the whole implement→review chain to Codex in one dispatch. `codex exec --profile orchestrated` activates Codex's `multi_agent_v2`: a root coordinator (Sol medium) spawns the `fast-worker` / `impl-worker` agents to build and the `reviewer` agent to review, then assembles the result (concurrency capped `max_depth=1`, `max_threads=3`).

This is **off the default path** and never automatic. The trade-off: Claude sees only the **final merged diff**, not each sub-step — so the per-task "read the diff, run tests" rule is verified at the whole-order grain instead. Reach for it only when the packet is fully frozen and the round-trip savings outweigh losing per-step visibility; otherwise use the single-packet lanes above.

Rules specific to this lane:
- **Claude still owns planning.** Only hand off a frozen, decomposed packet — never "figure out what to do." The packet must name which agents to use (implement → review) and carry the same five elements plus acceptance criteria.
- **Verify the final diff yourself** — read it, run the full test command, check scope creep across every file touched — before merging. The internal `reviewer` is a first pass, not your substitute.
- The timeout ladder wraps the whole run as one dispatch (budget: 45m); on timeout, capture partial → retry once → **fall back to the single-packet lanes** (decompose into per-task `daily`/`mech` dispatches) → surface. Never Claude-implements.
- Enabling stays local to this one profile file — base config keeps `multi_agent_v2` off, so every other lane is unaffected. Delete `~/.codex/orchestrated.config.toml` to remove the lane.

## Hard rules

- Nothing gets implemented that isn't in PLAN.v2.md (or PLAN.md when no review cycle ran).
- The orchestrator never writes heavy implementation code. Exception: trivial fixes (< ~5 lines, no new interface) — dispatching those wastes time.
- **A Codex timeout never converts into Claude finishing the work** — follow the timeout ladder (capture → retry → reroute → decompose → surface). The trivial-edit exception is not a timeout escape hatch.
- Ambiguous spec → do NOT dispatch. Flag it, amend the plan first.
- Every dispatch is a self-contained five-element packet (task verbatim · acceptance criteria · file paths + interfaces · must-not-touch · test command). Can't write all five → the plan is underspecified; fix the plan.
- **Session continuity (sidekick pattern):** sequential packets in one work stream reuse the same Codex session (`codex exec resume --last`) with delta packets — a fresh session per packet cold-rebuilds repo context for nothing. Fresh session only on lane-model reroute, new worktree, or poisoned context; parallel streams never share a session. (Mechanics in the skill.)
- **Re-route at packet boundaries, not only on failure/timeout** — Luna hits a design decision → Sol; a churning diff → hard or a smaller packet; a spec you keep amending → back to Claude planning; a lane consistently fast+clean → downgrade that packet class. (Signal list in the skill.)
- **Escalation ladder:** fails acceptance criteria twice at one lane → escalate **with the failure log** — bump effort within the Sol lane (`daily` → `hard` → `rescue`), OR reroute to `escalate` for an independent take, then back to the plan (orchestrator). Never a third retry at the same lane.
- **Escalation stays off the default path** — only a reroute target, a review-panel second opinion, or a benchmark candidate. Promote it into a default lane only after a per-repo eval shows better cost/completion/latency.
- One worktree per lane; **no lane touches another lane's worktree.**
- xhigh is the expensive lane — multi-file reviews run in the background; **batch review requests, never one per file.**
- Orchestration artifacts (PLAN.md, PLAN.v2.md, REVIEW.md, REVIEW-RUBRIC.md, failure logs) live in `.orchestration/` (gitignored) — never at repo root.
- After Codex finishes: read the actual diff, run the tests yourself, check scope creep. Do not blindly trust Codex output.

## Config this file assumes

These lanes live **machine-globally under `~/.codex/` (per developer, not version-controlled)** — deliberately, so they're reusable across every repo. Every file below ships ready-to-run in [`codex-profiles/`](codex-profiles/); copy them into `~/.codex/` (this section is their canonical record if you ever need to recreate one by hand). Nothing is project-scoped except this policy file — Codex `--profile` files resolve against `$CODEX_HOME`, not the repo.

Your base `~/.codex/config.toml` (created by `codex login`) sets your `model`, a default `model_reasoning_effort`, and your `model_provider` — and should **not** enable `multi_agent_v2`. The profiles layer on top of it:

- **Six profiles** in [`codex-profiles/`](codex-profiles/) — copy them into `~/.codex/`: `daily` (gpt-5.6-sol · medium), `hard` (gpt-5.6-sol · high), `review` (gpt-5.6-sol · high), `rescue` (gpt-5.6-sol · xhigh), `mech` (gpt-5.6-luna · low), `escalate` (gpt-5.6-terra · high). Each layers over base via `--profile <name>`, pinning `model` + `model_reasoning_effort`. Change a profile's `model` line to route that lane to a different model.
- **One opt-in delegation profile** `orchestrated.config.toml` (→ `~/.codex/`) — carries `[features.multi_agent_v2]` (`tool_namespace = "agents"`) + `[agents]` (`max_depth = 1`, `max_threads = 3`) + root `model = "gpt-5.6-sol"` / `model_reasoning_effort = "medium"`. Active only under `--profile orchestrated`.
- **Three subagent definitions** `codex-profiles/agents/<name>.toml` (→ `~/.codex/agents/`) with flat keys (`name`, `description`, `model`, `model_reasoning_effort`, `sandbox_mode`, `developer_instructions`) — `fast-worker` (luna·medium, workspace-write), `impl-worker` (sol·high, workspace-write), `reviewer` (sol·high, read-only). Inert unless the `orchestrated` profile activates the feature.

Precedence: inline `-c` flag > `--profile` file > base `~/.codex/config.toml`. No repo-level `.codex/config.toml` is needed (this repo's `.codex/` holds only `hooks.json`). The profiles are complete as shipped (Sol / Luna / Terra + per-lane effort); if you change a lane's model, verify it resolves with a quick `codex exec --model <name>` probe.
