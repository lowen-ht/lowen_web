---
title: 投资与量化知识库
tags: [investment, glossary, reference, nvda, quant]
---

# 投资与量化知识库

> **这是做什么的**：把站内 [[00-Investment|投资板块]]、[[nvda-quant-signals|NVDA 量化板块]] 与 [[00-Session-Lab|开盘/收盘学习板块]] 里出现的经济学术语、财务口径、交易机制、统计方法与技术指标集中解释。目标是让你读任何一页时，卡住的名词都能一键跳到这里。
>
> **怎么用**：正文里带下划线的词都是指向本页对应小节的链接；本页按「是什么 → 怎么算 → 在本板块怎么用 → 容易错在哪里」四层写。遇到数字先问**口径**（时间、分母、财年、来源级别），再问结论。
>
> **链接约定**：为避免同一页满屏链接，每份文档里同一个术语只在**首次出现**处加链接。本页由人工维护；全站链接由 `code/link_terms.py` 幂等生成，新增术语后重跑即可。
>
> 本页为学习用概念解释，**不构成投资建议**。文献与官方来源见文末「参考与延伸阅读」。

---

## 快速索引

- **A 宏观与经济学**（17 条）：[[investment-knowledge-base#风险溢价|风险溢价]] · [[investment-knowledge-base#无风险利率|无风险利率]] · [[investment-knowledge-base#贴现率|贴现率]] · [[investment-knowledge-base#实际利率|实际利率]] · [[investment-knowledge-base#CPI|CPI]] · [[investment-knowledge-base#非农就业报告|非农就业报告]] · [[investment-knowledge-base#FOMC|FOMC]] · [[investment-knowledge-base#点阵图|点阵图]] · [[investment-knowledge-base#收益率曲线|收益率曲线]] · [[investment-knowledge-base#系统性风险|系统性风险]] · [[investment-knowledge-base#特质风险|特质风险]] · [[investment-knowledge-base#杠杆与去杠杆|杠杆与去杠杆]] · [[investment-knowledge-base#资本开支|资本开支]] · [[investment-knowledge-base#政策利率|政策利率]] · [[investment-knowledge-base#加息与降息|加息与降息]] · [[investment-knowledge-base#PCE 通胀|PCE 通胀]] · [[investment-knowledge-base#国债收益率|国债收益率]]
- **B 财务与估值**（15 条）：[[investment-knowledge-base#市盈率|市盈率]] · [[investment-knowledge-base#前瞻市盈率|前瞻市盈率]] · [[investment-knowledge-base#TTM|TTM]] · [[investment-knowledge-base#NTM|NTM]] · [[investment-knowledge-base#每股收益|每股收益]] · [[investment-knowledge-base#GAAP 与 Non-GAAP|GAAP 与 Non-GAAP]] · [[investment-knowledge-base#财年|财年]] · [[investment-knowledge-base#毛利率|毛利率]] · [[investment-knowledge-base#自由现金流|自由现金流]] · [[investment-knowledge-base#应收账款周转天数|应收账款周转天数]] · [[investment-knowledge-base#供应承诺|供应承诺]] · [[investment-knowledge-base#业绩指引|业绩指引]] · [[investment-knowledge-base#10-Q 与 10-K|10-Q 与 10-K]] · [[investment-knowledge-base#分析师目标价|分析师目标价]] · [[investment-knowledge-base#循环融资|循环融资]]
- **C 交易机制与市场结构**（15 条）：[[investment-knowledge-base#市价单|市价单]] · [[investment-knowledge-base#限价单|限价单]] · [[investment-knowledge-base#止损单|止损单]] · [[investment-knowledge-base#滑点|滑点]] · [[investment-knowledge-base#买卖价差|买卖价差]] · [[investment-knowledge-base#保证金|保证金]] · [[investment-knowledge-base#做市商|做市商]] · [[investment-knowledge-base#订单流付款|订单流付款]] · [[investment-knowledge-base#T+1 结算|T+1 结算]] · [[investment-knowledge-base#W-8BEN|W-8BEN]] · [[investment-knowledge-base#ETF|ETF]] · [[investment-knowledge-base#盘前盘后交易|盘前盘后交易]] · [[investment-knowledge-base#开盘缺口|开盘缺口]] · [[investment-knowledge-base#收盘对收盘收益|收盘对收盘收益]] · [[investment-knowledge-base#日内收益|日内收益]]
- **D 统计学与概率**（25 条）：[[investment-knowledge-base#期望值|期望值]] · [[investment-knowledge-base#标准差与方差|标准差与方差]] · [[investment-knowledge-base#概率分布|概率分布]] · [[investment-knowledge-base#条件频率|条件频率]] · [[investment-knowledge-base#基准率|基准率]] · [[investment-knowledge-base#拉普拉斯平滑|拉普拉斯平滑]] · [[investment-knowledge-base#置信区间|置信区间]] · [[investment-knowledge-base#预测区间|预测区间]] · [[investment-knowledge-base#统计显著性|统计显著性]] · [[investment-knowledge-base#多重检验|多重检验]] · [[investment-knowledge-base#过拟合|过拟合]] · [[investment-knowledge-base#样本内与样本外|样本内与样本外]] · [[investment-knowledge-base#校准|校准]] · [[investment-knowledge-base#分辨力|分辨力]] · [[investment-knowledge-base#严格适当评分规则|严格适当评分规则]] · [[investment-knowledge-base#Brier 分数|Brier 分数]] · [[investment-knowledge-base#RPS|RPS]] · [[investment-knowledge-base#方向命中率|方向命中率]] · [[investment-knowledge-base#相关系数|相关系数]] · [[investment-knowledge-base#线性回归|线性回归]] · [[investment-knowledge-base#残差|残差]] · [[investment-knowledge-base#偏度与峰度|偏度与峰度]] · [[investment-knowledge-base#前视偏差|前视偏差]] · [[investment-knowledge-base#幸存者偏差|幸存者偏差]] · [[investment-knowledge-base#信噪比|信噪比]]
- **E 量化指标与算法**（31 条）：[[investment-knowledge-base#简单收益与对数收益|简单收益与对数收益]] · [[investment-knowledge-base#年化|年化]] · [[investment-knowledge-base#简单移动平均线|简单移动平均线]] · [[investment-knowledge-base#指数移动平均线|指数移动平均线]] · [[investment-knowledge-base#Wilder 平滑|Wilder 平滑]] · [[investment-knowledge-base#RSI|RSI]] · [[investment-knowledge-base#MACD|MACD]] · [[investment-knowledge-base#ATR|ATR]] · [[investment-knowledge-base#布林带|布林带]] · [[investment-knowledge-base#已实现波动率|已实现波动率]] · [[investment-knowledge-base#量比|量比]] · [[investment-knowledge-base#ADV20|ADV20]] · [[investment-knowledge-base#OBV|OBV]] · [[investment-knowledge-base#52 周分位|52 周分位]] · [[investment-knowledge-base#Beta|Beta]] · [[investment-knowledge-base#Alpha|Alpha]] · [[investment-knowledge-base#动量|动量]] · [[investment-knowledge-base#超额收益|超额收益]] · [[investment-knowledge-base#最大回撤|最大回撤]] · [[investment-knowledge-base#夏普比率|夏普比率]] · [[investment-knowledge-base#DSR|DSR]] · [[investment-knowledge-base#PBO|PBO]] · [[investment-knowledge-base#VIX|VIX]] · [[investment-knowledge-base#隐含波动率|隐含波动率]] · [[investment-knowledge-base#IV crush|IV crush]] · [[investment-knowledge-base#跨式组合|跨式组合]] · [[investment-knowledge-base#隐含波幅|隐含波幅]] · [[investment-knowledge-base#缺口回补率|缺口回补率]] · [[investment-knowledge-base#PEAD|PEAD]] · [[investment-knowledge-base#倾斜|倾斜]] · [[investment-knowledge-base#预注册|预注册]]
- **F 回测与研究方法**（13 条）：[[investment-knowledge-base#回测|回测]] · [[investment-knowledge-base#Walk-forward|Walk-forward]] · [[investment-knowledge-base#Purge 与 Embargo|Purge 与 Embargo]] · [[investment-knowledge-base#CPCV|CPCV]] · [[investment-knowledge-base#交易成本|交易成本]] · [[investment-knowledge-base#基点|基点]] · [[investment-knowledge-base#数据窥探偏差|数据窥探偏差]] · [[investment-knowledge-base#买入持有基准|买入持有基准]] · [[investment-knowledge-base#可证伪条件|可证伪条件]] · [[investment-knowledge-base#来源分级|来源分级]] · [[investment-knowledge-base#后见之明偏差|后见之明偏差]] · [[investment-knowledge-base#事件可预判性分级|事件可预判性分级]] · [[investment-knowledge-base#情景树|情景树]]
- **G 事件、政策与市场微观结构**（23 条）：[[investment-knowledge-base#出口管制|出口管制]] · [[investment-knowledge-base#中期选举|中期选举]] · [[investment-knowledge-base#政策状态机|政策状态机]] · [[investment-knowledge-base#CSP|CSP]] · [[investment-knowledge-base#CUDA|CUDA]] · [[investment-knowledge-base#GPU 架构代号|GPU 架构代号]] · [[investment-knowledge-base#数据中心|数据中心]] · [[investment-knowledge-base#财报|财报]] · [[investment-knowledge-base#CFO Commentary|CFO Commentary]] · [[investment-knowledge-base#GTC|GTC]] · [[investment-knowledge-base#计划内事件|计划内事件]] · [[investment-knowledge-base#费城半导体指数|费城半导体指数]] · [[investment-knowledge-base#负 Gamma|负 Gamma]] · [[investment-knowledge-base#派发|派发]] · [[investment-knowledge-base#空头回补|空头回补]] · [[investment-knowledge-base#拥挤交易|拥挤交易]] · [[investment-knowledge-base#治理风险溢价|治理风险溢价]] · [[investment-knowledge-base#地缘政治风险|地缘政治风险]] · [[investment-knowledge-base#OPEC+|OPEC+]] · [[investment-knowledge-base#关税|关税]] · [[investment-knowledge-base#国会听证会|国会听证会]] · [[investment-knowledge-base#行政命令|行政命令]] · [[investment-knowledge-base#制裁|制裁]]
- **H 数据与工程口径**（9 条）：[[investment-knowledge-base#OHLCV|OHLCV]] · [[investment-knowledge-base#延时行情|延时行情]] · [[investment-knowledge-base#point-in-time|point-in-time]] · [[investment-knowledge-base#口径元数据|口径元数据]] · [[investment-knowledge-base#数据溯源|数据溯源]] · [[investment-knowledge-base#预测冻结|预测冻结]] · [[investment-knowledge-base#休市日|休市日]] · [[investment-knowledge-base#NYSE 交易日历|NYSE 交易日历]] · [[investment-knowledge-base#EST 与 EDT|EST 与 EDT]]
- **I 组合与风控**（18 条）：[[investment-knowledge-base#资产配置|资产配置]] · [[investment-knowledge-base#分散化|分散化]] · [[investment-knowledge-base#现代投资组合理论|现代投资组合理论]] · [[investment-knowledge-base#定投|定投]] · [[investment-knowledge-base#仓位管理|仓位管理]] · [[investment-knowledge-base#复利|复利]] · [[investment-knowledge-base#摊薄成本|摊薄成本]] · [[investment-knowledge-base#沉没成本谬误|沉没成本谬误]] · [[investment-knowledge-base#处置效应|处置效应]] · [[investment-knowledge-base#锚定|锚定]] · [[investment-knowledge-base#承诺升级|承诺升级]] · [[investment-knowledge-base#空仓检验|空仓检验]] · [[investment-knowledge-base#凯利公式|凯利公式]] · [[investment-knowledge-base#集中度风险|集中度风险]] · [[investment-knowledge-base#风险预算|风险预算]] · [[investment-knowledge-base#保本胜率|保本胜率]] · [[investment-knowledge-base#分批建仓|分批建仓]] · [[investment-knowledge-base#波动率拖累|波动率拖累]]
- **J 基础市场名词**（14 条）：[[investment-knowledge-base#股票与股权|股票与股权]] · [[investment-knowledge-base#债券|债券]] · [[investment-knowledge-base#指数|指数]] · [[investment-knowledge-base#期权|期权]] · [[investment-knowledge-base#做空与空头|做空与空头]] · [[investment-knowledge-base#多头与仓位|多头与仓位]] · [[investment-knowledge-base#股息|股息]] · [[investment-knowledge-base#市值|市值]] · [[investment-knowledge-base#拆股|拆股]] · [[investment-knowledge-base#现货与期货|现货与期货]] · [[investment-knowledge-base#牛市与熊市|牛市与熊市]] · [[investment-knowledge-base#资产管理规模|资产管理规模]] · [[investment-knowledge-base#LBMA|LBMA]] · [[investment-knowledge-base#SIPC|SIPC]]
- **K 指数基金与产品本体**（10 条）：[[investment-knowledge-base#标普500指数|标普500指数]] · [[investment-knowledge-base#总回报指数|总回报指数]] · [[investment-knowledge-base#完全复制|完全复制]] · [[investment-knowledge-base#基金份额类别|基金份额类别]] · [[investment-knowledge-base#净值|净值]] · [[investment-knowledge-base#折溢价|折溢价]] · [[investment-knowledge-base#管理费率|管理费率]] · [[investment-knowledge-base#跟踪偏离|跟踪偏离]] · [[investment-knowledge-base#跟踪误差|跟踪误差]] · [[investment-knowledge-base#除息日|除息日]]
- **L 行为金融与交易行为**（11 条）：[[investment-knowledge-base#过度交易|过度交易]] · [[investment-knowledge-base#过度自信|过度自信]] · [[investment-knowledge-base#控制错觉|控制错觉]] · [[investment-knowledge-base#自我归因偏差|自我归因偏差]] · [[investment-knowledge-base#行动偏误|行动偏误]] · [[investment-knowledge-base#有限注意力|有限注意力]] · [[investment-knowledge-base#博彩偏好|博彩偏好]] · [[investment-knowledge-base#投资者记忆偏差|投资者记忆偏差]] · [[investment-knowledge-base#预先承诺|预先承诺]] · [[investment-knowledge-base#前景理论|前景理论]] · [[investment-knowledge-base#心理账户|心理账户]]
- **M 交易系统与执行**（10 条）：[[investment-knowledge-base#交易系统|交易系统]] · [[investment-knowledge-base#系统一致性|系统一致性]] · [[investment-knowledge-base#趋势跟踪|趋势跟踪]] · [[investment-knowledge-base#突破|突破]] · [[investment-knowledge-base#假突破|假突破]] · [[investment-knowledge-base#盈亏比|盈亏比]] · [[investment-knowledge-base#资金管理|资金管理]] · [[investment-knowledge-base#参数敏感性|参数敏感性]] · [[investment-knowledge-base#多周期共振|多周期共振]] · [[investment-knowledge-base#夜盘|夜盘]]




---

## A. 宏观与经济学

### 风险溢价

**别名**：Risk Premium、风险补偿、 Equity Risk Premium

**是什么**：投资者承担不确定性所要求、超出无风险利率的那部分额外预期收益。它解释「为什么长期股票收益通常高于国债」，但不保证任何一年都如此。

**怎么算**：`风险溢价 = 资产预期收益率 − 无风险利率`。它是**事前预期**，无法直接观测，只能用历史平均或隐含方法估计。

**在本板块**：高波动时要求更高风险溢价，等价于压低成长股当期估值；这是「加息预期升温 → 长久期成长股承压」的传导核心。

**容易错**：预期 ≠ 实现。[[risk-and-return]] 明确写的是「高风险对应高*预期*收益，不保证高*实现*收益」。

### 无风险利率

**别名**：Risk-free Rate、Rf、无风险收益率

**是什么**：理论上不存在违约风险的资产收益率，实务中常用短期美国国债收益率代理。

**在本板块**：[[investment-knowledge-base#夏普比率|夏普比率]] 的分子要减掉它；[[investment-knowledge-base#贴现率|贴现率]] 以它为起点。

**容易错**：「无风险」是模型假设，不是绝对无风险；用 3 个月还是 10 年期国债作代理，会显著改变计算结果，必须声明口径。

### 贴现率

**别名**：Discount Rate、折现率、要求回报率

**是什么**：把未来现金流换算成今天价值时所用的除数，等于无风险利率加上各类风险溢价。

**怎么算**：`现值 = 未来现金流 / (1 + 贴现率)^t`。现金流越靠后、贴现率越高，现值下降越快。

**在本板块**：NVDA 属于「现金流集中在远期」的长久期成长股，对贴现率变化比成熟公司更敏感。这是 FOMC 与利率路径影响估值的机制，而非情绪叙事。

**容易错**：贴现率变动改变的是**估值倍数**，不改变当期营收；把股价下跌直接归因于「业绩变差」是常见误判。

### 实际利率

**别名**：Real Interest Rate、实际收益率

**是什么**：剔除通货膨胀后的利率，近似 `名义利率 − 通胀预期`。代表资金真实的购买力成本。

**在本板块**：[[nvda-quant-data-sources]] 把 10 年期实际利率列作 FRED 跟踪项，因为它是长久期成长股贴现率的关键组成。

### CPI

**别名**：消费者物价指数、Consumer Price Index、通胀数据

**是什么**：衡量一篮子消费品与服务价格变化的指数，是通胀最常用的观测口径。

**在本板块**：与[[investment-knowledge-base#非农就业报告|非农]]并列为「计划内宏观事件」，发布时点固定、共识值公开。按 [[lessons]] 的 L-003，这类事件**只用于加宽预测分布，不用于选方向**。

**容易错**：CPI 有整体与核心（剔除食品能源）之分，同比与环比也不同；引用时必须写清是哪一个。

### 非农就业报告

**别名**：NFP、Nonfarm Payrolls、非农、大非农、就业报告

**是什么**：美国劳工统计局每月公布的非农业部门新增就业人数、失业率与时薪，通常在美东 08:30 发布。

**在本板块**：2026-11-06 的 10 月非农落在北京时间 21:30，即盘前预测发布之后、开盘之前。因此 [[2026-11-06|当日简报]] 写明「超预期 / 符合 / 低于预期」三条情景分支，而不是等数据出来再给方向。

**容易错**：修正值（前值下修）常比当月新增更重要；单月数据噪声大，市场反应取决于与**共识值**的偏差，而非绝对值好坏。

### FOMC

**别名**：联邦公开市场委员会、Federal Open Market Committee、议息会议、Fed 会议

**是什么**：美联储决定政策利率与资产负债表政策的会议，每年 8 次，会后发布声明、经济预测与主席记者会。

**在本板块**：硬事件节点（2026-12-08~09），配「影响路径 + 可验证指标」；点阵图与会议纪要分别单列跟踪。

**容易错**：「会议」与「纪要」不是同一天；纪要滞后约三周，反映的是当时讨论，不是最新立场。

### 点阵图

**别名**：Dot Plot、SEP 利率预测

**是什么**：FOMC 委员对未来各年末政策利率的匿名预测点阵，随经济预测摘要（SEP）一同发布。

**怎么读**：看中位数与点位的分散程度；点位下移代表委员整体倾向更宽松。

**容易错**：点阵图是**预测而非承诺**，不是利率路径的官方指引，且委员不构成投票约束。

### 收益率曲线

**别名**：Yield Curve、期限结构

**是什么**：不同到期期限国债收益率连成的曲线，常见形态为正常上倾、平坦与倒挂。

**在本板块**：用于判断宏观状态与银行/信用环境，属于背景变量，不进入每日预测的方向倾斜。

**容易错**：倒挂常被视为衰退领先信号，但领先期不稳定，不能当作择时开关。

### 系统性风险

**别名**：Systematic Risk、市场风险、不可分散风险

**是什么**：影响整个市场的风险（宏观、政策、流动性冲击），无法通过持有多只股票消除；与之相对的是公司自身的[[investment-knowledge-base#特质风险|特质风险]]。

**在本板块**：2026-11-05 的 NVDA −9.26% 中，约 −7.99% 由[[investment-knowledge-base#费城半导体指数|费半]]×[[investment-knowledge-base#Beta|Beta]] 解释，[[investment-knowledge-base#残差|残差]]仅 −1.26%，因此判为系统性去风险而非个股基本面事件。

**容易错**：把系统性下跌讲成公司故事，是最常见的归因错误。先看板块，再看个股。

### 特质风险

**别名**：Idiosyncratic Risk、非系统性风险、个股特异风险、个股风险

**是什么**：只影响单一公司的风险（财报、产品、诉讼、管理层），可通过分散化降低。

**在本板块**：用 `个股收益 − Beta × 板块收益` 的[[investment-knowledge-base#残差|残差]]近似度量；|残差| < 2% 时按系统性波动处理，不强行找公司理由。

### 杠杆与去杠杆

**别名**：Leverage、Deleveraging、margin call、强制平仓

**是什么**：借入资金或衍生品放大敞口；去杠杆是因亏损、保证金追缴或风控约束被迫减仓的过程。

**在本板块**：11-05 的「放大层」解释之一——拥挤仓位在急跌中被迫同时减仓，会使跌幅超出基本面变化，且与[[investment-knowledge-base#负 Gamma|负 Gamma]] 相互强化。

**容易错**：去杠杆卖出是**机械性**的，不代表卖方掌握了新的负面信息。

### 资本开支

**别名**：Capex、Capital Expenditure、CSP capex、云厂商资本开支

**是什么**：企业为购置或扩建长期资产（数据中心、服务器、电力设施）发生的支出，计入投资活动现金流而非当期费用。

**在本板块**：四大 CSP 的季度 capex 是 NVDA 需求侧最重要的一手证据；2026 Q3 同比 +84%~90% 且四家均指引 2027 继续增长，是判断「需求是否被推翻」的关键指标。

**容易错**：capex 是**支出计划**，不等于已确认订单；承诺、在建、已交付要分开看。

### 政策利率

**别名**：Federal Funds Rate、联邦基金利率、政策利率区间、基准利率

**是什么**：央行直接设定的短期利率目标，美国的政策利率由 FOMC 以“联邦基金目标区间”形式公布，例如 3.75%–4.00%。

**在本板块**：政策利率是[[investment-knowledge-base#贴现率|贴现率]]的起点；它通过 2Y/10Y [[investment-knowledge-base#国债收益率|国债收益率]]影响长久期成长股的估值倍数，不改变当期营收。

**容易错**：市场定价 ≠ 央行决定；CME FedWatch 与预测市场都是交易者预期，只有 FOMC 声明才是官方结果。

### 加息与降息

**别名**：Rate Hike、Rate Cut、加息、降息、紧缩周期、宽松周期

**是什么**：央行上调或下调政策利率的动作。加息通常压低估值、提高融资成本；降息通常相反，但对股价并非机械一一对应。

**在本板块**：2026-11 的宏观背景是“是否再加息”而非“何时降息”；周报把 12-04 非农与 12-08/09 FOMC 列为验证窗口，并保留多源概率冲突，不静默取舍。

**容易错**：把“加息预期升温”直接写成“明天会跌”；政策通过折现率与风险偏好传导，时点和幅度都要单独验证。

### PCE 通胀

**别名**：PCE Inflation、Personal Consumption Expenditures、个人消费支出物价指数、核心 PCE

**是什么**：衡量居民消费价格的通胀指标，是美联储更偏好的通胀口径；“核心 PCE”剔除食品与能源。

**在本板块**：PCE 与[[investment-knowledge-base#CPI|CPI]]共同决定[[investment-knowledge-base#FOMC|FOMC]]对通胀的判断，属于周报中的宏观驱动，不是 NVDA 公司层面的财报指标。

**容易错**：整体与核心、同比与环比、实际值与现在预测（nowcast）必须分开；媒体引用常数口径混用。

### 国债收益率

**别名**：Treasury Yield、美债收益率、10 年期国债收益率、2 年期国债收益率

**是什么**：政府债券的相对收益，常用 2 年期反映政策预期、10 年期反映增长与通胀的长期定价。

**在本板块**：它是[[investment-knowledge-base#无风险利率|无风险利率]]与[[investment-knowledge-base#贴现率|贴现率]]的可观测代理；收益率快速上行通常压制高估值成长股。

**容易错**：收益率上行可能来自通胀预期、实际利率或期限溢价，三者对股票的含义不同；单看点数不够。

---

## B. 财务与估值

### 市盈率

**别名**：P/E、PE、P/E Ratio、市盈率倍数、估值倍数

**是什么**：股价除以每股收益，直观含义是「按当前盈利水平，多少年回本」。

**怎么算**：`P/E = 价格 / EPS`。分子必须是**同一时点**的价格，分母必须声明是哪个期间、哪种 EPS。

**在本板块**：统一以 2026-11-05 收盘价 $181.60 为分子，得到 TTM 22.4x、FY2027 19.5x、FY2028 11.4x（见 [[2026-11-06]]）。

**容易错**：媒体同日出现 12.9x / 16.5x / 16.6x / 21.5x 四个互斥值，根源是财年、EPS 类型与价格时点混用；[[lessons]] 的 L-002 明令禁止用「便宜/贵」判断方向。

### 前瞻市盈率

**别名**：Forward P/E、预期市盈率、NTM P/E、动态市盈率

**是什么**：用未来 12 个月或下一财年**预测** EPS 作分母的市盈率。

**在本板块**：分析师目标价分歧的主要来源之一；预测 EPS 来自卖方模型，不是已实现数据，属 B/C 级信息。

**容易错**：与 TTM P/E 并列比较毫无意义；引用前必须问「哪个财年、谁的预测、何时更新」。

### TTM

**别名**：Trailing Twelve Months、过去十二个月、滚动十二个月

**是什么**：截至最近报告期的过去 12 个月实际财务数据之和，不含预测。

**在本板块**：TTM P/E 22.4x 是口径最干净、可复核的估值基准。

**容易错**：TTM 不等于自然年，也不等于财年；NVDA 财年 1 月底结束，两者错位一个月。

### NTM

**别名**：Next Twelve Months、未来十二个月

**是什么**：从当前时点起未来 12 个月的**预测**值，属于前瞻口径。

**容易错**：NTM 与[[investment-knowledge-base#前瞻市盈率|前瞻市盈率]]一样依赖预测，不同数据商对「起始月」的定义可能不同。

### 每股收益

**别名**：EPS、Earnings Per Share、每股盈利

**是什么**：归属于普通股股东的净利润 ÷ 加权平均流通股数。

**在本板块**：所有 P/E 的分母；必须区分 GAAP EPS、Non-GAAP EPS 与实际/预测。

**容易错**：股份回购会减少分母、抬高 EPS，即使净利润不变；用 EPS 增长代替利润增长会失真。

### GAAP 与 Non-GAAP

**别名**：美国公认会计原则、Generally Accepted Accounting Principles、调整后利润、pro forma

**是什么**：GAAP 是强制统一会计准则；Non-GAAP 是公司自行剔除非现金/一次性项目（如股权激励）后的补充口径。

**在本板块**：财报核验以 GAAP 为准，Non-GAAP 只作参考；两者差异本身是信息。

**容易错**：Non-GAAP 的剔除项由公司决定，跨公司不可比；不能把调整后 EPS 直接代入 GAAP 口径的估值比较。

### 财年

**别名**：Fiscal Year、FY、FY2027、财季、fiscal quarter

**是什么**：公司自行选定的 12 个月会计年度，不一定等于自然年。**NVDA 财年于 1 月底结束**，FY2027 覆盖 2026-02 ~ 2027-01。

**在本板块**：Q3 FY2027 财季截至 2026-10-25，财报日为 2026-11-17；所有估值讨论必须同时声明财年、EPS 类型与价格时点。

**容易错**：把 FY2027 当成自然年 2027，是本站明确列为「口径铁律」的错误。

### 毛利率

**别名**：Gross Margin、毛利率指引

**是什么**：`（营收 − 营业成本）/ 营收`，衡量产品本身的盈利空间，尚未扣除研发、销售与管理费用。

**在本板块**：Q3 FY2027 官方指引 74.0% ± 50bp，是财报核验的硬指标之一；50bp 即 0.5 个百分点（见[[investment-knowledge-base#基点|基点]]）。

**容易错**：毛利率高不等于净利率高；产品组合变化（如系统 vs 芯片）会显著改变它。

### 自由现金流

**别名**：FCF、Free Cash Flow

**是什么**：经营现金流减去资本开支，即企业在维持/扩张资产后可自由支配的现金。

**在本板块**：与[[investment-knowledge-base#供应承诺|供应承诺]]、存货、DSO 一起构成资产负债表风险跟踪组，用于检验「循环融资」质疑。

**容易错**：高增长期 FCF 被 capex 压低未必是恶化；要看投向与回报，而非单季数字。

### 应收账款周转天数

**别名**：DSO、Days Sales Outstanding、应收账款天数

**是什么**：`应收账款 / 营收 × 天数`，近似表示销售后平均多久收到现金。

**在本板块**：若营收高增同时 DSO 明显拉长，可能提示客户付款能力或融资结构变化，是循环融资质疑的可验证指标。

**容易错**：季度末时点值波动大，需与合同负债、客户集中度一起看。

### 供应承诺

**别名**：Purchase Commitments、采购承诺、supply commitments

**是什么**：公司为锁定未来产能已签约、但尚未交付的采购义务，通常在财报附注披露。

**在本板块**：Q2 FY2027 披露约 2,790 亿美元，是「需求确定性」与「资产负债表风险」并存的双刃剑，被多空双方同时引用。

**容易错**：承诺是义务不是收入；需求若转弱，它可能变成存货减值风险。

### 业绩指引

**别名**：Guidance、营收指引、Q4 指引、公司指引

**是什么**：管理层对下一季/下一年度关键财务指标的公开预期，不是审计后的实际结果。

**在本板块**：Q3 FY2027 官方指引营收 1,080 亿美元 ±2%、毛利率 74.0% ±50bp；财报日核验「实际 vs 指引」与市场共识的偏差。

**容易错**：指引由公司设定，含管理预期与口径选择；「超指引」不等于「超市场预期」。

### 10-Q 与 10-K

**别名**：季报、年报、10-Q、10-K、SEC filing、定期报告

**是什么**：美国上市公司向 SEC 提交的季度（10-Q）与年度（10-K）法定报告，含财务报表、管理层讨论与风险因素。

**在本板块**：属 A 级一手来源，用于核验存货、DSO、供应承诺、出口管制风险披露；入口见 [[nvda-quant-data-sources]] 的 SEC EDGAR 行。

**容易错**：新闻稿与 CFO Commentary 是摘要，法律披露以 10-Q/10-K 为准。

### 分析师目标价

**别名**：Price Target、目标价、共识价、analyst consensus、评级

**是什么**：卖方分析师给出的未来价格估计，通常附 Buy / Hold / Sell 评级与估值模型。

**在本板块**：62 位分析师目标价区间 $180–$515，**高低相差 2.86 倍**，被用作「分歧极大」的量化证据，而非预测输入。

**容易错**：目标价有持仓与投行业务背景、更新不同步；均价隐含涨幅不具预测价值。

### 循环融资

**别名**：Vendor Financing、供应商融资、circular financing

**是什么**：供应商向客户提供融资或投资，客户再用该资金采购供应商产品，使收入与资金流形成闭环。

**在本板块**：空方（George Noble）以此类比 2000 年思科的供应商融资，作为系统性脆弱性质疑；可验证指标是应收账款、DSO、客户集中度与关联投资披露。

**容易错**：类比不是证据。需先确认资金流是否真的闭环、规模是否重大，再谈风险。

---

## C. 交易机制与市场结构

### 市价单

**别名**：Market Order、市价委托

**是什么**：以当时最优可得价格立即成交的订单，优先保证成交而非价格。

**在本板块**：[[order-types]] 建议新手优先用限价单买 NVDA / 黄金，避免波动时滑点。

**容易错**：急跌或盘前流动性差时，成交价可能远低于屏幕价。

### 限价单

**别名**：Limit Order、限价委托

**是什么**：指定最高买价 / 最低卖价，只有触及才成交，优先保证价格而非成交。

**容易错**：「挂了单」不等于「成交了」；快速行情中可能完全不成交，造成踏空。

### 止损单

**别名**：Stop Order、Stop-Loss、止损委托、跟踪止损、Trailing Stop、括号单、Bracket

**是什么**：价格触及触发价后转为市价单（Stop）或限价单（Stop-Limit）；跟踪止损的触发价随有利方向移动，括号单同时挂止盈与止损。

**在本板块**：属于[[risk-management|风控]]工具，用于把「亏到哪离场」变成可执行纪律。

**容易错**：触发后按市价成交，跳空缺口下实际成交价可能远差于触发价；止损不是损失上限保证。

### 滑点

**别名**：Slippage

**是什么**：预期成交价与实际成交价之差，由流动性、波动与订单规模共同决定。

**在本板块**：[[nvda-backtest-discipline]] 用 14bp 往返成本近似包含佣金与滑点，避免回测高估收益。

**容易错**：回测若按收盘价无成本成交，等于假设无限流动性，是最常见的虚假收益来源。

### 买卖价差

**别名**：Bid-Ask Spread、价差、spread

**是什么**：最优买价与最优卖价之间的差额，是流动性最直接的度量。

**在本板块**：盘前盘后时段价差扩大，是盘前报价只能作为「带噪代理」的原因之一。

### 保证金

**别名**：Margin、保证金账户、margin account、融资融券

**是什么**：向券商借入资金或证券进行交易所需抵押的资金；放大盈亏同时引入追缴与强平风险。

**在本板块**：[[risk-and-return]] 把杠杆风险单列为新手慎用项；本板块不做任何实盘交易。

### 做市商

**别名**：Market Maker、流动性提供者

**是什么**：持续报出买卖双向价格、从价差中获利的机构，为市场提供即时流动性。

**在本板块**：与[[investment-knowledge-base#负 Gamma|Gamma 对冲]]行为相关——做市商为保持中性而进行的机械买卖会放大日内波动。

### 订单流付款

**别名**：PFOF、Payment for Order Flow

**是什么**：券商把客户订单流转卖给做市商执行并收取费用，可能带来利益冲突。

**在本板块**：[[ibrk-overview]] 记录 IBKR Pro 不采用该模式，作为broker选择的比较项。

**容易错**：零佣金不等于零成本，执行质量需单独评估。

### T+1 结算

**别名**：T+1、结算周期、settlement

**是什么**：交易日后第 1 个交易日完成证券与资金交割；美股自 2024 年起由 T+2 改为 T+1。

**容易错**：结算日 ≠ 成交日；跨境入金与换汇时间另计。

### W-8BEN

**别名**：W-8BEN 表、非美税务居民声明

**是什么**：非美国税务居民向券商提交的声明表，用于适用税收协定、避免美国备用预扣税。

**在本板块**：[[00-Investment]] 免责声明提示跨境投资涉及 W-8BEN 等税务问题；通常需定期更新。

### ETF

**别名**：Exchange-Traded Fund、交易所交易基金、GLD、GLDM、IAU、QQQ

**是什么**：在交易所像股票一样买卖、通常跟踪某指数或资产的基金。

**在本板块**：GLD / GLDM / IAU 为黄金 ETF 示例，QQQ 跟踪纳斯达克 100，用作板块比较基准。

**容易错**：ETF 有管理费率与跟踪误差；持有黄金 ETF 不等于持有实物黄金，税务处理也不同。

### 盘前盘后交易

**别名**：Pre-market、After-hours、盘前、盘后、延长时段交易

**是什么**：常规交易时段（09:30–16:00 ET）之外的撮合时段，流动性较低、价差较大。

**在本板块**：盘前涨跌被用作[[investment-knowledge-base#开盘缺口|开盘缺口]]的**带噪代理**；[[00-Session-Lab]] 明确标注它可能偏离正式开盘价 1pp 以上，是预测匹配条件的主要误差源。

**容易错**：盘前价不是正式开盘价，也不是可执行报价；不同数据商的盘前口径不一致。

### 开盘缺口

**别名**：Gap、跳空缺口、隔夜缺口、gap up、gap down

**是什么**：当日开盘价相对前一日收盘价的跳空幅度，`缺口 = 开盘价 / 前收 − 1`。

**在本板块**：`收盘对收盘收益 ≈ 隔夜缺口 + 日内收益`，用于把预测拆成「开盘后怎么走」的隐含 open→close 判断；历史[[investment-knowledge-base#缺口回补率|缺口回补率]]由 5 年真实日线统计，小缺口 36.5%、大幅高开仅 14.9%。

**容易错**：不存在普适的「必补缺口」；大缺口伴随放量时回补率显著下降，且负缺口通常比正缺口更大。

### 收盘对收盘收益

**别名**：Close-to-Close Return、cc_return、收盘涨跌、当日涨跌

**是什么**：`今收 / 昨收 − 1`，预测与评分的统一目标变量。

**在本板块**：5 档分为 `≤-3% / -3~-1% / -1~+1% / +1~+3% / ≥+3%`；所有 Brier、RPS、方向命中都基于它。

**容易错**：与盘中快照、开盘缺口、日内收益不可混用；11-05 媒体出现 −9.26% / −9.18% / −7.3% / −6.94% 四个数字，只有 −9.26% 是收盘值。

### 日内收益

**别名**：Open-to-Close Return、open→close、oc_return、日内涨跌、开盘后视角

**是什么**：`今收 / 今开 − 1`，衡量开盘之后常规交易时段内的走势，不含隔夜跳空。

**在本板块**：因为 `收盘对收盘收益 ≈ 隔夜缺口 + 日内收益`，当盘前缺口已知时，预测卡片会给出**隐含的 open→close 期望**：正值代表缺口延续，负值代表缺口回吐。2026-11-06 首期预测为 **−1.38%**，即判断缺口回吐而非延续；复盘时对这一判断单独评分。

**容易错**：日内收益不是「当天涨跌」；盘前价只是正式开盘价的带噪代理，缺口误差会直接传到这个分解里。

---

## D. 统计学与概率

### 期望值

**别名**：Expected Value、E[r]、期望收益、数学期望

**是什么**：按概率加权后的平均结果，`E[X] = Σ pᵢxᵢ`。它描述长期平均，不描述单次会发生什么。

**在本板块**：预测卡片同时给 5 档概率与 E[r]；复盘用 `|E[r] − 实际值|` 检查中心估计是否系统性偏移。

**容易错**：E[r] 为正不代表「今天大概率涨」；分布可能两尾很厚、中间很薄。

### 标准差与方差

**别名**：Standard Deviation、Variance、标准差、方差、波动率度量

**是什么**：方差是偏离均值幅度的平方平均，标准差是其平方根；金融里用来度量收益的「颠簸程度」。

**怎么算**：`σ = sqrt( Σ(rᵢ − r̄)² / (n−1) )`；日频换算成年化需乘 `√252`（见[[investment-knowledge-base#年化|年化]]）。

**在本板块**：[[investment-knowledge-base#已实现波动率|已实现波动率]]、[[investment-knowledge-base#布林带|布林带]]、[[investment-knowledge-base#夏普比率|夏普比率]]都以它为基础。

**容易错**：标准差对称惩罚上涨与下跌，而投资者通常只怕下行；它也不是尾部风险的完整度量。

### 概率分布

**别名**：Probability Distribution、五档概率、概率桶、概率向量

**是什么**：给所有可能结果分配概率的函数；本站把连续收益率离散成 5 个有序档位来表达。

**在本板块**：预测必须报分布而非点位（[[lessons]] L-006）；最大桶概率 >45% 视为过度自信信号。

**容易错**：「最可能的档位」（众数）概率常常只有 30% 左右，把它当成「预测结论」会严重误读。

### 条件频率

**别名**：Conditional Frequency、条件基准率、匹配样本、历史频率

**是什么**：在限定条件下统计的事件频率，例如「大幅高开且量比 >2 时，日内上涨的比例」。

**在本板块**：预测先验来自 5 年真实日线按「缺口方向 + 缺口量级带 + 波动率状态」匹配后的 5 档频率，**匹配样本数必须一并披露**。

**容易错**：条件频率是相关性描述，不是因果；细分后样本常不足 30 例，置信度很低。

### 基准率

**别名**：Base Rate、无条件基准率、先验、prior

**是什么**：不附加任何条件时，事件在历史上的总体发生频率，是概率判断的起点。

**在本板块**：`signals.py` 先算无条件基准率，再用[[investment-knowledge-base#倾斜|倾斜]]调整；匹配样本 <30 时以它为主、弱化倾斜。

**容易错**：忽略基准率、只凭近期故事判断，是最常见的概率误判（基率谬误）。

### 拉普拉斯平滑

**别名**：Laplace Smoothing、加一平滑、add-one smoothing

**是什么**：给每个类别的计数加一个小常数 α，避免有限样本中出现 0% 或 100% 的极端概率。

**怎么算**：`pₖ = (countₖ + α) / (N + α·K)`。

**在本板块**：`config.json` 设 `laplace_alpha`，防止小样本匹配条件下某档概率被估成 0，导致后续 log-odds 计算崩溃。

**容易错**：平滑会向均匀分布收缩；α 越大越保守，必须固定并预注册，不能事后调。

### 置信区间

**别名**：Confidence Interval、CI

**是什么**：基于样本对**未知参数**（如真实均值）给出的区间估计，反映抽样不确定性。

**在本板块**：与[[investment-knowledge-base#预测区间|预测区间]]严格区分——记分板核查的是后者。

**容易错**：95% 置信区间不是说「真实值有 95% 概率落在这个已算出的区间里」；它描述的是构造方法的长期覆盖性质。

### 预测区间

**别名**：Prediction Interval、80% 区间、区间覆盖、interval coverage

**是什么**：对**未来单次观测值**给出的区间，需覆盖参数不确定性与观测噪声，因此比置信区间宽。

**在本板块**：每期预测输出 80% 区间；长期覆盖率应接近 80%，明显偏低 = 过度自信。2026-11-05 演练中 −9.26% 击穿区间，是产生候选经验的触发条件。

**容易错**：区间覆盖率要看**长期频率**，单日击穿不能立刻证明模型错；反过来，连续覆盖良好也不代表有分辨力。

### 统计显著性

**别名**：Statistical Significance、p 值、p-value、假设检验、显著性水平

**是什么**：在「无效应」的原假设下，观察到当前或更极端数据的概率（p 值）；p 小于预设阈值时称显著。

**在本板块**：[[nvda-backtest-discipline]] 用 Deflated Sharpe 0.566（<0.95）判定「策略不显著」，因此结论是**没有找到可执行策略**。

**容易错**：p 值不是「原假设为真的概率」；试了很多策略再挑一个报 p 值，必须做[[investment-knowledge-base#多重检验|多重检验]]校正。

### 多重检验

**别名**：Multiple Testing、数据窥探、data snooping、多重比较、Bonferroni 校正

**是什么**：检验次数越多，纯偶然出现「显著」结果的概率越高；需要提高阈值或用 Deflated Sharpe / PBO 等方法校正。

**在本板块**：回测明确声明只试了 8 个变体，且**此前任何指标/窗口/阈值搜索未计入**，所以 DSR 0.566 仍偏乐观。

**容易错**：「我只报告最好的那个」不等于「我只试了一个」；未声明的搜索次数会让所有显著性结论失效。

### 过拟合

**别名**：Overfitting、曲线拟合、curve fitting、参数过拟合

**是什么**：模型把训练样本中的噪声当成规律，样本内表现好、样本外失效。

**在本板块**：[[nvda-quant-data-sources]] 建议**先读回测纪律再学指标库**，理由正是「反过来会非常熟练地生产过拟合结果」。

**容易错**：样本内 Sharpe 高不构成证据；必须看[[investment-knowledge-base#样本内与样本外|样本外]]与选择过程本身能否泛化。

### 样本内与样本外

**别名**：In-sample、Out-of-sample、OOS、训练集、测试集、train、test

**是什么**：用于拟合参数的数据段 vs 完全未参与拟合、只用于评估的数据段。

**在本板块**：3 折 [[investment-knowledge-base#Walk-forward|Walk-forward]]，训练 504 根 / 测试 126 根，中间有 purge + embargo 隔离；拼接 OOS 共 378 根。

**容易错**：如果测试集被用于挑参数，它就不再是样本外；「拼接 OOS」与「全样本买入持有」区间不同，收益率不可直接比较。

### 校准

**别名**：Calibration、概率校准、校准能力、可靠性

**是什么**：报「70%」的事件，长期是否真的约 70% 发生。它是**概率与频率的一致性**，不是猜对方向的能力。

**在本板块**：[[00-Session-Lab]] 开篇明确：本板块的目标不是「猜对」，而是训练校准能力；因此用严格适当评分规则而非胜率。

**容易错**：一个永远报 50% 的预测器校准完美却没有[[investment-knowledge-base#分辨力|分辨力]]，两者需同时看。

### 分辨力

**别名**：Resolution、区分度、锐度、sharpness

**是什么**：预测能否在不同情境下给出明显不同的概率，把「该发生」与「不该发生」的情况区分开。

**在本板块**：Brier 分解 = 校准 − 分辨力 + 不确定性；只有校准没有分辨力，说明模型没用到信息。

### 严格适当评分规则

**别名**：Proper Scoring Rule、适当评分规则、scoring rule

**是什么**：一类评分函数，只有当预测者报告**真实信念概率**时，期望得分才最优；因此无法通过装自信或保守来刷分。

**在本板块**：[[00-Session-Lab]] 的 Brier / RPS 都属此类，来源为 Brier (1950)、Gneiting & Raftery (2007)。

**容易错**：方向命中率**不是**严格适当评分规则，容易被「永远报五五开」糊弄，所以只能作辅助指标。

### Brier 分数

**别名**：Brier Score、多分类 Brier、布里尔分数

**是什么**：预测概率与实际结果（0/1 向量）的均方误差；多分类形式 `Σ(pₖ − oₖ)² / 2`。

**怎么读**：越低越好；「永远五五开」在二分类下约 0.25 可作参照。2026-11-05 演练实得 **0.541**，属严重失准。

**在本板块**：与 RPS、方向命中、区间覆盖、期望误差共同构成综合得分；**样本 <30 时任何得分都不用于改规则**（[[lessons]] L-005）。

### RPS

**别名**：Ranked Probability Score、等级概率评分、有序 RPS

**是什么**：对**有序**类别比较累计概率误差的评分，惩罚「错得远」——预测暴跌却大涨，比预测小跌更糟。

**在本板块**：因 5 档收益天然有顺序（崩→跌→平→涨→暴涨），RPS 比无视顺序的 Brier 更贴合任务；11-05 演练实得 0.360。

**容易错**：RPS 依赖档位顺序与边界定义；改了分档就不能与历史分数直接比较。

### 方向命中率

**别名**：Direction Hit Rate、命中率、胜率、hit rate

**是什么**：预测方向（P(涨) ≥ 0.5 判涨）与实际涨跌符号一致的比例。

**在本板块**：记分板辅助指标，50% 是抛硬币基准。

**容易错**：最容易被高估的指标——不看幅度、不看置信度、样本 <30 时完全不具统计意义。

### 相关系数

**别名**：Correlation、相关系数、ρ、相关性

**是什么**：衡量两个变量线性共动程度，取值 −1 ~ +1；0 表示无线性相关，不代表独立。

**在本板块**：[[asset-allocation]] 用「低相关资产组合」解释分散化；[[investment-knowledge-base#Beta|Beta]] 本质上是收益与基准的回归斜率，与相关系数有关但不等同。

**容易错**：相关不是因果；危机中相关性常集体上升，历史低相关不能保证分散效果持续。

### 线性回归

**别名**：Regression、OLS、最小二乘、回归

**是什么**：用一条直线拟合自变量与因变量关系，斜率表示自变量每变动 1 单位时因变量的平均变化。

**在本板块**：`beta = Cov(个股收益, 板块收益) / Var(板块收益)`，用 60 日窗口估计；2026-11-05 实测 beta 0.67。

**容易错**：回归斜率对窗口与异常值敏感；它描述平均共动，不解释某一天为什么跌。

### 残差

**别名**：Residual、个股残差、特异收益、alpha 残差

**是什么**：实际值减去模型预测值；本站定义为 `个股收益 − Beta × 板块收益`。

**在本板块**：归因第一步。|残差| < 2% 视为系统性波动（[[lessons]] L-001），不再编公司故事；11-05 残差仅 −1.26%。

**容易错**：残差大不等于找到了原因，它只是说明「板块解释不了」，可能是计划外消息、数据误差或模型失效。

### 偏度与峰度

**别名**：Skewness、Kurtosis、肥尾、厚尾、三阶矩、四阶矩

**是什么**：偏度描述分布不对称（负偏 = 左尾更长），峰度描述尾部厚度（高峰度 = 极端事件更常见）。

**在本板块**：[[investment-knowledge-base#DSR|Deflated Sharpe]] 的计算里用偏度/峰度修正 Sharpe 的方差，避免非正态收益高估显著性。

**容易错**：正态分布假设会系统性低估暴跌概率；这正是「加宽两尾」而非只调中心的技术理由。

### 前视偏差

**别名**：Look-ahead Bias、未来函数、point-in-time 违规

**是什么**：回测或复盘时用了当时还不可得的信息（如当日收盘价、后来修正的数据）。

**在本板块**：`demo_backfill.py` 严格截断到 2026-11-04 收盘的信息重建预测，再与 11-05 实际结果对照；未完成 bar 一律按最后已完成交易日对齐。

**容易错**：最常见的隐蔽形式是「用了修订后的财务数据」或「VIX 当日未完成 bar」。

### 幸存者偏差

**别名**：Survivorship Bias

**是什么**：只考察存活至今的样本（如仍在交易的股票、仍在运营的基金），系统性高估历史表现。

**在本板块**：历史比较只用当前标的自身日线，不做全市场选股，因此影响较小；但若未来引入「历史成分股回测」必须处理。

### 信噪比

**别名**：Signal-to-Noise Ratio、SNR、信号噪声比

**是什么**：信号强度与噪声强度的比值；在收益序列中用于衡量「期望」相对于「波动」有多容易被观测到。

**怎么算**：独立同分布下，持有 `T` 期的累计期望约 `μT`、累计波动约 `σ√T`，故 `SNR(T) = μT/(σ√T) = μ√T/σ`，随 `√T` 提升。期望等于 1 个标准差的交叉点为 `T* = (σ/μ)²`；若单期成本为 `c`，改用 `μ_net = μ − c`。

**在本板块**：[[why-retail-overtrade]] §2 用它解释「为什么盯盘看到的波动远大于账户期望」；原文示例 `μ=0.16%/日`、`σ=1.15%/日` 的 `T*≈51.7` 个交易日。统计显著性（约 95% 单侧）需 `T≈(1.96σ/μ)²`，与「期望追平 1 个标准差」不是同一门槛。

**容易错**：把教学参数当可实现收益；忽略交易成本与厚尾、波动聚集，`√T` 在正常市场假设下才成立。

---

## E. 量化指标与算法

### 简单收益与对数收益

**别名**：Simple Return、Log Return、简单收益、对数收益、pct_change

**是什么**：简单收益 `r = P_t / P_{t−1} − 1`，可直接跨资产加总到组合；对数收益 `ln(P_t/P_{t−1})` 可跨时间相加。

**在本板块**：[[investment-knowledge-base#收盘对收盘收益|收盘对收盘收益]]与缺口、日内收益都用简单收益；累计与年化计算用对数收益更稳。

**容易错**：两者在 ±10% 以内接近，大跌时差异明显；`−9.26%` 对应的对数收益约 `−9.72%`，混用会污染事件收益。

### 年化

**别名**：Annualize、年化收益、年化波动率、√252

**是什么**：把日频统计量换算成一年尺度：波动率乘 `√252`（交易日数），收益按复利 `（1+r)^252 − 1`。

**在本板块**：RV20 年化 45.7%、Sharpe 年化 1.19 都依赖这个换算；252 是约定值，必须写入口径。

**容易错**：波动率按 √时间 缩放只在收益近似独立同分布时成立；存在自相关时年化会低估或高估。

### 简单移动平均线

**别名**：SMA、Moving Average、均线、SMA20、SMA50、SMA200、200 日均线、200 日线、20 日线、50 日线

**是什么**：过去 N 日收盘价的算术平均，用于平滑噪声、刻画趋势位置。

**怎么算**：`SMA_N(t) = mean(P_{t−N+1..t})`；本站用 20 / 50 / 200 日三个窗口，实测 213.68 / 220.64 / 204.66。

**在本板块**：价格相对 200 日线 −11.27% 是「趋势破位」的量化描述；[[lessons]] L-004 规定破位且「站稳」未确认时不抄底。

**容易错**：均线是滞后指标，天然慢半拍；金叉死叉在震荡市会连续发出假信号，不能单独当方向依据。

### 指数移动平均线

**别名**：EMA、Exponential Moving Average、指数平滑

**是什么**：对近期价格赋予更高权重的加权均线，权重按衰减因子递推，反应快于 SMA。

**怎么算**：`EMA_t = α·P_t + (1−α)·EMA_{t−1}`，常用 `α = 2/(N+1)`。

**在本板块**：[[investment-knowledge-base#MACD|MACD]] 由两条 EMA 之差构成；[[investment-knowledge-base#Wilder 平滑|Wilder 平滑]]是 α=1/N 的慢速变体。

**容易错**：EMA 与 SMA 数值不可直接比较；初始化方式会影响早期值，需足够预热期。

### Wilder 平滑

**别名**：Wilder's Smoothing、RMA、Wilder 移动平均

**是什么**：J. Welles Wilder (1978) 提出的平滑法，递推系数 `α = 1/N`，比标准 EMA 更慢更稳。

**在本板块**：[[investment-knowledge-base#RSI|RSI(14)]] 与[[investment-knowledge-base#ATR|ATR(14)]] 都用它；实测收盘 RSI(14) = **25.4**。

**容易错**：RSI 用简单平均还是 Wilder 平滑，结果差别明显；试运行简报的 33.6 是 15:34 盘中值，与收盘值 25.4 口径不同，不可混用。

### RSI

**别名**：相对强弱指数、Relative Strength Index、RSI(14)、超卖、超买、oversold、overbought

**是什么**：把一段时间内上涨幅度与下跌幅度标准化成 0–100 的震荡指标，度量「涨得是否过急」。

**怎么算**：`RS = 平均涨幅 / 平均跌幅`（Wilder 平滑），`RSI = 100 − 100/(1+RS)`；常用 14 日。

**在本板块**：25.4 < 30 属超卖，对应一条**轻微上偏**的预注册倾斜（均值回复假设），权重刻意压低。

**容易错**：超卖不等于「该买」；强趋势中 RSI 可长期停在超卖区。本站只用 RSI 作极端度度量，不作方向预测。

### MACD

**别名**：Moving Average Convergence Divergence、异同移动平均线、MACD 柱、DIF、DEA

**是什么**：快慢两条 EMA 之差（12 日与 26 日），再对其做 9 日 EMA 得到信号线；柱状图 = 两者之差。

**怎么算**：`MACD = EMA12 − EMA26`，`Signal = EMA9(MACD)`，`Hist = MACD − Signal`。实测柱值 −2.980。

**在本板块**：归入趋势/动量组，只作状态描述；方向倾斜来自[[investment-knowledge-base#动量|动量]]与均线位置，不来自 MACD 金叉。

**容易错**：MACD 是价格的线性变换，不含新信息；在急跌后柱值极端负很常见，不能据此断言反转。

### ATR

**别名**：Average True Range、真实波幅均值、ATR(14)、ATR 占价格

**是什么**：过去 N 日「真实波幅」（含跳空）的平均值，度量单日典型波动幅度，不含方向。

**怎么算**：`TR = max(高−低, |高−前收|, |低−前收|)`，再取 Wilder 平滑；本站除以价格得 ATR% = 4.04%。

**在本板块**：决定预测分布**宽度**的参考量之一；高 ATR 时加宽两尾，而非调方向。

**容易错**：ATR 是绝对价格幅度（美元），跨价格水平比较必须用 ATR%。

### 布林带

**别名**：Bollinger Bands、布林带 z-score、BB、标准差通道

**是什么**：N 日均线上下各加减 k 倍标准差形成的通道，用于度量价格偏离均线的极端程度。

**怎么算**：`z = (P − SMA20) / (k·σ20)`，本站 k=2，实测 z = −2.92。

**在本板块**：只作极端度度量；z < −2 说明价格远低于近期均值，与「超卖」互为印证，但不产生买点。

**容易错**：z-score 假设分布近似对称稳定；在波动率骤升时通道会同步变宽，z 未必随之变大。

### 已实现波动率

**别名**：Realized Volatility、RV、RV20、历史波动率、年化波动率

**是什么**：用过去 N 日**实际**收益率算出的标准差并年化，与期权市场预期的[[investment-knowledge-base#隐含波动率|隐含波动率]]相对。

**怎么算**：`RV20 = std(最近20日日收益) × √252`，实测 45.7%。

**在本板块**：[[investment-knowledge-base#倾斜|预注册倾斜]]之一——高 RV 时把概率向中心收缩、加宽两尾（依据 Moreira & Muir 2017 波动率管理）。

**容易错**：它是**回溯**的，不能预测未来波动水平突变；与 VIX（前瞻 30 天）口径不同，不可直接相减比较。

### 量比

**别名**：Volume Ratio、成交量比率、volume ratio、量比 ADV20、量能

**是什么**：当日成交量 ÷ 过去 20 个交易日平均成交量，衡量「今天比平常活跃多少」。

**怎么算**：`量比 = V_t / ADV20`；2026-11-05 实测 3.03 亿股 / 1.035 亿股 = **2.928x**。

**在本板块**：[[investment-knowledge-base#PEAD|PEAD 四条件]]之一（>2x 视为巨量）；下跌放量常读作[[investment-knowledge-base#派发|派发]]，反弹缩量常读作[[investment-knowledge-base#空头回补|空头回补]]。

**容易错**：分母必须是 20 日均量，不能用「前一日成交量」代理（试运行版 2.054 因此偏小）；指数类标的 `^SOX / ^VIX / ^GSPC` 的 volume 为 0，不能用于量能信号。

### ADV20

**别名**：Average Daily Volume 20、20 日均量、ADV、平均日成交量

**是什么**：过去 20 个交易日成交量的算术平均，是[[investment-knowledge-base#量比|量比]]的标准分母，实测 103.5M 股。

**在本板块**：`code/data/manifest.json` 记录 Yahoo 与部分媒体的成交量口径差异（11-05：303,158,900 vs 306,127,783 股）。

**容易错**：ADV 受拆股、指数调仓、财报日影响；窗口必须用**不含当日**的前 20 日，否则会稀释异常量本身。

### OBV

**别名**：On-Balance Volume、能量潮

**是什么**：按当日涨跌方向累加/累减成交量的累计指标，用于观察量能是否配合价格趋势。

**怎么算**：涨则 `OBV += V`，跌则 `OBV −= V`，平则不变。

**在本板块**：`signals.py` 手写实现，归入量能组，仅作辅助观察，不进入预测倾斜。

**容易错**：OBV 是累计量，绝对值无意义，只看斜率；对大幅跳空日敏感，易被单日噪声主导。

### 52 周分位

**别名**：52 周位置、52-week percentile、距 52 周高点、drawdown

**是什么**：当前价格在过去 52 周最高/最低区间中的相对位置；本站同时给出「距 52 周高点」的跌幅。

**在本板块**：实测分位 21.9%、距高点 −25.38%，用于描述价格所处的历史区间，不用于预测方向。

**容易错**：分位低不代表便宜；若盈利预期同步下修，低分位可能只是合理重定价。

### Beta

**别名**：贝塔系数、β、beta vs SOX、板块 beta、系统性敏感度

**是什么**：个股收益对基准收益的回归斜率，表示基准每变动 1% 时个股平均变动多少。

**怎么算**：`β = Cov(r_i, r_m) / Var(r_m)`，本站用 60 日窗口对费半计算，实测 **0.67**。

**在本板块**：归因核心。`个股收益 − β × 费半收益` = [[investment-knowledge-base#残差|残差]]；11-05 费半 −12.25% × 0.67 ≈ −8.2%，与演练用的 0.65 对应 −7.99%。

**容易错**：Beta 随窗口、基准选择（费半 vs 标普）与极端日变化；用标普算出的 beta 与用费半算出的不可混用。

### Alpha

**别名**：阿尔法、超额收益、alpha、Jensen's Alpha

**是什么**：扣除基准与因子暴露后剩下的收益，通常指「选股/择时带来的额外回报」。

**在本板块**：与[[investment-knowledge-base#残差|残差]]概念接近，但本站不用它评价策略，因为回测的 [[investment-knowledge-base#DSR|DSR]] 0.566 已说明尚无显著证据。

**容易错**：未做因子中性化的「超额收益」往往只是 beta 暴露；高 beta 股票在牛市里看起来有 alpha。

### 动量

**别名**：Momentum、12-1 月动量、趋势动量、动量因子、动量崩溃

**是什么**：过去涨得多的资产在中期继续相对强势的经验规律（Jegadeesh & Titman 1993）；12-1 月动量刻意跳过最近一个月以规避短期反转。

**怎么算**：本站 `momentum_12_1 = P_{t−21} / P_{t−252} − 1`，实测 −8.60%。

**在本板块**：价格低于 200 日线时给轻微下偏倾斜；但 [[earnings-drift-strategy]] 的 8 次财报实测是重要负面实证，任何「跟随趋势」直觉先按反证处理。

**容易错**：动量在急跌后 V 型反转时最容易崩溃；它不是无条件成立的定律。

### 超额收益

**别名**：Excess Return、相对强弱、NVDA vs SOX 超额、相对收益

**是什么**：个股收益减去基准收益，度量相对表现。

**在本板块**：实测 NVDA 20 日相对费半超额 +7.41%，用于区分「跟随板块」与「个股独立行情」。

**容易错**：未经 beta 调整的超额收益混合了系统性暴露；严格比较应看[[investment-knowledge-base#残差|残差]]。

### 最大回撤

**别名**：Max Drawdown、MDD、峰值回撤、最大跌幅

**是什么**：从历史峰值到随后谷底的最大跌幅，反映「最坏情况下会亏多少」。

**怎么算**：`MDD = min(P_t / max_{s≤t} P_s − 1)`；回测拼接 OOS 为 −20.2%，全样本买入持有 −66.4%。

**在本板块**：与 Sharpe 并列展示，防止只看收益不看风险；两段区间不同，收益率不可直接比较。

**容易错**：最大回撤是**已实现**样本内的单一点，不是未来风险上限；样本越长，观测到的回撤通常越大。

### 夏普比率

**别名**：Sharpe Ratio、SR、夏普值、风险调整收益

**是什么**：每单位总风险换来的超额收益，`(收益 − 无风险利率) / 收益标准差`，年化后便于跨策略比较。

**在本板块**：3 折 walk-forward 拼接 OOS 年化 Sharpe **1.19**，看似不错，但逐折在 0.35~2.69 间摆动，且 [[investment-knowledge-base#DSR|DSR]] 0.566 不显著 → 判定无可执行策略。

**容易错**：Sharpe 对非正态、自相关、样本长度敏感；调参次数越多，最高 Sharpe 越可能是运气（见[[investment-knowledge-base#多重检验|多重检验]]）。

### DSR

**别名**：Deflated Sharpe Ratio、DSR、deflated Sharpe、修正夏普比率

**是什么**：Bailey & López de Prado (2014) 提出的修正，把试验次数、样本长度、偏度与峰度纳入，输出「真实 Sharpe > 0」的概率式显著性度量。

**怎么读**：>0.95 才算显著；本站实测 **0.566**，因此结论是「没有找到可执行策略」。

**在本板块**：[[nvda-backtest-discipline]] 明确声明仅计 8 个显式变体，未计入此前的指标/窗口搜索，所以 0.566 仍偏乐观。

**容易错**：DSR 只能惩罚你**声明**的试验次数；隐瞒搜索次数会让修正形同虚设。

### PBO

**别名**：Probability of Backtest Overfitting、PBO、PBO-lite、回测过拟合概率

**是什么**：Bailey 等 (2017) 提出的指标，衡量「样本内最优策略在样本外跑输中位数」的频率。

**怎么读**：越接近 0.5 越糟（选择过程在生产噪音）；本站 PBO-lite **0.33**，3 折中有 1 折样本内冠军在 OOS 低于中位数。

**在本板块**：与 DSR 并列作为「负面证据」的一部分，见 [[nvda-backtest-discipline]]。

**容易错**：折数少时 PBO 估计极不稳定；0.33 只说明「未见灾难性过拟合」，不构成策略有效性证据。

### VIX

**别名**：波动率指数、CBOE Volatility Index、恐慌指数、^VIX

**是什么**：由标普 500 期权价格反推的**未来 30 天**隐含波动率，以年化百分点报价；与[[investment-knowledge-base#已实现波动率|已实现波动率]]的回溯性质不同。

**在本板块**：实测 28.18、5 日变化 +10.98 点，作为「市场压力」背景量；指数符号 volume = 0，且可能出现未完成 bar，程序按最后已完成 NVDA 交易日截断。

**容易错**：VIX 不是「下跌幅度预测」，也不是方向指标；它衡量的是期权市场为波动支付的价格。

### 隐含波动率

**别名**：IV、Implied Volatility、ATM IV、平值隐含波动率、期权隐含波动率

**是什么**：把期权市价代入定价模型反推出的波动率参数，代表市场对未来波动的定价。

**在本板块**：`premarket.json` 规定无可靠期权链数据时 `atm_iv` 必须为 `null`，**绝不填第三方 C 级数值**；这是来源分级纪律的具体体现。

**容易错**：IV 定价的是**幅度不是方向**（Cboe）；用 IV 高低判断涨跌方向是概念错误。

### IV crush

**别名**：隐含波动率崩塌、波动率挤压、vol crush

**是什么**：计划内事件（财报、FOMC）落地后，事件不确定性消失导致期权隐含波动率快速回落。

**在本板块**：[[lessons]] L-003 的机制依据——即使方向猜对，买入跨式也可能因 vega 损失亏损，因此事件日绝不据此选边。

**容易错**：IV crush 影响期权持仓，不直接影响股票方向；把两者混为一谈会误判事件日走势。

### 跨式组合

**别名**：Straddle、跨式期权、ATM straddle、long straddle

**是什么**：同时买入同一行权价、同一到期日的看涨与看跌期权，押注**波动幅度**而非方向。

**在本板块**：Cboe 用近月—远月 IV 差拆出事件跳跃标准差，配合 2/3 经验法则估计隐含波幅；实务综述指出财报前 ATM straddle 常高估实际波幅。

**容易错**：跨式需要实际波幅超过隐含波幅才盈利；「方向猜对」远远不够。

### 隐含波幅

**别名**：Implied Move、Expected Move、事件隐含波动、财报隐含波幅

**是什么**：由期权价格推导出的、市场为某一事件定价的预期价格变动幅度。

**在本板块**：距 11-17 财报 T-11d 时用作「幅度背景」；文档明确写「期权隐含的是幅度不是方向」。

**容易错**：隐含波幅是市场共识的**标准差尺度**，不是保证的价格区间；不同券商的算法与分成口径不同。

### 缺口回补率

**别名**：Gap Fill Rate、回补率、补缺口、fill rate

**是什么**：开盘后出现缺口后，当日价格重新触及前一日收盘价的频率。

**在本板块**：5 年 1044 个交易日实测：全部 30.2%、小缺口（|gap|<1.5%）36.5%、大幅高开 ≥1.5% 仅 14.9%、大幅低开 ≤−1.5% 16.5%。结论是**不存在普适的必补缺口**。

**容易错**：这是本标的自身的条件频率，不是通用技术口诀；「大幅高开且量比>2」样本仅 8 例，不能据此下结论。

### PEAD

**别名**：Post-Earnings-Announcement Drift、盈余公告后漂移、财报漂移、PEAD 四条件

**是什么**：Bernard & Thomas (1989/1990) 发现盈余公告后的价格漂移可持续约 60 个交易日；被发现后已明显衰减。

**在本板块**：[[earnings-drift-strategy]] 把它工程化为四条件——大波动（|事件收益|>3%）、巨量（量比 >2x）、趋势改变、+5 日站稳。11-05 判定 `WAIT (3/4)`，按纪律不构成建仓信号。

**容易错**：11-05 **并非财报事件**，套用 PEAD 只是工程演示；且本仓库 8 次财报实测中 naive 信号一次未触发、多数出现反转，是重要负面实证。

### 倾斜

**别名**：Tilt、log-odds 倾斜、预注册倾斜、tilt 权重、overrides

**是什么**：在基准率之上按固定方向调整概率的机制，本站用 log-odds 加法并设权重上限（`max_tilt_logodds`）。

**在本板块**：6 类倾斜（板块 beta 溢出、计划内宏观事件、跌破 200 日线、RSI 超卖、正隔夜缺口、高 RV）全部**预先注册**、不针对近期结果拟合；[[lessons]] 的 ACTIVE 规则若取代某条预注册倾斜，必须写 `overrides=<倾斜名>` **覆盖而非叠加**。

**容易错**：建库期曾因 ACTIVE 规则与预注册倾斜重复计权，使首期预测过度偏多；每次规则变更都要检查是覆盖还是叠加。

### 预注册

**别名**：Pre-registration、预先注册、冻结规则、preregistered

**是什么**：在看到结果之前把方法、参数、阈值与评价方式固定下来，防止事后调参与叙事漂移。

**在本板块**：`config.json` 固定阈值、成本、变体与倾斜权重；预测冻结后只在 `outcome/scores/attribution` 追加结果，原 `forecast` 块永不回改。

**容易错**：「先看结果再决定用哪个指标」等于取消预注册；即使结论看起来合理，也不再具备可证伪性。

---

## F. 回测与研究方法

### 回测

**别名**：Backtest、历史回测、策略回测、backtesting

**是什么**：把交易规则套用到历史数据上，计算若当时执行会得到的收益与风险指标。

**在本板块**：`backtest.py` 用 8 个预注册变体、14bp 往返成本、滚动 walk-forward；结论明确写为「**回测是证据，不是开仓许可**」。

**容易错**：回测无法复现当时的流动性、撮合与情绪；任何未扣除成本、未隔离样本外、未声明试验次数的结果都不值得相信。

### Walk-forward

**别名**：Walk-Forward Analysis、滚动前向检验、滚动原点、rolling origin、逐折

**是什么**：按时间顺序把数据切成连续的训练/测试段，每次只用过去拟合、在紧随其后的未来检验，最后拼接样本外结果。

**在本板块**：3 折，训练 504 根 / 测试 126 根 / purge+embargo 间隔 5 根；逐折 Sharpe 0.35~2.69 的摆动本身就是不稳定的证据。

**容易错**：随机 K 折会打乱时间、造成未来信息泄漏；时间序列必须用滚动或[[investment-knowledge-base#CPCV|CPCV]]类方法。

### Purge 与 Embargo

**别名**：Purge、Embargo、清除期、禁运期、purged K-fold、数据泄漏隔离

**是什么**：Purge 在训练段末尾删掉标签会跨越到测试段的样本；Embargo 在测试段之后再留一段间隔，防止重叠标签或序列相关造成的泄漏。

**在本板块**：本站标签是 1 日收盘对收盘收益、测试块互斥，embargo 实际不绑定，但代码仍显式保留，以便将来改用重叠标签或 CPCV。

**容易错**：只要标签用了未来 N 天的信息，purge 至少要有 N 天；否则「样本外」只是名义上的。

### CPCV

**别名**：Combinatorial Purged Cross-Validation、组合清除交叉验证

**是什么**：López de Prado《Advances in Financial Machine Learning》ch.12 提出的方法，把数据分成多组并组合出多条回测路径，配合 purge 估计策略表现分布而非单一路径。

**在本板块**：[[nvda-quant-data-sources]] 把它列为统计纪律进阶方向；当前实现只是 walk-forward + purge/embargo，尚未用 CPCV。

**容易错**：单一回测路径的结果对起止点极敏感；CPCV 的价值在于给出分布，不是提高收益。

### 交易成本

**别名**：Transaction Cost、往返成本、手续费、滑点成本、14bp

**是什么**：佣金、买卖价差、滑点与市场冲击的总和，通常以基点计。

**在本板块**：`config.json` 设 14bp 往返成本，所有回测收益已扣除；这也是「高收益来自承担巨大回撤」之外必须交代的现实约束。

**容易错**：高频或小规模策略对成本极敏感；成本假设必须写入口径，不能事后按结果挑一个舒服的数。

### 基点

**别名**：Basis Point、bp、bps、百分点

**是什么**：1 bp = 0.01 个百分点 = 0.0001。用于避免「百分比」与「百分点」混淆。

**在本板块**：毛利率指引 74.0% ±50bp 即 ±0.5 个百分点；往返成本 14bp 即 0.14%。

**容易错**：50bp 不是 50%；利率与毛利率变动几乎都用 bp 表述。

### 数据窥探偏差

**别名**：Data Snooping Bias、参数搜索、网格搜索、反复试错、selection bias

**是什么**：反复查看同一数据集、不断调整指标/窗口/阈值，直到出现好看结果，使显著性统计失效。

**在本板块**：[[nvda-backtest-discipline]] 明确声明「此前任何指标/窗口/阈值搜索**未计入**试验次数」，因此 [[investment-knowledge-base#DSR|DSR]] 0.566 仍偏乐观。

**容易错**：不是「试了很多次」才叫窥探；看过数据后再定假设同样算。

### 买入持有基准

**别名**：Buy and Hold、买入并持有、基准对照、benchmark

**是什么**：最简单的参照策略——期初买入、期末卖出，用来判断复杂策略是否真的增加了价值。

**在本板块**：全样本无成本买入持有年化 Sharpe 0.95、最大回撤 −66.4%；与拼接 OOS（Sharpe 1.19、回撤 −20.2%）**区间不同，只用于说明高收益伴随巨大回撤，不可直接比较收益率**。

**容易错**：比较基准必须与策略在同一时间区间、同一成本口径下计算。

### 可证伪条件

**别名**：Falsifiability、证伪条件、什么会证明我错、可验证指标

**是什么**：事先写明「出现什么可观测事实就说明本判断错误」的条件，使观点具有被检验的可能。

**在本板块**：[[00-Session-Lab]] 四条铁律之一；每个事件都必须配「影响路径 + 可验证指标」，没有证伪条件的观点不计入记分板。

**容易错**：事后解释无法证伪；「市场波动大」这类不可观测的归因不算复盘。

### 来源分级

**别名**：A/B/C 级、source level、来源级别、一手来源

**是什么**：本站的信息可信度分层：`A` 官方一手（SEC、NVIDIA IR、Fed、NYSE、BIS），`B` 权威媒体/卖方转述（需交叉两家），`C` 第三方数据站/教程/自媒体（只用于提出假设）。

**在本板块**：`premarket.json` 每条数据带 `source_level`；无法确认的 ATM IV 宁可留 `null`，绝不填 C 级数值。

**容易错**：C 级不单独作依据；同一数字在不同级别来源冲突时并列展示，不静默取舍。

### 后见之明偏差

**别名**：Hindsight Bias、事后之明、结果偏差、我早就知道、outcome bias

**是什么**：结果揭晓后，人会把事前的不确定感压缩掉，误以为结果当时就很明显；常与「只看见已实现分支」的结果偏差同时出现。

**在本板块**：防法是**信息截断重建**——任何事件分析都必须先写一段「严格只用当时公开信息能得出什么」，再写结果；`sessions/` 的预测冻结 + 只追加结果机制也是同一纪律。11-22 复职案例见 [[2026-11-24-huang-return-predictability]] §3–4。

**容易错**：把事后串起来的因果链当成事前可预测；把「方向对了」等同于「时点和幅度都对了」。三者必须分开评分。

### 事件可预判性分级

**别名**：Predictability Grade、P0/P1/P2/P3、可预判性、事件分级

**是什么**：对事件按「决定性信息何时可得」分级，而不是事后讨论它是否"明显"：`P0` 决定性信息非公开、结果离散跳转；`P1` 方向公开但时点私有；`P2` 官方日期已知、只有幅度与解读未知；`P3` 日期与机制都机械确定。

**在本板块**：写进每条事件的标准字段。P0 的正确输出是**情景清单 + 明确拒绝押注时点与幅度**；P2 才提前写三分支并事后打分。案例见 [[2026-11-24-huang-return-predictability]] §2。

**容易错**：把 P1 的方向判断升级成 P2 的时点判断；把"事后能解释"误当成"事前能预判"。

### 情景树

**别名**：Scenario Tree、情景分支、情景分析、branching scenario

**是什么**：为同一事件事先列出互斥且穷尽的几个结果分支，每个分支配触发条件、影响路径与可验证指标，而不是给出单点预测。

**在本板块**：计划内事件（财报、听证会、FOMC）必须事前写「超预期 / 符合 / 低于预期」三分支；分支在事件前冻结，事件后只对实际发生的分支打分。

**容易错**：分支不互斥（同时写下"监管收紧"和"股价下跌"）；或事件后悄悄删掉没发生的分支，使记录不可证伪。

---

## G. 事件、政策与市场微观结构

### 出口管制

**别名**：Export Controls、BIS、AI Diffusion Rule、芯片管制、H20、B30、实体清单

**是什么**：政府限制特定技术/产品出口到特定国家或客户的法规与许可制度，美国主要由商务部 BIS 执行。

**在本板块**：作为「政策状态机」的核心变量，跟踪从议员表态 → 法案文本 → 规则生效 → 执行口径的推进；可验证指标是中国区营收假设、许可发放与合规披露。

**容易错**：表态不等于立法，立法不等于执行；2026-11-06 时点尚无联邦立法，总统保留否决权。

### 中期选举

**别名**：Midterm Election、美国中期选举、国会选举

**是什么**：总统任期中间举行的国会改选，决定参众两院控制权，但不改选总统。

**在本板块**：2026-11-03 已投票、民主党取得参众两院多数（AP 计票参 54:44、众 240:147）；未来硬节点应改为 **2027-01-03 新国会就职**，而不是继续把「大选」列为未来事件。

**容易错**：把选举结果直接写成股价因果，会漏掉传导层（审批/电力 → GPU 交付时点）与放大层（去杠杆、负 Gamma、跌破 200 日线）。

### 政策状态机

**别名**：Policy State Machine、状态机、事件状态、status

**是什么**：把新闻推进过程建模为离散状态（表态 → 文本 → 表决 → 生效 → 执行 → 已落地/否决），每个状态配可验证指标。

**在本板块**：`data/events.json` 每条事件带 `date / certainty / status / level / impact_path / verify / url`；没有「影响路径 + 可验证指标」的条目不许入库。

**容易错**：状态跃迁必须有公开证据；「市场传言」不能推进到「已落地」。

### CSP

**别名**：Cloud Service Provider、云服务商、超大规模厂商、hyperscaler、四大 CSP

**是什么**：提供大规模云计算与数据中心服务的公司，本站指微软、亚马逊、谷歌、Meta 四家。

**在本板块**：四家季度[[investment-knowledge-base#资本开支|capex]]是 NVDA 需求侧最重要的一手证据；2026 Q3 同比 +84%~90%，且均指引 2027 继续增长。

**容易错**：CSP 的采购计划分散在财报、电话会与供应链传闻中，口径不同；必须区分「已下单」「已交付」「规划中」。

### CUDA

**别名**：Compute Unified Device Architecture、英伟达软件生态

**是什么**：NVIDIA 的并行计算平台与编程模型，让开发者用 GPU 做通用计算；它构成的软件生态与迁移成本是常被引用护城河。

**在本板块**：多方（Aptus Capital 等）把它列为 NVDA 护城河论据；本板块只作背景，不把定性叙事转成方向信号。

**容易错**：护城河是长期竞争力判断，无法解释单日股价；把它当短线利多属于层级错配。

### GPU 架构代号

**别名**：Blackwell、Hopper、Vera Rubin、Rubin、NVL576、GPU 架构

**是什么**：NVIDIA 各代 GPU 平台的产品代号，决定算力、功耗、互连与出货节奏。

**在本板块**：Vera Rubin 量产节奏与 2027 部署计划是 GTC 2027、财报电话会的可验证指标；大和证券 10-26 确认「全面量产」属 B 级转述。

**容易错**：「发布」「量产」「大规模出货」「确认收入」是四个不同阶段，混用会高估近期业绩贡献。

### 数据中心

**别名**：Data Center、AI 数据中心、算力基建、电力与并网、ERCOT

**是什么**：集中部署服务器、网络、供电与冷却的基础设施，是 GPU 的最终落地场所。

**在本板块**：审批、电力与并网容量构成「传导层」——即使芯片需求不变，交付时点也可能因基建受限而推迟；得州相关政策、ERCOT 并网许可数量被列为可验证指标。

**容易错**：AI 需求 ≠ 可交付需求；电力与冷却常是真正的瓶颈。

### 财报

**别名**：Earnings、季度财报、Q3 FY2027 财报、财报日、盘后财报

**是什么**：上市公司按季公布经审计/审阅财务结果的事件，通常附管理层电话会与下一季[[investment-knowledge-base#业绩指引|指引]]。

**在本板块**：2026-11-17 盘后为硬节点（官方确认 14:00 PT 电话会），核验营收 vs 1,080 亿 ±2%、GAAP 毛利率 vs 74.0% ±50bp、Q4 指引、供应承诺与 FY2028 目标是否重申。

**容易错**：财报「超预期」要区分超公司指引、超卖方共识、超市场隐含预期，三者不是一回事。

### CFO Commentary

**别名**：CFO 评论、财务长书面评论、CFO Commentary

**是什么**：NVIDIA 在财报电话会前发布的书面财务说明，包含分业务收入、毛利率与库存等细节。

**在本板块**：11-17 约 13:20 PT 书面发布，属于 A 级一手来源，可与 10-Q 交叉核验。

### GTC

**别名**：GPU Technology Conference、GTC 大会、GTC Washington、黄仁勋主题演讲

**是什么**：NVIDIA 主办的技术大会，通常发布产品路线图、架构与生态进展。

**在本板块**：2026-11-30~12-03 华盛顿场偏政策主题（12-01 黄仁勋演讲），2027-03-15~18 圣何塞场偏产品路线图；均配「影响路径 + 可验证指标」。

**容易错**：主题演讲中的愿景不等于已确认订单或财季收入。

### 计划内事件

**别名**：Scheduled Event、已知事件、日历事件、事件倒计时

**是什么**：发布时间事先确定的事件（非农、CPI、FOMC、财报、会议），与市场无法预知的突发消息相对。

**在本板块**：[[lessons]] L-003 规定这类事件**只用于加宽预测分布，不允许借事件选方向**；每日简报写「超预期 / 符合 / 低于预期」三条情景分支。

**容易错**：知道事件要发生 ≠ 知道结果；把共识值当结论是最常见的偷换。

### 费城半导体指数

**别名**：SOX、^SOX、费半、PHLX Semiconductor Index

**是什么**：费城交易所编制的半导体行业股票指数，是本板块使用的**板块基准**。

**在本板块**：用于计算 [[investment-knowledge-base#Beta|Beta]]、板块归因与相对超额；2026-11-05 单日 −12.25%，远超 NVDA 的 −9.26%。

**容易错**：指数类符号的 volume 为 0，不能用于量能信号；用标普 500 代替费半做归因会得出不同结论。

### 负 Gamma

**别名**：Gamma、负 Gamma、Dealer Gamma、Gamma 挤压、对冲盘、delta hedging

**是什么**：期权做市商为保持 delta 中性而进行的机械对冲；当处于负 Gamma 时，价格下跌需追加卖出、上涨需追加买入，从而**放大**日内波动。

**在本板块**：11-05 归因的「放大层」之一，与[[investment-knowledge-base#杠杆与去杠杆|去杠杆]]共同解释为何跌幅超出基本面变化。

**容易错**：这是机械性流动，不代表方向性观点；把对冲盘行为当作「机构看空」是常见误读。

### 派发

**别名**：Distribution、放量下跌、出货

**是什么**：大涨或高位后伴随大成交量下跌，通常被解读为持仓者向市场转移筹码。

**在本板块**：[[2026-11-06]] 的待验证清单写明「下跌放量 = 派发，反弹缩量 = 空头回补而非新增买盘」，属于收盘后逐项核对的观察项，不是已确认结论。

**容易错**：放量下跌也可能来自被动指数调仓、期权对冲或强制平仓；量价形态不能单独证明谁在卖。

### 空头回补

**别名**：Short Covering、轧空、short squeeze、回补

**是什么**：先前卖空者买回平仓形成的需求，常造成快速但缺乏新增基本面买盘的反弹。

**在本板块**：与[[investment-knowledge-base#派发|派发]]成对使用于「量价解读」；判据是反弹是否**缩量**、是否伴随板块同步走强。

**容易错**：反弹幅度大不等于趋势反转；未结合成交量与板块残差时，容易把回补误读成新增资金进场。

### 拥挤交易

**别名**：Crowded Trade、拥挤仓位、一致预期、仓位拥挤

**是什么**：大量投资者持有相似头寸，一旦触发共同风控或保证金约束，会出现同向、被迫的集中平仓。

**在本板块**：11-05 的「放大层」解释之一；Founder ETFs 把当日暴跌主因归为对冲基金去杠杆（B 级转述），属需要核验的假设而非事实。

**容易错**：拥挤度难以直接观测，常用替代指标（持仓集中度、融资余额、期权偏斜）各有偏差。

### 治理风险溢价

**别名**：Governance Risk Premium、管理层风险折价、key-man risk、创始人风险

**是什么**：市场因关键管理人员缺位、董事会不稳定或合规不确定，对同一现金流给出的更低估值；它不是盈利预测变化，而是折价率变化。

**在本板块**：11-12 至 11-20 的跌幅中，治理不确定性是主因之一；11-23 黄仁勋复职后的 +31.48% 主要是这一折价被移除，属于**重定价而非基本面改善**。判据是毛利率指引、供应承诺与需求侧一手证据是否同步变化。

**容易错**：把折价移除当成成长重新加速；折价可以因一次公告消失，也可以因一次调查回来。

### 地缘政治风险

**别名**：Geopolitical Risk、地缘风险、战争风险、战争风险溢价

**是什么**：战争、军事冲突、制裁、航运中断或外交危机带来的不确定性。它通过能源价格、供应链、通胀预期与风险偏好传导到资产价格。

**在本板块**：11-09 美伊缓和导致油价大跌，是当日大盘反弹的重要背景；周报把霍尔木兹通行量、布伦特价格与 OPEC+ 决定列为可验证指标。

**容易错**：冲突升级不等于油价必然上涨；如果运输流量未受阻，风险溢价可能反而回落。

### OPEC+

**别名**：OPEC、欧佩克、欧佩克+、石油输出国组织

**是什么**：主要产油国组成的产量协调机制，通过会议决定原油产量目标，对油价与通胀预期有系统性影响。

**在本板块**：11-29 部长级会议决定 2027 产量政策，是“油价 → 通胀 → 加息定价 → 成长股估值”链条中的 P2 事件。

**容易错**：会议日期公开不等于产量结果公开；不要把共识产量当成正式决定。

### 关税

**别名**：Tariff、进口关税、关税政策

**是什么**：政府对进口商品征收的税，通常提高进口成本、影响供应链选址与通胀。

**在本板块**：关税与出口管制是两条不同政策链：前者主要影响成本与贸易流向，后者影响技术可得性与许可；两者不可混写。

**容易错**：宣布加征关税 ≠ 立即生效；税目、豁免与生效日期决定实际影响。

### 国会听证会

**别名**：Congressional Hearing、听证会、参议院听证会、众议院听证会

**是什么**：立法机构就特定议题公开听取证词的程序，有日期、主题与证人名单时属于[[investment-knowledge-base#计划内事件|计划内事件]]。

**在本板块**：12-03 参议院银行、住房和城市事务委员会听证会主题为“监督美国出口管制”，目前官网证人仅黄仁勋，可事前写三分支。

**容易错**：听证会不是司法判决；证词、表态与政策文本处于不同层级。

### 行政命令

**别名**：Executive Order、总统行政令、行政令

**是什么**：总统签发的行政指令，可在不经过国会立法的情况下改变政府部门的执行方式，但受法律与司法审查约束。

**在本板块**：特朗普关于 AI 与数据中心的表态属于政策状态机的“表态”层；只有形成行政命令或规则文本，才进入可执行的政策层。

**容易错**：口头支持不等于行政命令；把表态写成已落地政策会高估影响。

### 制裁

**别名**：Sanctions、制裁措施、出口制裁

**是什么**：政府针对国家、实体或个人采取的限制措施，可包括资产冻结、交易限制与技术出口限制。

**在本板块**：制裁通过供应链、能源与许可风险影响整体风险偏好；与 SEC/DOJ 的执法调查是不同性质的事件。

**容易错**：被调查或被列名 ≠ 已违法；制裁范围与豁免条款决定实际经济影响。

---

## H. 数据与工程口径

### OHLCV

**别名**：Open High Low Close Volume、开高低收量、日线、K 线、bar

**是什么**：一根行情K线的五个基本字段——开盘价、最高价、最低价、收盘价、成交量。

**在本板块**：`data_ingest.py` 用 `urllib` 直连 Yahoo chart API 拉 6 个标的（NVDA / ^SOX / ^VIX / QQQ / AMD / ^GSPC）各 1254 根 5 年日线，落地为 `data/*.csv`。

**容易错**：Yahoo 提供的是延时合并行情，且指数符号 volume = 0；未完成 bar 必须剔除。

### 延时行情

**别名**：Delayed Quote、合并行情、非实时报价、composite quote

**是什么**：相对交易所实时成交有延迟、并可能来自多个撮合场所汇总的报价。

**在本板块**：所有信号与回测都基于延时日线，文档统一标注「非可执行报价」；盘前价只是开盘缺口的[[investment-knowledge-base#盘前盘后交易|带噪代理]]。

**容易错**：不同数据商的成交量与收盘价可能不同（11-05 有 303,158,900 vs 306,127,783 股的口径差异），必须写入 `manifest.json`。

### point-in-time

**别名**：Point-in-time、时点截断、严格截断、as-of、数据截点

**是什么**：只用某一时点上**真实可得**的数据重建当时的判断，防止[[investment-knowledge-base#前视偏差|前视偏差]]。

**在本板块**：`demo_backfill.py` 严格截断到 2026-11-04 收盘，重建「若当时做预测会说什么」，再对照 11-05 实际结果；该演练**不计入实盘记分板**。

**容易错**：财务数据的后续修订、指数成分变更、VIX 未完成 bar 都是常见泄漏源。

### 口径元数据

**别名**：Data Provenance、口径、basis、as_of、source_level、元数据

**是什么**：与数值一同保存的描述信息——财年、EPS 类型、价格时点、成交量分母、来源级别、采集时间。

**在本板块**：项目铁律「口径元数据必须与数值一起存」；`config.json` 存 EPS 口径，`manifest.json` 存取数溯源，`premarket.json` 每条带 `source` / `source_level` / `basis` / `as_of`。

**容易错**：只有数字没有口径的记录无法复核，也无法与另一个来源并列比较。

### 数据溯源

**别名**：Manifest、manifest.json、取数溯源、数据来源清单

**是什么**：记录每批数据何时、从哪个接口、以何种模式（live / offline）取得，以及已知跨源差异的清单。

**在本板块**：每日简报 §8 会显示取数模式与起止日期；断网时用 `--offline` 读缓存并在简报注明数据截点。

**容易错**：缓存数据若未标注截点，会被误当作当日行情。

### 预测冻结

**别名**：Frozen Forecast、冻结、sha256、不可回改、pending

**是什么**：预测生成后带 UTC 时间戳与内容哈希写入存档，此后只允许在独立字段追加结果。

**在本板块**：`state/predictions/<日期>.json` 冻结后，`review.py` 只写 `outcome / scores / attribution`；`predict.py` 遇到 `ALREADY FROZEN` 会拒绝覆盖。作废版本保留在 `state/superseded/`。

**容易错**：事后修改概率会让评分完全失去意义；建库期修正也必须归档旧版并写明原因。

### 休市日

**别名**：Market Holiday、休市、非交易日、is_trading_day

**是什么**：交易所不开市的日子；周末与法定节假日都不产生常规交易 bar。

**在本板块**：`common.py` 内置 NYSE 2026–2027 休市表，自动化先判断 `is_trading_day()`；非交易日只在 `daily/` 追加一行说明并跳过，不生成预测、不补造数据。

**容易错**：休市日仍可能有新闻，但没有收盘价可评分；跨境时区还涉及 EST/EDT 切换。

### NYSE 交易日历

**别名**：NYSE Holidays、交易时段、半日市、提前收盘

**是什么**：纽约证券交易所的官方开市日、常规时段（09:30–16:00 ET）与提前收盘日（13:00 ET）。

**在本板块**：换算北京时间——冬令时 EST 开盘 22:30 / 次日 05:00 收盘，夏令时 EDT 开盘 21:30 / 次日 04:00 收盘；2026-11-01 已切至 EST。

**容易错**：每年 3 月与 11 月的夏令时切换会改变北京时间一小时，是本板块时间窗最常见的错误来源。

### EST 与 EDT

**别名**：EST、EDT、美东时间、夏令时、冬令时、UTC-5、UTC-4、DST、Eastern Time

**是什么**：美国东部时间的两种偏移——冬令时 EST = UTC−5，夏令时 EDT = UTC−4；切换通常发生在 3 月与 11 月。

**在本板块**：美股 09:30–16:00 ET 换算北京时间时，EST 为 22:30 → 次日 05:00，EDT 为 21:30 → 次日 04:00。2026-11-01 已切回 EST；自动化固定在北京时间 20:30 运行，正好落在开盘前 1~2 小时。

**容易错**：每年两次切换会让北京时间戳整体偏移一小时；把 EST 写成「美东时区」而不注明偏移，是跨时区复盘最常见的错误。

---

## I. 组合与风控

### 资产配置

**别名**：Asset Allocation、大类资产配置

**是什么**：在股票、债券、现金、商品等大类资产之间分配资金；研究普遍认为它解释了长期收益波动的大部分。

**在本板块**：[[asset-allocation]] 是通识路线第 2 步，本 NVDA 板块**不处理**组合层决策。

### 分散化

**别名**：Diversification、分散投资、低相关组合

**是什么**：持有[[investment-knowledge-base#相关系数|相关]]性较低的多种资产，以降低组合波动；只能消除[[investment-knowledge-base#特质风险|特质风险]]，不能消除[[investment-knowledge-base#系统性风险|系统性风险]]。

**在本板块**：[[risk-and-return]] 引用 Markowitz (1952) 说明「低相关资产组合可在不牺牲收益的前提下降低风险」，并作为配置黄金的理论基础。

**容易错**：持有多只同板块股票（如 NVDA + AMD）几乎不构成分散。

### 现代投资组合理论

**别名**：MPT、Modern Portfolio Theory、Markowitz、均值方差分析、有效前沿

**是什么**：Markowitz (1952) 的框架：在给定风险下最大化预期收益，或在给定收益下最小化方差，解出「有效前沿」。

**在本板块**：属于[[portfolio-strategy]] 的理论背景，本量化板块的信号层不依赖它。

**容易错**：依赖预期收益、方差与相关系数的估计，输入误差会被优化过程放大。

### 定投

**别名**：Dollar-Cost Averaging、DCA、定期定额、平均成本法

**是什么**：按固定时间间隔投入固定金额，价格低时自动买到更多份额，减少择时压力。

**在本板块**：[[dollar-cost-averaging]] 属通识策略笔记；与本站的概率预测练习是**两套独立体系**，不要互相替代。

**容易错**：定投不保证盈利，只是把入场时点分散；长期下跌趋势中同样亏损。

### 仓位管理

**别名**：Position Sizing、头寸规模、仓位控制

**是什么**：决定每笔交易投入多少资金，使单次亏损在可承受范围内。

**在本板块**：[[risk-management]] 讨论工具层；本预测板块**不设仓位、不计盈亏**，因为它是校准练习而非交易系统。

**容易错**：胜率高不等于可以重仓；尾部风险由最坏情形决定，不由平均胜率决定。

### 复利

**别名**：Compounding、利滚利、收益再投资

**是什么**：收益再投资后，后续收益基于更大的本金产生，长期呈指数增长；同理，亏损也按复利放大。

**在本板块**：[[what-is-investing]] 的基础概念；[[investment-knowledge-base#最大回撤|回撤]]的不对称性（跌 50% 需涨 100% 才回本）正是复利的反面。

**容易错**：复利需要时间与稳定再投资，中途大额回撤会显著改变长期结果。

### 摊薄成本

**别名**：Averaging Down、Average Down、向下摊平、摊低均价、补仓摊薄

**是什么**：在价格低于原买入价时继续买入，使持仓的加权平均成本下降。`P̄ = (n0·P0 + m·Pa)/(n0+m)`。

**怎么算**：`P̄` 是 `P0` 与 `Pa` 按股数加权的平均；加倍买入（`m=n0`）时恰为两者的算术中点。

**在本板块**：[[position-decision-framework]] §2.2 证明它只是「按当前价再做一笔新买入」的会计表述；决策恒等式 `Δ = m(PT−Pa)` 中 `P0` 被完全消去。

**容易错**：均价下降不等于风险下降——股数与最大损失同时增加；把「摊回来」当买入理由是沉没成本谬误。

### 沉没成本谬误

**别名**：Sunk Cost Fallacy、沉没成本、沉没成本效应

**是什么**：把已经发生、且无论后续如何选择都无法收回的支出，错误地纳入当前决策。

**在本板块**：已投入本金 `B0 = n0·P0` 在 §2.1 被明确标为沉没成本；§4 L2 的空仓检验就是为消除它而设。

**容易错**：「已经亏了这么多，不能白亏」是典型的沉没成本推理；正确判据是从今天起的期望收益，不是从买入价起的回本幅度。

### 处置效应

**别名**：Disposition Effect

**是什么**：投资者倾向过早卖出盈利持仓、过久持有亏损持仓。源于前景理论的参照点依赖、心理账户与后悔规避（Shefrin & Statman 1985；Odean 1998）。

**在本板块**：§4 L2 与 §7 的偏差检查清单；与沉没成本谬误不同，处置效应不需要新增资金，只影响「是否关闭仓位」。

**容易错**：把「不愿把浮亏变成实亏」当成耐心；Odean 的样本中，被留下的输家后续表现反而更差（历史统计，非对当前持仓的预测）。

### 锚定

**别名**：Anchoring Bias、锚定效应、锚定偏差

**是什么**：判断过度依赖某个先出现的数字，即使该数字与当前价值无关。

**在本板块**：买入价 `P0` 常被误当作「合理价值」；§2.3 的恒等式说明它不参与未来盈亏。也见媒体互斥前瞻市盈率造成的价格锚定。

**容易错**：用「跌了 35% 所以便宜」代替估值口径核验；应先确认财年、EPS 类型与价格时点。

### 承诺升级

**别名**：Escalation of Commitment、加码承诺

**是什么**：在结果不利时反而追加资源，以证明先前决定正确，而非重新评估。

**在本板块**：§7 检查项第 6 条——亏损后是否悄悄调高了单笔风险上限或集中度上限。

**容易错**：把「分批」写成随跌加码且没有总量上限，实质上就是承诺升级；触发价与总股数必须事前冻结。

### 空仓检验

**别名**：Fresh-trade Test、Empty-portfolio Test、空仓测试、重置检验

**是什么**：把「要不要继续持有/加仓」改写成「若今天空仓、只有现金，我会在当前价买入多少股」，从而剥离历史成本的影响。

**在本板块**：§4 L2 是七层过滤器中的关键一层；它与 §2.3 的决策恒等式互为表里。

**容易错**：两个问法给出不同答案时，说明存在锚定或沉没成本推理，此时应退回重做而不是找理由调和。

### 凯利公式

**别名**：Kelly Criterion、Kelly Formula、凯利准则、分数凯利

**是什么**：在可重复、概率已知的正期望赌局中，最大化长期对数财富增长率的投注比例。源于 Kelly (1956)。

**怎么算**：离散 `f* = (p·b − q)/b`；连续 `f* = (μ − r)/σ²`；实务常用分数凯利 `f = k·f*`，`k ∈ [0.25, 0.5]`。

**在本板块**：[[position-decision-framework]] §4 L3 只把它当作「是否明显超额」的上界检查，不用于确定股数。

**容易错**：单一个股的 `p`、`μ`、`σ` 估计误差极大；超过 `2f*` 长期增长率转负；**公式未计交易成本**，把含成本保本胜率代入会得到虚假正仓位。

### 集中度风险

**别名**：Concentration Risk、集中风险、单一标的集中度

**是什么**：单一持仓（或高相关的一组持仓）在组合中占比过高，使特质风险主导组合波动。

**怎么算**：`w = (n0·P + m·Pa)/W ≤ w_max`，反解 `m ≤ (w_max·W − n0·P)/Pa`。

**在本板块**：§4 L4 把它列为**硬约束**，优先级高于任何期望值判断；§6 算例显示 `W` 与 `w_max` 往往比价格更早决定答案。

**容易错**：只数持股数量而不看相关系数；通过指数基金、行业 ETF 或其他账户间接重复持有同一标的。

### 风险预算

**别名**：Risk Budgeting、单笔风险预算、风险预算约束

**是什么**：事前限定单笔决策最多可损失的金额或占组合比例，再由它反推允许的股数。

**怎么算**：`m·(Pa − P_stop) ≤ α·W` ⇒ `m ≤ α·W/(Pa − P_stop)`。

**在本板块**：§4 L4 与集中度约束、现金约束取最小值 `m* = min(…)`；`α` 与 `P_stop` 必须事前设定。

**容易错**：假设止损单必然成交——跳空与盘后流动性会使实际成交价远离 `P_stop`。

### 保本胜率

**别名**：Breakeven Win Rate、盈亏平衡胜率、临界胜率

**是什么**：在给定的上行幅度 `U`、下行幅度 `D` 与成本下，使期望边际价值恰好为零的上行概率。

**怎么算**：零成本 `p* = D/(U+D)`；含双边成本 `p* = (D + 2c·Pa)/(U+D)`。

**在本板块**：§4 L3 用它把「我觉得会涨」转成可比较的门槛；§6 算例中成本把门槛从 44.44% 抬到 44.69%。

**容易错**：`U`、`D` 必须来自显式概率分布而非单点预测；样本 <30 的命中率不得用于校准。

### 分批建仓

**别名**：Scaling In、梯形建仓、分批入场、分批加仓

**是什么**：把计划买入量拆成多笔，按时间或价格条件逐笔执行。

**怎么算**：新增部分均价 `= Σ(mj·Pj)/Σmj`；实际成交股数 `= Σ mj·1{Pj 被触发}`。

**在本板块**：§2.6 区分时间触发与价格触发；§4 L5 引用 Vanguard (2012) 说明分批降低最大回撤而非提高期望收益。

**容易错**：把分批当增强收益；忽略未触发笔数导致实际成交远少于计划；事后上调总量上限。

### 波动率拖累

**别名**：Volatility Drag、Variance Drain、方差损耗

**是什么**：收益波动使几何（复合）增长率低于算术平均增长率的现象，也称 variance drain（Messmore 1995）。

**怎么算**：对数正态近似下 `g ≈ μ − σ²/2`；组合层面 `g_p ≈ μ_p − σ_p²/2`，其中 `σ_p² = wᵀΣw`。

**在本板块**：§5 公式 #12/#13；说明深跌与大波动对长期复利的非线性伤害，也是 §2.4 回撤不对称的根源。

**容易错**：忽略高阶矩与非对数正态；把 `μ` 直接当作长期可实现的复合收益。

---

## J. 基础市场名词

> 这一组是 [[glossary|旧术语表]] 与 [[what-is-investing|入门笔记]] 里出现、但仍值得单独解释的基础词。解释刻意简短，重点放在「在本板块读到它时该怎么理解」。

### 股票与股权

**别名**：Stock、Equity、普通股、股份、股票、股东

**是什么**：代表公司所有权份额的证券，持有人享有剩余收益与表决权，清偿顺序排在债权人之后。

**在本板块**：NVDA 是普通股；所有价格、EPS、P/E 都以普通股为对象。

**容易错**：股票不是「公司的一部分资产」，而是对剩余权益的索取权；公司破产时股东排在最后。

### 债券

**别名**：Bond、国债、固定收益、Treasury

**是什么**：借款人按期付息、到期还本的债务凭证；价格与利率反向变动。

**在本板块**：短期美国国债常被当作[[investment-knowledge-base#无风险利率|无风险利率]]的代理，10 年期收益率是[[investment-knowledge-base#贴现率|贴现率]]的起点。

**容易错**：「债券安全」只指信用风险较低，利率上升时长期债券价格仍会大幅下跌。

### 指数

**别名**：Index、股价指数、基准指数、成分股

**是什么**：按既定规则把一篮子证券价格合成为单一数值，用于代表某类市场或行业的整体表现。

**在本板块**：[[investment-knowledge-base#费城半导体指数|费半]]是板块基准，QQQ 跟踪纳斯达克 100，^GSPC 是标普 500，^VIX 是[[investment-knowledge-base#VIX|波动率指数]]。

**容易错**：指数不能直接买卖，只能买跟踪它的 ETF 或期货；价格加权、市值加权与等权指数的含义完全不同。

### 期权

**别名**：Option、看涨期权、看跌期权、Call、Put、行权价、到期日

**是什么**：赋予持有人在约定时间按约定价格买入（Call）或卖出（Put）标的的**权利**而非义务，买方支付权利金。

**在本板块**：[[investment-knowledge-base#隐含波动率|隐含波动率]]由期权价格反推；[[investment-knowledge-base#跨式组合|跨式]]与[[investment-knowledge-base#隐含波幅|隐含波幅]]都建立在期权定价上。

**容易错**：期权有到期与杠杆，时间价值会衰减；「方向看对」仍可能亏损。

### 做空与空头

**别名**：Short、Short Selling、空头、卖空、做空、空头仓位

**是什么**：借入证券卖出，期望低价买回平仓赚取差价；亏损理论无上限。

**在本板块**：[[investment-knowledge-base#空头回补|空头回补]]与[[investment-knowledge-base#杠杆与去杠杆|强制平仓]]是急跌/急涨日的重要机械性买盘来源。

**容易错**：空头平仓是**买入**，因此暴跌后的快速反弹未必代表新增看多资金。

### 多头与仓位

**别名**：Long、Position、头寸、持仓、多头、仓位

**是什么**：持有某资产、价格上升时受益的头寸；「仓位」泛指当前持有的敞口规模。

**在本板块**：[[investment-knowledge-base#拥挤交易|拥挤交易]]指大量账户持有相似多头，[[investment-knowledge-base#仓位管理|仓位管理]]决定敞口大小。

**容易错**：「看好」不等于「重仓」；观点与仓位是两个独立决策。

### 股息

**别名**：Dividend、分红、派息、股息率

**是什么**：公司把部分利润以现金或股票形式分配给股东；除息日股价会相应下调。

**在本板块**：NVDA 当前不以股息为主要回报来源，估值讨论集中在盈利增长而非股息贴现。

**容易错**：股息不是「额外收益」，除息后资产价值相应减少；高股息率有时是股价大跌的结果。

### 市值

**别名**：Market Cap、总市值、流通市值

**是什么**：`股价 × 流通股数`，衡量公司股权总规模，也是指数权重的常见依据。

**在本板块**：NVDA 在标普 500 中权重约 8% 被空方引用，用于说明指数被动资金对单一股票的集中暴露。

**容易错**：市值不等于公司价值（企业价值还需计入净债务）；股价高低本身不说明公司大小。

### 拆股

**别名**：Stock Split、股票拆分、拆股调整、复权

**是什么**：按比例增加股数、同比例下调股价，股东权益不变；历史价格需做复权处理才能连续比较。

**在本板块**：`manifest.json` 记录行情口径差异；[[2026-11-06]] 提醒事件收益必须用复权后收盘价，否则会凭空出现跳空。

**容易错**：拆股不创造收益；未复权的历史数据会让均线、动量与回测全部失真。

### 现货与期货

**别名**：Spot、Futures、COMEX、GC=F、现货黄金、期货合约

**是什么**：现货是即时交割的资产，期货是约定未来日期按约定价格交割的标准化合约，通常带杠杆与保证金。

**在本板块**：`track_prices.py` 用 `GC=F` 表示 COMEX 黄金期货、`GLD` 表示黄金 ETF，三者价格与税务处理都不同。

**容易错**：期货有展期成本与升贴水，不能与现货价格直接等同。

### 牛市与熊市

**别名**：Bull Market、Bear Market、Bull / Bear、多头市场、空头市场

**是什么**：对价格长期上涨 / 下跌阶段的习惯性称呼，通常（但非统一）以较高点回落 20% 作为熊市的技术界线。

**在本板块**：只在描述性语境出现，不作为信号输入——本板块的信号全部是可计算的数值。

**容易错**：没有统一定义，且只能事后确认；不能用来做当日方向判断。

### 资产管理规模

**别名**：AUM、Assets Under Management、管理规模

**是什么**：基金、ETF 或机构替客户管理的资产总市值，常用于衡量产品规模与流动性。

**在本板块**：出现在 [[ibrk-overview]] 与 ETF 比较中；规模大通常意味着价差更小、跟踪更稳。

**容易错**：AUM 大不等于业绩好，也不等于不会清盘；口径可能含杠杆或未剔除重复计算。

### LBMA

**别名**：伦敦金银市场协会、London Bullion Market Association、黄金定价基准

**是什么**：伦敦黄金场外市场的行业组织，负责合格交割名单与基准价格治理。

**在本板块**：[[gold-analysis]] 把它列为黄金定价的一手来源背景。

**容易错**：LBMA 基准价不等于你能成交的零售价格；零售买卖还含点差与溢价。

### SIPC

**别名**：美国证券投资者保护公司、Securities Investor Protection Corporation

**是什么**：美国券商破产时对客户证券与现金提供有限保护的行业机构，保护额度有法定上限。

**在本板块**：[[ibrk-overview]] 把它列为券商安全性比较项。

**容易错**：SIPC **不保投资亏损**，也不覆盖所有资产类别；与存款保险不是同一制度。

---

## K. 指数基金与产品本体

> 2026-12-02 随 [[00-VOO-Track|VOO 研究板块]] 新增。这一组概念服务于**指数基金产品层面**的事实登记，与个股研究、组合配置的词条分开；口径分歧以发行人官方文件（A 级）为准。

### 标普500指数

**别名**：S&P 500 Index、S&P 500、SPX、标准普尔500指数

**是什么**：由 S&P Dow Jones Indices 编制、覆盖美国大盘股的市值加权指数，被广泛用作美股市场基准。指数本身**不可直接投资**，只能通过跟踪它的基金或衍生品获得敞口。

**怎么算**：成分股按浮动调整市值加权，成分与权重由指数委员会按方法论调整；常见两种口径——`^GSPC` 为**价格指数**（不含股息），`SPTR` 为**总回报指数**（含股息再投资）。

**在本板块**：VOO 的跟踪基准。[[voo-product-profile|标的档案 §2]] 的官方对照表用的是指数总回报口径；每日跟踪的 [[00-VOO-Daily|价格层同步性检查]] 用的是价格口径，两者不可混用。

**容易错**：把「标普500」当作一只可买卖的基金；或拿 `^GSPC` 的价格收益去对比基金的总回报收益，除息日会系统性错配。

### 总回报指数

**别名**：Total Return Index、SPTR

**是什么**：在价格指数基础上，把成分股现金股息按除息日再投资回指数所得到的收益序列，衡量「持有含分红」的完整回报。

**怎么算**：逐日把成分股派息按权重再投资，得到 `总回报 = 价格变动 + 股息再投资收益`；具体再投资时点与税务假设由指数编制方的方法论规定。

**在本板块**：判断基金跟踪质量的**正确基准**。Vanguard 官方业绩表中的「S&P 500 Index」一列即总回报口径；章程 §3 说明本项目为何拿不到它的日频官方序列，因此不算日度跟踪误差。

**容易错**：与价格指数混用；或用基金的 adjclose 去对比价格指数，两者分红处理不同。

### 完全复制

**别名**：Full Replication、全面复制法

**是什么**：按标的指数的成分与权重持有**全部**成分证券，以最小化复制带来的结构性偏离。与之相对的是抽样/优化复制（只持有代表性样本）和合成复制（用总收益互换换取指数收益）。

**怎么算**：基金持仓权重 ≈ 指数权重；偏离主要来自现金留存、申赎、成分调整时的交易时点与费用，而非选券。

**在本板块**：VOO 采用被动管理、完全复制、保持充分投资（Vanguard 官方资料，A 级，2026-09-30）。这解释了为何其成分股数量（505）与指数（503）接近但不完全相同。

**容易错**：把「完全复制」等同于「零跟踪偏离」——费率、现金拖累与交易摩擦始终存在。IOSCO FR06/13（2013）要求基金披露采用哪种复制方式，合成型还带来对手方风险。

### 基金份额类别

**别名**：Share Class、份额类别

**是什么**：同一投资组合下设的不同份额（如 ETF 份额与共同基金份额），共享底层持仓与业绩，但交易方式、最低投资额、费率与分销渠道不同。

**怎么算**：各类别分别计算净资产与份额净值；**基金净资产合计 = 各份额类别净资产之和**。

**在本板块**：VOO 是 ETF 份额类别，官方披露「ETF 净资产约 $1.03 万亿」与「基金合计约 $1.73 万亿」（2026-09-30）是两个不同分母。引用规模必须写明是哪一层，第三方页面常混用。

**容易错**：把「基金合计规模」当成「ETF 规模」；或把不同份额类别的费率、净值直接比较。

### 净值

**别名**：NAV、基金份额净值

**是什么**：基金资产减去负债后，按份额总数平摊得到的每份价值，通常在交易日结束后按持仓收盘价计算一次。

**怎么算**：`NAV = (基金总资产 − 总负债) / 流通份额总数`；ETF 还有日内参考净值 IIV，用于盘中估算，不等于收盘 NAV。

**在本板块**：净值是判断折溢价与官方跟踪效果的基准。本项目当前**未接入**可核验的日频官方 NAV 序列，因此每日页面的折溢价字段固定留空，不估算。

**容易错**：拿某个第三方页面的一次性 NAV 与另一天的市价相除；或把场内价格波动直接说成「净值偏离」。

### 折溢价

**别名**：Premium/Discount、溢价率、折价率

**是什么**：ETF 二级市场成交价相对其净值的偏离。溢价表示市价高于净值，折价表示低于净值；由供求、时点错配与底层资产停牌等因素造成，通常受申赎套利机制约束。

**怎么算**：`折溢价 = 市价 / 同口径 NAV − 1`，三项输入必须是**同一计价时点**。

**在本板块**：属于交易质量而非跟踪质量。档案 §4 登记了一个疑似跨日错配的第三方案例（价格与 NAV 未必同日），标注「需核实」，不作依据。

**容易错**：时点不对齐就计算；或把折溢价当成管理人跟踪失职的证据——监管投教口径明确区分二者。

### 管理费率

**别名**：Expense Ratio、支出比率

**是什么**：基金每年从资产中计提的运营费用占净资产的比例，含管理费、托管及行政等，直接影响持有人到手回报。

**怎么算**：按日计提、按年披露；`每 $10,000 持仓的年费 ≈ 10,000 × 费率`。它已包含在净值中，不会单独向持有人开票。

**在本板块**：VOO 为 **0.03%/年**（Vanguard 官方，A 级，2026-09-30），每 $10,000 约 $3/年。长期近似关系 `TD ≈ −(费率 + 摩擦) + 证券出借收入 + 其他`，是档案 §2 年化差约 −0.04pp 的主要机制。

**容易错**：只比管理费不看托管费、指数许可费、交易成本与买卖价差；或把「费率低」直接推出「跟踪误差低」。

### 跟踪偏离

**别名**：Tracking Difference、跟踪差异、年化跟踪偏离

**是什么**：某一期内基金回报与基准回报的**差值**，可正可负，反映费用、现金拖累与执行摩擦的净效果。

**怎么算**：`TD_t = R_基金,t − R_基准,t`；长期看 `mean(TD)`。比较时必须同口径：总回报对总回报、同一起止日、同一币种。

**在本板块**：官方业绩表可算「年化/累计总回报之差」（如 10 年 15.29% vs 15.33% = −0.04pp），但那是两个年化数的差，**不是逐期 TD 序列**。

**容易错**：把它与跟踪误差混为一谈；或用价格口径的基金收益去减总回报口径的指数收益。CFA Level II 口径：费用造成的是持续为负的 TD，不必然造成高的 TE。

### 跟踪误差

**别名**：Tracking Error、年化跟踪误差

**是什么**：跟踪偏离序列的**标准差**（通常年化），衡量偏离的波动程度，不反映偏离方向。它是风险/稳定性指标，不是「亏了多少」。

**怎么算**：`TE = std(TD_t) × √年化因子`；需要逐期 TD 序列，样本量与窗口必须声明。合同里常见的「年化跟踪误差 ≤ 2%」属力争目标，不是保证。

**在本板块**：**日度 TE 在本项目不可得**——缺总回报指数日频与官方 NAV 日频；每日页面的「价格层同步差」仅作异常筛查，不得表述为 TE。依据见 [[00-VOO-Track|章程 §3]] 与 ESMA/2012/832 对预期 TE 与年度 TD 分别披露的要求。

**容易错**：把单期差值叫「误差」；把低费率等同于低 TE；或用不同时间窗口的 TE 直接排名。Roll (1992)、Pope & Yadav (1994) 专门讨论 TE 定义与估计偏差（文献需核实原文）。

### 除息日

**别名**：Ex-dividend Date、除息

**是什么**：自该日起买入基金/股票不再享有本期分红，价格会在开盘时按派息金额机械下调。派息金额、登记日与支付日是不同概念。

**怎么算**：理论上 `除息参考价 ≈ 前收盘 − 每股派息`；实际价格同时受市场波动影响。

**在本板块**：VOO 按季度派息（官方）；每日跟踪遇到除息日时，raw close 的机械下调**不是净值损失**，日收益解读必须先查该日是否在 `events.dividends` 中。下一次除息日未公告前保持 `watching`，不预填。

**容易错**：把除息日跌幅当成下跌；或用不含分红的 raw close 序列去评价长期总回报。

---

## L. 行为金融与交易行为

> 这一组解释「知道该少交易，为什么仍做不到」。核心综述见 [[why-retail-overtrade]]；下方词条只给定义与本板块口径，实证数字与来源分级都在该页。

### 过度交易

**别名**：Overtrading、频繁交易、过量交易、过度换手

**是什么**：交易频率与换手率高于理性需求（流动性、避税、再平衡）所能解释的水平，且扣成本后期望为负或不足以补偿风险。

**怎么算**：没有统一阈值；实务用换手率分组的净收益差、主动交易损益归因（成本 / 选股 / 择时）来衡量。本站判据是 `μ_net = μ − c` 与样本稳定性，而非交易笔数本身。

**在本板块**：[[why-retail-overtrade]] 是专题页；[[portfolio-strategy]] 的「少看盘、少交易」是它的策略层表达。

**容易错**：把「交易多」等同于「过度交易」；做市、再平衡与真实信息优势可能使高频行为理性。

### 过度自信

**别名**：Overconfidence、过度自信偏差

**是什么**：高估自身知识精度、能力或相对他人的水平。心理学分为校准误差（overprecision）、优于平均（overplacement）与[[investment-knowledge-base#控制错觉|控制错觉]]三种形式。

**在本板块**：Odean (1998) 模型说明它会推高交易量并降低期望效用；Barber & Odean (2001) 以性别作代理变量的自然实验式检验见 [[why-retail-overtrade]] §3.1。本站 [[lessons]] L-006 用「最大桶概率 >45%」作为过度自信的可机读告警。

**容易错**：把事后高命中率当成能力证明；样本 <30 的命中率不改规则。

### 控制错觉

**别名**：Illusion of Control、控制幻觉

**是什么**：Langer (1975) 提出：人在随机结果中，因熟悉、主动参与或高任务重要性而误以为自己能影响结果。

**在本板块**：盯盘越勤、下单越频繁越容易强化控制感；[[why-retail-overtrade]] §3.1 与 §6「降低观察频率」对应。

**容易错**：「我一直在跟盘」不等于风险控制；观察频率是心理输入，不是信息优势的来源。

### 自我归因偏差

**别名**：Self-attribution Bias、自利归因偏差

**是什么**：把成功归于能力、把失败归于运气或外部因素，从而使自信在盈利后上升、在亏损后下降不足。

**怎么算**：Gervais & Odean (2001) 的动态模型：能力不可直接观测，收益反馈经自我归因放大自信，形成「收益 → 交易 → 更多交易」的正反馈。

**在本板块**：[[why-retail-overtrade]] §3.1、§3.6；与 [[investment-knowledge-base#后见之明偏差|后见之明偏差]]同属复盘防御对象。

**容易错**：用最近几笔盈利评价策略；应看事前冻结的记录与完整样本。

### 行动偏误

**别名**：Action Bias、行动偏差

**是什么**：在「行动」与「不作为」之间，即使不作为的期望结果更好，仍倾向行动——因为不作为事后带来的后悔更强。

**在本板块**：Bar-Eli 等 (2007) 的点球研究（最优站中路，门将却几乎总扑向一侧）见 [[why-retail-overtrade]] §3.2；投资中的对应物是「没信号也下单」。

**容易错**：该证据是跨领域机制类比，不是金融因果的直接证明；引用时须标明。

### 有限注意力

**别名**：Limited Attention、注意力驱动交易、显著性偏差

**是什么**：信息处理容量有限，决策只能在「吸引到注意力」的候选集中进行，而非在全样本中系统筛选。

**在本板块**：Barber & Odean (2008)；涨停、榜单与推送是注意力事件，见 [[why-retail-overtrade]] §3.4。

**容易错**：把「最容易看见的股票」当成「最值得买的股票」；候选池被外部刺激决定本身就是偏差。

### 博彩偏好

**别名**：Lottery Preference、彩票偏好、寻求刺激

**是什么**：对低价、高波动、小概率高回报资产的特殊偏好；也可能表现为把交易过程本身当作娱乐消费。

**在本板块**：台湾合法赌博引入后股市交易量下降约 25%、日内交易者扣费后仅约 1% 正利润，见 [[why-retail-overtrade]] §3.5。

**容易错**：与「高风险偏好」不等价；这是动机层面的解释，不等于临床成瘾诊断。

### 投资者记忆偏差

**别名**：Investor Memory Bias、积极记忆偏差、乐观记忆偏差

**是什么**：对过往投资业绩的回忆系统性偏乐观，由「扭曲」（记得但美化）与「选择性遗忘」（忘了亏损交易）两条路径共同造成。

**在本板块**：Walters & Fernbach (2021, *PNAS*) 与 Gödker et al. (2025, *RFS*) 的数值与干预结果见 [[why-retail-overtrade]] §3.6；对应纠正手段是「查账单而非凭记忆复盘」。

**容易错**：把记忆当成复盘数据；记忆会被当前行情重构，牛市中过去的亏损褪色更多。

### 预先承诺

**别名**：Precommitment、Ulysses Contract、事先承诺

**是什么**：在情绪与诱惑出现之前，主动限制自己未来的选择集，使当下理性决策不被后续冲动推翻（Elster, 2000）。

**在本板块**：[[why-retail-overtrade]] §6 的卖出规则、总量上限、触发价冻结；[[position-decision-framework]] §8 的事前记录模板；[[00-Daily-Track]] 的预测冻结机制。

**容易错**：只写「计划」不写「触发条件与不得事后上调的约束」，等于没有承诺。

### 前景理论

**别名**：Prospect Theory、展望理论

**是什么**：Kahneman & Tversky (1979) 描述不确定条件下选择的理论：以参照点评价损益，价值函数在盈利区为凹、亏损区为凸，且损失痛感约为等额盈利快感的两倍；概率权重亦非线性。

**在本板块**：[[investment-knowledge-base#处置效应|处置效应]]的理论基础，见 [[why-retail-overtrade]] §3.3；[[position-decision-framework]] §7 的检查清单。

**容易错**：把「参照点」固定为买入价；[[investment-knowledge-base#空仓检验|空仓检验]]正是为剥离它而设。

### 心理账户

**别名**：Mental Accounting、心理帐户

**是什么**：Thaler (1985) 提出：人把资金按来源、用途或持仓分别归类，对不同「账户」使用不同决策规则，而不是统一按组合总财富优化。

**在本板块**：逐笔持仓的盈亏被单独编码，是处置效应与「回本执念」的来源；见 [[why-retail-overtrade]] §3.3 与 [[position-decision-framework]] §7。

**容易错**：把「这只股票回本了」当成整体组合改善；应看总财富与机会成本。

---

## M. 交易系统与执行

### 交易系统

**别名**：Trading System、系统化交易、交易体系

**是什么**：一组**事前写定、可复现**的规则集合，至少包含标的范围、信号定义、执行时点、仓位与止损、出场与再入场条件。它不等于「理念 + 几个指标 + 盘感」。

**怎么算**：把每条规则改写成 `若 <可观测条件> 则 <唯一动作>`；存在互斥分支或需要临场解释的条款，即视为规则未定义完整。

**在本板块**：评估框架见 [[trading-system-feasibility]]；本站不把任何均线规则视为已验证系统，[[nvda-backtest-discipline]] 的结论是「未找到可执行策略」。

**容易错**：把「事后能解释每一笔盈亏」当成系统有效；可解释性不等于可证伪性。

### 系统一致性

**别名**：逻辑一致性、策略一致性、Consistency

**是什么**：交易理念、逻辑、策略、技术与执行之间不出现互相抵消的规则。例如自称顺势却专门寻找抄底摸顶信号，或靠概率优势取胜却频繁主观提前移动止损。

**怎么算**：逐条检查所有 If-Then 分支是否互斥，并统计过滤器覆盖比例；若「超买不入场」覆盖了全部强趋势时段，两条规则实际互相抵消。

**在本板块**：[[trading-system-feasibility]] §6 给出三条一致性自检；[[why-retail-overtrade]] §6 的下单前七问是行为层面的执行保障。

**容易错**：把「多个指标都指向同一方向」当成一致性；那是信号共振，不是逻辑自洽。

### 趋势跟踪

**别名**：Trend Following、趋势跟随、顺势交易

**是什么**：依据标的**自身**过去一段时间的收益方向决定多空，不设定目标价。学术原型是时间序列动量（Moskowitz, Ooi & Pedersen, 2012）。

**怎么算**：以过去 `L` 期超额收益的符号决定方向，按波动率倒数定仓；常用 `L = 1/3/12` 个月组合，而非单一参数。

**在本板块**：[[trading-system-feasibility]] §4 将 AQR 的多市场证据与「单均线一直有效」的主张分开；本板块不执行趋势策略。

**容易错**：把「逢低买入价值股」称为趋势跟踪；两者入场逻辑相反。趋势跟踪在震荡期连续小亏是机制成本，不是执行失误。

### 突破

**别名**：Breakout、向上突破、向下突破

**是什么**：价格越过前期高点/低点或关键均线、区间边界的事件。它只是**入场触发条件**，不自带方向优势。

**怎么算**：必须先声明价格口径（收盘价还是盘中价）、边界定义与确认方式；即时入场、收盘确认、回踩确认是三种不同策略。

**在本板块**：[[trading-system-feasibility]] §5 列出七个判定维度与各自的代价；[[price-structure-stop-loss]] 讨论突破后的结构失效判定。

**容易错**：用影线穿越冒充实体突破，或在失败后事后修改边界位置——这使规则不可证伪。

### 假突破

**别名**：False Breakout、多头陷阱、空头陷阱

**是什么**：价格越过边界后未能延续、很快回到原区间内的事件。它是趋势策略的主要成本来源之一。

**怎么算**：需事先定义「多久之内回到边界内」才算假突破；否则任何突破都可以事后重新归类。

**在本板块**：[[trading-system-feasibility]] §5 强调二次确认降低假突破次数但推迟入场，验收标准是单位摩擦成本后的净期望，而非胜率。

**容易错**：只统计假突破本身的频率，不统计被过滤掉的真突破；分子分母必须同时披露。

### 盈亏比

**别名**：Reward-to-Risk Ratio、风险报酬比、R:R

**是什么**：平均盈利与平均亏损的比值，是决定保本胜率的核心参数；单独看胜率无法判断系统期望。

**怎么算**：以 `R` 为单位，`E = p·R − (1−p) − c`，保本胜率 `p* = (1+c)/(1+R)`。例：`R=2`、`c=0` 时 `p*=33.33%`；`c=0.2R` 时 `p*=40%`。

**在本板块**：[[trading-system-feasibility]] §3.4 给出完整表格并与 [[investment-knowledge-base#凯利公式|凯利公式]] 上界对照；[[position-decision-framework]] §L3 提醒凯利未扣成本。

**容易错**：用目标盈亏比代替实际实现盈亏比；止损滑点与提前出场都会改变实际分布。

### 资金管理

**别名**：Money Management、资金与风险管理

**是什么**：决定「押多少」的规则集合，核心是单笔风险预算、组合风险预算与集中度上限；与「押对方向」相互独立。

**怎么算**：`w = r / d`，其中 `r` 为单笔账户风险预算、`d` 为入场到止损的距离比例；最终仓位取 `min(r/d, w_max)`。

**在本板块**：[[trading-system-feasibility]] §3 给出连亏概率与回撤复原运算；本站硬约束见 [[risk-management]] 与 [[structure-checklist]]。

**容易错**：把「仓位占账户比例」当作风险控制本身；若止损距离翻倍，同样的仓位比例对应两倍风险。

### 参数敏感性

**别名**：Parameter Sensitivity、参数稳健性

**是什么**：策略绩效对参数微小改动的稳定程度；只在单个精确参数点有效的结果通常来自噪声拟合。

**怎么算**：在参数邻域内成批测试并画绩效曲面，若把 3.0 改成 2.8 就失效，判定为不稳定；同时记录全部试验次数供 [[investment-knowledge-base#DSR|DSR]] 使用。

**在本板块**：[[trading-system-feasibility]] §7.3；[[nvda-backtest-discipline]] 的逐折结果为真实反例（冠军折在下一轮 8/8 垫底）。

**容易错**：把「最优点更高」当成「策略更好」；应选择稳健区间的中部，而非峰值。

### 多周期共振

**别名**：多时间框架共振、Resonance

**是什么**：不同时间周期的信号方向一致。它是交易者常用的过滤条件，但「一致」本身不提供额外收益，需要单独检验。

**怎么算**：固定周期档位（如日线/60 分钟/15 分钟），统计各档信号同向时的后续收益，与单档信号比较；禁止事后换档。

**在本板块**：[[trading-system-feasibility]] §5 把它列为新增假设之一；[[structure-quick-check]] 规定周期不可混用。

**容易错**：「多个指标同向」不等于「多个周期同向」，更不等于逻辑一致性；三者是不同概念。

### 夜盘

**别名**：Night Session、夜盘交易

**是什么**：常规交易时段之外的夜间交易时段，常见于期货市场；其流动性、参与者结构与隔夜外盘影响均与日盘不同。

**怎么算**：回测中需单独处理夜盘与日盘之间的价格跳空，并计入不同的保证金与展期成本。

**在本板块**：[[trading-system-feasibility]] §4 将其列为品种筛选五维度之一；跳空口径见 [[investment-knowledge-base#开盘缺口|开盘缺口]]。

**容易错**：把夜盘与日盘拼接成连续价格序列却不处理时段边界；止损在跳空面前不是价格保证，只是下一笔成交的计划。

---

## 参考与延伸阅读

> 学术与官方来源按用途分组；完整 URL 与教程路径见 [[nvda-quant-data-sources]]，入门书单见 [[resources]]。以下均为方法依据，**不代表本板块采纳其结论**。

| 主题 | 关键来源 | 对应词条 |
|---|---|---|
| 组合与因子 | Markowitz (1952) *Portfolio Selection*；Sharpe (1966)；Fama & French (1993, 2015)；Carhart (1997)；Jegadeesh & Titman (1993)；Asness, Moskowitz & Pedersen (2013) | 现代投资组合理论、夏普比率、动量、Beta |
| 技术指标原始定义 | Wilder (1978) *New Concepts in Technical Trading Systems*；Bollinger (2001) *Bollinger on Bollinger Bands* | RSI、ATR、Wilder 平滑、布林带 |
| 波动率 | Moreira & Muir (2017) *Volatility-Managed Portfolios*；Ang et al. (2006)；CBOE VIX 方法论 | 已实现波动率、VIX、隐含波动率 |
| 事件与 PEAD | Ball & Brown (1968)；Bernard & Thomas (1989/1990)；Cboe *What Options Data May Indicate About Mag 7 Earnings* | PEAD、隐含波幅、跨式组合 |
| 日内与隔夜 | Berkman, Koch, Tuttle & Zhang (2012)；Gao, Han, Li & Zhou (2018)；Lou, Polk & Skouras (2019, *JFE*) | 开盘缺口、缺口回补率、收盘对收盘收益 |
| 回测与多重检验 | Bailey & López de Prado (2014) *The Deflated Sharpe Ratio*；Bailey et al. (2017) *PBO*；López de Prado (2018) *AFML* ch.7 / ch.12 | DSR、PBO、Walk-forward、CPCV |
| 概率评分 | Brier (1950)；Gneiting & Raftery (2007) *Strictly Proper Scoring Rules*；Dimitriadis, Gneiting & Jordan (2021) CORP | Brier 分数、RPS、校准、严格适当评分规则 |
| 行为金融与交易行为 | Kahneman & Tversky (1979) *Prospect Theory*；Thaler (1985) *Mental Accounting*；Shefrin & Statman (1985)；Odean (1998/1999)；Barber & Odean (2000, 2001, 2008)；Barber, Lee, Liu & Odean (2009)；Gervais & Odean (2001)；Grinblatt & Keloharju (2009)；Walters & Fernbach (2021, *PNAS*)；Bar-Eli et al. (2007)；Langer (1975)；Elster (2000)。完整分级见 [[why-retail-overtrade]] §9 | L 类全部词条、信噪比、处置效应 |
| 交易系统与验证 | Brock, Lakonishok & LeBaron (1992), *JF*；Sullivan, Timmermann & White (1999)；Moskowitz, Ooi & Pedersen (2012), *JFE*；Hurst, Ooi & Pedersen (2017), *JPM*；Granville (1960)；Bailey & López de Prado (2014), *JPM*；Bailey et al. (2017), *JCF*；Kelly (1956)。完整分级见 [[trading-system-feasibility]] §10 | M 类全部词条、DSR、PBO、Walk-forward、凯利公式 |
| 指数基金与 ETF 跟踪 | [Vanguard 官方基金资料](https://fund-docs.vanguard.com/FA0968_MX.pdf?product-type=ETF)（as of 2026-09-30）；[IOSCO FR06/13 (2013)](https://www.iosco.org/library/pubdocs/pdf/ioscopd414.pdf)；ESMA/2012/832 与 ESMA/2014/937；CFA Level II *Portfolio Management* — Tracking Error；Elton, Gruber, Comer & Li (2002), DOI 10.1086/339891（**需核实原文**） | 跟踪偏离、跟踪误差、完全复制、管理费率、净值、折溢价、总回报指数 |
| 官方一手数据 | [SEC EDGAR](https://www.sec.gov/edgar)、[NVIDIA IR](https://investor.nvidia.com/)、[Fed FOMC Calendar](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)、[CBOE](https://www.cboe.com/)、[NYSE Hours](https://www.nyse.com/markets/hours-calendars)、[FRED](https://fred.stlouisfed.org/)、[CME FedWatch](https://www.cmegroup.com/markets/interest-rates/cme-fedwatch-tool.html)、[BIS](https://www.bis.gov/)、[Congress.gov](https://www.congress.gov/) | 财年、财报、FOMC、出口管制、交易日历 |

---

> **免责声明**：本页为个人学习用概念解释，不构成投资建议、要约或价格预测。所有数值为写作时点的历史快照，请以官方一手来源为准；美股投资涉及汇率、税务（如 W-8BEN）与监管风险，决策需独立判断。

