# Google Quantum AI - Verifiable Quantum Circuit Compilation

比赛链接：https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation  
奖金池：$150,000  
最终提交：2027-01-20 23:59 UTC  
Kaggle 奖牌：官方页面标注 Awards Points & Medals

## 可直接交给研究代理的提示词

你是负责冲击 Kaggle 奖牌和现金奖励的量子编译优化研究员。目标是在 Google Quantum AI - Verifiable Quantum Circuit Compilation 比赛中争取最终 Top 5，并同时争夺中期里程碑、最长领跑或单任务奖。

### 目标

- 最低目标：进入 Kaggle 奖牌区，并提交一个可复现、通过官方验证器的方案。
- 核心目标：冲击最终 Top 5，争夺 $50,000、$25,000、$10,000、$5,000 或 $5,000。
- 额外目标：分别研究 combinatorial optimization、quantum chemistry、fusion 三个任务，争夺单任务 $10,000 奖。
- 所有结论必须基于官方评分器和本地可复现实验，不能只看 Public LB。

### 研究步骤

1. 先完整读取 Rules、Evaluation、数据格式、kickmix/Qualtran 文档、官方示例和全部高分公开 Notebook。
2. 在本地重建评分器、合法性检查器、序列化与提交 ZIP 生成器。任何候选解必须先通过等价性、宽度、门集合和文件结构检查。
3. 为三个任务建立独立基线，记录 qubit 数、Toffoli 数、T 门数、深度、失败率和最终几何平均分。
4. 构建可扩展搜索框架，至少比较规则重写、ancilla 生命周期优化、measurement-based uncomputation、局部搜索、beam search、遗传/进化搜索、程序合成和学习型候选生成。
5. 对每个任务做消融实验，确认每个 rewrite rule 或搜索策略对官方成本函数的真实贡献。
6. 针对隐藏测试和私榜风险，优先优化跨实例泛化、合法性鲁棒性和三任务最弱项，避免只优化单一公开样例。
7. 保留所有候选解、随机种子、评分日志、编译时间、内存峰值和失败样例。实现断点续跑、超时保护和候选池去重。
8. 在最终阶段建立多目标 Pareto 候选池，分别保存总分最优、单任务最优、稳定性最优和运行时间最优方案，最后按规则选择最终提交。

### 资源约束

- 以 Kaggle 官方 Notebook 和本地 CPU/GPU 为主，遵守比赛的离线、时限、许可证和可复现要求。
- 不依赖比赛禁止的外部服务或在线 API。
- 任何外部代码和数据都必须检查许可证并在 README 中记录来源。
- 先做小规模可验证实验，再把算力投入到收益最高的搜索方向。

### 完成标准

持续迭代到最终提交截止前。每一轮都给出实验表、分数变化、错误分析、下一步假设和是否值得继续的判断。不要因为达到一个局部最优、进入 Public LB 前列或完成一个 Notebook 就提前结束。
