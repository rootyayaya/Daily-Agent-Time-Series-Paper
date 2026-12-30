---
title: "ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation"
authors:
  - "Xiangyu Wen"
  - "Xuchen Li"
  - "Ronald Hagan"
  - "Ning Wang"
  - "Kaixiong Zhou"
date: "2026-12-29"
arxiv_id: "2612.45895"
arxiv_url: "https://arxiv.org/abs/2612.45895"
pdf_url: "https://arxiv.org/pdf/2612.45895v1"
categories:
  - "cs.AI"
  - "cs.IR"
  - "cs.LG"
tags:
  - "Agentic System"
  - "LLM Agent"
  - "Anomaly Investigation"
  - "Temporal Analysis"
  - "Evidence-linked Report"
  - "Tool Use"
  - "Multi-view Analysis"
  - "Auditable Diagnosis"
  - "Healthcare Claims"
  - "Graph-based Detection"
relevance_score: 7.5
---

# ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation

## 原始摘要

Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series, and policy text, or reveal recurring fraud patterns. We present ClaimPilot, an agentic system for auditable investigation of anomalous Medicare claims. The system builds a heterogeneous claims graph from public synthetic Medicare records and applies AHEAD and GAD-NR to identify anomalous entities. A large language model (LLM) agent coordinates four local explanation tools: detector attribution, statistical analysis, temporal analysis, and policy pattern mapping. Global concept rules summarize recurring detector behavior, while cross-view analysis checks whether complementary evidence supports a finding or suggests a legitimate explanation. Through natural-language conversations, domain experts can inspect supporting records and visualizations, test alternative explanations, and refine the investigation across multiple rounds. ClaimPilot assembles the findings into evidence-linked reports that help experts interpret anomalies and select claims for further review.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文针对的是医疗索赔欺诈检测中“异常分数有了、但专家无法真正用起来”的问题。研究背景方面，医疗索赔欺诈造成巨额财务损失，常见手法包括虚构计费、升级编码、拆分收费和重复计费等，而基于图的方法（如 AHEAD、GAD-NR）通过构建医疗实体异构图来捕捉复杂关系，已成为主流检测手段。然而现有方法存在两方面不足：其一，检测器只输出异常分数或局部归因，无法提供可交互的解释，也难以把表格化计费特征、时间序列和报销政策文本等多模态证据整合成专家可追问的完整说明；其二，单条解释无法归纳跨实体的反复出现的可疑计费模式，缺少可供快速定位异常和辅助政策修订的全局规则。因此，本文要解决的核心问题是：构建一个可审计的智能体系统 ClaimPilot，由 LLM 协调检测器归因、统计分析、时序分析和政策模式映射四类工具，在自然语言对话中支持多轮调查与跨视图证据核验，并同时产出局部解释与全局概念规则，最终生成证据可追溯的调查报告，帮助专家解释异常并筛选需进一步审查的索赔。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，图异常检测方法如AHEAD和GAD-NR通过建模医疗实体间关系识别异常节点，是本文检测模块的基础；传统图解释方法可高亮异常邻域中的关键属性与连接，但仅提供局部归因，无法整合表格计费特征、时间序列与政策文本等多模态证据，也难以通过追问交互探索。应用类方面，医保欺诈检测研究多聚焦于识别可疑计费模式（如幽灵计费、高编码、拆分计费、重复计费），但输出多为异常分数，缺乏面向领域专家的可审计调查流程与证据链报告。评测与解释类方面，现有工作缺少将局部解释归纳为全局概念规则的能力，无法总结跨实体的反复欺诈模式以支持优先级排序与政策修订。本文ClaimPilot与上述工作的关系是：复用AHEAD/GAD-NR作为检测器，但以LLM智能体协调检测归因、统计分析、时间分析和政策模式映射四类工具，补充跨视图一致性检验与全局概念规则，并通过多轮自然语言对话生成证据链接报告，从而弥合“检测分数”与“可审计调查”之间的鸿沟。

### Q3: 论文如何解决这个问题？

ClaimPilot 采用“图检测器 + LLM 智能体 + 多视图解释”的整体架构来解决异常分数缺乏可审计解释的问题。系统首先基于 CMS 合成医保记录构建包含七类节点（受益人、提供者、机构、索赔、索赔行、ICD-10 诊断码、HCPCS 服务码）和九类关系的异构索赔知识图谱，并部署 AHEAD（节点级异常检测）与 GAD-NR（提供者邻域异常检测）两个互补检测器识别异常实体。核心创新在于由 LLM 智能体协调四个本地解释工具：检测器归因（用梯度识别驱动异常分数的特征与连接）、统计分析（对比索赔数、支付额、患者数与代码多样性，检验执业规模或服务组合能否解释异常）、时间分析（用 STL 分离季节性与突发峰值、PELT 定位持续性水平偏移，并做同日重复计费、极端计费量、死后计费等日级检查）以及政策模式映射（对照 MUE 数量上限、远程医疗覆盖清单与服务码生效状态核验合规性）。全局层面，GLGExplainer 将特征与边归因聚合成概念级逻辑规则，概括检测器的重复行为模式；跨视图分析则用另一视图的证据交叉验证本地解释，判断互补证据是支持异常还是提示合理解释（如疫情期政策变更允许用量上升）。DeepAgents 负责规划调查并保留上下文，LangGraph 连接工具调用与证据传递，所有工具输出均记录为可引用证据，最终汇编成证据链接报告，支持专家多轮对话式追问与替代解释检验。

### Q4: 论文做了哪些实验？

论文在合成Medicare理赔数据构建的异构图上开展案例研究，使用AHEAD和GAD-NR两种图异常检测器识别异常实体，并选取在9,497家提供者中双检测器均排名第二的提供者进行端到端调查。系统通过LLM智能体协调检测器归因、统计分析、时间分析和政策模式映射四个本地解释工具，并结合GLGExplainer生成的全局概念规则进行跨视图核验。主要结果：该提供者提交3,587条理赔，而中位数为3、99分位为172；单服务行支付接近同行中位数，异常集中于计费量与服务组合。时间分析发现2019年3月服务代码94010支付达其常规水平的21.7倍，而同行仅1.2倍；2020年1月和5月出现提供者特异性峰值；每日检查发现2,678条同日重复服务行；2020–2023年间7,283条可评估行中有4,961条超过MUE上限，最高达年度抑郁筛查限1单位却计50单位。假设检验中，大诊所与政策变化两种合理解释均未获支持，可疑解释待人工复核。模型解释显示该提供者匹配AHEAD概念，但计费值超出概念学习范围；GAD-NR中自身特征贡献约93%，共享患者连接贡献约6%。

### Q5: 有什么可以进一步探索的点？

论文的主要局限在于：其一，实验基于公开的合成 Medicare 数据，真实医保数据的噪声、缺失与对抗性欺诈模式尚未验证，检测器与解释工具在真实分布下的鲁棒性存疑；其二，评估以检测准确率和解释可用性为主，缺乏领域专家的大规模人工评审与纵向可用性研究，结论部分也明确将严格测试与专家评估列为未来工作；其三，LLM 智能体存在幻觉与工具调用错误风险，证据链的可审计性依赖底层归因质量，跨视图一致性检查的误报/漏报边界未量化。未来可探索：引入真实脱敏数据与多机构联邦验证；构建带标注的欺诈模式基准与反事实评测集，量化解释忠实度；将时间序列异常检测与图检测更深度耦合，支持在线流式监测；加入人机反馈闭环，让专家纠正反哺检测器与概念规则；并研究多智能体协作、成本约束下的工具调度及审计日志的可验证性，以提升系统在监管场景中的可信度与可部署性。

### Q6: 总结一下论文的主要内容

论文针对医保欺诈检测中图方法仅给出异常分数、缺乏可交互解释的问题，提出ClaimPilot——一个用于可审计调查异常医保索赔的智能体系统。方法上，系统基于公开合成Medicare记录构建异构索赔图，并应用AHEAD与GAD-NR识别异常实体；由大语言模型智能体协调四个本地解释工具：检测器归因、统计分析、时间分析和政策模式映射。全局概念规则用于总结检测器的反复行为，跨视图分析则检验互补证据是否支持结论或提示合理解释。领域专家可通过自然语言对话检查支持记录与可视化、测试替代假设并多轮细化调查，系统最终生成证据关联报告以辅助解读异常并筛选待审索赔。论文对检测准确性和解释可用性进行了基准测试，主要结论是该方法能实现数据驱动、政策依据充分的可交互人机协作调查，未来将开展专家人工评审等严格评估。
