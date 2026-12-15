---
title: "A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing"
authors:
  - "Koushik Ghosh"
  - "Avishek Arora"
  - "Crispin Velez"
  - "Neelima Reddy"
  - "Hafizul Adli Bin Juraimi"
  - "Jinhua Ding"
date: "2026-12-12"
arxiv_id: "2612.19555"
arxiv_url: "https://arxiv.org/abs/2612.19555"
pdf_url: "https://arxiv.org/pdf/2612.19555v1"
categories:
  - "cs.AI"
  - "cs.MA"
tags:
  - "Agentic Time Series"
  - "Root Cause Analysis"
  - "Multi-Agent System"
  - "Prover-Verifier"
  - "Semiconductor Manufacturing"
  - "Statistical Verification"
  - "Auditable AI"
  - "LLM Agent Workflow"
relevance_score: 8.5
---

# A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing

## 原始摘要

Root Cause Analysis (RCA) in semiconductor manufacturing is a time-critical process: engineers must trace a downstream yield or metrology excursion back to the upstream tool and sensor that caused it, across many process steps and large volumes of equipment telemetry. Single-pass Large Language Models (LLMs) can reason over such data, but they are prone to logical hallucinations during multi-step reasoning, degrade when long telemetry fills their context, and cannot verify their own conclusions.
  This paper introduces a Multi-Agent Prover-Verifier Framework for automated RCA, inspired by interactive proof systems and built with the Google Agent Development Kit (ADK). A Prover agent formulates a root-cause hypothesis from equipment telemetry and checks it with code it generates and executes. An independent Verifier agent re-tests the hypothesis against the raw telemetry with deterministic statistical tools (ANOVA, control charts, correlation analysis and chi-square tests) and classifies it as Accept, Reject or Challenge, returning challenged hypotheses to the Prover for refinement. We evaluate the framework on a synthetic benchmark of 1,000 lots (182 with an injected root cause) across seven process steps and 55 equipment sensors. With Gemini 3.1 Pro as both Prover and Verifier, the framework is correct on 99.2% of the 1,000 cases for the tool and 98.9% for the sensor, with no false alarms on the 818 nominal lots. In the 182 cases with an injected root cause, it identifies the faulty tool in 95.6% and the faulty sensor in 94.0%, compared with 94.5% and 87.9% for the same model as a single-pass baseline. Gemini 3.5 Flash reaches 94.0% and 70.9% (single-pass: 91.8% and 56.6%), and Gemma 4 reaches 61.5% and 51.6% (single-pass: 41.8% and 38.5%). Every conclusion is recorded with the Verifier's test outputs, giving process engineers an auditable trail to review before acting.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文针对半导体制造中的根因分析（RCA）问题：当下游良率或量测出现异常时，工程师需要跨多个工艺步骤和大量设备遥测数据，追溯至上游导致问题的具体设备和传感器。单次通过的LLM虽然能推理此类数据，但存在三个关键缺陷：多步推理中易产生逻辑幻觉（如虚假因果归因）、长遥测上下文导致注意力稀释、以及无法自我验证结论。此外，优化最终答案正确性可能降低推理可读性（“可读性税”），而工程师必须对高成本操作决策签字确认。因此，论文旨在设计一个自动化框架，将LLM的推理能力与确定性统计验证相结合，生成可审计的诊断结论，以在时间紧迫的生产环境中建立操作员信任。

### Q2: 有哪些相关研究？

相关研究分为三支。第一支是制造业数据驱动RCA：传统方法包括先进过程控制（APC）和故障检测与分类（FDC）系统，以及多变量SPC和跨工艺归因方法（如Qin等[4]、He & Wang[5]、Miyaguchi等[2]），它们返回分数或排名，但需工程师自行组装解释和证据；深度学习如CNN用于缺陷分类、LSTM跟踪故障传播[6,7,16]，但多为黑盒。第二支是LLM推理失败研究：Riddell等[11]识别了云系统RCA中16种推理失败类型（如“伪造证据”“虚假因果归因”），促使工具增强和智能体方案出现（如RCAgent[10]、mABC[12]）。第三支是交互证明理论：Goldwasser等[13]提出Prover-Verifier动态，近期扩展至神经网络智能体[17]；Sedoc等[14]将其用于选择性预测；Kirchner等[15]提出“可读性税”概念；Kim & Lee[18]用解耦Prover-Verifier游戏缓解该税。本文与这些工作的关系是：借鉴交互证明的Prover-Verifier结构，但无需训练，由同一冻结LLM在推理时扮演两角色，并首次应用于半导体制造RCA，强调确定性统计工具验证和审计轨迹。

### Q3: 论文如何解决这个问题？

论文提出一个基于Google Agent Development Kit（ADK）的多智能体Prover-Verifier框架。Prover智能体采用三阶段LLM流水线：首先从设备遥测和上下文元数据生成初始异常评估；然后生成用于检验该评估的代码；最后在沙箱中安全执行代码。若执行结果与初始评估一致，则提取异常状态和置信度；否则回退到保守的“无异常”状态。Verifier智能体独立接收候选假设和原始输入数据，使用确定性统计工具（ANOVA、控制图、相关分析、卡方检验）重新检验假设，并进行双重分析：评估Prover的逻辑推断是否与原始数据一致，以及解释统计工具的经验输出（如p值、方差）。Verifier输出置信度分数并将假设分类为Accept、Reject或Challenge。若为Challenge，则将结构化统计批评（工具名、检验统计量、p值、推理）追加到设备上下文，重新调用Prover进行迭代细化，最多Nmax=3轮。若Accept，则终止并记录到工程师审计轨迹；若Reject或达到最大轮数未Accept，则默认“无异常”并标记人工审查。该架构将RCA从静态分类任务重构为动态假设驱动推理过程，每个结论都附带统计检验输出，形成可审计证据链。

### Q4: 论文做了哪些实验？

实验使用合成半导体制造数据集：1,000个批次（25,000片晶圆），覆盖7个工艺步骤和55个设备传感器（41个核心连续传感器+14个扩展连续传感器+2个分类腔体路由标识），以及10个下游量测和电学测试响应变量。其中818个批次为标称条件，182个批次注入根因（173个单操作漂移+9个多变量基准场景）。评估协议：所有1,000个案例均作为测试用例，标称批次真实标签为“无异常”，异常批次记录故障工具和传感器。每个模型以相同Prover-Verifier流水线运行，同一模型填充两角色；基线为相同模型的单次通过LLM。指标为工具准确率（TA@1）和定位准确率（LA@1），报告全部批次和182个异常批次。主要结果：Gemini 3.1 Pro作为Prover-Verifier在全部批次上TA 99.2%、LA 98.9%，异常批次上TA 95.6%、LA 94.0%（单次通过基线为94.5%和87.9%）；Gemini 3.5 Flash达到94.0%和70.9%（单次通过91.8%和56.6%）；Gemma 4达到61.5%和51.6%（单次通过41.8%和38.5%）。两个Gemini模型在818个标称批次上均无误报，Gemma 4有8个误报。

### Q5: 有什么可以进一步探索的点？

论文指出多个局限性和未来方向：基准为合成数据，传感器独立从高斯分布采样，恰好匹配Verifier统计检验的假设；仅9个批次（每场景3个）测试多变量场景，聚合准确率主要反映单操作漂移；唯一基线是无辅助单次通过LLM，未分离代码执行和统计工具与 deliberation 轮次的效果，也未与工具增强单智能体[10]、多智能体RCA系统[12]或多变量SPC[4]比较；同一模型填充两角色可能共享盲点；Verifier的裁决由LLM根据测试输出生成，无固定显著性阈值或多重检验校正；每个配置仅运行一次。未来工作包括：组件消融、经典多变量基线、真实晶圆厂数据和自由文本记录（维护日志、缺陷叙述）的评估，以及引入独立模型或训练验证器以增强可靠性。

### Q6: 总结一下论文的主要内容

论文提出一个受交互证明理论启发的多智能体Prover-Verifier框架，用于半导体制造中的自动化根因分析。Prover智能体从设备遥测生成根因假设，并通过自生成代码在沙箱中检验；Verifier智能体使用确定性统计工具（ANOVA、控制图、相关分析、卡方检验）独立重新检验假设，输出Accept、Reject或Challenge，Challenge时返回Prover迭代细化（最多3轮）。在1,000批次合成基准上，Gemini 3.1 Pro达到99.2%工具准确率和98.9%传感器定位准确率（全部批次），异常批次上为95.6%和94.0%，优于单次通过基线（94.5%和87.9%）；较小模型Gemma 4提升最显著（工具从41.8%到61.5%）。每个结论附带统计检验输出，形成可审计轨迹供工程师审查。核心贡献是将LLM推理与确定性统计验证解耦，为高风险工业诊断提供可追溯、可审计的决策支持。
