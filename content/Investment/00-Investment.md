---
title: Investment
tags: [investment, learning]
---

# Investment · 投资学习与实践

> 本项目是个人投资学习笔记 + 在 Interactive Brokers（IBKR）上的实盘/模拟实践记录。当前有三条线：**NVDA（英伟达）个股研究**、**黄金（Gold）**，以及 2026-12-02 新增的 **[[00-VOO-Track|VOO 产品本体学习跟踪]]**（独立项目，与个股研究口径分离，见下文）。

## 这个项目有什么

- **基础认知**：什么是投资、风险与收益、[[investment-knowledge-base#资产配置|资产配置]]
- **如何买[[investment-knowledge-base#股票与股权|股票]]**：开户、下单、订单类型、交割与税务
- **IBKR 实操**：平台选择、账户与入金、买卖 NVDA 与黄金
- **标的分析**：NVDA 基本面、黄金投资逻辑、[[weiyi-ipo-analysis|微亿智造 IPO 解析（03275.HK）]]
- **策略与风控**：组合构建、[[investment-knowledge-base#仓位管理|仓位管理]]、[[investment-knowledge-base#定投|定投]]、[[position-decision-framework|既有持仓再决策框架]]
- **术语表 & 资源**：权威书籍、网站、论文、数据工具
- **[[investment-knowledge-base|投资与量化知识库]]**：13 类 211 个经济学、统计学、量化指标、行为金融与交易系统词条（2026-12-02 新增「K [[investment-knowledge-base#指数|指数]]基金与产品本体」10 条，2026-12-03 新增「L 行为金融与交易行为」11 条 + D 类[[investment-knowledge-base#信噪比|信噪比]]与「M [[investment-knowledge-base#交易系统|交易系统]]与执行」10 条）；全站正文里的专业名词都已链接到对应解释
- **[[00-Daily-Track|NVDA 日报（当前主线）]]**：每交易日更新，**宏观因素 + 数据趋势因素**逐条标注影响程度/方向/概率，附情景中枢与经验回看
- **[[00-VOO-Track|VOO 研究板块（独立项目）]]**：每交易日跟踪 [[investment-knowledge-base#标普500指数|标普500]] 先锋 ETF 的**产品本体**事实（价格、流动性、[[investment-knowledge-base#除息日|除息]]、[[investment-knowledge-base#净值|净值]]口径、数据缺口），不预测涨跌、不给买卖指令

## 学习路线图（建议顺序）

1. [[what-is-investing]] — 先建立资产类别与[[investment-knowledge-base#复利|复利]]的基本框架
2. [[risk-and-return]] → [[asset-allocation]] — 理解风险与配置
3. [[how-to-buy-stocks]] → [[order-types]] — 掌握交易机制
4. [[ibrk-overview]] → [[ibrk-account-funding]] → [[ibrk-practice-nvda-gold]] — 在 IBKR 落地
5. [[nvda-analysis]] → [[gold-analysis]] → [[weiyi-ipo-analysis]] — 研究当前关注标的（微亿智造为港股 IPO 观察案例：高毛利高增长 vs 极薄净利、数百倍静态 [[investment-knowledge-base#市盈率|PE]]）
6. [[portfolio-strategy]] → [[risk-management]] → [[dollar-cost-averaging]] → [[nasdaq-dca-guide]] → [[position-decision-framework]] — 形成自己的方法（[[nasdaq-dca-guide|定投纳指指南]]是 DCA 在纳指上的落地：IBKR 买 [[investment-knowledge-base#ETF|QQQ]]/QQQM vs 国内 QDII 的溢价限购陷阱；最后一页是通用公式框架，可复算）
7. [[earnings-drift-strategy]] — [[investment-knowledge-base#财报|财报]][[investment-knowledge-base#突破|突破]]跟随（聪明钱 / [[investment-knowledge-base#PEAD|PEAD]]）策略与 NVDA 实操；[[dividend-financing-ratio]] — [[investment-knowledge-base#股息|分红]]融资比与整体股东回报（kaer 理念）；[[price-structure-stop-loss]] — 价格结构与结构止损（SMC 框架：结构 / 影线 / 破坏判定 / 原理）→ [[structure-quick-check]] — **快速判断当前结构**：30 秒人工四步法 + `structure_check.py` 多周期自动扫描 + `structure_watch.py` 准实时盯盘（NVDA / 黄金实测）；[[data-latency-explained]] — **为什么软件实时、脚本却延迟**：三种数据源、交易所显示用途规则、以及"结构判断不需要逐笔实时"的分工；[[structure-checklist]] — **结构止损执行清单**：A 定防线 / B 入场距离与[[investment-knowledge-base#多头与仓位|仓位]] / C 每日三检查 / D 跳空与连跌应对，可逐条打勾；[[trading-system-feasibility]] — **交易系统可行性评估**：[[investment-knowledge-base#简单移动平均线|均线]]三版本拆分、连亏算术、广度四条件与 DSR/[[investment-knowledge-base#PBO|PBO]] 验证门槛
8. [[nvda-quant-signals]] → [[nvda-signal-dictionary]] → [[nvda-backtest-discipline]] — 量化信号与[[investment-knowledge-base#回测|回测]]纪律
9. [[00-Daily-Track]] → [[factor-experience]] → [[2026-11-24]] —（**当前主线**）日报双因素框架与经验回看；[[00-Session-Lab]] → [[lessons]] → [[prediction-log]] 为已归档的旧日内预测练习
10. 随时查 [[investment-knowledge-base|投资与量化知识库]]（读不懂的名词点一下即可）、[[glossary]]、[[resources]] 与 [[nvda-quant-data-sources]]
11. [[00-VOO-Track]] → [[voo-product-profile]] → [[learning-route]] → [[00-VOO-Daily]] —（**独立项目**）指数基金产品本体的口径与每日事实跟踪；先读章程 §3，搞清为什么本项目不算日度[[investment-knowledge-base#跟踪误差|跟踪误差]]，再进入每日记录

> **给零基础的顺序建议**：先读 [[how-to-read-daily-brief|如何阅读每日盘前简报]] 建立地图（逐指标词典 + 11-09 完整实例） → 再对照一份 [[2026-11-06|每日简报]] → 然后读 [[nvda-backtest-discipline]] 学「为什么回测会骗人」 → 才进入指标与预测板块。知识库按「是什么 / 怎么算 / 在本板块 / 容易错」四层写，遇到卡住的名词顺着链接跳过去即可，不必从头背。

## VOO 研究板块（独立项目，2026-12-02 起）

> **「标普500先锋」= Vanguard S&P 500 ETF（VOO，NYSE Arca）**。这是与 NVDA 日报**并列的独立项目**：只研究指数基金的**产品本体**，不复用个股的行情缓存、评分体系或经验台账。每交易日北京时间 08:45 自动生成一期事实记录，**不预测涨跌、不产生买卖指令、不构成投资建议**。

**核心文档**

1. [[00-VOO-Track]] — **先读这个**：章程、研究范围边界、指标字典、[[investment-knowledge-base#来源分级|来源分级]]，以及「为什么本项目不算日度跟踪误差」的论证
2. [[voo-product-profile]] — VOO 标的档案：官方条款、NAV 总回报对照、分红序列、6 组多源冲突登记与留空字段
3. [[learning-route]] — 六个主题的学习路线 + 分级扩展阅读（Vanguard / SEC / IOSCO / ESMA 官方文件、CFA 教材、Roll 1992 与 Elton 2002 等经典文献）
4. [[00-VOO-Daily]] — **每日跟踪说明**：页面结构、实质变化阈值、生成命令、[[investment-knowledge-base#休市日|休市]]与缺口处理、记录索引

**三条关键口径**

- [[investment-knowledge-base#完全复制|完全复制]]、费率 0.03%/年、季度派息（Vanguard 官方，A 级，2026-09-30）；官方 10 年[[investment-knowledge-base#年化|年化]] 15.29% vs 指数 15.33%，差约 −0.04pp，属**持续为负的[[investment-knowledge-base#跟踪偏离|跟踪偏离]]**，不是跟踪误差的波动。
- `TD = R_基金 − R_基准`（方向），`TE = std(TD)`（波动）；低费率不保证低 TE。日度 TE 因缺[[investment-knowledge-base#总回报指数|总回报指数]]日频与官方 NAV 日频而**不可得**，每日页面只做价格层同步性异常筛查。
- 收盘价与盘中/参考报价不可混用；除息日的价格跳空是分配而非亏损；数据源未覆盖就留空，不估算。

> 项目已知的第一手数据缺口：2026-12-01 的 VOO 日线 `close` 在 Yahoo 缺失（`^GSPC` 同日完整），首期据 2026-11-30 完整 bar 出记录，679.33 仅登记为参考报价。详见 [[00-VOO-Track|章程 §8]] 与首期 [[voo-2026-12-02|VOO 每日记录]]。

## NVDA 研究板块

> 当前主线是 [[00-Daily-Track|日报]]：不预测开[[investment-knowledge-base#盘前盘后交易|盘后]]立即涨跌，只研究整体走势、宏观驱动与数据趋势，并把每条因素的影响程度/方向/概率作为经验冻结回看。2026-11-06 起的日内预测练习已归档，保留为学习记录与审计痕迹，**不构成投资建议**。

**核心文档**

0. [[investment-knowledge-base|投资与量化知识库]] — 全站术语解释入口（13 类 211 条；正文名词可点击跳转）
1. [[nvda-quant-signals]] — 量化信号体系（主文档：七层信号栈、8 个核心信号、[[investment-knowledge-base#口径元数据|口径元数据]]规范）
2. [[nvda-signal-dictionary]] — 信号字典速查（公式 / 窗口 / 当前值 / 阈值 / 失效条件）
3. [[nvda-backtest-discipline]] — 含成本 walk-forward 回测与真实实证结果（[[investment-knowledge-base#DSR|DSR]] 0.566，不显著）
4. [[nvda-quant-data-sources]] — 教程路径、数据源、学术论文、机构观点多空并列
5. [[nvda-event-calendar]] — 未来事件日历 + [[investment-knowledge-base#政策状态机|政策状态机]]（每日自动重建）
6. [[nvda-research-brief-2026-11-06]] — 试运行简报（历史快照，含完整来源清单）
7. [[nvda-preopen30-open30]] — 时段结构研究：盘前半小时 A(09:00) → 开盘 B(09:30) → 开盘后半小时 C(10:00) 的方向一致率、[[investment-knowledge-base#相关系数|相关系数]]与幅度[[investment-knowledge-base#线性回归|回归]]；真实盘前 [[investment-knowledge-base#OHLCV|bar]]，非跳空代理

**每日与预测板块**

- [[how-to-read-daily-brief]] — **先读这个**：逐指标词典、[[investment-knowledge-base#概率分布|五档概率]]与评分手算、11-09 完整实例、六个常见误读
- [[2026-11-06]] — 每日简报示例（19 行信号面板 + 历史[[investment-knowledge-base#基准率|基准率]] + [[investment-knowledge-base#计划内事件|事件倒计时]]），`daily/` 下按日期累积
- [[00-Session-Lab]] — 开盘/收盘学习板块首页（时间窗、四条铁律、闭环流程、评分方法）
- [[lessons]] — **经验库，每次预测前必读**（程序硬性强制）
- [[prediction-log]] — 预测台账、逐日准确度复盘与记分板（量化）
- [[review-notes]] — 复盘补充：新闻与事件层的定性归因
- [[2026-11-06-preopen]] — 首期盘前概率预测卡片

**日报：宏观因素 + 数据趋势（2026-11-24 起，当前主线）**

- [[00-Daily-Track]] — **先读这个**：评分口径、历史条件[[investment-knowledge-base#基准率|基础率]]的来源、情景中枢公式与经验[[investment-knowledge-base#预测冻结|冻结]]机制
- [[2026-11-24]] — 首期日报：7 项宏观因素 + 8 项数据趋势因素、合力 -3.15、20 日情景中枢与[[investment-knowledge-base#可证伪条件|可证伪条件]]
- [[factor-experience]] — 因素影响经验台账：逐日冻结的评分表与事后方向/区间命中，只追加不回改
- [[00-Research-Track]] — 研究章程：每条新闻的六个标准字段、[[investment-knowledge-base#事件可预判性分级|可预判性]]分级、宏观驱动清单与铁律
- [[local-agent-quant-workflow]] — 本地 Agent 进入量化工作流实测解析：AI 是代码打字员不是基金经理、回测三大陷阱、IC/ICIR 临界判定（与本板块回测纪律同频）
- [[2026-11-24-huang-return-predictability]] — 用黄仁勋复职事件演练「当时能知道什么」：信息时点分层、P0–P3 分级、[[investment-knowledge-base#Beta|板块 beta]] [[investment-knowledge-base#残差|残差]]归因
- [[00-Weekly-Track]] / [[2026-11-24-weekly-archived]] —（**已归档**）唯一一期周报；用户已改为日报，不再更新
- 说明：用户明确不再研究开盘后立刻涨跌；旧日更预测闭环停在 2026-11-10、已归档，11-11~11-23 的事件均为事后补录，不冒充事前判断。

**决策方法（通用，不属于预测闭环）**

- [[position-decision-framework]] — 深度浮亏且仍有补仓资金时的**可选动作全集、七层判断依据与 14 条公式**；核心恒等式 `Δ = m(PT − Pa)` 证明历史成本不参与决策。配套零依赖脚本 `code/position_decision.py`（`--self-test` 验证恒等式，`--example` 复算示例）。§6 用本板块真实行情做纯公式演示，**不指向任何操作**。
- [[why-retail-overtrade]] — **为什么散户难以抑制[[investment-knowledge-base#过度交易|频繁交易]]**：以「波动—期望—时间」的算术为骨架，接通[[investment-knowledge-base#过度自信|过度自信]]、[[investment-knowledge-base#控制错觉|控制错觉]]、[[investment-knowledge-base#行动偏误|行动偏误]]、[[investment-knowledge-base#处置效应|处置效应]]与记忆偏差的行为金融证据，附美／中／台三地大样本实证、证据边界与下单前七问。与上一页的 §7 行为偏差清单直接衔接。
- [[trading-system-feasibility]] — **如何判断「我的交易系统可行吗」**：把单均线「上多下空」拆成三种可证伪规则，逐层给出连亏与回撤算术、由止损倒推仓位、品种与周期广度、突破确认的代价、自上而下的一致性检查，以及含 DSR/PBO/随机基线的样本外验证门槛；与 [[nvda-backtest-discipline]] 的「DSR 0.566，未找到可执行策略」负面实证对照阅读。
- [[ma120-three-etfs-check]] — **MA120 三标的时点核对（2026-12-03）**：用统一口径计算 `^GSPC` / `VOO` / `QQQ` 的半年线偏离、斜率、穿越日期与「下方 x%」触发状态，并给出 10 年条件基础率（全部 FLAT）；示范如何把「跌到 MA120 下方就投」写成可证伪的 If-Then，而非事后解释。

> 所有计算程序、缓存行情与预测状态都在 `content/Investment/code/`，已被 `.gitignore` 与 Quartz `ignorePatterns` **双重隔离**：不入库、也不会被静态发布。

## 重要免责声明

- 本仓库**仅为个人学习记录**，不构成任何投资建议或要约。
- 文中的所有财务数据（NVDA 财报、金价、IBKR 费率等）均有时间性，**请以来源链接中的最新数据为准**。
- 投资有风险，决策需独立判断，必要时咨询持牌顾问；跨境投资还涉及外汇、税务（如美国 [[investment-knowledge-base#W-8BEN|W-8BEN]]、收藏品税）等复杂问题。
