# reproduction｜论文复现（对齐三篇论文主线）

存放高影响力论文的**复现实验**。每个子目录对应一条论文主线，复现是后续原创论文的预实验，不做与研究方向无关的项目。

研究主线：**高风险金融决策 —— 预测、隐私保护、监管可解释性**

## 三条复现/论文主线

| 目录 | 方向 | 对应原创论文 | 目标会议 |
| :--- | :--- | :--- | :--- |
| [`01-time-series-forecasting/`](./01-time-series-forecasting) | 时序预测 + 共形校准 + 滚动验证 | 论文 1：共形校准的时序金融预测与可审计框架 | ICAIF / IJCAI Workshop |
| [`02-aml-federated-gnn/`](./02-aml-federated-gnn) | 联邦图学习 + 轻量 ZK 验证的跨机构反洗钱 | 论文 2：联邦图学习与 ZK 验证的跨机构 AML | KDD / ICDM Workshop / ICAIF |
| [`03-explainable-credit-risk/`](./03-explainable-credit-risk) | 因果增强的可解释信贷风控与漂移监测 | 论文 3：因果增强的可解释风控与漂移体系 | ICME / CCF-B / 金融科技会议 |

## 每个复现文件夹必须包含

1. **论文信息**：标题、作者、年份、链接、开源代码地址
2. **研究问题**：这篇论文解决什么问题，为什么重要
3. **现有方法痛点**：旧方法差在哪
4. **核心方法**：用自己的话 + 方法框图讲清楚模型结构
5. **复现实验**：数据集、环境、训练流程、可运行代码
6. **复现结果**：自己的结果 vs 论文报告值，差异及原因
7. **可改进点**：能切入的创新点（直接喂给原创论文）
8. **局限与风险**：过拟合、前视偏差、数据/合规限制

## 数据集（全部公开免费）

- 股票行情：yfinance（道琼斯 30 / 沪深 300）
- 信贷违约：[Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk)
- 反洗钱图：[Elliptic Data Set](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set)

## 验收标准

- 代码从干净环境一键复现，结果可重复
- 复现指标与论文差距可解释，不盲目追求完全一致
- 至少写出 2 个可落地的改进想法，与原创论文的创新点对应
