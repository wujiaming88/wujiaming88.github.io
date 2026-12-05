# W.ai 内容手册 · CONTENT.md

> 版本 v1.0（2026-12-05）· 适用范围：`_posts/` 与栏目页
> 读者：写文章的人、AI 编码 Agent
> 用法：本文件说明内容怎样组织，以及哪些 front matter 会改变页面上的字、图和归类。站点应该长什么样见 `DESIGN.md`。组件怎么交互见 `COMPONENT.md`。构建、分支与「不要批量改已发布文章」见 `AGENTS.md`。三份文档冲突时，呈现规则以本文件与 `AGENTS.md` 第 4 节对齐的那一条为准；视觉 token 始终以 `DESIGN.md` 为准。

下面写的都是当前模板真正读取的行为，不是计划中的字段。

---

## 1. 站点上的两类内容

文章都在 `_posts/`，文件名 `YYYY-MM-DD-title.md`，固定链接 `/:year/:month/:day/:title.html`。页面分成两层，首页不要混在同一张卡片网格里：

| 层 | 约数（2026-12-05） | 入口 | 判定 |
|---|---|---|---|
| 周报 | 186 篇，8 条主线 | `/weekly/` 及子目录 | `weekly-category.html` 的结果不是 `none` |
| 深度文章 | 95 篇 | `/articles/` 及子目录 | 同一判定结果为 `none` |

首页「最近一周周报」只收 **7 天内** 的周报。更早的周报只出现在 `/weekly/` 归档。首页「精选」和「最新深度文章」排除全部周报。

周报与深度文章共用 `_layouts/single.html`（阅读进度、目录、封面、正文、相关阅读、上下篇）。差异在栏目归类、首页卡片和目录标题，不在另一套文章布局。

---

## 2. 周报：八条主线

`/weekly/` 导览卡与首页胶囊使用这些名字：

| `bucket` | 栏目路径 | 导览卡标题 | 首页胶囊 |
|---|---|---|---|
| `dynamic` | `/weekly/dynamic/` | AI 动态周报 | AI 动态 |
| `agent` | `/weekly/agent/` | AI Agent 周报 | AI Agent |
| `investment` | `/weekly/investment/` | AI 投资周报 | AI 投资 |
| `startup` | `/weekly/startup/` | AI 创业公司周报 | AI 创业 |
| `industry` | `/weekly/industry/` | AI+产业周报 | AI+产业 |
| `agent-infra` | `/weekly/agent-infra/` | AI Agent 基础设施周报 | Agent 基建 |
| `embodied` | `/weekly/embodied/` | 具身智能机会雷达周报 | 具身智能 |
| `guanggu` | `/weekly/guanggu/` | 武汉光谷资讯周报 | 武汉光谷 |

**归类顺序**（`_includes/weekly-category.html`）：

1. front matter 写了 `bucket:` 就用它，原样输出。
2. 否则看路径：`agent-weekly` → `agent`；`investment-weekly` 或 `-investment` → `investment`；`startup-weekly` 或 `-startup` → `startup`；`industry-weekly` → `industry`；其余路径里含 `weekly` 的 → `dynamic`。
3. 都不是 → `none`（深度文章）。

`agent-infra`、`embodied`、`guanggu` 没有文件名兜底，必须写 `bucket`。`AGENTS.md` 里的 `bucket` 示例只说明「这是系列标识」；首页胶囊和栏目页认的是上表这些短 slug。新系列要同时改：`weekly-category.html`、首页胶囊文案、`/weekly/` 导览卡、对应列表页的 `list_kind` / `bucket`，以及 `search-index.json` 里的中文名。只改文章不改这几处，首页会显示「周报」，搜索里会显示 slug 原文。

**搜索索引的现状**：`search-index.json` 为 `dynamic`、`agent`、`investment`、`startup`、`agent-infra`、`guanggu` 写了中文系列名。`industry` 与 `embodied` 走 `else`，结果列表里的系列名是 slug 本身。发现面板（空搜索）仍显示八条中文系列，不受这一支影响。

列表页：

- `/weekly/`：`list_kind: weekly_all`，收录所有非 `none`。
- 子栏目：`list_kind: weekly` 且 `bucket` 等于上表。

### 2.1 周报页面上读者会看到的骨架

近期周报用同一栏目顺序建立预期（早期各期并不统一，不要为了对齐去改写旧文）：

| 顺序 | 栏目 | 怎么排 |
|---|---|---|
| 1 | 导语 2–3 段 | 首段在样式上更大。点明本周变化，常接上一期的判断 |
| 2 | 本期说明（可选） | 引用块，写取证限制 |
| 3 | 本期要点 | H2，每条一个 H3，序号写在标题里；关键数字放进标题 |
| 4 | 主题分节 | H2 / H3。对比用表格，时间线用图并附图注 |
| 5 | 本周 vs 上周 | 两列表格 |
| 6 | 对你意味着什么（编辑建议） | H2 + 列表 |
| 7 | 来源 | H2 + 列表或表格 |

配合呈现的约定（与 `AGENTS.md` 第 4 节一致）：

- 标题：「系列名 · 第 N 期 · 本期一句话结论」或「系列名 · YYYYMMDD · 结论」。
- `excerpt` 以「窗口 YYYY-MM-DD ~ MM-DD：」开头，接着 3–4 条要点。这句话会出现在首页卡片和搜索结果里。
- 目录标题用 `toc_label: "本期目录"`。
- 表格用标准 Markdown 表。页面脚本会包上横向滚动和复制按钮，不要手写 HTML 表格来「防挤压」。
- 正文引用用 `[n]`，出处放在文末「来源」，不要只在段落里丢一个裸 URL。

---

## 3. 深度文章

`/articles/` 为 `list_kind: article_all`（一切 `none`）。子栏目为 `list_kind: article`，再用 `post-category.html` 把非周报分成：

| 结果 | 首页筛选文案 | 列表 |
|---|---|---|
| `agent` | Agent | `/articles/agent/` |
| `openclaw` | OpenClaw | `/articles/openclaw/` |
| `llm` | LLM / 研究 | `/articles/llm/` |
| `business` | 商业 / 资本 | `/articles/business/` |
| `other` | 其他 | 只出现在「全部」与筛选「其他」 |

这个分桶看的是**路径 + 标题**里的关键词，不看 tags。优先级是 business → llm → openclaw（模块/版本强匹配）→ agent → openclaw 兜底 → other。关键词表在 `_includes/post-category.html`，改分类口径要改那份 include，不要在文章里另造一个同名 `bucket` 指望深度文章分区听它的。周报的 `bucket` 与这里的分桶不是同一个字段。

深度文章没有周报那种固定七段。常用结构是：导语、一行斜体说明证据范围（「本文依据……整理/翻译，截至 YYYY-MM-DD」）、H2 章节、H3 小节、表格与代码、文末来源。H2 用于章，H3 用于节。连续要点用有序列表，对比用表格。

首页「精选文章」先找 `featured: true` 的非周报。当前没有文章写这个字段，所以展示最新一篇非周报。角标是第一分类名，不是「精选」。

---

## 4. Front matter

文章默认 `layout: single`、`author: W.ai`（`_config.yml`）。构建工作流会检查：front matter 从文件第一行开始、有结束分隔符、`header.overlay_image` 指向一个非空本地文件。缺封面的文章过不了部署校验。

`timezone: Asia/Shanghai`，并且 `future: true`。日期请写带 `+0800` 的时间，避免被当成另一天。

### 4.1 会改变页面的字段

```yaml
---
layout: single
title: "文章标题"
date: 2026-12-05 12:00:00 +0800
categories: [AI]          # 见 4.3
tags: [AIAgent]           # 文末「标签：」、卡片上的 #标签、相关阅读
excerpt: "一句话摘要"      # 见第 6 节
author: "W.ai"            # 不写则用站点默认
toc_label: "本期目录"      # 目录按钮上的字；不写则「本页内容」
toc: false                # 整页不要目录时才写
bucket: agent             # 周报系列，取值见第 2 节
featured: true            # 仅非周报；当前无文章使用
difficulty: 进阶          # 入门 | 进阶 | 高级。当前无文章使用
header:
  overlay_image: /assets/images/posts/2026-12-05-example-header.png
  caption: "示意图 | 内容说明；据 XXX 整理，2026-12-05"
---
```

`categories` 在文章头部以纯文本列出（多项用逗号连接），并参与相关阅读的兜底（只用第一个）。Jekyll 仍会为每个分类、标签生成归档页。

`difficulty` 被 `post-meta-badges.html` 读取。头部呈现为文字「难度 进阶」；列表卡上是带颜色的小胶囊。没有这个字段就不渲染。不要为了装饰发明「热门」「NEW」之类的新徽章。

阅读时长不是 front matter，模板按正文估算，见 `COMPONENT.md` 第 8.3 节。

### 4.2 写了也不生效

这些字段在旧文里常见，模板不读，新文章不要依赖：

| 字段 | 现状 |
|---|---|
| `overlay_filter` | 未读取。封面没有额外滤镜 |
| `toc_sticky` | 未读取。目录是否 sticky 只看视口宽度，见 `COMPONENT.md` 第 8.2 节 |
| `minimal_style` | `_config.yml` 里有站点级开关，页面模板不读 |

### 4.3 分类与标签的写法

分类用规范大小写，例如 `AI`、`Research`、`News`、`OpenClaw`。同一概念不要混用 `ai` / `AI`。标签可以更细（产品名、协议名）。卡片上标签会被截断（首页 2 个、列表 3 个），完整列表在文末，但文末标签不可点击。

---

## 5. 封面

每篇文章都要有封面。它同时是文章页头图、首页/列表缩略图，以及 `head.html` 补上的 `og:image` / `twitter:image`（没有封面时，社交图回退到站点 logo）。

| 项 | 约定 |
|---|---|
| 比例 | 16:9。文章页 `<img>` 声明为 1200×675 |
| 常见导出尺寸 | 1344×768 或 2048×1152 |
| 路径 | `/assets/images/posts/` |
| 文件名 | 含日期，如 `2026-12-05-example-header.png` |
| 来源 | 必须是仓库内文件。不要用 Unsplash 或外链图床 |
| 画面 | 主题插画。周报偏科幻场景，深度文章偏复古插画。不要在画面上叠大段标题，标题由页面排 |
| 裁切 | 主体放在中央安全区。列表缩略图会裁成小图 |

**格式暂缓**：新图可以继续用 PNG。把现有约 337MB PNG 库批量转成 WebP/AVIF 不在当前工作里，不要在常规改动中做这件事（与 `AGENTS.md` 一致）。

没有 `overlay_image` 时，列表卡用分类名做色块占位；文章页不渲染 `.post-cover`。部署校验仍要求每篇 `_posts` 都有封面，占位只是模板的退路。

---

## 6. 摘要 `excerpt`

`excerpt` 是卡片和搜索里的那句话，不是正文第一段的替代品。

| 表面 | 怎么用摘要 |
|---|---|
| 首页周报卡 | 去 HTML 后截到约 130 字 |
| 首页精选 | 约 200 字 |
| 首页深度文章卡 | 约 100 字 |
| 列表行卡 | 约 120 字，且最多两行 |
| 搜索索引 | 优先 `excerpt`；空则从正文剥标签，再截到约 120 字 |

周报摘要以时间窗口开头，见第 2.1 节。深度文章用一句能独立成立的话，写清对象和结论。不要把封面图注抄进 `excerpt`。

Jekyll 会在没有手写 `excerpt` 时截正文。手写它，避免卡片抽到表格或图片的替代文本。

---

## 7. 图注 `header.caption`

只出现在文章页封面底部的白字上，不出现在首页卡片上。

写法：「示意图 | 内容说明；据 XXX 整理，日期」。说明这是示意图、原文头图还是数据图，不要让读者把它当成实测截图。

正文里的 `<figure>` / `<figcaption>` 另算：居中、斜体、次要文字色，写成「图 N：内容（来源）」。截图和自制图都要标明是示意还是引自何处。

---

## 8. 来源

研究稿的可信度来自出处。现行呈现没有单独的「来源组件」，来源就是正文末的一节：

- 标题用 H2「来源」。
- 条目用列表或表格，带名称、链接和日期。
- 正文用 `[n]` 指回这一节。
- 数字、星标、版本号写清检索日期。推算和示意要在句内说明，不要伪装成实测。

不要在文末加内部署名、内部流程链接或「本文由某 Agent 生成」之类的注记（`AGENTS.md`：不在正文添加内部署名或内部链接）。

---

## 9. 与呈现有关的写作约定

这些规则决定页面上出现什么，与 `AGENTS.md` 第 4 节一致：

- 对比、清单、时间线用 Markdown 表格，并标明语言才能让代码块高亮：围栏后写 `javascript`、`bash`、`yaml` 等。长命令保持原文。
- 一张图若不是实测界面，图注或相邻句子里写明「示意图」。
- 不批量重写已发布文章来「统一结构」。新文按第 2、3 节写；旧文保持原样。
- 不在常规改动里批量转换封面格式。
- 代码块会得到「复制」按钮；表格会得到横向滚动。作者不需要在 Markdown 里自造按钮。
- Mermaid 使用围栏 `mermaid`。它会被换成图，且不会带复制按钮。主题在页面加载时决定。

相关阅读、上一篇/下一篇由标签、分类和日期自动生成，不能在 front matter 里指定「下一篇」。要让两篇深度文章互相关，使用重叠的 `tags` 或相同的第一个 `categories`。
