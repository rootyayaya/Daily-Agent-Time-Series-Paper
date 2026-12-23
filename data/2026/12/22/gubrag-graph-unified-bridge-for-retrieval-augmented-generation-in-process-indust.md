---
title: "GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings"
authors:
  - "Zahra Bayramli"
  - "Elvin Mammadov"
  - "Ilhama Novruzova"
  - "Kamila Aliyeva"
  - "Mirakram Aghalarov"
date: "2026-12-22"
arxiv_id: "2612.36676"
arxiv_url: "https://arxiv.org/abs/2612.36676"
pdf_url: "https://arxiv.org/pdf/2612.36676v1"
categories:
  - "cs.AI"
tags:
  - "RAG"
  - "知识图谱"
  - "过程工业"
  - "智能体工作流"
  - "问答系统"
  - "结构化检索"
  - "工业诊断"
relevance_score: 6.5
---

# GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings

## 原始摘要

Domain-specific chatbot applications have gained popularity since Retrieval-Augmented Generation (RAG) has enabled effective question answering over proprietary corpora. However, standard RAG struggles with queries requiring structured knowledge retrieval, such as traversing equipment hierarchies, identifying asset connections, or aggregating specifications across process streams. We present GubRAG, a hierarchical retrieval architecture that integrates a domain-specific knowledge graph as both a structured retrieval source and a search filter. We compare static and dynamic agentic workflows across four open-weight large language models. On GuBench, a benchmark of expert-validated question-answer pairs spanning five query categories, GubRAG achieves 91.7% overall accuracy with hierarchical hybrid retrieval contributing 23.4 percentage points on top of knowledge graph-integrated RAG. We additionally contribute a lightweight document processing pipeline with customized table extraction at significantly lower computational overhead. Our findings highlight that bridging structured knowledge graphs with RAG is highly beneficial for engineer-facing question answering in process industry settings.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于流程工业（如化工过程工业）场景下的领域问答问题。研究背景是：大语言模型在通用问答上表现良好，但在需要精确事实依据的专有技术文档问答中表现不佳，检索增强生成（RAG）已成为知识密集型任务的标准方案。然而，现有标准RAG管线在处理需要结构化知识检索的查询时存在根本局限，例如遍历设备层级、识别资产连接关系或跨工艺流聚合规格参数等，通用检索手段难以应对。尽管已有工作将知识图谱与向量检索结合，并将RAG应用于工业领域（如P&ID问答、制造文档问答、维护聊天机器人），但尚无研究将知识图谱增强检索与按查询类别分析相结合，以明确结构化图遍历在哪些场景下优于语义搜索。因此，本文的核心问题是：如何为流程工业工程师问答构建一个能够桥接结构化知识图谱与RAG的端到端框架，并系统评估不同查询类型下结构化检索与语义检索的适用性，同时提供相应的评测基准和高效文档处理管线。

### Q2: 有哪些相关研究？

本文的相关工作主要分为三类。方法类方面，GraphRAG利用LLM从文档中抽取实体关系图并在查询时通过map-reduce聚合答案；LightRAG将图结构直接融入索引过程以降低成本；HybridRAG证明图检索与向量检索融合优于单一方式。但这些方法依赖对全语料进行昂贵的LLM实体抽取，而GubRAG使用预构建的领域知识图谱，可直接遍历已知工程关系，避免冗余抽取。应用类方面，工业领域已有设备维护知识图谱构建、数字孪生与知识图谱结合、智能制造混合KG-向量RAG、油藏工程双层GraphRAG、规则与LLM结合的维护KG构建，以及面向保密采购问答的ProcuRAG等。然而这些工作或统一应用检索策略而未分析查询类型差异，或未针对化工过程工业场景做逐查询类型的结构化检索评估，GubRAG填补了这一空白。评测与编排类方面，Adaptive-RAG训练分类器按复杂度路由查询，Self-RAG引入反思令牌实现按需检索，基于图的工作流框架优于单体提示，反思式护栏可提升准确率，工业中也有ReAct风格智能体用于IoT传感器访问。这些方法基于通用复杂度、对话状态或任务类型路由，GubRAG则通过工作流编排与领域知识图谱耦合来弥补这一差距。

### Q3: 论文如何解决这个问题？

GubRAG的核心思路是将领域知识图谱同时作为结构化检索源和向量检索的过滤器，从而弥合结构化知识与RAG之间的鸿沟。整体框架包含三个关键组件：知识图谱层、混合检索层和智能体工作流层。

在知识图谱层，作者没有采用GraphRAG式的自动实体抽取，而是直接从工程规格登记表、设备数据库等既有结构化数据源构建属性图，存储于Neo4j中，编码了Item、Asset、Stream、Pdf、ExternalMaterial五类节点和四类关系，并支持P&ID/PFD图纸上的实体定位。文档处理方面，作者基于MinerU布局分析，自研了定制表格抽取算法：先用RT-DETR检测单元格边界框，再通过面积比阈值α=1.05过滤合并单元格的内框，按几何共享范围分配行列并复制跨列单元格以保持网格对齐，最后逐格OCR并按行优先组装结构化表格，实现了10倍速度提升和9倍GPU内存节省。

检索层设计了两种策略。第一种将知识图谱遍历与向量检索结合：对结构化查询采用text-to-Cypher方式，由LLM根据图模式生成Cypher查询并执行；当查询需要图外信息时，利用KG关联的文档对向量搜索空间进行过滤，仅在子集V'⊆V中检索，最终上下文为C_G∪C_V'。第二种策略在此基础上引入层次化混合检索：文档按章节和块两级索引，每级融合稠密语义检索与BM25稀疏检索（RRF融合），先检索top-k块再返回其父章节以提供更广上下文，KG过滤在两个阶段之前均生效。

工作流层基于LangGraph实现了静态固定图和动态ReAct两种智能体编排，支持查询重构与指代消解、Cypher失败回退到语义检索、以及传感器数据库SQL模板查询，并在返回答案前引入LLM-as-a-judge机制检测幻觉。创新点在于：以显式结构化数据构建KG而非自动抽取、KG作为检索过滤器缩小搜索空间、层次化混合检索与KG过滤的协同、以及轻量级定制表格抽取流水线。在GuBench上整体准确率达91.7%，层次化混合检索在KG集成RAG基础上额外贡献23.4个百分点。

### Q4: 论文做了哪些实验？

论文在GuBench基准（300个专家验证的问答对，覆盖Items & Assets、Docs、Streams、Sensor Readings、Proc. & Troubleshooting五类查询）上开展实验，使用四款本地部署的开源模型（Qwen3-14B、Llama-3.3-70B、DeepSeek-V3、GPT-OSS-120B），温度设为0.02，由两名领域工程师按0/1/2三级评分（Cohen's κ=0.81），报告严格准确率。实验沿三条轴线展开：模型对比、检索策略对比、智能体工作流对比，并在100文档子集（约1万页、50题）上与LightRAG和标准RAG对比。检索策略结果显示：标准RAG准确率27.0%，KG+标准RAG升至68.3%（+41.3pp），GubRAG静态86.3%，动态91.7%（+23.4pp），延迟分别为2.4s、8.9s、16.1s、12.3s。模型对比中GPT-OSS-120B最高91.7%，DeepSeek-V3为87.0%，Llama-3.3-70B为85.0%，Qwen3-14B为84.0%；Qwen3-14B平均响应3.2s，GPT-OSS-120B为12.3s（3.8倍慢换7.7pp提升），TTFT均低于0.3s。动态工作流比静态高5.4pp且快约1.3倍。子集对比中GubRAG平均领先LightRAG 26.5pp、领先标准RAG 58.3pp。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在两方面：其一，表格处理仍是薄弱环节，文本分块会割裂表格行列关系，且即便检索到完整表格，LLM仍可能选错相邻行的值，导致生成错误而非抽取错误；其二，实验仅在单一化工设施数据上验证，跨工厂类型、文档格式与组织结构的泛化性尚未确认。未来可探索的方向包括：设计表格感知的分块与结构化表示（如将表格转为图或键值对索引），并在检索后引入单元格级校验或程序化查询（如Text-to-SQL）来约束LLM取值；构建多设施、多格式的跨域基准以检验泛化性；此外，可研究知识图谱与向量检索的自适应融合权重、动态Agent工作流的成本-精度权衡，以及将时序传感器数据与文档知识图谱联合建模，以支撑更复杂的工业诊断问答。

### Q6: 总结一下论文的主要内容

该论文提出GubRAG框架，旨在解决流程工业场景中标准RAG难以处理结构化知识检索的问题，如设备层级遍历、资产连接识别及跨工艺流规格聚合等查询。方法上，GubRAG将领域知识图谱同时作为结构化检索源和搜索过滤器，构建分层混合检索架构，并对比了静态与动态智能体工作流在四个开源大语言模型上的表现。研究还贡献了轻量级文档处理流水线，支持定制化表格提取且计算开销显著降低。在包含五类专家验证问答对的GuBench基准上，GubRAG整体准确率达91.7%，其中知识图谱与传感器数据库集成贡献41.3个百分点，分层混合检索额外贡献23.4个百分点；动态智能体工作流优于静态流水线且运行速度快1.3倍。结论表明，将结构化知识图谱与RAG桥接对流程工业决策支持问答系统具有显著益处。
