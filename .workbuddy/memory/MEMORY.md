# 项目长期约定 · lowen_web（Quartz 数字花园）

## 总纲与目录
- 两条独立主线：NVDA「宏观因素 + 数据趋势」日报（自动化 `d80b5243-8388-4bce-bdbd-b88ab3e4a073`，工作日 08:30 北京，ACTIVE）、VOO 独立板块（`f891471c-a1e2-47fe-93b4-7bd3646d45eb`，工作日 08:45）。二者不复用行情缓存、状态、评分体系、经验台账。用户 2026-11-24 明确：**不要周报、不要开盘后涨跌预测**，只要大势与波动因素；输出为个人学习记录，**绝不产生买卖指令、不构成投资建议**。旧预测闭环与唯一一期周报已归档。
- 发布层 `content/Investment/{quant,events,daily,sessions,assets,weekly,research,sp500}/` 只放可发布 Markdown；`content/Investment/code/`、`sp500/code/` 放全部程序与本地数据。
- 双重隔离：`.gitignore` 的 `content/**/code/` + `quartz.config.ts` ignorePatterns 的 `**/code/**`；改构建配置后须重新用 globby 验证。
- 本机 Python 3.13.12（managed 路径）无 pandas/numpy/yfinance；程序一律**零第三方依赖**，标准库 urllib 直连 Yahoo chart API。

## 数据卫生铁律
- 口径元数据（财年、EPS 类型、价格时点、量比分母 ADV20、来源级别 A/B/C、采集时间）必须与数值同存；收盘价与盘中快照/占位 bar 不混用；NVDA 财年 1 月底结束（FY2027 ≠ 自然年 2027）。
- 事件须配「影响路径 + 可验证指标」；结论须写「可证伪条件」；多源冲突并列展示、不静默取舍；调查≠违规、表态≠政策、传闻≠公告、声称≠事实；未发生事件不得填真实结果（pending/watching）。
- 事件可预判性：P0 决定性信息非公开 / P1 方向公开时点私有 / P2 官方时点已知 / P3 机制确定。P0 只输出情景清单 + 拒绝押注时点与幅度；先写「严格截断信息集」再写结果，方向/时点/幅度分开评分。
- 板块 beta 残差归因优先于公司层面找理由；|残差| < 2% 视为系统性波动。

## 日报 v2（NVDA）
- 流程：`data_ingest.py` → 联网核验写 `code/data/daily.json`（schema `nvda-lab/daily/v2`）→ `daily_report.py --review` → `daily_report.py --date <DATE>` → `link_terms.py` → `--dry-run` → 验收。**禁止**调用 predict/review/report/run_daily/weekly_report，禁止生成 `weekly/` 或旧格式预测卡。
- `macro_factors` 每条必填 `id/title/fact/impact_path/verify/impact(1-5)/direction(up|down|flat)/probability(0-1)/basis/source_level/url`（可选 source_label）；顶层含 `as_of`（与行情最后完成 bar 一致）、`information_cutoff`（北京时间 + 行情截点说明，**结尾不写句号**，否则渲染出「。；」）、`headline`、`scenarios`、`sources`。A 官方一手 / B 权威媒体 / C 第三方（C 不单独作依据）。
- impact 1=<1%、2=1–2%、3=2–4%、4=4–7%、5=>7%；概率＝「该因素影响方向成立」的把握，**不是股价上涨概率**；数据侧概率＝5 年历史条件基础率，须同屏给无条件基础率与样本量，样本 <30 或 |差值|<3pp 判 flat 降级。
- **最易错的硬约束**：当前条件未成立的数据因素贡献必须为 0（`contribution()` 已实现）。合力 = Σ(impact × 方向符号 × probability)；中枢 = 现价 × (1 + clamp(合力/24,±1) × 0.5 × σ_h)，σ_h = RV20/√(252/h)；**幅度只由波动率决定**。RV20 受极端日推高时并列展示去极值 RV20。50% 区间 z=0.674，约一半概率落在区间外，不是目标价承诺。
- 总结句由 `build_summary` 数据驱动生成（因为【主导因素+三字段】→ 合力 → 所以中枢/区间 → 依据【样本量+来源级别+行情窗口】→ 可证伪条件），**禁止硬编码某天数值**；日报开头必须有「今日总结」。
- 冻结：`code/state/daily/<date>.json`（含 factors_sha256/summary_sha256，同日期拒绝重写、**永不回改**）；回看只追加到 `code/data/daily_reviews.json`（5/20 交易日窗口）；作废版本移入 `state/daily-superseded/`。程序生成 `daily/<date>.md` 与 `daily/factor-experience.md` 会丢链接，故所有写入完成后必须跑 `link_terms.py`。
- 验收：基线 `code/_verify_daily.py`（硬编码 11-24，已知局限）+ `code/_verify_today.py --date <date>`（日期参数化、零依赖只读，须对全部历史日期回归）。**验收脚本自身也不得硬编码某天**；首期 11-24 无「行情 as_of」标记须兼容；休市/半日市使 as_of 落后报告日属正常口径。
- 每轮必做：`read_lessons_or_die()` 复核 `sessions/lessons.md` 的 **6 条 ACTIVE 规则**（含 L-001/L-003 的 `overrides=`）与 `state/predictions/2026-11-10.json` 的 `active_rules` 集合一致；不一致立即停止、不改规则。

## 术语知识库与链接
- `investment-knowledge-base.md` 是全站唯一术语源，**13 类 211 条**（2026-12-03），必须发布；新增词条用 `### 词条名` + `**别名**：...` 两行并重建顶部快速索引。链接形式 `[[investment-knowledge-base#<标题原文>|<原文>]]`，**anchor 直接写标题原文**（github-slugger 自动对齐），表格内 alias 分隔符用 `\|`。
- `code/link_terms.py` 幂等（默认每文件每术语仅首次出现加链接；`--unlink/--all/--scope all/--files/--dry-run`），作用域默认 `Investment/` + `Finance/`。别名避免过泛词（「波动」「分布」「融资」「风控」「配置」「收益率」曾误链）。`RULE_ROW_RE` 整行豁免 `- [L-xxx]` 规则行：**禁止链接脚本改写程序按字面解析的语法标记**（曾因 `status` 别名导致只读到 5/6 条 ACTIVE）。VOO 日常自动化只用 `--files` 局部补链，避免与 08:30 全站调用并发写同一批文件。

## 方法论与专题页
- 回测是证据不是开仓许可：walk-forward + purge/embargo + 交易成本 + Deflated Sharpe / PBO；实测 **DSR 0.566 不显著，未找到可执行策略**。`strategy/earnings-drift-strategy.md` 8 次财报实测是「跟随巨轮」直觉的反证。
- 持仓框架 `strategy/position-decision-framework.md` + `code/position_decision.py`：核心恒等式 `Π_add − Π_hold = m(PT − Pa)`，P0 被消去 → 补仓与历史成本无关；七层过滤器 L0 生存 → L7 事前规则事后评分。**凯利公式未扣成本**，含成本保本胜率不可直接代入 `f*`；Vanguard「一次性约 2/3 胜出」仅适用股债组合，不外推单一个股。框架不针对个股、不产生买卖指令。
- 行为金融 `strategy/why-retail-overtrade.md`：`T*=(σ/μ_net)²`，μ=0.16%/日、σ=1.15%/日 → 51.66 日，含 c=0.05% → 109 日；该组为教学示意（隐含 Sharpe≈2.2）不得当可实现收益；跨领域证据须标为机制类比。`strategy/trading-system-feasibility.md`：先定义 → 生存约束 → 优化；`0.95¹⁰=0.5987`、回本需 +67.02%；「保证正收益」为 C 级无验证主张，须与 DSR 0.566 对照。
- 预测学习闭环（已归档，仅作验收依据）：流程 **复盘 → 确认/升级经验 → 预测 → 报告**；`lessons.md` 规则行 `- [L-0xx] ... | tilt=方向:权重 | [overrides=倾斜名] | status=active`，取代预注册倾斜必须用 `overrides=` 不能叠加；候选样本 <30 不得升级；冻结后永不回改，只在 outcome/scores/attribution 追加（多分类 Brier、有序 RPS、80% 区间、方向命中）。

## VOO 项目
- 独立内容板块 + 每交易日自动化 + **仅 VOO 产品本体**（不做指数估值/同类对标/实操税务/涨跌预测）。A 级官方口径：Vanguard S&P 500 ETF（NYSE Arca），完全复制、费率 0.03%/年、季度派息、2010-09-07 成立。
- 每日文件必须 `voo-<日期>.md`，避开 NVDA `daily/<日期>.md` 在 `markdownLinkResolution:"shortest"` 下的同名歧义。
- **日度 TE/TD 不可得**（`^GSPC` 价格指数不含股息、官方 NAV 总回报仅月末/季末）；每日只做「价格层同步性异常筛查」，禁止表述为跟踪误差。TD=单期差、TE=std(TD)，低费率≠低 TE。只认 `close` 非 None 的完整 bar；`meta.regularMarketPrice` 仅登记、永不并入收益/量能/52 周分位；除息跳空非亏损；官方 NAV/折溢价未接入即留空。
- 程序 `voo_track.py`（`--self-test` 26/26、`--dry-run`、`--offline`、`--force` 移旧版入 `data/superseded/`）、`_verify_voo.py --all`（不硬编码日期、全历史回归）；快照冻结 `code/data/snapshot/<date>.json` 含 sha256，同日拒绝重写。
