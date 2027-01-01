---
title: "Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models"
authors:
  - "A. F. M. Farhad"
  - "Sukanta Nath"
  - "Dipta Dhar"
  - "Md Sadman Hafiz"
date: "2026-12-31"
arxiv_id: "2612.50131"
arxiv_url: "https://arxiv.org/abs/2612.50131"
pdf_url: "https://arxiv.org/pdf/2612.50131v1"
categories:
  - "cs.LG"
  - "cs.CL"
tags:
  - "LLM故障诊断"
  - "预测性维护"
  - "工业传感器解释"
  - "步骤级评估"
  - "数值推理"
  - "工具调用"
  - "SHAP可解释性"
  - "诊断报告生成"
  - "AI4I 2020"
  - "验证器"
relevance_score: 7.5
---

# Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models

## 原始摘要

Large language models (LLMs) are increasingly proposed as diagnostic assistants in industrial automation, yet their ability to execute deterministic physical rules remains insufficiently evaluated at the reasoning-step level. This study addresses fine-grained fault diagnosis using the AI4I 2020 benchmark dataset, covering five machine failure modes with differing arithmetic complexity. We propose a five-stage waterfall verification framework: rule coverage, value extraction, computation, threshold comparison, and diagnostic compilation, to identify the earliest source of diagnostic errors in generative models. Two cost-effective models, GPT-4o-mini and Gemini 2.5 Flash, are evaluated under four progressively augmented prompt conditions; Llama 3.3 70B and GPT-5.6 Luna provide cross-model validation under the rules-only condition. Diagnostic errors are mainly confined to the computation stage and follow an arithmetic complexity gradient. Failure patterns are model-specific: GPT-4o-mini exhibits variable truncation, omitting computation operands in 54.45% of power-failure calculations, whereas Llama 3.3 70B exhibits formula-punting, returning unevaluated expressions in 68.9% of responses. Neither pattern is observed in Gemini 2.5 Flash or GPT-5.6 Luna. Adding SHAP feature attributions produces statistically significant but directionally inconsistent diagnostic changes in GPT-4o-mini, while no significant effect is found for Gemini 2.5 Flash. Self-reported confidence does not reliably track computational correctness. Schema sensitivity varies by fault type. Finally, an external calculator eliminates computation errors for GPT-4o-mini, though errors remain at threshold comparison. These findings show that model-specific process evaluation can improve generative AI reliability in industrial diagnostic workflows.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于大语言模型在工业预测性维护故障诊断中的可靠性问题。研究背景是：LLM 正被越来越多地提议作为工业自动化中的诊断助手，但现有评估多停留在最终诊断结果或二分类准确率层面，无法揭示模型在推理过程中何处出错。现有方法存在明显不足：一方面，二分类故障检测的高准确率不能等同于细粒度故障类型诊断的可靠性，尤其在类别高度不平衡的工业数据中，稀有故障类别的召回率可能为零；另一方面，LLM 生成的流畅解释并不代表其能正确执行确定性的物理规则，算术与多步推理错误可能在看似连贯的推理链中被掩盖，而链式思维提示也无法保证每一步中间结果正确。因此，本文的核心问题是：当要求 LLM 依据结构化工业数据和显式领域规则推断故障类型时，错误究竟起源于诊断流水线的哪个阶段；算术错误率是否随规则计算复杂度上升；不同模型的失败模式是否具有模型特异性；以及加入额外结构化上下文（如 SHAP 特征归因）能否可靠提升逐步诊断准确率。为此，作者提出五阶段瀑布式验证框架，将诊断拆解为规则覆盖、取值提取、计算、阈值比较和诊断汇编，以定位最早错误来源，并系统审计 LLM 诊断推理的可追溯性与正确性。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，监督学习（如XGBoost）在工业预测性维护的结构化传感器数据上表现优异，但黑箱特性阻碍了安全关键场景的应用，由此推动了XAI研究；然而特征归因向量难以转化为领域级退化机理解释，且LLM生成的叙述性解释存在“可解释性悖论”。LLM故障诊断方面，近期研究多将LLM作为端到端诊断分类器，以精确率、召回率、F1等聚合结果指标评估，完全掩盖了中间推理幻觉，无法定位错误源于规则误解、数值提取、算术错误还是阈值误判。NLP基础研究显示，CoT提示虽能诱导逐步推理，但模型在数值计算上错误显著；PAL等框架主张将算术卸载给外部解释器，但审计无辅助执行仍是必要的。多步程序任务中LLM执行准确率随步骤数急剧下降，并出现提前终止、变量更新遗漏与级联错误传播。此外，长上下文存在“中间迷失”注意力衰减，严格JSON输出会带来“推理税”。评测类方面，对齐研究中的过程监督已被证明优于结果评估，但在工业数值推理诊断中应用尚少。本文与上述工作的区别在于：不再将LLM视为黑箱分类器，而是提出五阶段瀑布式验证框架，在推理步骤级别定位最早错误源，并系统考察渐进式上下文（公式、SHAP归因、ML预测）对计算可靠性的影响，填补了诊断归因缺口、渐进信息缺口与物理故障复杂度缺口。

### Q3: 论文如何解决这个问题？

论文提出五阶段瀑布式验证框架，将LLM的故障诊断推理链拆解为规则覆盖（S1）、数值提取（S2）、计算（S3）、阈值比较（S4）和诊断汇总（S5）五个顺序步骤，通过逐级比对中间结果定位最早出错环节。方法上选用AI4I 2020数据集，因其五类故障规则完全确定，可在每一步构造可复现的真值：HDF为简单减法、OSF为乘法加阈值、PWF涉及含π的多步运算，形成算术复杂度梯度；TWF为概率性故障、RNF为随机故障，分别用于检验模型对不确定规则与随机性的响应。实验设计四层递进提示条件（仅数据、数据+规则、+SHAP、+XGBoost预测），以隔离规则、可解释性与ML预测的边际影响；主评估采用GPT-4o-mini与Gemini 2.5 Flash两个生产级低成本模型，并用Llama 3.3 70B与GPT-5.6 Luna做跨模型验证，每样本三次调用取多数投票。创新点在于：以步骤级瀑布评估替代仅看最终标签的传统评测，揭示错误集中于计算阶段并随算术复杂度递增；识别出模型特异的失败模式（GPT-4o-mini的变量截断、Llama的公式悬置）；发现SHAP影响方向不一致、自报置信度不可靠；并验证外接计算器可消除计算错误但阈值比较错误仍存。

### Q4: 论文做了哪些实验？

论文基于AI4I 2020基准数据集开展细粒度故障诊断实验，覆盖五种算术复杂度不同的机器故障模式。实验设置采用五阶段瀑布式验证框架（规则覆盖、数值提取、计算、阈值比较、诊断汇编），以定位生成模型诊断错误的最早来源。评估对象包括两个低成本模型GPT-4o-mini和Gemini 2.5 Flash，在四种逐步增强的提示条件下测试；Llama 3.3 70B和GPT-5.6 Luna在仅规则条件下进行跨模型验证。主要结果：诊断错误主要集中在计算阶段，并呈算术复杂度梯度；失败模式具有模型特异性——GPT-4o-mini出现变量截断，在54.45%的功率故障计算中遗漏操作数，而Llama 3.3 70B出现公式推诿，在68.9%的响应中返回未求值表达式，这两种模式在Gemini 2.5 Flash和GPT-5.6 Luna中均未观察到。加入SHAP特征归因对GPT-4o-mini产生统计显著但方向不一致的诊断变化，对Gemini 2.5 Flash无显著影响。自报置信度不能可靠反映计算正确性。模式敏感性因故障类型而异。外部计算器可消除GPT-4o-mini的计算错误，但阈值比较阶段仍存在错误。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向主要包括：其一，评测仅基于AI4I 2020单一合成基准，故障模式与规则数量有限，未来需在真实工业多源数据、更复杂物理规则链上验证瀑布框架的泛化性；其二，仅覆盖四种模型且部分模型仅在rules-only条件下交叉验证，提示增强与工具调用的组合效应尚未系统研究；其三，外部计算器虽消除计算错误却仍残留阈值比较错误，说明“工具调用+步骤级校验”的混合架构值得深入，例如在阈值比较阶段引入符号执行或确定性规则引擎；其四，SHAP归因导致方向不一致的诊断变化，提示可解释性注入方式需设计更稳健的呈现策略；其五，自报置信度与计算正确性脱钩，可探索基于过程信号（如操作数完整性、表达式求值状态）的校准置信度估计；最后，模型特有的变量截断与公式回避模式可通过针对性提示、结构化输出约束或微调加以缓解，并建立跨模型的过程级失败模式分类体系。

### Q6: 总结一下论文的主要内容

本研究针对大语言模型在工业预测性维护故障诊断中的可靠性问题，基于AI4I 2020基准数据集，对五种故障模式开展推理步骤级评估。核心贡献是提出五阶段瀑布验证框架（规则覆盖、数值提取、计算、阈值比较、诊断汇总），以定位生成模型诊断错误的最早来源。研究评估GPT-4o-mini与Gemini 2.5 Flash在四种递进提示条件下的表现，并用Llama 3.3 70B和GPT-5.6 Luna做跨模型验证。主要结论：诊断错误主要集中在计算阶段，并呈算术复杂度梯度；失败模式具有模型特异性，如GPT-4o-mini出现变量截断（54.45%功率故障计算遗漏操作数），Llama 3.3 70B出现公式推诿（68.9%返回未求值表达式）；SHAP特征归因带来显著但方向不一致的影响；自报置信度无法可靠反映计算正确性；外部计算器可消除计算错误但错误转移至阈值比较。研究表明，模型特定的过程评估有助于提升生成式AI在工业诊断流程中的可靠性。
