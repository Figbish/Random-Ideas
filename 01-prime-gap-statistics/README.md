# 素数间隙的统计力学

## 核心思想
将素数间隙序列 g_n = p_{n+1} - p_n 视为一个"物理系统"，用统计力学和信号处理的工具揭示其深层结构。

## 背景
- 素数定理告诉我们素数的平均密度，但间隙的精细结构仍有大量未解问题
- Montgomery (1973) 猜想素数零点的pair correlation与GUE随机矩阵一致
- Hardy-Littlewood 猜想给出了twin primes等的定量预测
- 近年来 Maynard, Tao 等在小间隙方面取得突破，但统计物理视角的系统研究较少

## 研究计划

### 阶段一：数据生成
- 实现分段 Sieve of Eratosthenes（C语言，内存友好）
- 生成 10^10 以内所有素数及其间隙序列
- 扩展到 10^12 范围（分段处理）

### 阶段二：经典统计分析
- 间隙分布直方图 vs Cramér 模型预测
- 归一化间隙 g_n / ln(p_n) 的分布
- 自相关函数 C(k) = <g_n * g_{n+k}> - <g_n>^2
- 互信息 I(g_n; g_{n+k}) 分析非线性关联

### 阶段三：频谱分析
- 功率谱密度 S(f)：检验是否存在 1/f 噪声特征
- 小波分析：多尺度结构
- 去趋势波动分析 (DFA)：Hurst 指数测量

### 阶段四：随机矩阵理论对比
- 计算间隙序列的 nearest-neighbor spacing distribution
- 与 GUE, GOE, Poisson 分布做 KS 检验对比
- 计算 number variance Σ²(L) 和 form factor K(τ)
- 在不同尺度上检验 Montgomery 猜想的定量精度

### 阶段五：寻找相变
- 将间隙序列按尺度分层分析
- 检验各统计量是否在某个特征尺度发生突变
- 与 Cramér 随机模型的偏差是否随尺度增长

### 阶段六：论文撰写
- 整理发现，撰写论文
- 目标期刊：Journal of Number Theory, Experimental Mathematics

## 关键技术指标
- 素数范围：至少 10^10，目标 10^12
- 间隙序列长度：~4.5×10^8 (10^10以内) 到 ~3.6×10^10 (10^12以内)
- 精度要求：统计量需要足够多的样本保证显著性

## 参考文献方向
- Montgomery, "The pair correlation of zeros of the zeta function" (1973)
- Cramér, "On the order of magnitude of the difference between consecutive prime numbers" (1936)
- Odlyzko, "The 10^20-th zero of the Riemann zeta function" (1989)
- Goldston, Pintz, Yıldırım, "Primes in tuples" (2009)
