# Codex profiles

Drop-in lane profiles for [`claude-codex-orchestrator`](../). Each file is a stock Codex **profile** — layered over your base `~/.codex/config.toml` and selected with `codex exec --profile <name>` (`codex --help` → `--profile <CONFIG_PROFILE_V2>`).

## Install

```bash
cp *.config.toml ~/.codex/
```

That's it — clone, copy, go. (Or set `CODEX_HOME` and copy there.)

## How they work

By default each profile sets **only** `model_reasoning_effort` and inherits the model from your base config, so they work on any Codex account with **no editing**.

| Profile | Effort | Lane |
| --- | --- | --- |
| `daily` | medium | normal implementation |
| `hard` | high | hard / uncertain |
| `review` | high | code review (read-only) |
| `rescue` | xhigh | stuck-task diagnosis |
| `mech` | low | mechanical edits |
| `escalate` | high | escalation / 2nd opinion |

## Optional — multi-model routing

If your account exposes more than one model, uncomment `model = "..."` in a profile to route that lane to a specific model — e.g. a cheaper model for `mech`, or an independent model for `escalate` (a genuinely fresh take on a stuck task).
