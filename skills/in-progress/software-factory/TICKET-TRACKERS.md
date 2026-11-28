<a id="ticket-trackers"></a>

# 工单跟踪器

> 调研于 2026-10，不保证最新。用它建立方位感，再自行调研当前选项：产品、价格、限制和 beta 变化很快。

工单跟踪器是工厂的人类接口。下面每种类型都是一个起点：阅读它是什么、工厂何时选择它，再对照[进一步调研](#researching-further)中的问题核对示例。

<a id="the-types"></a>

## 类型

<a id="1-git-host-tracker"></a>

### 1. Git 托管平台自带跟踪器

跟踪器内置于 Git 托管平台，工单、分支和 PR 共享一个产品、一套权限模型和一个身份。工厂规模小、团队已经生活在 Git 托管平台上，或仓库公开时，选择它。这就是“全在 GitHub”设计：Git 托管平台的 CI 无需胶水即可填充编排器槽位。标签是可靠的路由器，因为状态存放在单独的看板上。外部开发者在代码所在处提交工单；非开发者需要账号，所以反馈按钮通过 API 提交。自托管 Git 托管平台自带跟踪器。

- [GitHub Issues](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents)：默认选择；可分配给 Copilot、Claude 和 Codex 等 agent。
- [GitLab Issues](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)：由工作项触发的 Duo Agent Platform 流程。
- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：自托管，兼容 Actions。

待核实：哪些分配给 agent 的功能仍在预览、哪些套餐包含它们；原生 agent 读取后续评论还是只读分配时的工单（截至 2026-10，Copilot 只读分配时的工单）。

<a id="2-agent-native-dev-tracker"></a>

### 2. Agent 原生开发跟踪器

面向软件团队的独立 SaaS 跟踪器，把 agent 视为一等受理人，提供 agent API 和自带编码 agent。产品、支持或设计人员安排工作、团队已经在那里工作，或想要完善的分流与规划视图时，工厂选择它。这就是“Linear 工单”设计。状态和工作流是一等公民，所以“移到 Ready”是干净的触发器。Agent 以应用用户身份出现，由人类委派工作，运行可以把进度流式写入工单。这里的原生 agent 是所有类型中最深入的，因此也能部分填充编排器和运行器槽位。

- [Linear](https://linear.app/developers/agents)：最贴合 agent 形态的跟踪器。
- [Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/)：状态触发的 agent；适合已在 Atlassian 上的组织。
- [Shortcut](https://www.shortcut.com/help/integrations/using-ai-agents)：分配故事，或在评论中提及 agent。
- [YouTrack](https://www.jetbrains.com/youtrack/)：工作流即代码；可自托管。

待核实：agent API 状态（截至 2026-10，Linear 的仍是开发者预览）；原生 agent 运行如何计量计价；agent 席位成本；agent webhook 的确认时限；哪个套餐解锁面向客户的表单；自托管版本的停止维护日期。

<a id="3-open-source-dev-tracker"></a>

### 3. 开源开发跟踪器

可以跑在自有基础设施上的 Linear 风格跟踪器，旁边还有云版本。数据必须留在内部（隔离网、受监管），或用户想一边购买一边阅读和修补跟踪器源码时，工厂选择它。按状态、标签和自定义属性路由，与类型 2 大体相同；原生 agent 更年轻。

- [Plane](https://developers.plane.so/dev-tools/agents/overview)：类 Linear；每个应用有 bot 用户；agent 在评论中回复。
- [Huly](https://github.com/hcengineering/huly-selfhost)：一体化工作空间，与 GitHub 双向同步；运维栈较重。
- [OpenProject](https://www.openproject.org/)：成熟的经典项目管理。

待核实：agent 功能状态（截至 2026-10，Plane 的仍是 beta）；哪个版本带访客角色和收录表单；许可证；自托管栈的运维成本。

<a id="4-general-work-tool"></a>

### 4. 通用工作工具

数据库或任务列表兼作跟踪器的工作管理或文档工具。服务于已经在那里的非工程团队，或工单主要是内容、运营或研究而非代码时，工厂选择它。表单是强项：任何有链接的人都能提交工单。路由靠灵活的数据库属性，所以每个工厂都发明自己的模式。开发者上下文（diff、PR）在 Git 托管平台上，一次点击可达。仅 SaaS。

- [Notion](https://www.notion.com/help/custom-agents)：数据库即跟踪器；agent 在数据库变化时触发。
- [Asana](https://asana.com/product/ai/ai-teammates)：AI Teammates 承接分配的任务。
- [ClickUp](https://clickup.com/brain/cloud-agents)：Cloud Agents 在任务线程中返回 PR。
- [Trello](https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/)：看板和列表；webhook 加 Butler 自动化。

待核实：webhook 延迟和粒度（截至 2026-10，Notion 批量发送内容更新，晚到一两分钟）；哪个套餐包含 agent。

<a id="5-repo-native-tracker"></a>

### 5. 仓库原生跟踪器

工单作为文件存放在仓库中（JSONL、Markdown），agent 通过 CLI 或 MCP 服务器编辑，像代码一样合并。一个开发者在本地驱动 agent、想把计划放进 git 时，或作为真实跟踪器旁运行的工作记忆时，工厂选择它。推送到 Git 托管平台是唯一的触发器，所以编排器对文件做 diff 找出变化。身份就是 Git 托管平台的身份。外部提交是一个提交或 PR，是所有类型中最弱的，所以一旦有其他人提交工单，工厂就升级到 Git 托管平台自带跟踪器。

- [Beads](https://github.com/steveyegge/beads)：带依赖跟踪的 JSONL，运行可以挑选下一张解除阻塞的工单。
- [Backlog.md](https://github.com/MrLesk/Backlog.md)：带看板视图和 MCP 服务器的 Markdown 任务。

<a id="6-build-your-own"></a>

### 6. 自建

工厂自己的应用把工单存放在自己的数据库中，通常与编排器并排。这就是“自建跟踪器”设计。跟踪器*本身就是*产品（内部平台、面向客户的支持工厂），或没有现成模型合适时，工厂选择它。触发器变成函数调用；下面问题中的每个特性都变成要编写和维护的代码，这正是本技能倾向购买的原因。带 webhook 的 [Airtable](https://airtable.com/developers/web/api/webhooks-overview) 基地是半成品的中间方案。

<a id="researching-further"></a>

## 进一步调研

用这些问题核对每个候选。它们决定槽位：

- **触发器**：哪些工单变化（创建、加标签、状态移动、分配、评论、提及）发出编排器能变成运行的 webhook 或事件？多快、多细？
- **路由**：运行能读取哪些标签、状态或字段来知道自己的类别（探索、实现、返工）？
- **线程**：人类能在评论中回复 agent 吗，该回复会触发下一次运行吗？
- **身份**：有 API 加 bot 身份吗，让运行以自身身份行动，人类能分清 agent 和同事？Bot 占席位吗？
- **原生 agent**：工单能直接分配给 agent 吗？哪些 agent、哪个套餐、如何计量？它读什么：分配时的工单，还是整个线程？
- **外部提交**：工单来源或客户如何创建工单：表单、邮件、聊天、API？哪个套餐解锁？
- **托管**：仅 SaaS，还是可自托管，采用什么许可证？

答案在一手来源中：API 和 webhook 参考（事件列表、载荷、投递与重试规则）、agent 或应用开发者文档、定价页和套餐对比表、changelog 或发布说明。优先于博客文章和对比网站。

最容易过时的排前面：agent 功能及其预览或 beta 状态、agent 计量和积分价格、套餐对 agent 和表单的门控、速率限制，以及自托管版本的收购、关停和停止维护日期。Webhook 事件列表和路由模型变化缓慢。

<a id="durable-gotchas"></a>

## 持久的陷阱

依赖每条之前先核实它仍然成立：

- **GitHub 的 `GITHUB_TOKEN` 陷阱**：用默认 `GITHUB_TOKEN` 做出的改变不触发新的工作流运行。通过给工单加标签或评论来触发下一次运行的运行，要用 GitHub App 令牌行动。
- **分配时上下文**：有些原生 agent 只在分配时读工单，所以后续上下文写在 PR 上。
- **Agent webhook 期望快速确认**：编排器立即确认，之后再启动运行。
- **通用工作工具的批量 webhook** 晚到；需要即时运行的工厂改为在属性变化时触发，或选择其他类型。