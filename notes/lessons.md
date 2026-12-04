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
