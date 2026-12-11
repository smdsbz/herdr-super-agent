# herdr-super-agent

A Router–Worker harness skill for coding agents, built on [herdr-core](https://github.com/herdrdev/herdr-core) (`hc`). It is a simplified take on DeepSeek's [super-agent](https://github.com/deepseek-ai/dsh-superagent-prototype).

The main agent acts as the **router**. It talks to the user, triages, dispatches and relays results, and does none of the dispatched work itself, so its context stays free for the conversation. Every change, however small, goes to an **hc worker**: a child terminal started with `hc run --bg`, named after its topic and listed under the router's tab.

## How it works

1. **Triage.** Knowledge questions and read-only investigation are answered by the router. Anything that changes files or runs a multi-step process is dispatched.
2. **Dispatch.** The router writes a task brief, then starts a worker with `hc run --bg`, passing the brief and the worker protocol as the first message. Workers write their plans, reports and messages in the language you use with the main agent.
3. **Plan gate.** For an `implementation` task the worker investigates read-only, writes `plan.md` and reports `PLAN READY`. The router relays the plan to the user, or approves it itself when it is small and low-risk. The user's decision or question goes back to the worker verbatim. `small-change` and `research` tasks skip the gate.
4. **Implement and report.** The worker implements, verifies, writes `report.md` and reports `DONE`. The router checks the key claims, reports to the user, and reclaims the worker's terminal. A later follow-up starts a new worker on the same task directory, which continues from the files already there.

Reports are one-line `hc send` messages: `PLAN READY`, `PLAN CHANGE`, `BLOCKED`, `FAILED`, `DONE`. Plans and reports live in `<working dir>/.herdr-super-agent/<timestamp>-<slug>/`.

## Requirements

- herdr-core (`hc`) on `PATH`, and a session that runs inside an hc terminal (`$HC_TERMINAL_ID` is set).
- An interactive agent CLI for the workers that runs unattended and can run `hc send`. Tested with Qoder CLI (`qoder --permission-mode auto`). To use another CLI, change the launch command in `SKILL.md` and pick its unattended permission mode.

## Install

The skill follows the [Agent Skills](https://agentskills.io/specification) format. Clone it where your agent looks for skills, under its skill name:

```sh
git clone https://github.com/smdsbz/herdr-super-agent ~/.qoder/skills/herdr-super-agent
```

Other agents use the same layout, for example `~/.agents/skills/` or `~/.claude/skills/`.

## Use

Invoke it explicitly, for example `/herdr-super-agent`. From then on the session works this way until you say to stop.

The skill asks not to be selected on its own, but only an agent setting can enforce that. In Qoder, add this to `settings.json`:

```json
{ "skillOverrides": { "herdr-super-agent": "user-invocable-only" } }
```

## Not included

- No background supervisor. A worker whose process dies, or whose first message is not taken, is handled by the router's failure rules, not by an automatic watchdog.
- No event sources (IM, GitHub) and no persistent ticket store.

## License

MIT
