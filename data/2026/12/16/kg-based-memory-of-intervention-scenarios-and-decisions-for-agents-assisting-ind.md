---
title: "KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance"
authors:
  - "Krysto Dagues de la Hellerie"
  - "Mokhtar Boumedyen Billami"
  - "Catherine Faron"
  - "Fabien Gandon"
  - "Pierre Monnin"
date: "2026-12-16"
arxiv_id: "2612.26456"
arxiv_url: "https://arxiv.org/abs/2612.26456"
pdf_url: "https://arxiv.org/pdf/2612.26456v1"
categories:
  - "cs.AI"
tags:
  - "工业维护"
  - "知识图谱记忆"
  - "LLM智能体"
  - "记忆系统"
  - "干预场景"
  - "决策支持"
  - "知识提取"
  - "工业诊断"
relevance_score: 7.5
---

# KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance

## 原始摘要

The operational memory of maintenance technicians constitutes a strategic asset that is rarely formalized. In industrial environments, this knowledge, accumulated through years of field experience, is primarily transmitted orally and remains highly vulnerable to staff turnover. This thesis aims to create a structured memory of the heterogeneous data associated with industrial maintenance interventions, e.g., involving causal, temporal, and procedural information. In particular, we want to design and evaluate methods based on LLM agents that manage and access an integrated memory of maintenance interventions in the form of a knowledge graph. To achieve this, we address several research challenges: assess the memory forms supported by current memory systems w.r.t. requirements of industrial maintenance; design a memory model adapted to industrial entities and sequences; automatically extract, update and use this memory in the agents; and evaluate the methods in a real-world context. In our preliminary work, we have surveyed the various forms of memory in order to compare features of existing memory systems with the requirements of industrial maintenance, which combines abstract concepts with concrete interventions. This led us to propose a taxonomy of memory forms unifying definitions from the fields of cognitive science, knowledge management, and artificial intelligence.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决工业维护领域中技术人员操作记忆难以形式化、易随人员流动而流失的问题。研究背景在于，工业维护知识（如故障因果链、干预报告、技术规程）长期依赖口头传授和人工经验，虽在计算机化维护管理系统（CMMS）中有所记录，但分散且异构，缺乏结构化、可查询的持久记忆。现有基于大语言模型（LLM）的智能体记忆框架（如Mem0、Zep、MemOS、MemGPT）虽提供了持久可检索记忆，但普遍面向通用对话场景，以事实和用户偏好为核心，忽略了工业维护知识的过程性、时序性和领域特异性，无法同时覆盖程序性记忆、情景记忆和语义记忆等多种形态；同时文献中对“记忆”概念本身也存在定义混乱。因此，本文的核心问题是：如何设计并评估一种基于知识图谱的智能体记忆架构，能够统一表示、自动抽取和更新工业维护干预中的异构数据（因果、时序、流程信息），使分散的个体经验转化为可追溯、可解释、可实时访问的集体智能，从而支撑CMMS中的推理与决策。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，心理学与认知神经科学长期研究人类记忆，知识管理领域设计企业记忆，人工智能领域则发展出多种记忆类型，近期涌现出Mem0、Zep、HippoRAG、MemGPT等LLM智能体记忆架构；知识图谱作为显式知识结构化范式，已被GraphRAG、Zep、HippoRAG等用于构建智能体的长期记忆。本文指出这些工作虽共享部分术语，但概念内涵、范围与假设并不一致，缺乏统一框架，因而提出统一记忆形式分类法，并针对工业维护场景设计基于知识图谱的记忆模型，这是与上述通用记忆系统的核心区别。评测类方面，现有记忆框架多用LoCoMo和LongMemEval评测，但二者面向通用长对话，话题多样性有限，且仅覆盖准确检索一项能力，未涉及测试时学习、长程理解与选择性遗忘；本文认为其不适用于工业维护，需结合token消耗、延迟等成本维度重新评估。应用类方面，MaintNorm、MaintIE提供维护报告实体关系标注模式与数据集，MaintNet面向自然语言预测性维护，但它们仅覆盖本文评估流程的部分环节，将作为完整评估的基础而非替代。

### Q3: 论文如何解决这个问题？

论文针对工业维护场景中技术人员经验知识难以形式化、易随人员流动流失的问题，提出以知识图谱（KG）作为结构化记忆载体，由LLM智能体管理与访问异构维护数据（因果、时序、流程信息）。整体框架围绕三个研究问题展开：首先，为对齐现有记忆系统与工业维护需求，作者跨认知科学、知识管理与AI智能体记忆三个领域开展比较研究，构建了统一记忆分类法DORY（Duty Of Remembering memorY），以SKOS词表形式发布，含19个概念、25个标签、67条文献引文，从时间、程序、参数、共享四个维度刻画记忆，并据此将维护场景映射为情景记忆（干预报告）、语义记忆（技术文档）、程序记忆（动作序列）与工作记忆（交互暂存）。其次，在记忆模型设计上，采用知识图谱配合领域本体，以带类型节点（设备、动作、原因）和带标签边表示维护知识，兼顾语义丰富性与可扩展性，并支持可解释推理。第三，在自动构建与更新方面，提出混合抽取流水线：LLM负责实体与关系识别，语言规则处理因果与序列结构，本体对齐保证类型一致性，并叠加显式时间层（历史化、有效性、过期、版本管理）以控制多轮更新中的错误传播。创新点在于统一记忆分类法、KG记忆形式化及混合抽取加时间层的增量更新架构，且每条响应可追溯至原始文档以评估可靠性。

### Q4: 论文做了哪些实验？

论文目前处于初步阶段，尚未开展完整的实验验证，但已规划了系统的评估方案。在前期工作中，作者对现有记忆系统的记忆形式进行了调研，比较了各类记忆系统的特征与工业维护需求的匹配程度，并据此提出了统一认知科学、知识管理和人工智能领域定义的内存形式分类法。在评估设计方面，作者指出LoCoMo、LongMemEval等通用对话基准不适用于工业维护场景，因此计划基于现有工业维护数据集进行扩展或构建自有基准，并考虑采用合成数据生成方法以降低人工标注成本。评估指标不局限于传统的精确率或召回率，而是设计了融合语义、流程和操作维度的多维标准，包括知识图谱内部一致性、推荐相关性、对维护请求处理时间的影响以及可解释性，同时将token消耗纳入考量。整体评估采用双层方法论：内在评估关注图谱质量，外在评估关注增强后CMMS系统的性能表现，以验证该记忆方案在工业场景中的实际价值。

### Q5: 有什么可以进一步探索的点？

论文当前仍处于概念与初步阶段，局限性明显：记忆分类法尚未在真实维护场景中验证其覆盖度与可用性，KG模型设计、抽取与更新管线均未落地，评估指标也仅停留在设想层面。未来可探索的方向包括：一是将分类法与工业本体（如设备、故障模式、工序）对齐，检验抽象概念与具体干预记录的映射是否完备；二是研究从非结构化干预报告、技术文档中抽取因果与时序信息的鲁棒方法，并处理噪声、缺失与术语歧义；三是设计增量更新与冲突消解机制，保证记忆的新鲜度与一致性；四是引入人在回路与可解释性评估，衡量诊断时间缩短与建议可信度。个人认为还可探索多技师记忆的聚合与隐私边界，以及记忆遗忘/衰减策略，避免过时经验误导决策。

### Q6: 总结一下论文的主要内容

该论文针对工业维护领域技术人员经验知识难以形式化、主要依赖口头传递且易随人员流动流失的问题，提出构建基于知识图谱的维护干预记忆系统。核心目标是设计并评估基于LLM智能体的方法，以管理和访问融合因果、时序与流程信息的异构维护数据。方法上，论文首先调研现有记忆系统支持的记忆形式，结合工业维护需求提出统一记忆分类法，融合认知科学、知识管理与人工智能领域的定义；进而基于工业本体设计适配工业实体与序列的记忆模型，并开发从干预报告和技术文档中自动抽取、更新与使用记忆的流程。主要结论为：该分类法为记忆系统设计提供了概念基础，后续将通过知识图谱质量（一致性、完整性、时效性）与CMMS性能（诊断时间缩短、推荐相关性、可解释性）进行评估，以缓解工业维护知识流失问题。
