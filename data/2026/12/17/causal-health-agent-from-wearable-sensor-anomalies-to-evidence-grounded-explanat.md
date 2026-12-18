---
title: "Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations"
authors:
  - "Farnaz Sadat Mirnezami"
  - "Heidar Davoudi"
  - "Ali Neshati"
date: "2026-12-17"
arxiv_id: "2612.27764"
arxiv_url: "https://arxiv.org/abs/2612.27764"
pdf_url: "https://arxiv.org/pdf/2612.27764v1"
categories:
  - "cs.AI"
  - "cs.HC"
  - "cs.LG"
tags:
  - "Agentic Time Series"
  - "可穿戴传感器异常检测"
  - "因果推断"
  - "证据路由"
  - "自然语言报告生成"
  - "LLM健康解释"
  - "RAG"
  - "可解释诊断"
  - "医疗证据验证"
  - "时序异常解释"
relevance_score: 8.5
---

# Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations

## 原始摘要

Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contributed to those changes, and determining whether such relationships are supported by medical evidence, remains underexplored. To address this challenge, we present Causal Health Agent, a personalized framework that connects smartwatch anomalies with lag-aware temporal causal structure, ranks candidate upstream explanations, verifies the resulting pathways against medical evidence, and generates evidence-grounded health narratives. We evaluate the framework on longitudinal smartwatch data by assessing the performance of its individual components, comparing approaches for retrieving medical evidence, and evaluating the generated health narratives through automated assessment and physician evaluation.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决如何将智能手表检测到的个体生理异常转化为可解释、有医学证据支撑的健康归因说明这一核心问题。研究背景在于，智能手表已能持续采集心血管、睡眠、体力活动等纵向健康数据，但传感器只能提示“什么发生了变化”（如静息心率升高、睡眠时长下降），却无法回答对个人更有意义的问题：是什么因素导致了这一变化、相关特征如何随时间演化、以及这种关系是否有医学依据。现有方法的不足体现在四方面：异常检测需个性化，因为对某人异常的值对他人可能正常；识别可能原因需跨多个健康特征进行时间推理，因为异常可能有多个时间上先行的候选因素；数据驱动的关系未必具有医学依据，需独立对照医学证据核查；分析结果还需转化为用户可理解的解释，而无约束的 LLM 生成可能引入缺乏支撑的因果或医学断言。因此，本文提出 Causal Health Agent 框架，将纵向手表观测转化为个性化、有证据支撑的健康解释：检测个体时间模式偏离、构建参与者特定的滞后感知因果图、排序候选上游路径、对照医学证据验证，并约束 LLM 仅用于查询处理与叙事生成，从而在保证因果与证据可靠性的前提下生成可解释的健康叙述。

### Q2: 有哪些相关研究？

相关研究主要分为三类。第一类是穿戴设备健康异常检测。Health-LLM在多个穿戴数据集上评测LLM的健康预测能力，但不涉及异常检测与因果分析；Zhang等人结合穿戴信号与特征重要性归因进行行为异常检测，但其解释指向预测贡献特征而非生理特征间的有向关系；Chronos提供零样本时序预测但未显式建模特征间结构；OracleAD最接近本文问题，它学习正常多变量行为的时间表示与稳定潜在结构，用预测与结构偏差做异常检测和嵌入级根因识别，但其因果表示为潜在结构而非命名生理特征上的显式滞后有向图，且不做医学证据验证与证据支撑的解释生成。第二类是时序因果发现与根因分析，包括Granger因果、PCMCI、VARLiNGAM、DYNOTEARS等，它们在滞后、瞬时、非线性与高维关系假设上各异；PerCaM-Health通过患者特异性证据与滚动更新将群体因果图个性化，Yang和Rahmani从血糖、饮食与活动数据构建个体因果图并用LLM排序因果路径，但二者均未从个性化穿戴异常检测出发，也未独立验证因果路径的医学证据；CADET等根因分析方法可沿图定位上游原因，但主要面向穿戴健康之外场景。第三类是LLM个人健康数据推理，PHIA结合迭代推理、代码生成与网络搜索，PHIA+引入检索增强医学知识，WAG构建个性化语义知识图谱，Causal-LLM用显式因果图约束LLM推理但假设图已给定。本文与上述工作的区别在于将异常检测、显式时序因果发现、上游路径排序、路径级医学证据验证与受约束叙事生成统一于一个框架。

### Q3: 论文如何解决这个问题？

论文提出一个六阶段个性化框架，将可穿戴传感器异常转化为有医学证据支撑的解释。整体上，阶段1与阶段2并行处理每位参与者的智能手表数据，分别生成个性化异常指示和时序因果图；阶段3融合二者排序候选根因；阶段4与阶段5将选定因果路径转为医学验证查询并评估支持证据；阶段6基于已验证发现生成个性化叙述。关键约束是：异常检测、因果发现与根因排序（阶段1–3）不使用LLM，LLM仅用于查询构建、证据评估和叙述生成，且每个阶段都产出可检查的中间产物。

主要模块包括：阶段1用十种检测器（统计、距离、预测、重建四类）对九个特征逐日检测异常，最终选用SARIMA；阶段2用VARLiNGAM为每位参与者构建带滞后、效应强度和显著性的有向因果图；阶段3从异常节点反向DFS提取祖先子图，枚举简单路径，并用RCRS评分——对路径各边归一化强度除以(1+滞后)后取平均，奖励强因果、短滞后、短路径，取每个候选根因的最高分路径排序；阶段4将因果路径转为结构化医学查询；阶段5限定在16个可信医学来源内通过Tavily检索，由LLM给出支持、矛盾或不确定的判定及证据摘要；阶段6仅对已验证发现生成叙述并输出置信度。

创新点在于：面向个体保留纵向序列而非跨人合并，实现个性化异常与因果结构；设计RCRS将因果强度与时间滞后显式结合用于根因排序；以图感知查询保留多步时序结构，并在受控来源下比较五种查询策略，确保证据可追溯。

### Q4: 论文做了哪些实验？

论文在PMData纵向智能手表数据上对框架各阶段分别评估。第一阶段异常检测比较Z-score、SARIMA、ARIMA、Forecast-AR、Chronos、LSTM、Isolation Forest、Autoencoder、LSTM-Autoencoder、TranAD-simplified十种方法，采用无标签跨检测器一致性与注入6个合成点异常的精确率/召回率/F1两项设置；SARIMA综合最优（一致性0.936、F1 0.652），被选为默认检测器。第二阶段因果发现比较VARLiNGAM、DYNOTEARS、Granger、PCMCI及Pearson基线，用跨方法一致性、滚动稳定性（60天窗口、20天步长Jaccard）和数据增长收敛性评估；VARLiNGAM一致性0.872、平均12.9条边，被选为默认方法。第三阶段根因排序在约150个异常案例、13名参与者、9个特征上比较RCRS与Random、PageRank、In-Degree、Marginal-Score，RCRS取得Top-1 0.44、Top-K 0.56。第四阶段查询生成用RAGAS比较Template、Multi-hop、LLM-based、Graph-aware与ReAct+Graph-aware，后者三项指标最高（Faithfulness 0.929、Answer Relevance 0.590、Context Precision 0.949）。第六阶段叙事生成由Claude Opus 5按10维1–5分评分，并由两名医生独立复评五种候选模型。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向主要包括：其一，因果发现依赖观测数据，滞后感知因果图仍可能受混杂因素（如用药、环境、心理压力）影响，未来可引入干预性实验、工具变量或负对照暴露来增强因果可信度；其二，证据检索与验证目前以医学文献为主，缺乏对证据等级、时效性与个体适用性的细粒度建模，可探索分层证据评分与不确定性传播机制；其三，评估以自动指标和医生评分为主，缺少真实用户长期使用与临床结局验证，未来可开展前瞻性用户研究和随机对照试验；其四，框架尚未闭环，可加入反事实解释、可操作的个性化建议生成以及用户反馈驱动的因果图在线更新；其五，跨设备、跨人群的泛化性与隐私保护（联邦学习、差分隐私）也值得进一步研究。

### Q6: 总结一下论文的主要内容

本文提出 Causal Health Agent，一个将智能手表异常转化为有证据支撑的个性化健康解释的框架。问题定义是：如何把个体可穿戴设备的异常模式，转化为可解释的潜在成因，并验证这些关系是否有医学证据支持。方法上，框架包含六个阶段：个性化异常检测（比较十种检测器，选用 SARIMA）、构建个体化滞后感知因果图（比较四种因果发现方法，选用 VARLiNGAM）、基于图遍历与根因排序分数 RCRS 对候选上游成因排序、将因果路径转为结构化医学查询、检索并核验医学证据、最后由 LLM 生成受约束的个性化叙述。主要结论：SARIMA 在异常检测上综合表现最佳；VARLiNGAM 在一致性与图丰富度间取得平衡；RCRS 在有限历史下排序稳定性优于随机、PageRank 等基线；ReAct + Graph-aware 查询策略在 RAGAS 三项指标上最优；五种 LLM 生成的叙述在安全性、清晰度、个性化上得分较高，可操作性与完整性相对较弱。该工作为可穿戴健康监测提供了可解释、可核验的因果分析范式。
