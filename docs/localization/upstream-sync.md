# 每周上游同步对比（滚动页）

本页记录最近一次每周同步的路径级对比，随每次同步覆盖更新；历史时点记录保存在 [upstream-1.3.1.md](upstream-1.3.1.md) 等归档页，不随本页改动。

## 本次基线变化

| 项目 | 旧基线 | 新基线 |
| --- | --- | --- |
| 上游提交 | `49dd158d1076134a641b33efb035946536778336` | `bbadaa631c37af594e5a05c9cefacd9956136b18` |
| Git tree | `3ce485319972aae46dec0c2ac34cf4a7f28f7414` | `35c89b525b28cea0e9781247565dbeacdcda54cd` |
| package / 插件版本 | 1.3.1 | 1.3.2 |
| 冻结路径 | 190 | 191 |
| 待发布 changeset | 16 | 8 |

同步日期 2026-11-28。两基线之间共 24 个上游提交，主要内容：发布 1.3.2（落版 16 个 changeset）、新增 `software-factory` 技能与 frontmatter 修复、`chief-of-staff` 重写（委派、记录、共享 wiki 流程、软化措辞）、`implement-spec` 每张工单派发全新实现子 agent、子 agent 一律以全新上下文窗口启动、issue 模板改为按请求类型路由并关闭空白 issue、setup 跟踪器模板修复、CI 新增 frontmatter 检查、`to-tickets` Parent 节先写父 issue 标题、术语表在定义内表达术语关系。

## 技能集合变化

- 新增 `skills/in-progress/software-factory/`（6 个 Markdown 文件），用户调用（`disable-model-invocation: true`），属 beta 分类，不进入正式插件集合与顶层 README。上游未给它配 `agents/openai.yaml`，中文仓库按源文保留这一事实（快照 SKILL.md 39 个、openai.yaml 38 个）。
- 无技能删除或重命名。正式收录集合保持 27 项（engineering 20、productivity 7），misc 4 不变，in-progress 由 7 增至 8。
- `chief-of-staff` 正文与 `agents/openai.yaml` 的 short_description 重写；上游本次在 `skills/in-progress/README.md` 补齐了它的索引行并新增 software-factory 行，因此上一轮的本地增补（manifest.localized_additions）移除，中文索引按上游新顺序与措辞重写。
- `ask-matt` 路由图不收录 in-progress 技能，本次新技能不改变其地图，未改动该文件。

## 版本与 changeset 状态

- `package.json` 与 `.claude-plugin/plugin.json` 同步为 1.3.2；`package.json` 新增 `check-frontmatter` 脚本与 `yaml` devDependency，`package-lock.json` 按上游原字节保留。
- 16 个已落版 changeset 随上游删除；新增 8 个待发布 changeset 全文翻译，frontmatter `"mattpocock-skills": patch` 逐字保留。
- `CHANGELOG.md` 插入 1.3.2 节（20 条译文），旧 patch 锚点编号顺延，逐行登记见 [changelog-lines.json](changelog-lines.json)。

## 路径差分（49dd158 → bbadaa6，共 57 路径）

### 新增（17）

| 路径 | 处理 |
| --- | --- |
| `.changeset/chief-of-staff-delegate-remember.md` | 全文翻译 |
| `.changeset/chief-of-staff-shared-wiki-procedures.md` | 全文翻译 |
| `.changeset/chief-of-staff-soften.md` | 全文翻译 |
| `.changeset/glossary-bold-terms.md` | 全文翻译 |
| `.changeset/implementer-fresh-per-ticket.md` | 全文翻译 |
| `.changeset/software-factory-frontmatter.md` | 全文翻译 |
| `.changeset/software-factory-skill.md` | 全文翻译 |
| `.changeset/to-tickets-parent-title.md` | 全文翻译 |
| `.github/workflows/check.yml` | 原样保留（工作流原字节） |
| `CONTRIBUTING.md` | 全文翻译 |
| `scripts/check-frontmatter.mjs` | 原样保留（可执行脚本原字节） |
| `skills/in-progress/software-factory/EXAMPLE-TASKS.md` | 全文翻译 |
| `skills/in-progress/software-factory/GIT-HOSTS.md` | 全文翻译 |
| `skills/in-progress/software-factory/OBSERVABILITY-PLATFORMS.md` | 全文翻译 |
| `skills/in-progress/software-factory/RUNNERS.md` | 全文翻译 |
| `skills/in-progress/software-factory/SKILL.md` | 全文翻译 |
| `skills/in-progress/software-factory/TICKET-TRACKERS.md` | 全文翻译 |

### 删除（16，均为已落版 changeset，同步移除）

`ask-matt-read-skill-first`、`code-review-standards-and-subagents`、`diagnosing-bugs-prove-mutation`、`github-tracker-external-pr-list`、`grilling-yes-accepts-recommendation`、`handoff-temp-dir`、`implement-skill-tool-wording`、`implement-ticket-reference`、`setup-tracker-fixes`、`tdd-seam-tradeoffs`、`teach-quiz-answer-position`、`teach-workspace-root`、`to-tickets-sub-issues`、`wayfinder-labels-refs-research-prs`、`wizard-template-fixes-2`、`wizard-template-fixes`（均在 `.changeset/` 下，后缀 `.md`）。

### 修改（24）

| 路径 | 处理 |
| --- | --- |
| `.claude-plugin/plugin.json` | 部分字段翻译（版本 1.3.2，经 sync-plugin-version.mjs） |
| `.github/ISSUE_TEMPLATE/bug.yml` | 部分字段翻译（新增 version 字段与复选项，只译登记展示字段） |
| `.github/ISSUE_TEMPLATE/config.yml` | 部分字段翻译（4 个 contact_links 的 name/about） |
| `.github/ISSUE_TEMPLATE/idea.yml` | 部分字段翻译（3 个复选项标签等登记字段） |
| `CHANGELOG.md` | 全文翻译（插入 1.3.2 节，URL 逐字一致） |
| `CLAUDE.md` | 全文翻译（子 agent 全新上下文窗口新段落） |
| `docs/engineering/domain-modeling.md` | 全文翻译（命名问答重写为 GLOSSARY 对比 CONTEXT） |
| `package-lock.json` | 原样保留（锁文件原字节） |
| `package.json` | 部分字段翻译（版本、scripts、devDependencies 按源文） |
| `skills/engineering/code-review/SKILL.md` | 全文翻译（增量逐行核对） |
| `skills/engineering/codebase-design/DESIGN-IT-TWICE.md` | 全文翻译（增量逐行核对） |
| `skills/engineering/domain-modeling/GLOSSARY-FORMAT.md` | 全文翻译（定义内加粗术语与新规则） |
| `skills/engineering/implement-spec/SKILL.md` | 全文翻译（每工单全新实现子 agent） |
| `skills/engineering/improve-codebase-architecture/SKILL.md` | 全文翻译（增量逐行核对） |
| `skills/engineering/research/SKILL.md` | 全文翻译（增量逐行核对） |
| `skills/engineering/setup-matt-pocock-skills/SKILL.md` | 全文翻译（可达仓库、legacy CONTEXT.md） |
| `skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md` | 全文翻译（阻塞约定、关闭先评论、只向用户仓库提交等） |
| `skills/engineering/setup-matt-pocock-skills/issue-tracker-gitlab.md` | 全文翻译（-O json、linked-issues、links API 前沿查询） |
| `skills/engineering/to-tickets/SKILL.md` | 全文翻译（Parent 节先写父 issue 标题） |
| `skills/engineering/wayfinder/SKILL.md` | 全文翻译（增量逐行核对） |
| `skills/in-progress/README.md` | 全文翻译（上游补齐 chief-of-staff 行并新增 software-factory 行） |
| `skills/in-progress/chief-of-staff/SKILL.md` | 全文翻译（正文重写，锚点换 5 条新登记） |
| `skills/in-progress/chief-of-staff/agents/openai.yaml` | 部分字段翻译（short_description） |
| `skills/productivity/grilling/SKILL.md` | 全文翻译（增量逐行核对） |

### 本地记录性改动（不在上游差分内）

- `README.md`：首行冻结提交声明换为 `bbadaa631c37af594e5a05c9cefacd9956136b18`，其余内容不变。
- `docs/localization/` 各记录文件按本次基线更新；旧验收记录存档为 [validation-1.3.1.md](validation-1.3.1.md)。
- 两个保护文件与 `wiki/` 历史页面未改动。