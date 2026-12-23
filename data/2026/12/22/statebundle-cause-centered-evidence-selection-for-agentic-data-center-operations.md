---
title: "StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations"
authors:
  - "Chen Zhao"
  - "Mengyuan Yu"
  - "Fan Yang"
  - "Ziren Gong"
  - "Daniele Bonacorsi"
date: "2026-12-22"
arxiv_id: "2612.37361"
arxiv_url: "https://arxiv.org/abs/2612.37361"
pdf_url: "https://arxiv.org/pdf/2612.37361v1"
categories:
  - "cs.AI"
tags:
  - "Agentic Time Series"
  - "证据选择"
  - "根因分析"
  - "故障诊断"
  - "数据中心运维"
  - "多模态对齐"
  - "层级监督"
  - "基准测试"
  - "LLM Agent"
  - "遥测数据"
relevance_score: 7.5
---

# StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations

## 原始摘要

Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and the IT stack. In modern operational environments, redundant and fragmented telemetry complicates reasoning while increasing context and computational costs. We propose StateBundle, a hierarchical, cause-centered evidence-selection method that constructs compact observation bundles for operational agents. StateBundle selects nonredundant evidence anchors and retrieves corroborating observations through contrastive cross-modal alignment, hierarchical root-cause and propagation supervision, and task-oriented evidence-selection objectives. To enable controlled cross-layer evaluation, we further introduce DC-Bench, a deterministic simulator-backed benchmark that couples physical facility with IT dynamics. The benchmark contains 72 task instances spanning 18 fault mechanisms and four operational objectives. Across ten evaluated agent systems, StateBundle reduces total model-token usage per episode by 37.4-80.9% relative to full-canonical observations, while improving task success for evaluated agents.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决自主数据中心运维中智能体面临的遥测证据选择与跨层故障推理问题。研究背景方面，现代数据中心规模持续扩大，AI 基础设施硬件密度高，故障可沿长依赖链跨物理设施与 IT 栈传播，导致根因证据与大量重复记录、下游症状混杂，延迟或不当干预的代价显著上升。现有方法的不足体现在两方面：其一，将完整遥测历史直接送入语言模型会消耗大量上下文与计算资源，模型在长输入中易忽略关键证据，且需自行调和多通道观测；其二，现有智能体基准多聚焦云应用、Kubernetes 与操作系统，即便包含硬件故障，也少有建模 IT 负载与设施条件之间的反馈耦合，难以支撑跨层评估。本文的核心问题是：如何为运维智能体构建紧凑、以根因为中心的证据包，在保留证据来源的同时降低 token 开销并提升任务成功率；同时提供一个显式耦合设施与 IT 动态的确定性仿真基准，以受控评估跨层运维能力。

### Q2: 有哪些相关研究？

本文的相关工作可分为三类。方法类方面，日志解析工具如Drain通过模板化减少单通道语法冗余；多模态诊断方法如DiagFusion、Eadro和Nezha分别通过依赖图推理、多源微服务数据联合检测与事件图挖掘实现根因定位，但它们学习的是模型内部表示，面向特定诊断任务，并不构建面向智能体的、受token预算约束的证据状态。提示压缩方法如LLMLingua和RECOMP则对通用文本进行剪枝或摘要，缺乏对因果化、类型化运维观测的建模。StateBundle与上述工作的区别在于：它结合根因与传播足迹监督学习事件级和子系统级相关性，将相关性与症状方面分离，并在token预算下返回规范观测作为锚点及佐证支持，保留遥测溯源与结构，服务于闭环智能体推理而非独立诊断或通用文本压缩。应用与评测类方面，CloudSim、GreenCloud等数据中心模拟器侧重资源调度与能耗策略，传统AIOps评测多针对特定模型；AIOpsLab、ITBench、SREGym和Cloud-OpsBench虽建立了面向工具使用智能体的交互式评测，但主要聚焦软件与IT栈，未显式耦合设施级电力与热动态。本文提出的DC-Bench则通过确定性模拟器将设施级热/电条件与计算、存储、网络、控制面等高层系统状态耦合，实现跨层受控评测。

### Q3: 论文如何解决这个问题？

论文提出的StateBundle是一种以根因为中心的分层证据选择方法，核心目标是为运维智能体构建紧凑、非冗余的观测包（observation bundle），在保留关键证据的同时大幅压缩上下文开销。整体框架包含四个关键环节。首先是多模态编码：每条规范化观测经通道专属编码器（文本哈希嵌入、数值投影、元数据编码，指标通道额外使用GRU处理时序）映射到共享观测空间，并分别投影出根因相关性嵌入u和症状/证据方面嵌入v。其次是层次化表示：按资源元数据将观测归入子系统，经注意力池化得到子系统表示h与全局事件表示g，并通过传播头预测各子系统是否位于隐藏的故障传播链上。第三是证据选择：检索分数q由三项加权构成——观测与全局根因表示的一致性、与所属子系统表示的一致性、以及传播链成员预测；随后采用带多样性惩罚的贪心边际增益策略选出互补锚点，再在方面空间中为每个锚点检索最多K条佐证观测，全程受token预算约束，并配合确定性保留策略保护智能体请求的证据与高严重度告警。创新点在于三阶段训练：先以多正例监督对比损失做跨模态对齐，再以根因原型对齐和传播监督学习层次表示，最后用观测相关性、充分性、互补性和多样性四项损失优化选择打分，其中子系统与观测相关性投影由全局投影初始化并冻结全局投影。

### Q4: 论文做了哪些实验？

论文在自建的DC-Bench基准上开展实验。该基准是确定性离散时间仿真器，耦合物理设施与IT动态，包含72个任务实例，由18种故障机制与ESFI、定位、根因分析、缓解四类目标交叉构成；训练/验证/测试集含1868/230/206个事件。实验评估了10个智能体系统，包括DeepSeek-V4-Flash、GPT-5.6 Luna/Sol、Gemini 3.1 Flash-Lite、Claude Sonnet/Opus 5、GPT-6 Astra及Codex系列，每个任务三次独立试验、最多20轮交互。对比条件为Full-Canonical完整遥测与StateBundle（预算4096 token）。主要结果：StateBundle使每回合模型token消耗相对Full-Canonical降低37.4%–80.9%，同时整体成功率普遍提升，如GPT-5.6 Sol从81.0%升至87.5%，Gemini 3.1 Flash-Lite从72.7%升至78.7%。预算匹配对比中，StateBundle优于Trunc-B、LLMLingua-2和STbase，如GPT-5.6 Sol整体成功率87.5%对54.2%/67.6%/72.7%。消融显示移除层级与传播监督后成功率从76.4%降至62.0%，token增加53.4%。故障迁移实验显示故障目标相关观测仅占4.78%却占选中锚点24.48%，富集5.12倍。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在三方面：一是泛化性尚未在真实数据中心部署中验证，DC-Bench 虽具确定性但仍是仿真环境，真实遥测的噪声、缺失与分布漂移可能削弱证据选择效果；二是训练依赖仿真器生成的根因与传播标签，标签偏差会传导至证据锚点选择；三是有限证据预算可能遗漏运维关键观测，存在漏检风险。未来可探索：在真实生产环境做在线自适应与人在回路校准，引入不确定性感知的证据预算分配，对遗漏证据进行主动查询或回退机制；结合因果发现与反事实推理提升跨层传播建模的可解释性；将 StateBundle 扩展为可学习的端到端 Agent 策略，并与多智能体协作、长期记忆结合；此外可研究证据选择对下游故障诊断精度与响应时延的权衡曲线，以及跨数据中心、跨厂商设备的迁移学习能力。

### Q6: 总结一下论文的主要内容

论文针对自主数据中心运维中遥测数据冗余、碎片化导致推理困难与上下文成本高的问题，提出StateBundle——一种以因果为中心的分层证据选择方法，为运维智能体构建紧凑的观测包。该方法通过对比式跨模态对齐、分层根因与传播监督以及面向任务的证据选择目标，筛选非冗余证据锚点并检索佐证观测。为支持跨层受控评估，作者还构建了DC-Bench基准，将物理设施与IT动态耦合，包含72个任务实例，覆盖18种故障机制和四类运维目标。在十个智能体系统上的实验表明，相比完整规范观测，StateBundle将每回合模型token消耗降低37.4%至80.9%，同时提升任务成功率。结论指出，智能体仍可能识别故障机制却将起源误归因于受传播影响的组件，保留区分此类组件的证据是未来工作重点。
