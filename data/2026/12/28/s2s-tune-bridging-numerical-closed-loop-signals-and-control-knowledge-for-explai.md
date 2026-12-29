---
title: "S2S-Tune: Bridging Numerical Closed-Loop Signals and Control Knowledge for Explainable Tuning of Model Reference Adaptive Control"
authors:
  - "Haoran Zhang"
  - "Jiaqi Yue"
  - "Chunhui Zhao"
date: "2026-12-28"
arxiv_id: "2612.44873"
arxiv_url: "https://arxiv.org/abs/2612.44873"
pdf_url: "https://arxiv.org/pdf/2612.44873v1"
categories:
  - "eess.SY"
tags:
  - "时序语义报告生成"
  - "自然语言解释"
  - "LLM用于控制调参"
  - "RAG知识检索"
  - "可解释诊断"
  - "闭环信号分析"
  - "工业控制"
  - "证据路由"
  - "信号到语义"
relevance_score: 8.5
---

# S2S-Tune: Bridging Numerical Closed-Loop Signals and Control Knowledge for Explainable Tuning of Model Reference Adaptive Control

## 原始摘要

Decades of research and engineering practice in model reference adaptive control (MRAC) have yielded substantial knowledge about interpreting system behavior and improving control performance. However, relating this knowledge, largely expressed in natural language, to numerical closed-loop signals still relies heavily on human expertise. This paper proposes a Signals-to-Semantics framework (S2S-Tune) that automatically generates natural language interpretations and tuning advice for improving MRAC performance. The central idea is to use natural language as a common representation of observed system behavior and existing control knowledge. Specifically, control-performance operators extract numerical facts from closed-loop signals, and these facts are subsequently organized into a hierarchical semantic representation. A pretrained large language model then generates a natural language description of system behavior and a corresponding query for retrieving relevant control knowledge. Performance improvement advice is generated from the retrieved knowledge after its applicability is assessed against numerical facts and design information. A nonlinear simulation validates the ability of S2S-Tune to interpret system behavior and provide appropriate tuning advice. Physical experiments on a DC motor further demonstrate that S2S-Tune can accurately describe the control phenomena reflected in the closed-loop signals and support a gain adjustment that reduces the root-mean-square (RMS) tracking error by 88.7%.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决模型参考自适应控制（MRAC）中闭环数值信号与自然语言控制知识之间难以自动关联的问题。研究背景是：MRAC 经过数十年研究已积累大量关于行为解释与性能改进的知识，但这些知识多以自然语言和数学形式记录在教材、论文中，而系统行为则由参考指令、状态、控制输入和自适应参数等时间序列信号记录。实践中，工程师需从信号计算性能指标、解释现象并依据控制知识选择调整方案，但对象动态、反馈控制与参数自适应之间的动态耦合使这一过程高度依赖人工经验。现有方法的不足在于：鲁棒自适应、L1自适应、预设性能控制等改进技术各自针对特定假设下的特定问题，工程师难以判断哪种方法适用于当前观测到的闭环行为；性能评估与智能整定方法（如最小方差基准、迭代反馈整定、强化学习PID整定、模糊自适应增益整定、贝叶斯优化等）虽能自动评估和改进性能，但其输出通常是数值指标或控制器参数，难以说明观测行为与性能问题的关系以及调整为何合理；近期LLM与RAG方法虽可用于时序解释和PID整定，但仍难以自动解释MRAC行为并识别真正适用的整定建议，因为语义相关的知识未必适用于当前系统。因此，本文的核心问题是：如何从MRAC闭环信号中自动提取可解释的行为描述，并将自然语言控制知识与定量数值事实、系统设计信息相结合，评估知识的适用性，从而生成有证据支撑、可解释的性能改进整定建议。

### Q2: 有哪些相关研究？

相关研究可分为三类。方法类方面，鲁棒自适应控制、L1自适应控制和预设性能控制等改进MRAC性能的方法，各自针对特定假设下的性能问题，但需要工程师判断其适用性；迭代反馈调优、虚拟参考反馈调优、强化学习PID调优、模糊自适应增益调优和贝叶斯优化等自动调优方法能输出性能指标或控制器参数，但缺乏对“为何调整”的解释。评测与解释类方面，最小方差基准等控制性能评估技术量化控制回路与可达性能的差距，但同样不提供语义解释。LLM与知识增强类方面，ChatTS探索时序数据与LLM对齐，Hou等提出双环智能体时序描述框架，RAG使LLM引入外部知识，PIDAgent结合LLM智能体与RAG进行PID调优，Aydın等开发MRAC-LLM工具箱提供参考模型选择与自适应指导，Yue等提出面向工业维护决策的信号到语义框架。本文与上述工作的区别在于：首次将自动行为解释与可解释调优建议生成统一于MRAC，通过控制性能算子提取数值事实并组织为分层语义表示，再结合知识适用性评估机制，弥合语义相关性与实际适用性之间的鸿沟，输出带证据和知识来源的调优建议。

### Q3: 论文如何解决这个问题？

论文提出S2S-Tune框架，以自然语言作为观测系统行为与既有控制知识的共同表示，打通数值闭环信号与控制知识之间的鸿沟。整体框架包含三个核心环节。首先，控制性能算子从闭环信号中提取数值事实：计算算子Φ从响应区间提取数值特征向量z_k（如跟踪误差、恢复时间、参数更新活跃度等），判断算子P基于这些特征评估准则并输出取值于{真、假、未定}的判断状态向量s_k，二者连同作用域、单位与证据引用构成控制事实记录F_k。其次，语义描述库Σ通过映射H_Σ将F_k与设计信息组织为四层语义记录S_k：运行上下文、闭环响应形态、关键响应事件、瞬态性能与更新活跃度，各层共享同一时间区间与事实，既支撑语言生成又保留适用性评估所需证据。预训练LLM据此生成自然语言描述D与检索查询q，并通过证据链接E_D将D中每条陈述回溯到F_k进行一致性校验与纠错。再次，知识引导的调参建议模块：预训练句编码器以余弦相似度从控制知识库K中检索最相关的M条知识条目（含现象描述、建议、适用条件与来源），适用性评估器Eval读取F_k与设计信息逐条检验条件，输出满足、条件性、排除三种状态，最终由LLM组织为带证据与来源的调参报告R。创新点在于：以自然语言统一数值事实与控制知识；分层语义表示兼顾可解释性与事实可追溯；条件性状态显式标识缺失证据；并给出适用性状态对数值扰动的保持性命题与证据细化单调性命题，为建议的鲁棒性与可验证性提供理论依据。

### Q4: 论文做了哪些实验？

论文通过非线性MRAC仿真和直流电机物理实验评估S2S-Tune。仿真对象为二阶非线性角度跟踪系统，含三个未知系数，指令在0、12、24、36、48秒切换，共四个响应区间，初始自适应增益Γ=0.03I。S2S-Tune使用GPT-5.6生成自然语言描述与检索查询，采用all-MiniLM-L6-v2编码器（384维嵌入）和余弦排序，共享知识库含15条条目，每次评估前5条。仿真中四个响应均未在10秒期限内恢复，系统判定参数更新“显著减弱但仍活跃”，并推荐MRAC-K3提高增益。专家将Γ从0.03I调至I后，四个响应分别在3.23、5.29、4.39、4.23秒内恢复，全部满足期限；角度误差RMS从1.4000降至0.0828 rad（降94.1%），速率误差RMS从0.9091降至0.1538 rad/s（降83.1%），输入总变差降69.0%。电机实验在STM32F103C8T6平台上以20ms采样执行MRAC，对比P1（Γ=0.3I₂）与P2（Γ=100I₂），S2S-Tune准确描述控制现象并支持增益调整，使RMS跟踪误差降低88.7%。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要在于：知识库仅含15条人工整理的条目，覆盖的MRAC现象有限，且依赖专家手工定义适用条件与来源，扩展成本高；检索采用固定预训练句编码器的余弦相似度，对领域术语和语义细微差异的区分能力有限；适用性评估中的“条件满足/待定”状态依赖设计信息完整度，实际工程中鲁棒性、未建模动态等证据常缺失，导致建议停留在条件态；验证仅限非线性仿真与单一直流电机实验，未覆盖多变量、时变或强非线性对象。未来可探索：用LLM自动从文献抽取并结构化知识条目，构建可自扩展的知识库；引入检索重排与领域微调嵌入提升匹配精度；将适用性评估与在线不确定性量化结合，输出带置信度的建议；把S2S-Tune嵌入闭环自适应调参，形成“解释—建议—验证—更新”的迭代工作流；并在多类执行器与真实工业场景中系统评估可解释性与调参收益的权衡。

### Q6: 总结一下论文的主要内容

本文提出S2S-Tune框架，旨在解决模型参考自适应控制（MRAC）中自然语言控制知识与数值闭环信号之间关联依赖人工经验的问题。问题定义为：如何自动解释MRAC闭环行为并生成可解释的调参建议。方法上，利用控制性能算子从闭环信号中提取数值事实与判断状态，组织为分层语义表示；再由预训练大语言模型生成系统行为的自然语言描述与检索查询，通过语义匹配检索控制知识，并结合数值事实与设计信息评估其适用性，最终生成带证据和知识来源的调参建议。主要结论：非线性仿真验证了框架能准确解释系统行为并给出合理建议，将自适应增益从0.03I调至I后角度误差RMS降低94.1%；直流电机物理实验中，框架准确描述控制现象并支持增益调整，使跟踪误差RMS降低88.7%。该工作首次将自动行为解释与可解释调参建议生成集成于MRAC，具有重要意义。
