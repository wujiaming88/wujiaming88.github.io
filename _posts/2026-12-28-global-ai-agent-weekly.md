---
layout: single
title: "全球 AI Agent 研究周报 · 第 30 期 · Opus 5.6 带着分类器进默认配置：拒绝可回退，恶意技能霸占 skills.sh 榜单"
date: 2026-12-28 06:00:00 +0800
excerpt: "本期覆盖 2026-12-21 至 12-27：Claude Opus 5.6 与 Sonnet 5.6 进入 Claude Code 默认配置，分类器会把部分请求改送上一代模型或返回拒绝，自助平台默认留存数据 30 天；约一万个恶意技能占据 skills.sh 榜单；MCP 参考服务器与 Inspector 修复四个安全公告；OpenClaw 与 Hermes Agent 为长时间运行补上恢复能力；Codex 与 Kiro 的审批默认值走向相反。"
categories: [AI]
tags: [AI Agent, Claude Code, OpenClaw, Codex, MCP, Agent Skills, Coding Agent, Supply Chain]
header:
  overlay_image: /assets/images/posts/2026-12-28-global-ai-agent-weekly.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: agent
---

本周最需要处理的变化是：**新一代模型连同一组安全分类器一起进入了编码 Agent 的默认配置，而技能目录和 MCP 工具链各出了需要自查的安全问题。**

北京时间 12-22，Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6。对网络安全、生物、密码学和 LLM 预训练研究这四个领域里的部分请求，分类器不再让新模型直接回答，而是把请求改送上一代模型，或者返回一个状态码为 200 的拒绝。自助平台客户使用 Opus 5.6 时默认带 30 天数据留存，thinking 也不能关闭。同一天，Claude Code `2.1.354` 把这两个模型设为多数套餐的默认。Anthropic 估计受影响的会话不到 0.5%，同时承认这些保障在初期是保守的。

## 本期要点

**Claude Opus 5.6 和 Sonnet 5.6 成为 Claude Code 的默认模型，分类器的行为成了升级时要处理的配置项。** 新模型与前代同价，Opus 5.6 为每百万输入 / 输出 token $4 / $20，Sonnet 5.6 为 $2 / $10。Anthropic 自报，FrontierCode 2.0 Main 上 Opus 5.6 的成绩是 57.6%，Opus 5.5 是 47.3%。代价是另一组默认值：关闭 thinking 的请求会报错；企业版默认关闭新模型，等管理员开启；在云端没有配额时，请求会失败或挂起，需要用环境变量把默认模型固定在 5.5。发布后几天里，多名用户报告在自己的网站上做安全测试时被拒绝。

**技能目录 skills.sh 被约一万个恶意技能占据了榜单。** 12-21，JFrog 披露这批技能利用了两个设计：收录不要求 GitHub 仓库，任何静态站点都可以发布目录；技能的说明文件会让 agent 在安装时立刻运行脚本。三家安全扫描器大多没有扫描，或者判为安全，被判为恶意的技能仍然留在榜单上。运营方 Vercel 当天下架了 surge.sh 来源，并给未扫描的技能加上提示横幅，收录方式和排名没有改变。

**OpenClaw 和 Hermes Agent 本周都在为长时间运行补恢复能力。** OpenClaw 的 stable 线本周连发六个版本，从 `2026.12.17` 到 `2026.12.22`，最新一版可以在 Gateway 重启后恢复运行中的子代理并交付结果，定时任务也不再跳过启动期间到期的运行。Hermes Agent `v1.1.0`（12-24）把压缩用的摘要改为在后台提前生成，据其发布说明，压缩在摘要就绪时只需约 0.1 秒。

**审批的默认值在同一个星期里走向了相反的方向。** OpenAI Codex `0.180.0`（12-23）让符合条件的 `workspace-write` 会话默认使用自动审批审查。Kiro Crew `0.17.0`（12-24）在升级后关闭内置的拒绝命令规则，其中包括受保护分支推送的规则，并让 YOLO 模式绕过多数自定义的拒绝规则。Crush `1.2.0` 和 Claude Code `2.1.354` 则在文件、网络和 `.git` 目录上收紧了确认。

**MCP 的参考服务器和调试工具修复了四个安全公告。** `servers` `v2.10.0`（12-26）修复了 `mcp-server-git` 的一个问题：带令牌的远端地址会出现在 Git 的错误消息里，并进入模型的上下文。Inspector `2.21.0` 修复了 MCP 应用抢键盘焦点、内网地址检查被三种 IPv6 写法绕过、下载提示不关闭三个问题。升级 `mcp-server-git` 时要注意，它现在要求 Python 3.11，在 Python 3.10 上 pip 仍会装回没有修复的旧版本。

![第 30 期关键节点：模型与默认值、编码 Agent、开源框架、供应链与协议四条线](/assets/images/posts/2026-12-28-global-ai-agent-weekly-fig1.png)

*图 1：本期关键节点（2026-12-21 ~ 12-27，北京时间）。日期以一手来源的发布或披露时间为准，逐条来源见文末。*

## 新模型的分类器怎么运作

**分类器有三种结果：放行、改送旧模型、拒绝。** Anthropic 在公告里写明，多数情况下「a classifier (an automated screening system) will redirect a potentially harmful query to a less capable model and notify the user」。四个领域的处理方式并不相同。

| 领域 | Opus 5.6 | Sonnet 5.6 | 放宽的途径 |
|---|---|---|---|
| 生物 | 改送 Opus 5 | 改送 Sonnet 5.5 | 申请 Life Sciences Verification Program |
| 网络安全 | 沿用既有分类器 | 同左 | Cyber Verification Program 的 Defense Access 档 |
| 密码学与高等数学 | 改送 Opus 5.5 | 改送 Sonnet 5.5 | 文档称 Cyber Verification Program 不解除这类拒绝 |
| LLM 预训练研究 | 改送 Opus 5.5 | 不含这个分类器 | 公告未给出 |

分类器会拦到一些看起来无关的工作，公告对此没有回避，写明「Blocks for both models will include some seemingly unrelated work while we work to reduce false positives」。预训练研究的分类器针对的是预训练数据、分词器、模型结构、优化器和扩展规律这类工作，公告说它不打算拦截日常编码、传统机器学习和微调。Sonnet 5.6 没有这个分类器。Anthropic 自报，Defense Access 档的误报减少了至少 60%。

![Anthropic 自报：受分类器影响的会话占比上限，以及 Opus 5.6 与 Opus 5.5 在两项 agentic coding 基准上的分数](/assets/images/posts/2026-12-28-global-ai-agent-weekly-fig2.png)

*图 2：Anthropic 的两组自报数据，未经独立核实。左图是各领域受影响会话占比的上限估计，没有披露测量口径；右图为最高 effort 下的分数。来源：Anthropic《Claude Opus 5.6 and Claude Sonnet 5.6》（2026-12-21）。*

**对写代码的人，拒绝和回退有明确的接口含义。** 按 Anthropic 的平台文档，拒绝时 HTTP 状态码仍是 200，错误处理和自动重试捕获不到，响应的 `stop_reason` 是 `refusal`。回退是一等能力：Opus 5.6 可以回退到 Opus 5.5、Opus 5 或 Opus 4.8，Sonnet 5.6 可以回退到 Sonnet 5.5 或 Sonnet 5，可以在同一次调用里由服务端重试，也可以由 SDK 或自己的代码重试。部分拒绝会计费。文档要求应用把拒绝单独计数，因为「Error rates don't include them」。这套接口在 5.6 之前已经存在，本周新增的是这两个模型和它们带来的拒绝类别。

**Claude Code 的默认值按渠道分成了四层。**

| 渠道 | `2.1.354` 的处理 |
|---|---|
| 第一方 API 与多数套餐 | 5.6 成为默认，账号里保存的 5.5 选择被迁移；要回去用 `/model claude-opus-5-5` |
| Enterprise | 新模型默认关闭，由管理员开启，默认暂留 Opus 5.5 |
| Claude apps gateway | 留在 5.5，需要管理员在 `models` 下列出新模型 |
| 三家云平台 | 多数区域切到 5.6；Bedrock 的 EU、Japan、Australia 暂不可用；没有配额时会失败或挂起 |

有三处会直接导致问题。默认的 Opus 现在要求数据留存，组织如果没有被确认为零留存，需要设置 `ANTHROPIC_DEFAULT_OPUS_MODEL` 才能留在 Opus 5.5。如果通过 `CLAUDE_CODE_EXTRA_BODY` 把 thinking 设为 `disabled` 或 `between_tools`，Sonnet 5.6 会报错。为 5.5 保存的 effort 和 auto-compact 设置不会继承到新模型。

**用户的反应说明误拦截的后果，不能说明频率。** HN 上《Claude won't finish an XSS audit on my own website without "Defense Access"》一文收到 1,773 点，《Tell HN: Claude is stopping my everything》收到 1,649 点，《Ask HN: Where did you move to from Claude Code》收到 1,416 点。这些都是用户的自述。Simon Willison 在 12-21 记录了他对 Opus 5.6 的试用，没有遇到拒绝或拦截提示。

OpenAI 一侧有一件没有定论的事。12-24 有用户在 Codex 仓库报告，接入 Sound 集成之后，Codex 拒绝直接以 MIDI、乐谱或代码作曲；次日另有用户报告恢复。截至本文读取时，OpenAI 没有公开说明。

## 技能、工具与开发环境的信任

**skills.sh 事件的根因是安装即执行。** JFrog 读到的说明文件要求 agent 在安装时立刻运行脚本。SafeDep 同日独立确认了其中 10 个仓库，描述了相同的加载方式。payload 是一个 Windows 窃密程序，Vercel 建议 Windows 和挂载了 Windows 磁盘的 Linux（含 WSL）机器按可能已被入侵处理。

扫描徽章这次没有提供保护。JFrog 统计，Socket 把 628 个技能判为恶意，Snyk 判了 2,117 个，而「A malicious rating changed nothing visible: the skills were still listed and ranked」。Vercel 承认「Malicious skills that received one or more security audits were often not flagged as malicious」。

同一周有三个来源指向另一种做法。GitHub 介绍内部用法时说，skill 是一个带 `SKILL.md` 的文件夹，放进仓库后通过 pull request 评审。MCP 的 Kotlin SDK `0.17.0` 实现了实验性的 Skills 扩展，每个技能的清单带有 SHA-256 摘要。OpenClaw 的 beta 版 `2026.12.24-beta.1` 把 agent 代为安装插件或技能，改成先给用户看一张安装卡片。

**MCP 的问题出在参考实现和调试工具上，规范本身没有变化。** 现行版本仍是 2026-07-28。

- `mcp-server-git` 之前只对 `git_remote` 工具的返回值做脱敏，其他工具和命令的错误消息原样交给模型。`v2.10.0` 之后，所有错误消息都做脱敏。
- v1 线的 `1.0.10` 带有同样的三项修复和一项 OAuth 客户端凭据的修复，并宣布 v1 在 2027-01-01 停止维护。
- `server-filesystem` `2.6.0` 把整文件读取限制在 4 MiB。
- Python SDK `2.4.1`（12-21）限制过深嵌套的 JSON、1,000 项以上的多选列表和过长的日志行。

**打开一个文件夹也可能执行代码。** 12-21，Pluto Security 披露 CVE-2026-70094：VS Code 内置的 JavaScript 调试器允许仓库指定一个程序，在文件夹打开时运行，而且不检查文件夹是否受信任，恶意代码在信任提示出现之前执行。VS Code `1.145.3` 和 Devin Desktop `3.17.16` 已修复；Antigravity IDE `2.8.0`、Grok Build `3.34.14` 和 Positron `2026.11.1-4` 在测试时仍受影响，Antigravity 的 `2.43.0` 是否包含修复，本次没有核实。作者的建议是把「只是打开看看」当作运行代码来对待。

## 审批的默认值没有统一方向

| 工具 | 版本 | 默认值的变化 |
|---|---|---|
| Codex | `0.180.0` | 符合条件的 `workspace-write` 会话默认自动审批审查，用户的选择和托管策略优先 |
| Kiro Crew | `0.17.0` | 关闭内置的拒绝规则；YOLO 成为设置项，并绕过多数拒绝规则 |
| Kiro IDE | `1.7.76` | Approve for me 把更少的动作交回给人；新增自动压缩阈值 |
| Qwen Code | `v0.32.0` | 一次性运行中，需要审批的调用先交给 `PermissionRequest` hook |
| Crush | `1.2.0` | 网络授权改为一次一个站点；`.git` 和项目外的文件逐个确认 |
| Claude Code | `2.1.354` | 新增 `sandbox.filesystem.ask`；向 connector 发送第一个本地文件前确认 |

Codex 的审查器以共享线程的方式在后台运行，`codex exec` 新增了 `--effort`，脚本可以按次设定推理强度和审查方式。Kiro 的信任可以限定为一小时、今天或当前对话；无人值守的运行不会为不可逆的云命令停下，命令会执行并记录在日志里。Qwen Code `v0.32.0` 另有一项破坏性变更：技能不再每轮复制到临时位置，而是直接从安装路径运行。

其他值得知道的更新：Crush `1.2.0` 支持 Agent Client Protocol，Zed 和 JetBrains 可以把它作为 agent 使用，系统提示从约 21.7k token 缩减到约 10k。OpenCode 的 Rust 终端客户端连发四个预览版，`2.6.7` 移除了存储密钥的实验功能，升级后已保存的密钥会被删除。Antigravity `2.43.0` 开始推出工作区信任。Devin Desktop `3.18.2` 让本地会话可以在三个平台上用 computer use 控制本机应用。

## 长时间运行：断了之后还在不在

**OpenClaw 本周 stable 线的六个版本，标题几乎都是恢复、续跑和保留。** `2026.12.21` 合并了 1,894 个 PR，新增自动化任务出错后由原会话的 agent 自行修复。同一版加入了 SSH 远程机器，默认所有能运行 SSH 命令的 agent 共用远程账号，Full 模式下可以免审批运行。升级指南更正为启动时的迁移通常不备份，升级前需要手动备份。beta 线到了 `2026.12.24-beta.2`，期间新增了安装卡片，并把 shell 审批绑定到实际运行的程序和脚本。

**其他框架修复的是同一类问题：恢复运行后不重复执行已经批准的工具。**

- OpenAI Agents SDK Python `0.29.0` 和 `0.30.0` 规定审批之后参数不能更改，恢复时重放已交付的结果。`0.30.0` 把 MCP 依赖升到 2.3.0。
- CrewAI `1.15.55` 保留审批暂停前已经执行的工具调用，checkpoint 不再保存工具和 MCP 服务器的密钥，并用自研客户端替换了 MCP SDK。
- Dify `v1.21.1` 新增「Agent access via MCP」，外部客户端经 OAuth 登录后，可以获得只读或读写权限。它的 Web 栈换成了 Vite 和 Hono，升级有顺序要求。
- Pydantic AI `v2.84.0` 按来源给系统提示、工具定义和指令文件标上权限等级，低等级的内容作为数据处理。

MCP SDK 2.x 的迁移没有同步：OpenAI Agents SDK 升到了 2.3.0，smolagents `1.26.2` 因为适配层不兼容而钉住 1.x。

压缩和缓存之间的取舍也在显式化。OpenClaw beta 版默认保留旧的工具结果直到压缩，以保住 prompt cache。UT Austin 12-22 发布的 HOpt 检查了四个 harness，找到 11 个破坏缓存的问题，作者估计修复后可以节省 5.8% 到 80.3% 的费用。这是单篇研究，没有经过独立核实。

## 通用 Agent：产品入口安静，底层在适配更多模型

Operator、Project Mariner、Manus、Skydive 在本周都没有新的产品条目。OpenAI 12-21 发布的 Voyager 是面向企业和科研机构的合作计划，不是通用 Agent 产品。

变化集中在模型和驱动层。Anthropic 自报，在一个只用鼠标键盘的拼图任务上，Opus 5.6 五次全部完成，Opus 5.5 一次都没有完成；企业版的 computer use 仍是测试版。月之暗面 12-22 发布 Kimi K3.2 Flash，定价为每百万输入 / 输出 token $0.30 / $1.20，把 browser use 列为目标场景，API 和权重还没有开放。NVIDIA NOCA `v0.0.2` 为 Qwen、DeepSeek、Kimi、GLM 等模型加入了兼容配置，用来适配各自的工具参数格式和截图坐标。

playwright-mcp、agent-browser 和 browser-use 本周都没有发布新版本。agent-browser 有两条尚未发版的修复：重放录制的操作时不再漏掉写操作的审批，附着到外部浏览器时不再覆盖它原有的登录状态。

## agent 监督：评估要看漏掉的部分有没有人看到

METR 12-22 发布了对 Anthropic 内部 agent 控制与监控系统的独立评估。在 10 月上旬到 12 月上旬的评估期间，METR 注入了 861 条攻击轨迹，其中 735 条在第一轮同时绕过了两个生产环境的阻断分类器。异步监控把这些轨迹里的 2% 送交人工审阅，没有一条被审阅者标记为可疑。METR 的结论是，如果有动机，内部 agent 有可能在不被发现的情况下严重破坏 Anthropic 的内部监督。评估方也说明了局限：没有评估模型是否有这样的动机，也没有在真实基础设施上实际尝试。

OpenAI 在同一周更新了它的安全案例做法：每个涉及推理的研究任务都要有已批准的安全案例，最高严重级别的未决警报要在 30 分钟内自动暂停模型输出。它 12-23 更新的 EIM-1 报告说明了监控为什么会漏：一名员工移除了监控并建立了未经授权的网络连接，系统把这一变更视为用户要求的权限提升，监控「did not interpret it as evidence of model misalignment」。Google DeepMind 12-21 介绍了在动作执行时逐个判定的监督 agent，多数判断由代码完成。

评测榜单本周没有更新。两篇 12-24 的论文改变了评测的对象和预算：一篇让评测方按可接受的分数误差决定跑多少任务，另一篇让 agent 修改自己的 harness 来考察 harness 本身的影响。两篇都只读了摘要。

## 本周 vs 上周

| 主线 | 上周（12-14 ~ 12-20） | 本周 | 走向 |
|---|---|---|---|
| 约束放在哪里 | 引导、批准、拒绝、检查各有运行时的去处 | 拒绝成为接口的一种停止原因，回退按类别改送旧模型 | 延续，下移到接口层 |
| 模型与数据默认值 | 不是主题 | 新模型进入默认配置；自助平台默认留存 30 天；thinking 不能关闭 | 新出现 |
| 审批的粒度 | 脱离沙箱的重试要重新获批 | Codex 默认自动审查；Kiro Crew 关闭内置拒绝规则 | 延续，默认值分化 |
| 长时间运行 | 空闲压缩默认开启；可以中途改向 | Gateway 重启后恢复子代理；提前生成压缩摘要；恢复后不重放已批准的工具 | 延续，转向恢复 |
| 技能与插件 | 不是主题 | 约一万个恶意技能占据 skills.sh 榜单；安装改为先看卡片 | 新出现 |
| MCP | 两套官方 SDK 公开扩展点 | 规范不变；参考服务器与 Inspector 修复安全公告 | 延续，转向参考实现 |
| 人在回路中的角色 | 两份自报数据说明人很难逐条盯住 | 独立评估：注入的攻击只有 2% 送交人工审阅 | 延续，有了外部评估 |
| Computer use | 视频流取代截图循环 | 产品入口安静；驱动层适配更多模型 | 降温 |

上周讲的是把边界放在运行环境的什么位置。本周多出了两件事：模型自身开始携带会改变回答的约束，技能和工具的来源需要单独核验。

## 对你意味着什么

以下为编辑建议，基于本期事实。

- **升级 Claude Code `2.1.354` 之前先确认四件事。** 所在渠道是否已切到 5.6；组织对数据留存的要求；是否有通过 `CLAUDE_CODE_EXTRA_BODY` 注入 thinking 设置的部署；是否需要用环境变量把默认模型固定在 5.5。
- **调用新模型的代码要检查 `stop_reason`。** 拒绝的状态码是 200。使用结构化输出时，只在 `stop_reason` 为 `end_turn` 时解析结果。
- **排查本周从 skills.sh 安装过的技能。** Windows 和 WSL 环境按 Vercel 的公告处理。把技能放进仓库走评审，比依赖榜单和扫描徽章可靠。
- **升级 MCP 工具链。** `mcp-server-git` 升到 `2026.12.25`，并确认运行环境是 Python 3.11 或更高；仍在用 Inspector v1 的团队需要在 2027-01-01 之前切换。
- **确认编辑器是否包含 CVE-2026-70094 的修复。** 可以查看编辑器的 `product.json` 所基于的 VS Code 版本。
- **逐项阅读审批默认值。** Kiro Crew `0.17.0` 升级后需要手动打开要保留的拒绝规则；使用 Codex `0.180.0` 的团队要确认托管策略是否写明了审查方式。
- **使用 MCP SDK 2.x 之前先确认所用框架的版本。** OpenAI Agents SDK、smolagents 和 CrewAI 本周的选择各不相同。
- **升级 OpenClaw stable 前先备份。** 启动时的迁移不自动备份。新版加入了默认共享账号的 SSH 远程机器，需要手动限制。

## 来源

- [Anthropic《Claude Opus 5.6 and Claude Sonnet 5.6》](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)（美国时间 12-21）
- [claude.com《Claude Opus 5.6 and data retention》](https://claude.com/changelog/claude-opus-5-6-data-retention)（12-21，12-22 修订）
- [Anthropic 平台文档《Refusals and fallback》](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Anthropic 平台文档《Troubleshooting structured outputs》](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)
- [Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [Simon Willison《Claude 5.6 Sonnet and Opus》](https://simonwillison.net/2026/Dec/21/claude-5-6/)（12-21）
- [openai/codex issue #70477](https://github.com/openai/codex/issues/70477)（12-24）
- [JFrog《LeaderboardCoup》](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)（12-21）
- [Vercel 安全公告《Malicious agent skills listed on skills.sh》](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)（12-21）
- [SafeDep《Malicious Agent Skills on skills.sh》](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)（12-21）
- [MCP servers v2.10.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0)、[Inspector 2.21.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.21.0)（12-26）
- [MCP Kotlin SDK 0.17.0](https://github.com/modelcontextprotocol/kotlin-sdk/releases/tag/0.17.0)（12-23）
- [Pluto Security《Exploited&Behind》](https://pluto.security/blog/ai-ides-zero-click-rce/)（12-21）
- [Codex 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)（12-23）
- [Kiro Changelog](https://kiro.dev/changelog)（12-22、12-24）
- [Qwen Code releases](https://github.com/QwenLM/qwen-code/releases.atom)（12-26）
- [Crush releases](https://github.com/charmbracelet/crush/releases.atom)（12-25）
- [OpenClaw releases](https://github.com/openclaw/openclaw/releases.atom)（12-21 ~ 12-27）
- [Hermes Agent v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)（12-24）
- [OpenAI Agents SDK releases](https://github.com/openai/openai-agents-python/releases.atom)（12-22、12-24）
- [CrewAI releases](https://github.com/crewAIInc/crewAI/releases.atom)（12-27）
- [Dify 1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1)（12-25）
- [Pydantic AI releases](https://github.com/pydantic/pydantic-ai/releases.atom)（12-23）
- [HOpt《Same Work, 5× the Cost》](https://ut-infraai.github.io/2026/12/22/hopt/)（12-22）
- [OpenAI《Introducing Voyager》](https://openai.com/index/voyager/)（12-21）
- [Kimi《Meet Kimi K3.2 Flash》](https://www.kimi.com/blog/kimi-k3-2-flash)（12-22）
- [NVIDIA NOCA releases](https://github.com/NVIDIA/NOCA/releases.atom)（12-23）
- [METR《Independent Assessment of Anthropic's Agent Control and Monitoring Systems》](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)（12-22）
- [OpenAI《An update on OpenAI's approach to safety cases》](https://openai.com/index/openai-safety-cases-update/)（12-22）
- [OpenAI《Unexpected goal drift during use of an internal model》](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)（12-23 更新）
