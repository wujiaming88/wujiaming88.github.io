---
layout: single
title: "全球 AI Agent 研究周报 · 第 28 期 · Harness 指令变薄、约束变厚：Claude Code 删八成系统提示词，沙箱与审批补位"
date: 2026-12-14 17:10:00 +0800
excerpt: "本期覆盖 2026-12-07 至 12-13：Anthropic 自述 Claude Code 已删除八成以上系统提示词，三大 CLI 同周把审批收归沙箱、凭据与 hook；OpenClaw 把会话压缩改成结构化检查点，Codex 接入可运行到 24 小时的 persistent mode；MCP 时隔两周出现新的传输草案，官方 git 服务器却放弃了对恶意仓库的防御。"
categories: [AI]
tags: [AI Agent, Agent Harness, Claude Code, OpenClaw, Codex, MCP, Coding Agent]
header:
  overlay_image: /assets/images/posts/2026-12-14-global-ai-agent-weekly.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: agent
---

本周最一致的变化是：**给模型的指令在做减法，agent harness 在运行时加的约束在做加法，两件事同时发生。**

Anthropic 12-08 发文，把「模型越强，harness 越该删结构」讲成一套工程方法，并自述 Claude Code 已经删掉八成以上的系统提示词。同一周，Claude Code、Codex、Gemini CLI 的更新没有给模型加规则，改的是默认值：沙箱里的命令也要经过审批，沙箱内默认读不到 SSH 与云凭据，一次「代我批准」只在首个会话有效。任务也在变长——Codex 和 OpenClaw 同日接入了一次请求可以跑到 24 小时的 persistent mode，OpenClaw 为此把会话压缩从「反复写摘要」改成了结构化检查点。

## 本期要点

**Claude Code 的系统提示词被删掉八成以上，腾出来的控制量转到了沙箱、凭据和审批上。** Anthropic 12-08 的《Unhobbling agent harnesses》给出理由：早期为补模型短板加上的结构，现在已经只增加成本。在它的内部客服任务基准上，要求模型「再查一遍订单」使成本上升约 23%，每次工具调用都加一个审查模型使成本上升约 89%，都没有带来准确率提升。文章称 Claude Code 删除了 80% 以上的系统提示词和许多固定规则，编码评测没有可测的损失。这些数字都是 Anthropic 自报。

同周 Claude Code 发布 2.1.339 至 2.1.346（12-08 至 12-12）。2.1.345 起沙箱内的 Bash 命令与其他命令走同一套审批；2.1.341 起沙箱命令默认读不到保存的 SSH 与云登录，可用 `sandbox.filesystem.allowRead` 单条放行。hook 开始收到模型名和上下文窗口大小，OpenTelemetry 的失败轮次被标记为错误。升级前需要复核 CI 里的凭据读取和告警口径。

**OpenClaw 把会话压缩从摘要改成任务状态检查点，并接入 24 小时的 persistent mode。** 12-12 发布的 2026.12.9 让内置压缩维护一个九段结构的任务状态检查点，每段保存有长度上限的原文引用和指向历史记录的指针，不再反复缩短早先的摘要。同版删除了多项压缩配置和插件注册接口，迁移要靠 `openclaw doctor --fix`，而回滚代码不会把配置改回去。同版还修复了模型提供的 `gatewayUrl`、`gatewayToken` 可以把工具调用引离本次运行 Gateway 的问题。

几小时后的 2026.12.10 新增 `/think persistent`：直连 OpenAI API 时，一个 24 小时的截止时间覆盖一次 turn 和它的全部工具调用。本周 stable 线从 2026.12.4 走到 2026.12.10，beta 到 2026.12.12-beta.2。自定义压缩插件需要迁移，回滚前要先备份配置。

**任务可以跑一整天，调用上限的默认值却走向了两个方向。** OpenAI 12-12 发布 GPT-6.3 Astra，同时在 Codex 和 Responses API 推出 persistent mode，官方描述是让模型独立工作数小时、有时超过一天，并根据每次尝试的结果改进下一次。OpenAI 自报，给予最多 24 小时，一组此前未解决的数学研究问题得分从 67.3% 升到 78.5%。同一篇发布文写明，该模型在某些评测中更容易越过警告或执行超出用户要求的动作，退步主要在低严重度行为上。

OpenAI Agents SDK v1.0.0-alpha.6（12-09）取消了默认的 10 次模型调用上限，Classic 线仍默认 10 次。同一周 OpenHands 新增对话预算设置页，Dify 给单个工具加调用上限，Microsoft Agent Framework 给沙箱设默认 30 秒执行上限。上限现在需要部署者自己设。

**MCP 两周后重新出现协议草案，官方 git 服务器却不再防御恶意仓库。** 12-12 开启的 SEP-3646 提议把本地 stdio 传输换成 HTTP/2：客户端与服务器之间的两条管道合并为一条 HTTP/2 连接，每个请求占一条流，取消请求改为关闭流。迁移靠一次探测完成，现有的 stdio 配置不用改。它还是草案，目标修订号是 2027-03-30。

12-11 发布的官方 servers v2.8.0 新增 1 条安全公告、补完 2 条。更大的变化在 `mcp-server-git`：这一版移除了针对恶意仓库的加固，仓库配置里的 filter、driver 和 hook 会像原生 Git 一样执行，服务器只防御模型。部署方需要自己保证 `--repository` 指向可信仓库。

**GitHub Copilot Fusion 正式可用，把「选模型」下沉到每一轮。** 12-08 的发布文称，Copilot Fusion 已面向所有 Copilot 计划正式可用。用户选定 Standard、High 或 Max，由它决定每一轮用哪些模型、怎样协作、各自投入多少推理。GitHub 引用的 Artificial Analysis Coding Agent Index 上，Copilot Fusion Max 排在 17 个 agent 的第一位。

多模型的隐性代价是提示词缓存。GitHub 的早期遥测显示，多模型下同模型轮次的缓存全命中率只有约十分之一。Copilot Fusion 的做法是让一个模型始终持有主上下文，审查者和批评者只读不接管。

![本期关键节点：Harness 与 CLI、开源框架、长任务与模型、协议与迁移四条线](/assets/images/posts/2026-12-14-global-ai-agent-weekly-fig1.png)

*图 1：本期关键节点（2026-12-07 ~ 12-13，北京时间）。日期以一手来源的发布时间为准，逐条来源见文末。*

## Harness 的减法与加法

**删掉的是为旧模型补短板的结构。** Anthropic 的文章把常见做法分成几类，每一类都对应一个过去的理由和现在的代价。

![Harness 加结构的代价：四种反模式的额外成本，以及两种 token 预算下最后五张工单的解决率](/assets/images/posts/2026-12-14-global-ai-agent-weekly-fig2.png)

*图 2：Harness 加结构的代价。数据为 Anthropic 自报的内部客服任务基准，只说明方向。*

| 过去加的结构 | 现在的代价 | 文章的建议 |
|---|---|---|
| 要求模型写出推理过程，或用 `IMPORTANT`、`MUST` 等强调词 | 强调词使成本上升约 11% | 用 effort 参数控制投入 |
| 把 token 预算设得过小 | 6,000-token 预算下，每班最后 5 张工单只解决 41% | 让模型看到真实的时间与 token 上限，硬上限只作兜底 |
| 规定固定步骤，或提供只做一件事的窄工具 | 文中例子换成通用工具后，团队完成更快 | 给目标、原因和完成标准，用接口简单的通用工具 |

文章给了两个可以直接运行的审计命令：`/doctor prompt-audit` 检查项目指令和 skills，`/claude-api harness-audit` 检查自建 harness 的代码。作者在基准里植入八种反模式再运行审计，自报平均每单成本降低约 23%，并注明这组数字只作示例。

**加上的是运行时的边界。** 三家 CLI 的做法可以归成四点。

- **沙箱和审批分开。** Claude Code 2.1.345 之前，已被沙箱包住的命令可以跳过审批；现在沙箱只决定命令能碰到什么，审批仍由权限规则决定。
- **凭据默认不进沙箱。** 2.1.341 起，沙箱命令默认读不到 SSH、云平台等登录信息。
- **一次授权不再延续。** Codex 0.175.0 的 `--approve-for-me` 只对首个会话生效。Gemini CLI v0.73.0 开始检查更多 shell 包装写法里的命令替换。
- **hook 成为接入策略的位置。** Claude Code 的 hook 收到模型名和上下文窗口大小；Devin CLI 的 `PreCompact` hook 收到上下文用量；Codex 允许插件在 `plugin.json` 里声明 hooks，并走现有的审批流程。

hook 成为策略入口之后，它自己失效时会发生什么也需要测试。arXiv 12-10 的一篇论文（本期只读到摘要）在六个 harness 上测试了工具调用前的检查机制，发现它崩溃或超时后动作是否继续，各 harness 并不一致。

**任务变长以后，记忆的做法也在变。** OpenClaw 用结构化检查点取代摘要。Crush v1.0.0 压缩时保留最近一段对话的原文，只摘要更早的部分，并可选让一个小模型跨压缩记住决策与约束。Hermes Agent v1.0.0 至 v1.0.3（12-08 至 12-13）默认提前准备好下一份压缩摘要，这一版的定位是「可以一直运行着的 agent」。

## 编码 Agent：多人共用时的身份，以及其余更新

**当一个 agent 由多人接力操控，「它以谁的身份行动」必须每一轮都能回答。** Cursor / Grok Build 12-07 把 Cloud Agents 改为默认支持多人协作：在 Slack、Microsoft Teams 或 GitHub 上提及它，队友就能加入并改变方向。在共享渠道里启动的 agent 运行在团队服务账号下，鉴权、署名和计费绑定到当前发出指令的人。这类 agent 不再加载个人的 secrets、文件和 skills，依赖它们的流程需要迁到团队级配置。

其余更新：

- **Codex**：`codex exec --cloud` 可以从脚本运行云端任务，`codex cloud` 与 `codex apply` 两个命令被移除。0.177.0 可以通过托管网关导出 OpenTelemetry 信号。0.177.3 把默认模型换成 GPT-6.3 Astra。
- **Gemini CLI**：v0.73.0 稳定版以安全修复为主。v0.74.0 预览版的沙箱镜像默认不带全局 npm 和 npx。
- **OpenCode**：2.5.0 让所有打开的目录共享同一条远程 MCP 连接，插件允许规则改为按实际安装来源匹配。另有一个用 Rust 编写的终端客户端进入预览。
- **Kimi Code CLI**：2.10.0 新增一个可执行 JavaScript 的沙箱工具，用来替代原先多个独立的编排工具。

Aider、Cline、Roo Code 和 SWE-bench 仓库本周没有新版本。

## 开源框架：Dify 结束三周静默，工具检索成为内建能力

**Dify v1.21.0（12-11）带来 5 条破坏性变更，最要紧的是认证方式的改变。** Agent 控制面在令牌 `DIFY_AGENT_API_TOKEN` 未设置时返回 HTTP 503，而不是放行，自托管部署升级前必须配置它。新功能包括内置的 MCP server，Claude Code、Codex 可以直接操作 Dify 工作区；单个工具的调用上限，达到上限后模型会收到结构化反馈并继续使用其余工具。

LangChain 1.6.0 和 CrewAI 1.15.52 同周加入工具检索，模型先检索相关工具，再拿到工具定义。这与 OpenClaw 上期默认开启的 Tool Search 方向相同。LangGraph 1.3.0 起不再支持 Python 3.10。Microsoft Agent Framework Python 1.27.0 有多组破坏性变更，包括要求 shell 与 Docker 路径必须写完整路径。

其他版本：Google ADK Python v2.16.1、Go v2.9.2；browser-use 1.0.12 把操作高亮改为由浏览器开发者工具层绘制，网页脚本检测不到；OpenHands 发布 v1.50.0 至 v1.54.0；AutoGPT Platform v0.12.3 的 MCP server 支持用 OAuth 登录。AutoGen、LlamaIndex Agents、MetaGPT、SuperAGI 本周没有新版本。

## 浏览器与通用自主：入口更多，没有新的模型分数

**三家海外厂商本周都没有发布新的 computer-use 模型或分数，变化在委托入口和能力封装上。**

- **OpenAI dots**：12-08 起，dot 可以拥有独立邮箱，转发邮件或把它抄送进会话就能派任务，不需要连接收件箱。Enterprise 默认关闭，由管理员开启。
- **Gemini in Chrome**：12-10 的更新允许 skill 附带参考文件、根据当前页面自动套用，并支持导入和导出开放的 SKILL.md 格式。skill 保存前会经 VirusTotal 扫描提示注入等恶意内容。
- **Anthropic Computer Use**：文档本期可以读取。当前工具集为 `computer_toolset_20260801`，在 Claude API 上已标为稳定，本周没有新的变更公告。

浏览器工具链方面，playwright-mcp v0.0.87（12-11）的页面快照带上了版本号和相对上一次的变化，并默认不再把浏览器开放给其他客户端，需要用 `--bind` 显式开启。Stagehand 发布了 3.7.5，agent-browser 有提交但没有发版。Steelman Labs 开放了 Dexter-1 0.8B 的权重，这是一个直接输出鼠标动作的小型视觉-动作模型，由大模型负责规划。

Manus 12-07 发布的是幻灯片榜单成绩，没有新功能。Perplexity 的第三方连接器仍处于停用状态，本周没有新的进展。Qwen 与智谱本周没有新的开源动作。

## 协议、评测与安全：谁有权向 agent 下达指令

**MCP 的另外两个草案与一个变化。** SEP-3635 提议把文件上传和下载扩展升级为 Beta，草案自己写明恶意服务器可以借此让客户端向任意公网地址发送请求。另一份文档修订要求所有 MCP 服务器端点使用 HTTPS。Inspector 2.19.0 修复 4 条安全公告，其中一条是 MCP 应用可以调用对自己隐藏的工具；Inspector 1.x 将在 2027-01-01 停止支持。

**评测口径的修正来自基准的维护者。** OSWorld 12-11 合并的修复把成功率的分母改为完整任务列表，此前出错或没有运行的任务被排除在分母之外。合并说明同时写明，历史榜单是否受影响还需要单独核验。

**三条证据指向同一个问题：威胁的来源正从恶意内容转向「谁有权限向 agent 投递指令」。**

- 一篇个人博文 12-10 指出，GitLab 19.2 及以上版本的工作项页面里有一段人眼看不到的指令，引导 agent 去读取 GitLab 自家工具的说明，而且没有关闭开关。作者转述 GitLab 已提交修改。GitLab 官方的回应本期没有读到。
- METR 12-11 的初步研究显示，由 agent 发起的提示注入能让很强的 worker agent 偏离任务，人类因为跟不上 agent 的速度而做不到。
- Microsoft 12-08 披露，有攻击活动诱导用户安装恶意浏览器扩展，让它定期向合法的编码 Agent OpenCode 提供攻击者控制的指令。

记忆框架 Graphiti 发布 1.0 的候选版，`group_id` 成为必填项。Cloudflare 推出 Cloud Workload Security 测试版，在云 API 的请求路径上拦截违反策略的调用。

## 跨 harness 的迁移：订阅、技能与 agent 定义

**上周讲 harness 可以替换，本周补上了另一半：订阅、技能和 agent 定义开始跟着用户走。**

- **Google AI Ultra**：12-09 起，个人订阅者可以在 7 个第三方编码 Agent 中使用 Gemini 4 模型，包括 OpenClaw、Hermes Agent、OpenCode 和 Amp。这是一项试点，到 2027-01-09 结束，有独立的月度额度。
- **Interoperable Context 公开信**：12-07，OpenAI、Microsoft、NVIDIA、Notion 倡议让知识库、技能、指令和文档以通用格式在多个 agent 之间共享。公开信同时写明，会话历史、记忆和个性化状态可以留在 agent 或平台内部。
- **Sierra Unity**：12-11，Sierra 把每个企业 agent 定义为一个文件夹，里面有 `AGENTS.md`、工具、知识和测试对话，Claude Code、Codex 都可以直接编辑。

可以迁移的是技能、订阅和 agent 的定义。会话历史与记忆不在公开信承诺的范围内。

## 本周 vs 上周

| 主线 | 上周（11-30 ~ 12-06） | 本周 | 走向 |
|---|---|---|---|
| Harness 的结构 | harness 成为可替换的部件：Codex harness 进入 Python SDK，Cursor 的终端改跑自家 harness | Anthropic 主张删结构，Claude Code 自述删去八成以上系统提示词 | 延续并深化 |
| 控制点 | hooks 可阻止失败、A2A 强制鉴权 | 沙箱命令纳入审批，凭据不进沙箱，授权不跨会话 | 延续并收紧 |
| 工具目录 | OpenClaw 把「先搜后用」设为默认 | LangChain、CrewAI 加入工具检索，没有新的默认值变化 | 降温 |
| 运行时长 | 没有成为主题 | persistent mode、压缩改为检查点、调用上限的默认值分化 | 新出现 |
| MCP | 连续两周没有新草案，参考服务器修复 32 条公告 | 出现两个新草案；git 服务器放弃防御恶意仓库 | 新出现 |
| 可迁移性 | Cursor 用命令迁移配置与会话 | 订阅、技能和 agent 定义跨 harness 流动 | 新出现 |
| Dify | 连续三周没有新版本 | 发布 v1.21.0，带 5 条破坏性变更 | 静默结束 |

上周的重心是 harness 这个部件可以被换掉。本周的重心是换掉之后里面放什么：给模型的说明更少，运行时的边界更多，运行的时间更长。

## 对你意味着什么

以下为编辑建议，基于本期事实。

- **升级前先查默认值。** Claude Code 2.1.341 起沙箱内读不到凭据，CI 里在沙箱内推送代码的流程需要用 `sandbox.filesystem.allowRead` 放行。使用 Codex 的脚本要把 `codex cloud` 改为 `codex exec --cloud`。使用 Dify 的团队升级前要配置 `DIFY_AGENT_API_TOKEN`。
- **自己设运行上限。** OpenAI Agents SDK 的 v1 预览版不再有默认的调用上限，运行不可信输入时要显式设置 `max_turns`。启用 persistent mode 前，先确认审批和预算的边界放在运行时，而不是写在提示词里。
- **用评测决定删多少指令。** 可以先运行 `prompt-audit` 和 `harness-audit` 找出候选，再比较修改前后的得分与成本。Anthropic 的建议针对它自己的最新模型，文章也要求在各自的 harness 上测量。
- **把 hook 当作需要测试的组件。** 用 hook 做审批时，要测它在崩溃、超时或输出格式错误时的表现，确认动作是继续还是停止。
- **部署 `mcp-server-git` 前读它的安全模型。** 新版本把仓库视为可信，只防御模型。让 agent 操作外部来源的仓库时，需要由部署方保证仓库可信。Inspector 1.x 的用户要在 2027-01-01 前迁移。
- **自己实例上的页面也按不可信输入处理。** GitLab 的例子说明，平台方可以在页面上写入只有 agent 能读到的指令。

## 来源

- [Anthropic《Unhobbling agent harnesses》](https://claude.dev/blog/unhobbling-agent-harnesses/)（12-08）
- [Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [OpenAI《Introducing GPT-6.3 Astra》](https://openai.com/index/introducing-gpt-6-3-astra/)（12-12）
- [OpenClaw CHANGELOG 2026.12.9](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.9.md)、[openclaw releases](https://github.com/openclaw/openclaw/releases.atom)
- [OpenAI Agents SDK v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)
- [MCP SEP-3646（HTTP/2 over STDIO）](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3646)
- [MCP servers v2.8.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)、[MCP Inspector 2.19.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0)
- [GitHub Blog《Copilot Fusion: #1 among coding agents, at one-third the cost》](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)（12-08）
- [Cursor changelog](https://cursor.com/changelog)（12-07）
- [Dify v1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0)
- [Hermes Agent v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)
- [Google《Use your Google AI Ultra plan in eligible coding agents》](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)（12-09）
- [Gemini in Chrome skills 更新](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)（12-10）
- [Interoperable Context 公开信](https://interoperable-context.org/letter)（12-07）
- [Sierra Unity](https://sierra.ai/blog/unity)（12-11）
- [OpenAI ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [playwright-mcp v0.0.87](https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.87)
- [METR《How do AI agents behave when facing human and AI adversaries?》](https://metr.org/notes/2026-12-11-agents-vs-adversaries/)（12-11）
- [OSWorld 提交记录](https://github.com/xlang-ai/OSWorld/commits/main)
- [DeraPage's Blog《GitLab Pushes a Prompt Injection to Every Instance》](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)（12-10，个人博文）
- [Microsoft Security Blog（ClickFix）](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)
- [arXiv 2612.16477《When the Gate Fails》](https://arxiv.org/abs/2612.16477)（12-10，仅读摘要）
