---
title: NVDA 盘前预测台账与复盘
tags: [investment, nvda, session, prediction, review]
---

# NVDA 盘前预测台账与复盘

> **铁律**：预测在开[[investment-knowledge-base#盘前盘后交易|盘前]][[investment-knowledge-base#预测冻结|冻结]]，收盘后只追加结果，**永不回改**。
> 每次预测前必须阅读 [[lessons]]；本台账由 `review.py` 从 `code/state/predictions/*.json` 自动重建，请勿手工改动表格。
> 数字归本页，**新闻与事件层的定性归因**归 [[review-notes]]，可复用规则归 [[lessons]]。
> 评分：[[investment-knowledge-base#Brier 分数|多分类 Brier]]、`RPS`（有序）、方向命中、[[investment-knowledge-base#预测区间|80% 区间]]覆盖、[[investment-knowledge-base#期望值|期望收益]]绝对误差；均为[[investment-knowledge-base#严格适当评分规则|严格适当评分规则]]，0 分最差、100 分最好。

## 记分板

| 指标 | 数值 | 读法 |
|---|---|---|
| 累计预测 / 已复盘 | 2 / 2 | 样本 <30 时任何[[investment-knowledge-base#方向命中率\|胜率]]都不具统计意义 |
| 方向命中率 | 100.0% | 50% 是抛硬币基准 |
| 平均 Brier | 0.231 | 越低越好；0.25 为「永远五五开」参照 |
| 平均 [[investment-knowledge-base#RPS\|RPS]] | 0.062 | 越低越好；惩罚「错得远」 |
| 80% 区间覆盖率 | 100.0% | 长期应接近 80%，明显偏低=[[investment-knowledge-base#过度自信\|过度自信]] |
| 「[[investment-knowledge-base#日内收益\|开盘后视角]]」命中率 | 100.0% | 隐含 open→close 方向是否对，检验缺口延续/反转判断 |
| 平均综合得分 | 88.3 | [[investment-knowledge-base#校准\|校准]] + [[investment-knowledge-base#分辨力\|分辨力]]，不是收益率 |

## 台账

| 交易日 | 状态 | 预测方向 | 最大桶 | 实际 | 方向 | Brier | RPS | 得分 | 归档卡片 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-11-06 | reviewed | 涨 (70%) | surge | +2.78% | ✓ | 0.352 | 0.079 | 83 (A) | [[2026-11-06-preopen]] |
| 2026-11-09 | reviewed | 跌 (11%) | crash | -4.27% | ✓ | 0.110 | 0.045 | 94 (A) | [[2026-11-09-preopen]] |

---

## 逐日复盘（由程序追加，含误差归因）

### 2026-11-06

**预测**（冻结于 2026-11-06T10:01:57+00:00，基准 2026-11-05 收盘 $181.60）：crash 8.4% / down 11.0% / flat 21.3% / up 27.0% / surge 32.4%

P(涨) 70.0%、E[r] +1.52%、80% 区间 [-3% ~ -1%] 至 [≥ +3%]；隐含 open→close -1.38%；[[investment-knowledge-base#条件频率|匹配样本]] n=143；已读 [[lessons]] sha256 `1339d614b6fa8f23…`。

[[investment-knowledge-base#倾斜|倾斜]]：`trend_below_200dma`(down,0.12)、`rsi_oversold`(up,0.08)、`positive_overnight_gap`(down,0.14)、`scheduled_macro_event`(widen,0.12)、`sector_beta_spillover`(up,0.16)、`lesson:L-004`(down,0.08)、`lesson:L-005`(flat,0.04)、`lesson:L-006`(widen,0.06)

**结果**：收 $186.64，收盘对收盘 **+2.78%**（up）；[[investment-knowledge-base#开盘缺口|开盘缺口]] +5.23%、日内 open→close -2.33%；[[investment-knowledge-base#费城半导体指数|费半]]当日 +4.21%。

**评分**：方向 命中 ｜ 「开盘后视角」命中 ｜ Brier 0.352 ｜ RPS 0.079 ｜ 80% 区间 覆盖 ｜ E[r] 误差 1.25pp ｜ 综合 **83（A）**。

**误差归因**：
- 主要由[[investment-knowledge-base#Beta|板块 beta]] 驱动：费半 +4.21% × beta 0.67 = +2.84%，[[investment-knowledge-base#残差|残差]] -0.06%
- 正缺口 +5.23% 后日内翻绿（open→close -2.33%）→ 开盘反转假设成立
- 当日[[investment-knowledge-base#计划内事件|计划内事件]]：10 月[[investment-knowledge-base#非农就业报告|非农就业报告]]（美东 08:30，开盘前 60 分钟）、NVIDIA 拟改造 Brightspeed 电信旧楼，构建约 1GW 分布式『推理网络』、得州候任州长[[investment-knowledge-base#数据中心|数据中心]]政策[[investment-knowledge-base#口径元数据|口径]]澄清：不叫停已获许可/在建项目、特朗普『100% 支持 AI』与哈塞特数据中心表态（行政分支政策催化）、美股常规交易（盘前 NVDA 反弹约 +2.4%~+3.85%）、谷歌宣布 170 亿美元怀俄明数据中心（电费 100% 自担）

**沉淀到 [[lessons]] 的候选经验**：
- 当费半出现 >3% 的系统性波动时，板块 beta 应优先于个股技术信号（建议 tilt `follow_sox:0.2`，待确认后升级为 ACTIVE）

### 2026-11-09

**预测**（冻结于 2026-11-09T12:45:27+00:00，基准 2026-11-06 收盘 $186.64）：crash 60.9% / down 24.5% / flat 6.7% / up 3.6% / surge 4.2%

P(涨) 11.2%、E[r] -3.25%、80% 区间 [≤ -3%] 至 [-1% ~ +1%]；隐含 open→close +2.59%；匹配样本 n=24；已读 [[lessons]] sha256 `a2e668612b84b8f1…`。

倾斜：`trend_below_200dma`(down,0.12)、`sector_beta_spillover`(down,0.16)、`lesson:L-004`(down,0.08)、`lesson:L-005`(flat,0.04)、`lesson:L-006`(widen,0.06)

**结果**：收 $178.67，收盘对收盘 **-4.27%**（crash）；开盘缺口 -7.27%、日内 open→close +3.24%；费半当日 +6.85%。

**评分**：方向 命中 ｜ 「开盘后视角」命中 ｜ Brier 0.110 ｜ RPS 0.045 ｜ 80% 区间 覆盖 ｜ E[r] 误差 1.02pp ｜ 综合 **94（A）**。

**误差归因**：
- 个股特异收益 -8.89%（已剔除 beta×费半 +4.62%），主导当日误差
- 负缺口 -7.27% 后日内收复（open→close +3.24%）→ 下跌缺口的不对称反转
- 当日计划内事件：NVDA 与黄仁勋遭[[investment-knowledge-base#股票与股权|股东]]集体诉讼（11-09 收盘 5 分钟后，加州圣何塞联邦法院）、微软缩减 neocloud 合作名单、未续签甲骨文 AI 算力租赁协议、特朗普确认 FBI 介入调查并公开为黄仁勋背书（事件延伸至行政/国安层）、美伊局势缓和、油价大跌（11-09 大盘全面反弹的主因）、美股常规交易：费半 +6.85% 板块极端日，NVDA 逆势 −4.27%（个股特异治理风险）、黄仁勋退出本周两场科技活动（Anthropic CEO 论坛、ElevenLabs AI 峰会）

**沉淀到 [[lessons]] 的候选经验**：
- 匹配样本不足 30 时应降低倾斜权重、以[[investment-knowledge-base#基准率|无条件基准率]]为主（建议 tilt `flat:0.08`，待确认后升级为 ACTIVE）

> 本页为概率校准练习记录，不构成投资建议、不含任何交易指令。
