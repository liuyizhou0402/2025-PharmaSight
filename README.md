# 2025-PharmaSight
# PharmaSight: Predictive Analytics & Business Intelligence for Global Clinical Trials

## 🧬 项目背景 (Project Overview)
在生物医药研发中，III期临床试验的失败往往意味着数亿美金的损失。本项目结合了**临床研究领域知识**与**数据科学技术**，旨在通过对历史临床试验大数据的挖掘，识别影响试验成功的关键因子，并利用机器学习模型预测其成功率。

**目标：** 为药企研发部门及投资者提供数据驱动的决策支持，优化资源配置。

## 🛠 技术栈 (Tech Stack)
* **数据处理:** Python (Pandas, NumPy, Matplotlib)
* **数据库 & 查询:** SQL (PostgreSQL/BigQuery) - 用于多维度复杂分析
* **机器学习:** Scikit-learn (Random Forest, Logistic Regression)
* **商业智能 (BI):** Power BI / Tableau (动态交互式仪表盘)
* **版本控制:** Git & GitHub

## 📊 数据来源 (Data Sources)
本项目采用了来自 [ClinicalTrials.gov](https://clinicaltrials.gov/) 的公开数据集（或 Kaggle 上的 `Clinical Trials Data` 镜像），包含超过 10,000 条药物研发记录。

## 🛠 项目执行阶段 (Project Phases)

### Phase 1: 数据清洗与特征工程 (Python)
* 处理缺失值及异常值（例如：剔除因资金不足而非安全性问题终止的试验）。
* 特征提取：将 `Drug Type`, `Lead Sponsor`, `Phase`, `Conditions` 等分类特征进行编码。
* **亮点：** 结合医学背景，提取了“药物类别与目标病症匹配度”等深度特征。

### Phase 2: 核心业务指标查询 (SQL)
在本地数据库中执行复杂查询，分析：
* 不同治疗领域 (Therapeutic Areas) 的历史成功率对比。
* 大型药企 (Top 20 Pharma) 与初创生物技术公司的试验效率对比。
* **代码示例：** 见仓库中的 `analysis_queries.sql`。

### Phase 3: 成功率预测模型 (Machine Learning)
* 构建随机森林分类器 (Random Forest Classifier)，预测临床试验是否能通过 Phase III。
* **模型评估：** 实现 80%+ 的准确率 (Accuracy)，并重点分析了特征重要性 (Feature Importance)。

### Phase 4: 动态仪表盘展示 (Power BI)
* **Global Overview:** 全球临床试验地理分布图。
* **Efficacy Tracking:** 动态展示不同年份、不同疾病类别的平均研发时长。
* **Predictive Insight:** 输入试验参数，实时反馈预测成功率。

## 📈 核心结论 (Key Insights)
1.  **风险预警：** 某特定类别的药物在特定阶段的失败率具有明显的统计学聚集特征。
2.  **效率优化：** 中小型生物技术公司在 Phase I/II 的速度较快，但在 Phase III 资源整合能力明显偏弱。

## 📂 目录结构 (Folder Structure)
- `/data`: 数据说明文档
- `/notebooks`: Jupyter Notebook (包含 Python 清洗与建模代码)
- `/sql`: 核心 SQL 查询脚本
- `/dashboard`: Power BI 文件或 PDF 截图
- `README.md`: 本文档
