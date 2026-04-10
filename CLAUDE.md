# 科学发现研究工作空间

## 项目目标
这是一个开放式科学研究工作空间。目标是利用大量算力和公开数据进行原创科学研究，发现新的科学规律，并撰写可发表的论文。

## 研究方向（共7个，全部推进）

### 核心方向（优先级高）
1. **01-prime-gap-statistics/** — 素数间隙的统计力学：用自相关、功率谱、随机矩阵理论分析素数间隙序列
2. **02-constant-identity-search/** — 数学常数新恒等式搜索：用 PSLQ 算法在 π, e, γ, ζ(3) 等常数间搜索未知关系（发现潜力最高）
3. **03-cellular-automata-phases/** — 元胞自动机相变分类：系统扫描规则空间，寻找相变和普适性类
4. **04-chaos-ml-limits/** — 混沌系统 ML 预测极限：研究 LSTM/Transformer/储层计算对混沌系统预测能力的普适极限

### 扩展方向
5. **05-financial-information-flow/** — 金融市场信息流网络：用传递熵构建全球市场有向信息流图
6. **06-collatz-exploration/** — Collatz 猜想计算探索：大规模统计分析停止时间分布和 Collatz 树结构
7. **07-digit-normality/** — 自然常数数字正规性：对 π, e 等常数位数做极端统计检验

## 每个方向的结构
```
XX-direction-name/
├── README.md      # 详细研究计划
├── src/           # 源代码
├── data/          # 数据文件
├── results/       # 结果与图表
├── paper/         # 论文草稿
└── literature/    # 相关论文笔记
```

## 执行策略
- 按方向二 → 一 → 四 → 三 → 五 → 六 → 七的优先顺序推进
- 每个方向先做最小可行实验验证可行性
- 用已知结果做 sanity check

## 技术栈
- Python (mpmath, sympy, numpy, scipy, matplotlib, PyTorch, networkx)
- C/Rust 用于高性能计算（素数筛法、大数运算等）
- 数据来源：公开数据集、在线API
