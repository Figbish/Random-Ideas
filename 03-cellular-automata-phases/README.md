# 元胞自动机的相变与普适性分类

## 核心思想
系统性地扫描元胞自动机规则空间，用统计力学的序参量和临界现象理论对规则进行分类，寻找相变和普适性类。

## 背景
- Wolfram (1984, 2002) 将1D CA分为4类，但分类是定性的
- Langton (1990) 提出 λ 参数，认为"边缘混沌"区域最有趣
- 统计力学中的相变和普适性概念可以严格应用于 CA
- 目前缺乏系统性的、定量的相变分类

## 研究计划

### 阶段一：模拟器实现
- 高效1D CA模拟器（C语言）
  - 支持任意邻域半径 r 和状态数 k
  - 基本规则(k=2,r=1): 256条规则（ECA）
  - 扩展规则(k=2,r=2): 2^32 条规则
  - Totalistic 规则：大幅减少规则数
- 2D CA模拟器
  - Moore 邻域和 von Neumann 邻域
  - 外部 totalistic 规则

### 阶段二：序参量定义与计算
对每条规则，从随机初始条件出发演化 T 步，计算：
1. **Shannon 熵密度** S = -Σ p_i ln(p_i) / N
2. **时空互信息** I(t, t+τ) — 时间关联
3. **空间互信息** I(x, x+d) — 空间关联
4. **Lempel-Ziv 压缩率** — 算法复杂度代理
5. **Lyapunov 指数**（damage spreading 方法）
6. **关联长度** ξ — 空间关联的衰减尺度
7. **密度** ρ — 活跃细胞比例

### 阶段三：相图绘制
- 以 λ 参数（或其他参数化）为横轴
- 以各序参量为纵轴
- 寻找序参量的突变（一阶相变）或发散（二阶相变）
- 对 ECA 的 256 条规则做完整分类

### 阶段四：临界现象分析
- 在相变点附近做精细扫描
- 计算临界指数：
  - β: 序参量 ~ |λ - λ_c|^β
  - ν: 关联长度 ~ |λ - λ_c|^{-ν}
  - z: 动力学指数（关联时间 ~ ξ^z）
- 有限尺寸标度分析

### 阶段五：普适性类识别
- 比较不同规则族在相变点的临界指数
- 与已知普适性类对比：
  - Directed Percolation (DP)
  - Compact Directed Percolation (CDP)  
  - Parity Conserving (PC)
  - 其他？
- 是否存在 CA 特有的新普适性类？

### 阶段六：计算不可约性
- 关联 Wolfram 的4类分类与相变结构
- Class IV 规则是否总是位于相变边界？
- 计算不可约性与临界性的关系

### 阶段七：论文撰写
- 目标：Journal of Statistical Mechanics, Physical Review E, Complex Systems

## 计算估算
- ECA (256 规则): 每规则需 ~100 次独立运行，每次 N=10000, T=10000 → 约几小时
- 扩展规则空间: 需要采样策略，不可能穷举
- 2D 规则: 计算量更大，可能需要 GPU 加速

## 参考文献方向
- Wolfram, "Statistical mechanics of cellular automata" (1983)
- Langton, "Computation at the edge of chaos" (1990)
- Hinrichsen, "Non-equilibrium critical phenomena and phase transitions into absorbing states" (2000)
- Grassberger, "Are damage spreading transitions generically in the universality class of directed percolation?" (1995)
