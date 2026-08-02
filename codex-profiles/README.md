# Codex profiles and custom agents

Ready-to-run configuration for [`claude-codex-orchestrator`](../). Direct profiles layer over `~/.codex/config.toml` and are selected with `codex exec --profile <name>`. Custom agents are active only when `orchestrated.config.toml` enables `multi_agent_v2` for one invocation.

## Install without replacing the base config

For an upgrade from the former six-profile / three-agent layout, move only the replaced files into a recoverable backup before copying the current set:

```bash
legacy_dir=~/.codex/legacy-claude-codex-orchestrator
mkdir -p "$legacy_dir/agents"

for legacy_file in daily.config.toml hard.config.toml review.config.toml rescue.config.toml mech.config.toml escalate.config.toml; do
  test ! -e ~/.codex/"$legacy_file" || mv ~/.codex/"$legacy_file" "$legacy_dir/"
done

for legacy_agent in fast-worker.toml impl-worker.toml reviewer.toml; do
  test ! -e ~/.codex/agents/"$legacy_agent" || mv ~/.codex/agents/"$legacy_agent" "$legacy_dir/agents/"
done
```

Install the current profiles and agents:

```bash
cp *.config.toml ~/.codex/
mkdir -p ~/.codex/agents
cp agents/*.toml ~/.codex/agents/
```

Merge [`config.base.example.toml`](config.base.example.toml) into the existing base only when its model keys are missing. Preserve providers, trust settings, hooks, MCP configuration, and unrelated user settings.

## Direct profiles

Use these for a single bounded Claude-to-Codex packet:

| Profile | Model | Effort | Tier | Role |
| --- | --- | --- | --- | --- |
| `luna-worker` | `gpt-5.6-luna` | max | default | Default fully specified executor |
| `luna-fast-worker` | `gpt-5.6-luna` | max | fast | Urgent fully specified executor |
| `terra-implementer` | `gpt-5.6-terra` | high | default | Localized implementation judgment |
| `sol-implementer` | `gpt-5.6-sol` | high | default | Toughest/highest-risk implementation |
| `sol-review` | `gpt-5.6-sol` | high | default | Review with `--sandbox read-only` |
| `sol-rescue` | `gpt-5.6-sol` | xhigh | default | Stuck-task diagnosis |

Use the Luna Fast profile only when latency materially matters; its service tier can consume credits faster.

## Orchestrated lane

Use `codex exec --profile orchestrated` only for a large frozen work order. Its Sol medium root chooses among:

| Agent file | Agent name | Model | Effort | Tier | Sandbox |
| --- | --- | --- | --- | --- | --- |
| `luna-worker.toml` | `luna_worker` | `gpt-5.6-luna` | max | default | workspace-write |
| `luna-fast-worker.toml` | `luna_fast_worker` | `gpt-5.6-luna` | max | fast | workspace-write |
| `terra-implementer.toml` | `terra_implementer` | `gpt-5.6-terra` | high | default | workspace-write |
| `sol-implementer.toml` | `sol-implementer` | `gpt-5.6-sol` | high | default | workspace-write |
| `sol-reviewer.toml` | `sol-reviewer` | `gpt-5.6-sol` | high | default | read-only |

`max_depth = 1` prevents workers from recursively spawning workers. `max_threads = 3` permits bounded parallelism. The feature remains off in the base configuration and every direct profile.

## Validate

Parse every TOML file, then ask the installed Codex version to load strict configuration:

```bash
python3 -c 'import pathlib,tomllib; files=list(pathlib.Path("codex-profiles").rglob("*.toml")); [tomllib.loads(p.read_text()) for p in files]; print(f"parsed {len(files)} TOML files")'
codex exec --strict-config --profile orchestrated --sandbox read-only --ephemeral \
  "Reply exactly CONFIG_OK. Do not use tools or modify files."
```

The smoke command consumes one model turn because `--help` exits before resolving the selected profile. The profile format and fields in this repository were validated against Codex CLI 0.142.4. Newer or older versions may reject model, effort, service-tier, or multi-agent fields; initialize the profile with `--strict-config` before dispatching.
