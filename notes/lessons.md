# 迭代经验

## 2026-12-04
- **数据诊断**：确认七份原表的编码/分隔（entity_crosswalk 用 UTF-8+逗号，其余三 CSV 用 GB18030+分号，
  三 Excel 前 2 行为说明行、第 3 行列名、第 1 列无名序号）；金额单位不一致（batch_1=万元、batch_2=元）；
  小数分隔符不一致（CSV 用逗号、Excel 用点）；业务 ID 列名带 BOM（U+FEFF）+ 零宽字符（U+200B）；
  全部含 export_batch_note 附列需剔除。以上为清洗方案的直接依据。

- **pandas 3.x API 变更（踩坑）**：`DataFrame.applymap` 已在 pandas 3.x 移除，报
  `AttributeError: 'DataFrame' object has no attribute 'applymap'`，改用 `DataFrame.map` 即可。
  本项目后续逐表清洗统一用 `df.map(func)` 做逐元素转换。

## 第 2 小题 · 第一步 清洗企业登记表（enterprise_registry.csv）
- 读入 GB18030+分号，1085 行 × 11 列；`registry_record_id` 列名带 BOM+零宽，已清理；剔除 `export_batch_note`。
- 日期列（established_date/exit_date/published_date/code_reference_date）均为标准 `YYYY-MM-DD`，无脏日期、无全角、无缺失标记、无重复表头/汇总行。
- **特殊规则命中 3 条**：公布日期早于成立日期 → 公布日期记缺失，涉及 `REG-E000934-2`、`REG-E000559-1`、`REG-E000081-1`。
- 键诊断：`registry_record_id` 唯一（1085 无重复无缺失）；`supersedes_record_id` 85 个非空引用全部能在表中找到（0 缺失）。
- 类型转换：`version` → Int64；四个日期列 → datetime64[us]；`source_code`/`firm_name`/`source_id` 及两个记录编号保持文本。
- 结果：清洗后 1085 业务行，留存 `_source_row`/`_source_file` 元数据列，变量名 `registry_clean`。

## 第 2 小题 · 第二步 清洗企业属性历史表（enterprise_profile_history.xlsx）
- Excel：第 3 行列名、第 4 行起业务记录；剔除无名序号列 + `export_batch_note`；清理 `profile_record_id` 列名 BOM+零宽。
- **剔除 2 个非业务行**：表内重复表头 1（原始行号 524，整行列名）+ 全空行 1（原始行号 1046，末行全空）。
- **重复**：3 组完全重复（`PRO-E000225-1`、`PRO-E000274-1`、`PRO-E000291-1` 各出现 2 次），第 2 小题只统计不去重，留第 3 小题统一处理。
- **`-SUP` 后缀**：3 个 `PRO-E000249/435/753-1-SUP` 是补充属性记录（有明确 valid_from 2020-01-01 至 valid_to 2024-12-31），非重复、正常保留。
- **valid_to 标记**：原本为空(未失效) 953、有效 88、非空但无法解析 0（加 `valid_to_status` 列，供第 3 小题区分）。
- **industry 缺失 25 个**：按规则"行业缺失保持为空"，不填补。
- 结果：清洗后 1041 业务行，变量名 `profile_clean`。

## 第 2 小题 · 第五步 清洗重点企业名录表（key_enterprise_history.xlsx）
- Excel：第 3 行列名、第 4 行起业务记录；列名 `list_record_id` 带 BOM+零宽，已清理；剔除无名序号列 + `export_batch_note`。
- **剔除 2 个非业务行**：表内重复表头 1（原始行号 2337，整行列名）+ 表尾合计行 1（原始行号 4672，首列值为「合计」）。
- **类别字段**：`is_key` 取值「是」1530 /「否」3137；`rating` 取值「A」1525 / 空 3142；`source_id` 恒为 `A_KEY`。
  `rating` 空集中在 `is_key=否` 的非重点企业（3129 条），`is_key=是` 中 rating 空 13 条、`is_key=否` 中 rating=A 有 8 条，均为数据既有状态，第 2 小题只统计类别取值与缺失、不改动。
- **键诊断**：`list_record_id` 唯一（4667 无重复无缺失）；`supersedes_record_id` 21 个非空引用全部能在表中找到（0 缺失）；完全重复行 0。
- **类型转换**：`version`、`list_year` → Int64；`published_date`、`code_reference_date` → datetime64[us]；`remark` 全空（符合任务书"remark 本批全空"）。
- 结果：清洗后 4667 业务行，变量名 `key_clean`。

## 第 2 小题 · 第三步 清洗两批财务报告（financial_batch_1.csv + financial_batch_2.xlsx）
- **金额单位不一致**：batch_1=万元（3313 行），batch_2=元（3655 行），两批各含 9 行百万元；换算口径：元÷10000、万元不变、百万元×100。单位缺失（batch_1 3 行、batch_2 3 行有效行）→ 五项金额全记缺失。
- **小数分隔符**：batch_1 用逗号（`84,84`=84.84），batch_2 用点；batch_2 还混入 3 个「￥ + 千分位逗号 + 点小数」值（`￥12,737,500.000000`）。解析规则：同时有点有逗号→逗号为千分位去掉；仅逗号→逗号作小数点。
- **括号负数**：`(158.72)` 记负数，batch_1 净利 3 处、batch_2 净利 3 处。
- **全角**：两批 revenue 各 3 个全角数字，NFKC 规范化。
- **符号约束**：营业收入/资产/负债不得为负（记缺失），净利润/权益允许为负；员工数须非负整数（batch_1 有 9 个异常：`-5`×3、`17,5`×3 等小数/负数记缺失）。
- **日期解析**：`published_date` 含 Excel 序列号（batch_1 631 个、batch_2 704 个，以 `1899-12-30` 为原点）+ 日月不明（`03/04/2023` 各 3 个，记缺失）+ 非法日期（`2023-02-30` 各 3 个，记缺失）；`code_reference_date` 全为标准格式。
- **会计恒等式剔除**：|资产−负债−权益|>0.03 万元 → 剔除整份财报，两批各剔 6 条。
- **剔除前统计**：batch_1 亏损 996 / 负权益 730；batch_2 亏损 1066 / 负权益 837。
- **重复与键**：两批 report_id 各重复 12（副本留第 3 小题）；supersedes_report_id batch_1 55、batch_2 106 引用均完整；完整重复记录各 3。
- **source_code 值级脏字符（第 3 小题开工前补修）**：两批财报的 `source_code` 值本身混入零宽空格（`\u200b` 前缀，batch_1 703 行、batch_2 761 行）、全角数字（`９１０…` 各 3 行）、字母 O 替代数字 0（`91O…` 各 3 行）；batch_2 另有 1 个 `report_id` 值带零宽。首次清洗只做了 `strip`，未对值做 NFKC + 去零宽，导致 source_code 大量无法与对照表匹配。已补修：对 `source_code/report_id/supersedes_report_id` 做 `NFKC 全角转半角 + 去 U+FEFF/U+200B`。补修后仅剩字母 O 的 6 条（`91O…`，非 NFKC/零宽可修复，属真实脏值）与 source_code 缺失 6 条为无法匹配来源。
- 结果：batch_1 清洗后 3319 行（变量 `batch1_clean`）、batch_2 清洗后 3661 行（变量 `batch2_clean`）。

## 第 2 小题 · 第四步 清洗企业代码对照表（entity_crosswalk.csv）
- 读入 UTF-8+逗号，1037 行 × 5 列；文件表头带 UTF-8 BOM（U+FEFF），**pandas 3.x 读 UTF-8 CSV 会自动剥离 BOM**（不同于 GB18030 读入需手动清理），列名读入即干净；本表无 `export_batch_note` 附列。
- **本表是七表中最干净的一张**：无重复表头、无合计行、无全空行、无完全重复行；日期三列（published_date/valid_from/valid_to）全为标准 `YYYY-MM-DD`，无 Excel 序号、无日月不明、无非法日期、无全角、无首尾空白。异常计数全部为 0。
- **键诊断（关键业务发现）**：`source_code`（原企业代码）唯一（1037 无重复无缺失），是业务键；`firm_id`（统一企业编号）**非唯一**——1000 个唯一值，37 家企业各出现 2 次。
- **37 家"代码变更"企业**（E000001、E000026…每隔 25 号）：同一 firm_id 有新旧两条映射——旧代码 9100… 的 `valid_to=2023-07-01`（失效），新代码 9200… 的 `valid_from=2023-07-01`（生效）、`valid_to` 空（未失效）、`published_date` 统一 2023-06-20。这正是第 3 小题第 2 步"匹配统一企业编号"须按 `valid_from <= code_reference_date < valid_to` 判断唯一有效匹配、而非直接按 source_code 一 一对应的原因。
- valid_to 三态标记：未失效(空) 1000、有效 37、无法解析 0（加 `valid_to_status` 列）。
- 类型转换：source_code/firm_id 保持文本（18 位代码保留全部位数）；三列日期 → datetime64[us]。
- 结果：清洗后 1037 业务行，变量名 `crosswalk_clean`。

## 第 2 小题 · 第六步 清洗财务指标表（financial_indicators.csv）
- 读入 GB18030+分号，5216 行 × 11 列；`report_id` 列名带 BOM+零宽（`\ufeffreport_id\u200b`），`来源_roe_prior_report_id` 带“来源_”前缀，均经 clean_colname 清理；剔除 `export_batch_note`。
- **百分号与小数分隔符混用（关键）**：四项指标绝大多数用逗号作小数点（`0,525776106642`）；`asset_liability_ratio` 有 **3 条带百分号**（`91.2951201042%`、`120.5148229283%`、`110.10275218679999%`，用点作小数点），须 ÷100 只换算一次。解析规则：NFKC → 去 % → 括号负数 → 逗号/点作小数点 → 有 % 则 ÷100；同时含逗号与点记缺失。
- **ratio_unit 恒为 `decimal`**（5216 行同一值）→ 指标本已为小数，无单位换算；`source_id` 恒为 `A_IND`。
- **四项指标解析结果**：asset_liability_ratio 非空 5162（3 含 %）、roe 非空 3526、current_ratio/quick_ratio 非空 5162，四列**非空无法解析数均为 0**。
- **total_asset_turnover 全空（5216）**：核实后不纳入后续四项原表指标的连接与统计。
- **键与引用**：`report_id` 唯一（5216 无重复无缺失，含 106 条版本 `-2` 修订版）；`roe_prior_report_id` 非空 4093（唯一 3992），**引用值全部能在本表 report_id 找到（0 缺失）**。
- **异常计数全 0**：无重复表头/合计行/全空行/完全重复行；published_date 全为标准 `YYYY-MM-DD`（17 个取值）。
- 结果：清洗后 5216 业务行，变量名 `indicators_clean`。

## 通用经验（两表复用）
- **全空行判断必须排除元数据列**：读入时插入的 `_source_row`/`_source_file` 非空，会导致
  `df.isna().all(axis=1)` 判定失败，全空行剔不掉。应只对业务列做 `isna().all(axis=1)`。
- **"非整数"统计要排除 NaN**：`df['x'].astype(str)` 会把 NaN 转成字符串 `'nan'`，误判为"非整数"。
  正确写法：`df['x'].notna() & ~df['x'].astype(str).str.match(r'^\d+$')`。
- **crosstab 默认 dropna=True 会漏统计**：`pd.crosstab` 默认丢弃含空值的行/列，统计类别分布时容易
  把空值看漏。应显式 `dropna=False`，或直接用 `value_counts(dropna=False)` 看全量分布。
- **日期不可直接用 `pd.to_datetime`**：纯数字串（Excel 序列号如 `45031`）会被误解析为 1970 年纳秒
  时间戳。须自写 `parse_date`：先匹配 `YYYY-MM-DD`/`YYYY/MM/DD`，再识别纯数字按 `1899-12-30` 原点
  换算，其余（日月不明 `03/04/2023`、非法日期 `2023-02-30`）记缺失。

## 第 3 小题 · 拼接财报并连接企业信息（前三步）
- **cell-15 曾整段丢换行（严重事故）**：重点企业名录表清洗 cell 的源码被写成一整行（真实换行全丢，
  只剩字面 `\n`），整段被 `# -*- coding -*-` 注释吞掉，`key_clean` 从未定义，重启内核必崩。排查方法：
  统计 cell source 的 `real_newline`（`\n` 计数）与 `literal_backslash_n`（`\\n` 计数）。修复：按原文
  重排多行版（首列无名序号给占位名 `_rownum`），验证输出与 lessons 记录一致（4667 行）后写回。**教训：
  注入 notebook 代码后必须校验 cell 的真实换行数，不能只看字符串内容。**
- **名录表 source_code 值级干净**：0 零宽/全角/字母O，仅列名 `list_record_id` 带 BOM+零宽；值级
  BOM+零宽出现在“重复表头行”（原始行号 2337，整行列名），非业务数据，剔除即可，无需值级补修。
- **同号副本等价规则（任务书原文）**：“对应金额均有效时，绝对差 ≤ 1e-8 万元视为浮点尾差等价；其他
  字段逐项核对；不能因两个不同异常原值清洗后均为空就合并”。据此：**一侧有值一侧空（NaN-vs-value）是
  实质冲突而非尾差**（尾差只针对两侧都有效的金额）。本数据集核查“两侧均空但原始值不同”情形 = 0，故
  both-null 可安全视为同源缺失等价。
- **冲突类型三分**：金额超容差（18，含 `X.12345` 元这类刻意植入的脏副本差异，如 53933700.12345 vs
  53933700 元，差 0.12345 元 = 1.2345e-5 万元 > 1e-8）、其他字段不等（4，含 source_code 字母 O、
  跨企业 source_code）、一侧缺失（13，如 revenue 一侧 NaN）。
- **跨企业同号冲突**：3 个 report_id 的两份副本 source_code 不同（映射到不同 firm），如
  REP-E000063-2021-1 批1代码被写成 910…000（→E000001）而非 910…062（→E000063）；这类冲突须暂缓
  涉及到的**全部**企业年度（保守处理）。
- **“冲突涉及的企业年度”与“实际暂缓”是两个数**：38 个企业年度被冲突触及，但其中 28 个仅含冲突报告
  （随冲突自然剔除），只有 10 个另有正常报告、须在版本选定阶段显式暂缓。
- **v1+v1 并列版本 = 跨企业 report_id 误标**：5 个企业年度有两个 version-1 报告（如 E000257-2020 有
  REP-E000293-2020-1 + REP-E000257-2020-1，前者 report_id 前缀误标 E000293 但 source_code 指向
  E000257），无 supersedes 链 → 暂缓；其中 E000257-2020 又被冲突规则先捕获。
- **修订稿前档核查**：4 个 v2 前档异常 → 2 个（REP-E000426-2022/2023）随冲突暂缓；1 个
  REP-E000443-2023-2 前档 source_code 缺失（firm_id 无法确认）→ 单候选 + 身份未知 → 选用并单独注明；
  1 个 REP-E000222-2023-2 前档 REP-E000222-2023-1 本身是同号冲突 → 暂缓。
- **第三步结果口径**：缺号 0；等价去重 1721 行；同号冲突 35（涉 80 行）；去重后候选 5159 行；版本选定
  入选 5030 条、暂缓企业年度 15 个（同号冲突 10 + 并列 4 + 前档冲突 1）；未匹配 firm_id 8 行。

## 第 4 小题 · 计算经营指标并核对原表
- **财报公布日 ≠ 指标记录公布日**：指标表 `financial_indicators.csv` 有自己的 `published_date`
  （= 财报公布日 + 2 天 4857 条、+ 100 天 173 条）。第三步 ROE 核对要求“两份财报公布日期均不晚于
  该条原表指标记录的公布日期”，用的是**指标表的 published_date**；而第 3 小题第七步（cell32）连接指标时
  只取了 asset_liability_ratio/roe/current_ratio/quick_ratio/roe_prior_report_id，**没取指标 published_date**，
  故第 4 小题第三步须再从 vis_indicators 按 report_id 取指标公布日。
- **np.where 顺序 bug（cell39）**：先算 `roe1` 时用了 `calcable1 = roe1_check.isin(['一致','超阈值剔除',
  '原表ROE缺失'])`，但此刻 roe1_check 还是未细分的 `'可比较'`，导致 roe1 全 NaN、后续 diff 全 NaN、
  超阈值 3 条被误判为“一致”。修复：`calcable1` 应包含 `'可比较'`（细分发生在算完 diff 之后）。
- **资产负债率“无法核对”=0 的原因**：原表 asset_liability_ratio 缺失的 51 条**全部伴随资产非正**（分母
  无意义，原表正确地给缺失），按“重算缺失”归类；故“原表缺失但重算可算（无法核对）”在本数据集为 0。
- **两个合法 ROE 的版本关系**：ROE 唯一“可选择”的输入是上年权益。案例 REP-E000953-2024-1 的 2023 年
  财报有 v1（REP-E000953-2023-1，权益 -611.95，2024-04-15）与 v2（REP-E000953-2023-2，权益 -550.76，
  2025-02-01，替代 v1）；原表 ROE 引用 v1 → 重算值一 0.302674（与原表一致），截止日选定 v2 → 重算值二
  0.292562，差额 -0.010112。两个值都合法，差异只源于上年报告版本不同，不作剔除依据。
- **第 4 小题剔除结果**：资产负债率核对超阈值 0（合成数据原表 = 负债/资产完全一致）；原表引用 ROE 超阈值 3
  （均 2022 年：E000572 前档权益正常但原表 ROE 偏差；E000565/E000117 前档权益为负但平均权益仍 >0）。
  统一剔除 3 条 → 合格表 1000 企业 / 5027 企业年度，落盘 `outputs/enterprise_year_qualified.csv`
  （utf-8-sig，48 列）。

## 第 5 小题 · 统计数据覆盖、缺失与分布
- **第一步起点口径**：存续判断从 **reg_eff 998 家有效登记企业**出发（不是 reg_matched 1082 行、也不是
  合格表 1000 家）。合格表 1000 家 − reg_eff 998 家 = 2 家无有效登记记录的企业（reg_match=未匹配），
  第一步不纳入。登记表日期全干净：成立日期 0 未知、退出日期非空 50 全可解析，故“成立日期未知/退出日期
  无法确认”单独统计 = 0。
- **第一步“可见财报”口径**：= fin_matched 中 firm_id 非空，按 (firm_id, report_year) 去重组合（5073 个），
  不能用行数（6948 行含副本/多版本）。类2 = 可见组合 − 合格组合 = 46 个企业年度。
- **退出日期为空 ≠ 数据缺失**：exit_date 空 4902 条 = 企业尚未登记退出（仍在存续），是业务含义而非缺失。
- **matplotlib 3.11 boxplot 的 `vert` 参数已弃用**：改用 `orientation='vertical'`，否则报
  MatplotlibDeprecationWarning。中文字体用 `plt.rcParams['font.sans-serif']=['SimHei','Microsoft YaHei']`
  + `axes.unicode_minus=False`。
- **营收分布右偏、利润率对称**：营收均值 6655 >> 中位数 3587（极端大值 59.5 亿拉高均值）；利润率均值
  ≈中位数 0.08、Q1 为负（约 25% 亏损）。直方图横轴宜截断至 99 分位以突出主体分布。
- **抽查回查原始文件注意列名脏字符**：financial_batch_1.csv 的 report_id 列名带 BOM+零宽
  （`\ufeffreport_id\u200b`），直接 `df['report_id']` 会 KeyError，须先规范化列名。

## 第 6 小题 · 比较指标算法与样本范围
- **行业利润率的“未知”是 NaN 而非字符串**：industry 唯一值只有 4 个行业（商贸/信息/服务/制造）+ NaN，
  第 6 小题第一步“排除行业未知”用 `industry.notna()`，不是 `!= '未知'`。而重点身份 is_key 的“未知”是
  **字符串 `'未知'`**（否 3072 / 是 1500 / 未知 455），第三步排除用 `is_key != '未知'`，两者口径不同，勿混。
- **汇总比率利润率 = 净利合计 ÷ 营收合计（营收加权）**：与算术平均的差异来自企业规模权重。2022 服务业
  案例：算术平均 0.1024 vs 汇总比率 0.0592，差 -0.043，因营收 59.5 亿的 E000002 利润率仅 0.0012，
  把汇总比率拉向大企业水平。
- **全样本 vs 平衡样本能改变趋势方向**：2020→2021 全样本差额 -29.35（看似下滑）、平衡样本 +222.96（实为
  增长），符号相反。根因：全样本把 2021 年新进入/退出的低营收企业计入当年均值。比较趋势须交代样本口径。
- **Pandas 警告：DataFrame 混合 dtype 赋行**：`df.loc['合计'] = {…}` 给 int 列赋字符串会触发
  `Setting an item of incompatible dtype is deprecated`。改用 `pd.concat([df, pd.DataFrame([{…}])],
  ignore_index=True)`，避免 loc 赋值引发的 dtype 问题。
- **信息完整样本的有效条件要再叠加**：信息完整样本 = 五项金额 + 员工数 + 行业 + 区县 + 企业类型均非缺失
  （4163 条），但各指标仍须满足第 4 小题有效条件（利润率 revenue>0、资产负债率 assets>0、人均营收
  employees>0）；逐项有效样本则直接取字段非空（第 4 小题已把无效置 NaN）。
