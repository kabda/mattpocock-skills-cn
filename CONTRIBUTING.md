<a id="contributing"></a>

# 贡献指南

每个 issue 都按 [`SCOPE.md`](./SCOPE.md) 中的门槛评判。先阅读它。

<a id="where-each-request-goes"></a>

## 每种请求去哪里

| 你有 | 去向 |
| --- | --- |
| 技能中的 bug | [缺陷 issue](https://github.com/mattpocock/skills/issues/new?template=bug.yml) |
| 对现有技能的修改 | [想法或反馈 issue](https://github.com/mattpocock/skills/issues/new?template=idea.yml) |
| 问题，或“该怎么做……？” | [Discussions: Q&A](https://github.com/mattpocock/skills/discussions/categories/q-a) |
| 新技能的想法，或想捐赠的技能 | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas) |
| 支持其他 harness 或 issue 跟踪器 | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas)，先阅读 [`.out-of-scope/`](./.out-of-scope) |

Pull request 仅向协作者开放，所以请改为在 issue 中描述修复。

<a id="issues-written-with-ai"></a>

## 用 AI 写的 issue

欢迎 agent 帮忙，但 issue 由你发布，所以由你负责：

- **一个 issue 一个问题。** 一次会话的多项发现就是多个 issue，否则就不提。
- **简短。** 一屏放不下就删减。
- **复现优先。** 展现问题的步骤放在任何分析之前。
- **不粘贴规格说明。** 不要完整提案、计划或重写的 `SKILL.md` 文件。描述问题；修复由我们来设计。
- **不是你自己项目的 issue。** 如果你的 agent 把你自己项目的规格说明或工单提交到这里，它找错了仓库。在你的项目中运行 `/setup-matt-pocock-skills`。