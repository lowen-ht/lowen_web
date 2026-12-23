---
title: 如何阅读 NVDA 每日盘前简报
tags: [investment, nvda, guide, quant, calibration, daily]
---

# 如何阅读 NVDA 每日盘前简报

> 本文是**阅读说明**，不是研究结论。全篇用 2026-11-06 ~ 11-10 的真实记录做例子，所有数字都来自本仓库已[[investment-knowledge-base#预测冻结|冻结]]的预测与已收盘行情，可逐项复核。
> **全部内容为个人[[investment-knowledge-base#校准|概率校准]]学习记录**，不构成投资建议、要约或价格预测，不含任何买卖指令。

## 0. 先记住一句话

这套系统**不预测「明天涨到多少钱」**。它每天开[[investment-knowledge-base#盘前盘后交易|盘前]]只做一件事：把「今天会涨还是会跌、幅度多大」写成 **五个区间的概率**；收盘后用真实结果给这份概率打分。长期目标是让自己口中的「大概率 / 小概率」越来越接近真实频率，而不是找出能赚钱的信号。

由此推出三条读法：

- 看到 `P(涨) 61.8%`，不要读成「今天会涨 61.8%」，更不是涨幅；
- 看到 `综合 93.8 分`，不要读成「这次判断很英明」，它只说明概率分配得好；
- 任何一节都不产生交易指令。项目内的[[investment-knowledge-base#回测|回测]]结论是 **[[investment-knowledge-base#DSR|DSR]] 0.566、不显著，未找到可执行策略**。

## 1. 文件地图

| 文件 / 目录 | 谁生成的 | 回答什么问题 | 能否改动 |
|---|---|---|---|
| `daily/<日期>.md` | `report.py` 每日重建，自动化追加 §9 | 今天的全貌：速览、信号面板、预测、事件、待验证清单 | 程序可重建；§9 为当日人工追加 |
| `sessions/cards/<日期>-preopen.md` | `predict.py` 冻结时生成 | 开盘前**当时写下的概率原文**（凭证） | **冻结后永不回改** |
| `sessions/prediction-log.md` | `review.py` 从 JSON 重建 | 数字台账：每次预测得几分、误差归因 | 程序重建，勿手工改表格 |
| `sessions/review-notes.md` | 每日人工追加 | 新闻与事件层的定性归因 | 按日追加，不覆盖 |
| `sessions/lessons.md` | `review.py` 追加候选 + 人工裁决 | 哪些经验已确认可复用 | 候选须人工裁决才变 ACTIVE |
| `events/nvda-event-calendar.md` | `report.py` 重建 | 未来节点 + 已发生结论 | 程序重建 |
| `investment-knowledge-base.md` | 人工维护 | 全站唯一术语源；正文名词自动链到这里 | 勿改已有词条定义 |
| `code/` 下全部内容 | 各程序 | 程序、行情缓存、冻结 JSON | Git 与 Quartz 双重隔离，不入库、不发布 |

**隔离的意义**：`code/` 里的 `state/predictions/*.json` 是不可篡改的原始凭证，发布层的表格只是它的一种呈现。因此「改文档」永远不能改变「当时写了什么」。

## 2. 简报各节在做什么

| 节 | 标题 | 一句话职责 |
|---|---|---|
| §0 | 今日速览 | 开盘前 30 秒能读完的结论、理由与对照清单（2026-11-11 起加入） |
| §1 | 量化信号面板 | 截至**上一收盘**的技术与估值状态，不含盘前实时数据 |
| §2 | 历史[[investment-knowledge-base#基准率\|基准率]] | 本标的自身在相似条件下的真实频率，作为概率起点 |
| §3 | 回测纪律 | 说明「为什么漂亮的回测不等于能交易」 |
| §4 | 今日盘前预测 | 指向冻结卡片，摘要[[investment-knowledge-base#概率分布\|五档概率]]与[[investment-knowledge-base#日内收益\|开盘后视角]] |
| §5 | 预测校准记分板 | 累计复盘的平均表现；样本 <30 时不解读[[investment-knowledge-base#方向命中率\|胜率]] |
| §6 | 事件跟踪 | 带「影响路径 + [[investment-knowledge-base#可证伪条件\|可验证指标]]」的事件，只用于加宽幅度 |
| §7 | 今日待验证清单 | 收盘后逐项打勾的观察点 |
| §8 | [[investment-knowledge-base#数据溯源\|数据溯源]] | 取数模式、时间、[[investment-knowledge-base#OHLCV\|日线]]条数与来源局限 |
| §9 | 今日信息更新 | 当日联网检索的自然语言层：盘前快照、要点、[[investment-knowledge-base#情景树\|情景分支]]、证伪条件 |

**顺序为何不能换**：每天必须先「复盘上一次 → 确认经验 → 才准出本次预测」。若允许先看到昨天的答案再定规则，就等于用未来信息修改过去。`predict.py` 会强制先读 `lessons.md`，读不到就拒绝出预测，并把该文件的 sha256 写进预测记录。

## 3. 被预测的对象：三种「涨跌」不是一回事

设 `C0` = 前一交易日收盘、`O` = 今日开盘、`C` = 今日收盘：

| [[investment-knowledge-base#口径元数据\|口径]] | 公式 | 11-09 实例 |
|---|---|---|
| 收盘对收盘 cc（**评分目标**） | `C / C0 − 1` | 178.67 / 186.64 − 1 = **−4.27%** |
| [[investment-knowledge-base#开盘缺口\|开盘缺口]] gap | `O / C0 − 1` | 173.07 / 186.64 − 1 = **−7.27%** |
| 日内 open→close oc | `C / O − 1` | 178.67 / 173.07 − 1 = **+3.24%** |

严格关系是 `(1+gap)(1+oc) − 1 = cc`。所以「开盘后明明在涨，为什么算跌」并不矛盾：低开 7.27% 后只收复了 3.24%，全天仍跌 4.27%。

**隐含 open→close** 是本项目特别加的一列：`E[r] − 盘前代理缺口`。例如 11-10 的 `+0.86% − (+2.12%) = −1.26%`，含义是「盘前已高开约 2%，模型认为开盘后倾向于回吐」。缺口在开盘前就已知道，因此**真正被预测的其实是日内漂移**。

## 4. 指标词典

### 4.1 输入层（盘前，`code/data/premarket.json`）

| 字段 | 含义 | 11-10 实例 |
|---|---|---|
| `reference_close` / `reference_date` | 已收盘的基准价与日期 | 178.67 / 2026-11-09 |
| `price` / `pct_change` | 盘前延时报价及其相对基准的涨幅 | 182.46 / +2.12% |
| `quote_range_pct` | 多来源观测带，避免把单一快照当事实 | +1.8% ~ +2.2% |
| `gap_used_for_matching` | 盘前涨幅作为**正式开盘缺口的代理**，用于匹配历史样本 | +2.12%（代理有噪声，偏离 >1pp 需记录） |
| `sector_direction` | 半导体同业盘前方向：1 涨 / −1 跌 / 0 不明 | 0（两个 B 级来源方向互斥 → 不借板块选边） |
| `scheduled_event_today` | 开盘前是否有计划内重大数据 | true（10 月 [[investment-knowledge-base#CPI\|CPI]]，北京时间 21:30） |
| `scheduled_event_consensus` | **预期值，不是实际结果** | 整体环比 0.2%~0.3%、核心 0.16%~0.2% |
| `atm_iv` | 平值[[investment-knowledge-base#隐含波动率\|期权隐含波动率]] | `null`（无可靠[[investment-knowledge-base#期权\|期权]]链数据，禁止用 C 级数值代填） |
| `source_level` | [[investment-knowledge-base#来源分级\|来源分级]] | A 官方一手 / B 权威媒体与卖方转述 / C 第三方数据站（须交叉验证） |

**数据卫生铁律**：收盘价与盘中快照不可混用；多源冲突并列展示、不静默取舍；拿不到就写 `null` 并在 `note` 说明，绝不编造。11-10 的 [[investment-knowledge-base#VIX|VIX]] 19.92 是 **11-09 收盘值**，不是 11-10 盘前值。

### 4.2 输出层（冻结预测）

| 指标 | 定义 | 11-10 实例与读法 |
|---|---|---|
| 五档概率 | `≤−3%` / `−3%~−1%` / `−1%~+1%` / `+1%~+3%` / `≥+3%`，和为 1 | 12.6 / 14.0 / 23.2 / 24.5 / 25.7% |
| `p_up` | `P(up)+P(surge)+0.5·P(flat)` | 61.8%，方向权重略偏涨 |
| `expected_return` E[r] | 五档代表点 −5/−2/0/+2/+5% 按概率加权 | +0.86% |
| `modal_bucket` | 概率最高的档 | `surge`（≥+3%） |
| `confidence_max_bucket_prob` | 最大桶概率；>45% 触发[[investment-knowledge-base#过度自信\|过度自信]]告警 | 25.7%，分布很平 |
| `interval_80pct` | 累积概率去掉左右各 10% 后的档位范围 | 覆盖全部五档 = 事件日主动加宽 |
| `implied_open_to_close` | `E[r] − gap` | −1.26%，开盘后倾向回吐 |
| `base_rate.n_matched` | 相似历史日数量 | n=142（总历史 1044） |
| `tilts_applied` | 对基准率的固定小权重调整 | 7 条（[[investment-knowledge-base#预注册\|预注册]] 4 + ACTIVE 经验规则 3） |
| `content_sha256` | 冻结内容的哈希 | 复盘只追加 `outcome`/`scores`，哈希必须保持不变 |

**[[investment-knowledge-base#倾斜|倾斜]]（tilt）怎么来的**：先把[[investment-knowledge-base#条件频率|历史频率]]取对数赔率，再把每条倾斜按方向加成，最后 softmax 归一化。倾斜是**预先注册、权重固定**的，不会按最近几天的结果自动拟合；经验规则若取代某条预注册倾斜，必须写 `overrides=<倾斜名>`，否则会重复计权。`sector_direction=0` 时 `follow_sox` 权重归零——这是显式的输入变化，不是程序故障。

### 4.3 评分层（收盘后，`review.py`）

| 指标 | 公式 | 读法 |
|---|---|---|
| 方向命中 | `P(涨)≥0.5` 与 cc 符号是否一致（0/1） | 最粗；50% 即抛硬币基准 |
| Brier | `Σ(p_k − o_k)² / 2`，`o` 为实际档的 0/1 向量 | 越小越好；0 为满分，0.25 约为「永远五五开」参照 |
| [[investment-knowledge-base#RPS\|RPS]] | `Σ(累积预测 − 累积实际)² / (5−1)` | 越小越好；**把档位顺序计入**，猜大涨却暴跌比猜小跌错得更重 |
| [[investment-knowledge-base#预测区间\|80% 区间]]覆盖 | 实际档是否落在区间内 | 长期应接近 80%；明显偏低＝过度自信 |
| `central_abs_error` | `abs(E[r] − 实际 cc)` | 中心估计偏了多少个[[investment-knowledge-base#基点\|百分点]] |
| 开盘后视角命中 | 隐含 oc 与真实 oc 符号是否一致 | 检验「缺口延续 vs 开盘反转」判断 |
| `composite_score` | `100 × (1 − (0.4·Brier + 0.4·RPS + 0.2·方向错误))` | 综合校准与[[investment-knowledge-base#分辨力\|分辨力]]，**不是收益率**；≥80 为 A |

这些是**[[investment-knowledge-base#严格适当评分规则|严格适当评分规则]]**：只有如实报告自己的真实概率，长期期望得分才最优；事后把概率往结果上靠不会得到好处。

### 4.4 归因层

| 指标 | 公式 | 11-09 实例 |
|---|---|---|
| [[investment-knowledge-base#费城半导体指数\|费半]]收益 | SOX [[investment-knowledge-base#指数\|指数]]当日 cc | +6.85%（收 10033.93） |
| `beta_sox_60d` | NVDA 对费半的 60 日[[investment-knowledge-base#线性回归\|回归]]斜率 | 0.673（**预测冻结时**的值） |
| 板块应带来 | `beta × 费半收益` | +4.62% |
| [[investment-knowledge-base#残差\|残差]] | `NVDA 实际 cc − 板块应带来` | −4.27% − (+4.62%) = **−8.89%** |
| 判定 | `abs(残差) > 2%` → 个股特异主导 | 是；[[investment-knowledge-base#Beta\|板块 beta]] 归因当天完全失效 |

⚠️ **一个容易踩的坑**：11-10 简报 §1 面板显示 `beta vs SOX (60d) = 0.57`，而 11-09 复盘用的是 0.673。两者不矛盾——面板是**最新收盘**重算的，复盘用的是**当时预测冻结时的 `signal_snapshot`**（11-06 收盘重算）。口径元数据必须与时点一起读。

### 4.5 §1 面板常见指标

| 指标 | 含义 | 11-10 面板值 |
|---|---|---|
| [[investment-knowledge-base#简单移动平均线\|SMA20]] / 50 / 200 | 20/50/200 日简单移动均价 | 209.16 / 219.04 / 204.63 |
| 价格相对 200 日线 | `收盘 / SMA200 − 1` | −12.69%（趋势项据此判为偏空） |
| [[investment-knowledge-base#RSI\|RSI(14)]] Wilder | 14 日[[investment-knowledge-base#超额收益\|相对强弱]]，<30 常称超卖 | 27.4（触发超卖倾斜） |
| [[investment-knowledge-base#MACD\|MACD 柱]] (12,26,9) | 快慢均线差的变化 | −3.628 |
| [[investment-knowledge-base#布林带\|布林带 z-score]] (20,2) | 价格偏离 20 日均线多少个[[investment-knowledge-base#标准差与方差\|标准差]] | −2.27 |
| [[investment-knowledge-base#ATR\|ATR(14)]] 占价格 | 平均真实波幅 / 价格 | 4.69% |
| [[investment-knowledge-base#已实现波动率\|已实现波动率]] 20d [[investment-knowledge-base#年化\|年化]] | 20 日收益标准差 × √252 | 49.2% |
| VIX | 标普 500 期权隐含波动率指数 | 19.92（11-09 收盘） |
| [[investment-knowledge-base#量比\|量比]] / [[investment-knowledge-base#ADV20\|ADV20]] | 当日成交量 ÷ 前 20 日均量 | 3.901x / 117.7M 股 |
| [[investment-knowledge-base#52 周分位\|52 周分位]] / 距高点 | 当前价在近一年区间的位置 | 18.2% / −26.59% |
| [[investment-knowledge-base#市盈率\|P/E]]（[[investment-knowledge-base#TTM\|TTM]] / [[investment-knowledge-base#财年\|FY2027]] / FY2028） | 以同一收盘价为分子的市盈率 | 22.1x / 19.2x / 11.2x |

**口径提醒**：NVDA 财年在 1 月底结束，**FY2027 ≠ 自然年 2027**；P/E 分子一律用 `panel.as_of` 的收盘价；[[investment-knowledge-base#每股收益|EPS]] 类型（GAAP / 调整后）必须与数值一起记录。

### 4.6 纪律层术语

| 词 | 含义 |
|---|---|
| 冻结 | 开盘前写入一次，附 UTC 时间与内容 sha256；收盘后只追加结果 |
| ACTIVE 规则 | `lessons.md` 中 `status=active` 且带 `tilt=` 的行，`predict.py` 只读这些 |
| 候选经验 | `status=candidate`，须人工确认才升级；不成立则归档并写明理由，不直接删除 |
| `overrides=` | 经验规则**取代**某预注册倾斜，避免重复计权 |
| n < 30 | 样本不足时命中率、胜率、Sharpe 一律不得用于改规则（L-005） |
| A / B / C 级 | 官方一手 / 权威媒体与卖方转述 / 第三方数据站（需交叉验证） |
| 可证伪条件 | 明确写出「出现什么就说明今天的判断错了」，避免事后合理化 |

## 5. 用 11-09 完整走一遍

### 5.1 开盘前（冻结，不得回改）

- 基准：11-06 收 **$186.64**；盘前代理缺口 **−5.84%**。
- 冻结分布：`crash 60.95% / down 24.52% / flat 6.71% / up 3.58% / surge 4.25%`。
- 派生量：`P(涨) 11.18%`、`E[r] −3.254%`、80% 区间 `[≤−3%] ~ [−1%~+1%]`、隐含 open→close **+2.586%**（预期低开后日内收复）。
- 匹配样本 n=24、缺口带 `big`；已读 `lessons.md` 并把其 sha256 写入记录。

### 5.2 收盘后（真实 OHLCV）

开 173.07 / 高 179.92 / 低 170.24 / 收 **178.67** / 量 4.591 亿股。
`gap −7.27%`、`oc +3.24%`、`cc −4.27%` → 落在 **`crash`** 档。
同日费半 **+6.85%**，NVDA 是该指数唯一收跌成分股。

### 5.3 打分（可手算复核）

实际档为 crash，故 `o = (1,0,0,0,0)`：

```
Brier = [(0.6095−1)² + 0.2452² + 0.0671² + 0.0358² + 0.0425²] / 2
      = [0.15249 + 0.06012 + 0.00450 + 0.00128 + 0.00181] / 2
      = 0.22020 / 2 = 0.1101
```

RPS 用累积差（前 4 档）：

```
累积预测 0.6095 / 0.8547 / 0.9218 / 0.9576
累积实际 1.0000 / 1.0000 / 1.0000 / 1.0000
平方差和 0.15249 + 0.02111 + 0.00612 + 0.00180 = 0.18152
RPS = 0.18152 / 4 = 0.0454
```

方向命中（预测跌、实际跌）、开盘后视角命中（隐含 +2.586%、实际 +3.24%）、80% 区间覆盖、`E[r]` 误差 1.02pp。

```
综合 = 100 × (1 − (0.4×0.1101 + 0.4×0.0454 + 0.2×0)) = 93.8 → A
```

### 5.4 归因（最重要的一步）

费半 +6.85% × beta 0.673 = **+4.62%**，而 NVDA 实际 **−4.27%**，残差 **−8.89%**，远超 2% 阈值。结论：**这一天板块解释不了，是 NVDA 自己的治理 / 国安风险主导**。同时「负缺口 −7.27% 后日内收复 +3.24%」符合下跌缺口的不对称反转。

### 5.5 经验裁决（必须留痕）

- 结果命中，但 **L-001 是「对结果、错机制」**：它因盘前板块读数偏弱给出 down，而真实驱动是[[investment-knowledge-base#特质风险|个股特异风险]]。高分不能当作该规则有效的证据。
- L-006「最大桶 >45% → 过度自信」在本轮是**假阳性**：60.95% 的最大桶反而拿到了最佳成绩。其语义应是「检查是否漏了风险」，不是「分布必然过窄」。
- 候选 `L-C20261106-1`（费半 >3% → 板块 beta 优先）在 11-09 满足阈值却机制完全失效，构成**直接反证**。
- 累计实盘样本 n=2 < 30，按 L-005 全部候选维持 `status=candidate`，不升级、不删除，理由写入归档区。

## 6. 六个常见误读

1. **`P(涨) 61.8%` ≠ 会涨 61.8%**：它是五档概率的方向权重，且含 `flat` 的一半。
2. **得分高 ≠ 理由对**：11-09 是「方向对、机制错」的典型；复盘必须同时看归因。
3. **80% 区间覆盖全部五档 ≠ 模型厉害**：那是事件日主动加宽，分辨力被压低，收盘后须看 Brier / RPS。
4. **胜率 100% ≠ 有预测能力**：累计仅 2 次复盘，样本 <30 时任何胜率都不具统计意义。
5. **新闻 ≠ 原因**：11-09 [[investment-knowledge-base#股票与股权|股东]]集体诉讼在收盘 5 分钟后提交，不能解释当日盘中下跌；媒体归因也不等于因果实证。
6. **回测好 ≠ 可执行**：§3 的 DSR 0.566 未达 0.95 显著性门槛，站内 8 次[[investment-knowledge-base#财报|财报]]实测中 naive 信号一次未触发、多数反转。回测是证据，不是开仓许可。

## 7. 建议的阅读顺序

| 场景 | 读什么 | 用时 |
|---|---|---|
| 开盘前快速对齐 | `daily/<日期>.md` 的 **§0 今日速览**：一句话结论、关键数字、三条理由、开盘对照表 | 30 秒 |
| 收盘后核对 | §0 的对照表 + §7 待验证清单 + 次日 §5 记分板 | 3 分钟 |
| 想搞懂某次为什么对/错 | `prediction-log.md` 该日段（数字）+ `review-notes.md` 该日段（定性）+ `lessons.md`（规则裁决） | 10 分钟 |
| 遇到不认识的名词 | 直接点正文中的 wikilink，跳到 `investment-knowledge-base.md` 对应词条 | 随时 |

## 8. 方法论出处（延伸阅读）

以下为本板块所依据的经典文献与项目内已引用来源，供查证；卷期页码以原刊为准。

**概率评分与校准**
- Glenn W. Brier (1950), *Verification of Forecasts Expressed in Terms of Probability*, Monthly Weather Review — [[investment-knowledge-base#Brier 分数|Brier 分数]]原始论文。
- Edward S. Epstein (1969), *A Scoring System for Probability Forecasts of Ranked Categories*, Journal of Applied Meteorology — 有序 RPS 的来源。
- Allan H. Murphy (1973), 关于概率评分的校准 / 分辨力 / 不确定性分解 — 「校准」与「分辨力」概念的来源。
- Tilmann Gneiting & Adrian E. Raftery (2007), *Strictly Proper Scoring Rules, Prediction, and Estimation*, Journal of the American Statistical Association — 严格适当评分规则的现代综述。
- Philip E. Tetlock & Dan Gardner, *Superforecasting*（《超预测》）— 以 Brier 分数持续打分来训练判断力的思想背景。

**信号与行为金融**
- Jegadeesh & Titman (1993), *Returns to Buying Winners and Selling Losers*, Journal of Finance — [[investment-knowledge-base#动量|动量]] / 趋势项依据。
- J. Welles Wilder (1978), *New Concepts in Technical Trading Systems* — RSI、ATR 原始定义。
- Berkman, Koch, Tuttle & Zhang (2012), *Paying Attention: Overnight Returns and the Hidden Cost of Buying at the Open*, JFQA 47(4): 715–741 — 隔夜正收益后日内反转、集中于高散户关注度股票。⚠️ 项目 `config.json` 里简写为「Berkman et al. (2012) opening reversal」；另有 Aboody, Even-Tov, Lehavy & Trueman (2018), *Overnight Returns and Firm-Specific Investor Sentiment*（JFQA），是**另一篇**，勿混用。
- Gao, Han, Li & Zhou (2018), *Market Intraday Momentum*, Journal of Financial Economics — 首 30 分钟动量延续的对照假设。
- Moreira & Muir (2017), *Volatility-Managed Portfolios*, Journal of Finance — 高波动时降低暴露。
- Bailey & López de Prado, *The Deflated Sharpe Ratio* (2014) 与 [[investment-knowledge-base#PBO|PBO]] 相关方法 — §3 显著性与[[investment-knowledge-base#过拟合|过拟合]]检验依据。
- Cboe VIX 与期权隐含波动率说明文档 — 「IV 定价的是幅度而非方向」这一处理依据。

**项目内**
- [[00-Session-Lab]] — 四条铁律与闭环流程
- [[nvda-quant-signals]] / [[nvda-signal-dictionary]] — 信号定义与速查
- [[nvda-backtest-discipline]] — walk-forward、purge/embargo、DSR / PBO 实测
- [[nvda-quant-data-sources]] — 数据源与口径差异
- [[investment-knowledge-base]] — 全站术语解释

---

> **免责声明**：本页为阅读说明与概率校准学习记录，不构成投资建议、要约或价格预测；不含任何买卖指令。历史结论保留以便事后校验，禁止事后合理化。
