---
title: 行情延迟与"实时"的真相：三种数据源、交易所规则与选型
---

# 行情延迟与"实时"的真相：三种数据源、交易所规则与选型

> 起因：准实时结构监控脚本 `structure_watch.py` 用 Yahoo 免费源、标注约 15 分钟延迟，引出疑问——「TWS 软件上明明是实时的，为什么脚本拿不到？有延迟怎么用？」

## 0. 一句话结论

**"软件上实时"与"程序能拿到实时"是两回事；而对结构判断来说，逐笔实时是伪需求。**

- 你在 TWS 软件里看到的实时报价，走的是交易所的**"显示用途"（Display Use）豁免**——免费。
- 程序通过 API 取数属**"非显示用途"（Non-Display Use）**——交易所规则要求单独付费订阅，否则只能拿 15 分钟延迟数据。
- 结构判断看的是**收线后的高低点**，按 [[investment-knowledge-base#OHLCV|K 线]]节奏演化（15m 级别几分钟一变、日线一天一变），15 分钟延迟不改变结论。
- 真正需要逐笔实时的只有**下单执行那一刻**的盘口与成交价——那一步你在 TWS 里点鼠标，本来就是软件内免费实时。

---

## 1. 三种数据源对比

| 渠道 | 实时性 | 成本 | 用途 | 本脚本 |
|---|---|---|---|---|
| **TWS / IBKR 软件内**（on-platform） | 多数为免费实时 | 免费（账户资金达标即可，一般 $500 起） | 人工看盘、下单 | 否（人工用） |
| **Yahoo 免费接口** | 约 15 分钟延迟 | 免费、无需账户 | 研究、[[investment-knowledge-base#回测\|回测]]、结构判断 | ✅ 当前采用 |
| **IBKR API 程序化**（off-platform） | 无订阅则 15 分钟延迟；订阅后实时 | 需按月订阅行情包 | 程序化交易、自动盯盘 | 可选升级路径 |

**关键规则**（来源：IBKR 官方 Market Data Pricing 与 Campus 教程）：

> "On-platform simply means that users are observing data directly display through one of Interactive Brokers platforms. Exchanges consider API functionality to be considered off-platform, and as a result, typically have a cost affiliated with them."
> —— IBKR Campus, *Python API – Requesting Market Data*

> "Clients that do not have a market data subscription for instruments can often request 15 minute delayed data."
> —— 同上

> "In accordance with regulatory requirements, IBKR no longer offers delayed quotation information on U.S. equities to Interactive Brokers LLC clients."
> —— IBKR, *Market Data Pricing*（注意：此条针对美国本土 LLC 客户的[[investment-knowledge-base#延时行情|延时行情]]政策，非美账户按交易所延迟表执行）

API 的 `reqMarketDataType` 参数：`1`=Live、`2`=Frozen、`3`=Delayed（15 分钟）、`4`=Delayed Frozen。有订阅却请求延迟，IBKR 仍返回实时——**系统总是尽量给最新数据**。

---

## 2. 为什么"延迟"对结构判断几乎无影响

结构判断的四个步骤（见 [[structure-quick-check]]）全部基于**已收完的 K 线**：

- 摆动高点/低点：某根 K 线的 high/low 比左右各 n 根更极端——**必须等右侧 K 线走完才确认**。脚本里严格把右侧不足 n 根的点标为 `pending`，不参与判定。
- 结构标签（HH+HL / LH+LL）：由最近两个摆动点决定，摆动点本身已是"过去时"。
- 防守位：最近那个已确认的摆动低点/高点——同样是过去的价格。
- 破坏信号：最后一根**已收线** K 线的收盘与防守位的关系——按 K 线收盘判定，未收线的当根只作盘中参考（见 §2b），不按逐笔 tick。

**结论**：逐笔价格的每一跳都不改变一个已收线 K 线的高低点。你要捕捉的是"15 分钟 K 线收线后，结构有没有变"——这个事件几分钟才发生一次，15 分钟延迟不会让你系统性错过。脚本 60 秒刷新一次，实际受限于数据源的 15 分钟更新粒度，多刷也只是看到相同结果——**这也是刷新间隔不建议低于 30 秒的原因**。

**反例提醒**：如果你做的是**逐笔抢反弹、盘口剥头皮（scalping）**这类秒级策略，15 分钟延迟致命——但那不属于本项目的结构止损框架，也不是当前研究范围。

---

## 2b. 最后一根 bar 的真相：不一定是"收盘后的价格"

> 追问：「那这个好像也不是收[[investment-knowledge-base#盘前盘后交易|盘后]]的价格。」——**完全正确**。15 分钟延迟是一回事，最后一根 K 线尚未定稿是另一回事。两者叠加才是脚本真实面对的数据状态。

脚本从 Yahoo 拿到的最后一根 bar 有三种状态，只有第一种能用来判结构：

| 状态 | 判定规则 | 含义 | 能否用于结构判定 |
|---|---|---|---|
| `closed` | 已过理论收线时刻，且 OHLC 非全等 | 完整、已定稿 | ✅ 可 |
| `forming` | 收线时刻未到（盘中当根） | 高/低/收仍在变 | ❌ 不可 |
| `partial` | 时刻已过但 O=H=L=C | 收盘瞬间生成的零区间边界 bar | ❌ 不可 |

理论收线时刻的算法：`日线 = 该交易日美东 16:00`；`60m/15m = bar 起点 + 周期长度`。这个时刻由交易所规则确定，不能靠 bar 日期猜。

### 实测证据（2026-12-01 16:28 北京时间 = 美东 12-01 03:28 盘前，NVDA）

| 周期 | 最后一根 bar | O/H/L/C | 状态 |
|---|---|---|---|
| 日线 | `11-30 14:30 UTC` | 147.32 / 153.47 / 146.88 / 152.55 | `closed`（完整 11-30 交易日） |
| 60m | `11-30 21:00 UTC` | **152.55 / 152.55 / 152.55 / 152.55** | `partial`（零区间边界 bar） |
| 15m | `11-30 21:00 UTC` | **152.55 / 152.55 / 152.55 / 152.55** | `partial`（同上） |

修复前，脚本把那根 partial bar 的 152.55 当成"60m 收盘价"输出；修复后，`as_of` 自动回退到最后一根完整 bar（15:30 ET），收盘价显示 **152.37**。用户看到的"不是收盘后的价格"，指的就是这根边界 bar。

### 为什么必须区分——两个独立的错误

1. **结构污染（[[investment-knowledge-base#前视偏差|未来函数]]的一种）**：未收线 bar 的 high/low 若参与分形，它作为"右侧确认 bar"会让前一个摆动点**提前确认**。等它收完线，高低点可能已变，之前的"确认"就被推翻。修复后 `find_swings` 只扫 `closed` bar，forming/partial 既不作为候选，也不作为任何点的右侧确认 bar。
2. **[[investment-knowledge-base#假突破|假突破]]误判**：把盘中刺穿当"实体收破"会触发假止损。这正是白起那段原文反复强调的——「影线刺穿但**收盘前**被拽回来，留下明显下影线……结构根基受到挑战，但没有被实质性破坏」。**"收盘前"三个字，就是 `forming` 与 `closed` 的分界**。盘中刺穿不算数，收盘实体收破才算。

### 现在脚本的实现

- `signal` / `as_of` / `last_close` 字段：一律基于最后一根 **closed** bar，即确认[[investment-knowledge-base#口径元数据|口径]]。
- 若有未收线 bar，单列 `live_price` / `live_signal` / `live_note`，输出中明确写「盘中快照（forming/partial，未收盘）：……；收盘前可反复，不作破坏依据」。
- 变化检测只看确认口径——盘中假突破不会触发告警。

**结论**：上一轮我说"结构判断看收线后的高低点"方向没错，但漏说了末根 bar 的状态判定。修复后才是完整实现——不仅"右侧不足 n 根"要 [[investment-knowledge-base#预测冻结|pending]]，**"这根还没收线"本身也要排除**。

---

## 3. 正确分工：各司其职

```
结构判断（脚本）  ← Yahoo 延迟数据，够用，管"结构对不对"
下单执行（TWS）   ← 软件内免费实时，本来就有，管"这一单怎么成交"
止损触发          ← TWS 条件单 / 止损单（服务器端实时触发，不依赖我的脚本轮询）
```

第三条尤其重要：**真正的止损不该靠一个 60 秒轮询的 Python 脚本**。把[[investment-knowledge-base#止损单|止损单]]挂在 IBKR 服务器端，价格触及即成交，比任何本地脚本都可靠——脚本的作用是告诉你"逻辑还在不在"，不是替你盯止损。

---

## 4. 如果确实要程序化实时：IBKR API 方案

`code/ibrk_track.py` 已是雏形（用 `ib_insync` 连 TWS/Gateway，`reqMktData` 订阅 NVDA/[[investment-knowledge-base#ETF|GLD]]）。要升级到三周期结构监控，需要：

### 前置条件（缺一不可）
1. **资金门槛**：IBKR 账户（含模拟）一般需达 **$500 等值净资产**才能激活行情订阅。
2. **行情订阅**：美股 L1 实时报价需订阅 **NASDAQ (Network C/UTP)** / **NYSE (Network A/CTA)** 等；非专业用户可用 **US Securities Snapshot and [[investment-knowledge-base#现货与期货|Futures]] Value Bundle**（约 $10/月，达佣金门槛可减免）。
3. **运行 TWS 或 IB Gateway**，开启 API：`File → Global Configuration → API → Settings` → 勾选 `Enable ActiveX and Socket Clients`，允许 `127.0.0.1`；模拟端口 `7497`、实盘 `7496`。
4. **安装第三方库** `ib_insync`（`pip install ib_insync`）——会破坏本项目"零依赖可复现"的纪律，是明确的取舍。

### 技术要点
- `reqMarketDataType(1)` 请求 Live；无订阅时改请求 `3`（15 分钟延迟）。
- 历史 K 线用 `reqHistoricalData` 拉 1d / 60m / 15m，再喂给 `structure_check.py` 的算法——**算法不变，只换数据源**。
- 模拟账户**可以**练习 API 连接；但实时行情仍需相应订阅权限，模拟不等于免费拿实时。

### 是否值得
- **值得**：你已决定做程序化交易、需要自动触发、愿意付订阅费并接受第三方依赖。
- **不值得**（当前）：你只是人工看盘 + 结构辅助判断。软件内实时已经够，脚本延迟数据也够，付订阅费买的是你用不上的"秒级"。

---

## 5. 数据源卫生（沿用项目铁律）

无论用哪个源，都必须随数值一起记录口径：
- `as_of`（最后一根已完成 K 线的时间）与 `generated_at`（抓取时间）分开；
- `source` 标注是 `yahoo-chart-api` 还是 `ibkr-api`；
- [[investment-knowledge-base#休市日|休市]] / [[investment-knowledge-base#NYSE 交易日历|半日市]]导致 `as_of` 落后于报告日属**正常**，不是数据错误；
- 收盘价与盘中快照不混用；已收线 K 线与未完成 K 线分开（未完成的那根既不能生成"已确认"摆动点，也不能充当"收盘价"，见 §2b）。

`structure_watch.py` 已按此实现，输出带完整口径字段。

---

## 6. 来源与时效

| 信息 | 来源 | 访问日期 |
|---|---|---|
| on-platform vs off-platform 定义、reqMarketDataType 参数、无订阅返回 15 分钟延迟 | IBKR Campus《Python API – Requesting Market Data》 | 2026-12-01 |
| 美股 L1 实时订阅项目与费用、$500 资金门槛 | IBKR 官方 Market Data Pricing 页面 | 2026-12-01 |
| 延迟行情用于指示目的、非显示用途(NDU)定义 | NYSE BQT 行情数据介绍（新浪财经转载） | 2026-12-01 |

> 说明：IBKR Campus 页面抓取时遇 403，具体内容依据搜索引擎收录的原文摘要；订阅费用随时可能调整，订阅前请以 Client Portal 实时报价为准。非[[investment-knowledge-base#来源分级|一手来源]]，交易决策请以官方条款为准。

---

> **免责声明**：本文仅供学习研究，不构成投资建议。市场有风险，投资需谨慎。任何决策应结合个人风险承受能力独立判断，必要时咨询持牌专业机构。过往表现不预示未来收益。
