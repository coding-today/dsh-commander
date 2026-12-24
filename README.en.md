<div align="center">

<img src="docs/assets/hero-en.svg" alt="DSH Commander — a multi-expert command layer for DeepSeek Harness" width="100%">

[![release](https://img.shields.io/github/v/release/coding-today/dsh-commander?style=flat-square&label=release&labelColor=0b0f17&color=f59e0b)](https://github.com/coding-today/dsh-commander/releases)
[![npm](https://img.shields.io/npm/v/@coding-today/dsh-commander?style=flat-square&label=npm&labelColor=0b0f17&color=cb3837)](https://www.npmjs.com/package/@coding-today/dsh-commander)
[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-0.3.0--rc.5%20%7C%200.4.0--alpha.1-2dd4bf?style=flat-square&labelColor=0b0f17)](#compatibility)
[![Node.js](https://img.shields.io/badge/Node.js-%5E24.22.3%20%7C%7C%20%3E%3D26.13.1-3fb950?style=flat-square&labelColor=0b0f17)](https://nodejs.org/)
[![CI](https://img.shields.io/github/actions/workflow/status/coding-today/dsh-commander/ci.yml?branch=main&style=flat-square&label=ci&labelColor=0b0f17)](https://github.com/coding-today/dsh-commander/actions/workflows/ci.yml)
[![tests](https://img.shields.io/badge/tests-115%20passing-3fb950?style=flat-square&labelColor=0b0f17)](https://github.com/coding-today/dsh-commander/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MITNC--1.0-e05d44?style=flat-square&labelColor=0b0f17)](LICENSE)

[**English**](README.en.md) · [简体中文](README.md) · [Release notes](https://github.com/coding-today/dsh-commander/releases/tag/v0.2.2)

</div>

**DSH Commander is a multi-expert collaboration plugin for DeepSeek Harness.** It does not think for you or dispatch work for you. It gives the model a playbook with requirements for 19 experts and five tools: check a task book before dispatch, record handoffs, keep scores and produce an evolution card for the next round, and write down practices that worked. The plugin does not intercept dispatch and cannot force the model to follow a check result.

**Jump to:** [Why a commander](#why-a-commander) · [The command loop](#a-command-loop-with-discipline) · [Quick start](#quick-start) · [The five tools](#the-five-tools) · [Expert roster](#expert-roster) · [Configuration](#configuration) · [FAQ](#faq)

## Why a commander

The most common failure in multi-agent work is not that the model is not smart enough. It is that **work dispatched with a vague brief cannot be accepted or rejected**. Instructions blur, experts improvise, and you end up with a pile of "done" that nobody can explain.

| What gets said                                     | Without a gate check                                                                | After a gate check                                                                                                                      |
| -------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| "Have an expert look at this PR."                  | The task lands in a shared pool; nobody claims it and you find out two hours later. | `D1_no_assignee` blocker: name the assignee first.                                                                                      |
| "Change the refund logic, tell me when it's done." | "Done" means whatever the expert felt like.                                         | `D2_no_acceptance` blocker: a command plus expected output, or a file list.                                                             |
| "Review the code he just wrote."                   | The reviewer has no upstream artifact and reviews thin air.                         | `D3_review_without_upstream` blocker: point `dependsOn` at the upstream task.                                                           |
| "Write it, then give it a look yourself."          | The same expert plays player and referee — which is no review.                      | `D4_self_review` blocker: reviews need a different assignee.                                                                            |
| "Run all of these at once."                        | Twelve subagents are dispatched at once and everything stalls.                      | `D5_over_concurrency` blocker: the cap is the cap.                                                                                      |
| "Let B pick up where A left off."                  | A's conclusion survives only as half-remembered hearsay.                            | `commander_handoff` writes it down: conclusion, evidence or a missing-evidence reminder, open items, what the next expert must deliver. |
| "Who did well this round?"                         | The verdict stays in chat; the next round starts from zero.                         | Scores are saved and every adjustment needs a reason. `evolve` turns lost points into an evolution card for the next task book.         |

**D codes are blockers and W codes are warnings — in the result returned by `commander_dispatch_check`.** The plugin does not stop dispatch on its own; the caller is expected to clear blockers before dispatching. See [The five tools](#the-five-tools) for the full list.

## A command loop with discipline

<img src="docs/assets/workflow-en.svg" alt="DSH Commander workflow: Brief → Gate → Handoff → Score → Evolve, back to the next Brief" width="100%">

**`commander_scoreboard evolve` turns this round's lost points and recurrences into a next-round evolution card.** Scorecards, handoff notes and the lessons ledger default to `.agent/plans/`; the commander uses the card when writing the next task book — it is not memory-based.

## What's in the box

Install it into a Web profile and restart DSH. By default every session gains five things:

|     | What lands in DSH                | What it is                                                                                                                                                                                                         |
| --- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 01  | **Always-on charter**            | Roughly 2.3k characters injected into the system prompt — think acceptance criteria before dispatch, check evidence before you accept the work. Enabled by default, present in every session without being called. |
| 02  | **The playbook**                 | The `commander` skill, roughly 86k characters: 19 experts, the seven-phase workflow and field lessons. Say "use the commander to split this" and it loads.                                                         |
| 03  | **19 experts with requirements** | Each one carries seven sections: when to summon, what you must provide, what they must return, acceptance criteria, forbidden moves, penalties and handoff.                                                        |
| 04  | **Five tools**                   | Dispatch gate, expert roster, handoff notes, scorecard and lessons ledger. They check task books and write handoffs, scores and lessons to disk.                                                                   |
| 05  | **A sidebar panel**              | The Web right-hand tab "专家": what each expert is running, how long it has been quiet and the last message in its mailbox. Refreshed every 3 seconds.                                                             |

## See it for yourself

**Real terminal output — not a UI mock-up.**

**The gate check lists concrete problems and fixes.** The example shows three blockers and two warnings; these are check results, not an automatic block on dispatch.

![The dispatch gate blocks three items](docs/screenshots/gate-blocked.png)

**A clean pass is clean.** Exit code 0, ready to drop into CI.

![The dispatch gate passes](docs/screenshots/gate-pass.png)

<details>
<summary><b>Two more: an expert brief, and the check + real mount</b></summary>

**Fetch the requirements before dispatch:** `brief` copies the seven sections into the task.

![Expert brief](docs/screenshots/expert-brief.png)

**Self-check + real mount:** `node scripts/check.mjs` is all green; `DSH_COMMANDER_TRACE=1` prints mount and monitor-route logs (four lines with the defaults).

![Check and real mount](docs/screenshots/check-and-mount.png)

</details>

> These are transcription renders of real command output: their source text is in [`docs/screenshots/src/`](docs/screenshots/src), rendered in terminal style by `python3 scripts/render-screenshots.py`. If the output changes, the image changes in the diff too.

## Quick start

### 1. Install into the Web profile

```bash
dsh plugin --profile web add @coding-today/dsh-commander@0.2.2
```

Requires **DeepSeek Harness `>=0.3.0-rc.5 || >=0.4.0-alpha.1`** and **Node.js `^24.22.3 || >=26.13.1`**.

<details>
<summary>Install from a local checkout / for development</summary>

```bash
git clone https://github.com/coding-today/dsh-commander.git
cd dsh-commander
pnpm install
dsh plugin --profile web add "$PWD"
```

A `link:` install does not install the target's own dependencies, so run `pnpm install` first. Restart DSH after changing the code.

</details>

Restart DSH after installing — plugins mount at boot.

### 2. Check the mount log before you start

```bash
DSH_COMMANDER_TRACE=1 dsh --profile web --no-open 2>&1 | grep dsh-commander
# [dsh-commander] skill "commander" registered (86109 chars) from …/assets/commander.md
# [dsh-commander] tools registered: commander_dispatch_check / commander_scoreboard / commander_ledger / commander_expert / commander_handoff
# [dsh-commander] mounted (skill=true charter=true tools=true)
# [dsh-commander] monitor route registered at /ext/commander/state
```

Nothing there? Include `2>&1`: the plugin writes traces straight to stderr because the host filters `logger.info` during boot.

The monitor-route line appears last when `monitor` is left at its default of `true`; it is absent when monitoring is off.

### 3. Say this to the session

```text
Use the commander to split this work: group it, pick experts, and run the gate before dispatching.
```

<details>
<summary><b>A full round, in seven steps</b></summary>

1. **You say** "use the commander to split this" → the `commander` skill and the always-on charter load.
2. **Before dispatch:** `commander_dispatch_check` → if it blocks, add `assignee` / `acceptance` / `dependsOn`.
3. **Before dispatch:** `commander_expert brief <slug>` → copy the seven requirements into the task.
4. **When someone takes over:** `commander_handoff` → the note lands in `.agent/plans/handoffs/`.
5. **When the work is done:** `commander_scoreboard adjust` → keep the score and its reason on disk (for the expert and the captain).
6. **Before the next round:** `commander_scoreboard evolve` → generate `expert-evolution.md` and turn lost points into required reading.
7. **At wrap-up:** `commander_ledger` → record what worked and what bit.

</details>

### Verify without installing

The CLI runs the same logic (`gate` exits 1 when blocked, so it is CI-ready):

```bash
node scripts/commander-cli.mjs gate examples/dispatch-batch-blocked.json
node scripts/commander-cli.mjs gate examples/dispatch-batch.json
node scripts/commander-cli.mjs brief qa-engineer
node scripts/commander-cli.mjs experts quality
```

## The five tools

| Tool                       | What it does                                                                       | What it leaves behind                                      |
| -------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `commander_dispatch_check` | A mechanical gate before dispatch                                                  | Blockers + the concrete fix                                |
| `commander_expert`         | Find an expert, fetch its seven requirements, list divisions                       | A brief you can paste straight into the task               |
| `commander_handoff`        | Write the note on handoff and optionally deliver it to a teammate's inbox          | `.agent/plans/handoffs/<task>--<from>-to-<to>.md`          |
| `commander_scoreboard`     | Score experts and the commander; aggregate past losses into next-round constraints | `<task>-expert-scoreboard.md` · `expert-evolution.md`      |
| `commander_ledger`         | Record what worked, what bit and which rules should stick                          | `commander-ledger.md` (auto-archived monthly past 256 KiB) |

### `commander_dispatch_check` — the pre-dispatch gate

| Parameter        | Type    | Description                                        |
| ---------------- | ------- | -------------------------------------------------- |
| `tasks`          | array   | Tasks to dispatch (fields below)                   |
| `running`        | integer | Subagents already running, default 0               |
| `maxConcurrency` | integer | Concurrency cap, defaults to the plugin config (8) |

Task fields: `subject` (required), `assignee`, `expert` (roster slug), `role` (`impl` / `review` / `qa` / `doc` / `research`), `acceptance`, `files` (blast radius), `dependsOn` (task number, **1-based**, or a subject), `peers` (expert slugs allowed to contact laterally).

Blocking codes: `D1_no_assignee`, `D2_no_acceptance`, `D3_review_without_upstream`, `D4_self_review`, `D5_over_concurrency`, `D6_unknown_expert`, `D7_unknown_peer`.
Warning codes: `W1_no_files`, `W2_write_conflict`, `W3_no_dependencies`, `W4_no_expert`.

### `commander_expert` — the roster

`action: list` (filter by division) ｜ `brief` (the seven requirements for one expert) ｜ `divisions` (list divisions).

### `commander_handoff` — handoffs between experts

`create` (write the note) ｜ `read` (fetch it). Parameters: `task`, `from`, `to` (roster slugs), `summary` (one-line conclusion; an empty value is rejected), `evidence` (checkable evidence; optional, but an empty list adds a missing-evidence reminder to the note), `openItems`, `asks` (extra requirements), `at`.
Writes `.agent/plans/handoffs/<task>--<from>-to-<to>.md` and returns a **message body ready to paste into `send_message` / `agent_teams_send_message`** — delivery belongs to the host; the note owns the content and evidence.

Add `deliver: true` + `toMember: "<teammate|captain>"` to skip the manual paste: the plugin calls the host's `agent_teams_send_message` and delivers the body into the recipient's inbox, with the receipt reporting `live / wake / mailbox / duplicate`.
`from` / `to` are slugs validated against the roster; that is not caller authentication, so the caller must fill them honestly. `deliver: true` depends on `agent_teams_send_message` being registered in the session; if it is not available, the tool returns an error.

### `commander_scoreboard` — the scorecard (captain + experts)

`init` (create the card; needs `task` + `experts`) ｜ `adjust` (add or subtract points, must give a reason) ｜ `show` (read it) ｜ `evolve` (aggregate history into an evolution card).
Writes `.agent/plans/<task>-expert-scoreboard.md`. Starts at 100; a single adjustment is capped at ±100; the running total is not clamped.

**The captain is on the board.** `init` always puts a `captain` row first; `adjust` accepts `captain` / `指挥官` / `commander` as the expert to score the commander itself. A commander who dispatches badly — acceptance criteria a machine cannot check, a missing `dependsOn`, writers that collide, a lead treated as a conclusion — loses points like anyone else. A scorecard that only scores experts means a commander who never evolves.

`evolve` without a `task` scans `<plansDir>/*-expert-scoreboard.md` and aggregates all history into `.agent/plans/expert-evolution.md`:

- **Next-round required reading (30 seconds before dispatch):** the commander's most recent own mistake + each expert's must-include penalty items (for experts below "normal dispatch");
- **`## captain，指挥官`:** score, this round's dispatch discipline, its own mistakes (copied verbatim into the start of the next task book as "do not repeat"), and what it got right;
- **One block per expert:** tier + past lost points + reusable practices;
- **Next-round dispatch instructions:** `| Role | Tier | Must be written into the task book |` — paste it straight into the next task book. Reading it is not enough.

**The scorecard is not a ledger** — the point is that next round's dispatch differs from last round's:

- Scores do not add across tasks (each card starts at 100 independently); use the most recent card's current score plus the full history of reasons;
- When writing the next task book, copy every past lost point verbatim into that expert's "penalties / forbidden moves"; the same reason recurring ≥ 2 times is marked `×N recurring`, and the commander should also record a failure in the ledger (fixing it is the commander's job, not just the expert's);
- If the same dispatch mistake by the commander recurs ≥ 2 times, the evolution card calls it out and requires running `commander_dispatch_check` before dispatch; whether to follow it still rests with the commander;
- Tiers guide dispatch decisions: **≥90 normal dispatch ｜ 70–89 stricter acceptance ｜ 50–69 stricter + second review ｜ <50 downgraded to research/doc only**;
- Unreadable or unrelated files are skipped and reported; with no cards yet, the evolution card is still written.

### `commander_ledger` — the lessons ledger

Appends "what worked / what bit / rule to keep" to `.agent/plans/commander-ledger.md`, newest on top; past 256 KiB it rotates to `commander-ledger-YYYYMM.md`.

## Sidebar: live expert progress

The plugin registers a right-sidebar tab ("专家") in the Web client. Every 3 seconds it reads local team state and lays out **what every expert is doing right now**:

- Green dot = working (the team record says `working`, or the member holds a `claimed` / `in_progress` task); grey = idle; red = removed. An expert with no task is never drawn as "busy".
- One row per member: name, role, current task (id + subject + status + how long since the last update), and the last message in its mailbox.
- Team header: working / total, pending, completed, failed; a `halted` team is flagged as paused.

The data comes from the host team plugin's own state under `<workspace>/.agent-teams/`; this plugin only reads it:

```bash
curl -s http://127.0.0.1:<port>/ext/commander/state | jq .totals
# { "workspaces": 1, "teams": 1, "members": 3, "working": 2 }
```

`monitor: false` only turns off the server route `/ext/commander/state`; the Web client still registers the "专家" tab, but it receives no data. The panel shows only the host's team records: **it never invents progress** — if an expert really stalls, you see a stale timestamp, not a spinner.

## Expert roster

| Division            | Experts                                                                               |
| ------------------- | ------------------------------------------------------------------------------------- |
| Product             | `prd-expert`                                                                          |
| Design              | `ux-expert`, `ux-auditor`                                                             |
| Engineering         | `fullstack-arch`, `frontend-developer`, `devops-sre`                                  |
| Quality & debugging | `qa-engineer`, `bug-diagnosis-expert`, `code-review-expert`, `critical-code-reviewer` |
| Security            | `sec-auditor`                                                                         |
| Data                | `data-analyst`                                                                        |
| Operations          | `ops-expert`                                                                          |
| Research            | `research-expert`                                                                     |
| Docs                | `skill-creator`                                                                       |
| Localization        | `i18n-ja-reviewer`, `i18n-ko-reviewer`, `i18n-es-reviewer`, `i18n-pt-br-reviewer`     |

All seven requirements for every expert live in `lib/experts.js` (single source) and are mirrored into the skill appendix by `pnpm run roster`.
To read one in full: `node scripts/commander-cli.mjs brief sec-auditor`.

## Configuration

Set these in the profile's `cordis.patch.yml`:

| Key                | Default               | Meaning                                                                              |
| ------------------ | --------------------- | ------------------------------------------------------------------------------------ |
| `skillName`        | `commander`           | Skill name to register                                                               |
| `registerSkill`    | `true`                | Register the playbook skill                                                          |
| `promptSection`    | `true`                | Inject the always-on charter                                                         |
| `promptOrder`      | `118`                 | Charter order (after 0, before the host PLAN_POLICY 500)                             |
| `tools`            | `true`                | Register the five tools                                                              |
| `plansDir`         | `.agent/plans`        | Scorecard and ledger directory (workspace-relative)                                  |
| `ledgerFile`       | `commander-ledger.md` | Ledger file name (no directories)                                                    |
| `maxConcurrency`   | `8`                   | Concurrency cap shared by the charter and the gate                                   |
| `skillDescription` | built in              | Skill description for the catalog                                                    |
| `monitor`          | `true`                | Registers the `/ext/commander/state` route (the Web "专家" tab is always registered) |

`plansDir` / `ledgerFile` are allow-list validated: absolute paths, `~` and `..` are rejected, fall back to the defaults and emit a warning.
All writes go through the host's `ctx.fs`, so **a read-only session cannot write** — that is deliberate; the tools never bypass session permissions.

## Non-goals

- **Not an auto-dispatcher.** The gate answers "can this batch be dispatched"; the model still performs the dispatch.
- **Does not decide for experts.** Requirements live in the roster; professional calls stay with the experts.
- **Does not guarantee quality.** A check result can point out a blocker such as "no acceptance criteria", but whether to revise the task book or dispatch is still up to the model; it does not guarantee that dispatched work is correct.
- **No network, no model calls.** Tools use the host's fs / teams capabilities to read, write and deliver; every write stays under `<plansDir>` (default `.agent/plans`) and tools never bypass a read-only session. The sidebar monitor only reads the local team state under `<workspace>/.agent-teams/`.

## FAQ

**1. Why restart DSH?** Plugins mount at boot (`dsh.bundle.patch`), so installing or changing code needs a restart.

**2. `ERR_MODULE_NOT_FOUND Cannot find package '@deepseek-ai/schemastery'` at boot?**
`dsh plugin add` uses pnpm's `link:`, which does not install the target's dependencies. Run `pnpm install` in the plugin directory first.

**3. Install refused with `incompatible with dsh …`?** The version gate reads `engines.dsh`. Bump the lower bound after upgrading DSH, or pass `--accept-risk` (recorded in the profile).

**4. A project ships its own `commander` skill — who wins?**
Precedence is `project > runtime > user`: a project-level skill of the same name overrides the one this plugin registers at runtime, which in turn overrides a `user` skill. To let this plugin's playbook win, do not ship a same-name skill in the project. Edit `lib/experts.js` and run `pnpm run roster` to change the roster.

**5. How do experts talk to each other?**
Delivery is a host capability (`send_message` / `agent_teams_send_message`); this plugin does not take over transport and does not authenticate callers. It sets out the _discipline_ and the handoff content: a task must list `peers` to allow lateral contact (not in the roster → `D7_unknown_peer`), cross-expert handoffs should produce a `commander_handoff` note (which can use `deliver: true` to go straight into a teammate's inbox), anything unlisted goes through the commander, and there is exactly one source of external conclusions. These are playbook rules; the tools do not block violations of communication policy.

**6. What happens if I score in a read-only session?** The sandbox rejects the write and the tool returns an error. There is no write path that bypasses session permissions.

**7. `brief` says it matches several experts.** Matching accepts a slug, full name or substring, but only a unique hit is returned. Fragments like `expert` match six — use the full slug.

**8. `DSH_COMMANDER_TRACE=1` shows no log?** The host filters `logger.info` during boot, so this plugin writes traces straight to stderr. Make sure your command includes `2>&1 | grep dsh-commander`.

**9. How do I add my own expert?** Add one entry in `lib/experts.js` (seven sections, penalty scale `-15/-20/-25/-40`) → `pnpm run roster` → `pnpm test` → restart. The gate recognises the new slug automatically.

**10. After installing the old version, the host won't boot: `1 required plugin did not activate`?**
`0.1.0-rc.1`'s `dependencies` pinned `@deepseek-ai/dsh-tools@0.2.1-rc.2`. Profiles are hoisted installs, so this copy is "closer" than the host's `@deepseek-ai/dsh-base` and the `tools` service loads from it. It then lacks `@deepseek-ai/cordis` itself (profiles use `autoInstallPeers: false`), the import fails, `tools` never registers, all eight plugins that need it stay pending, and boot aborts. Fix: move these two packages to `peerDependencies` (follow the host's versions) and leave `dependencies` empty. If the old version is already installed, recover one of two ways:

```bash
# Option 1: remove the copy that shadowed the host's (leaves your sessions and settings alone)
rm -rf ~/.dsh/profiles/<profile>/node_modules/@deepseek-ai/dsh-tools
# Option 2: use the third button in the crash dialog: "Disable third-party plugins, back up profile patch, and restart"
```

Then upgrade to `v0.2.2` (`dsh plugin --profile web add @coding-today/dsh-commander@0.2.2`) and restart. `test/package.test.mjs` blocks any change that puts `@deepseek-ai/*` back into `dependencies`.

## Compatibility

| Item             | Version                                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| DeepSeek Harness | Tested on **0.3.0-rc.5** and **0.4.0-alpha.1** (macOS + Node 24.22.3 / 24.24.0); `engines.dsh` requires `>=0.3.0-rc.5 \|\| >=0.4.0-alpha.1` |
| Node.js          | `^24.22.3 \|\| >=26.13.1` (CI runs 24.22.3)                                                                                                 |
| Platform         | macOS mount verified; Linux and Windows are covered by CI (lint → format → roster → examples → test → pack), with no host mount run there   |

> `engines.dsh` has no upper bound: passing the gate is not the same as being tested. After a host major upgrade, re-run `node scripts/check.mjs` and confirm one real mount with `DSH_COMMANDER_TRACE=1`.
>
> **Packages provided by the host under `@deepseek-ai/*` always go in `peerDependencies`**: profiles use hoisted installs, so putting them in `dependencies` creates a real copy that shadows the host — exactly the boot failure in FAQ 10.

## Repository layout

```text
dsh-commander/
├── lib/
│   ├── index.js        # apply: skill, charter, five tools, monitor route
│   ├── defaults.js     # single source for dirs, file names, cap, error prefix
│   ├── charter.js      # always-on charter text
│   ├── experts.js      # 19 experts with seven requirements (single source)
│   ├── handoff.js      # handoff notes and their message body
│   ├── dispatch.js     # dispatch gate (pure functions)
│   ├── scoreboard.js   # scorecard build/parse + captain/expert evolution aggregation
│   ├── ledger.js       # ledger insertion and rotation
│   ├── monitor.js      # read-only team state for the sidebar panel
│   ├── client.js       # web sidebar "专家" panel
│   └── workspace.js    # path allow-list + host fs read/write (incl. plans dir listing)
├── assets/commander.md # playbook skill (roster appendix is generated)
├── scripts/            # roster renderer, example regen, CLI, screenshot renderer, one-command check
├── test/               # 115 cases (node --test, incl. real fs contracts)
├── examples/           # runnable batches with real gate output
├── docs/assets/        # README hero and workflow images (SVG)
├── docs/screenshots/   # README screenshots and their real source transcripts
├── .github/            # CI, issue / PR templates, release workflow
└── cordis.patch.yml    # profile mount entry
```

## Development

```bash
pnpm install
pnpm run check       # lint → format → roster → examples → test (CI also runs npm pack --dry-run)
pnpm run roster      # regenerate the roster appendix after editing lib/experts.js
pnpm run screenshots # re-render images after editing docs/screenshots/src/*.txt
```

Besides stub tests, `pnpm test` includes `test/live-fs.test.mjs`: it loads the **real `@deepseek-ai/dsh-fs-local`** from the local DSH install and verifies that `lstat` returns `undefined` for a missing path, that `listDir` throws `FS_NOT_FOUND` for a missing directory, and what `type` a directory entry reports (`file` or not) — three contracts `evolve` depends on. When no DSH install is found (or a different `DSH_HOME` is set), that file **skips rather than fails**.

## Contributing

Issues and PRs are welcome. Before touching code, read [CONTRIBUTING.md](./CONTRIBUTING.md) and the invariants in [AGENTS.md](./AGENTS.md): writes only go through `lib/workspace.js`; tool names, parameter names and blocking codes are public contracts; the always-on charter must stay short; roster changes must run `pnpm run roster`. See [SECURITY.md](./SECURITY.md) for security reports.

## License

[MITNC-1.0 (MIT + NO CLAUDE)](./LICENSE) © 2026 二锅头不上头
