# Codex profiles

Complete, ready-to-run lane profiles for [`claude-codex-orchestrator`](../). Each file is a stock Codex **profile** — layered over your base `~/.codex/config.toml` and selected with `codex exec --profile <name>` (`codex --help` -> `--profile <CONFIG_PROFILE_V2>`, Codex 0.134.0+).

## Install

```bash
cp *.config.toml ~/.codex/                                  # 6 lane profiles + opt-in orchestrated
mkdir -p ~/.codex/agents && cp agents/*.toml ~/.codex/agents/   # orchestrated's 3 subagents
```

Then make sure your base `~/.codex/config.toml` has a `model` set - see [`config.base.example.toml`](config.base.example.toml). `codex login` (ChatGPT sign-in) gives you the models below. That's it - copy and run.

## The models

These are OpenAI's three GPT-5.6 Codex models (ChatGPT sign-in). Each lane pins the right one:

| Profile | Model | Effort | Why |
| --- | --- | --- | --- |
| `daily` | `gpt-5.6-sol` | medium | Sol - complex, high-value work; the everyday driver |
| `hard` | `gpt-5.6-sol` | high | Sol at high effort for hard / uncertain work |
| `review` | `gpt-5.6-sol` | high | Sol for code review (read-only) |
| `rescue` | `gpt-5.6-sol` | xhigh | Sol at max effort for stuck-task diagnosis |
| `mech` | `gpt-5.6-luna` | low | Luna - fast, clear, repeatable mechanical work |
| `escalate` | `gpt-5.6-terra` | high | Terra - a different model for an independent second opinion |

Valid `model_reasoning_effort` values: `minimal | low | medium | high | xhigh`.

## Orchestrated lane (opt-in, off by default)

`orchestrated.config.toml` + the three files in [`agents/`](agents/) are a **separate, opt-in lane** — a single dispatch that hands a frozen implement→review chain to Codex's `multi_agent_v2`. The root coordinator (Sol · medium) routes to the subagents by reading their `description`:

| Subagent | Model | Effort | Sandbox | Role |
| --- | --- | --- | --- | --- |
| `fast-worker` | `gpt-5.6-luna` | medium | workspace-write | Fast mechanical impl — no design decision left to it |
| `impl-worker` | `gpt-5.6-sol` | high | workspace-write | Reasoning impl — anything leaving a decision; tie-breaker |
| `reviewer` | `gpt-5.6-sol` | high | read-only | Reviews the diff; cannot write or self-approve |

It stays inert unless you dispatch `codex exec --profile orchestrated` — the base config never enables the feature, so the six lanes above are unaffected. Fully reversible: delete `~/.codex/orchestrated.config.toml`. See [`../ROUTING.md`](../ROUTING.md) §"Delegated work-order lane" for when to reach for it.

## Change a model

Edit the `model = "..."` line in any profile to use a different model your account exposes. Verify a model resolves with:

```bash
codex exec --model <name> --skip-git-repo-check -
```
