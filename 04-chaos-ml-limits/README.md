# 混沌系统的机器学习可预测性极限

## 核心思想
系统性地研究各类 ML 模型对混沌动力系统的预测能力极限，寻找预测水平线（prediction horizon）与 Lyapunov 指数之间的普适定量关系。

## 背景
- 混沌系统的核心特征：对初值敏感，Lyapunov 指数 λ > 0
- 理论上，预测误差 ~ e^{λt}，因此预测水平线 T_p ~ 1/λ × ln(1/ε)
- Pathak et al. (2018) 展示了 reservoir computing 预测 Lorenz 系统的能力
- Vlachas et al. (2020) 比较了 LSTM 和 reservoir computing
- 缺乏系统性的、跨系统跨模型的定量比较

## 核心科学问题
1. 预测水平线 T_p 与 λ_max 的关系是否是普适的？T_p = C/λ_max？C 依赖什么？
2. 不同 ML 架构的预测能力差异有多大？
3. 模型复杂度（参数量）如何影响 T_p？是否存在饱和？
4. 嵌入维度和时间延迟的选择如何影响结果？

## 研究计划

### 阶段一：混沌系统实现
实现以下系统，覆盖不同维度和混沌强度：

**连续系统（ODE）**：
- Lorenz 系统 (3D, λ≈0.91)
- Rössler 系统 (3D, λ≈0.07)
- Chen 系统 (3D)
- 超混沌 Lorenz (4D, 2个正Lyapunov指数)
- Mackey-Glass 方程（延迟微分方程，可调混沌度）

**离散映射**：
- Logistic 映射 (1D, λ=ln2 at r=4)
- Hénon 映射 (2D, λ≈0.42)
- Standard 映射 (2D, 可调)
- Lorenz-96 模型 (N维, 可调)

每个系统：
- 精确计算 Lyapunov 指数谱
- 生成长时间序列（10^5 ~ 10^6 步）
- 通过参数调节实现不同 λ_max 值

### 阶段二：ML 模型实现
1. **LSTM** — 经典序列模型，1-3层
2. **Transformer** — 自注意力机制，位置编码
3. **Echo State Network (ESN)** — 储层计算代表
4. **Temporal Convolutional Network (TCN)** — 因果卷积
5. **简单基线**：线性自回归、MLP

每个模型统一接口：
- 输入：过去 L 步的状态
- 输出：未来 1 步预测（迭代多步）
- 超参数优化：贝叶斯优化或网格搜索

### 阶段三：预测实验
- 对每个 (系统, 模型) 组合：
  - 训练集：80% 时间序列
  - 验证集：10%
  - 测试集：10%（多段独立评估）
- 度量指标：
  - 预测水平线 T_p: 预测误差首次超过阈值的时间（归一化）
  - Valid Prediction Time (VPT): 相关系数 > 0.9 的持续时间
  - 气候统计量误差：长期统计特性的复现能力

### 阶段四：普适关系分析
- 画 T_p vs 1/λ_max 的散点图（所有系统×所有模型）
- 拟合关系 T_p = f(λ_max, model_complexity, embedding_dim)
- 检验是否存在上界：T_p ≤ C × ln(N_params) / λ_max ？
- 分析不同模型族的 C 值差异

### 阶段五：深入分析
- 学习到的表示分析（hidden state 可视化）
- 模型在吸引子上的误差分布（哪些区域更难预测）
- 短期精确预测 vs 长期统计预测的 tradeoff
- Reservoir computing 的理论优势在实践中是否成立

### 阶段六：论文撰写
- 目标：Chaos, Physical Review E, NeurIPS/ICML workshop

## 计算估算
- 每个系统生成数据：秒级
- 每个模型训练：分钟到小时级（取决于模型大小和系统）
- 总共约 5 系统 × 5 模型 × 5 参数设置 = 125 个实验
- GPU 加速对 Transformer 和 LSTM 重要

## 参考文献方向
- Pathak et al., "Model-Free Prediction of Large Spatiotemporally Chaotic Systems" (2018)
- Vlachas et al., "Backpropagation algorithms and Reservoir Computing for forecasting chaotic systems" (2020)
- Jaeger & Haas, "Harnessing Nonlinearity: Predicting Chaotic Systems" (2004)
- Kantz & Schreiber, "Nonlinear Time Series Analysis" (book)
