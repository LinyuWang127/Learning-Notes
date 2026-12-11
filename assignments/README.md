# assignments｜课程作业 · 改写代码

存放各课程的**官方作业、自己改写或扩展的代码**。与 `course-notes`（偏理论笔记）区分：这里放**可运行的代码成果**。

## 子目录

| 目录 | 内容 |
| :--- | :--- |
| [`coursera-edx/`](./coursera-edx) | Coursera / edX 免费旁听课程的作业（Andrew Ng、Stanford Crypto、Columbia FE 等） |
| [`quantra/`](./quantra) | Quantra 免费 ML 交易课的策略与回测代码 |
| [`cs224w/`](./cs224w) | Stanford CS224W 图机器学习的 Colab 作业与改写 |
| [`self-designed/`](./self-designed) | 自己设计的小练习、工具函数、数据处理/回测/校验脚本 |

## 每个作业文件夹规范

1. `README.md`：作业要求、来源链接、完成日期、运行方法
2. 代码文件：含充分注释，关键步骤写清楚「为什么这么做」
3. `requirements.txt`：依赖及版本
4. 数据获取说明：用公开数据集（yfinance / Kaggle），**不上传原始大文件**
5. 结果：输出截图或 `results/` 小文件 + 结论与局限

## 硬性红线

- 时序任务**一律按时间切分**，禁止随机 shuffle，禁止任何未来函数
- 所有回测必须考虑交易成本、滑点，并做样本外验证
- 代码需能从干净环境一键复现：`pip install -r requirements.txt`
