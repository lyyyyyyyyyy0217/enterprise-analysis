# 企业经营分析（第一题）

本项目用 2019—2024 年企业合成教学数据，完成数据清洗、多表连接、指标计算与经营分析，
并比较不同资料截止日对样本范围与分析结论的影响。全部数据为教学合成数据，不构成真实企业经营结论。

## 数据来源

七份企业合成原表位于本地 data/（仅本地运行，不上传 GitHub、不进提交包）：

- financial_batch_1.csv、financial_batch_2.xlsx —— 财务报告两批
- entity_crosswalk.csv —— 企业代码对照
- enterprise_registry.csv —— 企业登记
- enterprise_profile_history.xlsx —— 企业属性历史
- key_enterprise_history.xlsx —— 重点企业名录历史
- financial_indicators.csv —— 财务指标

## 运行环境

- Python 3.13.14
- pandas 3.1.2
- numpy 2.5.5
- openpyxl 3.1.5
- matplotlib 3.11.2

## 运行入口

在 VS Code 或 CodeBuddy 打开 `第一题-企业经营分析.ipynb`，从本项目根目录启动运行
（使用相对路径读取 data/），按小题顺序执行，保留实际输出。

## 复现步骤

1. 将课程同一套七份原表放回本地 data/（文件名不变）。
2. 安装依赖：`pip install pandas openpyxl matplotlib`。
3. 打开 Notebook，重启内核，从头到尾顺序运行全部代码。
4. 核对 outputs/ 下的成品表、统计图与独立 HTML 报告的数值一致。

## 目录结构

- data/ —— 七份原表（本地，gitignore）
- outputs/ —— 合格企业年度表、统计汇总表、指定案例表、统计图
- notes/ —— 任务说明书、执行计划、迭代经验、AI 交互与人工检查记录、开工前硬规格清单
- references/ —— 模板与列名速查
- 第一题-企业经营分析.ipynb —— 工作 Notebook
- 经营分析报告.html —— 第 8 小题独立中文分析报告（相对路径引用 outputs/ 统计图）
- 提交记录.md —— 仓库链接与完整 commit history
- CODEBUDDY.md —— 项目规则文件
