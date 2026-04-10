# 金融市场的信息流网络与因果结构

## 核心思想
用传递熵（Transfer Entropy）构建全球金融市场之间的有向信息流网络，研究其动态结构变化，特别是危机前后的网络拓扑突变。

## 研究计划
1. 下载全球主要资产历史数据（股指、商品、外汇、加密货币）
2. 计算所有资产对的传递熵，构建有向加权网络
3. 滑动窗口分析网络时间演化
4. 识别信息源/汇，研究危机期间的结构突变
5. 测试网络特征作为危机预警信号的能力
6. 与 Granger 因果和相关性网络做对比

## 工具
Python (yfinance, numpy, networkx, jpype/JIDT for transfer entropy)

## 目标期刊
Quantitative Finance, Journal of Financial Economics
