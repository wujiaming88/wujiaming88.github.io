---
layout: single
title: "全球 AI 动态周报 · 第 29 期 · OpenAI 收入不达目标、算力园区因融资停工，AI 模型发现加密弱点"
date: 2026-12-11 11:50:00 +0800
categories: [AI]
tags: [周报, AI企业研究, 资本, OpenAI, NVIDIA, Anthropic, Google, 算力融资, 后量子密码]
header:
  overlay_image: /assets/images/posts/2026-12-11-global-ai-weekly.png
  overlay_filter: 0.45
  caption: "全球 AI 企业研究周报 · 第 29 期"
excerpt: "窗口 2026-12-04 ~ 12-10；OpenAI 据报季度收入落后内部目标近两成，NVIDIA 季报写明 neocloud 融资延迟、Nscale 暂停为 Anthropic 建设的园区；OpenAI 与 Anthropic 披露模型发现现行加密的弱点，密码迁移提前到 2027 年上半年；Anthropic 推迟下一款前沿模型预训练；Google 企业平台接入 Claude 与 OpenAI 模型。"
toc: true
toc_sticky: true
toc_label: "本期目录"
bucket: global-ai
---

这一周，收入端和融资端被放到一起检验。OpenAI 据报季度收入落后内部目标近两成；NVIDIA 在季报里写明 neocloud 合作方出现融资延迟；为 Anthropic 建设的 Monarch 园区的 Nscale 因融资问题暂停施工。上期本报讨论的是公开价格如何约束私募估值，本周变化的是项目进度。同一周还有一件新事：OpenAI 与 Anthropic 披露，它们的模型在测试中发现了现行互联网加密的弱点。

## 本期要点

### OpenAI 据报季度收入落后内部目标近两成，同周把「收入」定为内部首要指标

12-04，《华尔街日报》援引知情人士报道，OpenAI 截至 11 月底的年化收入约为 500 亿美元，与两个月前基本持平，比内部对第四季度的预期低近 20%。OpenAI 没有公开确认或否认。同日 CNBC 报道了总裁 Greg Brockman 发给全员的备忘录：公司要准备接受上市公司式的审视，最重要的经营指标是收入，内部的首要指标由周活跃用户改为折现后的预期收入；免费与低价档不取消，靠广告和改进订阅漏斗变现。

12-08，Brockman 在公开场合说 2027 年是 OpenAI 上市「最有可能」的年份。上周的问题是 OpenAI 的私募估值定不下来，本周多了一个更基础的变量：收入增速本身。报道发布当天，芯片与 neocloud 股票在盘前下跌，算力链的定价开始直接挂钩 OpenAI 的收入表现。

### NVIDIA 季报写明 neocloud 融资延迟，Nscale 暂停为 Anthropic 建设的园区

NVIDIA 于 12-09 提交了延迟的季报。文件披露，公司对算力链的担保最大毛敞口为 1,180 亿美元，迄今没有发生任何担保付款。另有 320 亿美元的 neocloud 云服务承诺，生效条件是对方先取得融资、算力完成部署并验收；文件写明这些承诺「绝大部分尚未生效」。季报还新增了一句话：neocloud 尤其出现了计划融资的延迟或变化。

12-10，Nscale 表示正在有序缩减西弗吉尼亚州 Monarch Compute Campus 的工作，原因是项目融资，希望 2027 年一季度完成融资。这个园区的初期容量中约三分之一原定供给 Anthropic。

融资变慢时，最先出现的不是担保方的损失，而是新增产能停建。算力建设的门槛，从有没有订单，变成订单背后的项目能不能拿到融资。

### OpenAI 与 Anthropic 披露：模型发现了现行加密的弱点

12-05，OpenAI 与 Anthropic 发表联合声明：两家公司的研究人员在测试未发布模型时，分别发现保护互联网的部分密码学存在弱点。声明说弱点在底层数学之中，一直存在，不影响 NIST 后量子密码标准，对公众不构成即时威胁。两家公司把自身系统迁移到后量子密码的时间，从数年之后提前到 2027 年上半年。

声明没有说明具体发现了什么，只说明了处理方式：先向美国政府报告并协商披露，不公开方法，加强模型的防护。12-08，Anthropic 更新使用政策，禁止用 Claude 开发或改进破密方法，通过审核的安全研究者同样受限。据《纽约时报》援引未具名人士，弱点涉及椭圆曲线密码；两家公司都没有确认这一点。

### Anthropic 更新风险报告：下一款前沿模型预训练推迟到 2027 年 1 月

12-10，Anthropic 更新了 8 月的风险报告。自动化 AI 研发（用模型训练后继模型）的灾难性风险评级从「低」改为「不确定」，理由是没有哪家前沿实验室的安全措施足以阻止资源最充足的攻击者窃取权重，而模型已开始独立做出可直接用于生产的改进。下一代前沿模型的预训练推迟到 1 月；最强的模型在投入使用前有 14 天等待期，训练与运行被放在高受限算力集群。

这是 Anthropic 上市后第一次以公司名义宣布因安全原因推迟前沿模型预训练。与 OpenAI 同一周强调收入纪律相对照，两家公司分别把「节奏」和「收入」写进了对外叙事。

### Google 把企业版 Gemini agent 向全球开放，并在同一平台接入 Claude 与 OpenAI 的模型

12-09，Google 宣布企业版 Gemini agent 向全球开放。它直接进入 Google Workspace，可以连接 Jira、Microsoft 365、Salesforce 等应用，并直接查询 BigQuery、Databricks 与 Snowflake 中的数据。管理员可以选择同时接入 Anthropic 的 Claude Opus 5.5 与 Claude Sonnet 5.5，OpenAI 的模型随后以预览方式接入。

Google 把竞争从模型层挪到了分发与治理层：企业的数据不动，模型可以更换，平台方掌握客户关系和管理入口。同一天，Google 还开始试点让个人 AI Ultra 订阅者在七个第三方编码 agent 中使用 Gemini 4 模型，试点持续到 2027-01-09。

## 算力链的信用由谁兜底

**NVIDIA 的信用支持是有条件的。** 季报列出了三类担保：为 OpenAI 关联方在俄亥俄州园区的租约提供 1,050 亿美元上限的信用支持，条件是该园区独家托管 NVIDIA 设备，OpenAI 取得满意的信用评级时担保终止；95 亿美元的电力与系统担保；35 亿美元的 neocloud 土地、电力与机房租赁担保。三项都以对方完成融资、项目达到可使用状态为前提。

![NVIDIA 对算力链的担保与承诺](/assets/images/posts/2026-12-11-global-ai-weekly-fig1.png)
*图 1：NVIDIA 对算力链的担保与云服务承诺（十亿美元，上限口径）。来源：NVIDIA 2027 财年三季报 10-Q，2026-12-09 提交，数据截至 2026-10-25。担保合计最大毛敞口 1,180 亿美元，迄今未发生担保付款。*

**同一条链上有三种现金流结构。** Broadcom 12-09 公布的季度营收为 354.42 亿美元，其中 AI 半导体收入 223 亿美元、同比增长 245%；它用了 9 亿美元资本开支，得到 133.44 亿美元自由现金流，同时宣布 200 亿美元回购。CoreWeave 12-07 完成超过 95 亿美元融资：30 亿美元股权由 Jane Street 一家认购，43 亿美元贷款的定价为 SOFR 加 300 个基点。Oracle 的 5 年期信用违约互换利差在 12-04 据报道走阔到 384.87 个基点，2036 年到期债券的收益率为 8.91%。

NVIDIA 的 1,180 亿美元是上限，其中多数尚未生效，不能当作已经发生的损失。NVIDIA 当季数据中心收入为 1,076 亿美元、同比增长 110%，说明已建成的容量仍有需求，变慢的是新增项目的融资。

## 密码学冲击如何走到监管与企业

12-02，美国政府有关部门发布声明，称前沿 AI 公司披露了影响部分在用密码学的发现，并要求加快向后量子密码迁移。12-05，OpenAI 与 Anthropic 确认所指就是它们。

规则随后落在产品上。据路透社 12-06 报道，NSA 正在考虑对 AI 密码研究设限，包括敏感岗位要求安全许可、重大发现先报送 NSA。Microsoft 总裁 Brad Smith 12-08 发文，呼吁国会在 2027 年上半年通过联邦 AI 安全立法，并提出云服务商应核验访问模型的客户身份。中国的 MiniMax 也据报因为 M4 模型的密码分析能力需要先完成安全评估，尚未开放模型权重。

两家公司的声明没有点名具体算法，公开信息也不足以判断影响范围。可以确定的是时间表：头部实验室把自己的迁移期限改到了 2027 年上半年。

## 平台、模型与组织

**个人 agent 三家同周推进。** Meta 12-07 宣布个人 AI agent Muse 在欧盟上线，由 Muse Spark 模型驱动，每个 Muse 有独立的云端虚拟计算机。OpenAI 向每月 20 美元的 Plus 订阅者开放 Dots，并在 12-09 为 ChatGPT 增加针对暴力内容对话的更早干预措施，持续违规的账号会被暂停 24 小时。Google 预告将推出面向消费者的个人 agent 体验。

![本周关键事件时间线](/assets/images/posts/2026-12-11-global-ai-weekly-fig2.png)
*图 2：本周关键事件时间线（Asia/Shanghai 日期）。来源：见表后各节所引官方公告与报道。*

**中国头部公司在重排「模型与应用」的组织接口，方向各不相同。** 字节跳动 12-08 据报道撤销了自 2021 年起实行的 BU 制，CEO 梁汝波直接负责 Seed 大模型部门。阿里 12-09 据报道成立企业 AI 事业群，整合千问 Office、钉钉、Qoder 与羚羊四个团队。腾讯 12-04 取消了对员工使用外部模型的额度比例限制，改为按部门 Token 总预算管理；据南方都市报报道，此前的试点方案在一周前提出。

**国产芯片从「能用」走向「对外出租」。** 据报道，华为云面向海外推出了昇腾 950DT 超节点的算力租赁服务。MiniMax 本周开源了 MFlashKV，同时支持 NVIDIA CUDA 与昇腾 950。百度 12-10 发布企业智能体平台 DuMate，并与联通广东签约，目标落地 100 万个席位。

**两条需要保留限定的信息。** 路透社 12-10 援引两名知情人士报道，DeepSeek 考虑以约 2,500 亿美元的估值在上海证券交易所科创板上市，目标 2027-02-06 前递交申请；公司没有回应，时间表与估值尚未最终确定。智谱 12-08 在天津一个「词元工厂」项目的招标中以 14,960.5 万元的报价排名第一，尚未正式定标。

## 应用与具身

应用层的头部公司本周主要靠渠道和地理扩张推进。Harvey 12-04 与覆盖 80 国的法律与税务网络 GA-Alliance 达成合作，同周在迪拜组建团队、扩充首尔团队；12-09，Harvey 与 Sierra 联合发布了一份企业 agent 评估报告。Databricks 12-08 在阿布扎比设立办公室。Midjourney 的 V9 在 12-09 成为默认模型，订阅价不变，但每张高清图消耗的 GPU 分钟数由 1.3 升到 2。

具身智能方面，特斯拉在 12-03 的股东大会上给出了 Optimus 的时间表：「非常有用且规模化制造」的机器人预计在 2027 年第四季度出现，为它准备的 AI5 芯片目标在 2027 年第二季度量产。12-07，特斯拉披露终止了与 SpaceX 的合并谈判，双方未能就条款达成一致，其中包括估值；当日股价下跌 10.36%。AMD 12-08 设立新的 AI Group，并升任 Mark Papermaster 为总裁兼首席技术官。

## 本周 vs 上周

| 主线 | 上周（11-27 ~ 12-03） | 本周（12-04 ~ 12-10） | 走向 |
|---|---|---|---|
| OpenAI 的资本与经营 | 融资目标下调后仍难关闭 | 据报季度收入落后内部目标近两成；2027 年最可能上市 | 延续：从估值争议到收入增速被质疑 |
| AI 信贷定价 | 数据中心项目债利差三个月走阔 118 个基点 | Oracle 信用违约互换利差据报升至 384.87 个基点 | 延续：利差继续走阔 |
| 算力项目的进度 | — | NVIDIA 写明 neocloud 融资延迟；Nscale 暂停园区 | 新出现：从价格信号到项目停工 |
| 后量子密码 | 八家公司联合声明支持迁移 | 两家实验室披露原因，迁移提前到 2027 年上半年 | 新出现 |
| 前沿模型节奏 | Anthropic 推迟下一代模型预训练 | 预训练推迟到 2027 年 1 月；自动化 AI 研发风险改为「不确定」 | 延续并加深 |
| 巨头之间的分发关系 | OpenAI 与 AWS 扩大合作 | Google 企业平台接入 Claude 与 OpenAI 模型 | 新出现：平台方同时分发竞争对手的模型 |
| 国产芯片 | MiniMax M4 首发适配国产芯片 | 华为云据报向海外出租昇腾算力；MiniMax 开源支持昇腾的组件 | 延续 |
| 中国头部组织与个人 agent | 上期未完成核验 | 字节、阿里、腾讯调整组织；Meta、OpenAI、Google 推进个人 agent | 延续：本期补上核验 |

上期本报因研究通道中断，多数公司没有完成核验，表中「上期未完成核验」不表示上周没有动态。上周公开价格开始约束私募估值；本周收入与融资两个缺口开始改变项目进度。

## 对你意味着什么（编辑建议）

- **如果你在配置 AI 算力相关的股票或债券**：把少数客户的收入表现当作算力公司信用的先行指标。本周 OpenAI 的收入报道与芯片、neocloud 股价的下跌发生在同一天。
- **如果你持有 NVIDIA 或它的合作方**：1,180 亿美元担保是上限，多数以对方完成融资为生效条件。季报里新增的「neocloud 融资延迟」一句，比担保总额更值得跟踪。
- **如果你在采购算力**：签约前确认数据中心的项目融资是否已经到位。Nscale 的停工说明合同金额本身不能保证工期。
- **如果你负责企业的安全或合规**：头部实验室已把自身的后量子密码迁移提前到 2027 年上半年。建议先清点系统中的密码依赖，并评估供应商的迁移计划。
- **如果你在为企业选择模型平台**：Google 的企业平台可以在一份合约内使用 Gemini、Claude 与 OpenAI 的模型。换模型变容易了，客户关系和管理入口则留在平台方。
- **如果你在跟踪 OpenAI 的上市**：收入增速与内部指标的调整，是比估值更值得关注的变量。

## 来源

- TechCrunch：OpenAI 年化收入据报道约 500 亿美元（2026-12-04）https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/
- CNBC：Brockman 备忘录（2026-12-04）https://www.cnbc.com/2026/12/04/openai-tells-employees-it-must-lean-into-the-pressures-of-being-public-company.html
- CNBC：OpenAI 收入目标担忧拖累纳斯达克期货（2026-12-04）https://www.cnbc.com/2026/12/04/fears-over-openais-revenue-target-weighs-on-nasdaq-futures.html
- TNW：Brockman 称 OpenAI 最可能于 2027 年上市（2026-12-10）https://thenextweb.com/news/openai-ipo-2027-greg-brockman-fortune-meta-muse
- NVIDIA：2027 财年三季报 10-Q（2026-12-09 提交）https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm
- TechCrunch：Nscale 暂停为 Anthropic 建设的数据中心（2026-12-10）https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/
- OpenAI：与 Anthropic 就密码学进展发表的联合声明（2026-12-05）https://openai.com/index/joint-statement-recent-advances-cryptography
- Anthropic：与 OpenAI 就密码学进展发表的联合声明（2026-12-05）https://www.anthropic.com/news/joint-statement-cryptography
- CRN：Anthropic 与 OpenAI 确认密码学风险（2026-12-07）https://www.crn.com/news/security/2026/anthropic-openai-confirm-cryptography-risk-5-things-to-know
- Unchained（Yahoo 转载）：加密发现涉及椭圆曲线，《纽约时报》报道（2026-12-08）https://www.yahoo.com/news/science/articles/anthropic-openai-encryption-finding-involves-113049428.html
- Reuters（经 CNBC-TV18 转载）：Anthropic 禁止用 Claude 破解加密（2026-12-09）https://www.cnbctv18.com/technology/anthropic-bars-claude-from-being-used-for-breaking-encryption-20051021.htm
- Anthropic：更新风险报告中的评估（2026-12-10）https://www.anthropic.com/news/risk-report-updates
- CISA：关于密码学与网络安全能力近期进展的联合声明（2026-12-02，背景）https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- Microsoft：AI safety can't wait（2026-12-08）https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
- Google：Bringing the Gemini agent to businesses everywhere（2026-12-09）https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/
- Google：AI Ultra 订阅在符合条件的编码 agent 中试用（2026-12-09）https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- Meta：Muse 在欧盟上线（2026-12-07）https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/
- OpenAI：与 Moonshot 合作预防暴力相关伤害（2026-12-09）https://openai.com/index/violence-interventions-in-chatgpt
- Broadcom：2026 财年第四季度业绩（2026-12-09）https://www.prnewswire.com/news-releases/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026-financial-results-and-quarterly-dividend-302962491.html
- CoreWeave：推进融资策略（2026-12-07）https://www.coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027
- IDNFinancials：Oracle 信用违约互换利差上升（2026-12-07）https://www.idnfinancials.com/news/72789/ai-infrastructure-cost-fears-grow-as-oracle-cds-surges
- Tesla：关于终止合并讨论的 8-K（2026-12-07）https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm
- AMD：高管任命 8-K（2026-12-08）https://www.sec.gov/Archives/edgar/data/2488/000000248826000223/amd-20261202.htm
- 36Kr：梁汝波拆除字节 AI 部门的部门壁垒（2026-12-09）https://eu.36kr.com/en/p/4104721621370632
- PANews（转述 Reuters）：DeepSeek 据报考虑约 2,500 亿美元估值 IPO（2026-12-10）https://panews.io/articles/01a25f46-822d-760f-9096-a55278844217
- GitHub：MiniMax-AI/MFlashKV https://raw.githubusercontent.com/MiniMax-AI/MFlashKV/main/README.md
- Harvey：与 GA-Alliance 的合作公告（2026-12-04）https://www.harvey.ai/blog/ga-alliance-announce-the-deployment-of-harveys-ai-platform-that-in-time-could-bring-it-to-over-80-jurisdictions-and-make-it-one-of-the-largest-deployments-globally
- Sierra：Full-Stack AI（2026-12-09）https://sierra.ai/blog/full-stack-ai
