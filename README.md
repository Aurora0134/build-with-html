<sub>🌐 <b>中文</b> · <a href="#english">English</a></sub>

<div align="center">

# build-with-html · 任务视窗

> *「对话滚上去就找不到了。task-window.html 不会。」*
> *"Chat scrolls away. The task window doesn't."*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![单文件-零依赖](https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6-%E9%9B%B6%E4%BE%9D%E8%B5%96-blueviolet)](#安全与数据流)
[![断网可用](https://img.shields.io/badge/%E6%96%AD%E7%BD%91%E5%8F%AF%E7%94%A8-file%3A%2F%2F-green)](#安全与数据流)
[![跨 Agent](https://img.shields.io/badge/Agent-Agnostic-yellow)](#装上就能用)

<br>

**在你的 agent 里点一句名，长任务的进展就落在一块随时能看的 HTML 页面上。**

<br>

`task-window.html` 的侧栏回答三个问题：**最初要做什么 / 现在在哪 / 接下来是什么**。主栏顶部是交接备忘——当前执行方案的本体与踩坑禁区，平时折叠不打扰；台账把发生过什么、信息从哪来、为什么这么决定，全部留在磁盘上。

它有两类读者，而且**不是让一类读者凑合看另一类的东西**：侧栏给人，回到屏幕前扫一眼就接得上；交接备忘与台账给 agent——前者是跨会话接手时先读的活状态板，后者是回溯档案，都靠注释锚点做增量编辑。

一个 1048 行的 HTML 模板 + 196 行的契约文档。**不加载任何外部资源**，断网双击就能开。

<br>

**效果示例：[examples/task-window.html](examples/task-window.html)** —— 一份填好的演示视窗，克隆下来直接用浏览器打开。

<br>

```
帮我安装这个 skill：<本仓库的地址>
```

[看效果](#效果示例) · [装上就能用](#装上就能用) · [能做什么](#能做什么) · [为什么是 HTML](#为什么是-html) · [核心机制](#核心机制) · [局限](#局限) · [为什么值得 Star](#为什么值得-star)

</div>

---

## 效果示例

一个正在干活的任务视窗，版面长这样：

```
┌──────────────────────────────┬────────────────────────────────────────┐
│ 任务视窗 · BUILD WITH HTML   │ ▸ 交接备忘 · 方案本体与踩坑禁区        │
│ 给 syncup CLI 增加配置导出   │   平时折叠 · 跨会话接手先读它          │
│      阶段 3/5 · 实现         │                                        │
│ ▓▓▓▓▓▓▓▓░░░░░░  67%          │ 台账 · 正在发生与发生过什么（新在上）  │
├──────────────────────────────┤                                        │
│ 北极星 · 最初要做什么        │  ▼ 实现导出模块     2 事件 · 正在做…   │
│ "给 syncup 加一个把当前配置  │      14:32 实现  导出模块 v1 完成…     │
│  导出成文件的功能，我要能在  │      14:05 决策  导出格式定为 YAML…    │
│  换机器时直接带走。"         │  ▸ CLI 兼容性支线  2 事件 · 完成 · 支线│
│ — 任务目标，08-19 10:47      │  ▸ 导出方案设计    1 事件 · 完成       │
│ ▸ 完成标准 4/6               │  ▸ 配置存储调研    2 事件 · 完成       │
│ ▸ 背景与约束                 │  ▸ 启动与规划      1 事件 · 完成       │
│ 路线 · 从哪走到哪            │                                        │
│  ● 启动与规划       10:47    │  每条事件默认只露一行摘要（e-sum），    │
│  ● 配置存储调研     10:58    │  路径 / 命令 / 数字沉在展开层里         │
│  ● 导出方案设计     11:35    │                                        │
│    └ CLI 兼容性支线   [支线] │  ▸ 信源索引 (6)    ▸ 决策记录 (3)      │
│  ◉ 实现导出模块     14:05    │                                        │
│  ○ round-trip 集成测试       │  侧栏另有：待确认 1 · 下一步 3 步       │
└──────────────────────────────┴────────────────────────────────────────┘
```

文件：**[examples/task-window.html](examples/task-window.html)**（43 KB · 单文件 · 亮暗双主题 · 零外部资源加载）。页面顶部标了「演示数据」——里面的任务、命令与文件路径都是虚构的 syncup CLI，只用于展示版面与信息分层。

打开后值得注意的三件事：

1. **进度条 67%、"4/6"、"2 事件"、"信源索引 (6)"、路线树、相对时间——全是页面脚本现算的。** 页面里没有一个需要人工维护的计数，所以它没有可能跟事实脱节。
2. **"CLI 兼容性支线"是一条支线房间**，挂在分岔点下面。用户中途追加的 YAML 需求，原话存在那条支线的事件里，而北极星那句目标一字未改——这就是「执行级反馈不进北极星」长什么样。
3. 右上角 ☾ 切暗色，刷新后还记得；切回这个标签页时它自己刷新一次，"3 天前更新"这类相对时间会重算。

---

## 装上就能用

### 方式一：让 agent 自己装（推荐）

打开你正在用的 agent，把仓库地址丢给它：

```
帮我安装这个 skill：<本仓库的地址>
```

或者用跨 runtime 的 CLI 安装器（[vercel-labs/skills](https://github.com/vercel-labs/skills)）：

```bash
npx skills add <owner>/build-with-html
```

`<owner>` 是本仓库所属的 GitHub 账号，就在你正在看的地址栏里。

### 方式二：克隆到 skills 目录

```bash
git clone <本仓库的地址> <你的 agent 的 skills 目录>/build-with-html
```

<details>
<summary>常见 runtime 的 skills 目录</summary>

| Runtime | 安装路径 |
|---|---|
| Claude Code | `~/.claude/skills/build-with-html/` |
| Codex CLI | `~/.codex/skills/build-with-html/` |
| Cursor | `~/.cursor/skills/build-with-html/` |
| Qoder | `~/.qoder/skills/build-with-html/` |
| 其他 | 该 runtime 约定的 `skills/` 子目录 |

</details>

### 方式三：当提示词用

即使你的 agent 不支持 skills 自动加载，也可以把 `SKILL.md` 全文粘进对话——它本质就是一份 markdown + YAML frontmatter，不依赖任何 runtime 专有 API。判断标准很简单：agent 能读文件、能改文件，这套机制就能跑。

---

### 然后用一句话唤起

它**完全 opt-in**，你不点名，它绝不出现：

```
> 开个任务视窗，我要重构配置存储
> 用 build-with-html 记一下这个任务的进展
> 帮我建个进度页，我要能随时回来看走到哪了
> 更新一下任务视窗，第一阶段完了
```

八个触发词：`build-with-html` · `任务视窗` · `任务窗口` · `进度页` · `进展页` · `开个视窗` · `用html记录任务` · `html进展页`。

装完自检一眼：`<工作区根目录>/task-window.html` 里应该只有当前任务的内容，13 个 `@section:` 锚点齐全，模板顶部那份创建清单注释应该已经被删掉。**残留示例内容 = 页面在替你撒谎**，这是 `SKILL.md` 的第一条红线。

---

## 能做什么

| 场景 | 交付 | 更新成本 |
|---|---|---|
| 长任务开场 | 固定路径的 `task-window.html`，侧栏四块 + 启动事件先立起来 | `cp` 模板 + 7 步机械替换 |
| 阶段收口 | 旧房间关闭、新房间置顶，路线树自动重画 | 锚点处一次 Edit |
| 需求中途变更 | 从分岔点引出一条**支线房间**，原话存在那儿，北极星不被改写 | 1 个 `data-parent` |
| 你回到屏幕前 | 只读侧栏四块：目标 / 路线 / 要不要你介入 / 下一步 | 不用滚聊天记录 |
| 新会话接手 | 按固定路径读一个文件恢复全部状态：北极星 → 下一步 → 交接备忘 | 读文件，而不是重新解释上下文 |
| 任务结束 | 徽章转「已完成」、进度 100%、收尾事件写明交付在哪 | 终版仪式，之后不再更新 |
| 事后复盘 | 信源索引 + 决策记录：谁在什么时候依据什么定的方向 | 页面即档案，可 diff 可提交 |

任务视窗不只是"给人看的进度条"。它同时是 agent 的**跨会话状态载体**：路径恒定、锚点确定、结构可预测，所以接手的下一个会话不需要你复述一遍前情。

---

## 为什么是 HTML

不是 Markdown，也不是 agent 的 todo 列表。同一件事用别的方式做，会在第四天开始崩：

| | Markdown 台账 | agent 的 todo 列表 | 网页 dashboard | **任务视窗** |
|---|---|---|---|---|
| 人类扫读 | 细节墙，目标和日志混排 | 只有待办，没有「为什么」 | 得先看懂一整套 UI | 侧栏四块 + 折叠细节 |
| agent 增量改 | 靠字符串猜位置，改一次坏一次 | runtime 私有工具 | 要 API | 13 个 `@section:` 注释锚点 |
| 数字一致性 | 手写计数必漂移 | — | 后端算 | 页面脚本派生，**禁止手写** |
| 需求分岔 | 时间线写成一坨 | 不支持 | 自建 | `data-parent` 自动挂支线 |
| 依赖 | 无 | 绑 runtime | server + 网络 + 账号 | 无。单文件 `file://` |
| 跨会话找回 | 会 | 会话结束即散 | 会 | 会，路径恒为 `task-window.html` |
| 打扰你 | — | 经常自己冒出来 | — | **不点名不创建、不点名不读取** |
| 谁能审 | 你 | 只有 agent | 你 | 你，而且浏览器就是渲染器 |

最后一行是重点：**能被人类直接读懂的状态，才是可审计的状态。** 状态只存在 agent 的内部工具里，就等于没存在过。

---

## 核心机制

### 1 · 两道独立门槛，都是 opt-in

创建和读取分别授权，判据一句话：**用户 prompt 没引用任务视窗，视窗对你就不存在。**

任务很长、多阶段、多文件、多信源，甚至 agent 自己觉得「记一下更好」——都不构成授权。`SKILL.md` 196 行里有一整节在管这道门槛，因为它要对抗的是 agent 最自然的冲动：自作主张。而一个会自己冒出来的机制，最后一定被关掉。

### 2 · 更新是锚点处的 Edit，不是重写

```
Edit task-window.html
  old_string:  <!-- @section:current-events -->
  new_string:  <!-- @section:current-events -->
               <li class="event">…（e-sum + e-detail 完整事件）…</li>
```

结构契约是 **8 个区块 / 13 个 `@section:` 锚点**，创建时就必须齐全。缺锚点的文件无法增量更新——这正是「绝不允许重写整个文件」那条纪律的技术前提。

### 3 · 凡是能派生的数字，一律不手写

9 处脚本机制：主题切换（`localStorage` 记忆）· 相对时间 · 聚焦自动刷新 · 完成标准/待确认/信源/决策四类计数 · 已完成标准自动折叠 · 进度条按勾选比例 · 房间事件计数附加 · 路线树从房间生成 · 最新事件高亮渐隐。

手写过的都知道会漂。这几类数字不需要维护，也就没有可能不一致。

### 4 · 信息分层铁律

每条事件两层：`e-sum` 一行人类摘要（**≤40 字**，说清发生了什么，不堆行话）；`e-detail` 面向 agent 的完整细节（路径 / 数字 / 技术链路），默认收起。

自查判据：把 e-sum 单独念给一个不懂技术的人听，他能懂发生了什么才算合格。违反这条等于退回一堵细节墙。

### 5 · 北极星是导航星座，不是留言簿

用户每说一句话都往目标上挂，最初的目标就会被淹没，跑偏反而更没人察觉。所以消息到达先分类：

- **方向级转向**（新增/砍掉交付物、改优先级）→ 北极星追加原话 + 完成标准加条 + 按需开支线房间
- **执行级反馈**（bug、观感、指标纠偏）→ 只开支线房间，原话以引用格式存进该房间首事件，**北极星不动**

判别问句：这条消息改变的是「任务要交付什么」，还是「已有交付物的表现」？

### 6 · 房间制：任务的一段工作 = 一个房间

`<details class="room">` 带 `data-state`（current / done）、`data-name`、`data-time`。新房间在上，当前房间展开，历史房间折叠。用户追加或更换需求时，从分岔点房间引出**支线房间**（`data-parent` 指向分岔点），路线树自动把它挂成一支。于是进度是一棵树，而不是一条越来越长的线。

### 7 · 审美是自由 + 底线，不是一种风格

`references/aesthetics.md` 给的是「精炼 vs 毛坯房」的判据：4 种审美基因（数据密集 / 暖色文档 / 终端实用 / 编辑部杂志）、正文对比度 ≥ 4.5:1、8px 间距刻度、动效 ≤ 200ms 且尊重 `prefers-reduced-motion`。配色、字体感、密度、列宽、区块命名全部自由。

不可动的只有结构契约。**连续几个任务视窗若同款审美，等于范式又锁死了**——审美多样性是要求，不是可选。

### 8 · 长任务防遗忘三锚

Todo 常驻项 · 每轮汇报以「任务视窗已更新：<一句话>」收尾 · 被授权时续作先读窗。第二条最狠：写不出那行，说明本轮该更新的没更新。

---

## 安全与数据流

- **零网络**：模板与示例页面中 `<link>` / `<script src>` / `@import` / `@font-face` 命中 0，字体走 `system-ui` 栈。断网可用。
- **无遥测**：没有分析脚本，也没有任何上报；页面不会向第三方发起请求。
- **唯一持久化写**：`localStorage` 里一个主题键 `tw-theme`；`file://` 下浏览器可能拒绝，代码静默降级不报错。
- **数据就是仓库里的一个文本文件**：可 grep、可 diff、可跟代码一起提交，也可以直接删。
- 页面上出现的链接（比如示例里的信源条目）只有你亲自点开才走网络。

本 README 的数字都可以自己复算：

```bash
wc -l SKILL.md assets/template.html references/aesthetics.md
grep -o "@section:[a-z-]*" assets/template.html | sort -u | wc -l
grep -c "^  // ----------" assets/template.html
grep -cE "<link|<script src|@import|@font-face" assets/template.html examples/task-window.html
```

诚实说清真正的风险面不在网络，在**可信度**：这个页面会把 agent 写下的东西以「已发生的事实」的形态展示给你。所以红线要求「只记事实」，并要求每条达成的证据（测试输出、文件路径）写进事件细节。但红线只能降低概率，不能替你证伪——**关键结论请回源核验文件与命令输出。**

---

## 局限

- **只记不验**：它记录 agent 声称发生了什么，不校验是否真的发生。
- **一个工作区同一时刻一个视窗**：并行多任务靠归档文件切换（`task-window-archive-MMDD.html`），它不是多任务看板。
- **没有自动抓取**：内容全靠 agent 按节点手写，更新纪律是最大的软肋；三锚只是缓解，不是保证。
- **不做移动适配**：为桌面浏览器常驻设计，它假定你会一直挂着这个标签页。
- **中文优先**：八个触发词与页面文案是中文；英文 runtime 里建议直接点名 `build-with-html`。
- **终版之后不再更新**：它是任务的过程档案，不是长期运行的监控面板。

这是一个 80 分的机制，不是 100 分的产品。对被长任务失忆折磨过的人，一个文件解决这一件事，比一个平台解决所有事好用。

---

## 仓库结构

```
build-with-html/
├── SKILL.md                      # 196 行 / 21.0 KB — 给 agent 读的完整契约
├── README.md                     # 本文件
├── assets/
│   └── template.html             # 1048 行 / 43.7 KB — 结构契约 + 一套参考审美 + 7 步创建清单
├── references/
│   └── aesthetics.md             # 82 行 / 5.8 KB — 审美质量底线（4 种基因 + 禁止事项 + 借鉴来源）
├── examples/
│   └── task-window.html          # 43 KB — 填好的演示视窗（任务与路径均为虚构）
└── LICENSE                       # MIT
```

`SKILL.md` 三段式：**何时搭载**（opt-in 两道门槛）· **怎么记**（结构契约 + 更新协议 + 防遗忘三锚）· **记成什么样**（质量红线 + 审美底线 + v1 → v2 → v2.2 迁移路径）。

---

## 起源

长任务最常见的失败不是做错，是**跑偏没人察觉**：agent 的汇报一段段往后滚，最初那句需求三屏之后就找不回来了。

先试 Markdown 台账，死于细节墙——人类读不动，agent 一次 Edit 改坏一片。再试 todo 列表，死于两件事：只有待办没有「为什么」，而且会话一结束就散。

回到需求本身，要的是一个**同时能被人类直接读懂、又能被 agent 廉价增量维护**的状态载体。单文件 HTML 恰好两条都满足：浏览器负责渲染，注释锚点负责定位，脚本负责派生数字。

结构因此迭代了四版，迁移路径都留在 `SKILL.md` 里：v1 线性时间线 → v2 侧栏（给人）与台账（给 agent）分层 → v2.1 把一切可派生的数字交给脚本 → v2.2 给执行方案本体与踩坑禁区一个家（交接备忘）。路径留着而不是删掉，是因为这套纪律一旦不写下来，下次就会被遗忘——这个 skill 要对抗的失忆，首先是对它自己的。

opt-in 那道门槛是同一逻辑的产物：中途弹出的进度面板不是帮助，是打扰。

---

## 为什么值得 Star

如果你被下面任何一条咬过，这个仓库就是给你的：

- 长任务跑到第 30 轮，你已经不记得最初要什么
- agent 的汇报很好看，但你无法在几十秒内判断它有没有跑偏
- 换会话、换 agent 接手，得重新解释一遍上下文它才接着干
- 你写过 Markdown 台账，它死于细节墙和手写计数漂移
- 你不信任一个会自作主张给你建面板的机制

三件事让它跟同类尝试不一样：**两类读者共用一份文件但各读各的层** · **数字全是派生的所以不会漂** · **严格 opt-in，不点名绝不出现**。

演示视窗就在 `examples/` 里，双击即开——不需要装东西、不需要注册、不需要 key。

Star 一下，别人踩到「长任务失忆」时有机会早点遇见它。

---

## License

MIT — 随便用，随便改，随便造。个人和商用都免费，无需事先授权，无需打招呼。

## 反馈与贡献

`SKILL.md` 是这套机制的契约本体，改动请连结构契约一起改；纯排版层面的调整自由度很大，底线见 `references/aesthetics.md`。想加触发词、换审美、改更新协议，开个 issue 说清场景即可。

<div align="center">

**聊天记录记得住你说过什么。**<br>
**任务视窗记得住你要去哪。**<br><br>
*对话滚上去就找不到了。task-window.html 不会。*

<br>

[MIT License](LICENSE)

</div>

---

## English

> *Chat scrolls away. The task window doesn't.*

**build-with-html** is an agent skill that externalizes a long task's state into one persistent HTML file — `task-window.html` at your workspace root.

The design bet: **one file, two readers, and neither one compromises.** The sidebar is for humans who step away and come back — north star, route tree, open questions, next step. The ledger below is for agents and retrospection — topped by a collapsible handoff block that holds the active plan in full plus pitfalls and dead ends (the first thing a new session reads), then the room-based event log, source index, and decision record. Each event carries a ≤40-character human summary, with technical detail collapsed underneath.

Why it holds up over days where Markdown logs and todo lists don't:

- **13 `@section:` anchors** make every update an incremental Edit instead of a rewrite
- **9 scripted mechanisms** — progress bar, event counts, route tree and relative time are derived, so nothing drifts
- **Strictly opt-in** — it never creates or reads the window unless you name it; creation and reads are two separate gates
- **North-star purity** — direction changes append to the goal; execution feedback goes into a branch room, so the original objective never gets buried
- **One file, zero dependencies** — no CDN, no web fonts, no JS libraries, no telemetry; opens offline from `file://`

Install by handing your agent this repo's URL, or `npx skills add <owner>/build-with-html`. Then say *"open a task window for this"*.

`examples/task-window.html` is a filled-in demo window (fictional task, real markup) — clone it and double-click to see the layout, the information hierarchy and the derived counters. `SKILL.md` holds the full contract; `references/aesthetics.md` holds the quality floor that keeps generated pages from looking like a bare room.

MIT.
