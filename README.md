# claude-codex-orchestrator

> **Claude plans, decomposes, and verifies. Codex executes.**
> A [Claude Code](https://claude.com/claude-code) skill that turns a two-model setup into an orchestrator/executor pipeline — you keep judgment on the expensive model and move the *typing* to a fast, flat-rate one.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-6366f1)
![Executor](https://img.shields.io/badge/Codex-executor-10b981)

![How claude-codex-orchestrator works](diagram.svg)

---

## Why

Judgment tokens are expensive; execution tokens shouldn't be. Claude is strongest at the parts that decide whether the next hour is wasted — design, decomposition, spec-writing, and reviewing a diff. Codex is flat-rate and fast at *writing* code once the spec is frozen. So the split is simple:

> **Codex types. Claude thinks and verifies.**

The win is moving generation and bulk exploration to the cheap lane while the expensive model spends only on the spec and the diff review — without ever trusting unverified output.

## How it works — the loop

1. **① Plan & dispatch** — Claude understands the problem, decomposes it into small **frozen packets**, and hands each to Codex. A packet is self-contained: goal, acceptance criteria, file paths, non-goals, the exact proof command, and executor conduct rules. If you can't write the packet, the plan isn't ready — you fix the plan, you don't dispatch.
2. **Codex executes** — one profile per task class, no design decisions of its own.
3. **② Return** — Codex hands back a diff and a report. The report is **claims, not evidence.**
4. **③ Verify** — the diff is ground truth. Claude re-runs every claimed check, hunts the classic frauds (weakened tests, false completion, scope creep, spec betrayal), and reaches a verdict: **VERIFIED** / **VERIFIED WITH CAVEATS** / **REFUTED**.
5. **Escalate on evidence** — a packet that fails twice at one lane reroutes (bump effort, or hand to a different model for a genuinely fresh take), carrying its failure log. Never a blind third retry.

## Model lanes

Each lane is a **codex profile** — a `~/.codex/<name>.config.toml` layered over your base config via `codex exec --profile <name>`. The complete, ready-to-run profiles ship in [`codex-profiles/`](codex-profiles/): **each pins one of OpenAI's three GPT-5.6 Codex models — Sol, Luna, Terra — and a per-lane reasoning effort. Copy them into `~/.codex/` and it runs as-is** (a ChatGPT Codex sign-in has all three).

| Profile    | Model · Effort    | Use it for                            |
| ---------- | ----------------- | ------------------------------------- |
| `daily`    | `gpt-5.6-sol` medium   | Normal implementation — daily driver  |
| `hard`     | `gpt-5.6-sol` high     | Hard / uncertain implementation       |
| `review`   | `gpt-5.6-sol` high     | Code review (`--sandbox read-only`)   |
| `rescue`   | `gpt-5.6-sol` xhigh    | Stuck-task deep diagnosis             |
| `mech`     | `gpt-5.6-luna` low     | Mechanical / rote edits, codemods     |
| `escalate` | `gpt-5.6-terra` high   | Escalation · 2nd opinion · benchmark  |

This is genuine multi-model routing: **Sol** (`gpt-5.6-sol`) does the heavy reasoning, **Luna** (`gpt-5.6-luna`) the fast mechanical work, **Terra** (`gpt-5.6-terra`) the independent second opinion. Planning and plan review are **not** a Codex lane — Claude owns them.

## Prerequisites

1. **[Claude Code](https://claude.com/claude-code)** installed.
2. **The Codex CLI** (OpenAI) — the `codex` binary on your `PATH`, authenticated with your account.
3. **The official OpenAI Codex plugin for Claude Code** — it provides `/codex:setup` and the `codex:codex-rescue` sub-agent this skill dispatches to:

   ```
   /plugin marketplace add openai/codex-plugin-cc
   /plugin install codex@openai-codex
   ```

   Then restart Claude Code (or reload plugins) so the commands load.

4. **One-shot setup** — paste this into Claude Code and let it drive:

   > Set up Codex inside this Claude Code environment. Use the official OpenAI Codex plugin that was just installed. Run `/codex:setup`. If Codex CLI is missing, install it. If Codex is installed but not authenticated, ask me to authenticate with my ChatGPT account. After auth is complete, verify that Codex works from inside Claude Code. Then confirm that the `codex:codex-rescue` sub-agent is available. Do not change any project code during setup.

5. **Codex profiles** — copy the six lane profiles from [`codex-profiles/`](codex-profiles/) into `~/.codex/` (they pin OpenAI's Sol / Luna / Terra Codex models + a per-lane effort — ready to run). The opt-in `orchestrated` lane + its three `agents/` subagents ship alongside them (off by default; see the [install block](#install-the-skill) for the two `cp` lines). Make sure your base `~/.codex/config.toml` has a `model` set — see [`codex-profiles/config.base.example.toml`](codex-profiles/config.base.example.toml).

## Install the skill

```bash
mkdir -p ~/.claude/skills/claude-codex-orchestrator
cp SKILL.md ~/.claude/skills/claude-codex-orchestrator/SKILL.md
cp ROUTING.md ~/.claude/CLAUDE-CODEX-ROUTING.md   # then edit to taste
cp codex-profiles/*.config.toml ~/.codex/          # 6 lane profiles + opt-in orchestrated (Sol / Luna / Terra + effort)
mkdir -p ~/.codex/agents && cp codex-profiles/agents/*.toml ~/.codex/agents/   # orchestrated's 3 subagents (only active under --profile orchestrated)
```

A per-repo `<repo>/CLAUDE-CODEX-ROUTING.md` overrides the global one wholesale. Full contract in [`SKILL.md`](SKILL.md); the dispatch table lives in [`ROUTING.md`](ROUTING.md).

## Examples — how orchestration plays out

Each example is the same loop; only the lane and the proof change.

### 1 · Build a feature from a spec
**You:** "Implement the CSV export endpoint per the spec."
**Claude:** decomposes into packets (route → serializer → tests), freezes each, dispatches to `daily` (or `hard` if the logic is gnarly). Codex writes each packet. Claude re-runs the tests, checks the touched-file set against the packet's scope, and accepts only what reproduces.

### 2 · Fix a bug with a known repro
**You:** "Users with no avatar 500 on `/profile` — here's the repro."
**Claude:** writes a packet with the repro *as the proof command* and dispatches to `daily`. Codex fixes it and adds a regression test. Claude **re-runs the repro itself** to confirm it's green, and diffs the test file to make sure no assertion was weakened to force a pass.

### 3 · Mechanical migration across many files
**You:** "Rename `getUser()` → `fetchUser()` everywhere and update call sites."
**Claude:** pure rote, no design → the cheap `mech` lane. Codex runs the codemod. Claude verifies the build is green and nothing outside the rename changed.

### 4 · Stuck task — deep diagnosis
**You:** "This test has failed three times and I can't see why."
**Claude:** `rescue` (xhigh) for a fresh-eyes root-cause pass. Codex proves the cause with evidence before proposing a fix; Claude re-runs to confirm.

### 5 · Automatic escalation
A `daily` packet fails its acceptance criteria twice → Claude reroutes to `hard` or `escalate` (a different model, not just more retries), carrying the failure log. The ladder is failure-driven and capped — never a blind third attempt at the same lane.

## Design principles

- **The diff is ground truth; the report is not.** Nothing is believed that wasn't observed.
- **Decompose before delegating.** A large task becomes several focused packets with review between each — never one mega-prompt.
- **Judgment never leaves Claude.** If writing the packet *forces* the decisions, that's design — keep it.
- **A stall is never a cue for Claude to quietly do the whole job.** Timeouts and failures follow a defined ladder.

## Notes

- This is **separate from** the Claude-native router ([`claude-router`](https://github.com/vimoxshah/claude-router), for routing across Claude model tiers) — never mix the two mechanisms.
- Dispatch goes through the plugin's `/codex:rescue` command by default; the skill also documents a direct `codex exec` fallback.
- Lanes ship pinned to OpenAI's GPT-5.6 Codex models — **Sol** / **Luna** / **Terra** (a ChatGPT Codex sign-in has all three). If you change a lane's model, verify it resolves with a quick `codex exec --model <name>` probe.

## License

[MIT](LICENSE) © Vimox Shah
