---
layout: single
title: "AI+产业周报 · 20261204 · 闸门装在 agent 外面，批准与留证不交给模型"
date: 2026-12-04 18:15:53 +0800
categories:
  - AI
tags:
  - AI 落地
  - 工业制造
  - Agent 商务
  - 智能体治理
  - 教育AI
  - 运行时安全
bucket: industry
header:
  overlay_image: /assets/images/posts/2026-12-04-ai-industry-weekly-header.png
  overlay_filter: 0.35
  caption: "闸门装在了 agent 外面，批准与留证留在了平台里"
excerpt: "2026-11-27 ~ 12-03：银行条款、工业运行时、支付平台不约而同把批准与留证移到 agent 之外；黑五 agent 结账占比不到 1%；八州家长起诉 Google。"
toc: true
toc_sticky: true
toc_label: "本期目录"
---

上周的问题是「放行到多小的单位、按什么结算」。这一周的问题变成了：**批准留在哪一层，越权谁来拦，事后拿什么作证。四个行业给出的答案相同：不留在 agent 里。**

银行把它写进条款。工业把它做进运行时：Rockwell 与 NVIDIA 的演示让 agent 在工厂边缘完全离线生成 PLC 代码，能碰到什么由 agent 之外的另一层决定。支付与企业软件把它做进平台：每一笔扣款先取得买家批准，批准记录由平台保存。反例来自学校：Google 的管理后台没有「只用搜索、不用 AI」的选项，学区只能自己在外围想办法。

## 本期要点

### 1. 美国银行把 agent 写成「你的代理人」，并给自己留下登记与封禁权

富国银行客户协议第 15 条的原文本周可以读到。条款规定，客户一旦授权某个 agent 代为行动，它发起的指令就「视为由你直接发起并授权，无需进一步验证」，银行没有义务核实；使用 agent 的风险由客户自担，客户要自己监控 agent，并对它的误读、越权和非预期行动负责。上期的二手摘录里没有的一条是：银行保留权利要求客户「向我们登记你的 AI Agent」，可以更改或收回面向 agent 的接口，也可以限制、暂停或终止 agent 的访问。

这条线在本周从合同延伸到了国会和法庭。12 月 2 日的国会听证上，支付公司 FIS 主张按支付轨道的既有规则分配责任，不需要新联邦法；Lead Bank 主张责任跟随出错的环节，并建议由银行在批准付款前执行客户设定的金额上限。12 月 3 日公布的一份法律分析则指出，个人账户的借记卡交易受联邦法规约束，诉讼中仍由银行承担证明「已授权」的责任。条款与法律谁说了算，要等诉讼来定。

### 2. 工业侧把 agent 关进「外面的闸门」，代码对不对仍是空白

12 月 3 日，Rockwell 展示了与 NVIDIA 的集成：agent 在工厂边缘的 GPU 工控机上完全离线生成 PLC 代码，工厂数据和专有代码不出场。承担防护的是由 CNCF 托管的开放运行时 OpenShell——每个 agent 运行在隔离环境里，能访问哪些文件、网络、凭证和系统由它控制，而且这些防护在 agent 之外强制执行，默认拒绝，越权的尝试会被阻断并留下记录。

同一周，Synopsys、ServiceNow 和 CrowdStrike 也接入了 OpenShell；其中 Synopsys 还给出了评估 agent 的办法：由验证引擎判定结果，自动发现测试套件的缺口。差别值得注意：芯片设计有验证引擎作锚，PLC 代码生成这一边，Rockwell 没有披露生成的代码如何验证、如何回滚，也没有价格和发布日期。闸门能拦住越权，拦不住写错。

### 3. 黑五有了第一组分口径的成交数据：agent 结账不到 1%

风控公司 Accertify 的数据显示，黑五当天 55% 的零售商户出现过由 agent 完成的结账，但这类交易占全部购买的比例远低于 1%；支付平台 Adyen 称其平台黑五至网络星期一的 agent 交易不到 0.5%。另一边，Salesforce 估计 23% 的假日订单受 AI 影响。三个数字并不矛盾：「受 AI 影响」说的是下单前接触过 AI，「agent 结账」说的是钱由 agent 操作付出，两者相差两个数量级。

计量本身也开始成为生意。12 月 3 日，NIQ 与 Similarweb 推出测量产品，把「购物者问了 AI 什么、AI 推荐了什么、带来了多少访问和销售」连成一条链，被推荐、被引流、被成交分别计价。

### 4. 学校与 Google 的争议升级为联邦诉讼，采购端改用「结果挂钩」

12 月 1 日，八个州的家长在德州联邦法院对 Google 提起集体诉讼，不要求赔偿，请求法院下令从教育产品中移除 Gemini，或者让学校和家长可以控制学生是否接触 AI。三天后，纽约市承认已经在学生设备上屏蔽了 Google 搜索里的 AI 功能，但拒绝说明做法；市长顾问的原话是，事情并不是「Google 过来说：这是控制开关」。Google 的回应是，学校要用搜索就得连同 Gemini 一起启用，「没有只使用搜索而不使用 AI 的选项」。

学区各自加闸，效果并不彻底：洛杉矶用第三方过滤工具，麦迪逊用网络过滤，芝加哥在学生账号层屏蔽，纽约市承认学生在个人设备上仍可能访问。采购一端出现了另一种做法：哈佛大学的一个项目选中 6 个学区，在 30 个月里用「结果导向合同」采购 AI 教育工具，合同至少 40% 的金额直接挂钩学生的学习结果，而不是按许可数或使用量付款。

### 5. 中国把「稳慎」写进基础教育顶层文件，并定下评价口径

12 月 2 日，中办、国办发布《关于深入推进基础教育高质量发展的意见》，其中一节标题就是「稳慎推进人工智能应用」：建好国家教育大数据中心和国家中小学智慧教育平台，稳妥推进 AI 融入教育教学和学校治理，赋能「教、学、管、评、研」，加强学生的 AI 素养教育。此前两天公开的教育部《中小学生人工智能素养框架（2026 年版）》则把 AI 素养纳入教育质量评估体系和学生综合素质评价体系，并建立分学段、分层级的常态化监测，同时明确「切忌将学段要求演变为新的应试指标」。

两份文件合起来看，节奏由中央定为「稳慎」，承载集中在国家和省级平台，评价进入综合素质评价但不新增一门考试。文件没有给出预算数字；两份文件的原页本期都没有取到，读到的是转载全文。

## 分行业看

![本周各一级行业「有料」对象数柱状图：工业制造 36、商业与公共服务 28、创意与内容 26、教育科研与政策 23](/assets/images/posts/2026-12-04-ai-industry-weekly-fig1.png)

*图 1：本周各一级行业「有料」对象数（2026-11-27~12-03）。口径为窗内至少有 1 条可核条目的对象，同一主体不重复计，共 113 个。这是覆盖广度指标，不是行业景气指标。数据来源：本期母稿 §1.1；原始数据 `charts/data-industry-covered.csv`。*

![闸门装在 agent 外面：条款层、运行时层、平台层、账户行层四层围住只负责提出动作的 agent](/assets/images/posts/2026-12-04-ai-industry-weekly-fig2.png)

*图 2：闸门装在 agent 外面——本周出现的四层（示意图，非数据，依据本期母稿 §2 各案例原文描述绘制）。*

### 工业制造：接口交给 MCP 和 OpenShell，人形的闸门在集成商手里

工程软件这一周集中开放 agent 接口。PTC 12 月 1 日发布 10 多个新的 AI agents 与 MCP tools，Windchill、Onshape、Arena 都提供 MCP Server，Codebeamer 的 MCP Server 只给 agent 只读访问。Emerson 为 AspenTech 的 AVA 增加了编排能力，agent 调用 HYSYS、PIMS 的既有模型求解，结果由工程师在原应用里判断。云仿真公司 SimScale 披露了一组采用数字：平台上约 10% 的 CAD 操作由 agent 完成，迄今约 2 万次 agent 运行仿真。四家都没有公布 agent 怎么计价。OPC Foundation、PLCopen、IEC 这些工业标准组织本周没有新规范。

中国这一周把「工业智能体」做成了可计数的目标。工信部办公厅 12 月 2 日发出「智赋万企」通知，据媒体转述，到 2028 年底要开发不少于 1000 个工业智能体、服务不少于 2 万家中小企业，并鼓励「前线部署工程师」驻企服务，把「部署验证」写进服务流程。格创东智同期的说法与之呼应：把数据模型、业务规则和场景模板做成可复用组件，再由驻场工程师适配到不同工厂。官网原文本期未取到。

人形机器人本周有三条具名落地，集成工作都由第三方承担：系统集成商 PIA Automation 把 AGIBOT 的机器人放进西门子安贝格工厂的继电器线做上料试点，六分钟完成一个循环，现阶段仍需大量单独编程；集成商 Asylon 拿到美国空军 18 个月的合同，把 Agility 的 Digit 与无人机、四足组成检查队；宇树与中石油昆仑制造等注册了合资公司，面向油气高危场景。业主这边更谨慎：现代汽车 12 月 3 日蔚山电动车厂竣工，总装线上用的是 12 台协作机器人，同日郑义宣表示「目前没有引进特定数量 Atlas 的计划」。

能算账的改造发生在存量设备上。施耐德与雀巢称，在瑞士一家咖啡厂试点，每台空调箱节能最高 50%、回收期不到两年，方案设计为扩展到 300 多家工厂。西门子上期发布的工程 agent 本周没有后续稿。

### 创意与内容：成本、授权、分发三本账被分开算

生成的成本第一次被单独标价。Canva 的一位工程师披露，每天审核数十万张素材图片的工作，从按 token 调用外部大模型改为按小时租用 GPU、自己托管一个微调过的小模型，成本下降约 85%。昆仑万维董事长称，AI 短剧的单部成本已降到约 10 万元，同等情景的真人短剧接近 200 万元。字节同期调整了剪映系的负责人，媒体分析认为，这是把「会员制、几乎零边际成本的剪辑工具」和「每次生成都要付推理成本的产品」放到一本账里。

授权开始区分「制作复制品」和「使用复制品」。英国演员工会 Equity 与制片方协会 Pact 达成协议，会员投票 98% 赞成：扫描表演者须提前 48 小时通知，数字复制品的制作与使用分别付费，使用期从 15 年缩短到 10 年。音乐领域的争议转向以日志为证：纽约一家联邦法院 12 月 1 日下令，Udio 须在 12 月 18 日前向索尼音乐交出用户提示与生成曲目的日志样本，由中立统计学家设计抽样。平台侧，TIDAL 将删除的全 AI 曲目规模更新为约 2,900 万首，美国音乐家联合会公开声援。

降本不等于创收。国内首部拿到公映许可证的 AI 全流程院线长片《三星堆：未来往事》累计票房 122.9 万元，而制片人此前称制作成本超过千万元。欧盟委员会 12 月 3 日对 Meta 作出初步认定，称其应用上存在数百万条、大量使用 AI 生成内容的欺骗性广告。

### 商业与公共服务：账户行自己管限额，企业软件按「动作」计价

除了要点里的银行条款，本周还有两层新的落点。一层是账户行：TrueLayer 与 Papa John's、Mastercard 与泰国开泰银行的两条试点，都把付款确认和限额放在银行一侧，由银行逐笔核对，agent 只能发起请求，资金不经过卡组织网络。另一层是平台：AWS 11 月 29 日扩展的支付服务要求每笔扣款先取得买家对物品与总额的批准，批准记录由平台签名保存，卡号不经过 agent；Shopify 则把 agent 渠道订单的结账信息自动附进拒付抗辩。Salesforce 12 月 2 日公布外部 agent 的定价：所有 agent 必须注册并表明身份，企业 agent 按动作计费，标准动作每次 0.01 美元，涉及多条记录或触发自动化的动作每次 0.10 美元。

规模上仍有冷水。Accertify 的数据里，Meta 的 Muse 一家约占检出 agent 订单的 70%；Stripe 只给出了增速，没有公布绝对金额；亚马逊封禁了包括 Muse 在内的多家 agent。阿联酋 11 月 27 日公布了联邦 agent 平台的首批 17 家伙伴，并以国家 AI 网关作为查询批准供应商的统一入口。

### 教育科研：学区自己加闸，韩国考场看到执行成本

除了要点里的诉讼与采购，本周还有三类增量。联邦层面在做减法：美国教育部 12 月 3 日一次性撤销 118 份非约束性指导文件，其中包括 2024 年关于 AI 偏见与民权的指导，教育部称这不改变任何法定要求。地方层面的决定在推迟：马里兰州 Anne Arundel 县的教育委员会把 AI 政策表决推迟到最早 2027 年 1 月 13 日。

研究给出了可用于合同指标。剑桥大学出版社与考评部的一项研究发现，AI 导师的数学回答准确率为 93%，但反馈准确率为 88%，有时会在学生答错时表扬学生。

执行层的成本在韩国显现。韩国教育部数据显示，本届高考共查处 474 件作弊，比上一年多 195 件，其中与智能设备有关的从 31 件增至 112 件；教育部称需要约 400 亿韩元的追加预算配置探测设备。教师团体 12 月 1 日要求中止把校内考试监考提升到高考水平的指引，称部分学校不得不重印试卷或调整考试日程。

## 本周 vs 上周

上周各方在定义「一个单元卖多少钱、出了事算谁」。这一周，单元没有变，变化发生在单元的旁边：谁来按批准、谁拦住越界、事后拿什么作证。

| 主线 | 上周（11-20~11-26） | 本周（11-27~12-03） | 走向 |
|---|---|---|---|
| 交付与治理 | AI 切到工位与许可 | 闸门移到 agent 之外的运行时 | 从「切单元」到「单元外面加闸」 |
| 计价方式 | 订阅叠加许可、按调用 | 按动作计价，有副作用的动作定十倍价 | 从「调用」到「动作」 |
| 责任归属 | 大行把 agent 误操作写成客户自担 | 条款原文新增登记与封禁权，国会听证给出三种口径 | 从「谁承担」到「谁举证、谁拦」 |
| Agent 商务 | 零售商自建网关、支付机构发虚拟卡 | 平台保存批准记录，账户行执行限额 | 从「谁发凭证」到「谁保存批准」 |
| 成交规模 | agent 成交不足 1% 的流量 | 远低于 1% 的购买，不到 0.5% 的交易 | 延续，样本增多 |
| 教育入口 | 学区威胁弃用、员工请愿 | 八州家长起诉，合同 40% 挂钩结果 | 从「要求拆」到「上法院、改合同」 |
| 中国政策节奏 | 地方方案与部委通知 | 中办国办定「稳慎」，部委定评价与供给目标 | 从「地方」到「中央与部委」 |
| 人形机器人 | 展会演示为主 | 落地均由集成商承担 | 延续降温 |
| 创意授权 | 按「是否 100% AI」处置 | 日志样本成为证据，制作与使用分开付费 | 从「分类」到「按证据与用途」 |
| 工程标准 | 工程语义标准合并 | 标准组织静默，MCP 与 OpenShell 主导接口 | 从「工业标准」到「IT 标准」 |

一句话收束：**单元定了，闸门就建在单元外面。** 仍未回答的是闸门之内的事——生成的代码对不对、内容是不是复现、学生有没有真的学到东西。

## 对你意味着什么（编辑建议）

以下是编辑部基于本周事实的判断，不是本周发生的事实：

1. **在方案架构里单独画出 agent 之外的治理层。** 登记、允许做什么、上限多少、出了事怎么撤销，这四件事不要写在模型的提示词里。银行条款、OpenShell、AWS 和 Salesforce 在同一周把它们放在了 agent 够不着的位置。
2. **把「谁保存批准记录」写进合同。** AWS 保存签名的批准记录，Shopify 把结账信息附进拒付抗辩，富国银行要求客户自己保留撤销授权的证据。做 agent 支付或代操作的产品，先确定记录由谁保存、争议时能不能拿出来。
3. **不要把「拦住越权」当成「做得正确」。** OpenShell 管的是访问权限。采购工程 agent 时，验证和回滚仍要单独问：Rockwell 本周没有回答，Synopsys 给出了以验证引擎为锚的办法。
4. **按动作而不是按席位预估 agent 的成本。** Salesforce 对触发自动化的动作定了十倍价格。编排 agent 时减少链式自动化，直接影响账单。
5. **预算押在「被 AI 推荐」，用分口径指标衡量「被 agent 成交」。** 23% 与不到 1% 同时成立。今年的假日数据已经把两者分开，明年的对比基线会是明年黑五。
6. **做教育或政务类平台，给客户留一个真正的开关。** Google 不提供「只用搜索」的选项，结果是学区自行加闸、家长起诉、议员致函。提供开关或登记入口的一方，把冲突留在了合同里。
7. **教育项目的付款方式要为「结果挂钩」做准备。** 已有 6 个学区要求合同至少 40% 的金额挂钩学习结果。能证明效果的厂商会拿到合同，只证明使用量的厂商会失分。

## 来源

**工业制造**
- Rockwell Automation × NVIDIA（PR Newswire）｜2026-12-03｜https://www.prnewswire.com/news-releases/rockwell-automation-demonstrates-secure-fully-offline-agentic-ai-for-industrial-automation-with-nvidia-302957286.html
- NVIDIA Newsroom（OpenShell 交 CNCF 托管）｜2026-12-01｜https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer
- Synopsys × NVIDIA 一周年（PR Newswire，经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/technology/ai/articles/synopsys-showcases-engineering-design-achievements-100000856.html
- PTC NEXT（PR Newswire，经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/technology/ai/articles/ptc-delivers-wave-products-ai-160000065.html
- SimScale（Engineering.com）｜2026-11-30｜https://www.engineering.com/simscale-advances-agentic-engineering-with-nvidia-technology/
- PIA Automation × Siemens（GlobeNewswire，经 Markets Insider 转载）｜2026-11-30｜https://markets.businessinsider.com/news/stocks/pia-automation-tests-ai-powered-humanoid-robotics-in-real-world-manufacturing-with-siemens-1036808628
- Asylon × 美国空军（The Robot Report）｜2026-12-03｜https://www.therobotreport.com/u-s-air-force-to-test-agilitys-digit-humanoid-in-aircraft-inspections/
- 现代蔚山工厂（Herald Business）｜2026-12-03｜https://biz.heraldcorp.com/article/10958368
- 宇树 × 中石油昆仑制造（新京报贝壳财经，经新浪财经转载）｜2026-12-03｜https://finance.sina.com.cn/jjxw/2026-12-03/doc-inkavuna6321415.shtml
- Schneider × Nestlé（GlobeNewswire，经 Markets Insider 转载）｜2026-11-30｜https://markets.businessinsider.com/news/stocks/schneider-electric-and-nestl-collaborate-to-cut-factory-climate-control-energy-use-1036807787
- 格创东智（中国工控网）｜2026-12-01｜https://www.gongkong.com/news/202612/455278.html
- 工信部「智赋万企」（腾讯网转载）｜2026-12-02｜https://news.qq.com/rain/a/20261202A0DHQH00

**创意与内容**
- Canva 推理成本（The Register）｜2026-12-03｜https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144
- 字节剪映系调整（腾讯网/钛媒体）｜2026-12-03｜https://news.qq.com/rain/a/20261203A0ABIN00
- Udio 日志样本命令（Music Business Worldwide）｜2026-12-01｜https://www.musicbusinessworldwide.com/udio-ordered-to-hand-sony-music-a-sample-of-its-prompt-and-output-logs-by-december-18/
- Equity × Pact 协议（Voiceover Herald）｜2026-12-02｜https://www.voiceoverherald.com/equity-pact-deal-accepted-98-percent-ai-protections-voiceover/
- TIDAL 清库规模更新（Yahoo/Gadget Review）｜2026-12-02｜https://www.yahoo.com/entertainment/music/articles/tidal-moves-purge-29-million-180821064.html
- 博纳 AI 长片复盘（虎嗅）｜2026-12-01｜https://www.huxiu.com/article/4909830.html
- 欧委会对 Meta 的 DSA 初步认定（Crypto Briefing）｜2026-12-03｜https://cryptobriefing.com/eu-commission-meta-ai-scam-ads/

**商业与公共服务**
- Wells Fargo Online Access Agreement｜2026-11-24 生效的版本｜https://www.wellsfargo.com/online-banking/online-access-agreement/
- Dickinson Wright 法律分析（JD Supra）｜2026-12-03｜https://www.jdsupra.com/legalnews/when-your-ai-agent-pays-the-roofer-3039322/
- 国会听证（PYMNTS）｜2026-12-02｜https://www.pymnts.com/legal/2026/fis-and-adyen-press-congress-on-ai-liability-and-scam-warnings/
- Accertify 黑五数据（Business Wire，经 Yahoo Finance 转载）｜2026-11-28｜https://finance.yahoo.com/media-advertising/articles/accertify-black-friday-data-shows-201800520.html
- NIQ × Similarweb（Business Wire，经 Yahoo Finance 转载）｜2026-12-03｜https://finance.yahoo.com/technology/ai/articles/niq-similarweb-launch-agentic-commerce-110000789.html
- CNBC 黑五 agent 销售汇总｜2026-12-03｜https://www.cnbc.com/2026/12/03/black-friday-ai-agent-sales.html
- Salesforce 感恩节数据（MediaPost，经 Yahoo Finance 转载）｜2026-11-27｜https://finance.yahoo.com/media-advertising/articles/consumers-spent-43-more-per-182214357.html
- AWS AgentCore payments（PYMNTS）｜2026-12-01｜https://www.pymnts.com/commerce/ecommerce/2026/aws-connects-merchants-to-stripe-and-paypal-for-ai-agent-checkouts/
- Shopify changelog｜2026-12-04 抓取｜https://changelog.shopify.com/
- Shopify 拒付证据（PYMNTS）｜2026-11-27｜https://www.pymnts.com/commerce/ecommerce/2026/shopify-gives-merchants-proof-to-fight-agentic-order-chargebacks/
- Salesforce 外部 agent 定价（Subscription Insider）｜2026-12-03｜https://www.subscriptioninsider.com/blog/salesforce-sets-new-pricing-rules-for-outside-ai-agents
- Mastercard × Krungthai（The Paypers）｜2026-12-02｜https://thepaypers.com/payments/news/mastercard-and-krungthai-bank-test-account-payments-for-ai-agents
- TrueLayer × Papa John's（The Next Web）｜2026-11-27｜https://thenextweb.com/news/papa-johns-ai-agent-pay-by-bank-truelayer-fca-pilot
- UAE FedAI 伙伴（DigitalToday）｜2026-12-01｜https://www.digitaltoday.co.kr/en/view/133112/uae-launches-national-ai-platform-fedai-with-global-big-tech-on-board

**教育科研与政策**
- 家长起诉 Google（Chicago Tribune 刊 AP 稿）｜2026-12-02｜https://www.chicagotribune.com/2026/12/02/google-lawsuit-over-ai-in-schools/
- 纽约市学校与 Google（Chalkbeat New York）｜2026-12-03｜https://www.chalkbeat.org/newyork/2026/12/03/nyc-schools-clash-with-google-over-student-ai-tools/
- 洛杉矶联合学区（NPR）｜2026-11-29｜https://www.npr.org/2026/11/29/nx-s1-6055693/lausd-becomes-the-largest-school-district-to-join-the-fight-against-google-ai
- Anne Arundel 推迟表决（Capital Gazette）｜2026-12-03｜https://www.capitalgazette.com/2026/12/03/ai-policy-delayed-anne-arundel-schools/
- Harvard SDP × Center for OBC（PR Newswire，经 Yahoo Finance 转载）｜2026-12-03｜https://finance.yahoo.com/technology/ai/articles/harvard-strategic-data-project-center-140000411.html
- 教育部撤销指导文件（美国教育部）｜2026-12-03｜https://www.ed.gov/about/news/press-release/us-department-of-education-rescinds-118-outdated-guidance-documents-reduce-federal-micromanagement
- 中办国办《关于深入推进基础教育高质量发展的意见》（腾讯网转载）｜2026-12-02｜https://news.qq.com/rain/a/20261203A05RND00
- 《中小学生人工智能素养框架（2026 年版）》（中国教育在线转载）｜2026-11-30｜https://www.eol.cn/zhengce/wenjian/202611/t20261130_2800619.shtml
- 韩国高考作弊数据（Herald Business）｜2026-11-27｜https://biz.heraldcorp.com/article/10951785
- 韩国考场指引与教师团体（SBS News）｜2026-11-30｜https://news.sbs.co.kr/english/article.do?news_id=N1008871768
