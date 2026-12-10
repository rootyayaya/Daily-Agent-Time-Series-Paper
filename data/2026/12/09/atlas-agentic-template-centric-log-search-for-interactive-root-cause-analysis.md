---
title: "ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis"
authors:
  - "Sayantan Pal"
  - "Arpit Mittal"
  - "Hezhi Xie"
  - "Ayush Kumar"
  - "Sean Noh"
  - "Marina Kalicanin"
  - "Rohini Srihari"
  - "Pingjin Wen"
  - "Debojyoti Dutta"
  - "Ganesh Ramesh"
  - "Geetha Srikantan"
date: "2026-12-09"
arxiv_id: "2612.14245"
arxiv_url: "https://arxiv.org/abs/2612.14245"
pdf_url: "https://arxiv.org/pdf/2612.14245v1"
categories:
  - "cs.AI"
tags:
  - "日志检索"
  - "模板中心"
  - "Agentic 检索"
  - "根因分析"
  - "对比学习编码器"
  - "工业部署"
  - "基准数据集"
relevance_score: 6.5
---

# ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis

## 原始摘要

System logs provide critical observability into modern software environments, yet extracting actionable insights is increasingly impeded by the rigidity of standard retrieval methods. Engineers are currently forced to rely on keyword-driven searches that lack semantic flexibility, making debugging workflows vulnerable to log evolution and ineffective when diagnosing unprecedented failure modes. We present ATLAS, an agentic, template-centric log search framework that treats log templates rather than raw log lines as the fundamental retrieval unit. ATLAS combines compact embedding models with hybrid retrieval strategies like query reformulation, lexical reranking, and introduces LogEmbed, a log-specific contrastive encoder, to bridge the semantic gap between natural language queries and structured log templates. We introduce TEMPLAR, a public benchmark for template-level log retrieval. ATLAS delivers significant gains over strong baselines, with Natural Language queries improving from negligible to MRR=0.38. In industrial deployment, ATLAS reduces investigation cycles from weeks to days while achieving 98% log compression with full semantic searchability.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决现代大规模软件系统中日志检索效率低下、难以支撑高效根因分析（RCA）的问题。研究背景是：分布式系统每天产生海量日志（生产环境可达数百TB），日志是故障诊断、验证软件正确性的主要取证信号，但日志规模爆炸使从中提取与故障相关的信息成为瓶颈。现有方法的不足体现在两方面：实践中，QA与可靠性工程师依赖grep等关键词驱动的手工检索，需要多轮领域专家主导的精确或近似词法匹配，对表层变化极其脆弱，且日志演化、错误信息漂移使调试流程失效，工程师还常需跨陌生服务排查，认知负担沉重；学术上，已有方法多在原始日志行或单个token层面操作，把日志当作非结构化文本而非系统事件的规范表示，导致索引冗余、存储与计算开销高、可解释性差、鲁棒性不足，与工程师对快速、可解释、自适应检索的实际需求脱节。本文的核心问题是：以单条日志行作为基本检索单元存在根本局限，有效日志检索应建立在系统行为的稳定抽象之上。为此，论文提出以日志模板为基本检索单元，设计智能体式检索流水线ATLAS，并配套LogEmbed对比编码器与TEMPLAR基准，以弥合自然语言查询与结构化日志模板之间的语义鸿沟，实现交互式根因分析。

### Q2: 有哪些相关研究？

本文的相关研究主要分为两类。第一类是日志索引（Log Indexing）方向：传统结构化日志可借助哈希、位图、B+树等数据库索引支持等值或范围查询，但生产日志多为半结构化或自由文本，因此倒排索引成为关键词检索的主流方案；LogCloud、REI 等系统进一步结合压缩感知与 n-gram 技术，支持大规模子串与正则表达式查询。然而这些方法仍将原始日志行视为独立可索引单元。第二类是日志检索（Log Retrieval）方向：近期工作将日志行编码为稠密向量并做最近邻语义检索，现代 IR 系统则融合 BM25 等稀疏词法打分与稠密双编码器，以兼顾关键词精度与语义意图；Splunk、Elasticsearch 等工业平台仍基于倒排索引对原始日志行做关键词检索，受限于字符串级重叠，易受词汇不匹配与版本间语义漂移影响；压缩日志表示相关研究提升了存储效率，但同样作用于原始日志行。与上述工作不同，ATLAS 将日志模板而非原始日志行作为基本检索单元，结合查询改写、词法重排等混合检索策略与日志专用对比编码器 LogEmbed，并面向交互式、工程师在环的根因分析流程设计，同时提出 TEMPLAR 基准以填补模板级日志检索评测的空白。

### Q3: 论文如何解决这个问题？

ATLAS 的核心思路是把检索单元从原始日志行改为日志模板，并将模板检索重构为自适应、智能体驱动的搜索问题。整体框架包含四个关键组件。第一，统一表示空间：用嵌入函数 φ(·) 将模板编码进共享向量空间并建立向量索引，同时引入连续索引智能体，通过 Spark 摄取管道监控新日志并周期性更新索引，保证生产环境下的时效性。第二，查询路由：中央编排智能体先用微调的 BART 分类器判断查询类型（原始日志行查询或自然语言查询），再路由到专用检索智能体。第三，针对两类查询设计差异化策略：对原始日志行查询，先做向量近邻检索得到候选集，再用词法重排序函数 g(·) 精排，充分利用表面词元重叠；对自然语言查询，先用轻量 LLM 提取类似日志静态单元（LSU）的结构语义，经领域映射投影到规范模板级 LSU，再由多智能体 LLM 委员会（评审模型生成候选改写、主席模型选定最终查询）完成智能体式查询改写后检索。第四，训练日志专用对比编码器 LogEmbed：为每个事件构造原始日志行与自然语言两种正样本对，从同事件合成变体、同源不同事件、词法相似模板和其他随机模板中挖掘硬负样本，用多负样本 InfoNCE 目标拉近查询与金标准模板、推远混淆项。创新点在于以模板为检索单元、按查询类型自适应路由、多智能体查询改写，以及发布 TEMPLAR 模板级检索基准。

### Q4: 论文做了哪些实验？

论文在TEMPLAR基准和内部工业日志两个场景下评估了多种紧凑嵌入模型用于模板索引与查询编码，并对比预训练（Pre）与对比微调（CL）两种配置。为避免数据泄漏，CL评估使用去污染后的TEMPLAR子集（626对），测试事件从训练中剔除，而非完整基准（约1500对）。对比基线包括两类强检索方法：ColBERTv2（后交互稠密检索器）和SC-MAR（基于Nemotron模型的自纠正多智能体RAG系统）。无训练配置中，LL查询采用BM25对稠密top-k候选做词法重排，NL查询使用智能体查询重写流水线。评价指标涵盖标准IR指标（H@1、MRR、AP）与NLP指标（BLEU、ROUGE-L、BERTScore-F1）。主要结果显示，ATLAS显著优于强基线，自然语言查询的MRR从可忽略提升至0.38；工业部署中将调查周期从数周缩短至数天，并实现98%的日志压缩且保持完整语义可搜索性。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向主要有三：其一，LogEmbed仅在LogHub日志上对比微调，跨行业、跨verbosity与不同dump策略的泛化性未经验证，未来可研究增量微调或领域自适应、少样本迁移，降低对领域标注的依赖。其二，TEMPLAR基于公开数据集构建，难以覆盖专有生产日志的多样分布与罕见故障模式，可扩展至更多系统、故障类型，并引入在线/持续评测机制以跟踪日志演化。其三，前沿大模型语义表达强但延迟与成本高，存在表达力与工业可行性的权衡，可探索大小模型级联、模板级缓存、蒸馏与推测式检索等折中方案。此外，模板抽取错误会向下游传播，可研究检索与模板解析的联合优化、不确定性感知的重排，以及多轮交互中查询改写策略的自适应学习，并补充端到端RCA效果的量化评估。

### Q6: 总结一下论文的主要内容

论文针对现代软件系统日志检索方式僵化、关键词搜索缺乏语义灵活性、难以应对日志演化与新型故障模式的问题，提出以日志模板而非原始日志行作为基本检索单元的智能体式日志搜索框架 ATLAS。方法上，ATLAS 结合紧凑嵌入模型与查询重写、词法重排序等混合检索策略，并提出日志专用对比编码器 LogEmbed，以弥合自然语言查询与结构化日志模板之间的语义鸿沟；同时发布模板级日志检索公开基准 TEMPLAR。主要结论是：ATLAS 显著优于强基线，自然语言查询的 MRR 从近乎无效提升至 0.38，对比微调在语义要求高的查询上收益最大；工业部署中将排查周期从数周缩短至数天，并实现 98% 日志压缩且保留完整语义可搜索性，表明紧凑的日志专用嵌入适合真实工程师在环调试工作流。
