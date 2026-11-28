# mattpocock-skills

## 1.3.2

<a id="patch-changes"></a>

### 补丁变更

- [#1194](https://github.com/mattpocock/skills/pull/1194) [`b645f47`](https://github.com/mattpocock/skills/commit/b645f47de3e17ed3bf60586c9bebb8092e0f79fd) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 现在在说明一项技能做什么或建议跳过某步骤之前，先阅读该技能的 `SKILL.md`，不再信任自己的一行摘要（[#614](https://github.com/mattpocock/skills/issues/614)）。

- [#1304](https://github.com/mattpocock/skills/pull/1304) [`5beb35b`](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) 感谢 [@mattpocock](https://github.com/mattpocock)! - `chief-of-staff` 现在把记忆存放在 LLM wiki 中（一个 `index.md` 加每个主题一页，通过收录、查询和清理维护），并作为历史记录书写：每条断言都带日期，每条关于代码的断言都引用它当时成立所在的提交。

- [#1208](https://github.com/mattpocock/skills/pull/1208) [`3da8c01`](https://github.com/mattpocock/skills/commit/3da8c01116264675eeefbd6e9d59c734de9095cc) 感谢 [@mattpocock](https://github.com/mattpocock)! - `code-review` 现在在仓库中搜索标准文件，并总是把 `CODING_STANDARDS.md` / `CONTRIBUTING.md` 交给 Standards 子 agent（[#1065](https://github.com/mattpocock/skills/issues/1065)），在前台运行两个子 agent 并使用它们返回的报告（[#1073](https://github.com/mattpocock/skills/issues/1073)），通过提供的跟踪器文档而非硬编码路径解析 issue 跟踪器（[#937](https://github.com/mattpocock/skills/issues/937)）。

- [#1209](https://github.com/mattpocock/skills/pull/1209) [`f3fc563`](https://github.com/mattpocock/skills/commit/f3fc5632f401156837ee3872f14fe33ccf1024ea) 感谢 [@mattpocock](https://github.com/mattpocock)! - `diagnosing-bugs` 第 5 阶段现在让 agent 在相信 Red 结果之前，把强制变异与原始副本做 `diff`，让悄悄什么都没改的编辑无法冒充失败的测试（[#955](https://github.com/mattpocock/skills/issues/955)）。

- [#1187](https://github.com/mattpocock/skills/pull/1187) [`e0efb6e`](https://github.com/mattpocock/skills/commit/e0efb6e7435ebb420d8a25d6816ed1ebaa2d23d2) 感谢 [@mattpocock](https://github.com/mattpocock)! - 修复 GitHub 跟踪器模板的外部 PR 列表，它此前在 `authorAssociation` 上失败（[#468](https://github.com/mattpocock/skills/issues/468)，感谢 @lofi-coding）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。

- [#1169](https://github.com/mattpocock/skills/pull/1169) [`59db609`](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 写入的 GitHub issue 跟踪器模板现在告诉 agent 只向用户自己的仓库提交 issue，绝不向 `mattpocock/skills` 提交，并在第一次 `gh issue create` 之前检查目标仓库。在本仓库的克隆或 fork 中工作的 agent 曾把它们的规格说明和工单提交到这里（[#541](https://github.com/mattpocock/skills/issues/541) 到 [#550](https://github.com/mattpocock/skills/issues/550)）。

- [#1193](https://github.com/mattpocock/skills/pull/1193) [`95249b0`](https://github.com/mattpocock/skills/commit/95249b0b49782349740fd9b8c6ce32b4e59e497a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `grilling` 现在措辞每个问题，让回答 "yes" 接受推荐答案，同意绝不意味着回答 "no"（[#706](https://github.com/mattpocock/skills/issues/706)）。

- [#1184](https://github.com/mattpocock/skills/pull/1184) [`4f4e943`](https://github.com/mattpocock/skills/commit/4f4e9433bbb7c4957ef33b1ea26686fb7c2a4cf4) 感谢 [@mattpocock](https://github.com/mattpocock)! - `handoff` 现在指明操作系统临时目录的位置（`$TMPDIR`，否则 `/tmp`；Windows 上是 `%TEMP%`），让 agent 不再猜测（[#272](https://github.com/mattpocock/skills/issues/272)）。

- [#1189](https://github.com/mattpocock/skills/pull/1189) [`e48341a`](https://github.com/mattpocock/skills/commit/e48341a3d412cfeba4b9a79d3fd0331fc376ba82) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 现在通过 Skill 工具调用 `tdd` 和 `code-review`，而不是裸 `/skill` 文字，与 [#878](https://github.com/mattpocock/skills/issues/878) 一致。

- [#1196](https://github.com/mattpocock/skills/pull/1196) [`6d6a5b9`](https://github.com/mattpocock/skills/commit/6d6a5b9072f47ee7ba1d972d8ce0ee98b7ed4394) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 现在从 issue 跟踪器获取传入的工单引用，并在开始前说明其标题，引用含糊时先询问（[#700](https://github.com/mattpocock/skills/issues/700)）。

- [#1228](https://github.com/mattpocock/skills/pull/1228) [`ed0de59`](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在会先接好 git remote，再写入 GitHub/GitLab 跟踪器，避免跟踪器无人能达（[#1201](https://github.com/mattpocock/skills/issues/1201)），并提议用 `git mv` 把旧有的 `CONTEXT.md` / `CONTEXT-MAP.md` 改为对应的 `GLOSSARY` 名称（[#1176](https://github.com/mattpocock/skills/issues/1176)）。GitHub 模板在关闭前先评论（[#873](https://github.com/mattpocock/skills/issues/873)），读取 PR 正文及其评论（[#1138](https://github.com/mattpocock/skills/issues/1138)），把**阻塞**移入约定并带上原生 `gh` 标志（[#855](https://github.com/mattpocock/skills/issues/855)），指明统计开放阻塞项的命令（[#1118](https://github.com/mattpocock/skills/issues/1118)）。GitLab 模板用 `-O json` 列出 MR，并指明前沿查询的命令（[#1143](https://github.com/mattpocock/skills/issues/1143)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1197](https://github.com/mattpocock/skills/pull/1197) [`5b7cade`](https://github.com/mattpocock/skills/commit/5b7cade4d68947f34dae71326a0ce89f09e22c9c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在在 GitHub/GitLab 上创建缺少的分流标签（[#616](https://github.com/mattpocock/skills/issues/616)），修复 GitLab 模板的 `glab` 命令（[#635](https://github.com/mattpocock/skills/issues/635)），用 `--json` 读取 GitHub issue 让标签和正文完整传入（[#733](https://github.com/mattpocock/skills/issues/733)），并指明 `triage-labels.md` 中的“Label in our tracker”列（[#801](https://github.com/mattpocock/skills/issues/801)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1341](https://github.com/mattpocock/skills/pull/1341) [`7739eae`](https://github.com/mattpocock/skills/commit/7739eaed7f8f3915437a8def198a6d0d7206dbc7) 感谢 [@mattpocock](https://github.com/mattpocock)! - 派发子 agent 的技能（`implement-spec`、`code-review`、`codebase-design`、`improve-codebase-architecture`、`wayfinder`、`research`、`grilling`、`chief-of-staff`）现在要求以全新的上下文窗口启动每个子 agent，而不是 fork 当前对话；有些 harness（Codex）默认 fork，这会丢掉子 agent 赖以存在的干净上下文。

- [#1192](https://github.com/mattpocock/skills/pull/1192) [`3f59913`](https://github.com/mattpocock/skills/commit/3f599139104dfceabc7754eeb91319802f85e042) 感谢 [@mattpocock](https://github.com/mattpocock)! - `tdd` 现在为每个建议的 seam 附上一行说明，解释能发现什么、会遗漏什么，让 seam 的选择不再靠猜测（[#607](https://github.com/mattpocock/skills/issues/607)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 的测验现在变化正确答案所在的位置（[#611](https://github.com/mattpocock/skills/issues/611)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 将教学工作空间写入调用时的目录，而非技能目录（[#377](https://github.com/mattpocock/skills/issues/377)）。

- [#1188](https://github.com/mattpocock/skills/pull/1188) [`cffab50`](https://github.com/mattpocock/skills/commit/cffab50350e3d96688f63f890f4d7ca0e6007cfe) 感谢 [@mattpocock](https://github.com/mattpocock)! - `to-tickets` 现在把每张工单设为其来源 issue 的子 issue（GitHub 跟踪器模板已给出命令），阻塞项是原生边时省略 `## Blocked by`。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。感谢 @richardwhatever（[#554](https://github.com/mattpocock/skills/issues/554)）和 @adamslowe（[#262](https://github.com/mattpocock/skills/issues/262)）。

- [#1181](https://github.com/mattpocock/skills/pull/1181) [`8295b8e`](https://github.com/mattpocock/skills/commit/8295b8e10d4cdb6cce772a56dda7b7c37075074d) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wayfinder` 不再给地图或工单打 `ready-for-agent` 标签（[#518](https://github.com/mattpocock/skills/issues/518)），只用真实 issue id 写交叉引用（[#507](https://github.com/mattpocock/skills/issues/507)），不从研究分支创建 PR（[#576](https://github.com/mattpocock/skills/issues/576)），并按工单标签指名的类型解决每张工单（[#625](https://github.com/mattpocock/skills/issues/625)）。感谢 @jcwayne、@baob、@rynz 和 @sponge-b0b。

- [#1237](https://github.com/mattpocock/skills/pull/1237) [`49dd158`](https://github.com/mattpocock/skills/commit/49dd158d1076134a641b33efb035946536778336) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`_existing` 解码双引号包裹的 `.env` 值，回车保留当前值不再存入引号（[#1220](https://github.com/mattpocock/skills/issues/1220)）；各阶段在 `run_wizard` 内运行，运行中途编辑脚本不会杀掉它（[#1142](https://github.com/mattpocock/skills/issues/1142)）；`tput clear` 失败时 `_clear` 回退到 ANSI（[#1081](https://github.com/mattpocock/skills/issues/1081)）；`write_env` 同时设置 shell 变量（[#1041](https://github.com/mattpocock/skills/issues/1041)）；移除未使用的 `RED`（[#1003](https://github.com/mattpocock/skills/issues/1003)）。

- [#1198](https://github.com/mattpocock/skills/pull/1198) [`868c4cf`](https://github.com/mattpocock/skills/commit/868c4cf20cb7e08bc805c388ff1f305dbedd261a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`ask` 使用 Readline，方向键可以移动光标（[#741](https://github.com/mattpocock/skills/issues/741)）；`write_env` 用单引号包裹值，让空格、`#`、`$` 和引号在 `source` 与 dotenv 中存活（[#770](https://github.com/mattpocock/skills/issues/770)）；没有浏览器打开器时 `open_url` 打印自行打开的警告（[#774](https://github.com/mattpocock/skills/issues/774)）；`write_env` 穿透符号链接的 `.env` 写入并保留既有文件的模式（[#811](https://github.com/mattpocock/skills/issues/811)）；`ask` 和 `ask_secret` 在 EOF 时失败而不是循环（[#852](https://github.com/mattpocock/skills/issues/852)）。

## 1.3.1

<a id="patch-changes-1"></a>

### 补丁变更

- [#1121](https://github.com/mattpocock/skills/pull/1121) [`c5b9869`](https://github.com/mattpocock/skills/commit/c5b98691982c4f0d3a5e40ab09566b3b84721e00) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 不再说 `diagnosing-bugs` 会从事后分析移交给 `improve-codebase-architecture`，因为该步骤已移除。现在修复完成后会建议你运行 `/retro`，思考什么能预防该 bug；发现缺失 seam 时，则指向 `/improve-codebase-architecture`。`diagnosing-bugs` 文档页也删除了同一过时移交说明。感谢 @Ygilany 指出问题（[#1117](https://github.com/mattpocock/skills/issues/1117)）。

## 1.3.0

<a id="minor-changes"></a>

### 次要变更

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`implement-spec`** 晋升到 **Engineering** 分类，随 Claude Code 插件发布，新增文档页，`ask-matt` 将它作为逐工单 `implement` 的并行替代路线。

  `implement-spec`（用户调用）在一次运行中实现整份规格说明。它把工单读取为**任务图**，在就绪**前沿**上运行各自 worktree 中的实现子 agent，把所有结果落到一个**集成分支**，最后通过 `code-review` 收尾。晋升前还做了以下调整：

  - 目标现在是集成分支，而非 PR。只有跟踪器通过 PR 关闭工作，或用户要求时，才创建草稿 PR；且必须在首次合并之后创建（没有领先 main 的提交时无法创建 PR）。没有 PR 时，按跟踪器的关闭方式解决工单。
  - 像同类技能一样引用 issue 跟踪器；没有提供时，要求运行 `/setup-matt-pocock-skills`，不再默默默认使用 `gh`。
  - 每个实现者确认 worktree 基于集成分支，用 `tdd` 实现工单，并在报告完成前把集成分支最新提交合入自己的分支，使每次合并都可以 fast-forward。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`pr`** 晋升到 **Engineering** 分类，随 Claude Code 插件发布，新增文档页，`ask-matt` 将它作为撰写 PR 正文的收尾步骤。

  `pr`（模型调用）规定 PR 正文的形式：用最小但清晰的视觉表达作摘要（伪代码、调用树、文件树、Mermaid、diff），提供生效的前后对照证据，并评估合并风险（单向门或双向门，以及影响范围）。Summary 的视觉表达改编自 Dex Horthy 的 `show-me`，来源记于技能的 `CREDITS.md`。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`retro`** 晋升到 **Engineering** 分类，随 Claude Code 插件发布，新增文档页，`ask-matt` 将它放在主流程最后，接在 `code-review` 之后。

  `retro`（用户调用）回顾编码会话，建议修改 agent 环境，而非代码：导航指针、自动检查、编码标准、引导文件、工具使用效率和信息访问。它先分类每项编码标准发现：机械违规用确定性检查处理（linter 规则、pre-commit hook 或 CI 任务），`CODING_STANDARDS.md` 留给真正需要判断的情况。仓库完全没有约束措施，本身也是一项发现。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`daa01d8`](https://github.com/mattpocock/skills/commit/daa01d8aa68ad5c61b68970ec2018d0ce9567be6) 感谢 [@mattpocock](https://github.com/mattpocock)! - 移除 **`resolving-merge-conflicts`** 技能。它已不再需要，也没有替代技能：agent 无需专门技能就能处理进行中的 merge 或 rebase 冲突。它从 Claude Code 插件、README 和 `ask-matt` 路由器中移除。文档页 `https://aihero.dev/skills-resolving-merge-conflicts` 继续保留，并标记归档。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`006a52b`](https://github.com/mattpocock/skills/commit/006a52be23e0178375e083e30535fa8224471f3e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在所有读写领域文档的技能中，将 `CONTEXT.md`/`CONTEXT-MAP.md` 约定改为 `GLOSSARY.md`/`GLOSSARY-MAP.md`（`domain-modeling`、`grill-with-docs`、`improve-codebase-architecture`、`setup-matt-pocock-skills`、`triage`、`tdd`、`diagnosing-bugs`、`ask-matt`、`codebase-design`、`wait-what`、`pr`），配套文档页和本仓库根术语表也一同改名。

  如果已有此次变更前生成的 `CONTEXT.md`（或 `CONTEXT-MAP.md`），用 `git mv` 改成新名称；技能之后只查找 `GLOSSARY.md`/`GLOSSARY-MAP.md`。

<a id="patch-changes-2"></a>

### 补丁变更

- [#848](https://github.com/mattpocock/skills/pull/848) [`f02e2ed`](https://github.com/mattpocock/skills/commit/f02e2ed3624d031272f8547742d23bf6bca8b072) 感谢 [@mattpocock](https://github.com/mattpocock)! - domain-modeling：讨论代码库术语，或直接编写、编辑 GLOSSARY.md 或 ADR 时触发，替代此前较窄的“确定领域术语或通用语言”／“记录架构决策”措辞。还移除“另一技能需要维护领域模型”的附带条件，因为明确说明这一点是调用方技能的职责，而非此 description 的职责。

- [#911](https://github.com/mattpocock/skills/pull/911) [`4f28947`](https://github.com/mattpocock/skills/commit/4f289474bad013fe2be8f8769d733f59d9103d6b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 为 `to-spec`、`code-review`、`setup-matt-pocock-skills`、`writing-fragments`、`writing-shape` 和 `wait-what` 的 `description` frontmatter 加引号。[#905](https://github.com/mattpocock/skills/issues/905) 清理 em dash 时遗留的未加引号冒号加空格，导致这些块成为无效 YAML，`skills.sh` 发现技能时跳过全部六项，无法通过 `npx skills` 列出或安装。

- [#917](https://github.com/mattpocock/skills/pull/917) [`85f83d3`](https://github.com/mattpocock/skills/commit/85f83d3fde1d3a90d5c9a657f6998c79a6c37308) 感谢 [@mattpocock](https://github.com/mattpocock)! - grilling：更新轮次模板，用水平分隔线（`---`）隔开连续问题，避免连在一起。

- [#879](https://github.com/mattpocock/skills/pull/879) [`d419977`](https://github.com/mattpocock/skills/commit/d419977fe07d9e1607d3523f3579310bbb076b93) 感谢 [@mattpocock](https://github.com/mattpocock)! - grilling：从 `SKILL.md` 移除 em dash，改用冒号和分号，使指令成为普通文本。

- [#905](https://github.com/mattpocock/skills/pull/905) [`e6e9577`](https://github.com/mattpocock/skills/commit/e6e957797d8cceb5b351c0dc840369523f9fb8fb) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从仓库所有文字（docs、`SKILL.md`、ADR、`README.md`、脚本、JSON/YAML 元数据）移除 em dash，逐句用逗号、冒号、句号、括号或连词重写，而非机械替换字符。`CLAUDE.md`/`AGENTS.md` 现已规定不要重新引入。

- [#878](https://github.com/mattpocock/skills/pull/878) [`e3e547b`](https://github.com/mattpocock/skills/commit/e3e547b57d549110a0aa6ff40fd7b871c01c76c9) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在 `code-review`、`diagnosing-bugs`、`grill-with-docs`、`grill-me`、`improve-codebase-architecture`、`tdd`、`to-spec`、`to-tickets`、`triage` 和 `wayfinder` 中，将跨技能调用统一为明确的“调用 Skill 工具”指令，不再只写 `/skill` 形式的文字。

  - 在文字中提到另一技能（“运行 `/grilling` 技能”）不能可靠触发加载。这正是 `grill-with-docs` 最常被报告的问题背后的已知缺陷。直接点名工具（`Call the Skill tool with "grilling"`）旨在提高命中率。移除开头 `/` 也让指令更中立，不再假设 Claude Code 的触发语法。
  - 需要多项技能的步骤，现在明确要求多次调用（“为 `grilling` 和 `domain-modeling` 调用两次 Skill 工具”），而非一次调用携带两个名称。
  - 在 `.agents/invocation.md` 记录约定，供后续技能遵守。

- [#880](https://github.com/mattpocock/skills/pull/880) [`1dab982`](https://github.com/mattpocock/skills/commit/1dab98299c3b81f560026c01b7ebf55ed5d91373) 感谢 [@mattpocock](https://github.com/mattpocock)! - 阻止技能试图通过 Skill 工具访问用户调用技能：修复 `to-spec`、`wayfinder`、`to-tickets`、`triage`、`code-review` 和 `diagnosing-bugs` 中违反 `.agents/invocation.md`“其他技能不能调用它”不变量的引用。

  - `to-spec`、`wayfinder`、`to-tickets`、`triage` 和 `code-review` 都有前置条件（“缺少时运行 `/setup-matt-pocock-skills`”），PR [#878](https://github.com/mattpocock/skills/issues/878) 将其改成了字面的 `Call the Skill tool with "setup-matt-pocock-skills"` 指令。`setup-matt-pocock-skills` 是用户调用技能，因此这些技能，无论由用户还是模型调用，都不能调用它。五处都改为让 agent 告诉人运行它。
  - `diagnosing-bugs` 阶段 6 的事后分析也会移交到 `improve-codebase-architecture`（同样为用户调用），且处于自主、常常无人值守的修复流程，没有人能发现调用失败。由于实际上很少触发，直接移除这次移交，而非弱化措辞。阶段 6 现在仅为 “Cleanup”，机械检查清单保持不变。
  - 在 `.agents/invocation.md` 的“技能间依赖”章节增加例外说明：`Call the Skill tool with "name"` 约定只适用于指定技能由模型调用的情况。PR [#878](https://github.com/mattpocock/skills/issues/878) 引入该章节时，未协调它与八行前的用户／模型调用不变量，这个缺口是 bug 扩散到六处调用点而非一处的主要原因。

  修复 [#453](https://github.com/mattpocock/skills/issues/453)。

- [#904](https://github.com/mattpocock/skills/pull/904) [`594f0f8`](https://github.com/mattpocock/skills/commit/594f0f83188921a60d45d63d6cdac509de20df2c) 感谢 [@mattpocock](https://github.com/mattpocock)! - wait-what：当仓库通过 `GLOSSARY-MAP.md` 索引多个上下文，而非只保留根 `GLOSSARY.md` 时，沿地图找到对应的 `GLOSSARY.md`。

## 1.2.3

<a id="patch-changes-3"></a>

### 补丁变更

- [#779](https://github.com/mattpocock/skills/pull/779) [`efce423`](https://github.com/mattpocock/skills/commit/efce423018fc6468a3239621f1c1bcaacc723801) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `diagnosing-bugs` 隐去机密信息。

  - 向 `SKILL.md` 添加**隐去敏感信息（Redact）**章节。技能会让 agent 展示命令、输出和捕获的产物；本节要求每次先脱敏：写成 `<REDACTED>`，围绕环境变量构建循环，让凭据留在环境中，并只引用产物中携带有效信号的行。
  - Phase 1 完成标准原为“粘贴调用及输出”，现在改为展示脱敏内容，并要求用户提供**脱敏后**的捕获产物。
  - 在 `scripts/hitl-loop.template.sh` 中注明 `capture` 会把值打印回终端，因此它用于记录观察结果，登录仍作为 `step`。

- [#781](https://github.com/mattpocock/skills/pull/781) [`14bfbbd`](https://github.com/mattpocock/skills/commit/14bfbbd8654a8d2910299e1a004c19c1979687d8) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从 `code-review`、`codebase-design` 和 `improve-codebase-architecture` 的子 agent 派发指令中移除 Claude Code 专有工具名和 agent 类型名，使步骤在 Codex 及其他 harness 上也可执行。

- [#783](https://github.com/mattpocock/skills/pull/783) [`c0fd1e9`](https://github.com/mattpocock/skills/commit/c0fd1e973e040347d424e09934099f1bd6c2dee0) 感谢 [@mattpocock](https://github.com/mattpocock)! - wizard：移除时间估算。模板删去 `TOTAL_MINUTES` 和剩余时间显示，`stage` 只接受名称，进度按阶段计数。

## 1.2.2

<a id="patch-changes-4"></a>

### 补丁变更

- [#766](https://github.com/mattpocock/skills/pull/766) [`4aaccb5`](https://github.com/mattpocock/skills/commit/4aaccb58d40559d7e3c59a029b2290ae5ba538de) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `writing-for-agents` 再次可由 Codex 中的模型调用。

  - 从 `agents/openai.yaml` 删除 `policy.allow_implicit_invocation: false`。Codex 原先把技能过滤出模型可见列表，因此 description 无法触发它，只有明确提及 `$writing-for-agents` 才有效。
  - 更新过时的 `interface.display_name` 和 `interface.short_description`，它们仍使用旧技能名 `writing-great-skills`。
  - 在 `README.md` 和 `skills/productivity/README.md` 中，把技能从**用户调用**列表移到**模型调用**列表。

## 1.2.0

<a id="minor-changes-1"></a>

### 次要变更

- [#551](https://github.com/mattpocock/skills/pull/551) [`697d4ce`](https://github.com/mattpocock/skills/commit/697d4ce9742da558fd1ba6697c8e9775e2e302dd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在每项技能的 Claude Code frontmatter 旁添加 Codex 元数据，使整套技能无需生成副本即可用于两个 harness。

  - 在每个 `SKILL.md` 旁添加带 Codex UI 元数据（`interface.display_name`、`interface.short_description`）的 `agents/openai.yaml`。
  - 为每项用户调用技能设置 `policy.allow_implicit_invocation: false`，相当于 Codex 版 `disable-model-invocation: true`，让 Codex 排除隐式调用，同时仍支持显式 `$skill` 调用。
  - 在 `.agents/invocation.md`、`CLAUDE.md` 和正式分类 README 中记录双 harness 调用模型。
  - 添加指向 `CLAUDE.md` 的符号链接 `AGENTS.md`，让 Codex 读取相同仓库指令。

- [#593](https://github.com/mattpocock/skills/pull/593) [`0f2bdbd`](https://github.com/mattpocock/skills/commit/0f2bdbdb06220d2df3718b8f0483157c6c8a8600) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`to-questionnaire`** 从 `in-progress/` 转入 **Productivity** 分类，随插件发布。它把你无法独自回答的决策转为 Markdown 问卷，交给能回答的那个人，异步填写或开会共同完成。

  它的决定性做法是追问**发送安排**，而非主题：普通追问会话探究主题，但那恰是你在这里无法回答的内容，所以访谈只问发给谁、需要什么回复，再把每道题都对准二者之间的缺口。

  现已按正式技能接入：插件条目、顶层及 Productivity README 的**用户调用**分组、`docs/productivity/to-questionnaire.md` 文档页，以及 `ask-matt` 中的独立路线，将它定位为 `/grill-me` 的反面（挖掘别人，而非自己）。

- [#680](https://github.com/mattpocock/skills/pull/680) [`b3376f8`](https://github.com/mattpocock/skills/commit/b3376f8d39848dd08572ec2667da4739a67c8c04) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`wizard`** 从 `in-progress/` 转入 **Engineering** 分类，随插件发布，并改为模型调用。它生成交互式 bash 脚本，引导人完成手动流程：第三方设置、一次性迁移、A→B 状态转换；逐个打开 URL、说明点击什么、收集值，并写入 `.env` 文件和 GitHub Actions secrets。

  随附 `template.sh` 已解决良好交互体验所需的细节（显示剩余时间的进度、确认关卡、含 WSL 的跨平台 URL 打开、隐藏 secret 输入、幂等 `.env` 更新插入、可平稳降级的 `gh secret`/`gh variable` 写入、结束时的跳过项摘要）。`STAGES` 标记以上都是绝不手改的固定库；技能只负责确定流程范围和编写**阶段**。

  归入 Engineering 而非 Productivity：它读取 `.env*`、`docker-compose*`、框架配置和 `.github/workflows/` 中每个 `secrets.*`/`vars.*` 引用来确定范围，写入 CI secrets，并用 `bash -n` 和 `shellcheck` 验证输出。

  因为由模型调用，agent 一遇到只有人能完成的步骤就可使用，而不必把编号指令堆进聊天里，希望你照做。输入 `/wizard` 仍与以前完全相同；模型调用只会*增加* agent 的访问能力。description 被写成决定触发时机的指针：产出内容、四条触发分支（开通基础设施、设置凭据或 CI secrets、操作陌生第三方控制台、一次性迁移或切换），以及明确的不触发条件：agent 自己能做的步骤不要调用。agent 能做的工作就应当自己做；向导用于你不会交给 agent 的点击、批准和控制台操作。写入任何一行之前的阶段列表确认，现在也充当 agent 在构建中途触发技能时的提案。

  现已按正式技能接入：插件条目、顶层及 Engineering README 的**模型调用**分组、`docs/engineering/wizard.md` 文档页，以及 `ask-matt` 中面向只有人能做的步骤的独立路线。模型调用也使它避开 [#693](https://github.com/mattpocock/skills/issues/693)，该问题会从 Claude 桌面和网页端列表中移除用户调用技能。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 围绕两个观念重塑 **`prototype`** 技能：演示是**单个可分享 HTML 文件**，原型是**一手来源**。

  逻辑分支现在产出一个自包含文件（纯 HTML/CSS/JS，无构建、无服务器），取代终端应用；非开发者可双击打开，用自己的领域语言操作：带标签的状态面板、始终可用的自由探索按钮，以及一组标签页式**引导演练**，每个场景下列出应按顺序点击的按钮。可移植的纯逻辑模块仍可提取到真实代码中；HTML 外壳则是一次性的。

  一次性不再意味着删除。原型回答问题后不再移除，而是作为可运行证据保存在 main 之外的一次性分支（`prototype/<name>`）上，并在实现 issue 留下上下文指针；main 只保存已验证的决策，探索仍可找到。答案（结论 + 问题）仍持久记录在 issue/ADR/commit 中。

- [#536](https://github.com/mattpocock/skills/pull/536) [`42a5b70`](https://github.com/mattpocock/skills/commit/42a5b70fcacc7baff1977b13f3919fb2f63af14e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将整套技能作为原生 **Claude Code 插件**发布，并列入 Claude Code 官方 marketplace。现在可以订阅受管理、只读的正式技能包，而非复制可编辑文件：

  ```bash
  claude plugins install mattpocock-skills
  ```

  或者在会话内：

  ```
  /plugin install mattpocock-skills
  ```

  无需先添加 marketplace，官方 marketplace 默认已配置。

  `.claude-plugin/plugin.json` 包含完整插件元数据（版本、描述、作者、许可证、关键词）及正式技能的显式列表。`skills.sh` 仍是通用安装器（也是目前 Codex 和其他 harness 的路径）；原生 Codex 插件暂缓，原因见 `.agents/adr/0002-ship-as-a-claude-code-plugin.md`。

- [#751](https://github.com/mattpocock/skills/pull/751) [`355fa74`](https://github.com/mattpocock/skills/commit/355fa7420b418af838998f7ec4365ceda1c8dfcc) 感谢 [@mattpocock](https://github.com/mattpocock)! - 添加 **`wait-what`**，用一个词纠正模型啰嗦。消息没讲明白时立刻输入，agent 会重新解释：补一点上下文，使用 ASD-STE100 Simplified Technical English，以及 `CONTEXT.md` 中的通用语言。由用户调用，只有三行。

  机制就在名称里。简洁技能往往因膨胀而失败：400 行的技能仍让模型啰嗦，所以这里只用一个精确引导词，别无其他。描述*输出*的名称（`/tldr`、`/no-fluff`）会让模型砍字，反而更让你跟不上；命名*听者*状态则同时要求两半：更少文字，**以及**缺失的上下文。它还复用全局 `CLAUDE.md` 中已有的引导词，让技能、`CLAUDE.md` 和每个 `CONTEXT.md` 都使用相同 tokens。

  它修复一条消息，不能预防下一条。术语问题的根治办法是提前通过 `/grill-with-docs` 建立共享语言；还没有共享语言时，就用这个技能。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 `/wayfinder` 的工作单位命名为**决策工单**，并用子 agent 完成研究工单。

  人们总把 wayfinder 工单当作普通*实现*工单，即待执行的构建切片；但 wayfinder 把它们作为**决策工单**：解决后产出决策的问题。description 和开头现在引入该术语（并说明定义），`ask-matt` / engineering README 简介和文档页同步；建立术语后，日常仍简称“工单”。`CONTEXT.md` 将 **Decision ticket** 记为领域术语，让“避免 ticket”的指引不再与 wayfinder 刻意使用该词相矛盾。

  研究工单不再搁置等待另开会话。研究仍是真正的工单类型：它是下游决策依赖的真实共享阻塞项，前沿阻塞关系正是为呈现这种依赖而存在。变化的是解决方式：研究属于 AFK，所以绘图会话不停止下来阅读。创建工单后，为每张研究工单启动 `/research` 子 agent 并行完成，在一次性 `research/<name>` 分支保存结果并附上下文指针。研究工单是*每个会话一张工单*的唯一例外。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - **破坏性变更：**将 **`writing-great-skills`** 改名为 **`writing-for-agents`**，重组内容，并增加一个新引导词。

  本参考现在涵盖 agent 消费的任意文档：技能、`AGENTS.md` / `CLAUDE.md`、通过指针访问的文档，而不只技能。`GLOSSARY.md` 合并进 `SKILL.md`（每个术语只有一处权威说明；移除 `_Avoid_` 同义词列表和独立的 Predictability 定义）；技能专属机制（frontmatter、模型与用户调用、路由技能、按调用拆分）移到新的 `SKILL-MECHANICS.md` 按需披露。技能现在由**模型调用**：创建或编辑技能、修改 `AGENTS.md`/`CLAUDE.md` 时触发。`ask-matt` 指针已更新。按新名称重新安装；旧名称已移除，没有别名。

  修剪章节新增**缓存**概念。唯一权威来源从文档延伸到环境：`package.json` scripts、配置文件、目录布局、`--help` 输出本身就是权威，因此复述它们的文档是查询缓存，只有查询昂贵时才值得负荷。正向目标是缓存 agent 无法靠查看发现的东西（不成文约定、选择理由、配置不透露的陷阱），把一个文件、一条命令就能查到的内容留在不会过时的环境中。

- [#533](https://github.com/mattpocock/skills/pull/533) [`45afd80`](https://github.com/mattpocock/skills/commit/45afd8074a8b7de5fe073845d080fa9dd6c429fa) 感谢 [@mattpocock](https://github.com/mattpocock)! - 为 **`improve-codebase-architecture`** 的探索步骤添加 YAGNI 范围过滤。不再均匀扫描整个仓库，而是聚焦变更实际发生处：你指定方向就采用，否则读取最近约 20 条提交消息，把探索偏向活跃开发路径。没人触及代码中的深化机会，是永远兑现不了的重构；只有持续编辑的地方才能获得杠杆效应，所以报告不再整理仓库中休眠的角落。

<a id="patch-changes-5"></a>

### 补丁变更

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 改进 `/ask-matt`：路由器现在覆盖阶段边界、两种 wayfinder 误用，以及此前从未提及的两项技能。

  **阶段边界。** **阶段**是会话中的一段工作：追问、实现、QA；两个阶段的边界是决定如何处理已积累上下文的地方。原来只有两条的 `Crossing sessions` 章节被包含五种有序选项的决策树取代（**继续**、`/clear`、`/handoff`、**子 agent**、`/compact`），理由移到新的 `PHASE-BOUNDARIES.md` 按需披露。同时修复三点：

  - **夸大了 `/handoff` 的用途。** 原文读起来像上下文窗口间的通用桥梁，其实用途很窄：只有内容需要*转移*时才需要，例如新 harness、新目录、同事，或阶段中途分出的旁支任务。它带来的是可携带性。
  - **`/compact` 是默认选择，不是最先尝试的选项。** 它位于决策树底部，在前面四个更便宜或更精确的问题之后。从它开始，会让会话对摘要抹平的内容自信地判断错误。
  - **原先完全漏掉两条分支。** **继续**应首先被排除，因为只有它能把对话保留为一手来源，而非摘要；**子 agent** 可处理任何范围足够明确、能 AFK 运行的任务。

  上下文管理的应急出口现在写 `/compact`，不再写 `/handoff`（同一 harness、同一目录、位于边界，不适用交接条件），smart zone 数字从约 120k 更新为约 150k tokens。

  **Wayfinder 路由。** 人们最常在这条最重、认知负荷最高的流程上犯两种错误：

  - **过度使用。** 它比单次追问更慢、更密集，因此被标为最重流程，仅用于一个会话确实容纳不下的想法；范围明确的功能属于 `/grill-with-docs`，不属于这里。
  - **交接时迷路。** 地图清晰后，wayfinder 交接，不构建：从 `/to-spec` 汇入主流程（把地图的链接决策收敛为可实施计划），不要直接把地图接到 `/implement`。只有最终发现工作确实很小时，才直接到 `/implement`。

  **缺失路线。** 原本完全未出现在路由器中的 `/grilling` 和 `/resolving-merge-conflicts` 现已加入；`grill-me` 与 `grill-with-docs` 按是否位于工作目录区分。

- [#502](https://github.com/mattpocock/skills/pull/502) [`44eed54`](https://github.com/mattpocock/skills/commit/44eed545186ffd0263e8004867750b80cfddd215) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `/setup-matt-pocock-skills` 更友好，并使本地 Markdown 跟踪器符合当前规格。

  - 仅在安装 `triage` 技能时才询问**分流标签**，而且只问一个推荐选“是”的问题（“保留默认分流标签吗？”），不再盘问覆盖设置。未安装 `triage` 时，跳过该节和 `docs/agents/triage-labels.md`。
  - **外部 PR 作为请求入口**不再是 setup 问题。GitHub/GitLab 模板仍保留默认关闭的标志；用户以后可在 `docs/agents/issue-tracker.md` 切换。
  - **领域文档**默认单上下文，不再询问；只有仓库出现 monorepo 信号时，才提供多上下文选项。
  - **本地 Markdown 工单**现在每张一个文件，位于 `.scratch/<feature>/issues/<NN>-<slug>.md`，绝不使用单个合并的 `tickets.md`。`/to-tickets` 与本地 issue 跟踪器模板现已一致；规格文件采用 `spec.md`（不是 `PRD.md`），与 `/to-spec` 对齐。

  已重新同步 `setup-matt-pocock-skills` 和 `to-tickets` 的文档页。

- [#532](https://github.com/mattpocock/skills/pull/532) [`170ad48`](https://github.com/mattpocock/skills/commit/170ad48655825783d0193e850e31a9aac957bb95) 感谢 [@mattpocock](https://github.com/mattpocock)! - 调整 **`grilling`** 措辞，使其适合通用场景。description 和正文不再把访谈限定为软件计划：“this plan” → “this”、“enact the plan” → “act on it”、“exploring the codebase” → “exploring the environment”。方法未变，现在读起来是对任意计划、决策或想法的压力测试。

- [#593](https://github.com/mattpocock/skills/pull/593) [`a4b2009`](https://github.com/mattpocock/skills/commit/a4b2009a1a3ac9575506c10b4c84f08f9bba7a38) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`grilling`** 从每次一个问题改为逐轮提问。它现在绘制决策树，并在一个编号轮次中询问整个**前沿**，即前提已确定的所有问题；再根据用户答案重新计算前沿，进入下一轮。同样 13 个问题约需 3 轮，而非 13 轮。环境能回答的事实交给后台子 agent，研究不阻塞当前轮次：只有依赖正在进行探索的问题才等待。前沿为空时会话结束。

  每轮每个问题都用固定格式输出：`❓ **Q1** - **<title>**`，随后正文（段落或多选项），推荐答案独占 `➡️` 一行。一轮读起来是可扫读的编号列表，推荐与问题在视觉上分开，可以按编号回答，不必引用问题。

  `grill-me`、`grill-with-docs` 和 `triage` 也逐轮推进前沿；`triage` 的追问步骤和 `grilling` 的 Codex `short_description` 现在都明确如此，不再描述旧节奏。通过全局 `CLAUDE.md` 一行指令选择每次一个问题的方式保持不变。

- [#752](https://github.com/mattpocock/skills/pull/752) [`c66bdee`](https://github.com/mattpocock/skills/commit/c66bdeeee002d81e3f8b21403c07f9a0d7bea6da) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从仓库移除六项技能。它们都不在 Claude Code 插件中，但六项均可通过 [skills.sh](https://skills.sh/mattpocock/skills) 安装，因为它提供仓库中的每项技能。以下是离开该列表的技能，以及各自去向。

  四项退役技能，都已被更合适的技能吸收：

  - **`ubiquitous-language`** → **`/domain-modeling`**，构建并维护整个领域模型，而非从一次对话倾倒出术语表。
  - **`design-an-interface`** → **`/codebase-design`**。没有丢失内容：来自 Ousterhout 的“设计两次”方法，让并行子 agent 生成截然不同的设计，作为 `DESIGN-IT-TWICE.md` 包含在该技能中。
  - **`qa`** → **`/triage`** 和 **`/to-tickets`**。
  - **`request-refactor-plan`** → **`/to-spec`** 和 **`/improve-codebase-architecture`**。

  另两项一直只供我个人使用，绑定我自己的机器，从未打算给别人用。`personal/` 分类也一并移除：

  - **`edit-article`**
  - **`obsidian-vault`**，它硬编码了我个人 Obsidian vault 的路径。

  `skills/deprecated/` 分类保留，现为空。`skills/in-progress/` 未变，现在按其真实定位描述：刻意公开的 beta 通道，可通过 skills.sh 逐项安装。

- [#734](https://github.com/mattpocock/skills/pull/734) [`a2f9333`](https://github.com/mattpocock/skills/commit/a2f9333669ff53db762c87ecda5a15442060a3be) 感谢 [@mattpocock](https://github.com/mattpocock)! - 完成 `to-prd` → `to-spec` 改名：“spec”现在是发布文本中的唯一术语。

  - **`to-spec`** 不再以“你可能把这份文档称为 PRD”开头；技能和文档页删去该括注。本地 Markdown 跟踪器模板也删去同样的保留说法。
  - **`code-review`** 在 frontmatter description、双维度摘要和规格来源搜索顺序中，都改说原始 issue/spec，而非 issue/PRD。两个 README 已重新同步。
  - **GitHub 和 GitLab 跟踪器模板**现在写“本仓库的 issue 和规格说明以 GitHub/GitLab issue 保存”。本地模板更新时，它们仍留着“PRD”，导致陈旧术语传播到每个使用它们的仓库。
  - **`docs/engineering/research.md`** 原来指向 `https://aihero.dev/skills-to-prd`，这是已改名技能的失效 slug；现在像其他十九个文档页一样链接到 `to-spec`。

  CHANGELOG 和已有 changeset 在记录改名本身时仍提到 PRD，这是正确的。

## 1.1.0

<a id="minor-changes-2"></a>

### 次要变更

- [#406](https://github.com/mattpocock/skills/pull/406) [`930a450`](https://github.com/mattpocock/skills/commit/930a450089f77a49af09001d955db8452a4b867d) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`ask-matt`** 路由器更新到覆盖完整技能集。现在补上此前缺失的五项技能：**`tdd`**（作为 `implement` 驱动的 red-green 引擎编入主流程）、**`diagnosing-bugs`**（新增“某处出故障”入口支路，此前没有 bug 路线）、**`domain-modeling`** 和 **`codebase-design`**（新增“底层词汇”章节），以及 **`grilling`**（共享访谈基础技能）。补全 `prototype` 的独立技能定位，description 从“用户调用技能”扩展为“技能”。在 `CLAUDE.md` 既有文档页同步规则旁新增维护规则：未来新增、改名、移除技能或改变流程时，重新检查 `ask-matt`。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 正式收录并强化 **`code-review`**。开发中的 **`review`** 改名为 **`code-review`**，从 `in-progress/` 移入 `engineering/`：现在随插件发布，列于顶层和 Engineering README（模型调用），并有 `docs/engineering/code-review.md` 文档页。`/implement` 技能和文档指向 `/code-review`。

  Standards 维度还新增始终启用的 **Fowler 异味基线**：精选约 12 个高信号 “Bad Smells in Code”（Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest），作为固定基线内联进 `SKILL.md`，与仓库已有文档并列，而非新增第三个维度。两条约束保障安全：仓库明文标准优先于基线；所有异味都作为判断取舍报告，绝不当作硬性违规。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从两个方面改进 **`grilling`**。

  **确认关卡。** 在你确认已达成共同理解之前，agent 不会执行计划，把技能已有“共同理解”完成标准变为显式停止关卡。`description` 还借用预训练中的 **`grill`** 引导词（“Grill the user relentlessly”）强化触发，文档页已重新同步。

  **事实与决策。** Grilling 现在区分*事实*（去查，探索代码库）与*决策*（逐项问人并等待答案）。原先笼统的“问题能通过探索代码库回答，就去探索代码库”是为有人实时参与的场景写的；但其他技能把 grilling 放入解决工单框架后，这句话被读成也可自主回答*决策*的许可。区分两者，防止追问 agent 抢跑、自问自答。

- [#463](https://github.com/mattpocock/skills/pull/463) [`af6d692`](https://github.com/mattpocock/skills/commit/af6d6922c3e2b5288eef155346cbe319e4ed3bd0) 感谢 [@mattpocock](https://github.com/mattpocock)! - 为 **`writing-great-skills`** 添加两个相邻的引导失败模式，都关乎你以为“关闭”的语言仍在引导 agent。**否定（Negation）**，即*大象*，通过禁止来引导：点名*不要*做什么，会把被禁行为拖进上下文，使其*更*容易被调用，而非更少（*不要想大象*），所以应采用**正向**提示。**负空间（Negative Space）**，即空白，是看不见*省略*内容产生的引导：技能放弃的每个决策都被委派给 agent 先验，而非保持中立，因此应审读草稿的沉默处，有意识决定每项省略（补上，或作为真实**分支**保持开放）。保留两条而非合一，因为诊断与解决办法不同；每条都有完整 `GLOSSARY.md` 条目和 `SKILL.md` 失败模式要点，与其他失败模式一致。

- [`850873c`](https://github.com/mattpocock/skills/commit/850873cd73d5f81826ebf512ad35d2b1e113001f) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`prototype`** 改为模型调用，让 agent 能自主使用，其他技能也可调用。description 围绕引导词 _prototype_ 重写，即用一次性代码回答设计问题，每个分支一个触发条件（检验状态/逻辑是否合理，或探索 UI）。

- [#409](https://github.com/mattpocock/skills/pull/409) [`0d74d01`](https://github.com/mattpocock/skills/commit/0d74d01cbc64ca27778a49b38599f70c534e76a0) 感谢 [@mattpocock](https://github.com/mattpocock)! - 添加 **`research`** 技能：小型模型调用技能，启动**后台 agent**，根据**一手来源**（官方文档、源代码、规格说明、第一方 API）调查问题，再在仓库保存此类笔记的位置留下一份带引用的 Markdown 文件。这是可委派的阅读调查：它读的时候你继续工作，最后得到可据以追问、规划或设计的文档。已列于顶层和 Engineering README（模型调用），加入 `.claude-plugin/plugin.json`，配有 `docs/engineering/research.md` 文档页，并在 `ask-matt` 中作为独立路线。

- [#469](https://github.com/mattpocock/skills/pull/469) [`a0329ba`](https://github.com/mattpocock/skills/commit/a0329ba95751f58566ed7ab484475917a68f1629) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`to-issues`** 拆成精简的**流程**和**参考**章节，并教它处理**大范围重构**：单个机械性变更（如重命名列）的**影响范围**扩散到整个代码库，一次破坏成千调用点，使任何纵向切片都无法以 Green 落地。起草步骤现在指向两个就近参考块：普通曳光弹的**纵向切片规则**，以及**大范围重构**。后者按 **expand–contract** 切分（在旧形式旁扩展新形式，按影响范围分批迁移调用点，再收缩移除旧形式），让 CI 每批保持 Green；做不到时，则仅在最终集成与验证 issue 达到 Green。issue 正文模板也移入参考章节。

- [#464](https://github.com/mattpocock/skills/pull/464) [`386d4ff`](https://github.com/mattpocock/skills/commit/386d4ff719a7c420ad1454232d0436b01f1b8c17) 感谢 [@mattpocock](https://github.com/mattpocock)! - 统一规划技能。**`to-prd` 改名为 `to-spec`**：“spec”成为贯穿始终的唯一术语（为方便发现，开头仍写“你可能把这份文档称为 PRD”）。**`to-plan` 与 `to-issues` 合并为一个 `to-tickets` 技能，删除 `to-issues`。**

  `to-tickets` 把计划、规格说明或对话拆成一组**工单**，即各自声明**阻塞关系**的曳光弹纵向切片。同一个产物随 `/setup-matt-pocock-skills` 配置的跟踪器有两种解读：**本地文件**（`tickets.md`）把关系写成文本，由人从上到下处理；**真正的跟踪器**把关系设为原生阻塞链接，阻塞项都完成的工单就位于前沿，多个 agent 可以同时运行。两种方式都把关系放在工单中，媒介只决定是否有东西并行据此行动。

  发布时，跟踪器支持则优先用**原生子 issue**表达父项 → 切片，用**原生阻塞关系**表达 `Blocked by`，正文 `## Parent` / `## Blocked by` 章节作为回退。“What to build”模板指向 `/prototype` 代码位置，不再内联片段。

  `ask-matt` 主流程现在路由为 `idea → /to-spec → /to-tickets → /implement`，面向人的文档页位于 `docs/engineering/to-spec.md` 和 `docs/engineering/to-tickets.md`。

- [#464](https://github.com/mattpocock/skills/pull/464) [`0557d57`](https://github.com/mattpocock/skills/commit/0557d57579d9b3d39839fdaf8d4a6542b17539ce) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在文档中确定 wayfinder 是**特定情境的入口支路**，而非新主入口。追问引领的*想法 → 交付*链条仍是前门（把 wayfinder 提升为默认主线属于 v2 级变更，不是 1.1）。**`ask-matt`** 路由器现在指出具体触发情境：全新项目或大型功能，一个会话装不下；两个追问入口（**`grill-me`**、**`grill-with-docs`**）也为这种工作*向上*指向 wayfinder，使读者能从实际起点发现支路。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 正式收录并重新定位 **`wayfinder`**，用于规划超过一个 agent 会话所能容纳的大型工作。它从 `in-progress/` 移入 `engineering/`（插件条目、顶层及 Engineering README 的**用户调用**分组、`docs/engineering/wayfinder.md` 文档页、`ask-matt` 路线），成为成熟技能。促成它的改名和重定位包括：

  - **`decision-mapping` 改名为 `wayfinder`**，通过 `/wayfinder` 调用。“Decision map”术语化且不准确，只有一种工单类型实际是决策。重定位后改为在模糊问题中绘制路线，给出连贯引导词框架：**战争迷雾**、**前沿**、**地图**，而非额外叠加生造术语。
  - **以目标作为引导词。** 寻路是寻找通向目标的*道路*，而非冲去构建。命名目标是绘图第一步，确定范围、塑造每张工单；地图因此新增每个会话用于定位的 `## Destination` 字段，分流在任何工单出现前就确定它。
  - **规划，不执行。** 地图产出**决策，而非交付物**；当有人开始构建前已无事可决定，就算完成。某项工作可以在 Notes 中覆盖这一默认行为。
  - **地图是索引，不是存储库。** 每个决策恰好只存在于自己的工单，地图只给概要和链接，不复述；迷雾转为工单后清除对应区域，避免两处留存。
  - **默认协作。** 地图从本地 Markdown 文件移到仓库 issue 跟踪器：单个 `wayfinder:map` issue，工单为其子 issue，团队可关注同一个共享 URL。会话加载低分辨率地图，按需深入工单。Wayfinder 通过 `docs/agents/issue-tracker.md` 指针保持跟踪器中立（GitHub、GitLab、本地 Markdown），`setup-matt-pocock-skills` 初始化“Wayfinding operations”章节。
  - **以分配而非标签认领。** 会话把工单分配给推动地图的开发者来认领，受理人*就是*认领标记，因此标签词汇只需 `wayfinder:<type>`。
  - **原生阻塞。** 阻塞优先用跟踪器原生依赖关系，在其 UI 中可视化呈现前沿，让人无需打开地图就知道哪些可接手。GitHub 和 GitLab 模板明确原生做法，并提供正文约定作为回退。
  - **分开迷雾与范围外内容。** 两个名称直白的地图章节：`## Not yet specified`（范围内迷雾，随前沿推进转为工单）和 `## Out of scope`（判定超出目标的工作，关闭，永不转化）。目标之外的工作不再被误读为可接手前沿。
  - **第四种 `task` 工单类型。** 用于真正阻塞决策的手动工作（开通权限、移动数据、注册服务）；这是唯一*做事*而非决策的类型，因解除决策阻塞而有必要。
  - **HITL / AFK 工单分类。** 每种工单类型要么 **HITL**（人在环：追问、原型），要么 **AFK**（agent 独立：研究；task 两者均可）。HITL 工单只能通过实时交流解决，因此“等人回答”自然由标签导出；追问 agent 自问自答，按定义就违反 HITL。（这修复了学员报告 `/wayfinder` 追问*自己*而非人的问题。）
  - **恢复无迷雾时提前退出。** 开场广度优先追问没有发现迷雾，说明一个会话足以完成旅程；此时停止并询问你希望如何继续，不创建没人需要的地图。

<a id="patch-changes-6"></a>

### 补丁变更

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`tdd`** 重塑为纯参考技能，并补充遗漏的反模式。

  **纯参考。** red → green → refactor 循环由模型已有的引导词锚定，因此逐步 Workflow 大多只是在复述。删去 Workflow 和每轮检查清单，将其中唯一持久的观念，即纵向切片/曳光弹，合并到反模式章节和简短循环规则列表。引入 **seam** 作为测试位置的引导词：只在事先约定的 seam 测试，写任何测试前先与用户确认。同时移除重构阶段；TDD 现在是 red → green，重构属于审查阶段，因此重构规则和 `refactoring.md` 移出，归入 `code-review`。

  **同义反复测试。** 添加此反模式：断言按代码相同方式重新计算，天生就会通过，无法增加可信度；它不同于已有的实现耦合反模式。在相同位置作为并列项加入：理念原则（期望值必须来自独立权威来源）、清单关卡，以及 `tests.md` 中一对 BAD/GOOD 示例。

- [`e00eadb`](https://github.com/mattpocock/skills/commit/e00eadb4bb32c3d5a631ead1a5ed5d6a7c5f74e2) 感谢 [@mattpocock](https://github.com/mattpocock)! - 扩展 **`triage`**，支持分流外部 pull request，把 PR 当作附带代码的 issue，经过相同角色和状态机。PR 与 issue 一起流转（由各仓库 setup 开关控制）；发现阶段只显示外部 PR；原来仅针对 bug 的“复现”概括成统一的“验证说法”步骤；重复性检查把已实现请求归为 `wontfix`，不污染范围外知识库。`setup-matt-pocock-skills` 为 GitHub/GitLab 增加把 PR 视为请求入口的开关。

- [#472](https://github.com/mattpocock/skills/pull/472) [`d869d45`](https://github.com/mattpocock/skills/commit/d869d45afc32beab1c2d1350f8de5e81589512cd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 修复 **`wayfinder`** 硬编码 issue 跟踪器文档路径的问题，该做法破坏了整套技能依赖的间接引用。

  `to-issues`、`to-prd` 和 `triage` 从不指定路径，而是通过 `setup-matt-pocock-skills` 写入 `CLAUDE.md` / `AGENTS.md` 的 `### Issue tracker` 块解析跟踪器，该块指向文档实际位置。Wayfinder 却固定为 `docs/agents/issue-tracker.md`，因此仓库把 agent 文档放在别处时，它会悄悄回退到本地 Markdown，即使 `CLAUDE.md` 明确声明 GitHub issues 也如此。现在沿同一个指针解析文档，并按名称读取“Wayfinding operations”章节，使整套技能的间接引用一致。

## 1.0.1

<a id="patch-changes-7"></a>

### 补丁变更

- [`d20ee26`](https://github.com/mattpocock/skills/commit/d20ee2684e2a9442698ac3c1e0f2c5b68c4cf296) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 **`teach`** 优先复用。课程现在由 `./assets/` 中的可复用**组件**构建：样式表、测验组件、模拟器、图示辅助工具。默认复用：agent 编写课程前先读取 `./assets/`，基于现有内容构建，将新的可复用内容提取为组件，而非内联。

## 1.0.0

<a id="major-changes"></a>

### 主要变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 添加 **`ask-matt`** 技能：由用户调用的路由器，根据情境指向合适技能或流程。

  **破坏性变更：**`ask-matt` 为本仓库其他用户调用技能指路，因此假定它们已经安装。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 添加共享设计技能，并把已有技能接入它们。

  - 新增 **`codebase-design`**：深模块词汇（模块、接口、深度、seam、适配器），以及用小接口封装大量行为的原则。以前位于 `improve-codebase-architecture/LANGUAGE.md` 的语言现移到这里，泛化以供跨技能复用。
  - 新增 **`domain-modeling`**：主动构建并打磨项目领域模型，对照术语表对用词做压力测试，保持 `CONTEXT.md` 和 ADR 最新。
  - `improve-codebase-architecture` 现在从 `/codebase-design` 获取架构词汇，从 `/domain-modeling` 获取领域模型。
  - `tdd` 现在依赖 `/codebase-design` 提供接口设计指引；移除内联的 `deep-modules.md` / `interface-design.md` 笔记，改用共享技能。
  - `grill-with-docs` 现在通过 `/domain-modeling` 同步构建领域模型。

  **破坏性变更：**这些技能现在依赖新增的 `codebase-design` / `domain-modeling`，因此你也必须安装它们。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 移除 **`caveman`** 和 **`zoom-out`** 技能。

  - `caveman` 与我正在测试的另一项技能重复，从未打算公开。
  - `zoom-out` 实际没有使用，因此从仓库移除。

  **破坏性变更：**两项技能都已移除。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 将 **`diagnose`** 改名为 **`diagnosing-bugs`**。

  **破坏性变更：**通过 `/diagnosing-bugs` 调用；旧名称 `/diagnose` 已不存在。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 用 **`writing-great-skills`** 替换 **`write-a-skill`**。

  - 移除 `write-a-skill`。
  - 添加 `writing-great-skills`（及其 `GLOSSARY.md`），作为良好编写和编辑技能的参考：让技能可预测的词汇与原则，逐句寻找 no-op。
  - 将 `grilling` 公开为模型调用技能，即 `grill-me` 和 `grill-with-docs` 背后的可复用访谈循环。

  **破坏性变更：**`write-a-skill` 已移除，改用 `writing-great-skills`。

<a id="minor-changes-3"></a>

### 次要变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 添加 **`resolving-merge-conflicts`** 技能：解决正在进行的 Git merge 或 rebase 冲突的循环，独立运行，不依赖其他技能。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在所有文档中，把技能分类从 **Commands / Skills** 改为**用户调用 / 模型调用**，并添加 `docs/invocation.md` 定义区别：用户调用技能只有你输入时才可访问，负责编排；模型调用技能也能在任务适合时自动使用。用户调用技能可以调用模型调用技能，但绝不能调用另一项用户调用技能。

<a id="patch-changes-8"></a>

### 补丁变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 收紧 **`review`** 技能：快速失败的 ref 检查、单一权威来源的规则，以及移除 no-op。
