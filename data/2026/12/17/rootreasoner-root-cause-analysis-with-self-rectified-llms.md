---
title: "RootReasoner: Root Cause Analysis with Self-Rectified LLMs"
authors:
  - "Pengcheng Zhang"
  - "Hui He"
  - "Yi Zhang"
  - "David Lo"
  - "Debin Gao"
  - "Guansong Pang"
date: "2026-12-17"
arxiv_id: "2612.28117"
arxiv_url: "https://arxiv.org/abs/2612.28117"
pdf_url: "https://arxiv.org/pdf/2612.28117v1"
categories:
  - "cs.AI"
tags:
  - "Root Cause Analysis"
  - "LLM Reasoning"
  - "Chain-of-Thought"
  - "Self-Rectification"
  - "Telemetry Analysis"
  - "Failure Diagnosis"
  - "Heterogeneous Multi-Source Data"
  - "Long Temporal Horizon"
  - "Diagnostic Evidence Integration"
  - "Self-Evolution"
  - "Token-Level Optimization"
  - "Industrial Fault Diagnosis"
relevance_score: 8.5
---

# RootReasoner: Root Cause Analysis with Self-Rectified LLMs

## 原始摘要

Despite significant advances in reasoning capabilities, large language models (LLMs) still struggle to reason over heterogeneous multi-source telemetry streams and integrate diagnostic evidence across long temporal horizons in root cause analysis (RCA). Consequently, LLMs often lack the reliable reasoning processes necessary for accurate failure diagnosis. While a straightforward solution is to use large-scale, fine-grained, human-annotated reasoning data to adapt LLMs for RCA, generating such supervision data is prohibitively costly. In this paper, we propose \textbf{RootReasoner}, a novel LLM reasoning framework for RCA, which synthesizes RCA-structured reasoning rationale with fine-grained distribution optimization-based self-rectification to address these challenges. The basis of RootReasoner is a novel \textbf{RCA-specific rationale chain-of-thought (CoT)} schema that decomposes the reasoning over the long-horizon, heterogeneous telemetry into a sequence of progressive, system-transferable stages for RCA. To ensure reliable execution under this reasoning schema, a fine-grained \textbf{self-rectification mechanism} is further introduced to directly optimize token-level distributions throughout the generated reasoning trajectory. Together, RootReasoner offers a principled approach for reliable RCA reasoning without requiring human-annotated reasoning data. Extensive experiments on four datasets from diverse RCA domains show that RootReasoner substantially outperforms conventional and LLM-based methods in root cause diagnosis and localization, delivering average gains of 16.96\%, 27.05\%, and 23.98\% in location accuracy, type accuracy, and macro-F1, respectively.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于软件系统根因分析（RCA）中，大语言模型难以对异构多源遥测数据（指标、日志、追踪）进行长时程推理并整合诊断证据的问题。现有方法存在明显不足：传统RCA方法多基于单一遥测源，依赖依赖图分析或因果发现，无法联合利用多源互补证据；部分多源集成方法又依赖特定系统的专门设计，缺乏对大规模异构遥测诊断证据的统一理解；基于LLM的方法（如RCAgent等）虽引入工具调用，但RCA推理过程仍高度隐式，难以整合异构证据并开展长时程推理；近期结构化方法（如LogReasoner、FoundRoot）则局限于单一数据源，依赖特定推理模板或人工标注，可迁移性差。此外，获取细粒度人工标注推理数据成本极高，而仅提供多源遥测并不保证模型能有效利用——实验显示基座模型在多源输入下故障类型识别甚至不升反降。因此，本文的核心问题是：如何在不依赖人工标注推理数据的前提下，让LLM对长时程异构多源遥测进行结构化、可靠且可迁移的RCA推理，准确识别故障类型并定位根因组件。

### Q2: 有哪些相关研究？

相关工作主要分为三类。方法类方面，传统RCA分为单源与多源两种范式：单源方法包括基于图的指标方法（因果发现、依赖图分析与PageRank/重构排序）、日志序列比对方法以及基于trace的请求路径与延迟定位；多源方法如LagRCA将交互trace与指标结合以恢复时变拓扑。应用类方面，LLM-based RCA将LLM用于日志语义诊断解读与知识增强建模，并有agent方法通过工具交互支持指标或多源RCA；FoundRoot则构建结构化深度思考的LLM，但仅依赖指标数据，局限于服务/资源级定位。评测与训练类方面，蒸馏式后训练包括序列级SFT蒸馏与OPD式token级分布对齐，后者在数学与代码任务有效，但在多源RCA的token级教师监督仍缺乏探索。本文与上述工作的区别在于：提出RCA专用rationale CoT模式，将长时程异构遥测推理分解为渐进、可迁移阶段，并以细粒度自校正机制在token级分布上优化推理轨迹，无需人工标注推理数据，且覆盖多类异常与多源场景，突破了FoundRoot仅限指标数据的局限。

### Q3: 论文如何解决这个问题？

RootReasoner采用两阶段框架解决LLM在根因分析中推理不可靠且人工标注推理数据成本高昂的问题。整体框架将RCA建模为条件生成问题，LLM自回归生成推理轨迹z后再推断根因类型与位置标签y。

第一阶段为RCA先验引导的推理链生成。核心创新是设计RCA专用CoT模式，将长时程异构遥测数据上的推理分解为六个渐进且可迁移的阶段：目标情境化（回忆故障类型先验）、遥测理解（分析多源数据及依赖关系）、可疑扫描（识别异常模式）、位置回溯（沿trace反向定位）、干扰消除（剔除不一致候选）和根因结论。为解决拒绝采样效率低的问题，提出合理化方法：先让教师LLM在给定真实标签下反向探索遥测与根因的关联得到分析响应r*，再正向重构推理链(z,y)，从而自动合成SFT数据训练学生模型，无需人工标注推理过程。

第二阶段为细粒度自校正机制。学生模型采样生成原始CoT后，教师模型以第一阶段复用的合理化输入X*与响应r*作为辅助证据，提供token级监督分布，通过最小化JS散度损失对学生逐token分布进行校正，修正推理轨迹中的局部偏差。该机制无需外部大模型或人工监督，即可实现可靠的RCA推理。

### Q4: 论文做了哪些实验？

论文在四个多源遥测根因分析数据集上开展实验：NeZha（101个故障、4类根因、1869个样本）、AIOps2022（204个故障、11类、2934个样本）、DeepHunt（160个故障、11类、2393个样本）和AIOps2025（170个故障、7类、1688个样本），均按故障注入不重叠划分训练/测试集。对比方法分三类：传统RCA模型（CausalRCA、LagRCA、NeZha）、开源LLM（Qwen3-30B-A3B-Instruct、Qwen3.5-35B-A3B、Qwen3.5-9B、Ministral系列、GLM-4.7-Flash）和RCA专用LLM（RCA-Agent、FoundRoot-14B）。评价指标为根因定位准确率L_Acc、类型准确率T_Acc和类型宏F1（T_F1）。主要结果：RootReasoner（基于Qwen3.5-9B）在全部数据集和指标上均最优，如NeZha上L_Acc 89.23%、T_Acc 86.16%、T_F1 81.50%，AIOps2022上分别为86.24%、75.15%、66.61%；平均较基线提升16.96%、27.05%、23.98%，并超过更大的Qwen3.5-35B-A3B与GLM-4.7-Flash（平均增益24.9%、30.0%、27.2%）。消融实验验证了RCA专用CoT与自校正模块的有效性；跨数据集零样本实验显示在DeepHunt上T_Acc提升83.9%、L_Acc提升20.6%；并对比了DPO与OPD自校正机制。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在：其一，RCA-specific rationale CoT schema 虽将长时程异构遥测分解为渐进阶段，但阶段划分与迁移性依赖人工设计的结构先验，面对拓扑差异极大的系统时可能失效；其二，自校正机制在 token 级分布上优化，缺乏对推理链整体逻辑一致性的显式约束，可能陷入局部修正而忽略全局因果链错误；其三，实验仅在四个数据集上验证，跨系统泛化能力尚未充分检验。未来可探索：①引入可学习的阶段划分或图结构先验，使 CoT schema 自适应不同微服务架构；②将自校正与因果发现结合，对推理轨迹施加反事实一致性约束；③构建跨系统多源遥测的预训练目标，如掩码遥测重建与故障注入自监督，以增强迁移性；④研究推理链的可解释性评估指标，量化各阶段证据贡献，提升诊断可信度。

### Q6: 总结一下论文的主要内容

RootReasoner 针对大语言模型在异构多源遥测数据上进行根因分析（RCA）时难以跨长时间跨度整合诊断证据、缺乏可靠推理过程的问题，提出了一种无需人工标注推理数据的 LLM 推理框架。其核心方法包含两部分：一是设计 RCA 专用的推理链（CoT）模式，将长时程、异构遥测上的推理分解为渐进式、可跨系统迁移的阶段序列；二是引入基于细粒度分布优化的自校正机制，在生成推理轨迹过程中直接优化 token 级分布，确保推理模式被可靠执行。在四个不同 RCA 领域数据集上的实验表明，RootReasoner 在根因诊断与定位上显著优于传统方法和基于 LLM 的方法，在定位准确率、类型准确率和宏 F1 上分别平均提升 16.96%、27.05% 和 23.98%。该工作为跨系统、多源遥测的 RCA 专用预训练奠定了基础。
