---
layout: single
title: "全球 AI Agent 基础设施研究周报 · 第 26 期 · 裁决落到每次动作，拿不准就拒绝"
date: 2026-12-17 06:00:00 +0800
categories:
  - AI
tags:
  - AI Agent
  - Agent Infrastructure
  - Agent Harness
  - Agent Identity
  - MCP
  - Sandbox
bucket: agent-infra
excerpt: "2026-12-10 ~ 12-16：OpenAI Agents SDK 把命令审批改成按次，OpenClaw 让 cron 在每次运行前重检权限并拒绝无法完整解析的命令，Google 语义治理策略转为正式可用；Claude API 开始拒绝限定网络云沙箱里的部分调用；OpenClaw 的 LTS 基线换到 11 月。"
header:
  overlay_image: /assets/images/posts/2026-12-17-agent-infra-cover.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
---
**本周的主线只有一句话：裁决落到了每一次动作上——一次授权只管一次动作，拿不准就拒绝，自动裁决先演练再上线。**

上期的结论是「Agent 先拿到身份，裁决再搬到 agent 之外」。本周没有出现新的裁决位置，变化发生在同一个位置的粒度上：多家厂商在同一周把授权的粒度切小到了单次动作：审批按次计算，定时任务每次运行前重检，每一次工具调用逐个裁决。这个方向并不整齐。有的实现拿不准就拒绝，有的把判断交给人，有的会直接放行不认识的格式。对企业来说，本周最实际的工作是写清每种入口的撤销何时生效、清理缓存的审批决定、核对升级后的默认值。

## 本期要点

### 1. 授权只管一次动作，缓存的决定不再可靠

OpenAI Agents SDK Python v1.0.0-alpha.7（12-15 发布，仍是预发布版）把命令审批改成了按次。审批只覆盖一次启动；重试可以复用同一个 `call_id` 和命令文本，但会得到新的 `approval_id`。原文要求应用删除任何按命令文本或 call ID 复用决定的缓存，并提醒审批处理器：无法确认沙箱范围时就拒绝，SDK 自己也会在无法确定范围时拒绝启动。同一版本开始校验 MCP 工具的输出：声明了输出 schema 的结果先检查大小，再检查内容，不符合就报错。原文提醒，被拒绝的结果可能已经执行过，重试前要确认有没有副作用。

OpenClaw 2026.12.9（12-12）把 cron、保存的脚本、重启的 stream 和延迟工作的权限检查，从准入时改为每次启动前重检发起人的当前权限；发起人被降权的自动化会在下一次启动时失败。2026.12.12（12-15）起，无法完整解析的 shell 命令会被拒绝，`full` 模式下也一样。超过 131,072 个 UTF-16 代码单元或嵌套超过两层 shell 包装的命令，需要拆分或写进脚本。批准某个程序，不再连带批准通过 `npx` 或 `pnpm exec` 运行它。

Claude Code 2.1.347（12-15）让 `Bash(rm *)` 一类放行规则不再覆盖经 `xargs` 运行的同名命令。Microsoft Agent Framework python-1.28.0（12-16）把父 agent 的审批状态与被它当作工具调用的子 agent 隔开。四家的改动封的是同一类缺口：授权在准入时算一次，就覆盖不到重试、定时任务、间接执行和 agent 之间的调用。

### 2. Google 的语义治理策略转为正式可用，在 agent 之外逐个裁决工具调用

Google Cloud 发布记录在太平洋时间 12-11 写明，语义治理策略正式可用，策略引擎的使用从这一版开始计费。规则用自然语言写，不翻译成策略语言。执行点是 Agent Gateway，它拦截 agent 与模型之间、agent 与工具之间的通信。模型给出响应之后，策略引擎逐个检查响应里拟议的工具调用，对照用户提示、对话历史和企业写的约束，给出放行或拒绝；拒绝时把该工具调用从模型响应中移除，并返回带理由的拒绝。用户意图检查默认开启，意图与约束都通过才放行。

新规则可以先演练。引擎级的演练模式只记录裁决、不拦截，但开启后所有策略都不拦截。保存策略时还会做冲突检查：与同一 agent 的其他策略冲突，保存会失败并返回引用冲突原文的解释，每次检查按一次 Gemini 请求计费。接入有一个前提：agent 部署时必须同时设置 agent 身份和 Agent Gateway，两项都不能事后修改，不满足的 agent 要重新部署。上期讲的是 agent 拿到身份，本周身份有了新的用途：Gateway 按 agent 的身份找到适用于它的规则。

文档也写明了不覆盖的范围。字段畸形、无法可靠检查时，系统在强制模式下拒绝。但不符合受支持格式的响应会绕过语义检查直接通过，系统不支持流式的模型响应，原始的 MCP 流量也不被评估。评估这项能力之前，要先确认自己的 agent 响应在受支持的格式里。

### 3. OpenClaw 一周 8 个正式版，LTS 基线换到 11 月，新增一项默认开启的后台成本

OpenClaw 在窗口内发布了 8 个正式版，其中 2026.12.9 有 1,745 个 PR，2026.12.12 有 1,278 个。产品没有迁出、更名或归档。v2026.11.33（12-14）是 LTS 通道的新版本，基线从 10 月末换成了 11 月末。它带回的不只是修复，还有 12 月上中旬进入主线的三项权限变化：限制谁可以停止无归属的工作、HTTP 工具调用先等待工具策略、需要沙箱的会话不再放到配对设备上。LTS 不是旧版本，行为上会跟着前移。

几项默认值变了。从 2026.12.11 起，`openclaw pairing approve` 默认只授予私信权限，要让对方成为 owner 必须加 `--owner`。2026.12.12 起，空闲压缩默认开启：最近一次请求不少于 150,000 tokens 的长对话，会在用户离开时自动生成摘要并把要点写入记忆。原文提示，即使用户不再回来，这部分模型调用也会产生费用。

升级时有两处不可逆。2026.12.9 移除了一批旧的压缩设置和插件导出，需要运行 `openclaw doctor --fix` 迁移，而这些配置修改不会因为回滚代码而自动撤销。2026.12.13 起，调用 `portal.session.open` 必须同时带 `sessionKey` 和 `environmentId`；不支持策略检查的旧 worker 从 2026.12.12 起无法启动受影响的对话，需要与 Gateway 一起升级。

### 4. 沙箱能连出去，不再等于调用会被接受

Claude Platform 发布记录在 12-15 写明，Claude API 开始拒绝来自 Claude Managed Agents 限定网络云沙箱的更多调用，例如带有另一个组织 API key 或 token 的调用，错误会分阶段到达。是否被拒绝取决于调用做什么，以及 key 属于哪个组织。文档举的例子是：删除记忆库时，任何组织的 key 都会失败；读取会话时，只有其他组织的 key 会失败。同一公司的第二个组织也算「其他组织」。被列出的调用返回 400、403 或 404，文档建议把这类调用移出沙箱。

同一周，Claude Code 2.1.341（12-10）把沙箱内的命令改为默认读不到保存的 SSH、云及类似登录。需要时可以用 `sandbox.filesystem.allowRead` 放行单个路径，或把 `sandbox.credentials.preset` 设为 `"none"` 全部放行。Google ADK Java 2.0.0 的容器执行器默认在新建的加固容器里运行，没有网络，根文件系统只读，并限制了内存、进程数和运行时长。Dify 1.21.0 在 `DIFY_AGENT_API_TOKEN` 没有配置时，让 Agent 控制面的受保护路由返回 503，此前是放行。

这些改动分别发生在服务方、客户端和框架层，说的是同一件事：沙箱的边界不再只由网络规则决定，还取决于执行环境里有哪些凭证，以及被调用的一方是否接受这次调用。

### 5. 计算机使用的执行面向两端拉开

OpenAI Skydive（12-14）把执行面放到了用户自己的电脑上。ChatGPT 的 macOS 桌面应用不再使用「截图、行动、再截图」的循环，而是把整个桌面的实时视频流持续送给模型，语音也作为音频 token 流进入模型。发消息、永久删除文件这类操作之前会暂停几秒请求确认，用户输入优先于 agent 的输出。原文称速度比现有的 computer use 快 10 倍以上，OSWorld 2.1 上每任务约 2 分钟，此前约 11 分钟；这些是 OpenAI 自述的数字，未经独立核实。原文没有说明沙箱、凭证和会话机制，Windows 版本只写了「即将推出」。

另一端是把执行面收进托管沙箱。Perplexity Agent API（12-10）让 agent 可以使用运行在自己沙箱里的 Chromium。模型读到的是页面的 accessibility tree 文本视图，重新读取只返回变化的部分，浏览器费用包含在沙箱价格里。Modal 在 12-14 推出 Windows Sandboxes 的测试版，每个沙箱是一台 Windows Server 2025 的 microVM，自带 1920×1080 的桌面，截图和鼠标键盘库可以直接使用，还可以从内存快照快速恢复。

三种设计对应三种边界。执行面在用户电脑上时，隔离和审计取决于端点；执行面在托管沙箱里时，由平台执行边界。Vercel 在 12-15 介绍了另一条路径：提议中的 WebMCP 让网页把功能注册为工具，agent 直接调用，不必去点界面。

## 在 agent 之外裁决：Google 补上了逐次检查，注册表补上了演练

Google 本周还有两条与控制面有关的更新。API hub 开始登记 AI agent，可以上传 A2A 的 agent card，也可以通过两个内置插件从 AWS Bedrock AgentCore 和 Azure AI Foundry 自动发现 agent。这是预览功能，发现是只读的，默认每 6 小时同步一次元数据，不会调用 agent，也不会向 AWS 或 Azure 写回任何内容。Security Command Center 的 External Exposure 新增了两类发现：暴露的 serverless Agent Runtime 和暴露的 MCP server，新激活的实例默认开启。这两条的发布记录日期是太平洋时间 12-11 和 12-10。

MCP 规范和 A2A 本周都没有新版本，改动只在文档和集成清单。MCP Registry 在 12-11 到 12-15 连发九个版本，重点是审核流程：扫描器产出的报告带签名，注册表据此生成审核裁决的提案，先在预览模式里与签名的预览逐条对账，再进入生产扫描。这和 Google 的演练模式是同一种做法，自动裁决先证明自己的判断符合预期，再获得拦截的权限。

AWS 本周最接近控制面的公开动作是 Ops Agent for FinOps 的预览版更新（12-15）。它可以从管理账号或委托管理员账号为一个组织建一个 agent，对成员账号的成本数据、CloudWatch 指标和 CloudTrail 活动只有只读权限，对外的动作只有创建 Jira 工单和发送 Slack 通知。它可以接入通用的 AWS Ops Agent，回答遵循所连接的 FinOps agent 的权限。这里的批准点设在授权自动化的时刻，自动创建工单不经过逐单审批。

工具接入的位置在往 harness 的会话生命周期里走。Composio CLI 0.6.7（12-14）新增了由 CLI 登记和拥有的 agent hooks，可以在会话启动和每次提交提示时触发，并提供面向 Claude Code 和 Codex 的托管安装。同一版本把登录改成了需要核对确认码，并停止向 PostHog 发送遥测。Nango 在 v0.72.10（12-15）给工具调用加了去重键，agent 一侧重试时，下游不会重复执行。AgentCore Gateway 在 12-16 增加了跳过列举时失败的 MCP 服务器的选项，默认行为没有变。

## 运行时：换代之后的补参数期，两种计费口径

AWS 在窗口内只给 AgentCore Runtime 补了一个参数：`agentcore add runtime` 可以选择 ARM64 或 x86_64，默认 ARM64，创建后不能更改。它服务于 12-08 起成为新建 runtime 默认版本的 V2，那是上一个未刊窗口的事项。Microsoft 可核实的只有 Foundry Hosted Agents 文档的更新日期和 Agent Framework 的拆包。Foundry Hosted Agents 的运行模型是每个会话一个 VM 隔离沙箱，空闲超时默认 15 分钟，范围是 2 到 240 分钟，超时后回收算力并保留会话的文件系统。

计费口径是选型时更容易被忽略的差异。Foundry 按每个活跃会话分配的 CPU 和内存计费，而不是按实际使用量；AgentCore Runtime V2 按 agent 的实际使用量计费。高并发、低利用率的 agent 在前一种口径下成本会被放大。

AWS 把 Lambda MicroVM 从 agent 运行时推广到了 CodeBuild：每次构建独占一个 MicroVM，支持 Docker，最长 8 小时。Google 把 Vertex AI 的服务并入了 Gemini platform，Agent Engine 的发布记录改挂在 Gemini Enterprise Agent Platform 名下，并新增了预览版的环境评测：在客户自己项目内的隔离容器里评测 agent 的多步任务。按旧产品名订阅发布记录的读者，会发现 Google 的运行时「安静」了一部分，原因是改了名字。

国内三家在本窗口内没有运行时、沙箱或浏览器级别的新发布记录。腾讯云在 12-14 公告，智能体开发平台 ADP 的知识库内置向量模型将从 12-28 20:00 起开始计费，价格为每百万 tokens 0.5 元，或按套餐以 500 PU 结算。阿里云百炼的最新条目是 12-09，火山方舟的更新公告到 11 月，都不在本窗口内。扣子的更新日志本次未能读取。

## 身份：接到企业已有的目录

AWS 本周有两条与身份有关的更新，都不是 agent 专属功能。Quick 的 trusted identity propagation 扩展到了 IAM 联邦用户：用户经 Quick 查询 Redshift、Athena 连接器或 Bedrock 的托管知识库时，请求会带上该用户的身份，Lake Formation 的表级和列级权限按这个用户执行。IAM Identity Center 的一个实例现在最多可以连接 3 个外部身份提供商。分析型 agent 接入企业已有的目录时，不必再为逐用户权限另建一套身份源；代价是要逐个数据源配置，跨账号访问不在覆盖范围内。

上期的主角——AWS 的 agent 身份、Greenlight 和凭证代理——在本窗口内没有新的公开披露。Claude Code 分三步把企业身份做成了登录入口：2.1.341 的 `customHeadersHelper` 可以为模型请求附加短时 token；2.1.345 把 Workforce Identity 和 Microsoft Entra ID 登录加进 `/login`；2.1.347 允许管理员在托管设置里配置 `inferenceIdpOidc`，用户直接经企业身份提供商登录，不再需要 `apiKeyHelper` 脚本。

另一面是 agent 作为攻击方。AWS Network Firewall 的托管规则组在 12-15 加入了 ARTEX、Cairn、HexStrike 等 11 个攻击侧 agent 框架的入侵指标，已启用该规则组的防火墙会自动阻断与相关基础设施的往来流量。它依据的是基础设施指标，不覆盖使用自有基础设施的攻击 agent。IETF 有两条个人草案更新：flow labels 的第三版把「是否读过不可信内容」写进令牌，并在执行点不支持时拒绝令牌；Intent Token 的第五版用一份记录用户意图的令牌换取短时的下游令牌。两者都不是工作组文档。

## 记忆与上下文：写入一致性和隔离边界

AWS 在 12-11 以 Apache-2.0 许可开源了 NeptuneMemory。它是一个 MCP 记忆服务器，用 Neptune Analytics 做图存储，用 S3 Vectors 做向量索引。每次图变更都会记录是哪个 agent、在哪个会话、什么时候做的；生产环境会拦截没有限定范围的删除和修改，写入时自动脱敏凭证；所有变更同步写入本地日志，图丢失时可以重放重建。使用它需要 Neptune Analytics 和 Bedrock 模型的访问权限，最小配置约每小时 0.48 美元，这是 AWS 给出的数字。

三家开源记忆库在同一周把隔离写进了接口。OpenViking v0.5.9（12-14）给文件写入加了条件写：调用方带上读到的版本号，不匹配时返回 409，两个 agent 同时写同一份记忆时，后写的不再静默覆盖。它的备份与恢复现在只允许账号内唯一的管理员。Graphiti 1.0.0rc1（12-10）把 `group_id` 改为所有读写必填，57 个方法迁入了新的命名空间，这是候选版本，正式版在窗口结束后才发布。Cognee v1.6.14（12-16）修复了一组 URL 抓取时的服务端请求伪造问题，并拒绝归属未知的会话写入。Mem0 连续第五周没有新版本。

## 观测与评测：评测搬到线上，裁判成为组件

Arize Phoenix 23.0.0（12-12）把在线评测做成了主版本。每个项目可以添加 LLM、代码或 decision 三种评测器，各自带过滤器、采样率与等待时间；数据到达时即按设置运行，评测器在服务端用服务端持有的模型密钥执行。并发默认 50，评测日志默认保留 7 天。升级时要注意：自托管的大库在 PostgreSQL 上有两条迁移会阻塞写入，需要安排维护窗口。

裁判本身正在成为一个组件。Grafana Labs 在 12-10 发布了开放权重的 Gavel-1 系列，它读取 agent 对话，判断 agent 是否完成了用户的要求，由团队设置阈值决定哪些会话转给人处理。SigNoz 发布了一份对比 7 家观测厂商 MCP 服务器的基准，据 SigNoz 披露，各家的得分差距明显；这是 SigNoz 自办的基准，各厂商各跑了一轮。

这一周还有几项升级前需要核对的变化。Braintrust 0.57.0 修复了 remote evals devserver 的一个认证缺陷，运行 0.2.5 到 0.56.0 版本的 devserver 需要升级并重启。LangSmith 新增了 `annotation-queues:export` 权限，用 Terraform 或 API 管理角色的用户需要显式加入，否则会失去注释队列的 CSV 导出。Langfuse v4.99.0 的 AI Gateway 增加了 MCP 代理，目前只在预览环境，它只接受无状态的 2026-07-28 协议版本。AWS Cost Categories 可以按 Bedrock 的模型、模型提供商、推理类型和功能来分配成本，这是账单维度的归集，不是按 agent 或按调用链的归因。

## 本周 vs 上周

上期是第 24 期（11-26 ~ 12-02）。第 25 期（12-03 ~ 12-09）因研究中断未能刊出，那一周的事项不计入本周。

| 主线 | 上周（第 24 期，11-26 ~ 12-02） | 本周（12-10 ~ 12-16） | 走向 |
|---|---|---|---|
| 核心问题 | 门凭什么认出是哪一个 agent | 认出 agent 之后，每一次动作凭什么放行 | 从身份到动作 |
| 裁决位置 | Greenlight、AgentCore policy、Strands Box、Agent Registry | Google 语义治理、OpenClaw 的 worker 策略、Claude API 的沙箱限制 | 延续并加深：位置不变，粒度更细 |
| 授权时效 | OpenClaw 准入时校验一次，撤销只对后续请求生效 | cron 每次运行前重检；OpenAI SDK 审批按次 | 修订：按入口区分 |
| 身份 | AWS 给每个 agent 发身份，是本周的主角 | AWS 没有新公告；身份被用来查找治理规则、经企业目录登录 | 公告降温，用途扩展 |
| 沙箱边界 | Strands Box 在会话内做策略检查 | 服务方在 API 一侧拒绝调用；客户端把凭证移出沙箱 | 执行者从网络层扩展到服务层 |
| 执行面 | 云沙箱与云桌面 | 用户本机桌面与托管沙箱并存 | 两端拉伸 |
| 协议 | 规范静默，注册表限制记录大小 | 规范静默，注册表持续复审已收录的条目 | 延续 |
| 运行时 | 会话容器的多个开关 | 补参数、改名、评测沙箱 | 降温 |
| 观测 | 护栏有状态化 | 评测在线化，裁判模型化 | 从护栏到裁判 |
| 主场 | AWS | Google、Anthropic、OpenAI、OpenClaw 并列 | 换了厂商 |
| 国内云 | 公告与文档都没有动 | 腾讯云一条计费公告，其余无新条目 | 延续 |

![模块 × 厂商信号强度矩阵](/assets/images/posts/2026-12-17-agent-infra-fig1-matrix.png)

*图 1：8 个能力模块 × 7 列厂商的本周信号强度。0 = 窗内无公开信号或该列不适用，1 = 仅单一条目或仅背景，2 = 单一实质更新，3 = 结构性变化。评分为编辑判断，依据为本报告各模块的核对结果，用于横向比较，不是能力评分；「0」不等于「无能力」，只表示本周没有读到可核的公开动作，其中一部分受入口未能读取的影响。数据来源：本报告资料库母稿的模块状态表。*

两期连起来读：上期解决的是 agent 用什么身份出门，本期解决的是出门之后的每一步由谁放行。上期的一条建议需要改写——当时写的是「撤销不等于中断」，本周 OpenClaw 按入口做了区分：直接的请求在权限降低时停止，定时任务在下次启动时重检，访客式的访问保留进入时的决定。共同的前提没有变：规则的内容、撤销的时点、哪些动作可以一次授权，仍由使用者自己决定。

## 对你意味着什么

**编辑建议，按优先级排序：**

1. **写一张「撤销何时生效」表，按入口分行。** 以 OpenClaw 本周的做法为参照：直接请求、定时任务、保存的脚本、外部访客各占一行。上线前逐行确认，所有者被降权后哪一行会立刻停止，哪一行会在下次启动时失败。
2. **清理按命令文本缓存的审批决定。** OpenAI SDK 的预发布版已经要求按新的 `approval_id` 逐次判断。自己实现的审批逻辑如果按命令或调用 ID 缓存结论，重试时会沿用旧决定。
3. **核对升级后的默认值。** Claude Code 2.1.341 起沙箱内读不到保存的 SSH 和云登录，依赖沙箱内登录的流程要显式放行；2.1.347 有四项破坏性变更；Claude Code 单会话并发 subagent 的默认上限从 20 提到了 64；OpenClaw 2026.12.11 起配对默认只给私信权限；OpenClaw 的空闲压缩默认开启，会带来后台的模型费用；Dify 1.21.0 要求配置 `DIFY_AGENT_API_TOKEN`。
4. **把沙箱内的模型调用移到沙箱外。** 如果 Claude Managed Agents 的限定网络沙箱里有代码再用别的组织的凭证调用 Claude API，按文档把这类调用移出沙箱，不要换成会话所属组织的凭证。
5. **评估语义治理之前，先确认响应格式。** 流式响应和不支持的格式不会被评估。接入还要求 agent 以 agent 身份并经 Agent Gateway 部署，这两项设置不能事后修改。
6. **先用演练模式上线新规则。** Google 的演练模式和 MCP Registry 的预览对账都是先记录、后拦截。演练记录与实际裁决可以通过同一个消息 ID 配对比较。演练本身会计费，高负载下会被采样。
7. **选运行时时把计费口径写进对比表。** 按会话分配量计费和按实际使用量计费，在高并发、低利用率的场景下会得出不同的总成本。
8. **观测与评测平台的升级按「安全加破坏性」排序。** 先处理 Braintrust devserver 的版本，再安排 Phoenix 的数据库迁移窗口，然后检查 LangSmith 的角色权限。

## 来源

- **AWS**：[What's New feed](https://aws.amazon.com/about-aws/whats-new/recent/feed/)｜[AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)｜[Ops Agent for FinOps](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/)｜[NeptuneMemory](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/)｜[Quick 身份传播](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/)｜[IAM Identity Center](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/)｜[Network Firewall](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks/)｜[CodeBuild MicroVM](https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/)｜[Cost Categories](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/)
- **OpenClaw**：[Releases](https://github.com/openclaw/openclaw/releases)｜[v2026.11.33](https://github.com/openclaw/openclaw/releases/tag/v2026.11.33)｜[CHANGELOG 2026.12.9](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.9.md)｜[CHANGELOG 2026.12.12](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.12.md)
- **OpenAI / Anthropic**：[OpenAI Agents SDK alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7)｜[Meet Skydive](https://openai.com/index/meet-skydive/)｜[Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)｜[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)｜[Claude API restrictions in limited sandboxes](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls)
- **Google**：[Cloud release notes](https://cloud.google.com/release-notes)｜[语义治理概览](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview)｜[配置语义治理](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance)｜[ADK Java 2.0.0](https://github.com/google/adk-java/releases/tag/v2.0.0)
- **Microsoft / 框架**：[Foundry Hosted Agents](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)｜[Microsoft Agent Framework releases](https://github.com/microsoft/agent-framework/releases.atom)｜[Dify v1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0)｜[Perplexity Browser](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)｜[WebMCP](https://vercel.com/blog/making-the-web-agent-native-with-webmcp)
- **沙箱 / 浏览器**：[Modal Changelog](https://modal.com/changelog)｜[Windows Sandboxes](https://modal.com/docs/guide/sandbox-windows)
- **协议 / 身份**：[MCP Registry releases](https://github.com/modelcontextprotocol/registry/releases.atom)｜[Composio changelog](https://docs.composio.dev/docs/changelog/2026/12/14.md)｜[Nango releases](https://github.com/NangoHQ/nango/releases)｜[IETF OAuth WG](https://datatracker.ietf.org/wg/oauth/documents/)｜[flow labels -03](https://www.ietf.org/archive/id/draft-correa-oauth-aat-flow-labels-03.txt)｜[Intent Token -05](https://www.ietf.org/archive/id/draft-chen-oauth-agent-intent-token-05.txt)
- **记忆 / 观测**：[NeptuneMemory 仓库](https://github.com/aws/neptune-memory)｜[OpenViking](https://github.com/volcengine/OpenViking/releases.atom)｜[Graphiti v1.0.0rc1](https://github.com/getzep/graphiti/releases/tag/v1.0.0rc1)｜[Cognee releases](https://github.com/topoteretes/cognee/releases.atom)｜[Phoenix PR #13989](https://github.com/Arize-ai/phoenix/pull/13989)｜[Langfuse releases](https://github.com/langfuse/langfuse/releases.atom)｜[LangSmith changelog](https://docs.langchain.com/langsmith/changelog.md)｜[Braintrust changelog](https://docs.braintrust.dev/changelog)｜[Grafana Labs 新闻稿](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)｜[SigNoz benchmark](https://signoz.io/observability-mcp-benchmark/)
- **国内云**：[百炼 Agent 平台功能更新](https://help.aliyun.com/zh/model-studio/agent-platform-release-notes)｜[火山方舟产品更新公告](https://www.volcengine.com/docs/1159177)｜[腾讯云公告](https://cloud.tencent.com/announce)
