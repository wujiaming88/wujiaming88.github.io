---
layout: single
title: "全球 AI Agent 基础设施研究周报 · 第 24 期 · Agent 拿到身份，裁决移到身外"
date: 2026-12-03 06:00:00 +0800
categories:
  - AI
tags:
  - AI Agent
  - Agent Infrastructure
  - Agent Harness
  - Agent Identity
  - MCP
  - Runtime
bucket: agent-infra
excerpt: "2026-11-26 ~ 12-02：AWS 给每个 agent 发身份（IAM workload identity），并把裁决搬进规则引擎、策略引擎、注册表与沙箱；OpenClaw 改成准入式授权并开出 LTS 通道；OpenAI SDK 根命名空间默认跑 Codex。"
header:
  overlay_image: /assets/images/posts/2026-12-03-agent-infra-cover.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
---
**本周的主线只有一句话：Agent 先拿到自己的身份，裁决再搬到 agent 之外。**

上周四家云厂把 agent 的流量交给了企业既有的网关与身份目录，却没有回答一个前提：门怎么知道眼前是哪一个 agent。本周 AWS 补上了这一环——身份由平台做证明、以 SPIFFE 标准出网、被策略引擎、注册表、规则引擎和沙箱同时引用。同一周，OpenClaw 把授权改成「准入时校验一次」，OpenAI Agents SDK 把 Codex 引擎放到包的根命名空间，AWS 的 re:Invent 批次把运行时、成本、评测与控制面一次铺满。

## 本期要点

### 1. AWS 给每个 agent 发身份，并把裁决搬到 agent 之外

IAM 的「agent and workload identity」（预览）让每个 agent、服务或自动化流程拥有可验证的身份。它不是让 agent 自己声明，而是由运行它的平台替它作证：EKS 上报集群、命名空间、service account 与 pod，AgentCore 上报 runtime 名称、版本与会话 ID，STS 校验后把身份附加到 role session 上。官方文档把分工写得很直白——角色决定这个工作负载能做什么，身份说明是哪个工作负载在用这个角色。对外可以签发 SPIFFE 标准的 JWT 或 X.509 证书，不存任何长期密钥。

身份是给裁决用的。AWS Greenlight（预览）用自动推理把企业的政策和规程编成确定性规则，找出规则之间的缺口和可能让 agent 做出非预期动作的权限组合，客户批准后在 agent 之外逐个动作检查——官方的说法是「即使 agent 做出错误决定」。AgentCore policy 接入五家第三方护栏并转为正式可用，检测由厂商返回、最终放行或拒绝由客户自己的策略决定，检查拿不到结果就按拒绝处理。Agent Registry 的 fleet view 让每条 agent 记录显示它的身份和成本，管理员可以对失控的 agent 一键隔离，终止运行中的会话并拒绝新会话。

身份和凭证被刻意拆开。目标系统能验 JWT，就用出站身份联邦；只认 OAuth 或 API key，就用 IAM Credential Broker 代为获取和保管；跑在开发机或沙箱里的 agent，用开源的 Credential Daemon 按名取短时凭证，长期密钥不进 agent 的环境。

### 2. OpenClaw 一周五个正式版，把授权改成「准入时校验一次」

OpenClaw 在窗口内发了五个正式版加四个 beta。2026.12.1 有 3,184 个 PR，最值得注意的不是新功能，而是授权模型：约三十处改动统一成「请求开始时校验一次运行时与会话权限，让进行中的流、工具调用和模型选择干净地跑完，撤销只对后续请求生效」。保留的约束是排队的、计划的、重放的、恢复的请求启动时仍须持有创建时的授权，防止被降级为只读的用户启动写、管理或定时任务。

上周建立的「欠付结果台账」本周继续推进：进行中的子 agent 完成结果和所有权跨 Gateway 重启保留，被中断的定时任务仍归调度器所有；cron 在默认 8 个并发之上可以随空闲内存扩到 16，并按模型提供方退避。另一个容易被忽略的版本是 v2026.10.34：一条只发核心包和 Gateway 镜像的「extended-stable」通道补丁，官方称它等同于 LTS——一个开源 harness 第一次显式分出长期支持通道。

### 3. Harness 变成了可替换的引擎

OpenAI Agents SDK v1.0.0-alpha.3 把内嵌的 Codex 引擎放到包的根命名空间：`from openai_agents import Agent, Runner` 现在默认跑的是与 Codex CLI 相同的 agent loop，原来手写的 Python loop 搬到 `openai_agents.classic`，没有 `agents` 别名，也不上 PyPI。保存的会话不会自动迁移——对现有用户，v1 不是升级，是换运行时。

同一周还有三件事指向同一个方向。Anthropic 把 Claude Managed Agents 放到 Bedrock 上（预览）：agent loop 和会话历史在 Bedrock 一侧，bash 和文件工具跑在客户账号的 AgentCore Runtime 里，每个会话一个容器，只有 IAM role 能调用；文档同时写明，tool runner 直接以操作系统用户执行命令，**命令外没有沙箱**。Strands 的仓库更名为 `harness-sdk`，harness 和 SDK 分成两个包并首发 Rust 版本；OpenClaw 12.1 在模型下拉框里可以直接选 OpenClaw 或 Codex harness。模型厂商、harness 厂商和宿主云，第一次成了三个可以独立选择的变量。

Claude Code 2.1.333 与 2.1.334 给 mods（插件内的 JS 扩展）补齐了控制面原语：可以否决会话的加载事件，文件和状态写入支持 compare-and-set，工具可以声明只读、并发安全或破坏性等 trait；一批内建功能被改写成插件，`/plugin` 里能看到组织设置锁定了哪些。OpenAI SDK 0.26.2 则修了一个可恢复 harness 特有的漏洞：审批默认值变化后，之前被拒绝的工具调用可能被重新执行。

### 4. AgentCore Runtime 把「会话容器」做成可拼装件

AWS 在三天里给会话容器补了四个开关。x86_64 架构（11-30）让依赖 x86 原生二进制的 agent 不用再交叉编译，代价是架构创建后不可变，默认仍是 ARM64。Strands Box（12-02，预览）在每个会话的 microVM 里再套一层沙箱，用 Dogwood 策略语言检查每个文件路径、命令、HTTP 请求和 MCP 工具调用，默认拒绝，工具凭证由 gateway 注入、agent 不持有。EFS 和 S3 Files（11-30，预览）让没有 VPC 的 agent 也能挂载共享文件系统，默认关闭、按 IAM 授权、限同区域。AgentCore payments（11-30）把支付做成运行时原语：买家的批准由平台签名保存，agent 改不了，官方建议只给 agent 创建和跟踪支付的权限，动钱的操作放到单独的结账后端。

上周因窗口截止只能作背景的 Lambda MicroVM 编排，本周复核后确认落在窗口内（11-26 04:00）：durable functions 把每个 MicroVM 任务当作一个可检查点、可重试的持久操作，镜像里的 worker library 负责收任务、发心跳、报结果，workflow 最长一年，目前是开发者预览。

### 5. Agent 成本有了三层口径，评测进了发布门禁

CloudWatch Omni（12-01）把 agent 成本从 span 里读出来：每个模型调用的 token 用量乘以公开价目表，在 span 到达时写入，按 agent、模型、会话或任意属性分组，达到美元阈值就告警。文档说得很清楚，这是价目表估算，不是账单；采样丢掉的 span 不计成本，两套 instrumentation 都记 span 会重复计费。AgentCore Observability 把同样的估算分解到模型推理、计算、内存、gateway 和工具，按会话、trace、span 下钻；Billing 侧的 AI Cost Dashboard 则按账号、区域、服务、模型和 IAM principal 给出实际账单，AI budgets 可以按组织或账号设置，阻断新支出目前只在 Bedrock 账号级可用。同一天，AgentCore Evaluations 把内置评估器降价 10 倍、自定义评估器降价 3 倍，CloudWatch Omni 的 agent experiments 可以用一条命令接进 CI，在发布前给新版本 pass 或 fail。

## 身份之外：凭证、标准与工具链

上期留了一个问题：治理点搬出来之后，凭什么定位到具体 agent。本周的答案是身份，配套的是凭证的三层分工和裁决位置的下沉。Amazon Bedrock Gateway（限定预览）在模型入口同时做了三件事：接 Okta、Entra ID 或 IAM，按用户和组控制能访问哪些模型，设日、周、月的美元预算，每条请求连同调用方、模型和成本落到客户自己的 S3。Agent Registry 的 entitlement-based discovery（预览）按调用方属性决定返回哪些已批准的工具记录，发现入口也成为授权点。

标准侧仍在草案阶段。IETF OAuth 工作组窗口内有四条个人草案更新，其中两条是新的：actor profile 统一「委托方」在各类令牌里的表示；flow labels 给工具标注「会带来不可信内容」或「会对外界动手」，并规定委托链被污染后哪些约束仍然适用。草案里有一句话值得记住：委托令牌约束了 agent 持有多少权限，却完全没有说明 agent 读过什么。

护栏本周开始有状态。Bedrock Guardrails 的 stateful guardrails（限定预览）让应用随请求发送系统提示和此前的对话轮次，由 Guardrails 选取相关上下文，用来发现跨轮展开或藏在工具结果里的攻击，以及违背会话既定安全原则的工具调用。Langfuse v4.89.0 把 AI Gateway 的 guardrails 推到正式可用，Lakera 同时出现在 AWS 与 Langfuse 两侧。MCP Registry 在 11-27 到 11-28 连发五个版本，全部是发布面的加固：限制记录大小和元数据大小、校验 OIDC claim 类型、拒绝指向回环或私网地址的远程 URL。MCP 规范本身没有新修订，A2A 也没有发版。

工具链的安全债还在到期。AWS 安全公告 2026-206 给 Language Servers for AWS 修了五个 CVE，其中两个是 MCP 同意机制的失效：同意指纹没有覆盖合并进启动配置的全部环境变量和 header，以及检查时接受了配置指纹或工作区二者之一而非两者都要。它和 IETF 关心的「agent 读到了什么」是同一个威胁面。

## 运行时与沙箱：会话长出了自己的控制面

会话不再只是 agent 的附属资源。Foundry 的 Session compute（预览接口）给每个会话一个独立的计算实例，暴露启动、日志流和生命周期策略接口，idle 超时可以在 120 到 14,400 秒之间调整，但覆盖值不会持久化到会话，停止再恢复后要重设；出口策略接口只返回姿态摘要和规则数量，不返回规则明细。Vercel Sandbox 新增会话生命周期 webhook：`started`、`expiring`（默认在超时前 1 分钟发出）、`stopped`，停止事件带着 CPU 活跃时长和网络传输量，续命与计量不再靠轮询。Amazon WorkSpaces 的预览让 agent 跑在用户云桌面内的沙箱里，模型与连接器凭证不存放在桌面上。

浏览器层的两个稳定版上期都差几个小时落在窗口外，本周成为正式条目。Stagehand 4.5.0 把 `getByRole`、`getByText` 和链式定位写进扩展协议（Protocol 3.2.0），角色与名称取自 Chromium 的可访问性树，可以穿过 iframe 和 shadow DOM，不是 SDK 侧的补丁。agent-browser 0.45.0 新增 Firefox 引擎，走 WebDriver BiDi 而不是 CDP，同一套 CLI 和 MCP 接口在两个浏览器协议上复用，还能附着到已运行的 Firefox 实例。browser-use 连发三版：`rotate_proxy()` 在不换会话的前提下换出口 IP，每个站点最多一次；prompt caching 补齐了 OpenRouter 和 Bedrock 路由，此前这些路由每一步都在重复计费整段 prompt。

国内三家本周没有可写的运行时条目：火山方舟的公告分区停在 202610，阿里云百炼的发布记录窗口内为空，腾讯云只有 ADP 的欠费停服和旧模型下线两条公告。

## 记忆与上下文：上下文成为账号内的资源

AWS Context 转为正式可用（12-01），做的是和「记忆」不同的一件事：不存会话记忆，存业务语义。Agent Context 是一个有 ARN 的顶层资源，由连接、本体和策展策略组成；它只索引元数据和文档，不搬数据，需要数据本身时直接查询源系统；每一个变更——包括 agent 的反馈——都是一个 changeset，由策展策略决定自动应用、人工审核还是丢弃。任何 agent 都可以通过 MCP 工具查询它，Quick 的管理员填入 ARN 即可对所有 agentic 交互生效。对企业的含义是数据字典、指标层和本体第一次有了托管资源形态，可以被多个 agent 复用；正式可用的区域目前只有三个。

开源记忆库在补多节点共享状态。OpenViking v0.5.7 把上期只覆盖三类 store 的 PostgreSQL 化推到 Compile 运行历史、QueueFS、用量与审计日志，新增「多轨迹结构化证据提炼经验记忆」；上期点名的写工具默认值问题仍然没有修正证据。Cognee v1.6.11 换了本地 embedding 的默认模型，旧数据集必须重新嵌入，BROAD 检索器改用 512 MB 的内存 store 并把重活移出事件循环。

## 本周 vs 上周

| 主线 | 上周（第 23 期，11-19~11-25） | 本周（11-26~12-02） | 走向 |
|---|---|---|---|
| 核心问题 | agent 出网之后，在哪一层被拦 | 门凭什么认出是哪一个 agent | 从「门在哪」到「门凭什么认人」 |
| 身份 | role session 加一段传播上下文 | IAM workload identity，角色与身份分离 | 新出现：身份成为独立原语 |
| 裁决位置 | WAF、APIM、Agent Gateway、Azure Policy | Greenlight、AgentCore policy、Strands Box、Agent Registry | 延续并加深：从网关扩到规则引擎与沙箱 |
| 撤销 | 运行中会话保持旧策略，发新版本才生效 | 一键隔离可终止会话；harness 层撤销只对后续请求生效 | 更强，也更明确：撤销不是中断 |
| Harness | 重启后还剩什么（台账、检查点） | 准入式授权、harness 可替换、LTS 通道 | 从恢复语义到授权语义 |
| 成本 | 成本控制嵌进请求路径 | 三层口径（span 估算、会话下钻、账单）加评测进 CI | 从预算闸门到可归集的成本树 |
| 协议 | 规范静默，注册表补扫描 | 规范静默，注册表补发布面上限 | 延续 |
| 观测 | OTel 落地首个版本，三个 major 迁移 | 护栏有状态化，run 终态语义细化 | 从迁移到语义 |
| 主场 | Microsoft（Ignite） | AWS（re:Invent）；Microsoft 与 Google 公开渠道静默 | 换了厂商 |
| 国内云 | 文档在窗内、公告没动 | 公告与文档都没动 | 延续，更冷 |

![模块 × 厂商信号强度矩阵](/assets/images/posts/2026-12-03-agent-infra-fig1-matrix.png)

*图 1：8 个能力模块 × 6 家厂商的本周信号强度。0 = 窗内无公开信号，1 = 仅单一条目或仅背景，2 = 单一实质更新，3 = 结构性变化。评分为编辑判断，依据为本报告各模块状态表，用于横向比较，不是能力评分；「0」不等于「无能力」，只表示本周没有可核的公开动作。数据来源：本报告母稿 §1–§8 状态表。*

上周的答案是「把边界放到 agent 外面」，本周的答案是「先给 agent 一个身份，再把裁决放到外面」。两期连起来读：出网先过门，过门先亮证。共同的前提没有变——身份的粒度、规则的内容、撤销的时点，仍然由客户自己决定。

## 对你意味着什么

**编辑建议，按优先级排序：**

1. **把「agent 身份」列进架构图，而不只是「agent 用的 role」。** 多个 agent 共用一个 role 时，CloudTrail 与策略层面终于能区分到具体 agent。AWS 的身份、Greenlight、Credential Broker 都还是预览，先在一个非关键 agent 上验证 attestation、策略引用和出组织即丢的边界。
2. **在 runbook 里写清「撤销不等于中断」。** OpenClaw 的准入式授权、OpenAI SDK 的审批默认值漂移修复、Foundry 上期的旧策略保持，三家一致：已经启动的运行不会被权限变更打断。需要中断，就调用隔离接口；需要防越权，就在准入时把授权快照下来。
3. **选 SDK 之前先选 harness。** OpenAI Agents SDK 的 v1 默认运行 Codex 引擎且会话不迁移，Claude Managed Agents 落在 Bedrock 上但命令外没有沙箱，OpenClaw 让 harness 出现在模型下拉框里。评估表要拆成模型厂商、harness 厂商、宿主云三列，并单独回答「工具在哪跑、命令有没有沙箱」。
4. **给 agent 成本选一套数，并说明它是估算还是账单。** CloudWatch Omni 的 agent cost 是 span 上的价目表估算，只覆盖 Bedrock 模型，采样丢 span 不计；Billing 的 AI Cost Dashboard 是实际账单，阻断目前只在 Bedrock 账号级。做 chargeback 之前先确定用哪一套，并检查是否同时开了两套 instrumentation。
5. **让评测进 CI。** CloudWatch Omni 的 agent experiments 支持「上次通过的用例这次失败即判 run 失败」，AgentCore Evaluations 同周大幅降价；把评测从离线跑分改成发布门禁的成本门槛本周明显降低。
6. **评估沙箱时分层看。** Strands Box 把策略检查放到文件、命令、HTTP 和 MCP 调用这一层，但它依赖策略语言且本周仍处预览；窗口结束后次日 AWS 公布了它的 macOS 逃逸修正，生产采用前等修正后的版本。Lambda MicroVM 编排、EFS 与 S3 Files 的免 VPC 挂载同样都是预览。
7. **升级前核对默认值。** OpenClaw 12.1 移除 GBrain 捆绑适配器、`setup --baseline` 不再写 starter 文件、网页结果不再截到 20,000 字符；Cognee 换默认 embedding 模型；Claude Code compaction 不再重附文件并调整自动压缩阈值；Strands harness 把后台任务管理改为默认开启。这些大多不打破坏性标记。

## 来源

- **AWS**：[What's New feed](https://aws.amazon.com/about-aws/whats-new/recent/feed/)｜[IAM agent and workload identity](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)｜[身份文档](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)｜[EKS](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)｜[Credential Broker](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)｜[Credential Daemon](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/)｜[Greenlight](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview)｜[TIP](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-simplifies-tip-iam-analytics-and-storage/)｜[AgentCore policy 第三方护栏](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)｜[Agent Registry fleet view](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)｜[Bedrock Gateway](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)｜[harness connections](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/)｜[Runtime x86](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/)｜[Strands Box](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)｜[S3 Files 挂载](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)｜[payments](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/)｜[Lambda MicroVM](https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-microvm/)｜[Claude Managed Agents on Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)｜[AWS Context](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)｜[CloudWatch Omni](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/)｜[Agent cost 文档](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-agent-cost.html)｜[AgentCore 成本可见性](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)｜[AI cost governance](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/)｜[stateful guardrails](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)｜[AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)｜[News Blog：more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)｜[安全博客](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/)｜[安全公告 2026-206](https://aws.amazon.com/security/security-bulletins/rss/2026-206-aws/)
- **OpenClaw**：[Releases](https://github.com/openclaw/openclaw/releases.atom)｜[2026.12.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1)｜[v2026.10.34](https://github.com/openclaw/openclaw/releases/tag/v2026.10.34)｜[CHANGELOG 2026.12.1](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.1.md)
- **Anthropic / OpenAI**：[Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)｜[Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)｜[OpenAI Agents SDK alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3)
- **框架 / 运行时**：[Strands harness-sdk](https://github.com/strands-agents/harness-sdk/releases)｜[pydantic-ai](https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0)｜[LangGraph](https://github.com/langchain-ai/langgraph/releases.atom)｜[ADK Java](https://github.com/google/adk-java/releases/tag/v1.16.0)｜[Durable Execution SDK JS](https://github.com/aws/aws-durable-execution-sdk-js/releases.atom)｜[Foundry Hosted Agents](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)｜[Vercel Sandbox webhooks](https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks)
- **沙箱 / 浏览器**：[Stagehand](https://github.com/browserbase/stagehand/releases.atom)｜[agent-browser](https://github.com/vercel-labs/agent-browser/releases.atom)｜[browser-use](https://github.com/browser-use/browser-use/releases.atom)｜[E2B](https://github.com/e2b-dev/E2B/releases.atom)｜[Browserbase](https://www.browserbase.com/changelog)
- **协议 / 身份**：[MCP Registry](https://github.com/modelcontextprotocol/registry/releases.atom)｜[MCP 规范](https://github.com/modelcontextprotocol/modelcontextprotocol/releases.atom)｜[A2A](https://github.com/a2aproject/A2A/releases.atom)｜[Composio](https://docs.composio.dev/docs/changelog.md)｜[Nango](https://github.com/NangoHQ/nango/releases.atom)｜[IETF OAuth WG](https://datatracker.ietf.org/wg/oauth/documents/)
- **记忆 / 观测**：[OpenViking](https://github.com/volcengine/OpenViking/releases.atom)｜[Cognee](https://github.com/topoteretes/cognee/releases.atom)｜[Firecrawl](https://www.firecrawl.dev/changelog)｜[Crawl4AI](https://github.com/unclecode/crawl4ai/releases.atom)｜[Langfuse](https://github.com/langfuse/langfuse/releases.atom)｜[Phoenix](https://github.com/Arize-ai/phoenix/releases.atom)｜[LangSmith](https://docs.langchain.com/langsmith/changelog.md)｜[OTel GenAI](https://github.com/open-telemetry/semantic-conventions-genai/commits/main.atom)｜[NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails/releases.atom)｜[Guardrails AI](https://github.com/guardrails-ai/guardrails/commits/main.atom)
- **国内云**：[百炼发布记录](https://help.aliyun.com/zh/model-studio/application-release-notes)｜[火山产品动态](https://docs.volcengine.com/docs/82379/1159177)｜[腾讯云公告](https://cloud.tencent.com/announce)
