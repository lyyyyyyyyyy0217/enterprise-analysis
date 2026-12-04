# 迭代经验

## 2026-12-04
- **数据诊断**：确认七份原表的编码/分隔（entity_crosswalk 用 UTF-8+逗号，其余三 CSV 用 GB18030+分号，
  三 Excel 前 2 行为说明行、第 3 行列名、第 1 列无名序号）；金额单位不一致（batch_1=万元、batch_2=元）；
  小数分隔符不一致（CSV 用逗号、Excel 用点）；业务 ID 列名带 BOM（U+FEFF）+ 零宽字符（U+200B）；
  全部含 export_batch_note 附列需剔除。以上为清洗方案的直接依据。
