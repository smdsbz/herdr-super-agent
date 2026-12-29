# herdr-super-agent

A Router–Worker harness skill for coding agents, built on [herdr-core](https://github.com/herdrdev/herdr-core) (`hc`). It is a simplified take on DeepSeek's [super-agent](https://github.com/deepseek-ai/dsh-superagent-prototype).

The way tasks are coordinated is borrowed from Bunny, the assistant of [MiniMax Code](https://github.com/MiniMax-AI/minimax-code): tasks that change the same thing take turns, a task that needs another's result waits for it, and every task brief states what it relies on. So are the item brief and the advisor: a piece of work that takes several tasks keeps one short file that says where it stands, and a worker on a cheap model consults a stronger advisor model when it cannot decide and before it reports a plan or a finished task.

The main agent acts as the **router**. It talks to the user, triages, dispatches and relays results, and does none of the dispatched work itself, so its context stays free for the conversation. Every change, however small, goes to an **hc worker**: a child terminal started with `hc run --bg`, named after its topic and listed under the router's tab.

Nothing of substance travels through a terminal. Messages, plans, reports and progress live in files, and hc is used only to start, signal, stop and show terminals.

## How it works

```text
              you
               |   your words, decisions and questions go to the router alone
               v
  +-------------------------+                                 +-------------------------+
  | router                  |                                 | worker                  |
  | the main agent,         |------- hc run: start it ------->| a child terminal        |
  | in your hc terminal     |                                 | with its own session    |
  |                         |<---- hc send: fixed signal -----|                         |
  |                         |--- hc kill, hc rm: reclaim ---->|                         |
  +-------------------------+                                 +-------------------------+
     |              ^                                            ^              |
     | writes       | reads plans, reports and history           | reads        | writes
     v              |                                            |              v
  <working dir>/.herdr-super-agent/<task directory>/   (everything of substance is a file)
             brief.md, plan.md, report.md, progress.md, chat-history.md
```

1. You talk to the router alone. A worker is a child terminal listed under the router's tab, named after its topic, with an agent session of its own.
2. hc is used only to start a worker, to type one fixed signal into a terminal, to stop a worker and to show its screen. The signal carries no content.
3. Everything else is a file in the task directory. The router writes briefs and decisions and reads plans and reports; the worker writes the plan, the progress, the report and its entries.

```text
 you                    router                   task directory                    worker
  |                       |                            |                             |
  |-- "add csv export" -->|                            |                             |
  |                       |----- writes brief.md ----->|                             |
  |                       |......... hc run .......... +............................>|
  |                       |                            |              reads brief.md |
  |                       |                            |              writes plan.md |
  |                       |                            |<--- appends "PLAN READY" ---|
  |                       |............................+<.. hc send: fixed signal ...|
  |                       |--- reads the new entry --->|                             |
  |<-- path of plan.md ---|                            |                             |
  |                       |                            |                             |
  |- "approved, go on" -->|                            |                             |
  |                       |--- appends "APPROVED" ---->|                             |
  |                       |......... hc send ......... +............................>|
  |                       |                            |        implements, verifies |
  |                       |                            |            writes report.md |
  |                       |                            |<------ appends "DONE" ------|
  |                       |............................+<.. hc send: fixed signal ...|
  |                       |---- reads the report ----->|                             |
  |                       | verifies the deliverable   |                             |
  |<---- what changed ----|                            |                             |
  |                       |..... hc kill, hc rm ...... +............................>|

  ----- a file is written or read      ...... hc: a terminal is started, woken or stopped
```

1. A worker ends its turn only when it hands control back (`PLAN READY`, `PLAN CHANGE`, `BLOCKED`, `STEP TIMEOUT`, `DONE`, `FAILED`); after `DECISION` it carries on. The fixed signal wakes the receiver.
2. This is an `implementation` task. A `small-change` or `research` task goes from launch straight to `DONE`.
3. After `DONE` the router looks at the deliverable itself before it reports to you, and reclaims the worker's terminal in the same turn.

### Step by step

1. **Triage.** Knowledge questions and read-only investigation are answered by the router. Anything that changes files or runs a multi-step process is dispatched.
2. **Dispatch.** The router writes a task brief, then starts a worker with `hc run --bg` on the model named in the project config, passing the brief and the worker protocol as the first message.
3. **Plan gate.** For an `implementation` task the worker investigates read-only, writes `plan.md` and reports `PLAN READY`. The router relays the plan to the user, or approves it itself when it is small and low-risk. The user's decision or question goes back to the worker verbatim. `small-change` and `research` tasks skip the gate.
4. **Implement and report.** The worker implements, verifies, writes `report.md` and reports `DONE`. Every step is sized to at most 30 minutes; a step that overruns is reported to the router, which judges whether the worker is circling and asks the user when it cannot tell. An operation that cannot be split runs at most 5 minutes in the foreground; a longer one goes to the background and is polled every 5 minutes. Two polls in a row without progress are reported at once. Anything that fails three times, such as a command, a way of investigating or a verification, is reported to the router instead of being retried. The router verifies the result itself against your words, looking at the deliverable rather than only at the worker's claims, reports to the user, and reclaims the worker's terminal. A later follow-up starts a new worker on the same task directory, which continues from the files already there.

Workers write their plans, reports and messages in the language you use with the main agent.

Workers run in the project directory itself, so they take turns when they get in each other's way. Every task declares its subject, what it changes and its premises; a premise can be about code, but also about the design framework, a decision or a requirement. In one working directory only one worker implements at a time, while planning and research run in parallel against the committed code. A worker reports a far-reaching decision as soon as it settles it, and the router passes that fact on to the live tasks whose premises it may touch. Each worker then judges whether its own plan or direction still holds.

## The task directory

Work that takes more than one task gets an **item**: a directory `<working dir>/.herdr-super-agent/<item>/` that holds its task directories and a `brief.md` of its own, after Bunny's item brief. The router keeps it up to date with four parts: what is being done now and what the work will be once done, what has been decided, what waits for you, and what comes next. It is the one place to look to see where a piece of work stands, and the router answers from it when you ask.

```text
.herdr-super-agent/
|-- master-terminal-id__t3c                   the router's terminal
|-- config.yaml                               the project config: workers' model and worker types
|-- release-notes/                            an item: work that takes several tasks
|   |-- brief.md                              the item brief: where the work stands
|   `-- 20261220-1110-notes-advantages/       one of its tasks
|       |-- brief.md
|       |-- plan.md  report.md  progress.md
|       |-- chat-history.md
|       `-- session-id__<uuid>  worker-terminal-id__t5p  state__implementing
`-- 20261220-0930-export-csv/                 a task that stands alone, with the same files
```

Each task lives in `<working dir>/.herdr-super-agent/<timestamp>-<slug>/`, directly or inside the directory of the item it belongs to:

| File | What it holds |
| --- | --- |
| `brief.md` | The task: your words verbatim, scope, type, language, its subject, what it may change and its premises |
| `session-id__<uuid>` | The worker's agent session, used to resume it after a restart |
| `worker-terminal-id__<id>` | The worker's current hc terminal |
| `state__<phase>` | `planning`, `awaiting-approval`, `implementing`, `done`, `blocked` or `failed` |
| `progress.md` | What a restarted worker needs to continue |
| `plan.md`, `report.md` | The plan and the final report |
| `chat-history.md` | Every message between user, router and worker |

The router's own terminal id sits in `master-terminal-id__<id>` in the `.herdr-super-agent/` directory. To reach the other side, a party appends to `chat-history.md` and then types one fixed signal into the receiver's terminal, with the id read from the file name. The signal carries no content, so it has no length or quoting limits.

## Configuration

Each project has one config file, `<working dir>/.herdr-super-agent/config.yaml`, which the router creates on first activation. It says which model workers run on and which worker types exist:

- `worker.default`: the model, reasoning effort and context window every worker is launched with. Workers can therefore run on a cheap, fast model while the main agent keeps the stronger one.
- `worker.<type>`: a worker type, with a `description` the router matches requests against, optional model settings that override the defaults, and an optional `instructions` file the worker reads at start. The three built-in types (`implementation`, `small-change`, `research`) are listed there too.

A worker on a fast model has a second line of defense: an advisor. When it cannot decide, and again before it reports a plan or a finished task, it consults a stronger model, weighs the advice against its own evidence, and writes what it took and what it rejected under `Advisor review`. The router still verifies the result itself: the advisor review only cuts down the rounds of rework. With an agent CLI that has subagents, the advisor is one named `advisor`; without one the brief says so and the workers work alone. The skill ships a ready advisor definition, [references/advisor-agent.md](references/advisor-agent.md): place it in your agent CLI's agents directory with a model stronger than the workers'.

The skill ships no model values: they are yours, per machine and per project.

## Requirements

- herdr-core (`hc`) on `PATH`, and a session that runs inside an hc terminal (`$HC_TERMINAL_ID` is set).
- An interactive agent CLI for the workers that runs unattended, can run `hc send`, and can resume a session by id. Tested with Qoder CLI; the skill itself is CLI-agnostic â the router supplies its own launch commands.

## Install

The skill follows the [Agent Skills](https://agentskills.io/specification) format. Clone it where your agent looks for skills, under its skill name:

```sh
git clone https://github.com/smdsbz/herdr-super-agent ~/.qoder/skills/herdr-super-agent
```

Other agents use the same layout, for example `~/.agents/skills/` or `~/.claude/skills/`.

## Use

Invoke it explicitly, for example `/herdr-super-agent`. From then on the session works this way until you say to stop. Its rules are defaults: you can adjust one of them in the conversation, and the router follows your wording for the rest of the session. While decisions are waiting for you, the router ends each reply with how many are open and lists them, most urgent first, each tagged with the topic it belongs to and, wherever options can express it, showing them as bullet points.

The skill asks not to be selected on its own, but only an agent setting can enforce that. In Qoder, add this to `settings.json`:

```json
{ "skillOverrides": { "herdr-super-agent": "user-invocable-only" } }
```

## Not included

- No separate background supervisor process. Instead, while a worker is planning or implementing, the router keeps a 30-minute countdown per worker through its own agent CLI's timer facility: it resets the countdown on each report, stops it at the plan gate, on a block or on reclaim, and on silence checks the worker itself. If the worker ended its turn without reporting, the router tells it to continue; if it is hung, the router interrupts and restarts its session. At most two automatic recoveries pass without a report from the worker before the router brings it to you; permission prompts and model quota errors always go to you. A CLI with no timer facility for the router falls back to manual checking. A worker's signal that cannot be delivered is handled by the worker protocol's failure rules.
- No worktrees. Workers share the project directory, so work that would collide is sequenced instead of isolated.
- No event sources (IM, GitHub) and no persistent ticket store.

## License

MIT
