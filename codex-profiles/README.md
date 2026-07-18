# Codex profiles

Complete, ready-to-run lane profiles for [`claude-codex-orchestrator`](../). Each file is a stock Codex **profile** — layered over your base `~/.codex/config.toml` and selected with `codex exec --profile <name>` (`codex --help` → `--profile <CONFIG_PROFILE_V2>`, Codex 0.134.0+).

## Install

```bash
cp *.config.toml ~/.codex/
```

Then make sure your base `~/.codex/config.toml` has a `model` set — see [`config.base.example.toml`](config.base.example.toml). `codex login` creates the base file; merge in the two keys if they're missing. That's it — copy and run.

## What ships

Every profile pins **`gpt-5.6`** (the current OpenAI Codex flagship) and a per-lane reasoning effort:

| Profile | Model · Effort | Lane |
| --- | --- | --- |
| `daily` | gpt-5.6 · medium | normal implementation |
| `hard` | gpt-5.6 · high | hard / uncertain |
| `review` | gpt-5.6 · high | code review (read-only) |
| `rescue` | gpt-5.6 · xhigh | stuck-task diagnosis |
| `mech` | gpt-5.6 · low | mechanical edits |
| `escalate` | gpt-5.6 · high | escalation / 2nd opinion |

Valid `model_reasoning_effort` values: `minimal · low · medium · high · xhigh`.

## Change the model

Edit the `model = "..."` line in any profile to use a different model your account exposes — e.g. a lighter model for `mech`, or an independent one for `escalate`. Verify a model resolves with:

```bash
codex exec --model <name> --skip-git-repo-check -
```
