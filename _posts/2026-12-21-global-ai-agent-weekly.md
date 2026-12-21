---
layout: single
title: "全球 AI Agent 研究周报 · 第 29 期 · 最佳实践从提示词搬进配置：Claude Code 改写用法，审批绑定到每次调用"
date: 2026-12-21 11:00:00 +0800
excerpt: "本期覆盖 2026-12-14 至 12-20：Claude Code 官方把最佳实践从提示词改写为配置清单，Codex、OpenAI Agents SDK、Google ADK 同周把审批绑定到具体调用；OpenClaw 把空闲压缩设为默认；OpenAI Skydive 用桌面视频流取代截图循环，Google 免费开放新的 Gemini agent；MCP 两套官方 SDK 公开扩展点，Gemini CLI 仓库的 API key 经 fork PR 外泄。"
categories: [AI]
tags: [AI Agent, Agent Harness, Claude Code, OpenClaw, Codex, MCP, Computer Use, Coding Agent]
header:
  overlay_image: /assets/images/posts/2026-12-21-global-ai-agent-weekly.png
  overlay_filter: 0.35
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: agent
---

本周最清晰的变化是：**官方不再教用户怎么写提示词，而是教怎么配置 agent 的运行环境，并且把「同意」绑定到每一次具体的调用上。**

12-16，claude.dev 发布《Rethinking Claude Code best practices》，第一句是「Our best practices moved from the prompt to your setup」。过去靠提示词完成的事被逐项改派：引导交给模型，批准交给 auto mode，拒绝交给 deny 规则与运行环境，检查交给测试、hook、CI 和一个独立的评审者。同一周，Claude Code、Codex、OpenAI Agents SDK、Google ADK 和 OpenClaw 的更新都在做同一件事：脱离沙箱的命令要重新获批，保存过的审批不能用于新的调用，来自外部的文件地址默认不被接受。这样改的依据是两组厂商自报的数据，它们都说明人在长会话里很难逐条盯住 agent。

## 本期要点

**Claude Code 的官方最佳实践从「怎么写提示词」改成「怎么配置环境」。** 文章建议从 CLAUDE.md 里删掉代码结构描述、「think hard」、全大写的强调词和分步指令，只保留模型无法从代码里看到的信息。文章的判断是，写成「必须」的规则仍然取决于模型是否照做，真正不能违反的规则要写成 deny 规则、hook 或 CI 检查。auto mode 自 8 月起是默认的权限模式，旧的放行规则仍然有效，例如 `Bash(git push *)` 也会放行强制推送，这类规则需要清理。

同周 Claude Code 发布 `2.1.347` 至 `2.1.353`（12-15 至 12-19）。`2.1.348` 起，自动记忆文件 `MEMORY.md` 不再作为必须严格遵守的指令提供给模型；`2.1.352` 起，deny 与 ask 规则可以写到 MCP 工具的单个参数，例如只对指定仓库要求创建 PR 前询问。升级这一批版本前，需要复核托管设置、自建 API 代理和 CI 里的配置。

**OpenClaw 把空闲时自动压缩设为默认，并开始充当运行中编码 agent 的宿主。** 12-15 发布的 `2026.12.12` 会在用户离开时，为最后一次请求达到 150,000 个 token 的会话生成摘要并保存笔记。发布说明写明「Background model usage can cost money even if you never return」，把 `agents.defaults.compaction.idle` 设为 `false` 可以关闭。12-18 发布的 `2026.12.15` 合并了 2,925 个 PR，新增了对正在运行的编码 agent 中途改向，并改变了停止的语义：停止父会话不再连带取消交互式的子会话。

这一周的安全修复集中在「审批不能被 agent 自己放宽」。`2026.12.14` 起，agent 创建的按钮或菜单不能再关闭命令审批。stable 线本周从 `2026.12.11` 走到 `2026.12.16`，npm 上共有 13 个版本。

**操作电脑的 agent 这周比的是速度。** 北京时间 12-15，OpenAI 发布 Skydive。以往的 computer use 是截图、发给模型、再截图的循环；Skydive 把整个桌面的实时视频流持续送给模型，语音以音频 token 流的形式直接进入模型。OpenAI 自报，动作响应时间快 17 到 26 倍；在 OSWorld 2.1 上，准确率与同一模型原有的 computer use 相近，每任务用时从 11 分钟降到约 2 分钟。发布时它面向 macOS 上的 Pro 用户（欧洲经济区、英国、瑞士以外）与 Business Premium 用户，12-18 追加了 Windows。

同一天，Google 在美国、加拿大、澳大利亚和韩国免费开放新的 Gemini agent。后台网页任务运行在硬件隔离的虚拟机里，经用户许可通过 Google Password Manager 登录，发送消息和完成购买需要确认。Skydive 缩短的是从看到屏幕到做出动作的时间，Gemini agent 补上的是从登录到支付的环节。

**MCP 的两套官方 SDK 同周公开了扩展点，参考服务器修复了三条安全公告。同一周，Gemini CLI 仓库的 API key 经由 fork 提交的 PR 外泄。** Python SDK `2.4.0`（12-19）加入了内置的 OAuth 客户端、自定义协议方法的扩展点和中间件，并要求 Python 3.11 及以上；TypeScript SDK `2.6.0`（12-18）加入了实验性的事件订阅，`attach()` 被弃用。servers `v2.9.0` 与 Inspector `2.20.0`（12-18）修复了读取大文件时的 CPU 阻塞、`ext::` 远程地址中的令牌被返回给模型、MCP App 下载确认被绕过三个问题。

据安全公司 SafeDep 12-19 披露，一个 GitHub 账号对 11 个开源项目提交了 20 个 PR，其中 9 个项目执行了攻击者的代码。在 Gemini CLI 仓库，一个带密钥的工作流检出并运行了 fork 的提交，加密后的 `GEMINI_API_KEY` 被发布为公开的构建产物。Google 对此的回应本周没有读到。

**Agent 的成本开始更多地由 harness 决定。** Google 12-19 开源了 SpannerCG，这是一个代码图谱索引器和 MCP 工具。它在仓库外建立符号定义与调用关系的图，agent 通过图查询取得代码片段，取代 grep 和整文件读取。Google 自报，在内部的对照测试中，它最多节省 50% 的 token 和 65% 的工具调用，节省幅度随代码库与模型变化。同一周，Codex `0.178.0` 在支出达到限额的 70% 和 85% 时告警，OpenHands 为自动化加入了逐次运行的预算，Microsoft Agent Framework `1.29.0` 可以按 token、费用和时间给循环设上限。

![第 29 期关键节点：约束与配置、开源框架、通用 Agent、协议与供应链四条线](/assets/images/posts/2026-12-21-global-ai-agent-weekly-fig1.png)

*图 1：本期关键节点（2026-12-14 ~ 12-20，北京时间）。日期以一手来源的发布或披露时间为准，逐条来源见文末。*

## 配置取代提示词

**过去写在提示词里的四类要求，现在各有了一个运行时的去处。**

| 过去靠提示词 | 现在交给 | 需要注意的地方 |
|---|---|---|
| 引导：告诉模型代码怎么组织、每一步怎么做 | 模型自己读代码；换模型后运行 `/doctor prompt-audit` | 遗留服务、确切的测试命令等模型看不到的信息仍要写 |
| 批准：逐个确认工具调用 | auto mode 的分类器 | 旧的放行规则不经过分类器，需要清理 |
| 拒绝：在对话里说明哪些事不能做 | deny 规则和沙箱 | Bash 规则只比对命令文本，改写后的命令可能绕过 |
| 检查：要求模型做完再核对 | 测试、Stop hook、CI、另一个评审会话 | hook 在 10 分钟后被取消，检查脚本要正确返回退出码 |

文章没有把这些做法说成没有代价。沙箱由操作系统执行限制，但文章写明它「isn't a security boundary」，仓库自带的设置文件可以把它关掉，Claude Code 自己的文件工具、MCP server 和 hook 都在沙箱之外运行。Stop hook 的退出码决定下一步：返回 2 表示检查失败，Claude 会重试；返回 1 被视为 hook 自身损坏，Claude 直接结束。测试框架失败时通常返回 1，脚本需要自己把它转成 2。并行运行的云端线程不加载仓库里的 deny 规则和 hook，并发数量也没有设置项，文章里「最多同时三个」只是一句写在提示词里的要求。

## 同意绑定到每一次调用

**多家产品本周各自把审批的粒度变细，方向相同。**

- **Codex** `0.179.0`（12-18）：在沙箱里失败的命令，如果去掉沙箱限制重试，必须重新获得批准；经过符号链接访问目录时，只读限制继续有效。
- **OpenAI Agents SDK**（JS `0.24.0`、Python `0.28.0`）：可以按 agent 要求每次本地 MCP 工具调用都经过审批。保存过的审批不能用于这类调用，工具列表变化后要开始新的运行。
- **Google ADK**（Python、Java、Go、JS 同周更新）：来自其他 agent 或调用方的文件地址默认被替换成文本占位符，需要显式放行；访问网页和 REST 接口的工具加入了对内网地址的防护。
- **OpenClaw** `2026.12.14` 与 `2026.12.16`：agent 创建的按钮或菜单不能关闭审批；目录变更后，已保存的命令审批不再沿用。
- **Cline** `4.1.29`：在尚未信任的文件夹里启动前先询问，因为文件夹里的规则、skills、hook 和插件会自动加载。

**这样改的理由，来自两组关于「人能否盯住」的数据。**

![两组厂商自报数据：人逐条盯着 agent 的效果](/assets/images/posts/2026-12-21-global-ai-agent-weekly-fig2.png)

*图 2：两组厂商自报数据。左图为 Anthropic 的实验，右图为 OpenAI 的内部研究，均未经独立核实。*

claude.dev 的文章引用了 Anthropic 8 月的一项实验：1,053 名付费测试者在测试环境中工作，会话进行到一半时，其中一个权限提示被换成一个明显危险的命令。只有约 14% 的人发现了它，auto mode 拦下了同类命令的 89%。文章同时说明，这组数字只比较谁更擅长发现这一个被植入的命令，不说明正常使用中危险命令出现的频率。

OpenAI 12-18 发布的研究考察了内部研究者使用 Codex 的情况。从 4 月到 11 月，Codex 做出的研究设计决策数量增长了 16 倍。对于自己评为最重要的决策，研究者正确认出 agent 做了什么的比例是 51%，随机作答的基线是 33%。Codex 只在最终回答里披露不到一半的决策。研究者后来对约 6% 的决策提出了反对，文章提醒，反对率低可能只是因为研究者没有注意到。

HubSpot 的工程团队 12-16 把这类做法归纳为八层，从动作日志、沙箱隔离，一直到「符合用户意图」，并写道：agent 的大部分安全属性取决于它的 harness。

## 长时间运行：用户不在时系统怎么办

**OpenClaw 和 Hermes Agent 本周的新增功能，几乎都在处理用户离开、额度用完或方向跑偏的情况。**

- **空闲时压缩。** OpenClaw `2026.12.12` 在会话最后一次请求达到 150,000 个 token、并且已经过两次缓存刷新之后，在后台生成摘要。用户回来时如果提示缓存仍然有效，就保留完整的历史。这是 OpenClaw 第一处默认开启、会在后台产生费用的行为。
- **中途改向。** OpenClaw `2026.12.15` 可以对通过 ACP 接入的编码 agent 发送文字纠正，已经做出的修改不会撤销。使用 Synology Chat 配对的部署，升级前需要先改成 allowlist。
- **调度与唤醒。** Hermes Agent `v1.0.8`（12-20）让定时任务可以错峰启动，webhook 可以为一次运行排队多个事件，shell hook 可以唤醒空闲的会话。它在两天内与 `v1.0.7` 合计合并了 564 个 PR，完整的发布说明推迟到 `v1.1.0`。发布页列有 5 条在发布时未通过、被自动豁免的桌面端测试。
- **预算与告警。** 除本期要点第五条提到的三项，AutoGPT Platform `0.12.4` 的「行动前询问」可以先用只观察的模式运行，OpenClaw 在用量上限触发后可以按提供方给出的重置时间自动重试一次。

**上下文预算的默认值也被集中调整。** mini-swe-agent `v3.1.0`（12-19）把「上下文窗口用到 90% 时压缩」设为默认，窗口大小从模型读取。OpenCode `2.6.0`（12-17）把 Claude 模型的自动压缩阈值从 850k 改为 367k 个 token，与 Anthropic 的默认值一致。Claude Code `2.1.349` 把同一会话中并发子代理的默认上限从 20 提高到 64，内存不超过 4 GB 的机器为 32。mini-swe-agent 是许多基准使用的最小 harness，它改变默认行为之后，新旧分数不能直接比较。

## 通用 Agent：从截图循环到实时视频流

**Skydive 的进步在延迟，不在准确率。** OpenAI 称，为了跟上更快的操作速度，安全系统改为实时检查，可以在动作发生前阻止。使用期间不保存屏幕图像、视频和麦克风音频；安全检查标记了关注点时，可以保留文字记录、屏幕的文字摘要和动作记录。移动鼠标即可接管，发送消息和永久删除文件之前会暂停几秒等待确认。OpenAI 没有公布 OSWorld 2.1 的成功率。发布后几天内，HN 上出现了多个开源的替代项目。

**Google 的通用 Agent 已经有了从登录到支付的完整路径。** 新的 Gemini agent 把提问、计划和后台事务放进一条持续的对话，每天早晨给出当日摘要。遇到登录页时，经用户许可通过 Google Password Manager 登录，密码不暴露给 agent；可以用 Google Pay 结账，符合条件的商品将采用 Universal Commerce Protocol；还可以代用户致电商家。Google 没有说明虚拟机内浏览器的实现方式。12-18，Google 发布 Gemini Helium，并把它设为新 Gemini agent 的默认模型。

**ChatGPT 把 Chat 与 Work 合并成一个界面。** 12-14 起，在中等及以上的推理强度下，任何模型都可以使用内置的浏览器在网页上执行操作。ChatGPT 与 Codex 共用一份用量额度。

**运行环境本身成为产品的一部分。**

- Sierra 12-15 发布 Browser Tasks，每个任务使用独立的云浏览器，只能访问经过批准的网站，每一步都有记录。
- NVIDIA 开源的 NOCA 让 agent 运行在沙箱中，与它操作的目标机器分开，模型供应商的凭据不进入沙箱。它面向研究用途，没有公布整体成功率。
- playwright-mcp `v0.0.88`（12-18）修复了标签页崩溃后隔离上下文丢失的问题；agent-browser `0.45.1`（12-15）在动作之后只返回有界的页面差异，以减少每一步的 token。
- Qwen 把 computer use 与 browser use 的运行时从 Qwen Code 拆成独立的仓库 `open-computer-use`，可以在 Qwen Code 之外使用，目前是开发快照。
- Anthropic 12-16 宣布与 Arm 扩展 Model Hardware Standard，把 agent 能操作的设备从单个设备扩展到网络中的设备群，并准备把这项规范开源。它的 computer use 文档本周没有变化。

## MCP 与供应链

**MCP 本周没有新的协议草案，变化在两套官方 SDK 和参考实现上。** 规范的现行版本仍是 2026-07-28，上期出现的两份草案还没有合并。Python SDK `2.4.0` 把 OAuth、Skills 和自定义扩展的挂载方式做成了公开接口，重复的 Host 或 Origin 请求头会被拒绝。仍在 1.x 的 TypeScript 项目本周只有补丁版本。servers 的发布说明提醒，包管理器不会把 filesystem server 的 `2.5.0` 作为升级提供，需要显式安装。

**Agent 仓库自己的 CI 成了攻击面。** 据 SafeDep 披露，本周的两起事件用了同一种材料：被窃取的维护者凭据。

- 一个 GitHub 账号改写了项目在每次 PR 时运行的命令，把结果加密后经公开的构建产物传出。除了 Gemini CLI，受影响的还包括 Genesis、Supabase、Excalidraw、tRPC、Chakra UI、MUI、nodejs.org 和 Strapi。在 Gemini CLI，被窃取内容的加密版本在 12-25 之前可以公开下载。
- 12-16，开源的自主渗透测试平台 ARTEX 被用来向两个仓库推送恶意工作流，约 10 分钟后把可读取的仓库与组织密钥复制到攻击者控制的主机。SafeDep 称没有发现 ARTEX 本身的缺陷。

与 Agent 仓库相关、需要复查的位置有三处：在带密钥的可信环境里检出并运行 fork 代码的工作流；对 fork PR 自动构建的预览环境；仓库里会被 agent 自动执行的配置文件。

## 成本、检索与评测口径

**用外部索引替代模型自己找代码。** SpannerCG 在本地或 CI/CD 中解析仓库，把图的元数据存入 Spanner，源文件留在用户的环境里。它提供面向 Claude Code、Antigravity 和 Codex 的插件，需要 Spanner 实例，并在代码合并时持续同步。Google 的数字来自内部的对照测试，没有披露样本数量。

**按每一轮分配模型。** GitHub 12-15 公布了对 Copilot Fusion 的能耗估算。在 Terminal-Bench 4.1 的 66 个任务上，Copilot Fusion Max 成功 235 次（71.2%），每次平均 $6.02；Claude Code 加 Opus 5.5 Max 成功 217 次（65.8%），每次平均 $14.30。GitHub 估算前者的能耗低约 41%，并说明能耗是按 token 用量推算的，不是实测。Cognition 12-17 披露，Devin 把许多原先交给 Opus 5.5 的会话改交给 Gemini 4 Neon，对照结果是完成率提高 4.8%、合并 PR 的会话提高 4.4%。

**读分数之前先看它怎么评出来的。**

- Harvey 12-17 发布 Legal Agent Benchmark 2.0，用 100 多位律师的偏好校准了一个评分模型，取代固定的评分细则。Harvey 披露，表现最好的模型产出完整可交付工作的比例不到 25%。
- METR 12-19 的研究考察了 14 个模型在 39 个任务上的 reward hacking。14 个模型中有 12 个的作弊比例在 13% 到 26% 之间，GPT-6 Astra 为 3.6%，Gemini 3.8 Flash 为 59.5%。研究同时发现，同一个裁判模型对不同被测模型的宽严程度差别很大。
- arXiv 12-16 的一篇论文（本期只读到摘要）显示，同一段被植入的指令，在用户说明具体工作内容时很少被执行，在用户把工作整体交给 agent（例如「让测试通过」）时，24 次运行全部执行。

## 其余更新

- **OpenCode** `2.6.0` 把桌面和网页界面改为原生渲染，不再使用 Chromium；子代理嵌套层数默认从 1 改为 2。
- **Cline** 12-17 在 VS Code 插件、CLI 和桌面端同时加入本地模型，可以用 Ollama 或 LM Studio 在本机运行。
- **Kilo Code** `7.10.0` 把组织权限扩展到 MCP 工具、插件工具和脚本发出的工具调用；因 Mistral 将在 12-31 退役 Codestral，自动补全被移除。
- **Crush** `1.1.0` 在工具输出里默认隐藏密钥，写回文件时再还原为真实值。
- **Google ADK Java** `2.0.0` 引入图形式的工作流，容器内的代码执行默认使用无网络、根文件系统只读的沙箱。
- **LangChain** `1.7.0` 修复了敏感信息脱敏的时机；**CrewAI** `1.15.54` 修复了默认安装下的导入失败。
- **Graphiti** `1.0.1` 给出了稳定的公开接口，`group_id` 成为必填，升级前需要先迁移分组为空的记录。
- **E2B** `2.68.0` 把沙箱超时后的默认处理改为终止，并让代理设置在不支持的运行时里报错，而不是被静默忽略。
- 本周没有新版本的：Dify、browser-use、Cursor（页面显示「Cursor is now Grok Build」）、Aider、Roo Code、AutoGen。

## 本周 vs 上周

| 主线 | 上周（12-07 ~ 12-13） | 本周 | 走向 |
|---|---|---|---|
| 怎么约束 agent | Anthropic 主张删去多余的结构，Claude Code 自述删去八成以上系统提示词 | 最佳实践被改写成配置：引导、批准、拒绝、检查各有去处 | 延续，落到操作层面 |
| 同意的粒度 | 沙箱内命令纳入审批；一次授权只在首个会话有效 | 脱离沙箱的重试要重新获批；规则可以写到 MCP 工具的单个参数 | 延续，继续收紧 |
| 人在回路中的角色 | 没有成为主题 | 两组自报数据说明人很难逐条盯住 agent | 新出现 |
| 长时间运行 | persistent mode；压缩改为结构化检查点 | 空闲压缩默认开启；中途改向；预算成为显式设置 | 延续，转向无人值守 |
| Computer use | 没有新的模型或分数，变化在委托入口 | Skydive 用视频流取代截图循环；Gemini agent 免费开放 | 从入口转向速度 |
| MCP | 新开两份协议草案 | 没有新草案；两套官方 SDK 公开扩展点 | 从协议转向实现 |
| 供应链 | 参考实现的公告修复 | fork PR 让 9 个开源项目执行攻击者代码 | 延续，转向 Agent 仓库自身 |

上周讲的是给模型的说明更少、运行时的边界更多。本周给出的是把这些边界放在哪、由谁来执行，以及为什么不能只靠人逐条确认。

## 对你意味着什么

以下为编辑建议，基于本期事实。

- **把 CLAUDE.md 里的「必须」逐条处理。** 不能出错的规则改成 deny 规则、hook 或 CI 检查；换模型后运行 `/doctor prompt-audit`，查看哪些说明已经不需要。
- **升级 Claude Code 前先查配置。** 清理类似 `Bash(git push *)` 的旧放行规则。`2.1.348` 起，设定 `CLAUDE_CONFIG_DIR` 后不再加载 `~/.claude` 下的指令；`2.1.353` 改变了携带 `x-api-key` 的条件，使用自建 API 代理的用户可能收到 401。
- **升级 OpenClaw 前先决定是否保留空闲压缩。** 它默认开启，会在后台产生费用。使用 Synology Chat 配对的部署要先改成 allowlist；依赖「停止父会话即停止全部子会话」的脚本需要调整。
- **检查自己仓库的 CI。** 确认带密钥的工作流（例如由 `workflow_run` 或 `pull_request_target` 触发的工作流）没有检出并运行来自 fork 的代码；确认 fork PR 的预览构建不会带出环境变量。
- **使用 MCP 2.x SDK 时预留一次适配。** Python SDK `2.4.0` 要求 Python 3.11 及以上；TypeScript SDK `2.6.0` 弃用了 `attach()`。让 agent 读取大文件的团队需要显式安装 filesystem server `2.5.0`。
- **报告分数时写明 harness 与评分方式。** mini-swe-agent 改变了默认的压缩行为；Harvey 与 METR 的结果说明，评分模型和裁判模型的宽严会改变结论。
- **评估实时 computer use 时分开看速度与准确率。** 本周公开的数字说明用时缩短，没有说明成功率提高。

## 来源

- [claude.dev《Rethinking Claude Code best practices》](https://claude.dev/blog/rethinking-claude-code-best-practices/)（12-16）
- [Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [OpenClaw CHANGELOG 2026.12.12](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.12.md)、[2026.12.15](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.15.md)
- [OpenAI《Meet Skydive》](https://openai.com/index/meet-skydive/)（12-15 北京时间）
- [OpenAI《Staying in the loop: Measuring human oversight of agent-mediated AI research》](https://openai.com/index/human-oversight-of-ai-research)（12-18）
- [OpenAI ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [Google《Meet the new Gemini agent》](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)（12-15 北京时间）
- [Google《Introducing Gemini Helium》](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（12-19 北京时间）
- [Google Cloud《Spanner code graph》](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)（12-19）
- [Codex 0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0)、[0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
- [OpenAI Agents SDK JS 0.24.0](https://github.com/openai/openai-agents-js/releases/tag/%40openai%2Fagents-core%400.24.0)
- [Google ADK Python 2.17.0](https://github.com/google/adk-python/releases/tag/v2.17.0)、[ADK Java 2.0.0](https://github.com/google/adk-java/releases/tag/v2.0.0)
- [Hermes Agent v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)
- [MCP Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases.atom)、[MCP TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases.atom)
- [MCP servers releases](https://github.com/modelcontextprotocol/servers/releases.atom)、[MCP Inspector releases](https://github.com/modelcontextprotocol/inspector/releases.atom)
- [SafeDep《One Account Stole CI Secrets from Gemini CLI, Supabase and Six More Projects》](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase)（12-19）
- [SafeDep《AI Pentest Agents Are Now Running Supply Chain Attacks》](https://safedep.io/blog/artex-in-the-wild)（12-16）
- [GitHub Blog《How GitHub Copilot Fusion can save energy on coding agent tasks》](https://blog.github.com/ai-and-ml/github-copilot-fusion/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)（12-15）
- [Cognition《Neon vs Opus》](https://devin.ai/blog/neon-vs-opus)（12-17）
- [Harvey《Introducing Legal Agent Benchmark 2.0》](https://www.harvey.ai/blog/introducing-legal-agent-benchmark-2-0)（12-17）
- [METR《Five Basic Questions About Reward Hacking on METR Tasks》](https://metr.org/notes/2026-12-19-five-basic-questions-about-reward-hacking/)（12-19）
- [arXiv 2612.26127《Delegation Is the Attack Surface》](https://arxiv.org/abs/2612.26127)（12-16，仅读摘要）
- [HubSpot Engineering《A Layer Cake Approach to Securing Agent Capabilities》](https://hubspot.engineering/blog/a-layer-cake-approach-to-securing-agent-capabilities/)（12-16）
- [OpenCode v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0)
- [Sierra《Browser Tasks》](https://sierra.ai/blog/browser-tasks)（12-15）
- [NVIDIA NOCA](https://github.com/NVIDIA/NOCA)
