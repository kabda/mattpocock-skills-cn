<a id="git-hosts"></a>

# Git 托管平台

> 调研于 2026-10，不保证最新。用它建立方位感，再自行调研当前选项：产品、价格、限制和 beta 变化很快。

<a id="the-types"></a>

## 类型

<a id="all-in-one-platforms"></a>

### 一体化平台

Git 托管平台与工单跟踪器捆绑，CI 系统充当编排器，还有托管运行器，全部共享一个事件流和一套权限模型。一个产品填充 Git 托管平台、工单跟踪器、编排器和运行器，其 CI 运行页面往往也覆盖可观测性平台。每个 PR、审查、标签和检查事件既是 webhook 又是原生触发器，所以这种类型的触发器目录最丰富。

**何时选择**：工厂从小起步、代码已经存放在那里，或用户想要一张账单、一个登录。这就是 [SKILL.md](SKILL.md) 中的“全在 GitHub”设计。厂商还自带 agent，它们要么与用户的运行竞争，要么作为其中之一接入。

- [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)：默认选择；Issues、Actions、Apps 和最大的集成生态。
- [GitLab](https://about.gitlab.com/pricing/)：issue、merge request、CI/CD 和运行器集于一个产品，SaaS 或自管理。

<a id="suite-git-hosts"></a>

### 套件 Git 托管平台

作为更大套件中一个模块出售的 Git 托管平台，工单跟踪器是兄弟产品（Jira、Azure Boards），通过链接和 webhook 相连。跟踪器事件来自第二条事件流，所以编排器要合并两个事件来源。

**何时选择**：组织已经在运行该套件，其人类生活在 Jira 或 Azure Boards 中。工厂继承该跟踪器作为人类接口。

- [Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/)：Atlassian 的 Git 托管平台，与 Jira 和 Bitbucket Pipelines 配对。
- [Azure DevOps (Azure Repos)](https://learn.microsoft.com/en-us/azure/devops/integrate/concepts/rate-limits)：Repos、Boards、Pipelines 和 Entra 身份在一个组织中，因此填充全部四个槽位。
- [AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)：带 IAM 身份的裸 Git 托管平台；搭配外部跟踪器和 CI。

<a id="self-hosted-git-hosts"></a>

### 自托管 Git 托管平台

用户在自有基础设施上运行的 Git 托管平台，通常与编排器和运行器在同一网络。运维者设定速率限制，所以上限就是硬件。它填充的每个槽位，升级、备份和正常运行时间都由用户负责。

**何时选择**：代码必须留在本地或隔离网内，用户想要零席位成本，或 SaaS API 预算限制了繁忙的工厂。Forgejo 和 Gitea 适合小团队，捆绑 issue 加兼容 GitHub Actions 的 CI；GitLab 自管理和 GitHub Enterprise Server 适合组织，保留其 Apps 和服务账号。

- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：社区治理、轻量，带 Forgejo Actions。
- [Gitea](https://about.gitea.com/)：轻量，带 Gitea Actions；也有托管版出售。
- [GitLab self-managed](https://about.gitlab.com/install/) 和 [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest)：跑在用户自有基础设施上的完整平台。

<a id="review-first-and-decentralised-git-hosts"></a>

### 审查优先与去中心化 Git 托管平台

审查模型偏离分支加 PR 形态的 Git 托管平台：按提交的补丁集加投票标签，或跨用户运行节点联邦的仓库。多数工厂工具假定 PR，所以要预期自建更多胶水。在 Gerrit 中，自动检查运行以 bot 账号投 `Verified`，人类投 `Code-Review`。

**何时选择**：用户的团队已经这样审查，或看重联邦胜过生态。

- [Gerrit](https://www.gerritcodereview.com/)：带标签投票的补丁集审查；Android 和 Chromium 的模式。
- [Tangled](https://blog.tangled.org/ci/)：基于 AT Protocol 的 Git 托管，带堆叠 PR 和自带 CI 运行器。

<a id="agent-native-git-hosts"></a>

### Agent 原生 Git 托管平台

围绕 agent 作为主要作者构建的新 Git 托管平台：高提交吞吐量、以服务端读取代替克隆、按 agent 归属。整个类型都还早期（截至 2026-10），关卡和速率限制可能未公布：询问厂商。

**何时选择**：工厂对一个大仓库运行许多并发运行，克隆时间或 API 限制占主导。在单个仓库的镜像上试点一个，保留 GitHub 作为后备。

- [Cursor Origin](https://cursor.com/origin)：来自 Graphite 团队，带 GitHub 同步和签名的 PR、审查、推送 webhook。
- [GitLab next-gen SCM](https://about.gitlab.com/blog/gitlab-next-gen-scm/)：重建的 GitLab 后端，带免克隆 agent API。

<a id="git-storage-for-runs"></a>

### 供运行使用的 Git 存储

按千计创建的无头、API 优先 Git 仓库：分支、提交和 diff，没有 PR、审查或关卡。它们填充半个槽位，每次运行铸造短时效的按仓库令牌。

**何时选择**：运行需要廉价的按运行临时仓库或 fork（每张工单一个 fork、agent 的工作状态），而 PR 仍落在上述类型的完整 Git 托管平台上。

- [Cloudflare Artifacts](https://www.cloudflare.com/product/artifacts/)：Workers 上的 Git 兼容存储；每个任务 fork 一个基线。
- [Pierre code.storage](https://code.storage/docs)：白标 Git API，带临时分支。

<a id="researching-further"></a>

## 进一步调研

用这些问题核对每个候选：

1. **触发器**：哪些事件（PR 创建、推送、审查提交、加标签、检查完成）以 webhook 到达编排器，投递有签名吗？
2. **身份**：运行能以专用 bot 或应用身份行动吗？这让运行可归属，让自动审查运行能批准另一身份创建的 PR，并决定运行自己的推送是否触发下一次运行。
3. **关卡**：用户的套餐和仓库可见性下，必需检查、必需批准和分支保护可用吗，bot 能进绕过清单吗？
4. **速率限制**：每个运行器上的每次运行共享什么 API 预算，按什么单位（安装、令牌、用户、工作空间），如何扩展？
5. **填充的槽位**：同一产品覆盖工单跟踪器、编排器、运行器和可观测性平台中的哪些？

答案在一手来源中：REST API 和 webhook 参考、速率限制页、定价和套餐对比页、访问令牌或应用文档、changelog 或发布说明。

最快过时的：beta 和预览状态（整个 agent 原生和 Git 存储类型）、速率限制数字、哪个套餐解锁关卡，以及收购、关停和重开后的可用性。例如截至 2026-10，AWS CodeCommit 已重新对新客户开放，Bitbucket Data Center 只作为与 Cloud 的混合许可证出售。

<a id="durable-gotchas"></a>

## 持久的陷阱

设计依赖每条之前先核实它仍然成立。

- **GitHub `GITHUB_TOKEN` 终结链条。** 内置 Actions 令牌引发的事件不启动新的工作流运行（`workflow_dispatch` 和 `repository_dispatch` 除外），所以用它推送的运行会悄悄停掉下一次运行。从第一天起就给运行一个 GitHub App 身份。
- **关卡常在付费套餐后。** 截至 2026-10，GitHub 私有仓库的 ruleset 需要 Pro、Team 或 Enterprise，GitLab 批准规则需要 Premium，强制的 Bitbucket 合并检查需要 Premium。
- **速率限制按身份计，bot 类型会改变它们。** 截至 2026-10，GitHub App 安装获得每小时 5,000 次请求，`GITHUB_TOKEN` 是 1,000 次；Bitbucket 用户令牌保持基础速率，访问令牌可扩展；Azure DevOps 随访问级别提高 bot 预算。
- **套件跟踪器意味着两条事件流。** 编排器自行合并 Git 托管平台和工单跟踪器事件。