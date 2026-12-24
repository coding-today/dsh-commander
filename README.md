<div align="center">

<img src="docs/assets/hero.svg" alt="DSH Commander — 给 DeepSeek Harness 的多专家指挥部" width="100%">

[![release](https://img.shields.io/github/v/release/coding-today/dsh-commander?style=flat-square&label=release&labelColor=0b0f17&color=f59e0b)](https://github.com/coding-today/dsh-commander/releases)
[![npm](https://img.shields.io/npm/v/@coding-today/dsh-commander?style=flat-square&label=npm&labelColor=0b0f17&color=cb3837)](https://www.npmjs.com/package/@coding-today/dsh-commander)
[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-0.3.0--rc.5%20%7C%200.4.0--alpha.1-2dd4bf?style=flat-square&labelColor=0b0f17)](#兼容性)
[![Node.js](https://img.shields.io/badge/Node.js-%5E24.22.3%20%7C%7C%20%3E%3D26.13.1-3fb950?style=flat-square&labelColor=0b0f17)](https://nodejs.org/)
[![CI](https://img.shields.io/github/actions/workflow/status/coding-today/dsh-commander/ci.yml?branch=main&style=flat-square&label=ci&labelColor=0b0f17)](https://github.com/coding-today/dsh-commander/actions/workflows/ci.yml)
[![tests](https://img.shields.io/badge/tests-115%20passing-3fb950?style=flat-square&labelColor=0b0f17)](https://github.com/coding-today/dsh-commander/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MITNC--1.0-e05d44?style=flat-square&labelColor=0b0f17)](LICENSE)

[**简体中文**](README.md) · [English](README.en.md) · [发布说明](https://github.com/coding-today/dsh-commander/releases/tag/v0.2.1)

</div>

**DSH Commander 是 DeepSeek Harness 的多专家协作插件。** 它不替你思考，也不会自动派活；它给模型一份带 19 位专家要求的作战手册和五个工具：派发前检查任务书，交接时留下记录，收尾时记分并生成下一轮的进化卡，把有效经验写进台账。插件不会拦截宿主的派发，也不能强制模型采纳检查结果。

**快速导航**：[为什么需要指挥官](#为什么需要指挥官) · [工作流](#一条有纪律的指挥链) · [三分钟上手](#三分钟上手) · [五个工具](#五个工具) · [专家名册](#专家名册) · [配置](#配置) · [常见问题](#常见问题)

## 为什么需要指挥官

多智能体协作最常见的失败，不是模型不够聪明，而是**派出去的活没法验收**。指令一模糊，专家们各自发挥，最后你收到一堆「已完成」，却没人能说清完成了什么。

| 你随口一说 | 没有检查时 | 跑过闸门检查后 |
| --- | --- | --- |
| 「让某位专家看看这个 PR」 | 任务落进共享池，两小时后才发现没人认领 | `D1_no_assignee` 阻断项：先写 assignee |
| 「改一下退款逻辑，做完告诉我」 | 什么叫「做完」全靠感觉 | `D2_no_acceptance` 阻断项：要命令 + 期望输出，或文件清单 |
| 「审查一下他刚写的代码」 | 审查者不知道审谁，只能空对空 | `D3_review_without_upstream` 阻断项：用 `dependsOn` 指向上游 |
| 「你先写，写完自己看看」 | 既当选手又当裁判，等于没审 | `D4_self_review` 阻断项：审查必须换人 |
| 「这些活一起上」 | 一次派满 12 个子智能体，全部堵死 | `D5_over_concurrency` 阻断项：超过并发上限 |
| 「让 B 接着 A 的活」 | A 的结论只剩一句口头转述 | `commander_handoff` 落盘：结论、证据或缺失提醒、未决项、下一棒要求 |
| 「这轮谁做得好？」 | 评价停在聊天里，下次从零开始 | 记分牌落盘，加减分必须写理由；`evolve` 把失分项整理进进化卡，供下一轮任务书引用 |

**D 开头的是阻断项，W 开头的是提醒项。** 它们都只是 `commander_dispatch_check` 的检查结果——插件不会自动拦截派发，调用方应先清零阻断项再派活。完整清单在[五个工具](#五个工具)。

## 一条有纪律的指挥链

<img src="docs/assets/workflow.svg" alt="DSH Commander 工作流：Brief → Gate → Handoff → Score → Evolve，再回到下一轮 Brief" width="100%">

**`commander_scoreboard evolve` 会把这一轮的失分与复发项整理进下一轮要看的进化卡。** 记分牌、交接单与经验台账默认都在 `.agent/plans/`——下一轮任务书由指挥官照卡来写，不靠记性。

## 盒子里有什么

装进 Web profile，重启 DSH。默认每个会话会多出五样东西：

|     | 装进 DSH 的               | 是什么                                                                                                                                                       |
| --- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 01  | **常驻纪律**              | 约 2.3k 字符注入 system prompt——派活前先想验收，交活时先看证据。默认启用时每个会话都在场，不等谁想起。                                                      |
| 02  | **作战手册**              | `commander` 技能，约 86k 字符：19 位专家名册、7 阶段工作流、实战踩过的坑。说一句「用指挥官拆一下」就能加载。                                                 |
| 03  | **19 位带要求的专家**     | 每位都有七节要求：何时召唤、必须给到什么、必须交回、验收判据、禁止动作、扣分项、交接。                                                                      |
| 04  | **五个工具**              | 派发闸门、专家名册、专家交接、记分牌、经验台账。检查任务书，并把交接、评分与经验写到磁盘。                                                                  |
| 05  | **一块侧边栏面板**        | Web 右侧栏「专家」：每位专家此刻在跑什么、多久没动、收件箱最后一条消息，3 秒一刷。                                                                          |

## 眼见为实

**终端里的真实输出，不是 UI 概念图。**

**闸门检查会列出具体问题与改法。** 示例输出有三条阻断项、两条提醒项；这是检查结果，不会自动阻止派发。

![派发闸门拦下三条阻断](docs/screenshots/gate-blocked.png)

**通过时干净利落。** 退出码 0，可以直接接进 CI。

![派发闸门通过](docs/screenshots/gate-pass.png)

<details>
<summary><b>再看两张：专家 brief，以及检查与真机挂载</b></summary>

**派发前先取专家要求**：`brief` 把七节要求原样抄进任务书。

![专家派遣要求](docs/screenshots/expert-brief.png)

**自带检查 + 真机挂载证据**：`node scripts/check.mjs` 全绿；`DSH_COMMANDER_TRACE=1` 打印的挂载与监控路由日志（默认配置下四行）。

![检查与真机挂载](docs/screenshots/check-and-mount.png)

</details>

> 图为真实运行输出的转录渲染：源文本在 [`docs/screenshots/src/`](docs/screenshots/src)，由 `python3 scripts/render-screenshots.py` 渲染成终端样式。输出变了，图也会在 diff 里跟着变。

## 三分钟上手

### 1. 装进 Web profile

```bash
dsh plugin --profile web add @coding-today/dsh-commander@0.2.1
```

需要 **DeepSeek Harness `>=0.3.0-rc.5 || >=0.4.0-alpha.1`** 和 **Node.js `^24.22.3 || >=26.13.1`**。

<details>
<summary>从本地 checkout 安装 / 参与开发</summary>

```bash
git clone https://github.com/coding-today/dsh-commander.git
cd dsh-commander
pnpm install
dsh plugin --profile web add "$PWD"
```

`link:` 安装不会替目标装依赖，所以第一步要先 `pnpm install`。改完代码重启 DSH 即可。

</details>

装完重启 DSH——插件在启动时挂载。

### 2. 体检：看到挂载日志再开始

```bash
DSH_COMMANDER_TRACE=1 dsh --profile web --no-open 2>&1 | grep dsh-commander
# [dsh-commander] skill "commander" registered (86109 chars) from …/assets/commander.md
# [dsh-commander] tools registered: commander_dispatch_check / commander_scoreboard / commander_ledger / commander_expert / commander_handoff
# [dsh-commander] mounted (skill=true charter=true tools=true)
# [dsh-commander] monitor route registered at /ext/commander/state
```

看不到？把 `2>&1` 带上：插件把追踪写到 stderr，因为宿主启动阶段会过滤 `logger.info`。

`monitor` 使用默认的 `true` 时，最后才会出现监控路由那一行；把它关掉后，这行不出现。

### 3. 对会话说一句

```text
用指挥官把这活拆了：先分组、找专家，派活前跑闸门。
```

<details>
<summary><b>一场完整的协作，七步怎么走</b></summary>

1. **你说**：帮我用指挥官把这活拆了 → 模型加载 `commander` 技能 + 常驻纪律段。
2. **派活前**：`commander_dispatch_check` → 被拦就补 `assignee` / `acceptance` / `dependsOn`。
3. **派活前**：`commander_expert brief <slug>` → 把七节要求抄进任务书。
4. **换人或交棒**：`commander_handoff` → 交接单落到 `.agent/plans/handoffs/`。
5. **做完**：`commander_scoreboard adjust` → 落盘加减分与理由（专家 + 指挥官各看一遍）。
6. **下一轮前**：`commander_scoreboard evolve` → 生成 `expert-evolution.md`，失分项写进新任务书。
7. **收尾**：`commander_ledger` → 把有效做法与踩坑写进台账。

</details>

### 不装插件也能验

自带 CLI 跑同一套逻辑（`gate` 不通过时退出码为 1）：

```bash
node scripts/commander-cli.mjs gate examples/dispatch-batch-blocked.json
node scripts/commander-cli.mjs gate examples/dispatch-batch.json
node scripts/commander-cli.mjs brief qa-engineer
node scripts/commander-cli.mjs experts quality
```

## 五个工具

| 工具                     | 做什么                                                                 | 留下什么                                                       |
| ------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------- |
| `commander_dispatch_check` | 派发前的机械闸门                                                       | 阻断项 + 具体改法                                              |
| `commander_expert`       | 查专家、取七节要求、列领域                                             | 可原样抄进任务书的 brief                                       |
| `commander_handoff`      | 换人或交棒时写交接单，可直投对方收件箱                                 | `.agent/plans/handoffs/<task>--<from>-to-<to>.md`              |
| `commander_scoreboard`   | 给专家和指挥官记分；把历史失分聚合为下一轮约束                         | `<task>-expert-scoreboard.md` · `expert-evolution.md`          |
| `commander_ledger`       | 把有效做法、踩坑与固化规则写进台账                                     | `commander-ledger.md`（超过 256 KiB 自动按月归档）             |

### `commander_dispatch_check` — 派发前闸门

| 参数             | 类型    | 说明                                       |
| ---------------- | ------- | ------------------------------------------ |
| `tasks`          | array   | 待派发的任务，字段见下                     |
| `running`        | integer | 当前已在跑的子智能体数，默认 0             |
| `maxConcurrency` | integer | 并发上限，默认取插件配置（8）              |

任务字段：`subject`（必填）、`assignee`、`expert`（名册 slug）、`role`（`impl` / `review` / `qa` / `doc` / `research`）、`acceptance`、`files`（影响面）、`dependsOn`（任务序号，**1 起**，也可写 subject）、`peers`（可横向联系的专家 slug）。

阻断码：`D1_no_assignee`、`D2_no_acceptance`、`D3_review_without_upstream`、`D4_self_review`、`D5_over_concurrency`、`D6_unknown_expert`、`D7_unknown_peer`。
告警码：`W1_no_files`、`W2_write_conflict`、`W3_no_dependencies`、`W4_no_expert`。

### `commander_expert` — 专家名册

`action: list`（按领域筛选）｜`brief`（取某位的七节要求）｜`divisions`（列领域）。

### `commander_handoff` — 专家交接

`create`（写交接单）｜`read`（取回）。

参数：`task`、`from`、`to`（名册 slug）、`summary`（一句话结论，空着会被拒）、`evidence`（可复核证据；留空不拒绝，但交接单会写入缺失提醒）、`openItems`（未决项）、`asks`（额外要求）、`at`。
落盘 `.agent/plans/handoffs/<task>--<from>-to-<to>.md`，并直接输出**可粘贴进 `send_message` / `agent_teams_send_message` 的消息正文**——投递归宿主，交接内容与证据归这张单子。

加 `deliver: true` + `toMember: "<团队成员名|captain>"` 可以免去手工粘贴：插件调用宿主的 `agent_teams_send_message` 把正文直接投进对方收件箱，回执给出 `live / wake / mailbox / duplicate`。
`from` / `to` 只是经名册校验的 slug，不构成身份认证，请由调用方如实填写。`deliver: true` 依赖会话里已注册的 `agent_teams_send_message`；没有这个工具时会返回错误。

### `commander_scoreboard` — 记分牌（指挥官 + 专家）

`init`（建牌，需 `task` + `experts`）｜`adjust`（加减分，必须写理由）｜`show`（读取）｜`evolve`（聚合历史，生成进化卡）。
落盘：`.agent/plans/<task>-expert-scoreboard.md`。起始 100 分，单次增减绝对值 ≤ 100，累计不钳制。

**牌上有两方。** `init` 自动在最前面写入 `captain`（指挥官）行；`adjust` 的 `expert` 写 `captain` / `指挥官` / `commander` 都是给指挥官自己记分。指挥官派错了——验收不可机械判定、漏了 `dependsOn`、写者撞车、把线索当结论——照样扣分。只给专家打分的记分牌，等于指挥官永远不进化。

`evolve` 不带 `task`，扫描 `<plansDir>/*-expert-scoreboard.md`，把全部历史汇总成 `.agent/plans/expert-evolution.md`：

- **下轮必读（派发前 30 秒）**：指挥官最近一次自身失误 + 每个非「正常派发」档专家的必写扣分项；
- **`## captain，指挥官`**：分数、本轮派发纪律、自身失误（原样抄进新任务书开头「我不要重复」）、做对的地方；
- **每个专家一段**：分数档位 + 历史失分 + 可复用做法；
- **下一轮派发指令**：`| 角色 | 档位 | 必写进任务书 |` 表格——直接抄进任务书，不是看过就算。

**记分牌不是账本**——目的是让下一轮派发与上一轮不同：

- 分数不跨任务相加（每张牌独立从 100 起）；取「最近一张牌的当前分」+ 完整理由历史；
- 下一轮写任务书时，应把每条历史失分原样抄进该专家的「扣分项 / 禁止动作」；同一理由复发 ≥ 2 次会标 `×N 复发`，指挥官也应同时在台账记一条 failure（纠正是指挥官的责任，不只是专家的）；
- 指挥官同一派发错误复发 ≥ 2 次时，进化卡会标出，并要求派发前先跑 `commander_dispatch_check`；是否照做仍取决于指挥官；
- 档位用于决定派活策略：**≥90 正常派发｜70–89 加严验收｜50–69 加严 + 二次复核｜<50 降级只派 research·doc**；
- 坏文件、非记分牌文件只跳过并上报；还没有任何牌时也照样写卡。

### `commander_ledger` — 经验台账

把「有效做法 / 踩坑教训 / 固化规则」追加到 `.agent/plans/commander-ledger.md`，最新在最上；超过 256 KiB 自动归档为 `commander-ledger-YYYYMM.md`。

## 侧边栏：专家进展实时面板

插件在 Web 端注册一个右侧栏标签「专家」，每 3 秒读一次本机团队状态，把**每位专家正在干什么**摊开：

- 绿点 = 在跑（团队记录为 `working`，或手上压着 `claimed` / `in_progress` 的活）；灰点 = 空闲；红点 = 已移除。找不到活的专家不会被画成「忙」。
- 每人一行：名字、角色、当前任务（任务号 + 标题 + 状态 + 多久没动）、收件箱最后一条消息。
- 团队头：在跑人数 / 总人数、待办数、完成数、失败数；`halted` 的团队直接标「已暂停」。

数据来自宿主团队插件写在 `<workspace>/.agent-teams/` 的状态，插件只读不驱动：

```bash
curl -s http://127.0.0.1:<port>/ext/commander/state | jq .totals
# { "workspaces": 1, "teams": 1, "members": 3, "working": 2 }
```

`monitor: false` 只关闭服务端的 `/ext/commander/state` 路由；Web 客户端仍会注册「专家」标签，但拿不到数据。面板只显示宿主的团队记录：**它不会伪造进度**——专家真的不动，你看到的就是越来越旧的时间戳。

## 专家名册

| 领域         | 专家                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------- |
| 产品         | `prd-expert`                                                                                      |
| 设计         | `ux-expert`、`ux-auditor`                                                                         |
| 工程         | `fullstack-arch`、`frontend-developer`、`devops-sre`                                              |
| 质量与排障   | `qa-engineer`、`bug-diagnosis-expert`、`code-review-expert`、`critical-code-reviewer`             |
| 安全         | `sec-auditor`                                                                                     |
| 数据         | `data-analyst`                                                                                    |
| 运营         | `ops-expert`                                                                                      |
| 调研         | `research-expert`                                                                                 |
| 文档         | `skill-creator`                                                                                   |
| 本地化       | `i18n-ja-reviewer`、`i18n-ko-reviewer`、`i18n-es-reviewer`、`i18n-pt-br-reviewer`                 |

每位专家的七节要求都在 `lib/experts.js`（单一来源），并同步进技能附录（`pnpm run roster`）。
想看某位的完整要求：`node scripts/commander-cli.mjs brief sec-auditor`。

## 配置

插件配置写在 profile 的 `cordis.patch.yml` 里：

| 键                | 默认                   | 说明                                                          |
| ----------------- | ---------------------- | ------------------------------------------------------------- |
| `skillName`       | `commander`            | 注册的技能名                                                  |
| `registerSkill`   | `true`                 | 是否注册技能正文                                              |
| `promptSection`   | `true`                 | 是否注入常驻纪律段                                            |
| `promptOrder`     | `118`                  | 纪律段顺序（0 之后、宿主 PLAN_POLICY 500 之前）              |
| `tools`           | `true`                 | 是否注册五个工具                                              |
| `plansDir`        | `.agent/plans`         | 记分牌与台账目录（工作区相对路径）                            |
| `ledgerFile`      | `commander-ledger.md`  | 台账文件名（不能带目录）                                      |
| `maxConcurrency`  | `8`                    | 纪律段与闸门共用的并发上限                                    |
| `skillDescription` | 内置                   | 技能的市场描述                                                |
| `monitor`         | `true`                 | 是否注册 `/ext/commander/state` 路由（Web 客户端的「专家」标签始终注册） |

`plansDir` / `ledgerFile` 会过白名单校验：绝对路径、`~`、`..` 一律拒绝并回退默认值（同时打一条 warn）。
所有写入都走宿主 `ctx.fs`，**只读会话写不进去**——这是有意的边界，工具不绕过会话权限。

## 它不做什么

- **不自动派活**：闸门只判断「这批活能不能派」，派发动作仍由模型执行。
- **不替专家做判断**：要求写在名册里，专业结论留给专家。
- **不保证质量**：检查结果只会指出「没有验收标准」等阻断项，是否修改任务书、是否派发仍由模型决定；它不保证「派出去一定对」。
- **不联网、不调用模型**：工具通过宿主提供的 fs / teams 能力读写与投递，写入都落在 `<plansDir>`（默认 `.agent/plans`），不绕过只读会话；侧边栏监控只读本机 `<workspace>/.agent-teams/` 的团队状态。

## 常见问题

**1. 为什么要重启 DSH？** 插件在启动时挂载（`dsh.bundle.patch`），改代码或装插件都要重启一次。

**2. 启动报 `ERR_MODULE_NOT_FOUND Cannot find package '@deepseek-ai/schemastery'`？**
`dsh plugin add` 走 pnpm 的 `link:`，不会给链接目标装依赖。先在插件目录 `pnpm install` 再装。

**3. 安装时被 `incompatible with dsh …` 拒了？** 版本闸读 `engines.dsh`。升级 DSH 后同步调下限；确认风险可加 `--accept-risk`（会记在 profile 里）。

**4. 项目里也有一个同名 `commander` 技能，谁生效？**
技能优先级是 `project > runtime > user`：项目级同名技能盖住插件注册的 runtime 技能，反过来盖住 `user` 目录。要让插件这份手册说了算，就别在项目里放同名技能。改名册请改 `lib/experts.js` 后跑 `pnpm run roster`。

**5. 专家之间怎么互相通信？** 消息投递是宿主的能力（`send_message` / `agent_teams_send_message`），本插件不接管传输，也不做身份认证。它约定的是**通信纪律 + 交接内容**：任务书里写 `peers` 才是被允许的横向联系对象（不在名册 → `D7_unknown_peer`），跨专家交接应产出一张 `commander_handoff` 单据（可 `deliver:true` 直投），未列名的经指挥官转达，对外结论只有一个来源。这些是技能里的纪律要求，工具不会拦截违规通信。

**6. 只读会话里记账会怎样？** 会被沙箱拒绝并返回错误。工具不提供绕过会话权限的写盘路径。

**7. `brief` 说「对应多位专家」怎么办？** 匹配支持 slug / 全名 / 子串，但只在唯一命中时返回结果；`expert` 这种碎片会命中 6 位，请写完整 slug。

**8. 设了 `DSH_COMMANDER_TRACE=1` 却看不到日志？** 宿主在启动阶段会过滤 `logger.info`，所以本插件把追踪直接写 stderr；确认命令带了 `2>&1 | grep dsh-commander`。

**9. 怎么加一位自己的专家？** 在 `lib/experts.js` 增一条（七节要求 + 扣分标尺 `-15/-20/-25/-40`）→ `pnpm run roster` → `pnpm test` → 重启。闸门会自动认这个新 slug。

**10. 装上旧版后宿主起不来，报 `1 required plugin did not activate`？**
`0.1.0-rc.1` 的 `dependencies` 里硬锁了 `@deepseek-ai/dsh-tools@0.2.1-rc.2`。profile 是 hoisted 安装，这份副本会比宿主的 `@deepseek-ai/dsh-base` 更「近」，于是 `tools` 服务从它加载；它自己又缺 `@deepseek-ai/cordis`（profile: `autoInstallPeers: false`），导入失败 → `tools` 不注册 → 依赖它的 8 个插件全 pending → 启动中止。修复：这两个包改走 `peerDependencies`（跟随宿主版本），`dependencies` 留空。已经装上旧版的机器，二选一恢复：

```bash
# 方案一：删掉被顶掉的那份副本（不动你的会话与配置）
rm -rf ~/.dsh/profiles/<profile>/node_modules/@deepseek-ai/dsh-tools
# 方案二：用崩溃弹窗第三个按钮「Disable third-party plugins, back up profile patch, and restart」
```

然后升级到 `v0.2.1`（`dsh plugin --profile web add @coding-today/dsh-commander@0.2.1`）并重启。`test/package.test.mjs` 会拦住任何把 `@deepseek-ai/*` 写回 `dependencies` 的改动。

## 兼容性

| 项 | 版本 |
| --- | --- |
| DeepSeek Harness | 已在 **0.3.0-rc.5** 与 **0.4.0-alpha.1** 实测（macOS + Node 24.22.3 / 24.24.0）；`engines.dsh` 要求 `>=0.3.0-rc.5 \|\| >=0.4.0-alpha.1` |
| Node.js | `^24.22.3 \|\| >=26.13.1`（CI 用 24.22.3） |
| 平台 | macOS 实测挂载；Linux / Windows 已进 CI 矩阵（跑 lint → format → roster → examples → test → pack），未做宿主真机挂载 |

> `engines.dsh` 没有上界：能过闸不等于已测试。宿主大版本升级后请重跑 `node scripts/check.mjs`，再用 `DSH_COMMANDER_TRACE=1` 做一次真机挂载确认。
>
> **宿主提供的 `@deepseek-ai/*` 包一律走 `peerDependencies`**：profile 用 hoisted 安装，写进 `dependencies` 就会装出实体副本顶掉宿主，正是 FAQ 第 10 条的启动失败。

## 仓库结构

```text
dsh-commander/
├── lib/
│   ├── index.js        # apply：技能注册 / 纪律段 / 五个工具 / 监控路由
│   ├── defaults.js     # 目录、文件名、并发上限、错误前缀的单一来源
│   ├── charter.js      # 常驻纪律段文案
│   ├── experts.js      # 19 位专家与七节要求（单一来源）
│   ├── handoff.js      # 交接单的生成与消息正文
│   ├── dispatch.js     # 派发闸门（纯函数）
│   ├── scoreboard.js   # 记分牌生成/解析 + 指挥官/专家进化卡聚合
│   ├── ledger.js       # 台账插入、归档
│   ├── monitor.js      # 只读聚合团队状态，供侧边栏轮询
│   ├── client.js       # Web 侧边栏「专家」面板
│   └── workspace.js    # 路径白名单 + 走宿主 fs 的读写（含 plans 目录列举）
├── assets/commander.md # 技能正文（末尾名册附录是生成物）
├── scripts/            # 名册生成、示例重生成、CLI、截图渲染、一条命令检查
├── test/               # 115 个用例（node --test，含真机 fs 契约）
├── examples/           # 可运行的批次与真实闸门输出
├── docs/assets/        # README 主视觉与工作流图（SVG）
├── docs/screenshots/   # README 截图与其真实输出源文本
├── .github/            # CI、issue / PR 模板、Release 工作流
└── cordis.patch.yml    # profile 挂载入口
```

## 开发

```bash
pnpm install
pnpm run check      # lint → format → roster → examples → test（CI 还会额外跑 npm pack --dry-run）
pnpm run roster     # 改完 lib/experts.js 后重生成技能里的名册附录
pnpm run screenshots # 改完 docs/screenshots/src/*.txt 后重渲染截图
```

`pnpm test` 里除桩测试外还有 `test/live-fs.test.mjs`：它直接从本机 DSH 安装里加载**真实的 `@deepseek-ai/dsh-fs-local`**，验证 `lstat` 对不存在的路径返回 `undefined`、`listDir` 对不存在的目录抛 `FS_NOT_FOUND`、目录项 `type` 是否 `file`——`evolve` 的正确性就压在这三条契约上。找不到 DSH 安装（或设了别的 `DSH_HOME`）时该文件**跳过而不是失败**。

## 参与贡献

欢迎 issue 和 PR。动手前先读 [CONTRIBUTING.md](./CONTRIBUTING.md) 与 [AGENTS.md](./AGENTS.md) 里的不变量：写盘只能走 `lib/workspace.js`，工具名 / 参数名 / 阻断码是公开契约，常驻纪律段要短，名册改动必须跑 `pnpm run roster`。安全报告方式见 [SECURITY.md](./SECURITY.md)。

## 许可证

[MITNC-1.0（MIT + NO CLAUDE）](./LICENSE) © 2026 二锅头不上头
