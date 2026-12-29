---
title: "Towards Interoperable LLM-Driven Fault Diagnosis Using Asset Administration Shells in Industry 4.0"
authors:
  - "Hesam Rezaee Ahvanouee"
  - "Niloofar Jafarnia"
  - "Franz Christopher Kunze"
  - "Gianluca Manca"
  - "Alexander Fay"
date: "2026-12-28"
arxiv_id: "2612.44781"
arxiv_url: "https://arxiv.org/abs/2612.44781"
pdf_url: "https://arxiv.org/pdf/2612.44781v1"
categories:
  - "eess.SY"
tags:
  - "LLM故障诊断"
  - "工业4.0"
  - "Asset Administration Shell"
  - "知识图谱"
  - "语义互操作性"
  - "可解释诊断"
  - "结构化诊断报告"
  - "语义验证"
  - "LLM模型选择"
  - "工业资产信息模型"
relevance_score: 7.5
---

# Towards Interoperable LLM-Driven Fault Diagnosis Using Asset Administration Shells in Industry 4.0

## 原始摘要

Fault diagnosis in industrial systems is challenged by heterogeneous data sources, evolving asset configurations, the lack of semantic consistency, and the need for interpretable and interoperable decision support throughout the asset lifecycle. To address these challenges, particularly the semantic representation and interoperability of diagnostic results, this paper proposes a large language model (LLM)-driven fault diagnosis approach based on the Asset Administration Shell (AAS), a standardized digital representation of industrial assets. An AAS-based information model, represented as a knowledge graph (KG), provides the foundation for semantic querying, contextual information retrieval, and structured reasoning in LLM-based diagnosis. Furthermore, a dedicated semantic FaultDiagnosisResult submodel is introduced to establish a standardized semantic link between fault diagnosis results and AAS-based asset information models for interoperable integration of diagnostic findings, explanations, and recommended corrective actions. The proposed approach is evaluated through the rule-based transformation of plant information into AAS format and the automatic generation of AAS-compliant FaultDiagnosisResult submodels using three LLMs. The results demonstrate the feasibility of rule-based transformation of plant information into a structured AAS-based KG and using LLMs to generate AAS-compliant representations of fault diagnosis results. However, substantial differences in generation quality across the three LLMs highlight the influence of model selection and underscore the importance of semantic validation in ensuring the reliability of automatically generated AAS submodels.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

工业信息物理系统通过传感器时序数据监测设备行为，故障检测识别异常症状，故障诊断则推断导致症状的故障部件。基于模型的方法虽可靠，但为复杂工厂手动构建系统模型成本高昂；传统诊断接口常只给出原始测量或抽象报警，缺乏对受影响部件与根因的解释，降低操作员信任并延误维护决策；同时诊断结果缺乏标准化语义表示，限制了跨工具、跨生命周期阶段的互操作、复用与可追溯性。大语言模型虽能生成可读解释并整合异构信息，但在工业场景中易产生幻觉（报告幻觉率约20%–58%），且多模态模型难以对齐工程时序与文本结构信息。已有混合架构将症状提取与解释分离，借助知识图谱与LLM推理取得一定效果，但仍是独立流水线：直接读取AML文件、仅以自然语言返回假设，诊断结果既未附着到相关资产，也无法被其他工业4.0组件访问，难以在资产生命周期中追溯。因此，本文要解决的核心问题是：如何以资产管理壳（AAS）作为中心数据层，使基于AAS的资产信息能够作为LLM故障诊断的知识来源，并将诊断结果以具有明确语义、机器可读、可互操作的形式回写到AAS中，从而把诊断发现、解释与建议措施标准化地关联到资产信息模型。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，工业系统信息建模采用AML描述物理组件与连接，但缺乏图查询与本体推理支持；RDF/OWL支持SPARQL查询与SHACL验证，却未覆盖资产生命周期管理与诊断结果集成；AAS作为标准化数字资产表示框架，通过子模型（如AutomationEngineering、TechnicalData）集成ECAD与P&ID信息，并可转换为RDF/OWL。故障诊断方法包括定时自动机与离散事件系统形式化（如Maier的BUTLA、OTALA及ANODA异常检测）、Leite等的AutoML离散与混合故障诊断框架、Bozzano等的时变故障传播图、Kunze与Fay的自适应因果有向图、Gao等的区域自动机、El Bouzaidi等的定时自动机与双幺半群代数、Petri网残差及随机Petri网过程挖掘等。AAS自动生成方面，规则方法依赖预定义模式映射，确定性强但维护成本高；LLM方法利用语义理解减少手工映射，但结构有效性与语义一致性仍是挑战。本文与上述工作的区别在于：首次将LLM驱动诊断与AAS标准化语义表示相结合，提出FaultDiagnosisResult子模型以建立诊断结果与资产信息模型间的标准化语义链接，并通过三个LLM的生成质量对比强调语义验证的必要性，填补了AAS生态中诊断结果表示与管理研究不足的空白。

### Q3: 论文如何解决这个问题？

论文提出了一套基于资产管理员壳（AAS）与大语言模型（LLM）的四阶段互操作故障诊断方法。整体框架为：首先将异构工厂工程信息（AML模型）通过预定义映射规则的Python脚本自动转换为标准化AAS子模型（AutomationEngineering、TechnicalData），再用py-aas-rdf库转为知识图谱（KG），并借助SOSA/SSN本体关联传感器、执行器与可观测/可操作属性，用OpenMath本体形式化描述各离散状态内信号的时序演化。第二阶段将期望系统行为建模为时间自动机并融入KG。第三阶段进行偏差分析：将故障记录与无故障均值残差归一化后按自动机状态分段，用规则分类器赋予偏移、漂移、丢包等定性模式及严重度评分，并以sosa:Observation形式挂接到运行节点，实现从偏差到受影响部件、拓扑位置与执行上下文的可追溯。第四阶段由LLM经MCP服务器连接SPARQL端点按需检索KG（图不入提示词、无需工厂特定训练），从匿名运行节点出发沿传感器与状态追踪受影响部件，并依据拓扑传播路径对根因假设排序（如泵泄漏应引发下游相关偏差，而传感器故障仅影响单点读数），输出含排序假设、解释与纠正建议的诊断报告。创新点在于：提出专用的FaultDiagnosisResult子模型，标准化记录故障假设（AffectedPart、FaultType、Description）、诊断摘要、被测设备、测试台、责任人与所用LLM模型等溯源信息；并用LLM将文本报告自动转换为符合AAS元模型的机器可读实例，实现诊断结果与资产信息的语义链接和跨应用复用。

### Q4: 论文做了哪些实验？

论文以航空主发动机燃油系统为工业用例，包含8个单组件故障场景（f1–f8），每个场景在5次独立运行中由Gemini-2.5-Pro诊断，共产生40份文本诊断报告作为输入。实验核心是评估将文本诊断报告转换为AAS合规的FaultDiagnosisResult子模型的能力，共进行120次生成尝试（3个LLM × 40份报告）。对比模型为Mistral 4、Qwen 3和GPT-OSS，温度参数固定为0，提示词冻结。由于没有现成的自动生成方法，未设传统基线，仅在三者间做比较。评估以专家手工构建并验证的40个真值子模型为参照，每个模型含760个参考元素，采用有效生成率（EGR）及Correct、Incorrect、Missing、Generation Failed四类指标。主要结果：Qwen 3的EGR最高，为96.3%（732正确，28错误，0缺失，0失败）；Mistral 4为82.1%（624正确，117错误，19失败）；GPT-OSS最低，仅47.8%（363正确，354错误，24缺失，19失败）。结果表明基于规则的信息转换与LLM生成AAS子模型可行，但模型选择对生成质量影响显著，需语义验证保障可靠性。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在三方面：一是评估仅基于规则化转换的实验数据，缺乏真实工业场景验证，可扩展性与鲁棒性尚未充分检验；二是三个LLM生成质量差异显著，仍存在Fail与Missing案例，说明语义正确性无法保证，模型选择与提示设计的影响需系统研究；三是缺少自动化语义校验机制，人工审核难以支撑大规模部署。未来可探索：引入基于SHACL或本体约束的自动验证流水线，对生成的FaultDiagnosisResult子模型进行闭环校验与修复；结合检索增强与领域微调提升LLM对AAS元模型语义的遵循度；将诊断结果反馈至知识图谱形成持续学习闭环；并扩展到多资产、跨工厂的联邦式互操作场景，评估端到端时延与可解释性权衡。此外，可研究LLM与符号推理的混合架构，以兼顾生成灵活性与语义可靠性。

### Q6: 总结一下论文的主要内容

本文针对工业4.0故障诊断中数据异构、资产配置演化、语义不一致及诊断结果缺乏互操作性的问题，提出一种基于资产管理壳（AAS）的大语言模型（LLM）驱动故障诊断方法。核心思路是将工厂信息按规则转换为AAS格式并构建知识图谱，为LLM提供语义查询、上下文检索与结构化推理基础；同时设计专用的FaultDiagnosisResult子模型，以标准化、机器可读方式表达故障发现、解释与纠正建议，实现诊断结果与资产信息模型的语义关联。实验利用三种LLM自动生成符合AAS规范的诊断结果子模型，验证了规则转换与LLM生成结构化表示的可行性，但不同模型生成质量差异显著，仍存在失败与缺失案例，表明需引入语义验证机制保障可靠性。该工作为LLM驱动诊断融入可互操作资产信息基础设施提供了路径。
