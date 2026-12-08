---
title: "FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality"
authors:
  - "Tianshi Cai"
  - "Zimu Wang"
  - "Xueqing Peng"
  - "Sophia Ananiadou"
  - "Jiahuan Pei"
date: "2026-12-05"
arxiv_id: "2612.08550"
arxiv_url: "https://arxiv.org/abs/2612.08550"
pdf_url: "https://arxiv.org/pdf/2612.08550v1"
categories:
  - "cs.CL"
tags:
  - "LLM-as-a-Judge"
  - "Agentic Auditor"
  - "Tool-Augmented Verification"
  - "Traceable Decision-Making"
  - "Financial Report Assessment"
  - "Evidence Seeking"
  - "Reasoning Loop"
  - "Structured Trails"
  - "Time Series Analysis (Historical Price)"
  - "Code Interpreter"
  - "Semantic Search"
  - "Web Search"
relevance_score: 6.5
---

# FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality

## 原始摘要

LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, rather than passive text scoring, with structured trails for evidence retrieved or computed during verification. Given an investment report, it employs a reasoning loop over three tool interfaces: semantic search over earnings-call transcripts, a sandboxed code interpreter for historical-price analysis, and web search for supplementary external context. It produces structured verdicts indicating whether each recommendation is evidence-grounded, along with rubric-based quality scores across five dimensions. We conduct a systematic evaluation on the Earnings2Insights benchmark across five LLM backbones. For all five, FinAuditor yields a higher Spearman correlation with the benchmark team ranking than the corresponding tool-disabled LLM-as-a-Judge baseline, although tool effects vary by backbone. These estimates are based on 12 teams, and the 95% confidence interval for each FinAuditor ranking correlation includes zero. Our implementation and prompts are publicly released.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

随着大模型在财报摘要、投资报告等金融内容生成上的能力不断增强，如何可信地评估这些生成内容却研究不足。现有主流做法是LLM-as-a-Judge，即以纯文本、标量打分方式评判报告质量，但在金融领域存在三点明显不足：一是缺乏对财报电话会议记录、市场数据等异构来源的主动证据核验；二是只给出标量评分，没有明确的证据归因，难以追溯结论依据；三是对提示词和评分细则设计敏感，结果不稳定。更重要的是，金融报告评估本质上应是“过程验证”问题，即判断结论是否有可验证证据支撑，而非仅看行文是否流畅，这要求对文本记录、数值数据和市场背景进行主动核查并保持全程透明。为此，本文提出FinAuditor，将金融报告评估从被动打分重构为主动、工具增强的过程验证：给定一份投资报告，通过统一ReAct循环调用财报会议记录语义检索、沙箱代码解释器进行历史股价分析、以及网络搜索补充外部背景三类工具，输出每条建议是否有证据支撑的结构化判定，并给出五维评分细则下的质量分数，同时保留可追溯的证据轨迹。其核心问题是：如何构建一个主动取证、决策可追溯的审计框架，以更可靠地评估AI生成金融报告的事实依据与决策可信度。

### Q2: 有哪些相关研究？

相关研究可分为三类。方法类：静态LLM-as-a-Judge依赖单次打分，易受提示敏感性和冗长偏差影响；基于评分细则（rubric）的评测（如CheckEval）通过原子化二值判断提升一致性，但仍是非交互式的；Agentic框架将推理与工具使用结合，但多面向报告生成而非审计。工具增强型LLM评测器方面，最接近的通用领域工作为LLM标注器引入网络搜索与代码执行，发现工具并非在所有场景下都能提升标注质量。应用与评测类：现有金融审计涵盖文档级审计与问题级金融推理基准，侧重结构化一致性或数值推理，而非审计生成的分析报告。最接近的是报告级决策审计：Earnings2Insights通过下游人类决策评估报告但不核验报告主张；FinDeepResearch审计分析师风格输出但不评估推荐可信度。数据集方面，在对比的数据集中仅Earnings2Insights满足决策落地报告审计的全部五项要求。本文区别在于：将财报电话会议检索、沙箱数值验证与网络搜索整合进单一ReAct循环，按三个预测期限给出结构化可信度判定，并以26项分级评分细则单独评估报告质量。

### Q3: 论文如何解决这个问题？

FinAuditor将财报评估从被动文本打分重构为主动、工具增强的过程验证。整体框架分四阶段：报告解析、工具增强验证、结构化裁决输出、基于评分表的质量评估。可信度轨道与质量轨道共享输入但保持解耦，避免将“表述良好但缺乏证据”与“结论正确但表达混乱”混为一谈。

解析阶段将报告分解为按时间跨度（日、周、月）组织的三元组，提取推荐方向、原文理由及150词内摘要；无明确推荐时默认HOLD。验证阶段对每个时间跨度运行ReAct推理循环，最多15轮，依次执行思考（识别理由、理解并抽取关键主张）、行动（构造查询并调用工具）、观察（获取证据片段或数值结果）、决策（判断证据支持或反驳主张），可循环补充证据或输出SUPPORTED/REFUTED/INCONCLUSIVE及置信度与证据链。系统强制至少调用一次工具，否则默认INCONCLUSIVE；主张选择、证据充分性判断、停止决策与置信度估计均由LLM中介而非硬编码。

工具沙箱包含三类接口：基于句子嵌入的语义检索，从财报电话会议记录中检索管理层陈述；沙箱化Python代码解释器，在严格截断于电话会议之前的历史价格DataFrame上核验会前数值主张并计算移动平均、波动率等统计量；网络搜索补充记录之外的市场背景。质量评估采用26项检查表，覆盖清晰性、逻辑性、说服力、可读性、有用性五个维度，每项要求引用不超过30词的原文证据并给出0–10分满意度评分及一句话理由，缺失证据默认0分，再线性映射到1–7分并取五维均值作为总分。创新点在于以可追溯证据链替代被动评分、双轨解耦评估、以及带证据引用的分级评分表。

### Q4: 论文做了哪些实验？

论文在Earnings2Insights基准上开展系统实验，该基准包含12个报告生成团队在64场财报电话会议上的AI投资报告，并配有Prolific标注者的决策与五维质量评分（1–7分）。实验使用五个LLM骨干：GPT-4.1、DeepSeek-V3、Qwen3.5-9B、Qwen3.5-122B-A10B和Fin-o1-8B，ReAct循环温度0.3、最多15轮。对比方法包括随机基线、AutoEval、禁用工具的LLM-as-a-Judge、DirectScore、FinGPT-Forecaster、TradingAgents，以及分别移除语义检索、代码解释器、网络搜索的消融变体和零样本直接裁决变体。主要结果：团队级排序对齐上，FinAuditor在全部五个骨干上均优于对应工具禁用基线，Qwen3.5-9B的Spearman ρ=0.546、DeepSeek-V3为0.512、Fin-o1-8B为0.507，GPT-4.1和Qwen3.5-122B较低（0.333、0.135）；三分类决策一致率最高为GPT-4.1的0.449，而LLM-as-a-Judge仅0.114–0.248。评分标准分解使各骨干整体相关性均提升，如Qwen3.5-122B从−0.182升至0.734，Fin-o1-8B达ρ=0.902；但Readability维度在五个骨干上均为负相关。作者指出仅12个团队，置信区间包含零，结果为描述性比较。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在三方面：一是评测范围窄，仅基于Earnings2Insights的12支团队、英文美股报告，团队级相关系数置信区间包含零，统计效力不足，且缺少专家裁决标签与标注者一致性验证；二是方法学上，claim选择、证据充分性判断、停止与裁决生成均由底层LLM中介，rubric五维等权，未验证中间决策质量；三是未分离“证据获取”与“交互结构”的贡献，也未测大规模效率。未来可探索：引入专家标注与跨市场、跨语言、跨报告类型的迁移验证；设计专家知情或数据驱动的动态权重；加入单次给定证据的verifier对照，剥离工具访问与多轮推理的效应；系统研究backbone规模与裁决校准（如SUPPORTED/INCONCLUSIVE比例压缩团队间方差）的因果机制；并将审计对象扩展到财报摘要、分析师报告与金融问答，检验框架通用性。

### Q6: 总结一下论文的主要内容

论文针对现有LLM-as-a-Judge在财务报告评估中缺乏主动取证与可追溯决策的问题，提出FinAuditor——一个将财务报告评估重构为主动式、工具增强的过程验证的智能体审计器，而非被动文本打分。给定一份投资报告，它通过ReAct推理循环调用三类工具接口：财报电话会议记录的语义检索、用于历史股价分析的沙箱代码解释器、以及补充外部上下文的网络搜索，输出每条建议是否有证据支撑的结构化判定，并给出五维评分标准下的质量分数。在Earnings2Insights基准上对五个LLM骨干进行系统评估，FinAuditor与基准团队排名的Spearman相关性均高于禁用工具的基线，但工具效应因骨干而异，且基于12支团队、置信区间包含零，统计不确定性限制了更强结论。报告质量方面，该评分标准在全部五个骨干上均取得高于DirectScore的团队级相关性。论文的意义在于推动以证据链而非标量评分作为问责的基本单元。
