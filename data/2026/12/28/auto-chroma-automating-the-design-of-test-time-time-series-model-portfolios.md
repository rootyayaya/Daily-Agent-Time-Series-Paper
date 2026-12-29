---
title: "Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios"
authors:
  - "Quang Truong"
  - "Jiliang Tang"
  - "Liang Wu"
date: "2026-12-28"
arxiv_id: "2612.44281"
arxiv_url: "https://arxiv.org/abs/2612.44281"
pdf_url: "https://arxiv.org/pdf/2612.44281v1"
categories:
  - "cs.AI"
tags:
  - "Agentic Time Series"
  - "LLM Agent"
  - "Memory-Augmented Agent"
  - "Time Series Foundation Models"
  - "Model Portfolio Search"
  - "Time Series Forecasting"
  - "Model Selection"
  - "Automated Machine Learning"
relevance_score: 6.5
---

# Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios

## 原始摘要

Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale. Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at inference. However, the portfolio is designed heuristically by partitioning the data once by sampling frequency or domain. We present Auto-Chroma, an agentic framework that casts portfolio design as search over specialist configurations, with memory-augmented large language model (LLM) agents diagnosing evaluated portfolios and proposing new ones from search history. Under the same budget, Auto-Chroma outperforms both heuristics on validation, leads greedy and evolutionary search, and surpasses random search in a fraction of the rounds while post-training far fewer specialists. On CB-II and fev-bench-mini across three univariate and multivariate generalists (4M--28M), its portfolios achieve modest test gains over the frequency heuristic in five of six settings and remain competitive with large TSFMs. Evaluating all search candidates further shows that validation gains carry over reliably on tasks with many forecasts. On smaller tasks, this analysis clarifies how fitting ensemble weights and searching on the same validation split inflates scores and offers practical guidance for model selection.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文关注时间序列基础模型（TSFM）在规模化推理中成本过高的问题。现有工作 Chroma 提出用小专家模型组合（portfolio）替代单一大型 TSFM，推理时仅激活少数专家即可匹配大模型性能。但 Chroma 的组合设计依赖启发式规则——按采样频率或领域对数据一次性划分，存在两方面不足：其一，每个频率或领域固定对应一个专家，限制了设计空间，专家无法跨组组合数据；其二，该规则从不评估各数据集的实际贡献，匹配规则的数据集仍可能损害专家效果，扩充语料也未必带来组合性能提升。因此，更理想的做法是依据评估反馈来设计组合，但组合搜索空间是组合爆炸的：语料任意子集可定义一个专家，任意专家集合可构成一个组合。随机、贪心、进化等无 LLM 的搜索策略在此空间中受限，因为它们最多只利用候选组合的分数，要么盲目探索，要么仅做局部精化。本文的核心问题即：如何将后训练语料的划分与专家组合构建转化为一个可自动搜索的问题，并借助记忆增强的 LLM 智能体，通过诊断评估结果与历史搜索记录来迭代提出新的专家配置，从而在相同预算下超越启发式划分与常规搜索方法。

### Q2: 有哪些相关研究？

相关研究主要分为四类。方法类上，时间序列基础模型（TSFM）如Chronos、TimesFM、Moirai、MOMENT、TiRex、Sundial和TOTO通过大规模预训练实现零样本预测，但推理成本高；Tiny Time Mixers以约1M参数的小模型服务多分辨率；Chroma则用小型专家组合替代单一大型模型，按采样频率或领域启发式划分数据后训练专家，并在验证集上贪心拟合集成权重。集成类上，Time-MoE在网络内用学习路由器激活少量专家，Synapse在推理时按近期误差为独立训练的TSFM赋权；Auto-Chroma则搜索专家配置本身，而非对固定模型重新加权，可形成超越任何静态预测器集合的组合。Agent类上，Nexus让LLM直接生成预测，TimeCopilot和MoiraiAgent在推理时选择或集成基础模型；Auto-Chroma则在训练时由记忆增强的LLM智能体诊断已评估组合并提出新配置，搜索对象是后训练语料划分而非模型架构。评测类上，本文沿用fev-bench与Chroma的验证/测试时序留出协议，并进一步分析在小任务上于同一验证集拟合权重与搜索所导致的分数膨胀问题。总体而言，本文与Chroma的关系是将其启发式组合设计替换为智能体驱动的搜索，与Time-MoE、Synapse的区别在于搜索专家配置而非路由或加权固定模型。

### Q3: 论文如何解决这个问题？

Auto-Chroma将专家组合设计形式化为对专家配置的搜索问题。每个专家由配置三元组定义：训练数据子集、学习率与随机种子，组合则是若干配置的集合，且通用模型作为第0号成员始终保留。由于穷举搜索不可行，框架采用记忆增强的LLM智能体迭代搜索：每轮先由分析师智能体诊断最新组合，逐任务与最强竞争组合对比、检查训练日志、提取排行榜胜负模式，并核验上一轮策略师假设是否成立；再由策略师智能体基于诊断与历史提出新组合、设计理由及逐任务预测；随后编排器确定性地完成专家后训练、验证集集成权重拟合与技能分数评估。关键设计在于只读追加数据库，记录每个候选组合的专家配置、验证分数、路由矩阵、训练日志以及策略师报告与分析师诊断，使每次提议成为可检验假设，避免重复失败设计。两个核心创新：LLM仅通过两个智能体介入，后训练与评分保持严格确定性；已训练专家按配置缓存复用，评估成本随新增唯一专家数而非组合规模增长。最终返回验证分数最高的组合。

### Q4: 论文做了哪些实验？

论文围绕三个问题展开实验：一是Auto-Chroma相对启发式组合与无LLM搜索的优化效果，二是验证集增益向测试集及跨基准的迁移，三是搜索循环各组件的作用。实验采用三个通用模型：Chroma-4M（4M）、Chronos-Bolt-Tiny（9M）和多元Chronos-2-Small（28M）；专家模型在44个数据集的原始语料或加入168个降采样数据集的扩展语料上后训练。每次运行提出40个组合、每个至多10个专家，以DeepSeek V4 Flash Preview为编排LLM。评测基准为Chronos Benchmark II（CB-II，指标MASE、WQL）和fev-bench-mini（指标SQL、MASE），性能用相对频率启发式（验证）和Seasonal Naive（测试）的技能分数衡量。对比方法包括频率/领域启发式组合，以及随机、贪心、进化三种无LLM搜索。主要结果：加入降采样数据使频率启发式验证分数下降0.4–2.1分，而Auto-Chroma在所有面板均优于四种启发式；相对随机搜索，Auto-Chroma仅后训练57个专家（约为其1/5），并在全部40轮领先三种基线；测试集上六个设置中有五个优于频率启发式和通用模型，CB-II上Chroma-4M与Chronos-Bolt-Tiny的MASE技能分数分别提升约6分和5分；跨基准迁移时固定专家、仅重拟合集成权重，各指标差距在1分以内。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有三。其一，验证集乐观偏差问题：集成权重拟合与搜索选择共用同一验证划分，在小任务上导致验证-测试负相关（如fev-bench-mini上r=-0.85），未来可探索嵌套交叉验证、留出独立校准集或对搜索过程施加乐观偏差惩罚。其二，搜索预算与专家数量上限（K_max=10、40轮）固定，可研究自适应预算分配、按任务规模动态调整组合规模，以及将搜索目标从单一验证分数扩展为兼顾泛化性的多目标（如验证稳定性、任务覆盖度）。其三，当前仅以频率/域先验为起点、依赖单一LLM编排器，可探索多智能体分工（诊断、提议、验证分离）、跨基准迁移的联合搜索，以及将专家后训练与组合搜索联合优化而非两阶段解耦。此外，小任务上集成权重过拟合值得引入正则化或贝叶斯权重估计。

### Q6: 总结一下论文的主要内容

本文提出Auto-Chroma，一个将测试时时间序列模型组合设计自动化的智能体框架。问题定义：Chroma通过在小规模专家模型组合上后训练，以少量激活模型匹配大模型性能，但其组合设计依赖按采样频率或领域一次性划分数据的启发式规则，限制了设计空间且无法评估各数据集贡献。方法概述：Auto-Chroma将组合设计视为对专家配置的搜索问题，利用带记忆增强的LLM智能体诊断已评估组合，并基于搜索历史提出新组合；分析智能体诊断最新组合，策略智能体提出下一组合及理由，持久数据库保存所有组合、分数与报告。主要结论：在相同预算下，Auto-Chroma在验证集上优于两种启发式规则，领先贪心与进化搜索，并以约五分之一的轮次超越随机搜索且后训练专家数少约5倍；在CB-II和fev-bench-mini上，其组合在六种设置中的五种取得相对频率启发式的适度测试增益，并与大型TSFM保持竞争力；分析还揭示了小任务上验证集乐观偏差的来源，为模型选择提供实践指导。
