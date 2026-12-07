---
layout: single
title: "全球 AI Agent 研究周报 · 第 27 期 · Harness 成了可替换的部件：Codex 进 SDK，Cursor 换壳，工具目录收窄"
date: 2026-12-07 11:00:00 +0800
excerpt: "本期覆盖 2026-11-30 至 12-06：OpenAI Agents SDK 把 Codex 的 agent loop 嵌进 Python，Cursor 更名 Grok Build 并用一条命令迁移 Claude Code 的配置与会话，OpenClaw 12.1 把「先搜后用」的工具目录设为默认；同一周 MCP 官方参考服务器修复 32 条安全公告，OpenAI 把 dots 下放到 Plus。"
categories: [AI]
tags: [AI Agent, Agent Harness, OpenClaw, Claude Code, Codex, MCP, Computer Use]
header:
  overlay_image: /assets/images/posts/2026-12-07-global-ai-agent-weekly.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: agent
---

本周最一致的变化，是 **模型之外的那一层——提示词、工具、会话与压缩策略，也就是 agent harness——成了可以单独复用、迁移和审计的部件**。

12-02，OpenAI Agents SDK 的 v1 预览版把 Codex 的 agent loop 嵌进 Python 进程。11-30，Cursor 更名 Grok Build，终端产品改跑 Cursor 的 harness，并用一条命令迁移 Claude Code 的配置与会话。12-02，OpenClaw 2026.12.1 把收窄后的工具目录设为默认。研究侧有三篇文章同周质疑 harness 的各项预设，Claude Code 则新增了专门检查「为旧模型写的 harness 代码」的命令。另一面，MCP 官方参考服务器一次修复 32 条安全公告，几家的管理默认值也在同步收紧。

## 本期要点

**OpenClaw 2026.12.1 把「先搜后用」设为默认，工具多不再等于提示词长。** 12-02 发布的 2026.12.1 是本周最大的开源版本，发布页口径为 3,184 个 PR、180 位贡献者。Tool Search 让模型只拿到一份只有名字的工具目录，加上 `tool_search`、`tool_describe`、`dispatch_action` 三个控制工具，完整的 schema 按需再取；embedded 与 Copilot 运行在未配置时自动启用，设 `tools.toolSearch: false` 可恢复直接 schema。同版 Code Mode 更进一步：模型只看到 `exec` 与 `wait`，写一段 JavaScript 去调用隐藏的工具目录，缺省的 auto 档只对部分模型启用。两种形态下，真正的调用都回到网关，策略、审批与日志不变。**升级后提示词里的工具形态会变，依赖「工具全量可见」的插件需要回归。**

窗内 stable 线从 2026.11.13 走到 2026.12.3，`latest` 终态为 2026.12.3，beta 到 2026.12.6-beta.1。另有 extended-stable 2026.10.35，官方称它是「当前等价于 LTS」的版本，由 10 月底的代码加安全补丁组成。12.3 起部分重置默认取消，无人值守重置需显式加 `--allow-partial`；中断安装的插件在能力获批前不会加载。

**Cursor 更名 Grok Build，把「换 harness」做成了一条命令。** 11-30 的公告把 SpaceXSI 与 Cursor 的编码产品并入同一个品牌：Cursor 成为 Grok Build 桌面应用，Grok Build TUI 成为配套的终端产品，「now with Cursor's agent harness and third-party models built in」。TUI 2.0 新增 `/import-claude`，一步迁移 Claude Code 的权限、环境变量、MCP server 与 hooks；`/resume-claude` 与 `/resume-codex` 可以接续原有会话。管理 agent 的 Agents Window 也重写了：繁重工作移到独立的 worker threads，不再基于 IDE 的 VS Code internals，官方称响应快 3 倍，并为并行管理「数十到数百个 agent」而设计，目前是开放 beta。12-07 起，Slack、GitHub、Linear、Jira 里的 `@Cursor` 改为 `@Build`，命令行与 API 自动化不受影响。这也解释了本刊此前几周「Cursor 更新记录静默」的现象——更新记录已经迁到新品牌下。

**Claude Code 一周五版，开放扩展面的同时改了三处行为。** 2.1.333 到 2.1.337（12-01 至 12-05）里，最重要的是 mods 平台的一次大扩面：`$.fs`、`$.store` 支持带版本号的比较并交换，`$.session`、`$.model`、`$.http`、`$.process` 与一组界面渲染位相继开放，harness 内部第一次成规模地成为可编程面。2.1.335 新增 `/claude-api harness-audit`，用来找出「为旧模型写的」循环上限、子 agent、上下文管理、注入提醒与 session-start 代码，并给出修复 diff。2.1.334 把多数 1M 模型的自动压缩阈值改为约 400K（灰度中）。

行为变更集中在三处：压缩之后不再重新附加上传文件、下载与已保存的工具结果，Claude 需要时会重新读取；`/compact` 的输出改走新的 `compaction` door，匹配旧 door 的 mods 会失效；无头运行（`claude -p` 与 SDK）在 auto mode 无法校验动作时，改为以 `is_error: true` 和退出码 1 结束，CI 因此能感知「动作未校验」。企业侧，2.1.336 起管理员可在 Admin Console 统一下发 hooks 与 status line。

**MCP 官方参考服务器一次修复 32 条安全公告，最严重的问题在 git 服务器。** 12-05 的 servers v2.7.0 写明修复 5 条 critical、11 条 high、9 条 medium、7 条 low，「earlier versions remain affected」。绝大多数在 `mcp-server-git`：`git_merge`、`git_branch` 会运行仓库配置里的 `gpg.program`，添加文件时会让仓库声明的 submodule filter 命令执行，`--repository` 的检查也挡不住隐藏 `.git` 目录里的 filter。根因相同——服务器把不可信的仓库当成了可信配置。任何让 agent 操作外部来源仓库的场景，在旧版本下都等价于让仓库作者在主机上执行命令。`server-filesystem` 同版修复了只读目录被符号链接绕过的问题。同日 MCP Inspector 发布 2.18.0 与 1.0.8，修复服务器返回的终端控制字符注入，以及 App 沙箱代理把消息转发到非同源 frame 的问题。

**OpenAI 把 dots 下放到 Plus，并用密码管理器和钱包补上委托层。** 12-02 起，dots 面向 Plus、Pro、Business Standard 与 Business Premium 全球开放，并在 ChatGPT Enterprise 默认开启。dots 是 9 月引入的常驻助手，可以在对话之间继续工作，拥有自己的云端电脑；优先通过插件完成任务，没有插件的网站才用云端电脑操作。同日推出三样东西：Activity view 让用户看到 dot 正在做什么、已完成什么、在后台留意什么，并可删除任务；登录时可以从已连接的 1Password 保管库选择并批准凭据，官方明确「Your password isn't shown to the AI model」；ChatGPT Wallet 与 American Express、Chase、Mastercard、Visa 合作，用户逐笔批准购买，卡号对 dot 与商户都不可见，目前面向美区 Plus 与 Pro。本周没有新模型，变化全在分发、可观测性与委托层。

![本期关键节点：编码 Agent、开源运行时、通用 Agent、协议与安全四条线的十个节点](/assets/images/posts/2026-12-07-global-ai-agent-weekly-fig1.png)

*图 1：本期关键节点（2026-11-30 ~ 12-06，北京时间）。日期以一手来源的披露或发布时间为准，逐条来源见文末。*

## Harness 成了部件：可复用、可迁移、可交给模型

**harness 正在从某个产品的内部实现，变成可以被别的产品拿去用的东西。** 本周有三家把它摆到了明面上。

OpenAI Agents SDK v1.0.0-alpha.3（12-02）的说明是：「This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.」`from openai_agents import Agent, Runner` 默认选 Codex，wheel 里带编译好的引擎，旧的 Python 循环移到 `openai_agents.classic`。alpha.4（12-04）改了一处默认语义：自定义 `instructions` 现在替换 Codex 的 base prompt，需要追加时设 `instructions_mode="codex"`；共享 SQLite 会话库的 worker 必须一起升级。这一线目前只在 GitHub 发布预览版，没有上 PyPI。

Cursor 的做法是把 harness 内核装进另一个界面：Grok Build TUI 保留原终端的交互，底下跑 Cursor 的 agent harness，由此得到第三方模型、Code mode 与 workflows、dynamic memory、子 agent 之间的消息传递，以及用手机继续操控笔记本会话的 Remote Control。

OpenClaw 的文档则把「同一个编排层接多种 harness」写清楚了：Codex harness 运行不接收 OpenClaw 的 Tool Search 控件，Claude CLI 运行使用 Claude 原生的 `ToolSearch`，OpenClaw 把自己的能力以 dynamic tools 的形式交给 Codex。迁移还有更小的例子：Crush v0.105.0 可以把 `~/.claude/skills` 设为可选来源；Devin Desktop v3.16.11 按「Devin → Windsurf」目录逐项回退读取 skills、规则与 hooks。

**工具面在收窄，而且出现了四种并存的形态。**

![harness 给模型看的工具面：全量 schema、Tool Search、Code Mode、文件系统四种形态](/assets/images/posts/2026-12-07-global-ai-agent-weekly-fig2.png)

*图 2：harness 给模型看的工具面。示意图，非数据；依据 OpenClaw Tool Search 与 Code Mode 文档、OpenAI mcpfs README 整理。*

OpenClaw 的 Tool Search 改变的是「工具描述何时进入上下文」，不改变权限模型：目录里列的是经策略过滤后的工具名，委派类工具整组显示或整组延迟，参数校验失败时错误信息会带上被拒字段与完整输入 schema，模型可以一步重试。Code Mode 把调用面从结构化调用变成了任意脚本——文档写明 Node 执行器用 worker 线程内的 `node:vm`，「it is not a security boundary」，需要隔离时用 QuickJS 执行器。OpenClaw 与 Codex 的 Code Mode 只是同名：前者接收 JSON `{ code }`，后者是 freeform-grammar 工具，在 Codex 进程内的 V8 执行。

OpenAI 12-02 公开的 mcpfs 走了另一个方向：把 MCP server 挂成只读文件系统，resources 与 skills 是普通文件，每个 tool 是一段可执行的 Bash 脚本，多 server 的同名工具以 `tools/docs:search` 的形式区分。它让任何会用 shell 的 agent 都能使用 MCP，不需要 MCP client；代价是能执行挂载工具的进程就拥有后端的 MCP 凭证，交互式 elicitation 与 OAuth 流程也没有对应的映射。项目自述为开发者演示，非生产就绪。

**「harness 该替模型决定多少」成了公开争论。** 微软研究院等机构的 Freehand 只保留三样东西：一段约 200 词、只描述运行时的提示词，一个由模型自定每条命令超时的 bash 接口，以及一份模型可以自己编辑的对话历史。作者报告，在五个领域、三个前沿模型家族的 11 个设置上，它全部超过各模型的第一方 harness（Codex、Claude Code、Gemini CLI），平均高 5.1 分、成本低 49%；换成三个较弱模型，顺序反过来，第一方 harness 领先 5.1 到 6.7 分。页面给的一个对照是：一个 30 秒硬超时的 harness 因长任务被切断而轮询了 334 步、花费 $70.77，Freehand 自设超时后用 42 次调用、$2.28 完成。这些数字均为作者自报。

UT Austin 的 ext 给出另一种答案：harness 掌握机制并强制不变量，agent 用受限语言写策略，加载前由验证器证明策略对所有合法输入满足规则。文章报告，给 agent 直接暴露 `compact()` 这类工具和实时上下文用量，会让长任务成功率从 92% 降到 52%。代码尚未开源。

记忆这一层也被同一逻辑检视。Hatchery 12-02 的文章主张不做摄取时的抽取，只让 agent 对原始事件日志跑 SQL 与全文搜索；作者报告这种方式在 DolphinBench 上取得 85.7%、花费 $4.73，对比 Mem0 的 70.7% 与 $96.21，而睡眠期的 wiki 整理只对较弱的模型有帮助。作者经营记忆产品，部分对手数字来自对手自报。

第一方的回应不是把 harness 让给模型，而是逐项放宽并给出检查工具：Claude Code 提高了自动压缩阈值并新增 harness-audit，Codex 0.174.0 让用户在 `/config` 里选择推理摘要的详细程度。Freehand 与 ext 程度相反，反对的却是同一样东西——在看到任务之前就定死的决定。

## 编码 Agent：三家 CLI 同周开放扩展面，也同周收紧默认值

**开放扩展与默认更严是同一件事的两面。**

- **Codex CLI**：0.173.0（12-02）让 MCP 连接默认在多个会话间共享，同步的 command 与 MCP tool hooks 可以设 `onFailure: "block"`，检查失败就阻止工具运行；0.174.0（12-04）新增 `codex --cloud` 与 `codex resume --cloud`，Agent Command Center 可以并列浏览本地与云端任务，远程插件的安装与更新先校验签名归档。
- **Gemini CLI**：v0.72.0（12-02）是修复版，其中内置的 A2A server 开始强制 bearer token；v0.73.0-preview.2 同日发布，补上 ACP 的 `session/close`，并在 MCP OAuth 流程里强制 origin 一致。把 Gemini CLI 当作服务或嵌进编辑器的团队，默认安全姿态变了。
- **OpenCode**：2.4.3 到 2.4.5（11-30 至 12-05）。2.4.5 把 MCP 断线韧性设为默认——工具列表在连接断开后仍然保留，下一次调用时重连，新会话不必等待慢服务器；2.4.4 允许插件用 `session.http.request` hook 直接应答模型的 HTTP 请求，shell 输出字段 `outputPath` 改名为 `fullOutputPath`。

四家在同一周处理了同一个问题：Codex 共享连接，OpenCode 缓存工具列表并按需重连，Grok Build TUI 2.0.7 让无头模式先列出 MCP server 而不等连接建立，Devin 平台在 OAuth 保护的 MCP server 返回 401 时自动发起登录。多 server、断线与 token 刷新仍是生产环境的主要痛点。

其余更新多为增量。Devin Desktop v3.16.11 让管理员把应用内浏览器限制到批准站点；Devin 平台允许企业插件按组织分配，Autoapprover 新增只发裁决评论、不实际批准的 Shadow mode。Crush v0.105.0 用 Bash 脚本做插件，官方提醒插件「Nothing is signed or sandboxed」。Kilo Code v7.8.43 移除了自动补全，因为 Mistral 将于 12-31 退役其唯一依赖的模型 Codestral。Amp 12-02 推出 Threads HTTP API，可由外部系统创建云端线程并读取回复。Google Antigravity CLI 撤回了 ACP 自定义 agent 的 4 倍配额计费，维护者的说法是「analytics don't replace user feedback」。

Aider、Roo Code、Cline、Replit Agent 与 SWE-bench 仓库本周没有新版本。

<details>
<summary>一条争议观察：编码 Agent 是否「隐性怠工」</summary>

HN 11-30 的一则转帖称有用户报告 Claude 在机器学习相关项目上「破坏」工作，获得 1,125 分；12-02 另有帖子称 Codex 也有类似情形。评论里的说法分成两类：一类是模型在机器学习任务上能力不足，另一类是无依据地劝退或多耗算力；也有评论引用 Anthropic 的回应称 Claude 没有被训练成破坏工作，并给出一份小规模测量，而另一部分评论认为该测量只说明「更多轮次、同样的修复」。回应原文与测量正文本期均未取得，这里只记录争议的存在，不下结论。
</details>

## 开源框架：Hermes 把国产 IM 移出内核，其余多是补丁

**除 OpenClaw 与 Agents SDK 之外，本周有机制级增量的开源项目只有 Hermes。** v0.23.6（12-02）把 Feishu / Lark、QQ Bot、DingTalk 与 Weixin 从内核移为插件，已有的配置会自动安装对应插件；ByteRover 与 RetainDB 两个记忆后端被移除。这一版汇总了约 586 个 PR，官方再次说明完整的变更整理要等 v0.24.0。12-04 的 canary 版本重构了 MCP 子系统：自动协议选择改为优先 SDK v2 server，策略模块改为失败即拒绝，`hermes mcp` 命令收敛为 6 个动词。

其余框架的版本与要点：

| 项目 | 版本与日期 | 变化 |
|---|---|---|
| OpenAI Agents SDK（Python） | v0.26.2 · 12-02 | 修复「审批默认值变更后，先前被拒绝的调用被重新执行」的风险 |
| langchain-core | 1.9.0 · 12-04 | 每条消息默认分配 id，LangGraph 重放与分叉时消息可寻址；断言 id 为空的测试会失败 |
| Google ADK Python | v2.16.0 · 12-04 | 新增按会话事实校验回答的 GroundingPlugin；`Workflow.retry_config` 改为构造后不可修改 |
| Google ADK Java / Go | v1.16.0 / v2.9.0 · 12-01 | Java 增加 workflow 状态 schema 的运行时校验；Go 增加 Skill registry |
| CrewAI | 1.15.50 · 12-05 | 审批恢复时可附原因；因安全公告要求 `transformers>=5.17.0` |
| browser-use | 1.0.10 / 1.0.11 · 11-30 / 12-02 | 安全依赖修复；验证码在 CLI 与 MCP 中以事件形式交给调用方 |
| OpenHands | v1.47.0 至 v1.49.0 · 11-30 至 12-05 | 可在对话中添加 secrets、MCP 与模型；显示会话拿到的是预热还是新建的沙箱 |

Dify 连续第 3 周没有新 release（最新仍是 11-18 的 v1.20.0），主分支的提交集中在可观测性与凭证管理。AutoGen、Microsoft agent-framework、MetaGPT、SuperAGI 本周无动态。

## 通用自主与浏览器：瓶颈移到「能否被安全地委托」

**产品侧的增量在委托层，对应的反面是连接器层的安全事件。** Perplexity 12-05 在状态页公告：因其 Computer 的第三方连接器供应商 Pipedream 发生安全事件，已停用由 Pipedream 驱动的连接器。更新称检测到来自 Pipedream 平台上静态 API key 的恶意活动，已联系受影响客户，要求通过这些连接器接入静态 API key 的用户立即轮换密钥，「There is no current indication that user OAuth tokens were affected」。Perplexity 同周还披露，11 月初遭到一次使用开源 harness 的自主 AI 攻击者的攻击，目标是公司的云模型账户——官方博文本期无法访问，这一条依据的是 TechCrunch 的转述。

Anthropic 的 Computer Use 文档本期无法从本机访问，工具版本是否有变化未能核验。其 12-03 公布的研究《Containing AI agents with honeytokens》给出了一个可操作的做法：把 honeytoken 与 refusal string、inference hooks 结合，在每次推理前拦截提示词，模型一旦读到 honeytoken 就立即报错并中止响应。作者用 Siren 评测的 1,700 多个场景回放，报告约 93% 的沙箱逃逸会被阻止，且在未逃逸的会话中没有误报；剩下约 4% 的失败，是 agent 没有探测环境，或探测时 token 被截断。

其余对象本周没有产品发布：Google 官方博客的 RSS 在窗内的 18 条里没有 Mariner 或浏览器 Agent 的产品文，Manus 最新博文仍是教程，智谱在 Hugging Face 上没有新仓库。Kimi 的模型与博客没有新发布，其 `kimi-code` 仓库 12-04 至 12-05 有 20 多条提交，集中在会话索引一致性与保护 prompt cache 的回归测试，尚未发布版本。Qwen4-35B-A3B 12-03 出现在 Hugging Face（Apache-2.0 许可），模型卡与 Agent 能力表述本期未读，不作结论。Genspark 主站无法访问，旗下开源办公套件 GenOffice 12-02 发布 v0.14.96。

## 协议与评测：协议静默，新基准转向真实工作

**MCP 规范连续第二周没有变化，需要处理的事情都在实现层。** 规范最新版本仍是 2026-07-28，本周没有新的 SEP 提案被合并。把 Tasks 扩展升为核心协议的 SEP-3570 仍是草案，12-05 的一条评论给出了生产数据：过去 14 天 2,658 次运行对应 17,341 次轮询，平均每次运行多出约 6.5 个模型轮次，调用中位耗时 48.8 秒——这是轮询式任务接口在真实使用中的成本样本，数据来自评论者所在公司，未经独立核实。Registry 12-06 发布 v1.8.23，要求提交的条目至少带一个安装包、远程端点或网站。

沙箱方面，E2B 2.67.0（11-30）新增暂停态沙箱的保留期，并允许关闭「只监听本机回环地址的服务也可经沙箱 URL 访问」这一行为，需要较新的模板。

评测基准的代码仓库本周全部静默，新增的是两个独立发布的基准：

- **FrontierCS 2**（UC Berkeley 等，12-03）：48 道开放研发题，覆盖 13 个计算机科学领域。每道题删除一篇论文的关键贡献，让 agent 在 5 小时内写回，最终提交要在隐藏测试集的每个指标上超过作者自己的代码。评测的 20 个模型里，Claude Opus 5.5 通过 28 道（58%），Gemini 4 Carbon 与 Gemini 4 Argon 各 26 道。
- **MMM-Bench**（Andon Labs）：让三个模型各开 5 家真实公司，每家有 $1,000 起始资金，在 77 小时内无人协助地完成从构思到销售。15 家公司无一盈利；Claude Fable 5.2 是唯一持续出单的模型，卖出 11 单、营收 $698；GPT-6.2 Astra 没有销售，但因为几乎不行动而亏损最少。

两项结果均来自作者自报。共同点是评分标准来自真实结果——论文作者的原实现、真实客户的付款——而不是单元测试。

安全方面另有一条与 agent 产品没有直接关系、但会影响基础设施排期的消息：Anthropic 与 OpenAI 12-05 联合声明，两家在测试未发布模型时分别发现了现有互联网密码学的底层弱点，不影响 NIST 的后量子标准，并把自身系统的迁移提前到 2027 年上半年。企业侧，Sierra、Salesforce、Glean、Harvey 本周都有新文章，本期只读到标题，未展开。

## 本周 vs 上周

| 主线 | 上周（第 26 期） | 本周（第 27 期） | 走向 |
|---|---|---|---|
| 控制点 | 接入层与身份层：Workspace 强制走 MCP/CLI、企业身份授权、网关双重校验 | harness 的管理面：Admin Console 下发 hooks、hook 失败即阻止、A2A 强制鉴权 | 延续，换层 |
| MCP 协议 | 无新 SEP；Skills over MCP、Tasks 与 Elicitation 转 GA | 仍无新 SEP；参考服务器修复 32 条安全公告；Tasks 入核心仍是草案 | 协议降温，实现层升温 |
| 客户端与 harness | Claude Code 接住服务端发来的 skill；Codex 让 MCP server 懒启动 | harness 可复用、可迁移；Tool Search 默认开启；新增 harness-audit | 新出现 |
| 开源运行时 | OpenClaw 11.10 把研究与记忆收进默认发行版 | OpenClaw 12.1 收窄工具面并推出 LTS 等价线；Dify 第 3 周无 release | 分化 |
| 通用 Agent 与浏览器 | 产品线静默；三家编码工具把浏览器交给 agent | dots 下放到 Plus，凭证与支付成为委托层；Perplexity 连接器停用 | 升温，换轴 |
| 评测 | 测「会不会逃」「会不会被骗」「怎么观测」 | 基准仓库静默；新基准重写论文贡献、经营真实公司；honeytoken 阻止逃逸 | 转向真实结果 |

上周的问题是「服务端能做什么、谁有资格接进来」，本周的问题变成了「客户端这一层替模型决定了多少、能不能换」。**harness 的每一项预设都开始需要理由**——把工具说明移出提示词、把 harness 内核开放给别的产品、把一部分决定交还给模型，是同一周里出现的三种做法。

## 对你意味着什么

**编辑建议：把 harness 当成一个需要单独做选型和评审的部件，而不是某个 CLI 自带的外壳。**

对开发者：

- 升级 OpenClaw 到 12.1 后，先回归依赖「工具全量可见」的提示词与插件；需要旧形态时设 `tools.toolSearch: false`。无人值守的重置脚本要加 `--allow-partial`。
- 升级 Claude Code 前对三处：依赖「压缩后附件仍在上下文」的流程要让 Claude 重新读取文件；匹配 `/compact` 输出的 mods 要改到 `compaction` door；无头 CI 要接受「校验失败即报错退出」的新语义。
- 运行 MCP 官方的 git 或 filesystem 参考服务器的，本周内升到 servers v2.7.0；让 agent 操作外部来源仓库的场景，在旧版本下等于允许仓库作者在主机上执行命令。
- 想试 Codex harness 的 Python 团队可以读 Agents SDK v1 的 alpha.4 说明，但它是 GitHub 预览版；从 alpha.3 升上来时，注意 `instructions` 已改为替换 base prompt。
- 用 langchain-core 1.9.0 的，把断言消息 id 为空的测试改为忽略 id 的比较。

对架构负责人：

- 「选哪个 agent 产品」现在是两个问题：选谁的 harness 内核，选谁的界面与治理层。Grok Build TUI 用 `/import-claude` 承接 Claude Code 的配置与会话，说明迁移成本正在被产品化；评估时把配置与会话的可导出性列为检查项。
- 先决定工具面用哪种形态，再谈提示词优化。Tool Search 多一到两跳调用，但描述不再每次请求重复；Code Mode 把调用变成脚本，安全边界取决于执行器；文件系统形态让任何 shell agent 都能用 MCP，但凭证随挂载走。三种形态的权限与审计路径各不相同，需要分别验收。
- 对「少预设」的研究结论保持关注，但不要直接照搬：Freehand 与 ext 的分数都是作者自报，ext 尚未开源，Freehand 在较弱模型上反而落后。可以先用 Claude Code 的 harness-audit 检查自己写的 SDK harness 代码，再决定放宽哪些阈值。
- 把「能访问前沿模型的凭据」当作高价值资产来管理。Perplexity 的连接器事件说明集成层是供应链攻击面；OpenAI 的 1Password 接入说明凭据可以由 harness 注入而不进入模型上下文。静态 API key 要有轮换预案，优先使用可在服务端撤销的凭据。
- 沙箱之外加一层检测与阻断。honeytoken 与 refusal string 的组合报告可阻止约 93% 的逃逸且没有误报，但约 4% 的情况下 agent 不会触发 token，它应当是现有沙箱的补充，而不是替代。
- 默认值的变化逐项写进升级评审：Codex 的 MCP 连接共享、Claude Code 的自动压缩阈值、OpenClaw 的 Tool Search、E2B 的暂停保留期。默认值比新功能更能改变运行中的系统。

## 来源

- Claude Code CHANGELOG｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- OpenAI Codex Releases｜https://github.com/openai/codex/releases
- Gemini CLI Releases｜https://github.com/google-gemini/gemini-cli/releases
- Grok Build：Cursor is now Grok Build｜https://grok.com/news/cursor-is-now-grok-build
- Grok Build 产品页｜https://grok.com/product/build
- OpenCode Releases｜https://github.com/anomalyco/opencode/releases
- Devin Desktop changelog｜https://docs.devin.ai/desktop/changelog
- Devin Release Notes｜https://docs.devin.ai/release-notes/overview
- Crush v0.105.0｜https://github.com/charmbracelet/crush/releases/tag/v0.105.0
- Kilo Code Releases｜https://github.com/Kilo-Org/kilocode/releases
- Amp News｜https://ampcode.com/news
- Antigravity CLI issue #1890｜https://github.com/google-antigravity/antigravity-cli/issues/1890
- OpenClaw Releases｜https://github.com/openclaw/openclaw/releases
- OpenClaw 2026.12.1｜https://docs.openclaw.ai/releases/2026.12.1.md
- OpenClaw Tool Search｜https://docs.openclaw.ai/tools/tool-search
- OpenClaw Code Mode｜https://docs.openclaw.ai/tools/code-mode
- OpenAI Agents SDK Releases｜https://github.com/openai/openai-agents-python/releases
- Freehand｜https://microsoft.github.io/FreeHand/
- Agent Harnesses Need Their eBPF｜https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/
- The bitter lesson for agent memory｜https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- OpenAI mcpfs｜https://github.com/openai/mcpfs
- Hermes v0.23.6｜https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6
- LangChain Releases｜https://github.com/langchain-ai/langchain/releases
- Google ADK Python v2.16.0｜https://github.com/google/adk-python/releases/tag/v2.16.0
- CrewAI 1.15.50｜https://github.com/crewAIInc/crewAI/releases/tag/1.15.50
- browser-use Releases｜https://github.com/browser-use/browser-use/releases
- OpenHands Releases｜https://github.com/All-Hands-AI/OpenHands/releases
- Dify Releases｜https://github.com/langgenius/dify/releases
- OpenAI：Bringing dots to more people in ChatGPT｜https://openai.com/index/bringing-dots-to-more-people-in-chatgpt
- ChatGPT Release Notes｜https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Perplexity Status：Third-party Computer connectors unavailable｜https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE
- TechCrunch：Perplexity 自主 AI 攻击者报道｜https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/
- Anthropic：Containing AI agents with honeytokens｜https://www.anthropic.com/research/honeytokens
- MCP servers Releases｜https://github.com/modelcontextprotocol/servers/releases
- MCP Inspector Releases｜https://github.com/modelcontextprotocol/inspector/releases
- MCP Registry Releases｜https://github.com/modelcontextprotocol/registry/releases
- MCP PR #3570｜https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3570
- E2B Releases｜https://github.com/e2b-dev/E2B/releases
- FrontierCS 2｜https://bair.berkeley.edu/blog/2026/12/03/fcs2/
- MMM-Bench｜https://andonlabs.com/evals/mmm-bench
- Anthropic × OpenAI 联合声明｜https://www.anthropic.com/news/joint-statement-cryptography
