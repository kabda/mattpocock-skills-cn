# 每周上游同步任务提示词

本文件是每周定时任务的完整执行规范。定时任务触发时只需使用这一句提示词：

> 阅读 docs/localization/weekly-sync-prompt.md，并严格按其执行每周上游同步任务。

任务假设：会话工作目录为中文仓库根目录，可用工具有 git、rtk、uv、node、rg；交付方式为验收通过后直接推送 main（用户已授权）。所有记录日期使用运行当天的真实日期。

## 固定事实

- 中文仓库：`/Users/zxj/Developer/open-source/mattpocock-skills-cn`，origin 为 `git@github.com:kabda/mattpocock-skills-cn.git`。
- 上游仓库本地克隆：`/Users/zxj/Developer/open-source/skills`，origin 为 `git@github.com:mattpocock/skills.git`。
- 同步基线的唯一权威是 `docs/localization/manifest.json` 的 `source_commit` 与 `source_tree`，不以版本号或提交信息推断基线。
- 开始前先读：`CLAUDE.md`（若未自动加载）、`docs/localization/source.md`、`docs/localization/glossary.md`、`.agents/writing-docs.md`、`.agents/invocation.md`。翻译与结构规则以这些文件为准，本提示词只列关键约束。

## 第 0 步：前置检查

1. 中文仓库：`git status --porcelain` 必须为空，当前分支必须是 main。执行 `git fetch origin`；若本地 main 落后于 origin/main，用 `git merge --ff-only origin/main` 跟上。工作区不干净、分支不是 main、或历史分叉无法快进时，立即停止并汇报，不做任何修改。
2. 上游克隆：必须存在，`git status --porcelain` 为空，当前分支为 main。不满足时停止并汇报；不得 stash、丢弃或覆盖上游克隆中的任何用户改动。
3. 若存在上次失败运行残留的 `sync/upstream-*` 临时分支，确认其不是 main 且无需要保留的人工改动后，可重置到 main 重新使用。不得删除 main 或任何用户分支。

## 第 1 步：检测更新

1. `git -C /Users/zxj/Developer/open-source/skills fetch origin`。
2. 基线 = manifest 的 `source_commit`；目标 = `git -C /Users/zxj/Developer/open-source/skills rev-parse origin/main`。
3. 两者相同：本周无更新。输出一行汇报（基线短 SHA、检查日期），不修改任何文件，不产生提交，任务结束。
4. 两者不同：确认基线提交在上游克隆中可达（`git cat-file -e <基线>^{commit}`），然后继续。

## 第 2 步：冻结新基线

1. 上游克隆执行 `git merge --ff-only origin/main`，使其 HEAD 等于目标提交且工作区干净。validate.py 要求源仓库 HEAD 等于 manifest 的冻结提交，这一步是验收的前提。只允许快进；快进失败则停止并汇报。
2. 记录目标完整 SHA 与 tree SHA（`git rev-parse HEAD` 与 `HEAD^{tree}`）。
3. 用 `git diff --name-status <基线>..<目标>` 取得完整路径变更清单，用 `git log --oneline <基线>..<目标>` 取得提交摘要，供翻译与汇报使用。
4. 在中文仓库从 main 创建临时分支 `sync/upstream-<目标短SHA>`，全部改动在该分支上进行。

## 第 3 步：翻译与结构同步

对变更清单逐路径处理，分类沿用 manifest 既有 entry 的 `method`；新路径按类型归类：

- Markdown 正文（SKILL.md、docs、README、ADR、changeset、.agents、.out-of-scope、GLOSSARY、SCOPE、CHANGELOG 等）：全文翻译。
- 含展示字段的 YAML/JSON（issue 表单、plugin.json、marketplace.json、package.json、agents/openai.yaml 等）：只翻译已登记的展示字段，字段范围见 manifest 的 `mutable_json_paths` 与 `mutable_yaml_paths`；新文件需把翻译的字段路径登记进去。id、类型、校验规则、机器标签、策略布尔值、工作流运行字符串一律不变。
- 脚本、Actions 工作流、代码、lockfile 及其他须按字节保留的文件：原样保留，从上游复制内容与可执行位。
- 删除的路径：从仓库与 manifest 同步移除。被移除的正式技能，其 docs 页面按 `.agents/writing-docs.md` 保留为归档页并登记 `archived_docs`。
- 重命名：按删除加新增处理；内容未变时沿用已校对译文。

翻译关键约束（细则以 glossary.md 与 source.md 为准）：

1. 术语采用 `docs/localization/glossary.md` 的采用形式。slug、调用名、命令、URL、frontmatter 键、代码标识、触发词、版本字符串保留原文。
2. 译文任何位置不得出现 em dash（U+2014）。需要时用逗号、冒号、句号、括号或连词重写句子。
3. 保持 Markdown 结构：标题层级、表格结构、围栏数量与语言不变。代码围栏默认原样；仅翻译其中自然语言部分时按既有惯例逐块登记。
4. 保留上游事实陈述，不把上游文档中的旧说法或自相矛盾改成"修正"。
5. 标题中保留英文 fragment 时补显式锚点并登记 `anchors.json`；保留英文的片段逐项登记 `english-retained.json` 并写明理由，audit.py 对未登记候选会直接失败。
6. `review.json` 为每个可翻译路径绑定源译 SHA-256；未变化文件继承旧校对记录，不得把继承描述为重新全文翻译。CHANGELOG 新增条目翻译后同步 `changelog-lines.json`。

结构一致性（细则以 CLAUDE.md 为准）：

1. 顶层 README 与分类 README：每个技能以技能名链接到 SKILL.md；正式分类按用户调用与模型调用分组，misc 与 in-progress 平铺。
2. `.claude-plugin/plugin.json` 的 skills 数组只含正式收录技能，与顶层 README、分类 README 一致；marketplace.json 同步。
3. engineering 与 productivity 的技能按 `.agents/writing-docs.md` 维护 `docs/<bucket>/<skill-name>.md` 四节文档页。
4. 技能新增、移除、重命名或流程位置变化时，重新阅读并更新 `ask-matt` 的 SKILL.md 路由图。
5. 调用策略按 `.agents/invocation.md` 核对（disable-model-invocation 与 openai.yaml 的 policy 一致）。
6. `.agents/install-block.md` 的安装命令逐字复制上游，只翻译命令周围的说明文字。
7. 复核 `localized_additions`：上游已修复的本地补充分支（如 chief-of-staff 索引行）应移除，其余保留。
8. 上游 package.json 版本变化时同步版本，并运行 `node scripts/sync-plugin-version.mjs`；changeset 的新增与落版移除与上游保持一致，新 changeset 翻译其说明文字。

更新本地化记录：

1. manifest：`source_commit`、`source_tree`、`previous_source_commit`（旧基线）、`snapshot_counts`、全部受影响 entry（source_blob、source_sha256、mode、method、status），新增本地化文件登记进 `additional_path_allowlist`。
2. 重写 `source.md` 的基线表与说明、`progress.md`、`validation.md` 为当前快照记录。版本变化时把旧 validation.md 存为 `validation-<旧版本>.md` 并登记 allowlist。
3. 创建或更新滚动对比页 `docs/localization/upstream-sync.md`：本次路径差分表、技能集合变化、版本与 changeset 状态。历史快照页（upstream-1.3.1.md 等）不改。
4. 不修改 `wiki/` 下任何页面，不修改 manifest `existing_files` 列出的两个保护文件。

## 第 4 步：验收（全部通过才允许交付）

从中文仓库根目录运行：

```sh
rtk proxy uv run --offline --isolated --no-project --with pyyaml --with markdown-it-py --with beautifulsoup4 python docs/localization/validate.py
rtk proxy uv run --offline --isolated --no-project --with pyyaml --with markdown-it-py --with beautifulsoup4 python docs/localization/audit.py
rtk proxy node scripts/sync-plugin-version.mjs --check
```

补充检查：

1. 对仓库内全部 `*.sh` 运行 `bash -n`。
2. em dash 扫描：`rg -n '\x{2014}'` 应无匹配。若匹配只出现在原样保留的上游字节中，保留字节并在 validation.md 记录例外，不得改动原样文件。
3. 修改过 plugin manifest 后运行 `claude plugin validate . --strict`。任务环境找不到 claude 可执行文件时，在 validation.md 如实记录未执行，不得伪造通过。
4. 技能有新增、移除或重命名时，按 CLAUDE.md 运行 `scripts/link-skills.sh` 重新链接本地 harness 技能目录。
5. 环境降级：rtk 不可用时去掉 `rtk proxy` 前缀运行同一命令；uv 离线缓存缺依赖时去掉 `--offline` 重试。两种降级都要在 validation.md 记录。

validate.py 与 audit.py 必须退出 0 且 errors 为空。失败时修复后重跑；无法修复则停止，保留临时分支，不进入交付。验收通过后把 manifest 各 entry 的 `status` 与 `validated_target_sha256` 及 validation.md 的结果补齐，再跑一次 validate.py 确认仍退出 0。

## 第 5 步：交付（直接推 main）

1. 在临时分支提交，提交信息用中文，例如 `同步上游 <短SHA>（版本 <新版本>）中文翻译`，版本未变时省略版本部分。提交信息末尾加：

   ```
   Co-Authored-By: Claude Code <noreply@anthropic.com>
   ```

2. `git fetch origin`，确认 origin/main 仍等于临时分支的起点。然后 `git checkout main && git merge --ff-only sync/upstream-<目标短SHA> && git push origin main`。
3. 快进失败或推送被拒绝：停止，不得 force push，不得改写历史，保留临时分支并汇报，等待人工处理。
4. 推送成功后删除临时分支（`git branch -d`）。

## 第 6 步：汇报

输出结构化摘要：

- 基线变化：旧 SHA 到新 SHA，版本变化，上游提交数。
- 内容变化：新增、修改、删除、重命名的路径数，技能集合变化（含正式收录变化）。
- 验收结果：各检查的通过或失败状态，降级与未执行项如实列出。
- 交付状态：已推送的 main 提交 SHA；或失败原因、当前所在分支与恢复建议。

无更新时只输出一行：上游无更新（基线短 SHA，检查日期）。

## 红线

1. 只写中文仓库。上游克隆只允许快进更新 main，不得向上游推送任何内容。
2. 不改动两个保护文件与 wiki/ 历史页面。
3. 不安装插件、不运行技能示例、不为验证内容访问外部 URL（git fetch 与 git push 除外）。
4. 验收未通过不得合并到 main；任何情况下不得 force push。
5. 不虚构上游不存在的内容，不修正上游事实陈述。
6. 任务必须可重复运行：成功后基线已前移，再次运行应走"无更新"分支；失败后重跑应能从前置检查重新开始。