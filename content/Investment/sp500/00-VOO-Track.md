---
title: VOO 研究板块 · 章程与入口
tags: [VOO, 标普500, 指数基金, 产品研究, 学习跟踪]
---

# VOO 研究板块 · 章程与入口

> **启用日期**：2026-12-02（北京时间）。这是与 [[00-Daily-Track|NVDA 日报主线]] **并列的独立项目**，不复用其行情缓存、[[investment-knowledge-base#预测冻结|冻结]]状态、评分体系或经验台账。
>
> **项目目标**：学习并持续跟踪 **Vanguard [[investment-knowledge-base#标普500指数|S&P 500]] [[investment-knowledge-base#ETF|ETF]]（VOO）的产品本体**——它是什么、怎么运作、每天有哪些可验证的产品层面事实发生了变化。输出是个人学习记录，**不预测涨跌、不产生买卖指令、不构成投资建议**。

## 0. 标的身份核对（防止同名混淆）

「标普500先锋」在本项目中固定指 **VOO，Vanguard S&P 500 ETF**，中文行情常写作「标普500 ETF-Vanguard」。

| 字段 | 值 | 来源与时点 |
|---|---|---|
| 全称 / 代码 | Vanguard S&P 500 ETF / **VOO** | Vanguard 官方基金资料，as of 2026-09-30 |
| 交易所 | NYSE Arca | 同上 |
| CUSIP / ISIN | 922908363 / US9229083632 | Vanguard 官方资料、ETF Explorer（2026-10-31） |
| 跟踪基准 | S&P 500 Index（Bloomberg ticker **[[investment-knowledge-base#总回报指数\|SPTR]]** 为总回报[[investment-knowledge-base#口径元数据\|口径]]） | Vanguard 官方资料 |
| 成立日 | 2010-09-07 | 同上 |
| 复制方式 | 被动管理、**[[investment-knowledge-base#完全复制\|完全复制]]**、保持充分投资 | 同上 |
| 费率 | **0.03%/年** | 同上 |
| [[investment-knowledge-base#股息\|分红]] | 按季度派息 | 同上 |

**易混淆项，本项目一律不纳入**：SPY、IVV 等同类 ETF；VFIAX / VFINX 等先锋旗下其他[[investment-knowledge-base#基金份额类别|份额类别]]；国内标普500 QDII；QQQ 与纳斯达克100；S&P 500 [[investment-knowledge-base#指数|指数]]本身的估值与成分研究。这些属于「同类对标 / 指数研究 / 实操税务」，**不在本项目范围内**（详见 §2）。

> 身份依据为 Vanguard 官方基金资料（一手，A 级）：[Vanguard S&P 500 ETF | VOO, as of September 30, 2026](https://fund-docs.vanguard.com/FA0968_MX.pdf?product-type=ETF)。行情与第三方字段为 B/C 级，见 [[voo-product-profile|VOO 标的档案]] 的冲突登记表。

## 1. 为什么单独建一个项目

站内此前的投资研究以 **NVDA 个股** 与 **黄金** 为轴，`nasdaq-dca-guide` 等页面只在讲[[investment-knowledge-base#定投|定投]]机制时顺带提到宽基 ETF。但个股研究与指数基金产品研究是两套不同的问题：

- 个股要判断的是**公司基本面、事件冲击与估值路径**；
- 指数基金产品要判断的是**复制机制、费用拖累、跟踪质量、[[investment-knowledge-base#净值|净值]]与[[investment-knowledge-base#折溢价|折溢价]]、分红[[investment-knowledge-base#除息日|除息]]与交易质量**——它没有「[[investment-knowledge-base#财报|财报]]」，也没有「管理层决策」可分析。

把两者混在一套日报框架里，会诱导用个股的宏观叙事去解释一只完全复制型 ETF 的日内价格波动，这是口径错误。因此本板块独立成章，**指标字典、数据源与铁律单独定义**。

## 2. 研究范围（严格边界）

### 在范围内：VOO 产品本体

| 主题 | 每日可验证项 | 低频可验证项 |
|---|---|---|
| 价格与收益 | 完整[[investment-knowledge-base#OHLCV\|日线]] bar 的收盘价、[[investment-knowledge-base#收盘对收盘收益\|收盘对收盘收益]]、OHLC | — |
| 交易质量 | 成交量、[[investment-knowledge-base#ADV20\|ADV20]]、[[investment-knowledge-base#量比\|量比]]、[[investment-knowledge-base#52 周分位\|52 周分位]] | [[investment-knowledge-base#买卖价差\|买卖价差]]（需可靠来源，缺失即留空） |
| 净值与折溢价 | 数据可得性登记 | 官方 NAV、溢价/折价、申赎机制 |
| 跟踪质量 | 价格层同步性检查（见 §3） | 官方 NAV 总回报 vs S&P 500 总回报的季度对照 |
| 分红 | 除息日与金额的事件识别 | 季度派息序列、股息率口径 |
| 产品条款 | — | 费率、规模、[[investment-knowledge-base#多头与仓位\|持仓]]数、复制方式、份额类别 |

### 不在范围内（防止范围蔓延）

- 标普500指数的估值分位、成分权重、盈利与回购、宏观利率传导；
- SPY / IVV / VFIAX / 国内 QDII / QQQ 的横向比较；
- IBKR 下单、[[investment-knowledge-base#W-8BEN|W-8BEN]]、股息预扣税、换汇与定投执行；
- 涨跌方向预测、情景中枢、[[investment-knowledge-base#分析师目标价|目标价]]、仓位与买卖判断。

需要这些内容时，应回到 [[00-Investment|投资板块首页]] 的既有页面，或**另开新项目**，不要在本板块内顺手写。

## 3. 核心口径：为什么本项目不算「日度跟踪误差」

这是本板块最重要的一条方法论判断，也是与 NVDA 日报最大的差别。

**[[investment-knowledge-base#跟踪误差|跟踪误差]]（Tracking Error, TE）** 与 **[[investment-knowledge-base#跟踪偏离|跟踪偏离]]（Tracking Difference, TD）** 不是同一个量：

- `TD = R_基金 − R_基准`，是某一期的差值，可正可负，长期均值反映费用与摩擦的拖累；
- `TE = std(TD 序列)`（通常[[investment-knowledge-base#年化|年化]]），衡量偏离的**波动**，不反映方向。

费用造成的是**持续为负的 TD**，却未必造成高的 TE。因此只报一个「误差」数字必然误导。（口径依据：CFA Institute, Level II Portfolio Management, Tracking Error 章节；亦见 ESMA Guidelines on ETFs, ESMA/2012/832 要求分别披露预期跟踪误差与年度 tracking difference。）

**日度 TE/TD 在本项目的数据源下不可得，理由有三**：

1. Yahoo chart API 的 `^GSPC` 是**价格指数**，不含成分股股息；用它对比 VOO 会系统性错配，除息日尤其明显。
2. 官方的 NAV 总回报对照（VOO NAV vs S&P 500 Index）由 Vanguard 以**月末/季末**口径发布，不存在可核验的日频官方序列。
3. VOO 的每日官方 NAV 与折溢价数据源当前未接入，不能拿第三方页面的一次性数值当作日度序列。

**结论**：每日记录只做 **价格层同步性检查**——同一交易日、同为价格口径、均不含股息再投资的 VOO 收盘收益与 `^GSPC` 收盘收益之差，仅用于识别「数据源异常 / 除息 / 极端偏离」，**不得表述为跟踪误差或跟踪质量结论**。官方 NAV 总回报的季度对照放在 [[voo-product-profile|VOO 标的档案]]，低频更新并标注发布时点。

> 反向提醒：ETF 场内价格相对净值的偏离属于折溢价，是二级市场供求问题，**不是管理人的跟踪失职**；两者必须分开讨论（中国证监会深圳证监局投教案例《基金跟踪存误差，需理性看待》亦明确此点，口径可类比，但市场与规则不同）。

## 4. 每日跟踪的指标字典

| 编号 | 指标 | 定义 | 数据源与口径 | 缺失时怎么处理 |
|---|---|---|---|---|
| P-01 | 日线 as_of | 最后一根 **close 非 None** 的完整日线 bar 日期 | Yahoo chart API，VOO，常规交易日 | 不补造；沿用上一根并在 §4 登记缺口 |
| P-02 | 收盘价 / 日收益 | 完整 bar 的 raw close，收盘对收盘 | 同上；**不使用 adjclose 做价格展示** | 同上 |
| P-03 | 成交量 / ADV20 / 量比 | 当日成交量、20 日均量、二者之比 | Yahoo 合并成交量（与交易所官方口径可能有差异） | 分母 <20 根则标 `n/a` |
| P-04 | 52 周分位 | 当前收盘在过去 252 根完整 bar 中的相对位置 | 同上 | 样本不足标 `n/a` |
| P-05 | 价格层同步差 | `VOO 日收益 − ^GSPC 日收益`，单位 pp | 同日、同为价格口径 | 任一缺失则不计算 |
| P-06 | 参考报价 | `meta.regularMarketPrice` 及其时间戳 | Yahoo meta，**非日线 bar** | 与 P-01/P-02 分区展示，**永不并入收益或量能计算** |
| P-07 | 除息事件 | Yahoo `events.dividends` 的 ex-date 与金额 | 季度派息，B 级数据源 | 无记录则写「本窗口无除息事件」，不预填未来日期 |
| P-08 | 折溢价 | 市价 / 官方 NAV − 1 | 当前数据源未覆盖 | 固定写「未接入，留空」，**不估算** |

**口径元数据必须与数值一起出现**：每个每日页面都带「报告日（北京）、信息截点、日线 as_of、参考报价时点（美东 + 北京双标）、数据源、[[investment-knowledge-base#来源分级|来源级别]]、采集时间、缺口说明」。收盘价与盘中/参考报价不可混用——这是本板块的硬约束。

## 5. 数据源与来源分级

| 级别 | 来源 | 用途 |
|---|---|---|
| **A** | [Vanguard 官方基金资料 / 说明书](https://fund-docs.vanguard.com/FA0968_MX.pdf?product-type=ETF)、SEC EDGAR、NYSE Arca 规则 | 费率、复制方式、规模、NAV 总回报对照、成立日 |
| **B** | Yahoo Finance chart API（公开 JSON，延时[[investment-knowledge-base#延时行情\|合并行情]]，非可执行报价） | 日线 OHLCV、参考报价、分红事件 |
| **C** | ETF Explorer、行情终端等第三方聚合 | 只作交叉校验与冲突登记，**不单独作依据** |

多源数字互斥时**并列展示，不静默取舍**，并注明以哪一级为准。例：Vanguard 官方 [[investment-knowledge-base#市盈率|P/E]] 24.7x（2026-09-30）与 Yahoo P/E 22.73（[[investment-knowledge-base#TTM|TTM]]，2026-11-27）口径不同，不做「取平均」。

## 6. 铁律

1. **先核对口径再引用数字**：来源、时点、分母、是否含股息、是否完整 bar，缺一不写结论。
2. **不混用**：完整日线 bar 的收盘价 ≠ `meta` 参考报价 ≠ 盘中快照；价格指数 ≠ 总回报指数。
3. **不补造**：数据源未覆盖就写「未接入 / 需进一步核实」，绝不填估算值再加「待核实」标签。
4. **除息日的价格跳空不是下跌**：除息导致的价格调整是分配而非损失，日收益解读必须先看是否落在除息日。
5. **不做涨跌预测、不给买卖指令**：本板块只记录产品层面事实与[[investment-knowledge-base#可证伪条件|可验证指标]]，输出不含情景中枢、目标价或仓位建议。
6. **判断冻结后不回改**：每日记录一旦生成，同日期拒绝重写；确需作废时把旧快照移入 `code/data/superseded/` 保留痕迹。
7. **只展示有实质变化的维度**：没有产品层面变化的维度不写「无明显变化」占位，直接省略解读段。
8. **每期都必须能追溯到来源 + 时间戳**，且 A/B/C 级别显式标注。

## 7. 目录结构与运行节奏

```
content/Investment/sp500/
├── 00-VOO-Track.md          本页：章程与入口
├── voo-product-profile.md   VOO 标的档案（低频，官方口径为主）
├── learning-route.md        学习路线与扩展阅读
├── daily/
│   ├── 00-VOO-Daily.md      每日记录说明、模板与索引
│   └── voo-<YYYY-MM-DD>.md  每交易日一期
└── code/                    已被 .gitignore 与 Quartz ignorePatterns 双重隔离
    ├── voo_track.py         零依赖取数 / 计算 / 渲染
    └── data/                行情缓存、快照 JSON、缺口登记
```

> **命名前缀的理由**：NVDA 日报使用 `Investment/daily/<日期>.md`，若本板块也用纯日期文件名，Quartz 的 `markdownLinkResolution: "shortest"` 会在两个同名文件间产生歧义。因此本板块一律 `voo-<日期>.md`，快照 JSON 仍用纯日期。

- **自动化**：北京时间**每工作日 08:45**（错开 NVDA 日报 08:30），对应上一美股常规交易日收[[investment-knowledge-base#盘前盘后交易|盘后]]。美股[[investment-knowledge-base#休市日|休市]]或无新完成 bar 时按 §8 处理。
- **生成流程**：`voo_track.py --date <今天>` → 取 VOO 与 `^GSPC` 日线 → 过滤未完成 bar → 计算 P-01~P-07 → 冻结快照到 `code/data/snapshot/` → 渲染 `daily/voo-<日期>.md` → 最后用 `link_terms.py --files` **只处理本板块两份文件**补术语链接。
- **程序生成的文件会丢链接**：因此 `link_terms.py` 必须在所有写入完成之后执行，并用 `--dry-run` 验证幂等。此处刻意用 `--files` 局部作用域，避免与 08:30 的 NVDA 日报全站调用并发写同一批文件；知识库新增词条时再由人工跑一次全站补链。

## 8. 休市与数据缺口的处理

| 情形 | 处理 |
|---|---|
| 当天为 NYSE 休市日（见 `code/voo_track.py` 的休市表） | 不生成新日报，汇报中说明跳过原因 |
| 最后一根完整日线 bar 未推进，且非休市 | 仍生成页面，但在 §4 登记「数据源缺口持续」，并列出 `meta` 参考报价及其时点；不把参考报价当作收盘 bar |
| 网络失败 | 用 `--offline` 读本地缓存，并在信息截点注明「缓存数据」与缓存采集时间；缓存缺失则**停止并如实报告**，不编造 |
| 多源冲突 | 并列展示，标注级别与各自时点，不静默取舍 |

> **已知实例（首期 2026-12-02）**：Yahoo 两个主机、3mo/1y 多种 range 均返回 VOO **2026-12-01 日线 bar 的 `close` 为 None**（`volume` 有值、`meta.regularMarketPrice` = 679.33），而 `^GSPC` 同日 bar 完整（7,404.20）。按 §6 第 2、3 条，首期日线 as_of 取 2026-11-30，12-01 的 679.33 只作为「参考报价（非日线 bar）」并列登记，不进入收益、量能与 52 周分位计算。

## 9. 阅读顺序

1. 本页 — 先建立范围、口径与「不做什么」
2. [[voo-product-profile|VOO 标的档案]] — 产品静态事实与官方跟踪效果对照
3. [[learning-route|VOO 学习路线与扩展阅读]] — 按主题补齐机制知识
4. [[00-VOO-Daily|每日跟踪说明与索引]] — 指标怎么算、页面怎么读
5. `daily/voo-<日期>.md` — 逐期事实记录（见 [[00-VOO-Daily|索引]]）

## 10. 免责声明

> 本板块仅为个人学习记录与数据口径练习，不构成投资建议、要约或价格预测。文中所有数值均带时点，请以官方一手来源的最新披露为准。指数基金同样承担[[investment-knowledge-base#系统性风险|市场风险]]，过往表现不预示未来收益；跨境投资另涉汇率、税务与监管风险，决策需独立判断。
