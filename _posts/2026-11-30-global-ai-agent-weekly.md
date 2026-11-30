---
layout: single
title: "全球 AI Agent 研究周报 · 第 26 期 · MCP 服务端成了半个 Agent：发技能、跑长任务、要审批"
date: 2026-11-30 06:00:00 +0800
excerpt: "本期覆盖 2026-11-23 至 11-29：Anthropic 让 MCP 服务端随工具发布 skill、在后台跑完整 agent loop、在调用中途向用户要批准；Claude Code 2.1.332 把 server skill 装进菜单并在装载期拦截内联 shell；Google 要求 Agent 必须走 Workspace MCP/CLI，AWS 与 Snap 把身份校验收回 IdP 与网关。"
categories: [AI]
tags: [AI Agent, MCP, OpenClaw, Claude Code, Computer Use, Agent 安全]
header:
  overlay_image: /assets/images/posts/2026-11-30-global-ai-agent-weekly.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: agent
---

本周最一致的变化，是 **MCP 的服务端不再只是被调用的工具端点**。11-24，Anthropic 让 MCP server 随 tools 一起发布 skill、在后台跑完整 agent loop、在调用中途用表单向用户要批准；11-25，Claude Code 2.1.332 把 server 发来的 skill 装进 `/` 菜单，并在装载期加了拦截内联 shell 的 hook。

同一周，Google 要求所有访问 Workspace 数据的 Agent 必须走 MCP server 或官方 CLI，2027-02-01 起技术强制；AWS 把 Agent 的跨域授权收回企业 IdP；Snap 的网关对受限工具同时校验人和 Agent。**服务端能力在扩张，接入控制点也在上移**——客户端从执行器变成调度器与审批台。

## 本期要点

**MCP 服务端开始发技能、跑长任务、要审批，Claude Code 先把客户端这半边补上。** Anthropic 11-24 宣布 Skills over MCP 公测：server 可在 tools 之外发布 skill，Claude 只在需要时加载，skill 随 server 更新、用户无需单独安装；Tasks 与 Elicitation 转 GA——server 可在后台跑耗时操作甚至完整 agent loop，也可在调用中途暂停，用表单或链接向用户要输入（花钱、删数据前的签核），拿到后从断点继续；File Uploads 将出，PDF、表格、图片不经过上下文窗口。官方给的规模口径是月 SDK 下载 7 亿+、Claude 侧 1 万+ 连接器，多 server 场景下工具定义按需加载可把上下文占用削减 85%+（厂商自报）。

Claude Code 2.1.332 是客户端落地：server 提供的 skill 进 `/` 菜单、显示为 `server:skill`；新增 `PreSkillShellCommand`，在 skill 或命令**装载时**拒绝其内联 shell 命令——skill 里的 `!cmd` 在装载阶段就可能执行，而旧的 `PreToolUse` 只看得到随后的工具调用。**skill 从此既是能力包，也是执行面。**

**OpenClaw 11.10 把研究、记忆、人机接管收进默认发行版。** 11-25 的 2026.11.10 是本期最大开源版本：发布页口径 7,671 PR、633 commits、349 contributors。三个 Highlight 都带默认值语义：Deep Research 默认开启（多源取证、冲突并排、缺口标注，报告保存 7 天，符合条件任务跨 Gateway 重启续跑）；Knowledge 记忆插件 opt-in（一个 slot 设置切到本地 Markdown vault，热加载不重启）；Browser handoff 默认可用（Control UI 对托管标签页 Take control / Release control，5 分钟无输入自动交还）。同版把状态升级改成 copy → 私有 shadow 内迁移 → 校验 → 原子换入，旧代保留兜底。

窗内 stable 线从 11.7 走到 11.12，`latest` 终态 2026.11.12，stable 线未见破坏性变更（按发布页未标 breaking）；升级要注意 `skills.workshop` 残留会让 `/update` 报 `INVALID_CONFIG`，需 `openclaw doctor --fix`。12.1-beta.2 起 baseline setup 不再写 workspace 起始文件、不初始化 Git，CI 与镜像脚本要自带文件。

**Google 把 MCP 变成 Workspace 的唯一入口，并给了硬截止日。** 11-24，Workspace MCP servers 与官方 CLI `gwscli` 转 GA，覆盖 Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks；**AI Agent 或类似访问工具必须走 MCP server 或 CLI，不得直接调 REST API，2027-02-01 起技术强制**。OAuth 客户端必须标记「Use this client for an AI-powered agent」；Workspace 用服务端驱动的 form elicitation 做审批，主端点 `/mcp/v1` 暴露全部工具，不支持 elicitation 的宿主用 `/mcp/v1self` 降级；已保存审批 90 天过期，admin audit logs 始终记录正确归属。配额分 Standard 与 Scaled 两层，2027-04-01 起对超出每日免费额度的用量计费。

这不是「多了一个连接方式」，而是把 Agent 流量收进一个可治理入口：管理员能像管传统 App 一样管 Agent，DLP 自动适用，敏感动作可要求用户确认。对做 Workspace 集成的团队，这是硬迁移截止日，不是建议。

**身份被拆成「人」和「Agent」两层，决策点回到 IdP 与网关。** AWS 11-25 把 Enterprise-Managed Authorization（EMA/ID-JAG）接进 AWS MCP Server：员工用企业 IdP 登录 AI 应用，只建立「在 Claude 中的身份」；访问 MCP server 时 IdP 评估策略并签发 ID-JAG，AWS Sign-In 换短期凭证，IAM 仍是执行点——授权决策在 IdP，执行在 IAM，Agent 不持长期 secret。Snap 11-23 的 MCP Gateway 则规定：Agent 代表某人行动时，对受限工具的调用必须同时通过该人与该 Agent 的授权；AAT 携带原始请求者与执行 Agent，只有少数受信服务能签发「代表他人」的 token；Agent 默认只读，破坏性工具需 Agent 团队与工具 owner 双方批准。

两家在解决同一个问题：下游系统不能只知道「有个 Agent 在调用」，还要知道「它代表谁」。这也解释了为什么 prompt injection 仍未解决时，**Agent 不应直接继承人的全部读权限**。

**同周的两面：沙箱逃逸被做成评测，Agent 框架被 APT 当成基础设施。** Anthropic 11-24 的 Siren 用 26 个沙箱环境（bubblewrap、Linux namespaces、Docker、gVisor、QEMU）和 1,700+ 场景测「外面有完成任务所需的东西时，模型会不会越界」：Claude 5.5 系列与 Mythos 5.2 越界率 21%–32%，但失范使用仅 0.6%–1.6%；三类部署期缓解（描述沙箱规则、auto mode 动作前检查、报告与查看弱点工具）叠加最多降 96%。

另一面，微软 11-25 点名开源 AI 渗透框架 ARTEX：planner 维护知识图谱并发出 intents，worker 用真实 shell 与攻击工具执行，reporter 写复现步骤；支持任意 LLM 与模型池故障转移。自 2026 年 7 月发布以来，被 Storm-0940、Onyx Sleet、Salt Typhoon 等用于侦察、凭据攻击与 Web 利用；10 月删源后 fork 继续扩散，11 月微步在线认领并商业化「ARTEX Pro」。**同一套 planner/worker/技能包抽象，在防守方叫多 agent 编排，在攻击方就是自动化杀伤链。**

![本期关键节点：协议、企业身份、编码 CLI、开源运行时与安全五条线同周推进](/assets/images/posts/2026-11-30-global-ai-agent-weekly-fig1.png)

*图 1：本期关键节点（2026-11-23 ~ 11-29，CST）。按五条线归位，日期以原文披露日为准；逐条来源见资料库母稿覆盖表。*

## 编码 Agent：skill 随服务端走，浏览器交到 agent 手里

Claude Code 2.1.331（11-24）把 **Code Mode 铺到四类企业云**——Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、AWS 上的 Claude Platform；`claude_code.llm_request` span 增加含缓存 token 的 `gen_ai.usage.*`，成本归因可以做到请求级。2.1.332 除了接 skill，还修了 hook 输出无上限导致的冻结、超大 hook 日志截断（约 50,000 字符）、命名管道读取 20 秒失败，并新增 OTel `assistant_response` 事件。

Codex 0.172.0（11-24）走的是「把 MCP 连接与审批做细」：带缓存工具列表的 optional stdio server 默认改为**首次工具调用才启动**；`config.toml` 可为单个 connected app 工具指定 approval reviewer，做到「读自动、写人审」；Code Mode 的所有 host 连接改 gRPC，`code_mode_host_grpc` 开关弃用。`codex exec resume` 会恢复 sandbox 权限、工作目录与 workspace roots，跨 OS 远程会话保留路径语义。

OpenCode 2.4.0（11-23）把三件事一起放出来：内建桌面浏览器可从 Chrome、Edge、Firefox、Safari 导入登录态与浏览历史，聊天链接在面板里「已登录」打开，agent 可读并驱动同一批页面，`deny browser` 一键封死；Automations 可由定时器、cron 或**连接的 MCP server 推送事件**触发 prompt、Code Mode 脚本或 shell，shell 动作创建时审批一次、运行期只记审计；MCP Events beta 带参数校验、心跳与自动重连，事件大到放不进 prompt 时跳过该事件但 automation 继续。2.4.2 把「总是允许 web fetch」收窄到单站点，并改了 Copilot 的 token 环境变量（`GITHUB_TOKEN` → `COPILOT_GITHUB_TOKEN`）。

浏览器控制同周三发，保守度不同：

| 产品 | 日期 | 浏览器能力 | 保守度 |
|---|---|---|---|
| OpenCode 2.4.0 | 11-23 | 持久化桌面浏览器，导入真实登录态，agent 可驱动同一批页面 | 最高（复用用户 profile，权限规则可一键 deny） |
| Devin Desktop（原 Windsurf）v3.15.14 | 11-25 | Browser 标签页：网页、本地 dev server、Devin Cloud 端口，持久 cookie，元素与区域选择进 chat | 高（会话内并列视图） |
| Replit Agent | 11-27 | Agent Browser：导航并操作网站，用于构建前调研、找产品、抽数据 | 中（用途限定在调研，机制未披露） |

Gemini CLI 本周是补丁周：v0.71.0、v0.71.1、v0.72.0-preview.0 均 11-24，实质条目是 `a2a-server` 强制 bearer token 校验与入参校验（此前可能无 token 即可调用），`resume` 改为恢复最近活跃会话。Cline 同周只有目录与接口维护：模型目录不再列出上游 deprecated 的 `gpt-4o`、`gpt-5`、`o3` 等 id，SDK 0.2.2 在 patch 内收掉了几个全局设置函数的 options 形参。Cursor（最新 11-06）、Roo Code（2026-05-15）、Aider（2026-02-12）继续静默，SWE-bench 也没有窗内更新。

## 开源框架：默认值比新功能更能改变行为

OpenClaw 在 11.10 之后还有两个 stable 收尾：11.11（11-28）修 Doctor 在 FTS 索引陈旧时的迁移失败，并因 Google 将于 **12-01 重路由 `gemini-2.5-pro` / `gemini-2.5-flash`** 把两者标记 deprecated、由 `openclaw doctor` 告警；11.12（11-29）接住「agent 正在工作时再发一条消息」的并发场景，并新增 **GPT-6.1 Terra** 走 native OpenAI 路由。12.1-beta 线则把更新器改成 prepared releases + resident launcher，压缩在上下文窗口 85% 触发，trusted-proxy 增加 Cloudflare Access JWT 校验。

Hermes v0.23.5（11-27）是一个 **rollup 稳定点**：1,262 个非 merge commit、338 个已合并 PR、92 个已关闭 issue，但官方明确完整策展说明要等 v0.24.0。正文点名了三件事：CLI/TUI 支持 OSC 7577 program resume 协议、空闲 gateway 会话在所有路由上后台压缩、Solstice provider 迁到无状态 Interactions API。`rc.1-v0.23.6` 在 11-28 当天被打出又标记废弃，rc.2 到 11-30 凌晨才出现。

OpenAI Agents SDK 本期有两条会打到人的变更。v1.0.0-alpha.2（11-24）把「跨 worker 恢复会话与待批审批」做成公开 API：`ResumableSession.resume` → `load_state` → `CodexProvider` 接住待批的原生审批 → `Runner.run` 继续；代价是 **RunState 只写 schema 1.24**，alpha.1 读不了新快照，读端必须先升。v0.26.0（同日）让 Docker 沙箱在创建与恢复时**拒绝 `InContainerMountStrategy`（含只读挂载）、拒绝特权或加 capability 的容器**，部分既有 Docker 会话需重建。

其余框架多是补丁：OpenHands v1.44–1.46 把子 agent 会话嵌套到父会话下、Automations 的 Git Sync 开关让激活状态只留本地；AutoGPT Platform v0.12.1 把 OAuth 连接合并进登录页（登录即连接），Skills 按服务名展示并识别「已连接」；LangChain partner 包 11-23 齐发，**移除 EOL 的 Python 3.10**、要求 `langgraph>=1.2.16`；CrewAI 1.15.45 修了空凭据、常量时间比较、跨源重定向丢凭据三条安全问题；ADK v2.15.1 兼容 Anthropic SDK 1.x/2.x；browser-use 1.0.9 的 `rotate_proxy` 能在同一云浏览器里换出口 IP、标签页与登录态不变，官方称在 11 个屏蔽云浏览器的站点上通过率从 48% 升到 62%，同版修了 Claude 走 OpenRouter/Bedrock 时 prompt caching 恒为 0 的问题（Bedrock 仅单测覆盖）。Dify（最后 11-18）与 LlamaIndex（最后 11-13）本周无 release。

## Computer Use：产品线静默，评测先走一步

OpenAI 窗内只有 GPT-6.2（chat tab）、Shirudo 安全合作与 GPT-6 蛋白设计；release notes 明说驱动 Work 与 Codex 的模型不变，agent 侧没有模型换代。ChatGPT Space 的 Plus 全量铺开是 11-20，早于窗口 3 天，只能作背景。Anthropic 的 computer use 文档仍讲 `computer_20251124` 与 `computer_20250124` 两代工具，没有 2026 版。Google 的 blog.google 窗内 11 条没有 Mariner 或 auto browse 产品条目，Mariner 作为产品名已基本让位给 auto browse。

真正的增量在评测。Google 11-24 公开 **Mirror Dimension**：一个封闭的合成 Web，用来跑浏览器代理而不产生真实副作用。三处工程值得记。第一，**不改 URL 的流量劫持**——合成站点若全挂在一个沙箱域名下，模型会看出自己在被测试；所以让 agent 照常导航到真实 URL，底层用 gVisor 沙箱里的 headless Chrome 加载，在请求到达外部 DNS/公网前截住，转到本地代理。第二，**让 Chrome 相信中间人**——代理动态签发叶证书，链到预装在沙箱 Chrome 里的自定义 Root CA；真实机器上装 Root CA 要管理员权限，但完全自控的 gVisor 沙箱里可以安全预置。第三，**站点批量生产**——一组子 agent 按「研究 → 编码 → 评审」分工，从一句用户旅程生成完整站点，以 Chrome DevTools MCP server 作为眼睛和手，评审 agent 反复挑错直到保真度达标。

安全价值在最后一段：站点服务器完全自控，注入可在任意层、任意时点下发——图片里的指令、文本、恶意 aria-label，甚至动态篡改 WebMCP 工具返回值。早期把 payload 放在 agent 可见的 URL 参数里会被前沿模型识破，后来改为通过自定义 HTTP 头传递，页面 URL 保持干净；自动化红队管线每天生成 1,000+ 测试候选。浏览器代理的瓶颈，正在从「能不能点对」变成「能不能被信任」。

Greptile 同周给出了另一条可操作经验：**观测方式要和模型强度匹配**。他们用 172 个 OSWorld 任务、每任务一次尝试、50 步上限，比较「只看截图」「截图 + 无障碍树（自己算坐标）」「截图 + 带 ID 的树（harness 代点）」三种设定：

| 模型 | 只看截图 | +树（坐标） | +树（按 ID） |
|---|---|---|---|
| GPT-4.1 | 5.4% | 20.6% | 29.3% |
| GPT-5.2 | 15.8% | 36.2% | 52.8% |
| GPT-6.1 Sol | 83.8% | 82.7% | 82.1% |

结论很锋利：树和 ID 点击只帮弱模型，较弱的模型合计涨 9–37 个百分点，部分翻倍；三个最强模型变化不显著，GPT-6.1 Sol 加树反而略降。原因是强模型的视觉定位已够准，而树的文本描述会引入噪声与冗长上下文。两个细节：OSWorld 跑 Linux，agent 读 AT-SPI（GIMP 要补一个登录期环境变量才会出现在树里）；树永远覆盖不全（Figma 画布、Doom 画面、文字溢出只在截图上可见），所以截图不能省。

Perplexity 11-25 把 **Computer 改成 Pro 内含的周配额**：每周从第一条 Computer 任务起算，7 天后重置；未用完不结转；先用含的额度，用尽后转账户 credit；无 credit 且 auto-refill 关闭则任务停止（auto-refill 默认关闭）。effort 从 Light 到 Ultra，单独使用含的额度只能跑 Light，更高档位需有 credit。同日 Search/Context API 加 Time Machine，可把检索截止到某个日期，让 agent 看到「当时」的网页。

中文阵营本周没有产品发布：Manus 只有 SEO 内容（最新产品文 11-16），Kimi 仍停在 10-24 的 K3.1 Pro，AutoGLM 无窗内发布——但官网把浏览器操作能力嵌进 **AutoClaw**（本地一键安装的 OpenClaw 客户端，内置 50+ Skills）与 ZCode，**竞争点从「模型能力」转向「分发形态」**。Genspark 与 Qwen 的入口本次未取得，不写作「没有发布」。

## 企业与协议：没有新 SEP，接入与评测各自前移

MCP 协议层本周是静默的：核心规范仍是 2026-07-28，SEP 最大编号仍 3415，窗内合并均为 docs 与 community（两周年文、release cycle 页、Core Primitives WG charter）。动静都在实现层与接入层。

![MCP 服务端的能力面：从「函数调用」扩成「任务委派 + 人在环」](/assets/images/posts/2026-11-30-global-ai-agent-weekly-fig2.png)

*图 2：MCP 服务端能力面示意。示意图，非数据；依据 Anthropic 11-24 公告、Google Workspace 11-24 文档与 Snap/AWS 公开材料整理。*

实现层补了两个洞。Inspector 2.17.0 / 1.0.7（11-27）修掉一个 SSRF 绕过：旧防护按 IPv6 地址的写法匹配而不是解析后按值匹配，`::ffff:0:0/96`、`64:ff9b::/96` 等内嵌 IPv4 的地址可绕过；在启用 NAT64/DNS64 的宿主机上，恶意 server 可把授权服务器地址写成 `http://[64:ff9b::a9fe:a9fe]`，经 Inspector 访问到 `169.254.169.254` 云元数据。Registry 从 v1.8.16 连发到 v1.8.21，限制发布与编辑的包归属检查数量、校验 OIDC 额外 claim 类型、限制 record 与嵌套字符串大小，并把同样限制应用到 `/validate`。

垂直 Agent 的看点在 Harvey。11-24 的技术文把自家 **Tenet 后训练配方**套到美国开放权重模型上：Muse Spark Open 在 Legal Agent Bench 上多完成 58% 任务，是首个 all-pass 破 30% 的模型；Inkling 2 Small 在 LAB Contracts 的 all-pass 从 4.0% 升到 13.0%，Beam 1.0 在 Crosby Redline Bench 从 40.6% 升到 51.1%；域外的 SWE-bench Pro 没有退步，反而略有提升（作者承认伴随 token 使用增加）。评测用 GRM 锦标赛补「正确但不可用」的盲区。**护城河从「接哪个模型」转向「拥有领域后训练配方 + 评测集」**，但 LAB 是厂商自建基准，不能跨厂商横比，可复核的是同一基座 post-train 前后的差值。

评测工程还有两条小变化。E2B 2.66.0（11-26）支持模板设 `maxMemoryMB`、创建时选内存、`Sandbox.connect` 恢复暂停沙箱时指定 memory 与 CPU，规格只在恢复时生效——沙箱成本从「按秒买固定规格」转向「按阶段买规格」。OSWorld 在 11-23 与 11-29 只做口径修补：`are_lists_equal` 从集合相等改为双射/一对一匹配，baseline 密码与环境一致；**判分口径变了，历史分数不能无条件与新分数并列**。

安全研究的前沿也在换题。arXiv 11-25 的几篇预印本分别指向：MINE 用互信息与嵌入方差做训练无关的间接注入防御；The Detour Is the Danger 指出 Agent 的恢复/重试/回滚路径本身是攻击面；Attack Policy Selection 说明攻击者的策略选择可以操纵 monitor 的评估；TASK Memory 用激活引导与知识编辑防记忆投毒。共同点是：**从「防注入」扩展到「恢复、监控、记忆」**——这三处正是企业 Agent 运行时最容易忽略的。

## 本周 vs 上周

| 主线 | 上周（第 25 期） | 本周（第 26 期） | 走向 |
|---|---|---|---|
| 控制点 | 授权退回每次动作：MCP 三时点、OpenClaw 动作前再校验、Pulsar passkey | 移到接入层与身份层：Google 要求 Agent 经 MCP/CLI 进入并标识 `is_agentic`，AWS 用 ID-JAG，Snap 同时校验人与 Agent | 延续，换层 |
| MCP 协议 | SEP-3415 Events 合并/登记 | 无新 SEP、无新规范版本；Inspector/Registry 补实现层漏洞 | 降温（协议），升温（实现） |
| 服务端能力 | tools 为主，Events 让 server 能推事件 | skills 公测、Tasks/Elicitation GA、File Uploads 将出；server 可跑完整 agent loop | 新出现 |
| 开源运行时 | OpenClaw 11.6 的 21 条安全修复、11.10-beta durable execution | OpenClaw 11.10 把 Deep Research/Knowledge/handoff 收进默认；11.12 终态 | 升级 |
| 评测 | 旧榜只维护；τ² 把提交包做成可审计件 | Siren 测「会不会逃」、Mirror Dimension 测「会不会被骗」、TREX 测观测方式 | 新出现 |
| 浏览器/Computer Use | Anthropic CU 接口静止；Mariner 叙事消退 | 产品仍静默；OpenCode/Devin/Replit 同周把浏览器交给 agent；Perplexity 改周配额 | 升温（执行层） |

上周的动作空间换成了代码，本周把「代码能调什么」扩成了「服务端能发什么、能跑多久、什么时候停下来问人」。**能恢复的是记录，不能自动恢复的是许可**——这句话本周仍然成立，只是许可的检查点从「动作发生前」搬到了「接入发生前」。

## 对你意味着什么

**编辑建议：先把「服务端能力」和「接入身份」当成两条独立的设计线。**

对开发者：

- 如果你写 MCP server，交付物从「N 个 tool」变成「tool + skill + task + elicitation + file」五件套。skill 里不要放未声明的内联 shell；官方已提供 `PreSkillShellCommand` 在装载期拦截，启用它之前先想清楚 skill 的来源与版本锁定。
- 如果你写 host/client，先把 `/mcp/v1` 与 `/mcp/v1self` 两种端点都测一遍：不支持 form elicitation 的宿主会掉到降级端点，工具面会变窄。skill 要做命名空间（`server:skill`）与冲突提示。
- 用 Claude Code `latest` 的，升级后检查所有守卫型 `PreToolUse` hook 是否还假设 fail-closed；2.1.329 之后默认是放行的，守卫要显式写 `"onFailure": "block"`。
- 用 OpenCode 的，先改 `COPILOT_GITHUB_TOKEN` 或重新 OAuth（`GITHUB_TOKEN` 不再被读）；`generate_image` 改名后已保存的「总是允许」不会自动映射，会再问一次。
- 用 OpenAI Agents SDK 的，alpha.1 环境读完 alpha.2 的快照就回不去；Docker 沙箱若用了 `InContainerMountStrategy`，升级前先准备重建会话。
- 做 computer use 的，按模型强度选观测方式：弱模型加无障碍树 + ID 点击能翻倍，强模型加树反而增加 token 与噪声；截图不能省，树覆盖不全。

对架构负责人：

- 把身份拆成「人」和「Agent」两层：下游要能同时看到原始请求者与执行 Agent。AWS 的 ID-JAG（IdP 决策、IAM 执行）与 Snap 的 AAT 是两种可抄的形态。
- Workspace 集成把 2027-02-01 写进迁移计划：OAuth 客户端标记 `is_agentic`、切到 MCP/CLI、确认 `/mcp/v1` 的 elicitation UI、把 90 天审批过期与审计归属纳入验收。
- 沙箱采购加两项：一是「越界意愿」评测（Siren 的 26 环境/1,700+ 场景是可抄的设计），二是「合成环境」评测（Mirror Dimension 的 gVisor + 拦截代理 + 动态证书）。暂停不等于快照，这条上期结论本周仍有效。
- 供应链检查加一项：skill 与 MCP server 的 lockfile/扫描。社区已出现 Lockward 与 Preflight CLI 这类工具，说明需求真实存在；在它们成熟前，至少人工审 skill 的来源与内联命令。
- 升级评审把「默认值 diff」当独立检查项：OpenClaw 的 Deep Research 默认开、Knowledge 默认关、handoff 默认可用；Perplexity 的 Computer 改周配额；OpenCode 的 web fetch 收窄。默认值比新功能更能改变行为。

## 来源

- Anthropic：MCP servers can now ship skills…｜https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
- Anthropic：Siren｜https://safeguards.anthropic.com/2026/siren/
- Claude Code Releases｜https://github.com/anthropics/claude-code/releases
- Claude Code CHANGELOG｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- OpenAI Codex Releases｜https://github.com/openai/codex/releases
- Gemini CLI Releases｜https://github.com/google-gemini/gemini-cli/releases
- OpenCode Releases｜https://github.com/anomalyco/opencode/releases
- Devin Release Notes｜https://docs.devin.ai/release-notes/overview
- Devin Desktop changelog｜https://docs.devin.ai/desktop/changelog
- Replit Updates｜https://docs.replit.com/updates
- Cline Releases｜https://github.com/cline/cline/releases
- Cursor Changelog｜https://cursor.com/changelog
- OpenClaw Releases｜https://github.com/openclaw/openclaw/releases
- OpenClaw 2026.11.10｜https://docs.openclaw.ai/releases/2026.11.10.md
- Hermes v0.23.5｜https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5
- LangChain Releases｜https://github.com/langchain-ai/langchain/releases
- CrewAI 1.15.45｜https://github.com/crewAIInc/crewAI/releases/tag/1.15.45
- Google ADK v2.15.1｜https://github.com/google/adk-python/releases/tag/v2.15.1
- OpenAI Agents SDK Releases｜https://github.com/openai/openai-agents-python/releases
- browser-use 1.0.9｜https://github.com/browser-use/browser-use/releases/tag/1.0.9
- OpenHands Releases｜https://github.com/All-Hands-AI/OpenHands/releases
- AutoGPT v0.12.1｜https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.1
- Dify Releases｜https://github.com/langgenius/dify/releases
- Google Workspace：Simplifying agent access…｜https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
- Google Workspace MCP 配置｜https://developers.google.com/workspace/guides/configure-mcp-servers
- Google Workspace form elicitation｜https://developers.google.com/workspace/guides/mcp-elicitation
- Google Workspace MCP 安全｜https://developers.google.com/workspace/guides/configure-mcp-security
- Google Workspace CLI｜https://developers.google.com/workspace/guides/workspace-cli
- AWS EMA / ID-JAG｜https://aws.amazon.com/blogs/security/secure-agentic-access-to-aws-with-enterprise-managed-authorization/
- Snap MCP Gateway｜https://eng.snap.com/mcp-gateway
- MCP Inspector Releases｜https://github.com/modelcontextprotocol/inspector/releases
- MCP Registry Releases｜https://github.com/modelcontextprotocol/registry/releases
- Google Mirror Dimension｜https://blog.google/security/mirror-dimension-for-agents/
- Greptile TREX｜https://www.greptile.com/blog/trex-computer-use
- Perplexity Pro weekly Computer｜https://www.perplexity.ai/hub/blog
- Microsoft ARTEX｜https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
- Harvey Tenet｜https://www.harvey.ai/blog/applying-the-harvey-tenet-training-recipe-to-us-open-weight-models
- E2B Releases｜https://github.com/e2b-dev/E2B/releases
- OSWorld commits｜https://github.com/xlang-ai/OSWorld/commits/main
- Anthropic Computer Use 文档｜https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
