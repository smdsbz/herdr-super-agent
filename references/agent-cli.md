# Agent CLI notes

`<cli>` in a command stands for the worker's agent CLI. Everything specific to one CLI lives in this file, so using another CLI means editing this file and nothing else in the skill. What follows is for **Qoder CLI**, the one this skill is tested with.

## Launch and resume

- Launch unattended with a pre-assigned session: `qoder --permission-mode auto --session-id <uuid>`
- Resume a session with its context: `qoder --resume <uuid>` in place of `--session-id <uuid>`
- Model flags, one per config value: `--model <id>`, `--reasoning-effort <level>`, `--context-window <tokens>`, the last a positive integer. Pass them again when resuming: a resumed session otherwise keeps its old model.
- `qoder --list-models` prints the model names. A model of the user's own provider takes its id, such as `vendor/model`.

## Advisor

A worker consults an advisor through its agent tool with the type `advisor`, a user-level subagent definition (`~/.qoder/agents/advisor.md`) whose model is stronger than the workers'. The brief's `Advisor` line reads: `the advisor subagent, through the Agent tool`. When no such definition exists, write `none`.

The skill ships a ready definition at [advisor-agent.md](advisor-agent.md): place it in the agents directory above and fill in `model` and `effort` — a model stronger than the workers', an effort not lower than theirs. Whether to install it, where, and on which model is between the CLI's owner and the user; the skill sets no policy.

## Known behaviour

- The first message must contain no double quotes: on Windows an argument with quotes is split apart by the npm shim chain, and the task is never submitted.
- The first message is sometimes not taken: the worker sits at its welcome screen with turn 0.
- Resuming an id that does not exist lands in the session picker instead of starting work.
- Agent definitions are read when a session starts. A session does not see a definition added or fixed later, so a worker that must use one starts after it exists, or is restarted.

## For another CLI

Replace the lines above: the unattended and session flags, the resume flag, the three model flags, how a worker calls a stronger advisor model, and the quirks worth knowing. Nothing else in the skill names the CLI.
