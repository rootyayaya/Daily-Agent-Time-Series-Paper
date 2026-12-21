---
title: "R$^2$-Transfer: Evidence-Grounded Verbal Reflection for Cross-City Few-Shot Forecasting"
authors:
  - "Haichen Lyu"
  - "Tong Li"
  - "Bo Liu"
  - "Lik-Hang Lee"
  - "Ning Yang"
  - "Zhu Xiao"
  - "Zhuo Tang"
  - "Kenli Li"
date: "2026-12-18"
arxiv_id: "2612.30525"
arxiv_url: "https://arxiv.org/abs/2612.30525"
pdf_url: "https://arxiv.org/pdf/2612.30525v1"
categories:
  - "cs.CL"
tags:
  - "verbal reflection"
  - "evidence grounding"
  - "few-shot forecasting"
  - "cross-city spatio-temporal"
  - "LLM agent"
  - "memory"
  - "reasoning traces"
  - "self-evolution"
  - "prompt refinement"
  - "rollback"
relevance_score: 7.5
---

# R$^2$-Transfer: Evidence-Grounded Verbal Reflection for Cross-City Few-Shot Forecasting

## 原始摘要

Cross-city few-shot forecasting transfers spatio-temporal knowledge to data-scarce cities, yet adaptation under limited target-city feedback faces attribution ambiguity and uncertain edit applicability. In this paper, we propose R$^2$-Transfer, an evidence-grounded verbal reflection framework that learns reliably from cross-city errors. Specifically, to resolve attribution ambiguity, R$^2$-Transfer retrieves aligned entries from a knowledge base and generates forecasts with explicit reasoning traces, grounding targeted updates in verifiable evidence. To address uncertain applicability, R$^2$-Transfer stores context-specific lessons as conditional verbal memories, refines prompts for recurring biases, and filters unstable edits via bounded checks and rollback. Evaluated on three cross-city benchmarks, R$^2$-Transfer outperforms state-of-the-art baselines on 15 of 18 few-shot evaluations. Further analyses confirm the necessity of reasoning traces, verbal guidance, and targeted multi-component reflection, while demonstrating strong portability across diverse LLM backbones. Our source code is available at: https://anonymous.4open.science/r/anonym261B

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于跨城市少样本时空预测问题。研究背景是：城市交通管理、共享单车调度等应用需要精准的时空预测，但许多城市因传感成本与隐私限制而数据稀缺，因此跨城市少样本预测通过从数据丰富城市迁移知识来缓解这一问题。然而，现有方法存在两方面不足：其一，在有限的目标城市反馈下，预测失败存在归因歧义——仅凭数值误差无法判断失败是源于知识库未覆盖、检索遗漏还是推理误用，而现有仅检查最终输出的LLM反思方法缺乏显式中间证据来区分这些原因；其二，从稀疏失败中提取的修正面临适用性不确定的问题，不同城市、区域和时段可能历史相似但未来演化分化，基于单次失败的全局编辑容易破坏无关任务，在仅有数天适配数据和零测试时反馈的条件下尤为不稳定。本文要解决的核心问题是：如何在有限目标城市反馈下，可靠地从跨城市预测误差中学习，既消除归因歧义，又避免不确定修正带来的不稳定。为此，作者提出R²-Transfer框架，通过检索对齐条目并生成显式推理轨迹为更新提供可验证证据，同时将上下文相关的修正存储为条件化语言记忆，并通过有界检查与回滚过滤不稳定编辑。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类上，早期跨城市预测通过区域对齐、图迁移、模式库、城市知识图谱和条件扩散实现知识迁移，后续工作采用大规模时空预训练提升跨城市泛化能力；由于全局参数压缩会混合无关源域模式，检索增强方法为每个预测任务选择相关历史模式，LLM 进一步利用语义推理将检索样例与目标城市上下文结合。应用类上，时空预测支撑交通管理、共享单车调度、设施访问估计与异常分析等城市场景，跨城市少样本预测被视为缓解目标城市数据稀缺的关键方案。评测与反思类上，近期研究探索面向 LLM 迭代改进的语言化反思，以及由误差驱动的提示或记忆精炼用于 LLM 预测。与上述工作相比，本文指出既有 LLM 反思方法仅检查最终输出，缺乏显式中间证据，难以区分知识覆盖、检索选择与推理利用三类归因，且从稀疏失败中提取的全局修正存在适用性不确定、易破坏无关任务的问题。R²-Transfer 的区别在于：以检索对齐条目和显式推理轨迹为可验证证据进行定向反思，将修正存为带适用条件的条件式语言记忆，并通过有界检查与回滚过滤不稳定编辑，在测试前冻结全部状态。

### Q3: 论文如何解决这个问题？

R²-Transfer 通过构建一个“证据锚定”的语言反思框架来解决跨城市少样本预测中归因模糊与编辑适用性不确定两大难题。整体框架围绕一个有界知识库 B 和可检查的语言反思闭环组织。知识库中的每条记录将数值序列与时间/空间嵌入及可读语义（周期相位、趋势、统一POI功能类别）配对，并通过有界准入策略保持紧凑。检索阶段采用由粗到细流程：先以时间嵌入的近似最近邻搜索筛选候选集，再分别从文本时间语义、统一空间语义和对齐空间嵌入三个视角独立重排，最终由检索记忆 M_RT 中权重最高的视角提名单条增强条目，为下游预测提供干净的多步参考轨迹和可追溯的证据链。预测阶段，LLM 在单次调用中联合生成全部预测值与结构化自然语言推理轨迹，并以预测记忆 M_P 中的条件化语言经验及提示 π_P 为条件，避免自回归误差累积，同时让模型显式评估检索质量、记录类比推理链并检查适用条件。适应阶段的核心是证据锚定的反思循环：当预测误差超过近期误差EMA的动态阈值时触发反思，LLM 检查推理轨迹将失败归因于知识库不足、检索错配或类比预测偏差三类之一，并仅对单一组件执行局部更新——分别表现为记录欠服务查询模式、调整视角权重、写入带适用条件的语言记忆或修订提示指令。所有更新须通过格式、步长与提示安全性的有界检查，并在观察窗口内验证泛化效果，未降低误差则回滚，从而在有限目标城市反馈下保证适应稳定性。创新点在于以显式推理轨迹支撑可验证的归因、条件化语言记忆与单组件定向反思，以及有界检查加回滚的稳定适应机制。

### Q4: 论文做了哪些实验？

论文在三个真实跨城市基准上开展实验，涵盖交通速度预测与共享单车需求预测两类任务：METR-LA→PEMS-BAY（M-P）、Didi-Shenzhen→Didi-Chengdu（S-C）和NY Bike→DC Bike（N-D）。源城市前90%时间线初始化知识库，后10%作预热；目标城市仅提供前三天训练数据作少样本适配，最后10%为测试集，历史与预测窗口均为12步。对比13个基线（History Average、ARIMA、DCRNN、GWN、DSTAGNN、FOGS、TransGTR、TPB、GPD、UniST、UrbanGPT、BIGCity、XRAG4TS），默认使用GPT-o1且不微调，以MAE/RMSE报告五次运行均值与标准差。主要结果：R²-Transfer在18项少样本评估中15项最优；相比UrbanGPT，M-P上60分钟MAE和RMSE分别降低19.40%和21.55%；零样本迁移下在12项评估中胜出11项。消融实验显示去除RAG、语义重排、空间对齐、反思、语言引导或推理轨迹均导致精度下降，其中w/o Verbal Guidance在M-P的15/60分钟误差最大，w/o Reasoning Trace短时MAE最差。反思策略对比中，R²-Transfer的MAE@12在M-P为2.41、N-D为1.81，优于随机反思、FLAIRR-TS和打乱推理轨迹。跨8个冻结LLM骨干测试显示GPT-5最优（60分钟MAE 2.37/RMSE 4.11，延迟22.7秒，成本$15.74/千次查询），验证了可移植性与精度-成本权衡。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在四方面：一是推理延迟与成本高于轻量图网络，且精度随LLM骨干波动；二是检索效果依赖源城市观测与空间元数据的覆盖和质量，噪声元数据、缺失POI或跨城市感知设施与出行动态差异会削弱类比有效性；三是知识库、语言记忆与提示在测试前冻结，难以应对部署后的突变分布漂移；四是评估仅覆盖三个城市对、交通速度与单车需求两类任务，POI语义仅在单车需求基准上考察。未来可探索：设计轻量化检索与增量记忆更新机制，支持在线持续适应与漂移检测；引入元数据质量感知的检索加权与不确定性校准，降低对源城市覆盖的依赖；将跨城市对齐扩展到更广城市领域与严重域偏移场景；并系统研究不同LLM骨干的成本—精度权衡与蒸馏压缩方案。

### Q6: 总结一下论文的主要内容

本文提出R²-Transfer，一种面向跨城市少样本预测的基于证据的语言反思框架，旨在解决目标城市反馈有限时迁移学习中的归因模糊与编辑适用性不确定问题。方法上，该框架首先从知识库检索对齐条目，并生成带显式推理轨迹的预测，使针对性更新建立在可验证证据之上；其次将上下文相关的经验存储为条件式语言记忆，针对反复出现的偏差优化提示，并通过有界检查与回滚机制过滤不稳定的编辑。在三个跨城市基准上，该方法在18项少样本评估中的15项优于最先进基线，尤其在中长预测跨度上表现突出。进一步分析证实了推理轨迹、语言引导与针对性多组件反思的必要性，并展示了跨不同LLM骨干的良好可移植性，凸显了基于证据的语言反思在目标数据稀缺场景下实现可靠跨城市预测的潜力。
