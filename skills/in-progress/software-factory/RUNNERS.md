<a id="runners"></a>

# 运行器

> 调研于 2026-10，不保证最新。用它建立方位感，再自行调研当前选项：产品、价格、限制和 beta 变化很快。

运行器是**一次性的**：每次运行在全新机器上开始，不留下任何东西。五种类型填充这个槽位。它们的区别主要在于谁拥有 agent 循环、谁拥有机器：

| 类型 | Agent 循环 | 机器 | 还填充 |
| --- | --- | --- | --- |
| CI 运行器 | 你的，在 CI 作业内 | CI 厂商的，或你的 | 编排器、可观测性平台 |
| MicroVM API | 你的，在编排器中或运行器上 | 提供商的 | 无 |
| 捆绑 agent 平台 | 厂商的 | 厂商的 | 部分编排器、可观测性平台 |
| 自带 worker | 厂商的 | 你的 | 部分编排器、可观测性平台 |
| 自有 VPS 或容器 | 你的 | 你的 | 无 |

运行器按运行选择：审查运行用廉价 CI 运行器、实现者运行用 microVM，是正常的设计。

<a id="ci-runners"></a>

## CI 运行器

每个 CI 作业一个全新 VM 或 pod，由 Git 托管平台自己的工作流引擎启动；agent CLI 是作业中的一个步骤。编排器用工作流触发器（issue、PR、定时计划、手动派发）启动运行，并发组让两次运行不落在同一张工单上。托管运行器天生一次性；自托管运行器通过临时模式达到同样效果，每个作业一个 pod，用完即删。成本按分钟计。

**何时选择**：Git 托管平台是 GitHub 或 GitLab，且每个触发器都是 Git 托管平台事件或时钟：工作流文件就是编排器，运行页面就是可观测性平台，一个产品填充三个槽位。

起点：
- [GitHub Actions](https://docs.github.com/en/actions/reference/limits)：全 GitHub 工厂的默认选择；[定价](https://docs.github.com/en/billing/reference/actions-runner-pricing)。
- [Claude Code GitHub Action](https://code.claude.com/docs/en/github-actions)：把 Claude Code 作为工作流步骤。
- [GitLab hosted runners](https://docs.gitlab.com/ci/runners/hosted_runners/linux/)：每个作业一个临时 VM。
- [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)：自托管，在用户的 Kubernetes 上每个作业一个临时 pod。

<a id="microvm-apis"></a>

## MicroVM API

一次 SDK 调用在大约一秒内创建隔离的 microVM（厂商称之为“沙箱”）；编排器向其中 exec 命令，或在其中启动 agent CLI。成本按 vCPU 和 RAM 的秒数计。编排器每次运行创建一个，结束时杀掉，并设置超时作为兜底。提供商还出售持久化（暂停/恢复、快照、驱动器）；工厂把它当缓存用，运行之间的记忆存放在工单跟踪器、Git 托管平台和编排器中。

**何时选择**：工厂有自己的编排器（服务器、队列），想要许多短生命周期、并行的运行，且不想管理机器。比较最大运行时长、并发上限，以及等待模型的时间是否计费：截至 2026-10，Vercel 只对活跃 CPU 计费，所以等待模型的时间在那里几乎免费。

起点：[E2B](https://e2b.dev/pricing)、[Daytona](https://www.daytona.io/pricing)、[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)、[Vercel Sandbox](https://vercel.com/docs/vercel-sandbox/pricing)。

<a id="bundled-agent-platforms"></a>

## 捆绑 agent 平台

自带运行器的托管编码 agent：厂商为每次运行配置全新 VM 或容器，在其中运行自己的 agent 循环，并推送分支或 PR。只有分支留下来。运行从 Git 托管平台或工单跟踪器中的 @ 提及或分配、聊天消息、定时计划或 HTTP 调用启动，所以平台填充了编排器的大部分；其会话记录视图填充可观测性平台。成本折算进席位或订阅，或按运行收费。

**何时选择**：用户想要最少的活动部件，且满意该厂商的 agent。确认其触发器覆盖用户的工单跟踪器。

起点：
- [Claude Code cloud](https://code.claude.com/docs/en/claude-code-on-the-web)，带[定时任务](https://code.claude.com/docs/en/routines)，支持 cron、API 和 GitHub 事件触发。
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)：API 优先；针对环境创建运行并流式传输事件。
- [Codex cloud](https://developers.openai.com/codex/cloud)：每个任务一个容器。
- [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)：把 issue 分配给 Copilot；其运行器是 GitHub Actions 运行器。

<a id="bring-your-own-worker"></a>

## 自带 worker

捆绑平台保留其 agent 循环和运行队列，但工具调用在用户托管的 worker 上执行。Worker 向厂商出站轮询，领取运行，执行，然后退出：与自托管 CI 运行器形态相同。一次性由用户负责：把 worker 跑在 Kubernetes 或 microVM API 下，让每次运行得到全新磁盘。成本是厂商的席位或用量加上用户的机器。

**何时选择**：用户想要捆绑 agent，但运行必须触及私有网络、把数据留在用户机器上，或使用定制硬件。

起点：[Claude Code self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)、[Cursor self-hosted pool](https://cursor.com/docs/cloud-agent/self-hosted-pool)、[Copilot coding agent on ARC](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)。

<a id="own-vps-or-containers"></a>

## 自有 VPS 或容器

用户租用或运行的机器，每次运行一个全新容器（或机器）：机器可以活几个月，容器只活一次运行。最大运行时长就是编排器设定的期限。一次性来自 `docker run --rm`、带 `ttlSecondsAfterFinished: 0` 的 Kubernetes Job，或结束时销毁的机器；每个缓存都放在下一次运行视为可选的路径上。成本是固定月费，或运行时按秒计。

**何时选择**：运行长、稳定或繁重，每小时成本占主导，或已有服务器托管编排器。

起点：[Fly Machines](https://docs.fly.io/machines/overview)（[定价](https://docs.fly.io/about/pricing)）、[Hetzner Cloud](https://www.hetzner.com/cloud/) 加 Docker、[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)。

<a id="researching-further"></a>

## 进一步调研

<a id="the-questions-that-decide-the-slot"></a>

### 决定槽位的问题

手里拿着工厂的运行，用这些问题核对每个候选：

1. **编排器如何启动它？** 工作流触发器、SDK 调用、@ 提及、HTTP 调用，或由 worker 领取的厂商队列。这符合设计已经指名的编排器吗？
2. **最大运行时长和并发上限是多少？** 找出默认超时和上限，按套餐层级，以及达到上限时会发生什么。拿它们对照设计中最长的运行和最繁忙的突发。
3. **成本形态是什么？** 按分钟、按 vCPU 和 RAM 的秒数、仅活跃 CPU、按运行、按席位，还是固定月费。等待模型的时间计费吗？模型令牌在价格内还是另计？
4. **一次性如何实现？** 默认全新、临时标志，还是编排器自行拆除。有哪些持久化功能，设计能把它们限制为缓存吗？
5. **运行能触及什么？** 私有网络访问、出站防火墙或允许清单、密钥如何到达运行器，还有谁能读取它们。
6. **它还填充哪些槽位？** 把它读取的触发器算作编排器覆盖，把它的运行页面或会话记录算作可观测性平台覆盖。

<a id="where-the-answers-live"></a>

### 答案在哪里

- 厂商的**限制或配额页**和**定价页**，优先于落地页。
- 创建调用的 **SDK 或 API 参考**：超时、生命周期和网络参数。
- **安全或网络文档**：防火墙、允许清单和密钥处理。
- **changelog 或发布说明**：beta、预览和 GA 状态，以及套餐门控（Team、Enterprise）。
- CI 运行器则看 Git 托管平台的**计费文档**。

<a id="what-goes-stale-fastest"></a>

### 什么最快过时

- **价格和免费额度。** 截至 2026-10，GitHub 曾宣布对自托管运行器按分钟收费，随后推迟。
- **beta、预览和抢先体验状态**，以及哪些套餐解锁功能。截至 2026-10，Claude Managed Agents 和 Claude Code self-hosted environments 都在 beta。
- 各层级的**默认超时和最大运行时长**。
- 捆绑平台的**触发器集成**：哪些工单跟踪器和聊天工具能启动运行。
- **启动时间**，那是厂商说法；重要就实测。

上面的类型特征（谁拥有循环、谁拥有机器、填充哪些槽位）变化缓慢；相信它们胜过这里的任何数字。