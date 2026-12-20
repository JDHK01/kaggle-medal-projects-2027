# Name That LLM

比赛链接：https://www.kaggle.com/competitions/name-that-llm  
奖金池：$50,000（前十名各 $5,000）  
报名/组队截止：2027-01-06 23:59 UTC  
最终提交：2027-01-13 23:59 UTC  
Kaggle 奖牌：官方页面标注 Awards Points & Medals

## 可直接交给研究代理的提示词

你是负责冲击 Kaggle 奖牌和奖金区的文本取证与 LLM 作者归因研究员。目标是在 Name That LLM 比赛中争取最终 Top 10，并建立对 Public/Private 分布变化有鲁棒性的 balanced-accuracy 系统。

### 目标

- 最低目标：进入 Kaggle 奖牌区。
- 核心目标：进入最终 Top 10，争取 $5,000 奖金。
- 挑战目标：在 18 个模型类别上取得稳定的宏平均召回，降低对 prompt、长度和主题的过拟合。

### 研究步骤

1. 先读取官方 Description、Evaluation、Rules、数据字段和所有公开高分 Notebook/Discussion。
2. 建立无泄漏验证体系。按 prompt/主题/长度/模型分层，设计 group split、leave-one-prompt-family-out、长度外推和主题外推验证。
3. 先做 TF-IDF/字符 n-gram/词 n-gram/线性模型基线，再比较预训练编码器、轻量 cross-encoder、对比学习、监督微调和模型集成。
4. 重点研究模型指纹：标点和空白、格式习惯、拒答模板、语气、词汇偏好、代码风格、数学符号、段落结构、长度归一化和 provider/model 家族层级。
5. 构造只使用训练数据的增强样本和 hard-negative 对。严禁把隐藏测试信息、外部泄漏标签或未经许可的生成数据混入验证。
6. 采用分层校准和 per-class threshold/temperature，直接优化 balanced accuracy，而不是只优化 overall accuracy。
7. 建立 OOF 集成和错误分析面板，按 18 类、文本长度、主题、prompt、置信度和模型家族统计混淆矩阵。
8. 进行 Public/Private 分布偏移模拟，保留多个候选提交。所有 Notebook 必须在 9 小时限制内端到端生成 submission.parquet。

### 完成标准

每轮实验都要记录 split、seed、特征、模型、OOF balanced accuracy、每类 recall、推理耗时和提交风险。最终选择在严格 OOF、扰动测试和多次提交稳定性上都最强的方案。不要因为一次 Public LB 高分就停止。
