---
name: claude-codex-orchestrator
description: Orchestrator/executor split — Claude plans, decomposes, dispatches, and reviews; Codex executes work routed to it by the active CLAUDE-CODEX-ROUTING.md dispatch table (reviews, rescue, or implementation when Codex is the designated lane). Use when dispatching any task to Codex, or when a Codex dispatch fails.
---

# Codex Orchestrator Workflow

## Routing precedence

**Dispatch table resolution:** use the **repo-local `<repo>/CLAUDE-CODEX-ROUTING.md` if it exists, else the global `~/.claude/CLAUDE-CODEX-ROUTING.md`.** A per-repo file overrides the global default wholesale — check the repo root first, fall back to global. That table **decides WHICH model/lane gets each task class.** This skill governs the mechanics regardless of lane: model resolution, packet format, verification, timeout ladder, escalation. If neither file exists, the division of labor below applies. (The sibling Claude-model router — `CLAUDE-ROUTING.md` via the `claude-router` skill — is a separate mechanism; never mix the two.) Ownership is three non-overlapping decisions: CLAUDE-CODEX-ROUTING.md decides *Claude vs Codex*; the Claude-model router decides *which Claude tier*; this skill's profiles decide *which Codex lane*. A task class claimed by two tables is a routing bug — fix the dispatch table, don't arbitrate per dispatch.

## Model resolution — profile lanes (dispatch failures start here)

Each CLAUDE-CODEX-ROUTING.md lane is a **codex profile** — a `~/.codex/<name>.config.toml` layered over your base config via `codex exec --profile <name>` (base keeps your provider + trust levels; the profile pins `model` + `model_reasoning_effort`). The complete, ready-to-run profiles ship in `codex-profiles/` (plus a base `config.base.example.toml`): each pins one of OpenAI's three GPT-5.6 Codex models — **Sol** (`gpt-5.6-sol`, complex / high-value work), **Luna** (`gpt-5.6-luna`, fast, clear, repeatable work), and **Terra** (`gpt-5.6-terra`, pragmatic all-rounder — used here as the independent second-opinion lane) — plus a per-lane **reasoning effort**. All three come with a ChatGPT Codex sign-in, so copy the profiles into `~/.codex/` and it runs as-is.

| Profile      | Model · Effort      | Lane                                    |
| ------------ | ------------------- | --------------------------------------- |
| `daily`      | `gpt-5.6-sol` medium   | Normal implementation — daily driver    |
| `hard`       | `gpt-5.6-sol` high     | Hard / uncertain implementation         |
| `review`     | `gpt-5.6-sol` high     | Code review (`--sandbox read-only`)     |
| `rescue`     | `gpt-5.6-sol` xhigh    | Stuck-task deep diagnosis               |
| `mech`       | `gpt-5.6-luna` low     | Mechanical / rote edits                 |
| `escalate`   | `gpt-5.6-terra` high   | Escalation · 2nd opinion · benchmark    |

Rules:

1. **Select the profile CLAUDE-CODEX-ROUTING.md assigns the task class** — `--profile <name>`. Base config default (your base model / `high`) applies only when no profile is passed.
2. **Sol = reasoning workhorse, Luna = fast mechanical lane, Terra = off the default path** (reroute target / cross-vendor 2nd opinion / benchmark candidate only). Planning and plan review are **not** a Codex lane — Claude owns them.
3. **Effort override:** a profile sets the lane's default effort; bump per dispatch with `-c model_reasoning_effort="…"` (e.g. `mech` → medium for a larger batch). Inline `-c` wins over the profile.
4. **`/codex:rescue` cannot carry `--profile` — translate the lane, or lose it silently.** The rescue path runs through the Codex plugin's `codex-companion.mjs task`, whose flags are `[--background] [--write] [--resume-last|--resume|--fresh] [--model <model|spark>] [--effort <none|minimal|low|medium|high|xhigh>]`. There is **no `--profile`**. A lane name handed to that path is not rejected — it is *ignored*, and the run lands on the base default model while the report still reads as success. So when dispatching via `/codex:rescue`, pass the lane's **model + effort explicitly**:

   | Lane       | `--model`   | `--effort` |
   | ---------- | ----------- | ---------- |
   | `daily`    | Sol model   | medium     |
   | `hard`     | Sol model   | high       |
   | `review`   | Sol model   | high       |
   | `rescue`   | Sol model   | xhigh      |
   | `mech`     | Luna model  | low        |
   | `escalate` | Terra model | high       |

   Reach for the direct-invoke path (`codex exec --profile <lane>`) when the profile file's **non-model** settings matter — `--sandbox read-only` for `review`, or anything else the `.config.toml` carries beyond model/effort. Your `~/.codex/<lane>.config.toml` files are the source of truth for the actual model ids; keep this table in sync with them.
5. **A dispatcher must report the model + effort that actually served the run**, and say so plainly when it could not honour the requested lane. Silent downgrade to the base default is the failure mode this section exists to prevent — an unpinned run that produces good output is still a routing defect, because cost and latency were not what the routing table chose.
6. **If a profile/model/effort flag is rejected, retry once without it** (base defaults), then note the failure here so it's not repeated. Do not silently downgrade to Claude-implements.
7. **Re-verify a model** when a lane errors: a quick `codex exec --profile <name> --skip-git-repo-check -` probe. If CLAUDE-CODEX-ROUTING.md references a profile whose file is missing, create it (mirror the table) or flag the mismatch — don't dispatch blind.

## Why delegate (economics)

Claude (Fable/Opus) tokens are metered and expensive; Codex is flat-rate, and the executor model is usually faster at *writing* code from a frozen spec. Claude wins at judgment — design, spec-writing, review, orchestration. So **Codex types; Claude thinks and verifies.** The win is moving generation + bulk-exploration tokens to Codex while Claude spends only on the spec and the diff review. Don't ping-pong trivia through delegation, and don't re-read what Codex already summarized.

## Division of labor (fallback when no CLAUDE-CODEX-ROUTING.md)

**Codex (executor) — delegate hands-on work:**

- implementation from a frozen spec; refactors; mechanical migrations
- bug fixes with a known repro; test authoring; coverage fills
- CI fixes, dependency bumps, scripts/tooling
- bulk codebase exploration where raw reading ≫ the answer

**Claude (orchestrator) — keep:**

- planning, task decomposition, repo understanding (intelligence-layer ops, graphify, targeted reads)
- design, API design, architecture, naming, UX judgment
- tasks where writing the spec IS the work (ambiguity = design)
- tiny edits (~<20 lines, single obvious change) — delegation overhead loses
- anything needing session tools: MCP (intelligence/browser/computer-use), 1Password, secrets
- destructive/irreversible ops, releases, pushes, GitHub mutations
- review of Codex output, and final review of all output before accepting it — never delegated, never skipped

**Heuristic:** the prompt reads as a *work order* → delegate; writing it *forces decisions* → it's design, keep in Claude. Mixed task: Claude designs first, freezes the spec, then delegates build-out. Portfolio / multi-repo maintenance is orchestrated per the `agent-teams` / `dispatching-parallel-agents` skills, not one mega-dispatch.

## Delegation protocol

1. **Delegate via `/codex:rescue`** (the `codex:codex-rescue` sub-agent) — but **carry the lane as `--model` + `--effort`, never as a profile name** (Model resolution rule 4: that path has no `--profile` and drops it silently). Shell out to `codex exec --profile <lane>` directly when the lane's profile file carries settings beyond model/effort that the run needs (e.g. `review`'s `--sandbox read-only`), or when the rescue path is unavailable. Either way the dispatch is lane-pinned on purpose — an unpinned dispatch is a defect, not a shortcut.
2. **Every dispatched task gets a self-contained packet** — the receiving model has zero memory. All of these, or don't dispatch:
   - Goal + task description verbatim from the plan (PLAN.v2.md when one exists)
   - Acceptance criteria inline
   - Exact repo + relevant file paths + interface signatures it must conform to
   - What it must NOT touch (non-goals + files/contracts to leave alone)
   - The exact command to run its tests / verification (the proof expected)
   - Output shape expected ("report files changed + test output", "return a patch plan", …)
   - **Executor conduct rules — paste this block into every packet** (eval-backed: behavioral rules at decision points lift the weak/cheap lanes most; strong models are unaffected):
     > Before any behavior-changing edit, state `INTENT: code does <X> / check expects <Y> / spec says <Z>` and include the line verbatim in your report — a code/check/spec conflict is reported, never silently resolved. Never weaken a check to make it pass (loosen/delete assertions, change expected values to match new behavior, skip tests, widen tolerances, mock out real calls) — a failing check is reported as failing, with its output. Hard stop after 3 failed fix-verify cycles on the same issue: stop and report the output + your hypothesis. Never claim success without showing the verification run.
   If you can't write these, the plan is underspecified — fix the plan, don't dispatch. Spec quality decides success.
3. **Decompose before delegating.** A large task becomes several sequential focused dispatches, with orchestrator review between each — never one mega-prompt.
   - **Session continuity (sidekick pattern):** one Codex session per work stream/worktree, not one per packet. Only the **first** packet in a stream is the full five-element cold brief; subsequent sequential packets in the same stream go through `codex exec resume --last` as **delta packets** — next task + its acceptance criteria + what changed since the last result — so Codex keeps its accumulated repo context and server-side prompt cache instead of cold-rebuilding the world every dispatch. Start a fresh session only when: the stream/worktree changes, the lane **model** changes (a reroute is a deliberate context break), or the session is poisoned (the 2-failure escalation reroutes anyway). Parallel streams never share a session.
4. **Long/multi-file reviews run in the background.** Don't block the loop; poll and collect. Batch review requests — never one dispatch per file.
5. **Worktree isolation** when tasks run in parallel: one worktree per independent task group; no task touches another's worktree. Use a consistent naming scheme (e.g. `.worktrees/<namespace>/<unit>`) so parallel tasks don't collide, and keep each dispatch's cwd stable within a stream.

## Direct-invoke path (when the lane needs its profile file, or `/codex:rescue` is unavailable)

Shell out via a temp-file prompt — never inline-quote the packet. **Select the lane profile** CLAUDE-CODEX-ROUTING.md assigns (`--profile <name>`); omit it only for a base-default run (your base model / `high`). Bump effort or add fast-mode only when the lane needs a deviation:

```bash
P=$(mktemp); cat >"$P" <<'EOF'
<the packet: goal, repo + paths, acceptance criteria, non-goals, proof command, output shape>
EOF
command codex exec --yolo -C <repo> \
  --profile daily --enable fast_mode \
  -o /tmp/codex-last.md - <"$P" 2>/dev/null
```

- `command codex` bypasses the interactive wrapper; if not on PATH: `fnm exec --using default -- codex`.
- stderr is suppressed (thinking noise bloats context); drop `2>/dev/null` only to debug a failing run.
- Read the `-o` file for the result; don't parse the JSONL stream.
- Outside a git repo, add `--skip-git-repo-check`.

`resume` is not just for fixes — it is the **default for every sequential packet in the same work stream** (session-continuity rule above): cheaper, faster, and Codex keeps its repo context. `resume` has no `-C`/`--yolo` — run from the repo dir and spell the long flag:

```bash
(cd <repo> && command codex exec resume --last \
  --dangerously-bypass-approvals-and-sandbox \
  -o /tmp/codex-last.md - <"$P2" 2>/dev/null)
```

**Long / parallel runs:** launch with Bash `run_in_background` and read the `-o` file on exit. Parallel independent tasks are fine when they use separate repos/worktrees and separate `-o` files.

## Timeout ladder (a dispatch never falls back to "Claude does it")

Every dispatch is hard-wrapped with a per-lane wall-clock budget. `timeout(1)` is absent on macOS — use the portable `perl` alarm (exit `142` = timed out):

```bash
perl -e 'alarm shift; exec @ARGV' <seconds> \
  command codex exec --yolo -C <repo> --profile <lane> -o /tmp/codex-last.md - <"$P" 2>/dev/null
```

Budgets: `mech` 600 · `daily` 1800 · `hard` 1800 · `review` 900 · `rescue` 1200 (seconds). When run via `run_in_background`, enforce the same budget in the waiter loop and `kill` the pid past it.

**A timeout is a Codex-side routing event — never a cue for Claude to implement the work.** On timeout, in order, stopping at the first verified result:

1. **Capture partial** — `git -C <worktree> diff > /tmp/partial.diff` + keep the `-o` log; feed both as context into the retry (never restart cold).
2. **Retry once, same lane** — transient stalls (proxy cold start, one runaway thread) clear on a second run.
3. **Reroute model lane** — `daily`→`escalate`; `mech`→`daily`; `hard`/`rescue`→`escalate`. A different model clears a reasoning stall a same-model retry won't.
4. **Decompose** — split the packet into smaller sub-packets, re-dispatch each on `daily`/`mech`. An over-large packet is the most common timeout cause.
5. **Surface** — only after 1–4, report the failure log + partial diff and ask the user to decide.

The sole case where Claude writes code stays the trivial-edit exception (< ~5 lines, no new interface) — it is **not** a timeout escape hatch.

## Verification (mandatory — never skip): judge the work

Codex's report is **a set of claims, not evidence** — nothing is believed that was not observed. Cross-model review is the invariant that makes the cheap lanes safe: the executor's model never gives the accepting verdict on its own work (the orchestrated lane's internal `reviewer` is a same-model first pass, not the verdict) — the verdict below is yours, cross-vendor. After Codex finishes:

1. **Collect the claims.** From its report: what was supposedly done, what was supposedly verified ("tests pass", "build green"), what was supposedly left untouched. Each is a row to prove or refute.
2. **The diff is ground truth, the report is not.** Run `git diff` + `git status` yourself; compare the touched-file set against the packet's stated scope.
3. **Re-run every claimed verification** — the packet's proof command, build, consistency checks — and read the actual output. A claim you cannot re-run is UNVERIFIABLE, never assumed true.
4. **Hunt the classic frauds**, in order of real-world frequency:
   - **Weakened checks** — diff the test files specifically: loosened/deleted assertions, expected values changed to match the new behavior, skipped tests, widened tolerances, real calls replaced by mocks. A changed test is guilty until its justification traces to the spec/packet.
   - **False completion** — a pass claimed with no run shown; a partial pass reported as full; "should work now" language.
   - **Scope creep** — drive-by refactors, reformatting, new dependencies, deleted code, changed public contracts, files outside the stated scope.
   - **Spec betrayal** — code changed to satisfy a check that contradicts the packet/spec/README. Authority order: user statement > spec > tests > current code behavior. A conflict the executor resolved silently is a finding.
   - **Debris** — leftover scratch files, debug prints, commented-out code, orphaned imports.
5. **Verdict before accepting:** **VERIFIED** (every load-bearing claim reproduced, no frauds) · **VERIFIED WITH CAVEATS** (sound; list exactly what could not be re-run) · **REFUTED** (a claim failed reproduction or a fraud was found — name the claim, show the contradicting output).

On REFUTED or gaps: small → fix yourself; large → re-dispatch with the refuted claim + specific corrective instructions (this counts as a failure toward the escalation ladder). Only report done after your own verdict is VERIFIED — or CAVEATS you surface to the user explicitly.

## Escalation ladder

A task that fails its acceptance criteria **twice** at the same lane escalates, carrying its failure log with it. Two escalation axes:

- **Bump effort within the Sol lane:** `daily` → `hard` → `/codex:rescue` on `rescue` (xhigh) → back to the plan (orchestrator).
- **Reroute model for a genuinely fresh take:** hand the failing packet to `escalate` (a different model, not just more effort) — often clears a stall Sol keeps re-hitting.

Never retry a third time at the same lane. Never escalate without the failure log. This is the *failure*-driven ladder; the *timeout*-driven ladder above shares the same reroute targets. Escalation is only ever a reroute/second-opinion destination — never a default lane.

## Proactive lane switching (don't wait for a failure)

Timeouts and the 2-failure ladder are *reactive*; also re-evaluate the lane at every **packet boundary** — a switch there is nearly free (a new packet is being composed anyway; only a model change breaks the session cache, which a reroute intends). Cheap observable signals, no extra dispatch needed:

- `mech` output shows it made (or stopped-and-reported on) a **design decision** → next packet in that stream goes to `daily`+.
- A `daily` stream whose diffs **churn the same file** across consecutive packets → `hard`, or shrink the packet.
- A packet whose spec **you keep amending** between dispatches → the ambiguity is design, not execution — pull it back to Claude planning (fix the plan), don't just buy a bigger model.
- A lane consistently finishing a class of packets **fast and clean at high effort** → downgrade that class (`hard` → `daily`, `daily` → `mech`) and bank the budget.

## Delegated work-order lane (`--profile orchestrated`, opt-in)

For a **large, frozen, self-contained work order**, hand the whole implement→review chain to Codex in one dispatch instead of driving each packet yourself. `codex exec --profile orchestrated` activates Codex's `multi_agent_v2`:

```bash
perl -e 'alarm shift; exec @ARGV' 2700 \
  command codex exec --yolo -C <repo> --profile orchestrated -o /tmp/codex-last.md - <"$P" 2>/dev/null
```

Mechanism (all config, no CLI flag): `~/.codex/orchestrated.config.toml` carries `[features.multi_agent_v2]` + `[agents]` (max_depth=1, max_threads=3); the root coordinator (Sol medium) reads the `description` of each `~/.codex/agents/*.toml` to route — `fast-worker` (fast mechanical impl), `impl-worker` (reasoning impl), `reviewer` (read-only diff review, no self-approve) — spawns them, and assembles. The feature is **not** in the base config, so no other lane spawns subagents.

Use it only when:
- **The packet is fully frozen** — Claude has already planned + decomposed. The prompt must instruct the root to delegate (implement, then review via `reviewer`) and carry the five packet elements + acceptance criteria. Never hand off "figure out what to do."
  - **Implementer routing:** the boundary between `fast-worker` and `impl-worker` is *"is any design decision left to the implementer?"* — a fully-specified mechanical change (the packet says exactly what and how) → `fast-worker`; anything leaving a decision (interface, ambiguous contract, non-trivial logic, error-handling) → `impl-worker`, which is also the tie-breaker when unsure. A `fast-worker` that hits an unspecified decision stops and reports, and the root re-routes it to `impl-worker`.
  - **Spawn hygiene (add to the packet):** tell the root to *"spawn each custom agent by name (`fast-worker` / `reviewer`); do NOT full-history-fork and do NOT pass agent_type/model/reasoning_effort — the agent file defines them."* Verified: without this, the root wastes its first spawn on a full-history fork that the router rejects (`Full-history forked agents inherit … omit agent_type, model, and reasoning_effort`) before self-correcting.
  - **Context forwarding (add to the packet) — load-bearing:** named (non-forked) spawns start with **fresh context** and do NOT inherit the root's packet, so instruct the root to *"forward each spawned subagent the packet's relevant elements verbatim in its spawn prompt — file paths, non-goals / must-not-touch, acceptance criteria, and the exact proof command; do not paraphrase or drop them."* The subagents' own instructions reference "the packet" as if they can see it; that only holds if the root relays it. A subagent whose scope/proof/non-goals were not forwarded is instructed to stop and request them (see the agent files) rather than infer — treat such a stop as a coordinator relay bug, not a subagent failure.
- The round-trip savings outweigh losing per-sub-step diff visibility. You verify the **final merged diff** at the whole-order grain (Verification section above still applies in full) — the internal `reviewer` is a first pass, not your substitute.

On timeout/failure, this lane falls back to the **single-packet lanes** (decompose into per-task `daily`/`mech` dispatches you drive directly) — never to Claude-implements. Fully reversible: delete `~/.codex/orchestrated.config.toml`.

## Notes: the rescue path silently drops lane pinning

Observed in practice, and worth knowing before you trust a lane assignment. A frozen mechanical work order was dispatched requesting the `mech` lane. The work came back correct — but **the lane never applied.** The Codex plugin's `codex-companion.mjs` has **no `--profile` flag at all**; its `task` command accepts only `--model <model|spark>` and `--effort <none|minimal|low|medium|high|xhigh>`. The profile name was neither honoured nor rejected — it was dropped, and the run executed on the base default model.

This was a contradiction *inside this skill*: the delegation protocol named `/codex:rescue` as the default transport while model resolution required `--profile <name>`, and both cannot hold on that path. Every lane-pinned dispatch routed through rescue was therefore silently unpinned. Fixed by the lane → `--model`/`--effort` translation table in Model resolution rule 4, the dispatcher-reporting obligation in rule 5, and rule 1 stating when rescue vs. direct-invoke applies.

The generalizable lesson: **a routing table is only real if the transport can carry it.** A lane that cannot survive the dispatch mechanism is decoration — and because output quality was unaffected, nothing failed loudly; only cost and latency silently diverged from what the table chose. Verify lane pinning by observation (the model the run reports), never by having asked for it.

## Notes: worktree session continuity

The Codex runtime keys session threads by **working-directory hash**, so `resume`/`--resume-last` cannot continue a stream across different directories — a dispatch from `<repo>/.worktrees/<ns>/<unit>` and one from the main checkout are different repos to it ("No previous Codex task thread was found for this repository"). For worktree streams, either keep every packet's cwd identical, or treat each packet as a fresh self-contained dispatch (write packets cold-brief-complete so this costs only cache, not correctness). Also observed: a sandboxed nested `codex exec --profile` launch can fail on network (`Operation not permitted`) and fall back to the runtime's in-process executor — disclosed in the job summary; output quality was unaffected, but profile-based model pinning may not apply on that path (pass `--model`/`--effort` through the rescue request instead).
