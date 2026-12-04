---
layout: single
title: "全球 AI 动态周报 · 第 28 期 · Anthropic 破发后反弹，OpenAI 万亿估值融资遇冷"
date: 2026-12-04 18:30:00 +0800
categories: [AI]
tags: [周报, AI企业研究, 资本, Anthropic, OpenAI, Amazon, MiniMax]
header:
  overlay_image: /assets/images/posts/2026-12-04-global-ai-weekly.png
  overlay_filter: 0.45
  caption: "全球 AI 企业研究周报 · 第 28 期"
excerpt: "窗口 2026-11-27 ~ 12-03；Anthropic 破发后一周反弹 34%，OpenAI 融资目标下调三分之一后仍难关闭；Amazon 发行 130 亿美元可转债，数据中心项目债利差三个月走阔 118bp；Anthropic 推迟下一代模型预训练，MiniMax 把旗舰模型做成国产芯片上能跑的产品。"
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: global-ai
---

这一周，公开市场开始反过来给私募定价。Anthropic 上市第四天跌破发行价，一周后反弹 34%；OpenAI 据报把融资目标从 300 亿美元砍到 200 亿美元、估值从至少 1.4 万亿美元降到 1.25 万亿美元，仍然难以关闭。Amazon 为 AI 资本开支发行 130 亿美元可转债，债券市场则把「AI 债」分成两类：有经营现金流兜底的，三个月利差只多付十几个基点；靠单一项目未来收入还本的，多付一百多个基点。

上周的问题是「谁为资本循环付息」。本周公开价格给出了第一轮答案：付不起新价格的一方，要么降低估值预期，要么换一种融资工具。

> 本期说明：研究过程中取证通道大面积中断，中国头部厂商、应用层与算力硬件的多数公司本期未能完成一手核验，正文只收录已读原文的内容。

## 本期要点

### Anthropic 破发后一周反弹 34%，OpenAI 融资缩水后仍难关闭

Anthropic 11-24 收 81.91 美元、跌破 83 美元发行价；12-02 午后报 109.92 美元，一周上涨 34%，上市以来区间为 73.85 至 115.10 美元。12-01 收 110.76 美元、涨 4.05%，是上市以来的最高收盘；卖方一致目标价为 131.09 美元。反弹并没有解决「谁在承接」的问题：CFO 在 11-27 行权后出售了约 7,520 万美元股票，约 3 亿股将在 12-15 解锁。

同一周，据 FT 报道，OpenAI 在 9 月启动本轮时的目标是 300 亿美元、估值至少 1.4 万亿美元；需求疲弱后于 10 月底下调为 200 亿美元、1.25 万亿美元，认购意愿仍远低于以往几轮，11 月初首次关账约 110 亿美元。OpenAI 没有公开置评，本轮仍在进行。对照它 3 月以 8,520 亿美元估值完成的 1,220 亿美元融资，变化不在公司本身，而在参照物：Anthropic 的公开价格成了前沿实验室估值的上限。

### Amazon 发行 130 亿美元可转债，AI 债券按「谁兜底」分层

Amazon 12-01 宣布、12-02 定价发行 130 亿美元可转换优先票据，2030 年 1 月 15 日到期，票息 0.75%，转股价约 341.23 美元、较定价前收盘溢价 30%；初始购买人还可追加 20 亿美元。发债的背景是过去 12 个月自由现金流为 -424 亿美元，而 2026 年现金资本开支约 2,200 亿美元。用低票息的可转债而不是普通债，等于用「股价上涨后的稀释」换「更低的利息」。

债券市场同时在做区分。Reuters 对 110 只 2029–2033 年到期债券的分析显示，三个月内数据中心项目债利差中位数走阔 118 个基点，大型云公司为 18 个基点、芯片厂商为 30 个基点；Oracle 走阔 178 个基点，Alphabet、Amazon、Meta、Microsoft 只有 15 个基点。Oracle 的 5 年期 CDS 据报道升至 371bp，上期为 355.68bp。

![AI 债券利差三个月变动](/assets/images/posts/2026-12-04-global-ai-weekly-fig1.png)
*图 1：AI 相关债券信用利差的三个月变动（基点）。来源：Reuters 2026-12-02 对 LSEG 数据的分析（110 只 2029–2033 年到期债券），经 The News 转载；数据中心项目债、云公司、芯片厂商为板块中位数，Oracle 与其余四家为各自中位数。*

### Anthropic 推迟下一代模型预训练至少六周

Anthropic CEO Dario Amodei 在 11-30 的文章中表示，下一代前沿模型的预训练从 11 月推迟到 1 月，至少六周，用来改进模型权重的安全防护与对齐质量；公司已把 100 多名从事强化学习、预训练与推理的工程师调往安全和防护岗位，并在滥用分类器改进之前暂停新前沿模型的公开发布。当前在售模型不受影响。12-02，OpenAI 与 Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、Oracle 联合声明支持尽快迁移到后量子密码标准。

### re:Invent：AWS 与 OpenAI 扩大合作，自研芯片分出推理专用一轨

OpenAI 12-01 宣布与 AWS 扩大合作：Cyber 系列模型上架 Amazon Bedrock，OpenAI 出资至多 2,500 万美元为合格客户提供 AWS 额度，每客户 5 万美元，2027-03-31 前有效。AWS 在 re:Invent 推出 Trainium3SR 芯片与配套的 Trn3SR 服务器，专门加速推理，与负责处理输入的 Trainium3 分工；Trainium4 的 UltraServers 预计 2027 年下半年投产。AWS 同时表示计划在 2027 与 2028 年再部署 200 万颗 NVIDIA GPU——自研芯片与外购芯片并行。

### MiniMax M4：旗舰模型首发适配华为与平头哥芯片

MiniMax 12-03 发布 M4：2.74 万亿总参数、每 Token 激活 660 亿。官方称它在华为 950DT 上的吞吐是 GB300 上部署 Kimi‑K3.1 的 3 倍，而 950DT 的 HBM 容量与算力分别只有 GB300 的 50% 与 13%（公司自报）。国内 API 定价为每百万 Token 输入 5 元、输出 20 元。模型权重将在安全评测后的「未来几周」开放，并单独提供 Cyber 版本。当日港股收涨 19%。

## 公开价格如何传回私募与债市

**私募估值有了每日可比的标尺。** 在此之前，一级市场的定价参照是「上一轮」。Anthropic 上市后，市场每天给前沿实验室出一个价；当它一度破发，投资人就能直接质问 1.25 万亿美元是否合理。FT 援引一位同时投资两家的投资人的说法：「Anthropic IPO 最大的输家是 OpenAI。」上期本报记录的是「一级还在抬价、二级与信贷开始定价」的背离；本周这种背离没有以私募降价收场，而是以私募募不满的形式出现。

**债券持有人按现金流的来源分层。** 有多元化业务现金流的大厂，利差变动只有十几个基点；收入要等租约生效或单一客户付款的项目，利差变动超过一百个基点。Oracle 债务规模远高于其产生的现金，被市场归入了后一类。这意味着算力建设的门槛从「有没有订单」转向「订单背后的信用是谁的」。

**融资工具成为竞争变量。** Amazon 在现金流转负的情况下拿到 0.75% 的票息，条件是投资者看好其股价；付不起高息、又没有股价溢价的借款人，只能接受更高的利差或放慢建设。

## 产品节奏与芯片选择

Anthropic 的延迟把「发布节奏」变成了风险管理手段：用至少六周换安全验证的时间，代价是把 100 多名推进前沿的工程师调离原岗位，并给竞争对手留出窗口。对采购方，这意味着「下一个模型何时到」从路线图承诺变成有条件的事项。

芯片一侧有两条相反方向的动作。AWS 在自研芯片里单独分出推理专用的 Trainium3SR，同时继续大规模采购 NVIDIA；MiniMax 则把旗舰模型设计成能在 HBM 与算力都较小的国产芯片上运行——官方称做法是让每 Token 占用的缓存降到约四分之一。上周「去英伟达化」还是创始人的表态，本周它有了参数、价格和吞吐对比，成为可以写进采购清单的产品；不过吞吐倍数是公司自报，采购前仍需第三方复测。

## 本周 vs 上周

| 主线 | 上周（11-20~26） | 本周（11-27~12-03） | 走向 |
|---|---|---|---|
| Anthropic 上市 | 11-24 收 81.91 破发，11-25 盘中低 73.85 | 12-02 午后 109.92，一周 +34% | 反转：破发后反弹 |
| 一级 vs 二级 | 一级仍在抬价，与二级背离 | OpenAI 目标下调三分之一后仍难关闭 | 延续并收紧 |
| AI 信贷定价 | CoreWeave、Oracle 的个券信号 | 数据中心项目债 +118bp，云厂 +18bp | 延续：从个券到板块分化 |
| 超大规模厂商融资 | Oracle 融资 200 亿美元 | Amazon 130 亿美元可转债，票息 0.75% | 新出现：以稀释换低息 |
| 前沿模型 | 无新前沿模型 | Anthropic 推迟预训练、暂停新前沿模型公开发布 | 新出现：主动放慢 |
| 中国「去英伟达化」 | 创始人表态与传闻 | MiniMax M4 首发适配国产芯片 | 延续：从表态到产品 |
| 英伟达治理与个人 agent 入口 | 复职与评级观察；小豆、千问 Go、Muse | 本期未完成核验 | 缺口 |

上周资本市场是在「给循环定价」，本周它开始要求一方按新价格成交。Anthropic 的反弹说明市场并非不认可前沿实验室，被质疑的是没有公开价格的那一家该值多少。

## 对你意味着什么（编辑建议）

- **如果你在一级市场配置 AI**：把 Anthropic 的当日市值当作前沿实验室估值的对照项，而不是上一轮融资额。OpenAI 本轮的目标下调说明，超过公开对标太多的价格需要更长的募集时间或更低的估值。
- **如果你持有或承销 AI 相关债券**：先看还款来源是公司整体现金流，还是单一项目的租约或单一客户的付款。本周的数据是两类利差变动相差 100 个基点以上。
- **如果你在为企业采购算力**：依赖项目融资的数据中心，其成本会随利差上升；签约时把「项目融资是否已交割」列为前置条件。
- **如果你在选模型供应商**：把「下一代模型的发布是否带条件」纳入计划。Anthropic 已明确延迟至少六周；MiniMax 的国产芯片吞吐数据是公司自报，需自行复测。
- **如果你跟踪 Anthropic**：12-15 约 3 亿股解锁是下一个供给节点。

## 来源

- 24/7 Wall St.：Anthropic 一周反弹 34%（2026-12-02）https://247wallst.com/investing/2026/12/02/anthropic-just-rallied-34-in-a-week-the-bulls-say-ant-stock
- 24/7 Wall St.：Anthropic CFO 售股（2026-12-02）https://247wallst.com/investing/2026/12/02/anthropics-cfo-sold-75-million-of-stock-just-8-days-after-the-ipo/
- The Next Web：OpenAI 融资难关闭，转述 FT（2026-12-01）https://thenextweb.com/news/openai-20-billion-funding-round-struggles
- Hürriyet Daily News：Amazon 可转债定价（2026-12-02）https://www.hurriyetdailynews.com/amazon-prices-13-billion-convertible-bond-sale-230061
- Yahoo Finance / 24/7 Wall St.：Amazon 自互联网泡沫期以来首次发行可转债（2026-12-02）https://finance.yahoo.com/markets/stocks/articles/amazon-selling-first-convertible-bonds-150820287.html
- The News：AI 债券抛售，转述 Reuters（2026-12-02）https://www.thenews.com.pk/latest/1426018-huge-divide-comes-undone-as-ai-debt-selloff-starts
- Yahoo Finance / Barchart：Oracle CDS（2026-12-03）https://finance.yahoo.com/markets/stocks/articles/oracle-credit-default-swap-spreads-160013569.html
- GCN：Anthropic 推迟下一代模型预训练（2026-12-03）https://gcn.com/anthropic-delays-next-claude-model/23710/
- OpenAI：后量子密码迁移联合声明（2026-12-02）https://openai.com/index/joint-statement-post-quantum-cryptography/
- OpenAI：OpenAI and AWS expand partnership at re:Invent（2026-12-01）https://openai.com/index/openai-aws-reinvent-2026/
- AWS News Blog：AWS builds for more ambitious agents https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
- MiniMax：M4 官方博客（2026-12-03）https://www.minimax.cn/blog/m4
- The Next Web：MiniMax M4 报道（2026-12-03）https://thenextweb.com/news/minimax-m4-2-7-trillion-model-huawei-ascend-chips
