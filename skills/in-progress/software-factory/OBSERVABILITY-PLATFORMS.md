<a id="observability-platforms"></a>

# 可观测性平台

> 调研于 2026-10，不保证最新。用它建立方位感，再自行调研当前选项：产品、价格、限制和 beta 变化很快。

为填充可观测性平台槽位或决定刻意选“无”建立方位感。各类型按**人类需要看到运行内部的什么**划分：运行日志、agent 追踪（每次模型调用和工具调用作为一个 span），或该追踪与用户系统其余部分的联结。自托管与 SaaS 之分横切后三种类型。运行应当对平台看到的内容采取行动时，把平台变成工单来源：监控器提交工单，运行读取它。

<a id="how-runners-hook-in"></a>

## 运行器如何接入

每种类型通过五种钩子之一接收数据。填充槽位时，在产品旁边指明钩子。

- **Harness OTel**：agent harness 自行导出 OpenTelemetry。Claude Code 和 Claude Agent SDK 使用 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 加 `OTEL_*` 变量，提示词和工具输出需选择加入；Codex CLI 使用 `config.toml` 中的 `[otel]` 块。（[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/observability)、[Claude Code](https://code.claude.com/docs/en/monitoring-usage)、[Codex config](https://developers.openai.com/codex/config-advanced)）
- **平台推送**：模型平台替你发送追踪，例如 Claude Managed Agents 发送到 Claude Console 中设置的 OTLP 目标。（[Claude docs](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)）
- **SDK 包装**：运行器代码中的一次调用，例如 LangSmith 的 `configure_claude_agent_sdk()`。
- **钩子插件**：Claude Code 钩子在每次 Stop 时读取会话记录并发送，例如 Langfuse 的 Claude Code 插件。
- **网关**：运行器的模型 base URL 指向日志代理。运行器零代码，且只看到模型调用：harness 内部的工具调用保持不可见。

OpenTelemetry 是通用线路：harness OTel 和平台推送可落入任何 OTLP 后端。GenAI 语义约定（`invoke_agent`、`chat`、`execute_tool` span）仍在定型，预期 span 名称会漂移。（[OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans)）

<a id="type-1-none-the-runner-or-orchestrator-product-shows-enough"></a>

## 类型 1：无（运行器或编排器产品已展示足够）

**是什么**：人类在运行器或编排器已经展示的地方阅读每次运行：CI 运行页面、沙箱仪表盘、保存为运行工件的 agent 会话记录。无需构建钩子，与运行器一样自托管，成本随之捆绑。

**工厂何时选择**：每天运行不多、一个人盯着，问题是“它失败了吗，打印了什么？”多数工厂从这里起步，当需要跨运行搜索、按运行的令牌或成本汇总，或比运行器保留更久的留存时，再成长出去。

**起点**：[GitHub Actions run logs](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization)、[E2B sandbox logs and metrics](https://e2b.dev/docs)、[Daytona sandbox telemetry](https://www.daytona.io/docs/en/observability/otel-collection/)、[OpenAI Agents SDK traces](https://openai.github.io/openai-agents-python/tracing/)。沙箱产品常通过 OTLP 转发同一数据，这是通往类型 2 的路。

**核实**：各运行器产品的留存天数；有些沙箱保留极少（Daytona：3 天，截至 2026-10）。

<a id="type-2-llm-and-agent-tracing-platform"></a>

## 类型 2：LLM 与 agent 追踪平台

**是什么**：围绕 agent 追踪构建的后端：每次运行作为模型调用和工具调用的树，带令牌成本、提示词和会话，通常上面还有评估和数据集。

**工厂何时选择**：人类跨多次运行问“agent 为什么那样做？”；复盘运行或人类比较运行；令牌支出需要按运行汇总。自托管开源方案让会话记录留在内部。

**类型特征**：接受 harness OTel、SDK 包装或钩子插件，通常也接受平台推送。按量计费，agent 运行 span 密集（每次工具调用一个 span），所以按运行而非按请求做预算。

**起点**：[Langfuse](https://langfuse.com/pricing) 和 [Arize Phoenix](https://phoenix.arize.com)（开源、可自托管）、[LangSmith](https://www.langchain.com/pricing-langsmith)、[Braintrust](https://www.braintrust.dev/pricing)。

**核实**：免费层限制、计费单位（trace、span、unit 或 GB；Braintrust 于 2026-03 改为 GB）、哪个层级解锁自托管，以及当前所有权。

<a id="type-3-general-apm-and-logging-backend"></a>

## 类型 3：通用 APM 与日志后端

**是什么**：用户现有的可观测性栈（每个服务的日志、指标、分布式追踪），加上 agent 或 LLM 视图。

**工厂何时选择**：团队已经在为它付费；运行需要与应用自身追踪联结（Agent SDK 传播 `TRACEPARENT`，运行嵌套在调用者的追踪内）；或监控器工单来源已经从它读取。

**类型特征**：harness OTel 直接进厂商的 OTLP 端点。按 GB、事件或主机计价，工厂的量在既有账单上是舍入误差，在新账单上是意外。

**起点**：[Datadog Agent Observability](https://www.datadoghq.com/product/llm-observability/)、[Grafana Cloud](https://grafana.com/pricing/)、[Honeycomb](https://www.honeycomb.io/pricing)、[SigNoz](https://signoz.io/pricing/)（开源）。

**核实**：agent 视图是 GA 还是预览、哪些 harness 有设置指南、免费层额度。

<a id="type-4-llm-gateway-with-request-logging"></a>

## 类型 4：带请求日志的 LLM 网关

**是什么**：运行器与模型提供商之间的代理，记录每个请求和响应，旁边还有路由、密钥、预算和缓存。

**工厂何时选择**：用户想要按运行支出上限或许多运行器共用一个密钥库，日志随之而来；或 harness 没有自己的导出。它只看到模型调用，所以搭配类型 2 或 3 覆盖工具调用。

**起点**：[LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/logging)（开源，把日志转发到 Langfuse 或 OTel）、[Portkey](https://portkey.ai/pricing)。

**核实**：SaaS 的按请求定价，以及产品是否仍在积极开发（Helicone 在被收购后进入维护模式，截至 2026-10）。

<a id="researching-further"></a>

## 进一步调研

用决定这个槽位的问题核对每个候选：

1. **运行器或编排器已经展示足够了吗？** 把人类需要的（跨运行搜索、按运行成本、留存）与运行页面或沙箱仪表盘提供的对比。这里答“是”意味着刻意的“无”。
2. **agent harness 如何导出追踪？** 找出 harness 支持五种钩子中的哪些，再看产品接受哪些。确认工具调用以 span 到达，提示词和工具输出是否需要选择加入。
3. **可自托管吗？** 许可证、哪个层级允许、跑在什么上。会话记录必须留在内部时，这是决定性的。
4. **成本形态是什么？** 计费单位、免费层，以及按每次工具调用一个 span、乘以每天运行数估算的每次运行成本。
5. **留存多久？** 各层级保留的天数，对照运行出错时人类回溯多远。

**答案在哪里**：厂商定价页（单位、层级、留存）；厂商针对具体 harness 的集成文档；harness 自己的监控文档（导出什么、哪些标志是 beta）；OpenTelemetry GenAI 语义约定；产品仓库看许可证和发布活动；厂商 changelog 或博客看所有权变化。

**什么最快过时**：免费层限制和价格；beta 和预览标志（Claude Code 追踪导出、Console 平台推送、厂商 agent 视图）；所有权和维护状态；计费单位；留存天数；GenAI span 名称。