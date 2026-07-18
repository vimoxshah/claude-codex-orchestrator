# Codex profiles

Complete, ready-to-run lane profiles for [`claude-codex-orchestrator`](../). Each file is a stock Codex **profile** — layered over your base `~/.codex/config.toml` and selected with `codex exec --profile <name>` (`codex --help` -> `--profile <CONFIG_PROFILE_V2>`, Codex 0.134.0+).

## Install

```bash
cp *.config.toml ~/.codex/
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

## Change a model

Edit the `model = "..."` line in any profile to use a different model your account exposes. Verify a model resolves with:

```bash
codex exec --model <name> --skip-git-repo-check -
```
