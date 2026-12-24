---
layout: single
title: "全球 AI Agent 基础设施研究周报 · 第 27 期 · 硬规则不问模型，裁决落到参数、历史与签发者"
date: 2026-12-24 06:00:00 +0800
categories:
  - AI
tags:
  - AI Agent
  - Agent Infrastructure
  - Agent Harness
  - Agent Identity
  - MCP
  - Policy
bucket: agent-infra
excerpt: "2026-12-17 ~ 12-23：Google 给语义治理加了只看参数、不调用模型的 CEL 策略，AWS 写清了策略语言里「禁止优先、按会话历史计数」的机制；OpenAI Agents SDK 把按次审批带进稳定线，OpenClaw 可以关闭新的永久命令批准；AWS 把跨组织委托做成托管流程；LangSmith 自托管给出 ClickHouse 的下线流程，Graphiti 正式进入 1.0。"
header:
  overlay_image: /assets/images/posts/2026-12-24-agent-infra-cover.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
---
**本周的主线只有一句话：硬规则不再交给模型判断——能由参数、会话历史或令牌签发者确定的规则，交给确定性引擎先判；算不了的规则，也不再硬算，而是写明去处。**

上期的结论是「裁决落到每一次动作，拿不准就拒绝」。本周裁决的位置没有变，变的是每一次动作内部的处理顺序。Google 给语义治理加了 CEL 策略，只检查工具调用的参数，不调用模型，参数通过之后再由模型检查意图。AWS 在博客里写清了自家策略语言的机制：禁止优先于允许，速率限制按会话历史计数。MCP 的 Rust SDK 在无法确认令牌签发者时直接丢弃令牌。上期把「检查不了」的处理分成拒绝、交给人、放行三种，本周能看到更细的做法：评估出错就阻断，表达不了的规则单独列出并说明原因，注册表里拿不准的结论送进人工审核。

## 本期要点

### 1. 规则分成两层：确定性引擎先判，模型再判意图

Google Cloud 发布记录在太平洋时间 12-18 写明，语义治理新增 CEL 策略，目前是预览。一条策略只管一个 agent 的一个 MCP 工具，表达式可以读这次调用的参数和最近一轮用户文本。保存时按工具的参数 schema 做类型检查，执行时表达式为真就放行，为假就拒绝，评估出错则在执行模式下阻断调用。文档给了选型标准：参数值能决定的规则用 CEL，需要对含义、意图或上下文做判断的规则用自然语言策略。CEL 不判断用户意图，所以在 CEL 放行之后，默认仍由模型做一次意图匹配。

AWS 机器学习博客在 12-23 发文，以一组银行纠纷处理规则为例，说明 AgentCore 策略语言 Dogwood 是怎么工作的。「只有满足某条件才允许」这类要求会写成禁止，因为禁止优先于任何允许。「一小时内对同一账户最多尝试两次」按会话历史统计请求事件，被拒绝或失败的尝试也计入。六条示例规则里有两条没有生成策略：一条要求周末不许退款，而策略只能比较日历日与时刻，不能按星期几判断；另一条提到了工具参数里不存在的字段。这两条被单独保存并注明原因，可以改写、换一种控制方式，或者保留为人工流程。

Langfuse 的 AI 网关在同一周做了同样的分层。v4.101.0 让管理员按「服务器:工具」的通配规则决定谁能发现和调用哪些 MCP 工具，排除优先；v4.104.0 开始支持在 MCP 工具调用上再运行 guardrail。

### 2. OpenClaw 一周 5 个正式版：永久批准可以关闭，共享会话按人授权

OpenClaw 在窗口内发布了 5 个日期正式版（2026.12.14 到 2026.12.18）、1 个长期支持通道版本（v2026.11.34）和 6 个 beta。产品没有迁出、更名或归档。

2026.12.18 新增 `defaults.allowAlways`，设为 `false` 后不再接受新的永久命令批准，一次性批准和允许列表里的命令不受影响。它只停止新增，已有的授权继续有效。同一版本把共享会话里的工具放行交给会话创建者：参与者因为邀请范围被拦下时，创建者看完完整参数后可以选择「只允许这一次」或「本会话允许」，角色管理员可以选择「永久」。会话授权不随 fork 继承，也不覆盖同一轮里排队的工作。2026.12.16 起，工作目录变更后，之前的命令批准失效。

cron 的校验前移到保存的时候。2026.12.17 起，保存定时任务时会拒绝畸形的触发器，此前这些值会被静默保留。2026.12.18 起，会拒绝不可用的 agent ID，此前会被静默替换成主 agent。2026.12.18 起，只有 cron 权限不再能启动运行，还需要写权限。发布说明同时写了一项已知风险：没有启用命名角色时，部分定时作业可能以所有者权限运行。

升级有三处需要注意。2026.12.15 把 `agents.default` 改为 `agents.main`，需要运行 `openclaw doctor --fix` 迁移。2026.12.16 起，工作区的 `.env` 不再能设置 `GOOGLE_CLOUD_LOCATION`、`TMPDIR` 等变量，Vertex 请求可能因为缺少区域而失败。OpenClaw ID relay 要求协议版本 v3，需要先升级 relay，再升级原生客户端。长期支持通道的 v2026.11.34 是 11 月末的代码加安全修复，不包含 12 月的这些改动。

### 3. 审批进入检查点，令牌留在沙箱外

OpenAI Agents SDK Python v0.28.0（12-19）和 JS v0.24.0（12-18）把本地 MCP 工具调用的按次审批带进了稳定线。开启后，每一次本地 MCP 工具调用都需要单独审批，之前保存的批准不能用于这类调用。审批状态现在写进运行的检查点，旧版本的 worker 读不到，发布说明要求先升级全部 worker 再启用这项策略。上期这项能力还只在预发布版里。

Microsoft Foundry 的 Hosted Agents 文档在 12-22 更新，接入了名为 credential rules 的预览功能。开启后，沙箱里的代码向平台请求令牌时，拿到的是占位符。请求离开沙箱时，平台按主机、路径和方法检查目标：匹配规则就换成真实令牌转发，不匹配就不加令牌。代码用到的每个下游资源都要单独加规则。同一次更新还收窄了默认权限：agent 身份默认只能通过项目端点以 Responses API 调用模型，使用 Chat Completions 或账户级端点需要另外分配角色。

Claude Code 2.1.352（12-17）为自托管 runner 新增 `--hide-token-from-sandbox`，沙箱里的命令拿到的是会话令牌的替身。2.1.354（12-22）新增 `sandbox.filesystem.ask`，沙箱内命令打不开的路径，在用户逐条放行之前保持不可打开。

三家的做法不同，结果一致：沙箱里的代码读不到真实令牌，或者每次访问都要单独批准。

### 4. 信任开始要求可核验：委托有凭证归因，令牌绑定签发者，注册表持续核验

AWS 在 12-17 推出 IAM Cross Organization Delegation and Access。服务商发起一次访问请求，范围可以是一个账户、一个组织单元或整个组织。客户在一个页面上审阅每一项权限和截止日期，批准后由服务部署所需的角色。服务商一侧的每位工程师和 agent 拿到的是绑定自身身份的短期凭证，客户的 CloudTrail 为每个会话记录服务商、委托，以及访问者是人还是 agent，客户可以随时撤销。

MCP Rust SDK 3.16.0（12-18）与 3.17.0（12-22）把令牌与签发者绑定：调用方可以设定期望的授权服务器，无法确认时丢弃已保存的令牌；授权发生在另一个 origin 时，回调必须带上签发者。Python SDK 2.4.0（12-19）给令牌对象增加了签发者与客户端 ID 两个字段。Arcade 1.14.0 把「是否把终端用户的 OAuth access token 返回给应用」做成项目设置，新项目默认不返回。

MCP Registry 在 12-17 到 12-20 连发 8 个版本（v1.8.34 到 v1.8.41）。注册表每 8 小时对全部生产条目做一次带签名的扫描，检查 npm、NuGet、Cargo、PyPI、OCI、MCPB 六个生态里的包是否下架、被撤回或命中恶意软件记录，再对托管的 MCP 服务器做一次发现握手。每条发现都绑定到条目的具体修订。拿不准的结论——站点不可达、检查被跳过、网站安装说明里出现可疑的包名——只进入人工审核；管理员审批 10 分钟内过期，自动执行的开关全部关闭。

### 5. 自托管栈有一批破坏性升级：LangSmith 换存储，Graphiti 进入 1.0

LangSmith 自托管的变更记录在 12-17 列出多个 chart 版本，并给出 ClickHouse 的下线流程。新的存储组件 SmithDB 接管全部 trace 的读写。流程是四步：确认历史数据回填完成；关闭 ClickHouse 的查询开关，此后弃用的端点返回 HTTP 501；连续 7 天没有读请求之后，再按部署方式关闭并删除数据，任何一次读都会让 7 天重新计时。下线必须在 0.18 加 Helm 0.18.34 及以上完成，因为 0.19 不再支持 ClickHouse。

Langfuse v4.100.0 到 v4.104.0 连续五个版本把评测单位从单次调用扩展到会话：用空闲时间判断一个会话是否结束，把多条 trace 拼成会话转录，再让代码评测器在整段会话上运行。LangChain 发布的 Raven-1 读取整段 agent 轨迹，回答自然语言问题，并给出指向原文的证据位置。据 LangChain 披露，它的精度是 Opus 5.5 的 90%，成本低 450 倍；这些数字未经独立核实。

记忆层的隔离标识改为必填。Graphiti v1.0.1（12-17）正式进入 1.0，所有读写都必须给出非空的 `group_id`，旧版 0.32.x 只接收安全补丁。Cognee 1.6.16 要求通过 MCP 显式选择数据集时必须使用 UUID。OpenViking v0.5.10（12-21）把账号、任务等四类元数据统一到可插拔的存储后端，把开源 MCP 工具从 28 个减到 18 个，并在同一请求携带两种不同凭证时返回 401。SigNoz v0.156.0（12-18）默认关闭旧的查询 API 和 v1 通知渠道，指向内网地址的通知渠道默认不能再创建。

## 判不了的时候，规则去了哪里

要点 1 讲的是两层规则的分工，这里补上另一件事：确定性规则依赖什么样的输入。

CEL 策略执行时依据的是保存策略时的工具定义，不是服务器当前的 schema。工具的参数定义变了，策略可能报错，也可能放行得比预期更宽。CEL 的表达式里没有用户身份、租户或工具名的变量，也不能读会话历史，所以按租户限额、跨工具计数这两类规则目前写不进去。

AWS 的历史算子依赖网关记录的会话事件。「成功完成过某次调用」这类前置条件匹配的是完成事件，而网关只在强制模式下记录这类事件。在演练模式下，这样的前置条件匹配不到。

Google ADK Python 1.40.0（12-18）把同样的思路用在工具出网上。RestApiTool、OpenAPIToolset、APIHubToolset 等工具在发请求前校验目标主机与 IP，固定解析出的 IP，拒绝重定向，访问私网地址需要显式开启。同一版本把会话事件的反序列化限定到白名单。

接入确定性这一层之前，先要把三样东西做成结构化数据：工具的参数定义、会话内的事件记录、依赖的清单。

## 协议与网关：规范没有新版本，实现密集落地

MCP 规范本周没有新版本，规范仓库的 15 条提交都是文档与 CI。变化在 SDK。TypeScript SDK 2.6.0、Python SDK 2.4.0、Kotlin SDK 0.17.0 同周落地了 Events、Tasks、Skills、Extensions 等扩展。MCP 博客 12-17 宣布 Swift SDK 进入 Tier 1，Tier 1 的 SDK 承诺在新规范发布当天提供支持；下一篇规范计划在 2027-03-30。

几项升级会改变现有行为。Python SDK 2.4.0 最低要求 Python 3.11，自定义的令牌存储需要持久化两个新字段。TypeScript SDK 1.32.3 对压缩的请求体返回 415，事件存储的流 ID 也有变化，升级或回滚后客户端需要新建会话。C# SDK 2.5.0 移除了 .NET 8 与 .NET 9 的目标框架。

三项提案在窗口内有进展，都还没有合并：SEP-3602 要求受保护的 MCP 服务器端点使用 HTTPS，12-18 获得批准；SEP-3609 提议用 Host 校验替代 Origin 校验来防御 DNS rebinding；文件上传与下载的扩展 SEP-3635 在 12-22 有新的评论，作者列出了进入 Beta 之前还缺少的参考实现。

工具网关一侧，Composio CLI 0.6.9（12-21）在安装和升级时强制校验 SHA-256 与 TLS 证书，即使环境里关闭了 TLS 校验；SDK 0.36.0 允许在会话中途修改允许使用的工具集。Google Toolbox v1.21.0（12-18）接入 Secret Manager，并支持按允许列表文件过滤工具。A2A 没有新版本；OpenAI Agents SDK v0.29.0 新增 `A2AExecutor`，可以把本地 agent 暴露为 A2A 任务，发布说明写明鉴权与审批由应用自己负责。

## 身份与委托：草案在补委托链的命名与撤销回执

IETF 在窗口内出现多份相关草案，都还处于早期阶段。OAuth 工作组的 actor profile 第一版（12-18）统一了委托参与者在几种令牌里的表示方式。grant identifier 草案（12-22）把一次授权定义为「签发者加一个不透明的 ID」。撤销回执草案的第四版（12-19）让授权服务器对撤销请求返回签名回执，回执只证明收到了撤销请求，不证明令牌已经失效。WIMSE 工作组另有对下发给 agent 的指令签名的草案（12-18），以及跨运行时委托的互操作约定（12-22）。

OpenID Foundation 在 12-22 开始征集第二次 MCP 互操作活动的参与者，活动与 Gartner 合办。测试围绕三项标准：OAuth 提供发现与细粒度访问，Client ID Metadata 用来管理哪些 agent 可以获得访问，Enterprise Managed Authorization 让组织决定是否允许 agent 访问外部资源。本次新增一项，agent 可以用 SPIFFE 跨平台证明自己的身份。

Google Agent Identity for GKE 的正式可用条目记录在太平洋时间 12-16，无法确定是否落在本周之内，这里不作为本周事件。它的做法是给每个 Pod 签发短期证书，访问令牌与证书绑定，离开原 Pod 就不能用。

Databricks 在 12-17 到 12-19（页面日期）有三处更新。MCP 连接器的访问可以通过 Okta 的企业托管授权管理。MCP、模型和模型提供者服务可以挂起，挂起只阻止新请求，不改动权限和配置，适合在事故期间使用；账户级身份可以通过账户级 API 列出、挂起和恢复 MCP。公开泄露的凭证默认会被检测并吊销。

## 运行时与沙箱：不带 VPC 的持久化，更多沙箱修复

AWS 在 12-18 把 AgentCore Runtime 在 PUBLIC 网络模式下挂载 EFS 与 S3 Files 访问点的功能转为正式可用。运行时通过区域终端节点挂载，使用 TLS 与执行角色，不需要自建子网、安全组和挂载目标。访问点与运行时需要在同一个账户和区域。AgentCore Starter Toolkit 的仓库已在 12-11 归档，最终版本是 0.3.15，计划 2027-06-10 弃用，用户需要迁移到 AgentCore CLI 或 Python SDK；两者安装的命令都叫 `agentcore`，旧工具包会遮蔽新 CLI。

Claude Code 2.1.350 到 2.1.357 共 8 个版本，沙箱相关的新设置见要点 3，其余是修复：多个会话同时运行时沙箱命令在 Linux 上偶尔启动失败；Claude Code 被终止后，沙箱命令在 macOS 上继续运行；一个在 2.1.352 引入的回归会让无效的托管沙箱配置反而打开沙箱并拦截所有站点，2.1.354 已修复。

OpenAI Skydive 的 Windows 版在 12-18 上线，机制与 macOS 版相同，把整个桌面的实时视频流持续送给模型。OpenAI 的 API 更新记录在窗口内没有沙箱或计算机使用相关条目。

浏览器自动化方面，Stagehand 有 12 个 4.6.0-alpha 版本，新增了对网络请求的观测，没有稳定版。Browserbase、browser-use、agent-browser、E2B 本周没有新版本。Modal 与 Daytona 各有新版本，但没有公开的变更说明。

## 云厂商与国内：公告面偏静

AWS What's New 在窗口内有 83 条公告，没有 AgentCore 的新功能公告。AgentCore 只有 3 条文档级更新：挂载功能正式可用、Gateway 的 Web Search Tool 新增法兰克福与新加坡两个区域、Starter Toolkit 归档说明。AWS 机器学习博客在 12-19 介绍了 AgentCore Observability 的 agent 级成本可见性，这项功能在 re:Invent 2026 引入，目前是预览。它把估算成本归到 agent、会话、trace 和执行步骤，覆盖模型推理、运行时计算、Gateway、Memory、Browser、Code Interpreter 和在线评测。使用前需要启用 CloudWatch Transaction Search，并逐一打开运行时和每个 AgentCore 资源的追踪。估算基于公开定价，不含私有折扣，用于运营监控，不用于账单对账。

12-17，AWS WAF 的 IP 信誉列表加入了 ARTEX、Cairn、HexStrike 等 11 个攻击侧 agent 框架的基础设施地址，已启用该规则组的客户会自动阻断相关流量。

Microsoft Azure Updates 在窗口内有 6 条更新，都与 agent 无关；Agent 365 与 Message Center 的公开入口本周未能读取。

国内三家本周没有运行时、沙箱或浏览器级别的新发布。腾讯云在 12-21 公告，智能体开发平台 ADP 上的两个 DeepSeek Flash 模型将从 2027-01-22 00:00 起下线，平台为符合条件的用户自动切换到当时最新的 DeepSeek 模型，切换后按新模型的价格计费。非套餐用户需要在 2026-12-30 之后到控制台开启新模型的后付费开关。阿里云百炼在 12-17 有两条更新，分别是知识库的单次请求级参数覆盖和在线评测。火山方舟与扣子的更新日志本周未能读取。

<details>
<summary>本周无新版本的对象</summary>

Semantic Kernel、AutoGen、Dify、LangSmith 的云端变更记录、A2A、MCP 的 Java 与 Go SDK、E2B、Browserbase、browser-use、agent-browser、Mem0、Letta、Crawl4AI、Guardrails AI、NeMo Guardrails、W&B Weave、AgentOps 在窗口内没有可核的新版本。AgentOps 的最新版本发布于 2025-08-29，最新提交在 2026-06-25。
</details>

## 观测与评测：评测单位变成会话与轨迹

OTel GenAI 语义约定已经迁到独立仓库，本周合入两项口径。12-22 新增 `gen_ai.response.cached`：响应完全由缓存返回时，不再记录用量字段，避免缓存响应重复计入 token。12-23 的提交明确，agent span 上的 token 用量只统计这次调用自己发起的推理，不包含子 agent。自建追踪管道时，缓存命中的 span 如果还带着用量，成本面板会重复计费；按组织汇总成本时，要说明求和时包含哪些层级。

Opik 2.5.0 到 2.5.15 共 16 个版本。2.5.0 按语义约定 v0.1.0 把 21 种操作名映射到 span 字段；2.5.7 起开源版自带 MCP 服务器；2.5.12 开始按缓存写入的费率计算缓存写入 token 的成本；2.5.14 移除了成本中心的功能开关。Phoenix 23.1.0（12-19）要求每个 GraphQL 分页字段带有界的条数上限，并限制了评测模板能访问的内容。

需要升级时留意的还有两处。Braintrust 的 JS SDK 4.3.0 与 4.4.0 在窗口内发布，其变更记录提到超出查询速率限制的请求会继续执行并消耗额度。LangSmith 0.19.11rc1 把 MCP 核心工具集限制为只读工具，Raven-1 的问题有 500 token 的上限。

## 本周 vs 上周

上期是第 26 期（12-10 ~ 12-16）。

| 主线 | 上周（12-10 ~ 12-16） | 本周（12-17 ~ 12-23） | 走向 |
|---|---|---|---|
| 核心问题 | 每一次动作凭什么放行 | 每一次动作里，哪些规则不必交给模型 | 延续并加深：从逐次裁决到分层裁决 |
| 裁决方式 | 一步裁决：按次审批、运行前重检 | 确定性规则先判参数与历史，模型再判意图 | 规则分成两层 |
| 检查不了时 | 拒绝、交给人、放行 | 阻断、搁置并说明原因、交给人、丢弃凭证；放行有明确条件 | 去处写明 |
| Google 语义治理 | 自然语言策略正式可用 | 新增只判参数的 CEL 策略（预览） | 分层 |
| 审批与凭证 | 按次审批在预发布版；沙箱内读不到保存的登录 | 按次审批进入稳定线；沙箱内只拿到令牌占位符或替身 | 转入稳定线 |
| OpenClaw | 8 个正式版；cron 运行前重检 | 5 个正式版；永久批准可关闭；共享会话按人授权 | 延续 |
| MCP | 规范无新版本；Registry 连发 9 版 | 规范无新版本；Registry 连发 8 版；SDK 绑定签发者 | 延续：规范静、实现动 |
| 身份 | AWS 没有新公告；身份被用于查找规则 | AWS 把跨组织委托做成托管流程；令牌绑定签发者 | 新增委托与绑定 |
| 记忆 | 写入一致性与隔离边界 | 隔离标识必填；Graphiti 进入 1.0 | 延续并收紧 |
| 观测与评测 | 评测在线化，裁判模型化 | 评测单位变成会话与轨迹；LangSmith 更换存储 | 评测单位升级 |
| 国内云 | 腾讯云一条计费公告 | 腾讯云一条模型下线公告；运行时面无新发布 | 延续静默 |

![模块 × 厂商信号强度矩阵](/assets/images/posts/2026-12-24-agent-infra-fig1-matrix.png)

*图 1：8 个能力模块 × 7 列厂商的本周信号强度。0 = 窗内无公开信号或该列不适用，1 = 仅单一条目或仅背景，2 = 单一实质更新，3 = 结构性变化。评分为编辑判断，依据为本报告各模块的核对结果，用于横向比较，不是能力评分；「0」不等于「无能力」，只表示本周没有读到可核的公开动作，其中一部分受入口未能读取的影响。数据来源：本报告资料库母稿的模块状态表。*

两期连起来看：上期回答了「每一次动作由谁放行」，本期回答的是「放行之前，哪些判断可以不经过模型」。上期的一条建议需要补充：当时写的是「清理按命令文本缓存的审批决定」，本周审批状态进入了检查点，这条建议多了一个版本约束——启用新策略前先把所有 worker 升级到同一版本。还有一条建议要改写：上期建议「拿不准就拒绝」，本周的做法更细，拿不准的规则可以阻断，也可以搁置并写明原因，两种做法都有记录可查。共同的前提没有变：哪些规则交给模型、哪些不交给模型，仍由使用者自己决定。

## 对你意味着什么

**编辑建议，按优先级排序：**

1. **把现有规则按「谁来判」分成两列。** 参数值、金额、允许列表、格式、签发者能决定的放确定性一列；需要对含义或意图做判断的放模型一列。可以用 Google 文档的标准：参数值能决定的，不交给模型。
2. **先确认确定性规则能拿到结构化输入。** 工具没有参数定义，或者定义经常变化，按参数写的策略要么保存失败，要么在定义变化后放行得比预期宽。需要按会话历史判断的规则，要确认网关处在会记录完成事件的模式。
3. **给写不成策略的规则留一张清单。** 做法可以参照 AWS 博客里的工具：不生成策略，写明原因，改用其他控制方式或人工流程。一条能通过校验但执行的是另一件事的策略，比没有策略更危险。
4. **升级带审批状态的组件时先查版本约束。** 使用 OpenAI Agents SDK 的按次 MCP 审批前，先升级全部 worker。在 OpenClaw 里关闭永久批准前，先升级 Gateway 和每个执行主机。使用 OpenClaw 且依赖 Vertex 的部署，升级 2026.12.16 之前先检查工作区 `.env` 里的 `GOOGLE_CLOUD_LOCATION`。
5. **确认沙箱里的代码能读到哪些令牌。** Foundry 的 credential rules 和 Claude Code 的 `--hide-token-from-sandbox` 都是新选项。使用 Foundry 且通过 Chat Completions 调用模型的 Hosted Agent，需要给 agent 身份分配角色。
6. **自建 MCP 客户端时，把令牌绑定签发者列为必做项。** Rust SDK 与 Python SDK 本周都把这件事做成了默认字段或默认行为。
7. **自托管 LangSmith 的团队现在就排期。** 升级到 0.19 之前必须完成 ClickHouse 下线，其中包含连续 7 天无读请求的观察期。调用方是否都已迁到 v2 端点，只能靠调用方的报错发现。
8. **使用 Graphiti、OpenViking、SigNoz 的团队，升级前逐条核对破坏性变更。** Graphiti 1.0 要求 `group_id` 必填；OpenViking v0.5.10 需要迁移元数据存储并刷新 MCP 客户端的工具列表；SigNoz v0.156.0 之后需要为日志双写预留容量，指向内网地址的通知渠道需要重新配置。
9. **汇总成本之前先对齐 token 口径。** 缓存命中的响应不再记录用量，agent span 不包含子 agent 的用量，Langfuse 把推理 token 从输出 token 中单列。跨平台比较成本时，先确认各平台的口径。
10. **在腾讯云 ADP 上使用 DeepSeek Flash 系列模型的团队，记住两个日期。** 非套餐用户在 2026-12-30 之后需要开启新模型的后付费开关；2027-01-22 起旧模型下线，自动切换的目标不一定是公告推荐的版本，切换前需要做一次回归。

## 来源

- **AWS**：[What's New feed](https://aws.amazon.com/about-aws/whats-new/recent/feed/)｜[Cross Organization Delegation and Access](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/)｜[WAF 检测攻击侧 agent 框架](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/)｜[AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)｜[AgentCore Runtime 文件系统配置](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-filesystem-configurations.html)｜[Dogwood 策略博客](https://aws.amazon.com/blogs/machine-learning/author-dogwood-policies-in-your-coding-agent-for-amazon-bedrock-agentcore/)｜[Agent 级成本可见性](https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/)
- **Microsoft**：[Foundry Hosted Agents 概念](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)｜[Keep tokens out of the hosted agent sandbox](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/keep-tokens-out-of-hosted-agent-sandbox)
- **Google**：[Gemini Enterprise Agent Platform 发布记录](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes)｜[Configure CEL policies](https://docs.cloud.google.com/gemini/platform/govern/policies/configure-cel-policies)｜[About Agent Identity for GKE](https://docs.cloud.google.com/kubernetes-engine/security/about-agent-identity)｜[ADK Python releases](https://github.com/google/adk-python/releases.atom)
- **OpenAI / Anthropic**：[OpenAI Agents SDK Python releases](https://github.com/openai/openai-agents-python/releases.atom)｜[Meet Skydive](https://openai.com/index/meet-skydive/)｜[Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)｜[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)
- **OpenClaw**：[Releases](https://github.com/openclaw/openclaw/releases)｜[CHANGELOG 2026.12.18](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.18.md)｜[v2026.11.34](https://github.com/openclaw/openclaw/releases/tag/v2026.11.34)
- **身份标准组织**：[OpenID Foundation 新闻](https://openid.net/news/)｜[MCP 互操作活动征集](https://openid.net/call-for-participants-next-mcp-interop-event-with-gartner/)
- **MCP / 协议**：[MCP Registry releases](https://github.com/modelcontextprotocol/registry/releases.atom)｜[MCP Registry PR #2038](https://github.com/modelcontextprotocol/registry/pull/2038)｜[MCP Rust SDK releases](https://github.com/modelcontextprotocol/rust-sdk/releases.atom)｜[MCP Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases.atom)｜[MCP 博客：Swift SDK Tier 1](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)｜[IETF OAuth WG](https://datatracker.ietf.org/wg/oauth/documents/)｜[IETF WIMSE WG](https://datatracker.ietf.org/wg/wimse/documents/)
- **工具网关**：[Arcade release notes](https://releases.arcade.dev/preview/index.md)｜[Composio changelog](https://docs.composio.dev/reference/changelog)｜[Google Toolbox releases](https://github.com/googleapis/mcp-toolbox/releases.atom)｜[Databricks December release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/december)
- **记忆**：[OpenViking releases](https://github.com/volcengine/OpenViking/releases.atom)｜[Graphiti v1.0.1](https://github.com/getzep/graphiti/releases/tag/v1.0.1)｜[Cognee releases](https://github.com/topoteretes/cognee/releases.atom)
- **观测与评测**：[LangSmith ClickHouse 下线文档](https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse.md)｜[LangSmith 自托管 changelog](https://docs.langchain.com/langsmith/self-hosted-changelog.md)｜[Langfuse releases](https://github.com/langfuse/langfuse/releases.atom)｜[OTel GenAI 语义约定](https://github.com/open-telemetry/semantic-conventions-genai)｜[Raven-1](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories)｜[Phoenix releases](https://github.com/Arize-ai/phoenix/releases.atom)｜[Opik releases](https://github.com/comet-ml/opik/releases.atom)｜[SigNoz releases](https://github.com/SigNoz/signoz/releases.atom)
- **国内云**：[百炼产品动态](https://help.aliyun.com/zh/model-studio/product-overview/release-notes)｜[腾讯云公告 2632](https://cloud.tencent.com/announce/detail/2632)
