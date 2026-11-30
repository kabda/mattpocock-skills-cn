# 翻译基线与来源

2026-11-30 按 [weekly-sync-prompt.md](weekly-sync-prompt.md) 将中文仓库从旧基线同步到上游当前快照。所有对比读取 Git 对象，不读取插件缓存作为源文。

| 项目 | 旧基线 | 当前基线 |
| --- | --- | --- |
| 上游提交 | `bbadaa631c37af594e5a05c9cefacd9956136b18` | `255351f0a1d3a3a1b6fcf87200c1110f5e8c5777` |
| package / 插件版本 | 1.3.2 | 1.3.2 |
| 上游路径 | 191 | 192 |
| 全文翻译文件 | 130 | 131 |
| 部分展示字段翻译文件 | 44 | 44 |
| 原样保留路径 | 17 | 17 |
| SKILL.md / agents/openai.yaml | 39 / 38 | 39 / 38 |
| engineering / productivity / misc / in-progress | 20 / 7 / 4 / 8 | 20 / 7 / 4 / 8 |
| 正式插件注册 | 27 | 27 |

- 原项目：`mattpocock/skills`，作者 Matt Pocock，origin 为 `git@github.com:mattpocock/skills.git`。
- 原仓库：`/Users/zxj/Developer/open-source/skills`，同步开始时工作区干净、在 main；fetch 后以 `--ff-only` 快进到冻结提交。两基线之间共 1 个上游提交。
- 当前 Git tree：`40706553102686aa8af6cd11e5870f78241b1624`。上游版本字段仍为 1.3.2，快照包含 9 个待发布 changeset（本次新增 `to-tickets-optional-parent`）；这些增量按待发布状态同步，不误记为已发布。
- 中文项目：`kabda/mattpocock-skills-cn`，非官方简体中文翻译，origin 为 `git@github.com:kabda/mattpocock-skills-cn.git`。
- 中文仓库：`/Users/zxj/Developer/open-source/mattpocock-skills-cn`。同步开始时 main 干净，起点提交 `8b1ec71ef9df982cf3e96c5f61126f15901a6a52`。
- 翻译工作分支：`sync/upstream-255351f`；本地翻译验收后，按 weekly-sync-prompt.md 的授权提交、快进合并至 `main` 并推送 `origin`。Git 交付状态以提交历史与 `origin/main` 为准；未安装插件。
- 原有 `docs/codex-goals/完整中文翻译-Goal.md` 与 `wiki/translation-goal.html` 原样保留，SHA-256 见 manifest；`wiki/` 历史页面不改动。
- 继承上游 Markdown 保留原路径；用户说明在 `wiki/` 下的 HTML，研发记录放本目录。

## 翻译与例外

131 个文件全文翻译，44 个文件只翻译已登记展示字段，17 个路径原样保留。命令、技术标识、URL、作者身份、策略布尔值、版本和程序行为以冻结源文为准。

本次上游差分仅 2 路径：`skills/engineering/to-tickets/SKILL.md` 的 issue 模板 Parent 节标题改为 `## Parent (optional)`（固定输出标题，按既有惯例保留英文，未变化部分沿用已校对译文）；新增 `.changeset/to-tickets-optional-parent.md` 全文翻译，frontmatter `"mattpocock-skills": patch` 逐字保留。无技能新增、移除或重命名，正式集合、根索引与分类索引不变；`to-tickets` 的 docs 页未涉及 Parent 节，无需改动；`ask-matt` 路由图不变。manifest.localized_additions 为空。`resolving-merge-conflicts` 的 docs 页面继续保留为归档页，登记于 manifest.archived_docs。

本次路径对比见 [upstream-sync.md](upstream-sync.md)，历史时点对比见 [upstream-1.3.1.md](upstream-1.3.1.md)，当前验收见 [validation.md](validation.md)，旧时点记录见 [validation-1.3.1.md](validation-1.3.1.md)。