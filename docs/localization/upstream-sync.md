# 每周上游同步对比（滚动页）

本页记录最近一次每周同步的路径级对比，随每次同步覆盖更新；历史时点记录保存在 [upstream-1.3.1.md](upstream-1.3.1.md) 等归档页，不随本页改动。

## 本次基线变化

| 项目 | 旧基线 | 新基线 |
| --- | --- | --- |
| 上游提交 | `bbadaa631c37af594e5a05c9cefacd9956136b18` | `255351f0a1d3a3a1b6fcf87200c1110f5e8c5777` |
| Git tree | `35c89b525b28cea0e9781247565dbeacdcda54cd` | `40706553102686aa8af6cd11e5870f78241b1624` |
| package / 插件版本 | 1.3.2 | 1.3.2 |
| 冻结路径 | 191 | 192 |
| 待发布 changeset | 8 | 9 |

同步日期 2026-11-30。两基线之间共 1 个上游提交：`to-tickets: omit the Parent section when there is no parent issue (#1505)`，把工单模板的 Parent 节标记为可选，使没有父 issue 的独立 spec 或对话工单可以省略该节。

## 技能集合变化

- 无技能新增、删除或重命名。正式收录集合保持 27 项（engineering 20、productivity 7），misc 4、in-progress 8 不变；SKILL.md 39 个、agents/openai.yaml 38 个不变。
- `to-tickets` 的 issue 模板标题 `## Parent` 改为 `## Parent (optional)`，属固定输出字面量，按既有惯例保留英文；正文其余部分未变化，沿用已校对译文。
- `to-tickets` 的 docs 页未涉及 Parent 节，无需同步；`ask-matt` 路由图不收录 in-progress 技能且本次无流程位置变化，未改动该文件。

## 版本与 changeset 状态

- 上游 `package.json` 与 `.claude-plugin/plugin.json` 版本未变化，中文仓库保持 1.3.2；`sync-plugin-version.mjs --check` 退出 0。
- 新增 1 个待发布 changeset `.changeset/to-tickets-optional-parent.md`（patch），全文翻译，frontmatter `"mattpocock-skills": patch` 逐字保留；上一轮的 8 个 changeset 均未落版，继续保留，合计 9 个。
- `CHANGELOG.md` 无变化，[changelog-lines.json](changelog-lines.json) 不需要更新。

## 路径差分（bbadaa6 → 255351f，共 2 路径）

### 新增（1）

| 路径 | 处理 |
| --- | --- |
| `.changeset/to-tickets-optional-parent.md` | 全文翻译 |

### 修改（1）

| 路径 | 处理 |
| --- | --- |
| `skills/engineering/to-tickets/SKILL.md` | 全文翻译（增量逐行核对，仅 issue 模板 Parent 节标题改为可选） |

### 本地记录性改动（不在上游差分内）

- `README.md`：首行冻结提交声明换为 `255351f0a1d3a3a1b6fcf87200c1110f5e8c5777`，其余内容不变。
- `docs/localization/` 各记录文件按本次基线更新；版本未变化，不新增验收存档，[validation-1.3.1.md](validation-1.3.1.md) 等历史页不改。
- 两个保护文件与 `wiki/` 历史页面未改动。