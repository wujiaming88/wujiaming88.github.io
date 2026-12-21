---
layout: single
title: "AI+产业周报 · 20261218 · 工业 agent 上线前先进仿真考场，学校与持卡人拿到开关"
date: 2026-12-18 06:18:00 +0800
categories:
  - AI
tags:
  - AI 落地
  - 工业制造
  - Agent 商务
  - 智能体治理
  - 内容版权
  - 教育AI
bucket: industry
header:
  overlay_image: /assets/images/posts/2026-12-18-ai-industry-weekly-header.png
  overlay_filter: 0.35
  caption: "上线前先进仿真考场；课堂、音乐工作室与银行柜台前的人开始握有开关"
excerpt: "2026-12-11 ~ 12-17：工业 agent 有了开源的仿真考场和设备侧的安全边界，Boston Dynamics 披露现场试点的完成率与介入率；美国监管以 10 亿美元和解要求 Google 让学校能选用不带 AI 的搜索；银行条款继续免责，发卡行与卡组织开始发放限额与凭证；Spotify 的 AI 重混按三层计价。"
toc: true
toc_sticky: true
toc_label: "本期目录"
---

上周各方在 agent 外面装了闸门，随后追问的是闸门之内的决定能否被追溯、出了错由谁来担。这一周，闸门开始有了可以操作的部件，而且每个部件都有了明确的掌管者：考场归工程团队，设备限值归设备拥有者，搜索模式归学校管理员与家长，支付限额归持卡人与发卡行。

这些部件都有可以核对的动作。一家工业数据平台公司开源了用于测试工业 agent 的工厂仿真器，Arm 与 Anthropic 把一份设备接口标准扩展到机器人与工业设备，Boston Dynamics 首次给出人形机器人在汽车工厂试点时的完成率和人工介入频率。美国联邦贸易委员会用 10 亿美元的和解要求 Google 向学校与家长提供不带 AI 的搜索版本。银行继续用条款把 agent 的行为归于客户，同时发卡行与卡组织把控制前移到限额与凭证。

## 本期要点

### 1. 工业 agent 上线前的验证，这一周有了可复用的部件

Litmus 在 12 月 17 日发布了开源的工厂仿真器 Miravo，用途是在接入产线之前测试工业 AI agent。它提供一座按因果关系运转的仿真工厂，一处故障会沿着产线传下去；使用者可以注入故障、固定随机种子，并拿到事件日志。被测的 agent 像普通客户端一样，通过 OPC UA、Modbus TCP、Siemens S7、MQTT 等协议读写设备。评分不由 Miravo 完成，文档写明它「不给 agent 打分」，正确答案要由使用者自己的测试框架来比对。它的许可是一种要求开源的网络协作许可（AGPL-3.0）。

同一周，Anthropic、Arm 与 HHMI Janelia 在 12 月 16 日把 Model Hardware Standard（MHS）从科研仪器扩展到机器人、工业自动化与物理 AI。按这份规范，agent 对设备只能「请求」动作：设备声明自己能做什么，设备拥有者决定哪些 agent 可以连接、可以请求哪些动作，安全限值由设备自己执行。协作机器人厂商 Universal Robots 已经用 MHS 让 agent 编写机器人程序，并表示正致力于在客户运行机器人的软件中提供这项能力。MHS 目前仍是研究预览版，尚未开源。

上期留下的问题是「校验失败后怎么办」。这两件事回答了前半段：先在有已知答案的仿真里考，再接产线；安全不依赖模型的自觉，由设备端兜底。没有回答的部分也同样清楚：验证不通过之后的处置流程、现场的回滚机制，以及人与 agent 之间的责任划分，都没有披露。Miravo 自己也说明它不是物理级模型，不能用来验证控制回路。

### 2. 美国监管以 10 亿美元和解，要求 Google 让学校能选用不带 AI 的搜索

12 月 16 日，美国联邦贸易委员会（FTC）起诉 Google，指其对 13 岁以下儿童默认开启 Gemini 聊天机器人与「Gemini 驱动的搜索 AI 模式」，没有取得可核实的家长同意。同日提交的拟议同意令写明，Google 同意支付 10 亿美元民事罚款，FTC 称这是儿童隐私案件里金额最高的一笔。Google 不承认也不否认指控。

和解要求的变化在开关放在哪里。控制权不在搜索结果页上，而是由学校管理员在账号管理后台、家长在家庭监护应用里决定该账号进入哪种搜索模式。「Google 搜索网页模式」只显示网页链接与摘要，现有的「网页」标签页就符合定义。同意令给出的时间表是：法院签署命令后 120 天为合规日，学校账号的控制须在此前到位，家长账号可以再晚 90 天；Google 不得因为学校或家长选择这一模式而加价或报复。Google 同日在官方博客中说，「未来数月」全球的 K-12 学校管理员可以选择不含 AI Overviews、AI Mode 与 Lens 的搜索版本。

上期「学区想关、厂商说不可分」的僵局由此被监管打破。默认开启被认定为未经同意的数据收集，责任落在平台，而不是落在用户或学校。条款有边界：默认关闭 Gemini 的义务只覆盖新建的账号与新签约的学校；拟议同意令要等法院签署后才生效。在原生开关上线之前，芝加哥公立学区从 12 月 15 日起用第三方网络过滤器在学区发放的笔记本电脑上屏蔽 Google 内置的 AI 功能，学区信息负责人称这只是短期办法。

### 3. agent 支付的控制权，正从合同条款移到发卡行与卡组织

据 The Verge 12 月 17 日报道，PNC 银行正在修订的条款将在 12 月 19 日生效，客户要对自己授权的 agent 的活动负责；花旗银行的条款把 agent 的行动视为用户授权，agent 出错时银行没有责任，也没有义务去调查。汇丰银行在 12 月 16 日声明，不允许第三方 AI agent 登录客户账户或在它的数字银行平台上执行交易。

同一周出现了另一条路线。阿联酋的 Emirates NBD 在 12 月 14 日推出一个控制中心，持卡人可以给连接到自己银行卡的 AI 购物 agent 设定月度与单笔限额，并查看 agent 代购的记录。Wio 银行在 12 月 16 日称自己成为阿联酋第一家完全支持 agent 商务的银行；万事达卡 12 月 17 日公布与它的合作，涉及支付密钥、agent 控制与可验证的购买意图，目标是 2027 年第一季度末上线。Stripe 在 12 月 11 日面向 agent 开发者推出了保管支付凭证的服务 Vault for agents。

两条路线解决的是不同的问题。条款路线解决「银行不赔」：把客户授权的 agent 行为在合同上视为客户本人的行为，银行由此退出责任链。凭证路线解决「agent 只能在授权范围内动钱」：用支付密钥确认是本人，用一份随订单传递的凭证说明授权买了什么，再用限定金额与商户、可以撤销的一次性凭证来付款；Emirates NBD 的限额在发卡行一侧生效，不依赖 agent 厂商自律。汇丰银行的首席 AI 官给出的放行前提也是同一类东西：写明 agent 的身份、运营者、授权范围、限额与到期时间，并且客户可以随时修改。

对银行与商户来说，赔付的责任口径仍然没有统一，但放行的路径开始清楚。对 agent 厂商来说，替用户登录网银代为操作的产品在大银行这里没有路径，需要改走卡组织的凭证通道。多数凭证产品还没有上线，Stripe 的定价也没有公布。

### 4. Boston Dynamics 披露了 Atlas 在汽车工厂试点时的完成率与人工介入频率

Boston Dynamics 在 12 月 16 日发文，介绍了数周前在美国佐治亚州现代汽车集团 Metaplant 工厂进行的一周概念验证。Atlas 在一个为复现真实工厂条件而搭建的测试环境里，按制造系统的订单把汽车内饰件排入料车，每次 10 到 20 件，单次作业 20 分钟以上，单件耗时 1 到 2 分钟。结果是端到端完成率 98%，人工介入率 9.5%，平均约每 20 分钟需要一次介入。多数介入是工作人员用自然语言提示，不需要遥操作，也不妨碍机器人完成整段作业。这些数字来自 Boston Dynamics 自己的披露，没有独立核实。

它把这套系统分成三层，按不同的决策频率分工。负责平衡与安全的全身控制器每秒运行 50 次，在仿真中用强化学习训练；负责感知与双手操作的动作模型每秒运行 5 次，这次用约 400 小时的同类数据做了后训练；负责推理的 agent 与任务框架大约每 3 秒运行一次，接收一份用自然语言写的任务书和来自制造系统的订单，把订单拆成子目标、处理异常并监控进度。什么时候扫码、零件掉了怎么办，这些规则由客户在任务书里写明，而不是训练进模型。零件掉落时，机器人会捡起来放到指定的报废架，留给工人检查；有人进入机器人两米范围内时，它会安全暂停。

这是少见的、带有人工介入频率的现场试点披露，制造企业可以拿这些指标去谈判。Boston Dynamics 也承认，机器人目前对真实生产来说仍然太慢，目标是把速度提高到现在的两倍左右，并认为 2027 年可以在真实生产中就绪。总零件数、机器人台数、在线率、每次介入的平均时长和商用价格都没有披露。

### 5. 内容产业的「标签」与「计费」开始分开处理

据 Billboard 12 月 16 日报道，Spotify 向词曲作者确认了 AI 重混产品的许可细节。作品会在三个环节产生报酬：用于训练模型时；被用作重混参考、每次生成时；以及生成的歌曲在 Spotify 上播放时，按普通曲库的方式分账，并署名回到原始的参考录音。生成的歌曲带有水印，只能留在 Spotify 平台内。Kobalt 与 Peermusic 对签约的词曲作者采用默认纳入的方式，想退出需要发邮件说明；与 Merlin 合作的部分则是自愿加入。产品预计在 2027 年初上线。

同一周里，判定「算不算 AI」的是另外两套互不相同的办法。YouTube Music 开始为 AI 生成的歌曲加标签，但标签把「经 AI 修改」与「完全由 AI 生成」合在了一起，而且覆盖还不完整。Suno 让创作者自己申报歌曲中人工参与的多少，以此争取变现资格，门槛没有确定，流媒体平台也还没有承认。

对版权方与平台，这说明标签不能当作结算的依据。Spotify 没有去判断一首歌算不算 AI，而是用「水印、平台锁定与署名链」把 AI 衍生的歌曲纳入可以计费的结构，结算的依据变成了「能不能追溯到被参考的作品」。对词曲作者，默认纳入意味着不采取行动就会被纳入。据同一篇报道，多家唱片公司的头部艺人已经拒绝了 AI 许可。

## 分行业看

### 工业制造：接口先于标准落地，效率数字开始按用例分布报告

要点之外，工业侧本周的新变化集中在 agent 与工程数据、控制系统之间的接口，而这些接口大多自带一道边界。PTC 在 12 月 16 日与 17 日发布的日本本地化新闻稿中，公布了 AI 平台 Orion，以及一个只读的 MCP 服务器，让外部 agent 可以查询需求与测试之间的对应关系，但不能写入；写入仍走原有的权限与流程。Silvaco 在 12 月 15 日为半导体制造仿真平台推出的 agent，会提出调整建议，交给工程师审核。施耐德电气在 12 月 14 日把它的软件定义自动化平台与亚马逊云科技集成，用 Amazon Bedrock 与 SageMaker 构建的 AI 以功能块的形式在车间本地被调用，对时间要求高的控制留在本地。

与 Universal Robots 走标准路线不同，ABB 在 12 月 15 日发布了自己的软件库 OmniCore RobotDriver，提供 C++、Python 与 ROS 2 接口，把外部程序算出的动作实时交给控制器执行，控制器继续负责运动与安全。采购时因此要先确定 agent 接在哪一层：设备层、控制软件层、工程数据层，还是直接下发操作的运行控制层。

效率数字方面，Cadence 在 12 月 17 日公布了瑞萨电子的评估结果。据 IoT Insider 转述，评估覆盖 8 个部门、119 个用例，一个 Cadence 的 AI agent 把合计工程工时从 6,153 小时降到 398 小时，其中 91 个用例的降幅不低于 80%。瑞萨电子列出的使用前提是专家评审、标准化的输入输出，以及用已有的设计指标来验证结果。原稿没有读到，数字来自这一家媒体的转述。

中国的案例离控制回路更近。据中国工控网 12 月 16 日报道，中控技术的时间序列大模型在京博石化的炼油装置上被拆成六类 agent，分别负责原油切换、牌号切换、质量预测、实时优化、报警联动与常规操作，其中的智能操作 agent 直接下发操作，操作员从亲自操作变成监督把关。效果数字来自企业自己的口径，模型输出如何被校核、出错后如何退回人工，报道中没有提到。

现场方面，沃尔沃汽车在 12 月 15 日宣布，Hexagon 的人形机器人 AEON 已在根特工厂开始培训与验证，第一个学习目标是把零件放进两个夹具，每个阶段验证通过后再扩大范围，计划 2027 年上半年试点。Agility Robotics 在 12 月 16 日披露，其客户与潜在客户从 10 月初的 30 个增加到 40 个。新疆准东的 13 座露天煤矿有 2,495 辆无人矿卡在常态化运行，由三个人远程监管 60 辆。

西门子上期发布的 Designcenter 与德国资助的 CoRteX-Industrial 项目本周没有一手的新消息，对生成代码的校验失败后如何处理仍然没有披露；罗克韦尔自动化与英伟达合作的项目也没有公布验证、回滚、价格或发布日期。PLCopen、OPC Foundation 等标准组织本周没有新动作，推进接口的是厂商与模型公司。另有一条需要留意的背景：据 Robotics & Automation News 12 月 17 日报道，中国商务部与海关总署在 11 月 30 日联合公告，将从 12 月 29 日起对列入清单的足式机器人及相关部件、软件与技术实行出口许可，其中包括为足式机器人设计的操作系统、虚拟仿真与模型训练系统。公告原文没有读到。

### 商业与公共服务：监管把核验 agent 的义务压回银行与商户

银行条款与凭证两条路线之外，监管本周的动作方向一致：由银行或商户负责核验 agent，但没有回答 agent 造成损失时由谁赔付。韩国金融服务委员会在 12 月 16 日的银行业内控工作坊上，要求银行针对 AI agent 等新技术建立事前预防与控制的体系，落实责任地图与合规报告制度。美国一家为 agent 提供银行基础设施的公司 Natural 在 12 月 16 日提交意见，要求把 AI agent 本身认定为银行的第三方，银行须独立评估 agent、执行委托限额，并能还原 agent 的每一个金融动作；这是它对监管机构第三方风险管理指南提案提出的意见。美国参议院银行委员会 12 月 15 日的听证主题是 AI 驱动的网络攻击，没有涉及 agent 交易的责任。上期提到的国会议员致函监管机构一事，本周没有公开的答复。

收单一侧，Visa 在 12 月 16 日把 Agentic Ready for Acceptance 计划扩展到中欧、中东与非洲的收单机构、支付服务商与商户，首发 50 多家参与方，让各方用同一个测试框架来验证可信的 agent 如何被识别、认证和处理。亚马逊云科技在 12 月 15 日为 agent 运行环境新增了四种内容处理方式，可以在工具把结果返回给 agent 之前遮蔽或扣留其中的内容；扣留返回结果并不能撤销已经执行的动作。摩根大通私人银行在 12 月 17 日发布第三代顾问 AI 助手，由助手起草与建议、顾问审核与批准。

假日购物季出现了几组数字，口径各不相同，也都不是 agent 直接成交的金额。据 Salesforce 披露，AI 与 agent「影响」了近每 4 美元中的 1 美元，全球约 775 亿美元。据 Adobe 披露，网络星期一由 AI 工具带来的流量同比增加 91%，agent 访问的零售页面每 10 页有 1 页出错。Costco 说来自 AI 聊天机器人的站点流量比一年前增长了三位数百分比，但基数仍然很小。这些数字都来自公司自己的统计。

公共部门的采购计量也在变化。据 Nextgov 12 月 11 日报道，美国总务署的 OneGov 协议从每家机构 1 美元转为按用量计价，Anthropic 给 40%、OpenAI 给 50% 的用量折扣；美国国立卫生研究院的官员说，用这种方式使用商业前沿模型「在成本上不可持续」。京东在 12 月 15 日介绍了一个面向政企业务的 AI 采购平台「京东灵链」，由智能体理解需求、生成方案、编排交易，并在决策过程中留痕。

### 创意与内容：「不得使用生成式 AI」开始成为客户规则

Spotify 之外，本周另一个变化是工具商开始提供关闭生成式 AI 的开关。据 Business Standard 12 月 17 日综述，Adobe 允许 Photoshop 与 Lightroom 用户关闭生成式填充、生成式扩展与生成式移除等功能，非生成式的功能照常可用。同一篇综述提到，《纽约时报》已经要求它的自由摄影师停止使用 Photoshop 2027。对软件厂商，这意味着当客户把「不得使用生成式 AI」写进采购规则时，必须提供一条可以核查的关闭路径，否则整款软件会被排除在外。

训练数据的法院战场转移到了印度。据 exchange4media 12 月 17 日报道，索尼音乐、华纳音乐、环球音乐与 T-Series 要求推翻德里高等法院的一项中间裁决，该裁决认为用新闻机构的文章训练模型属于印度版权法允许的「私人使用」；唱片公司在文书中引用 Deezer 的数据称，每天约有 9 万条 AI 生成的歌曲被上传。

平台采购方面，HBO Max 的土耳其分支买下了伊斯坦布尔一家工作室三部 AI 影片在土耳其的独家数字流媒体权利，其中一部长片 80 分钟，会先在土耳其院线上映，再登上平台，金额没有披露。芒果 TV 在 12 月 15 日推出一部 AI 制作的都市情感剧，共 13 集、每集 10 分钟。Getty Images 与 Stability AI 的诉讼，本周没有新的上诉动作，英国政府也没有就版权政策作出回应。

### 教育科研：开关之外，效果与付款方式有了新证据

学校可以选用不带 AI 的搜索之后，接下来要回答的是「开了之后学生学到了什么」。本周有一份新的量化研究。美国国家经济研究局 12 月 13 日发布的工作论文把学区的采购记录与学校成绩配对，估计学区采用面向教师的生成式 AI 平台两年之后，学生的数学与英语成绩提高了 0.066 个标准差，初中提高最多，为 0.136 个标准差。作者提出的解释是，教师用 AI 为特定的学生定制教学材料、开展更多的小组教学，采用这些平台的学区也提供了更多培训。这篇论文还没有经过同行评审，本报只读到了摘要。

![FTC 与 Google 拟议同意令的时间节点：法院签署后 120 天为合规日，家长账号再晚 90 天，行为义务有效期 5 年](/assets/images/posts/2026-12-18-ai-industry-weekly-fig1-ftc-timeline.png)

*图 1：FTC 拟议同意令给出的时间节点，各节点之间的间隔不成比例。数据来源：FTC 12 月 16 日新闻稿与拟议同意令，Google 12 月 16 日博客。同意令须法院签署后才生效。*

付款方式上，哈佛大学教育政策研究中心的一个项目与一家推广结果挂钩合同的非营利机构合作，用 30 个月支持 6 个学区采购 AI 教育工具，合同里至少 40% 的金额要等学生的学习结果达标后才支付。学区可以免费得到采购培训与独立评估，但仍要自己承担与厂商的合同费用。

中国的增量落在省、市、区三级。新疆维吾尔自治区教育厅等五个部门印发的行动方案规定，从 2027 年秋季学期起，小学每学年安排 8 到 10 课时的 AI 通识教育，初中 10 到 12 课时；入校的产品要经过安全测评与备案。本报读到的是教育厅官员的答问，方案原文没有读到。北京市海淀区在 12 月 14 日的发布会上说，区级的教育智能体「智启」已经在 73 所学校试点，开通账号 14.5 万余个。广东省教育厅 12 月 11 日启动县域普通高中的 AI 应用试点，科大讯飞向 57 个县（市）的公办县中免费提供智能批阅机，每校 2 台，首批 14 所试点学校；免费期之后如何收费、数据归谁，都没有披露。

教育产品里 AI 功能的溢价持续的时间可能很短。据 12 月 15 日的报道，Duolingo 用 AI 编写课程，每季发布的课程单元从 2024 年的约 1,800 个增加到 2026 年第一季度的 20,500 个；由于视频通话功能换用了更便宜的模型，这一功能从最高价的订阅档下放到更便宜的档位，最高价的 Max 订阅被淘汰。

科研方面出现了「AI 提出假设、厂商出钱请外部实验室验证」的做法。据 Mashable 12 月 17 日报道，Anthropic 发布了一个包含 270 条生物学研究线索的公开目录，并宣布用最多 1 亿美元资助外部科学家做实验验证。同一周，Nature 在 12 月 16 日报道，两个项目用 AI 把论文中的数据与随机数生成器的已知序列比对，在约 900 万篇文章中标记了 740 篇；这些报告没有经过同行评审，被标记也不等于存在不当行为。

## 本周 vs 上周

| 主线 | 上周（12-04 ~ 12-10） | 本周（12-11 ~ 12-17） | 走向 |
|---|---|---|---|
| 工业 agent 上线前怎么验 | 「决策可追溯」被列为项目目标；校验失败怎么办没有回答 | 开源仿真考场；设备侧安全限值；现场试点披露完成率与介入率 | 从「列为目标」到「有了部件」；回滚与责任划分仍空白 |
| 默认开启与责任 | 国会与加州官员追问银行条款是否有效 | 美国监管认定对儿童默认开启 AI 属未经同意；银行条款继续；赔付口径仍不统一 | 监管口径只出现在儿童隐私一处 |
| agent 支付怎么放行 | 新加坡银行在入口拦截，拦截可被绕过 | 汇丰封登录；发卡行与卡组织推出限额、支付密钥与意图凭证 | 从「不准进」到「凭令牌按限额进」 |
| agent 与设备、工程软件的接口 | 西门子把工程 agent 接口收敛到 MCP server | MCP 下沉到工程数据层并以只读为界；设备接口标准扩展到工业；厂商 SDK 并行 | 延续，并分成三条路线 |
| 内容「算不算 AI」 | 法院、平台、生成工具各给判定入口 | 标签与计费分开：平台用署名链计费；工具商提供关闭开关 | 从「怎么标」到「怎么分钱」 |
| 教育入口 | 学区加闸，家长起诉 | 监管要求提供不带 AI 的搜索；教师端 AI 的效果证据；按结果付款的采购 | 从「能不能关」到「开了之后学到什么」 |
| Agent 成交规模 | 新数据未核 | 多个「AI 影响」「AI 引荐流量」口径，均非 agent 直接成交额 | 口径分裂，仍无成交额 |

上期的结论是，闸门之内的事开始被当作目标，闸门之外的条款开始被别人来问。本周的变化是，闸门有了具体的部件和掌管者。上期留下的两个问题，一个只回答了前一半：上线之前怎么考、出了异常谁接手，已经有了做法，验证失败后的回滚与责任划分仍然没有披露；另一个只在儿童隐私这一处出现了监管口径。银行条款、商户条款的原文，TIDAL 删除全 AI 曲目的执行数量，以及假日购物季 agent 直接成交的金额，本报本周都没有取得。

## 对你意味着什么

*以下为编辑建议，基于本周读到的事实。*

- **把工业 agent 试点的验收写具体。** 先写明 agent 接在哪一层，再约定用哪同一种基线来比对。可以参照的两类口径是：仿真里用相同随机种子各跑一次，比较有无 agent 时的能耗与停机；现场用「端到端完成率、人工介入率、单件耗时」。仿真工具自己说明不能替代控制回路的验证，现场的回滚方案仍需另行设计。
- **检查面向未成年人的产品的默认设置。** 本周的监管口径是，默认开启即属未经同意，同意必须在独立于隐私政策的通知之后明确作出，并且不能因为用户选择不带 AI 的版本而加价。面向学校或家庭的产品，可以直接对照这几条来设计。
- **把 agent 支付的采购清单换成四样东西。** 限额登记、可撤销的凭证、说明购买意图的凭证、完整的操作记录。本周几条路线不同的机构给出的放行条件都落在这些项目上。替用户登录网银代为操作的产品，需要评估改走卡组织凭证通道的成本。
- **不要把平台上的 AI 标签当作结算依据。** 标签的覆盖范围与判定标准由各平台自行决定，而且互不承认。涉及授权与分成的合同，应以能否追溯到被参考的作品为依据来拟定条款，并留意默认纳入的安排需要主动退出。
- **按结果付款时，给验证留出预算。** 结果挂钩的合同把一部分付款推迟到效果达成之后，本周的研究也显示，教师使用 AI 的效果与配套培训有关。验证能力是这类合同能否执行的瓶颈，中小企业与规模较小的学区尤其如此。

## 来源

**工业制造**
- Litmus Miravo 新闻稿｜2026-12-17｜https://www.accessnewswire.com/newsroom/en/industrial-and-manufacturing/litmus-releases-miravo-an-open-source-factory-simulator-for-testing-industrial-ai-agents-in-1554945
- Miravo 文档「Evaluate Industrial Agents」｜查阅 2026-12-18｜https://miravo.litmus.io/docs/agent-testing/
- Anthropic：与 Arm 共同推进 Model Hardware Standard｜2026-12-16｜https://www.anthropic.com/news/model-hardware-standard-arm
- Arm 新闻稿｜2026-12-16｜https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard
- Boston Dynamics：面向长时程任务的动作与 agent｜2026-12-16｜https://bostondynamics.com/blog/actions-and-agents-for-long-horizon-work/
- ABB OmniCore RobotDriver（Robotics & Automation News）｜2026-12-16｜https://roboticsandautomationnews.com/2026/12/16/abb-launches-omnicore-robotdriver-for-physical-ai-developers/108826/
- Cadence 与瑞萨电子评估（IoT Insider）｜2026-12-18，转述 12-17 原稿｜https://www.iotinsider.com/industries/ai/agentic-ai-cuts-renesas-semiconductor-engineering-effort-by-94-in-cadence-evaluation/
- 中控技术与京博石化（中国工控网）｜2026-12-16｜https://www.gongkong.com/news/202612/455819.html
- 沃尔沃汽车与 Hexagon（Herald Business）｜2026-12-15｜https://biz.heraldcorp.com/article/10970337
- 足式机器人出口许可（Robotics & Automation News）｜2026-12-17｜https://roboticsandautomationnews.com/2026/12/17/china-to-impose-export-controls-on-certain-legged-robot-items/108840/

**商业与公共服务**
- 银行条款与 agent 责任（The Verge）｜2026-12-17｜https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law
- 汇丰银行声明与首席 AI 官评论（CTOL Digital 转述）｜2026-12-17｜https://ctol.digital/news/jpmorgan-ai-agents-hsbc-account-access-banking-safeguards/
- Emirates NBD 控制中心（Business News This Week）｜2026-12-15｜https://businessnewsthisweek.com/technology/ai-agents-and-smart-payments-the-next-phase-of-dubais-digital-commerce-ecosystem/
- Stripe Vault for agents（The Paypers）｜2026-12-11｜https://thepaypers.com/crypto-web3-and-cbdc/news/stripe-introduces-vault-for-agents-for-ai-agent-developers
- Visa Agentic Ready for Acceptance（新闻稿，ZAWYA 转载）｜2026-12-16｜https://www.zawya.com/en/press-release/companies-news/visa-expands-agentic-ready-program-to-acceptance-ecosystem-across-cemea-3008796
- 韩国金融服务委员会工作坊（DigitalToday）｜2026-12-17｜https://www.digitaltoday.co.kr/en/view/140642/fss-urges-banks-to-tighten-internal-controls-as-ai-agents-spread
- Natural 意见函（PR Newswire）｜2026-12-16｜https://finance.yahoo.com/technology/ai/articles/natural-urges-federal-regulators-recognize-225900443.html
- Salesforce 假日数据（Retail TouchPoints）｜2026-12-15｜https://www.retailtouchpoints.com/news/salesforce-on-how-shoppers-brands-teamed-up-for-the-first-agentic-holiday-season/622731/
- Adobe 新闻稿（Business Wire）｜2026-12-16｜https://markets.ft.com/data/announce/full?dockey=600-202612160900BIZWIRE_USPRX____20261216_BW914579-1
- GSA OneGov 计价（Nextgov）｜2026-12-11｜https://www.nextgov.com/artificial-intelligence/2026/12/federal-agencies-face-new-challenges-ai-pricing-shifts-tokens/417745/

**创意与内容**
- Spotify AI 重混计价（Billboard Pro）｜2026-12-16｜https://www.billboard.com/pro/how-payments-from-spotify-ai-remixing-will-work/
- YouTube Music AI 标签（Digital Trends）｜2026-12-16｜https://www.digitaltrends.com/computing/youtube-music-adds-ai-generated-tags-for-songs-and-were-not-sure-about-it/
- Adobe 关闭生成式 AI（Business Standard）｜2026-12-17｜https://www.business-standard.com/technology/tech-news/from-ai-adoption-to-opt-outs-why-companies-rethink-ai-use-in-creative-work-126121700856_1.html
- 三大唱片与 T-Series 的印度上诉（exchange4media）｜2026-12-17｜https://www.exchange4media.com/digital-news/sony-warner-universal-and-t-series-challenge-openais-india-copyright-win-161440.html
- HBO Max 购买 AI 影片（Türkiye Today）｜2026-12-15｜https://www.turkiyetoday.com/culture/hbo-max-buys-3-ai-made-films-from-turkish-studio-in-rare-streaming-deal-3234561
- 芒果 TV AI 剧集（21 世纪经济报道）｜2026-12-15｜https://news.qq.com/rain/a/20261215A085RD00

**教育科研**
- FTC 新闻稿｜2026-12-16｜https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law
- FTC 拟议同意令｜2026-12-16 提交｜https://www.ftc.gov/system/files/ftc_gov/pdf/2423011-Alphabet-StipulatedOrder.pdf
- Google 博客：为学校和家长提供 AI 产品控制｜2026-12-16｜https://blog.google/products-and-platforms/products/education/ai-products-controls/
- 芝加哥公立学区使用第三方过滤（Government Technology 转载 Chicago Tribune）｜2026-12-15｜https://www.govtech.com/education/k-12/chicago-schools-use-third-party-web-filter-to-block-googles-ai
- NBER 工作论文 36146｜2026-12-13｜https://www.nber.org/papers/w36146
- 结果挂钩采购项目（Government Technology）｜2026-12-15｜https://www.govtech.com/education/k-12/harvard-data-project-takes-aim-at-ed-techs-evidence-gap
- 新疆「人工智能+教育」行动方案答问（新疆日报，新浪财经转载）｜2026-12-17｜https://finance.sina.com.cn/wm/2026-12-17/doc-inkemyvh6427541.shtml
- 广东县域普通高中 AI 应用试点（华南师范大学新闻网）｜2026-12-11｜https://news.scnu.edu.cn/73876
- Anthropic Claude Conjectures（Mashable）｜2026-12-17｜https://mashable.com/tech/anthropic-claude-conjectures-biology-grants
- AI 筛查论文数据（Nature 新闻）｜2026-12-16｜https://www.nature.com/articles/d41586-026-04116-6
