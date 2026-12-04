# 数据诊断报告（2026-12-04 开工摸底）

## 七份原表概况

| 文件 | 类型 | 编码/分隔 | 形状 | 金额单位 | 关键脏数据特征 |
| --- | --- | --- | --- | --- | --- |
| financial_batch_1.csv | CSV | GB18030 + 分号 | 3325×16 | 万元 | 逗号作小数点；report_id 带 BOM+零宽字符 |
| financial_batch_2.xlsx | Excel | data sheet，第 3 行列名 | 3672×17 | 元 | 前 2 行说明行；第 1 列无名序号；点作小数点 |
| entity_crosswalk.csv | CSV | UTF-8 + 逗号 | 1037×5 | — | 列名干净，无 BOM |
| enterprise_registry.csv | CSV | GB18030 + 分号 | 1085×11 | — | registry_record_id 带 BOM+零宽字符 |
| enterprise_profile_history.xlsx | Excel | data sheet | 1046×15 | — | 前 2 行说明行；第 1 列无名序号 |
| key_enterprise_history.xlsx | Excel | data sheet | 4672×13 | — | 前 2 行说明行；第 1 列无名序号 |
| financial_indicators.csv | CSV | GB18030 + 分号 | 5216×11 | decimal | 逗号作小数点；“来源_”前缀；total_asset_turnover 全空 |

## 共性清洗点

1. **列名 BOM 与零宽字符**：CSV 与 Excel 的业务 ID 列（report_id、registry_record_id、profile_record_id、list_record_id）列名均带 U+FEFF 与 U+200B，须清理。
2. **export_batch_note 附列**：七表均有，值均为“来源导出附列”，清洗时剔除。
3. **Excel 第 1 列无名序号列**：三个 Excel 的首列是导出行号（1,2,3…），非业务字段，剔除。
4. **Excel 前 2 行说明行**：第 1 行“教学合成来源导出”、第 2 行“业务记录以正式表头为准”，第 3 行才是正式列名。
5. **金额单位不一致**：financial_batch_1 = 万元，financial_batch_2 = 元，须统一换算为万元。
6. **小数分隔符不一致**：CSV 用逗号（如 84,84），Excel 用点（如 53933700.12345）。
7. **financial_indicators.total_asset_turnover 全空**：不纳入四项原表指标的连接与统计。
8. **financial_indicators 有“来源_”列名前缀**（来源_roe_prior_report_id），整理文本时去掉。

## 说明

本报告为开工摸底诊断，正式“读入诊断”输出在 Notebook 第 2 小题第一步，按统一输出要求逐表呈现。
