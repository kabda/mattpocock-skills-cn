# 翻译基线与来源

2026-11-28 按 [weekly-sync-prompt.md](weekly-sync-prompt.md) 将中文仓库从旧基线同步到上游当前快照。所有对比读取 Git 对象，不读取插件缓存作为源文。

| 项目 | 旧基线 | 当前基线 |
| --- | --- | --- |
| 上游提交 | `49dd158d1076134a641b33efb035946536778336` | `bbadaa631c37af594e5a05c9cefacd9956136b18` |
| package / 插件版本 | 1.3.1 | 1.3.2 |
| 上游路径 | 190 | 191 |
| 全文翻译文件 | 131 | 130 |
| 部分展示字段翻译文件 | 44 | 44 |
| 原样保留路径 | 15 | 17 |
| SKILL.md / agents/openai.yaml | 38 / 38 | 39 / 38 |
| engineering / productivity / misc / in-progress | 20 / 7 / 4 / 7 | 20 / 7 / 4 / 8 |
| 正式插件注册 | 27 | 27 |

- 原项目：`mattpocock/skills`，作者 Matt Pocock，origin 为 `git@github.com:mattpocock/skills.git`。
- 原仓库：`/Users/zxj/Developer/open-source/skills`，同步开始时工作区干净、在 main；fetch 后以 `--ff-only` 快进到冻结提交。两基线之间共 24 个上游提交。
- 当前 Git tree：`35c89b525b28cea0e9781247565dbeacdcda54cd`。上游版本字段是 1.3.2，快照还包含 8 个待发布 changeset；本次也同步这些增量，不将它们误记为已发布。上一轮的 16 个 changeset 已随 1.3.2 落版并从上游删除，中文仓库同步移除。
- 中文项目：`kabda/mattpocock-skills-cn`，非官方简体中文翻译，origin 为 `git@github.com:kabda/mattpocock-skills-cn.git`。
- 中文仓库：`/Users/zxj/Developer/open-source/mattpocock-skills-cn`。同步开始时 main 干净，起点提交 `acbfe7353ec233f3cdd9ad38548bb41a9470b145`。
- 翻译工作分支：`sync/upstream-bbadaa6`；本地翻译验收后，按 weekly-sync-prompt.md 的授权提交、快进合并至 `main` 并推送 `origin`。Git 交付状态以提交历史与 `origin/main` 为准；未安装插件。
- 原有 `docs/codex-goals/完整中文翻译-Goal.md` 与 `wiki/translation-goal.html` 原样保留，SHA-256 见 manifest；`wiki/` 历史页面不改动。
- 继承上游 Markdown 保留原路径；用户说明在 `wiki/` 下的 HTML，研发记录放本目录。

## 翻译与例外

130 个文件全文翻译，44 个文件只翻译已登记展示字段，17 个路径原样保留。命令、技术标识、URL、作者身份、策略布尔值、版本和程序行为以冻结源文为准。issue 表单只翻译名称、说明和展示标签（本次 bug.yml 新增 version 字段与复选项、idea.yml 改为 3 个复选项、config.yml 新增 4 个 contact_links），id、类型、校验规则和机器标签不变；新增 Actions 工作流 check.yml 与检查脚本 check-frontmatter.mjs 按原字节保留。

新增 beta 技能 `software-factory`（用户调用，6 个 Markdown 文件）进入 in-progress 分类，不进入正式插件集合与顶层 README；上游未给它配 agents/openai.yaml，按源文保留。上游本次在 in-progress README 补齐了 chief-of-staff 索引行，上一轮的本地增补移除，manifest.localized_additions 为空。`resolving-merge-conflicts` 的 docs 页面继续保留为归档页，登记于 manifest.archived_docs。

本次路径对比见 [upstream-sync.md](upstream-sync.md)，上一轮对比见 [upstream-1.3.1.md](upstream-1.3.1.md)，当前验收见 [validation.md](validation.md)，旧时点记录见 [validation-1.3.1.md](validation-1.3.1.md)。