# Collatz 猜想的大规模计算探索

## 核心思想
对 Collatz 猜想（3n+1 问题）进行大规模计算实验，从统计和图论角度寻找新的结构性发现。

## 研究计划
1. 高效实现 Collatz 序列计算（C/Rust），处理 10^15+ 起始数
2. 分析停止时间分布：是否严格服从对数正态？
3. 构建 Collatz 有向图，分析分形维度和自相似性
4. 研究"高记录数"的分布模式和数论特征
5. 用随机游走模型做理论预测并与实际精确比较
6. 研究推广形式（5n+1, 7n+1）的统计行为差异

## 工具
C/Rust（高性能计算）, Python（统计分析）

## 目标期刊
Experimental Mathematics, Journal of Integer Sequences
