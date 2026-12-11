---
title: "WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather"
authors:
  - "Wuyang Zhang"
  - "Xiaoning Yu"
  - "Jiahui Huang"
  - "Qi Wang"
  - "Hongwei Zhao"
  - "Lei Liu"
  - "Bin Li"
date: "2026-12-10"
arxiv_id: "2612.16954"
arxiv_url: "https://arxiv.org/abs/2612.16954"
pdf_url: "https://arxiv.org/pdf/2612.16954v1"
categories:
  - "cs.AI"
tags:
  - "Agentic Time Series"
  - "LLM Agent"
  - "Tool Use"
  - "Expert Fusion"
  - "Wind Power Forecasting"
  - "Sequential Decision Making"
  - "Memory Retrieval"
  - "Self-Refinement"
  - "Extreme Weather"
  - "Industrial Application"
relevance_score: 8.5
---

# WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather

## 原始摘要

Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within predefined workflows, limiting autonomous control over the fusion process. To address this limitation, we introduce WindSage, an agentic framework that leverages multiple forecasting models as tool experts and formulates their fusion as a sequential decision-making task. WindSage adopts a two-stage learning approach grounded in numerical forecast supervision, without external teacher-generated decision demonstrations. The first stage establishes foundational tool-use capabilities by teaching a large language model to assign hourly fusion weights from historical power, meteorological information, and expert forecasts. The second stage iteratively refines the policy using the agent's own execution outcomes, learning autonomous fusion decisions that integrate state awareness, historical memory retrieval, and candidate review. Experiments across six wind power stations show that WindSage achieves average MAE and RMSE reductions of 6.66% and 5.40% relative to the best single expert, and 5.79% and 4.88% relative to the best agentic baseline, respectively. WindSage also achieves lower inference latency and peak GPU memory usage than all evaluated agentic baselines.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

极端天气下（寒潮、台风、覆冰等）风电功率波动剧烈，不同预测模型因归纳偏置不同而各有优劣，单一模型难以持续保持准确预测，因此需要融合多个互补模型。现有融合方法（如Huber回归、CART、局部回归、WindMoE等）以及模型路由方法，大多在预定义的工作流内自适应调整模型权重，只能被动分配权重，无法自主控制融合过程；而AlphaCast、TimeCopilot等智能体预测方法虽能组织预测流程，却未针对专家融合的序贯决策进行学习，且往往依赖外部教师生成的决策示范。本文要解决的核心问题是：如何让智能体在保持各预测专家固定的前提下，仅凭数值预测监督和自身执行反馈，学习序贯的专家融合决策，从而在极端天气下自主完成状态感知、历史经验检索与候选审查，提升风电功率预测精度并降低推理开销。为此提出WindSage框架，将融合建模为序贯决策任务，并采用两阶段学习（工具使用学习与轨迹精炼）来建立和迭代优化融合策略。

### Q2: 有哪些相关研究？

本文的相关研究可分为四类。方法类：基础预测模型包括DLinear、MICN、SegRNN、PatchTST和iTransformer，分别代表线性、卷积、循环与Transformer架构，为融合提供互补的专家基础；融合方法涵盖Huber回归、CART、k近邻与Nadaraya-Watson核回归等经典统计与机器学习组合方法，以及WindMoE等面向极端天气的自适应融合方法。专家选择与路由类：DirMoE、DTop-p研究专家选择与贡献分配，Multi-Expert Deferral、Multiple-Expert Routing通过代理损失学习选择，ZOOTER、IRT-Router、GraphRouter分别基于奖励监督、能力建模与图结构，RouterRetriever、Avengers、UniRoute基于参考样本、聚类性能或预测误差进行路由，R2-T2与Cascade Routing将路由扩展到测试时精炼与顺序调用。Agentic预测类：AlphaCast结合上下文证据与历史案例进行反思精炼，TimeCopilot通过工具调用协调模型评估与选择，CastFSR-Zero采用快—慢—反思流程。区别在于：现有融合方法多在预定义工作流内调整权重，路由方法侧重输入到专家的静态匹配，agentic方法侧重组织预测流程；而WindSage将预测模型视为固定工具专家，把融合建模为顺序决策任务，并借助数值监督与策略快照下的执行反馈两阶段学习自主融合策略，无需外部教师生成的决策示范。

### Q3: 论文如何解决这个问题？

WindSage 将多模型融合重构为序贯决策任务，把多个预报模型作为“工具专家”，由大语言模型自主决定何时、如何融合，从而突破传统融合方法只能在预定义流程内调整权重的限制。整体采用两阶段学习框架，且监督信号完全来自数值预报本身，不依赖外部教师模型生成的决策示范。

第一阶段为工具使用学习。模型将历史功率、气象信息与专家预报构建成诊断特征，经 Qwen 分词与嵌入得到上下文表示；专家预报则通过独立的两层 MLP 预报编码器映射到隐空间，以保留数值信息与逐小时对齐。每个预报步初始化一个可学习的融合查询并与专家表示相加，与上下文拼接后送入带 LoRA 的 Qwen 主干，由共享权重头经 softmax 输出逐小时专家权重，加权得到初始预报。训练同时使用预测误差损失和基于拉格朗日乘子求得的最优（Oracle）权重 KL 散度损失，使模型具备基础的工具加权能力。

第二阶段为轨迹精炼。智能体在初始状态可选择 KEEP、UPDATE 或 RETRIEVE：UPDATE 通过轻量 MLP 编码权重、专家预报、气象与诊断特征，生成残差权重并经单纯形投影得到候选权重；RETRIEVE 基于专家预报、初始权重、模型分歧与气象特征检索相似历史案例，借助记忆编码器与相似度加权聚合，并以历史 Oracle 与初始预报之差作为修正参考。候选生成后进入 REVIEW 状态，由候选条件评分器逐小时比较初始与候选预报的得分差，仅在估计增益为正时接受候选。训练采用基于策略快照的迭代自训练，用执行结果刷新监督，联合优化动作选择、权重调整与候选审查。

创新点在于：以智能体序贯决策替代固定融合流程；双通道编码兼顾上下文与数值预报；检索增强的历史经验修正；以及基于执行反馈的自训练机制，在降低误差的同时减少推理延迟与显存占用。

### Q4: 论文做了哪些实验？

论文在Goldwind数据集上开展实验，覆盖寒潮、覆冰、台风三类极端天气，每类选取两个风电场（共6个站点，编号420、1545、342、1771、402、1700），数据为2021–2022年逐小时功率与气象数据，按2:1:1时间划分训练/验证/测试。任务为基于前32小时功率与气象信息及未来24小时天气预报，预测未来24小时功率，评价指标为归一化MAE和RMSE。工具专家包括DLinear、MICN、SegRNN、PatchTST、iTransformer；对比方法涵盖统计与机器学习融合基线（Nadaraya–Watson、kNN、Huber回归、CART）、13种MoE与路由基线（如R2-T2、DTop-p、UniRoute、WindMoE等）以及TimeCopilot、AlphaCast、CastFSR三种智能体基线（均使用相同Qwen骨干）。此外还进行了移除各站点最优工具专家的专家池敏感性实验。主要结果：WindSage在所有站点上MAE和RMSE均最低，相对最佳单专家iTransformer平均MAE降低6.66%、RMSE降低5.40%，相对最佳智能体基线平均降低5.79%和4.88%，且推理延迟与峰值GPU显存均低于所有智能体基线。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向主要有以下几点。其一，当前仅在六个风电站、冷潮/覆冰/台风三类极端天气上验证，样本与灾种覆盖有限，未来可扩展到更多站点、更多极端天气类型（如沙尘、雷暴）及跨区域迁移，检验泛化性。其二，两阶段训练依赖数值预报监督与自身执行反馈，缺乏对决策过程的可解释性约束，未来可引入决策溯源、权重归因或置信度估计，提升调度人员信任度。其三，融合粒度为逐小时权重分配，未显式建模极端天气事件的突变与持续性，可探索事件级或概率化融合，并结合不确定性量化给出区间预测。其四，框架以多个预报模型为工具专家，未来可引入在线学习与专家动态增删机制，适应模型退化或新模型接入；同时可研究推理延迟与精度的更优权衡，以及将智能体决策与下游调度优化闭环联合，验证实际电网收益。

### Q6: 总结一下论文的主要内容

论文针对极端天气下风电功率预测问题：单一模型难以在不同天气情境和预测时段保持稳定精度，而现有融合方法只在预设流程内调整权重，缺乏自主控制。为此提出WindSage，将多个独立训练好的预测模型视为固定工具专家，把专家融合建模为序贯决策任务，让大语言模型自主决定融合过程。方法采用两阶段学习：第一阶段通过数值监督（预测误差与Oracle权重）让模型从历史功率、气象信息和专家预测中学习逐小时融合权重，建立工具使用能力；第二阶段基于策略快照的迭代自训练，利用智能体自身执行反馈为动作选择、权重调整和候选审查提供监督，并引入历史经验检索与逐小时候选审查。在六个风电站（寒潮、覆冰、台风）上的实验表明，WindSage在MAE和RMSE上均优于所有对比基线，相对最佳单一专家平均降低6.66%和5.40%，相对最佳智能体基线降低5.79%和4.88%，且推理延迟和峰值GPU显存更低。
