---
title: "Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval"
authors:
  - "Xia Wang"
  - "Ziyan An"
  - "Meiyi Ma"
  - "Jonathan Sprinkle"
date: "2026-12-22"
arxiv_id: "2612.36222"
arxiv_url: "https://arxiv.org/abs/2612.36222"
pdf_url: "https://arxiv.org/pdf/2612.36222v1"
github_url: "https://github.com/Summer72Wang/Intent2Query"
categories:
  - "cs.AI"
tags:
  - "自然语言意图解析"
  - "时空查询语言"
  - "信号时序逻辑"
  - "多智能体轨迹检索"
  - "形式化验证"
  - "LLM程序合成"
  - "语义接地"
  - "可执行查询生成"
  - "驾驶数据分析"
relevance_score: 6.5
---

# Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval

## 原始摘要

Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack formally verifiable query constraints and an interface aligned with natural-language intent, which is more intuitive and flexible than example-driven similarity mining. Such intent is often ambiguous and requires semantic grounding with quantitative, verifiable evidence. We introduce Intent2Query, a framework that translates natural-language intent into a formally defined spatiotemporal query language and executes retrieval programs under Boolean and quantitative semantics. Its domain-specific language (DSL) is grounded in signal temporal logic (STL), enabling precise specification of multi-agent behaviors with quantitative robustness. Schema- and grammar-constrained parsing with deterministic validation guarantees executable queries. We also build a human-annotated scene-level benchmark over intersection LiDAR data to evaluate parsing, retrieval and ranking. Against twelve baselines, including LLM-based judges and program synthesis, Intent2Query achieves the highest F1 on all three datasets and outperforms every baseline on medium and hard queries. On our benchmark, it improves F1 from 0.573 to 0.738 over the strongest baseline with non-overlapping confidence intervals, more than doubles the precision of an untyped temporal-logic parser (0.744 vs. 0.352), and gains most of F1 on medium and hard queries (0.708 vs. 0.525). It needs no labeled examples or fine-tuning and runs in 11.4 s per query on one CPU thread, while a frontier LLM judge (Claude Opus 5.5) costs USD 1.71 and 270 s per query and reaches lower F1 on 30 expert-written queries (0.706 vs. 0.753). Code: https://github.com/Summer72Wang/Intent2Query.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决大规模驾驶轨迹数据中多智能体时空交互场景的语义检索难题。研究背景在于，自动驾驶与智能交通系统积累了海量高保真轨迹数据（如Waymo、nuScenes等），但缺乏有效机制按语义查询和检索特定交互场景，例如“车辆因行人逼近急刹、同时另一车进行无保护左转”这类具有复杂时序依赖的多智能体行为。现有方法存在明显不足：基于嵌入相似度的文本检索缺乏形式化正确性保证，难以处理时序组合性，易混淆空间相似但事件顺序不同的事件；规则系统虽精确，却需为每种查询意图手工编写逻辑，难以扩展且灵活性有限；而自然语言意图本身常具歧义，需要可量化、可验证的语义落地。因此，本文的核心问题是：如何将无约束的自然语言意图转化为形式化、可执行的时空查询，并在大规模轨迹数据上保证检索的正确性、效率与可解释性。为此，作者提出Intent2Query神经符号框架，以基于信号时序逻辑（STL）的领域特定语言为中间表示，通过语法约束解析与确定性验证，实现从自然语言到可执行查询的可靠转换。

### Q2: 有哪些相关研究？

相关研究主要分为四类。方法类中，轨迹检索早期工作将问题视为示例查询或表征排序，部分工作从标注样本学习形式化轨迹查询并强调定量语义，但未处理自然语言意图；RefAV 最接近本文，它提示 LLM 在 Argoverse 2 上生成 Python 程序以挖掘场景，但其程序缺乏固定形式语义、度量时序算子和基于鲁棒性的排序，且执行前不做验证。应用类中，自动驾驶领域的 AIS、Driving-RAG、CARIM 和 BEV-TSR 通过文本化、描述生成和共享文本-场景嵌入提升可访问性，但仍属相似度驱动，不产生可执行查询，也不强制组合式时空约束或提供见证证据。基础设施类中，MetaScenario 提供场景描述、存储、标注与索引的统一框架，分布式 SQL 支持可扩展时空轨迹查询，RoadLogic 将 OpenSCENARIO 编译为可执行仿真，但它们依赖结构化模式或手工查询。自然语言到形式逻辑类中，NL2LTL、NL2TL 和 nl2spec 表明 LLM 可将自然语言转为时序逻辑，AMBROSIA 强调歧义是语义解析的核心挑战，UltraQuery 展示组合逻辑推理的零样本泛化，但均未涉及多智能体连续轨迹、地图接地交通谓词、变量绑定或面向检索的见证语义。约束解码与神经符号类中，上下文无关文法约束、LR 解析器集成、SEM-CTRL 语义约束以及 Logic-LM 系列为本文的语法与语义约束解析提供基础。本文与上述工作的区别在于：以 STL 为形式基础，将自然语言意图翻译为可验证、可执行的多智能体时空查询程序，并支持布尔与定量语义及鲁棒性排序。

### Q3: 论文如何解决这个问题？

Intent2Query 的核心思路是把自然语言意图翻译成可形式化验证的时空查询语言，再在轨迹库上执行检索。整体框架由三部分组成：一是类型化、地图感知的领域特定语言（DSL），其定义为八元组，包含类型集、类型化变量、信号代数、几何关系谓词、地图感知谓词、交互事件宏、时序公式语言和定量语义。DSL 以信号时序逻辑（STL）为基础，支持位置、速度、航向、加速度、距离、相对速度、碰撞时间等连续信号，以及 near、approaching、conflict_proximity 等几何谓词，inside、ahead_of、behind 等地图谓词，还有 hard_brake、turn_left、near_miss 等高层事件宏。语法上通过存在量词声明类型化智能体变量，并用否定、合取、析取及有界时序算子（◇、□、U）组合原子公式，从而精确刻画多智能体交互行为。

关键技术是神经符号式的语法约束语义解析：LLM 负责语义理解，DSL 语法与动态构建的谓词注册表约束生成，经归一化、确定性修复和语法级验证后，仅编译通过的程序才被执行，从而抑制模式漂移与语义漂移，保证查询可执行且语义落地。执行流水线分三阶段：宏展开、变量绑定（枚举满足类型约束的智能体赋值）、鲁棒性评估。系统采用 STL 定量语义，以 max-min 递归计算鲁棒性轨迹，按得分大于零筛选场景并排序，实现分级检索。创新点在于：用 STL 定量鲁棒性替代布尔匹配，支持带程度的多智能体行为检索；类型化谓词与地图感知谓词结合，兼顾语义区域与方向关系；无需标注样本或微调，单 CPU 线程约 11.4 秒完成一次查询，显著优于 LLM 评判与程序合成基线。

### Q4: 论文做了哪些实验？

论文围绕三个维度展开实验：解析性能、检索性能和跨数据集泛化。实验在配备M1 Pro芯片和32GB内存的Mac上进行。基准测试包含300条自然语言交通场景查询意图，其中30条由领域专家直接撰写，其余在专家监督下由LLM生成并经专家验证；查询按难度分为简单、中等、困难三级，覆盖一元运动、成对几何、安全导向、时序组合、地图感知区域查询和交互事件宏六类语义。数据集包括LADDMS（16,918条轨迹实例、101.2小时，支持检索与排序评估）、NGSIM（5,985条轨迹、10.7小时，仅车辆）和INTERACTION（492条轨迹、1.0小时），后两者用于跨数据集检索泛化，分别适用86条和200条查询。解析实验对比规则解析、Qwen2.5系列（0.5B、1.5B、7B）无约束LLM解析及加入GCD语法约束的版本，指标包括DSL有效性、可执行率、谓词-论元F1和语义框架准确率；结果显示GCD显著提升小模型表现（1.5B在简单查询上有效性从0.14升至0.88），但7B模型加入GCD后性能下降（困难查询PAF1从0.54降至0.07）。检索实验对比十二个基线，涵盖少样本相似度检索、LLM-as-Judge（7B/14B/Opus 5.5）、嵌入检索与重排、QBE-DT/SVM/STL、NL2LTL-Rule和RefAV。Intent2Query在三个数据集上均取得最高F1，LADDMS整体F1达0.738（置信区间[0.705,0.768]），显著优于最强基线14B LLM Judge的0.573和RefAV的0.569；中等和困难查询F1为0.708对0.525，困难查询F1为0.652对RefAV的0.439；精度0.744，是未类型化时序逻辑解析器0.352的两倍多。系统无需标注样本或微调，单CPU线程每查询耗时11.4秒，而Claude Opus 5.5每查询成本1.71美元、耗时270秒，在30条专家查询上F1为0.706，低于Intent2Query的0.753。

### Q5: 有什么可以进一步探索的点？

论文的局限性与未来方向可从三方面展开。其一，DSL基于STL，擅长时序与空间约束，但对模糊语义（如“激进驾驶”）和概率性意图缺乏建模，未来可引入模糊逻辑或概率STL扩展表达力。其二，解析器依赖模式与语法约束，面对长链复合意图或跨句指代时鲁棒性未知，可探索LLM与约束解码的混合策略，在保证可执行性的同时提升覆盖。其三，基准仅覆盖交叉口LiDAR场景且规模有限，需扩展到高速、环岛等多场景并构建更大规模人工标注集以检验泛化。此外，当前检索为离线批处理，未来可研究增量索引与流式查询，并引入用户反馈闭环实现意图澄清与查询修正，从而在真实数据平台上形成交互式检索系统。

### Q6: 总结一下论文的主要内容

该论文提出Intent2Query框架，旨在解决大规模驾驶数据中多智能体时空轨迹检索的难题。现有方法缺乏可形式化验证的查询约束，且与自然语言意图对齐不足。论文将问题定义为：如何将非结构化自然语言意图转化为可执行、可验证的时空查询，以精确检索连续时空中的多智能体交互行为。方法上，框架采用“自然语言→形式查询→检索”的神经符号流水线，设计基于信号时序逻辑（STL）的领域特定语言，支持布尔与定量语义及鲁棒性度量；通过模式与语法约束解析及确定性验证保证查询可执行。作者构建了基于交叉口LiDAR数据的人工标注场景级基准。实验表明，Intent2Query在三个数据集上F1均最高，基准上F1从最强基线的0.573提升至0.738，中等与困难查询提升显著（0.708 vs. 0.525），无需标注样本或微调，单CPU线程每查询仅11.4秒，优于前沿LLM评判器。
