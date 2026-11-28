# 翻译进度

2026-11-28 完成上游当前快照 `bbadaa631c37af594e5a05c9cefacd9956136b18` 的每周增量中文翻译，并通过全量本地检查。上游版本字段为 1.3.2，另含 8 个待发布 changeset。

| 处理项 | 已完成 / 总数 |
| --- | --- |
| 源路径映射、类型与 mode | 191 / 191 |
| 全文翻译文件 | 130 / 130 |
| 部分展示字段翻译文件 | 44 / 44 |
| 可翻译路径校对记录 | 174 / 174 |
| SKILL.md | 39 / 39 |
| agents/openai.yaml | 38 / 38 |
| 原样保留路径 | 17 / 17 |

本次上游差分 57 路径：17 新增、24 修改、16 删除（已落版 changeset）。新增页面和指令逐段翻译；编辑性变更逐项对照差分，语义不变的段落沿用已校对译文。未变化文件继承旧基线校对记录。本次不把继承记录描述为重新全文翻译。

正式技能 27 项，配套 docs 27 页，另保留 1 页归档文档。技能分布为 engineering 20、productivity 7、misc 4、in-progress 8（新增 software-factory，上游未配 openai.yaml，按源文保留）。根索引、分类索引、插件集合及调用分组已核对；上游补齐 chief-of-staff 索引后本地增补已移除。

源译 hash 与校对记录见 [review.json](review.json)；当前 678 个兼容锚点见 [anchors.json](anchors.json)。241 项英文保留记录（265 次出现）、60 个原样围栏、17 个原样路径的理由见 [english-retained.json](english-retained.json)。另有 38 个围栏翻译自然语言部分。

全量结构检查、补充保护项检查、版本同步检查和 5 个 shell 文件的语法检查通过。uv 离线缓存缺依赖，按规范去掉 `--offline` 运行；`claude plugin validate . --strict` 已执行，退出非 0，两项警告均为上游既有结构问题，如实记录；shellcheck 未安装，未运行。本次已运行 link-skills.sh 重新链接本地 harness 技能目录；没有进行插件安装或真实技能调用。命令与边界见 [validation.md](validation.md)。

译文在分支 `sync/upstream-bbadaa6` 完成验收，随后按 weekly-sync-prompt.md 的授权提交、快进合并至 `main` 并推送 `origin`，实际 Git 交付状态以提交历史与 `origin/main` 为准。未安装插件；上游仓库只做快进更新，两个用户既有文件与 wiki/ 历史页面保持不变。