---
title: "Talking to Your Home's Data: Label-Free Question Answering over Ambient Sensor Data with HomeAsk"
authors:
  - "Alexander Karpekov"
  - "Sourish Gunesh Dhekane"
  - "Mengyu Yang"
  - "Sonia Chernova"
  - "Thomas Plötz"
date: "2026-12-09"
arxiv_id: "2612.14346"
arxiv_url: "https://arxiv.org/abs/2612.14346"
pdf_url: "https://arxiv.org/pdf/2612.14346v1"
categories:
  - "cs.HC"
  - "cs.AI"
tags:
  - "LLM规划器"
  - "自然语言问答"
  - "环境传感器"
  - "无标注时序检索"
  - "视觉-语言对齐迁移"
  - "确定性统计工具调用"
  - "可观测性判定"
  - "智能家居行为分析"
  - "时序语义接地"
  - "证据约束报告生成"
relevance_score: 7.5
---

# Talking to Your Home's Data: Label-Free Question Answering over Ambient Sensor Data with HomeAsk

## 原始摘要

Residents of instrumented homes and their caregivers often need insight into behavior that goes beyond discrete activity labels, such as whether meals are regular, whether nights are disrupted, or whether a routine has changed over months. Ambient sensors capture these behaviors continuously and unobtrusively, but traditional human activity recognition maps sensor data to closed label sets, and existing question-answering approaches largely target wearables or assume that every question can be answered from the available data. We formulate Human Activity Retrieval (HART), the task of retrieving, interpreting, and aggregating over time the sensor data that match a natural-language description of behavior, while explicitly determining whether a home's sensors can observe what is asked. We introduce HomeAsk, a system for HART over ambient smart-home sensors. Inspired by vision-language models, HomeAsk aligns unannotated sensor activation sequences with language, so that behaviors can be retrieved with natural-language queries without predefined activity labels. To answer a question, an LLM planner decomposes it into behaviors the home's sensors can observe; the matching windows are measured with deterministic statistics, and a second LLM call reports an answer constrained to these measurements or explains why the question cannot be answered. On 29 questions collected from caregiver interviews and run on recordings from three homes, HomeAsk reached a correct outcome for 76% of question-home pairs, either a supported answer or a justified refusal, as judged step by step by three independent raters. Grounding language in ambient sensor sequences also improved retrieval of annotated activities, raising mean average precision from 0.40 for a text-only baseline to 0.51.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文关注的是智能家居中环境传感器数据的自然语言问答问题。随着居家养老等场景的普及，住户及其远程照护者希望了解诸如“是否养成深夜吃零食的习惯”“父亲今天状态是否正常”这类高层次行为问题。环境传感器能持续、无侵入地捕捉这些行为，但主流的人类活动识别（HAR）范式将传感器数据映射到固定的封闭活动标签集，遵循封闭世界假设：像“夜里门是否开过”这类问题没有对应标签，而“她的作息是否改变”即便部分可由标签支持，也需人工聚合与解读。现有问答方法存在三方面不足：多数面向可穿戴传感器，依赖用户持续佩戴；部分依赖活动标注来生成问答或对齐语言，使可回答范围受限于标签集；且普遍假设问题一定能由现有数据回答，未判断传感器能否观测到所问内容。为此，本文形式化提出“人类活动检索”（HART）任务，即在不依赖预定义标签的前提下，检索、解读并随时间聚合与自然语言行为描述相匹配的传感器数据，同时明确判定家庭传感器能否观测到所问内容，并据此提出HomeAsk系统来回答该问题。

### Q2: 有哪些相关研究？

相关研究可按三条主线组织。方法类方面，智能家居HAR经历了从规则、传统机器学习到深度学习（RNN/LSTM/GRU、Transformer、GNN）的演进，并出现自监督预训练与迁移学习；语言嵌入与LLM提示也被用于零样本/few-shot识别，如将传感器事件转文本、结合户型图嵌入，以及LLMSense等直接提示LLM。检索类方面，CLIP式对比学习推动了跨模态自然语言检索，并扩展到音频、IMU、深度与热成像；检索分稀疏与稠密两类，本文采用稠密检索，并以P@k、mAP、MRR评测。应用与评测类方面，已有工作用智能家居数据评估昼夜节律、认知障碍与异常行为，但问题在设计时固定；TAO用本体加时间聚类推断预定义情境。最接近本文的是DeepSQA、Sensor2Text、SensorQA/SensorChat及LLM推理系统。区别在于：它们多依赖可穿戴传感器，且DeepSQA、SensorQA、SensorChat依赖数据集活动标注或问答对训练；本文面向环境传感器，无需活动标注，用窗口文本描述做对比对齐，并能显式判断问题是否可被现有传感器回答。

### Q3: 论文如何解决这个问题？

HomeAsk 将问题求解分为“训练与索引”和“问答”两个阶段。训练与索引阶段：先把环境传感器事件流切成 60 秒、重叠 30 秒的窗口，并用规则模板为每个窗口自动生成四条仅描述“何时、何地、哪些传感器被触发”的自然语言字幕，无需任何活动标签；随后训练一个从零开始的 Transformer 传感器编码器（引入 [CLS]、[TOD]、[DOW] 特殊 token 和相对位置偏置），并用冻结的 CLIP 文本编码器加可学习投影头编码字幕，通过 InfoNCE 对比对齐损失把窗口与字幕映射到共享嵌入空间，同时叠加连续跨度掩码的掩码语言建模损失（λ=0.5）学习事件序列结构；训练完成后将全屋所有窗口编码为可检索的嵌入索引。问答阶段：一次 LLM 规划调用读取用户问题与家庭传感器清单，判断哪些行为可被观测，将问题分解为若干概念，每个概念附带 1–6 条检索查询、硬过滤条件（时段、星期、房间、必须触发的传感器）和可检测性标记；对每个概念用文本编码器嵌入查询，在索引上按范围与时段过滤后以余弦相似度阈值检索匹配窗口；再由确定性统计与趋势检验对匹配窗口做时间聚合，最后由第二次 LLM 调用仅依据这些测量结果生成答案，或在传感器无法观测时给出有理由的拒答。创新点在于：以视觉-语言模型式的跨模态对齐实现无标签的行为检索；用 LLM 规划器把开放问题落地到具体家庭的传感器能力并显式建模可检测性；以“确定性测量 + LLM 报告”保证答案可溯源，并支持有依据的拒答。

### Q4: 论文做了哪些实验？

论文在CASAS数据集中三个家庭的环境传感器记录上开展了实验。首先，作者从照护者访谈中收集了29个自然语言问题，并在三个家庭上逐一运行，共形成87个“问题-家庭”对。三名独立评分者逐步评判流程各环节，包括可回答性判断、检索与最终结论。结果显示，HomeAsk在76%的“问题-家庭”对上得到正确结果，即给出有依据的回答或合理拒答；在双方均认为可回答的48个问题中，42个（87.5%）通过后续所有步骤并得到评分者支持。其次，为验证将语言与传感器序列对齐是否优于纯文本描述，作者用自然语言查询检索带标注的活动，标注仅用于评分。HomeAsk的传感器嵌入检索平均精度均值（mAP）为0.51，显著高于同一窗口文本描述的0.40，且在各活动上整体提升。对比方法包括纯文本基线；检索指标虽不能与分类指标直接比较，但其量级与近期同数据集零样本文本识别方法的宏F1相近。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有三：其一，评估仅覆盖三户家庭、29个问题，且由三位评分者逐步判定，样本与场景规模有限，未来可在更多户型、传感器布局与人群（如认知障碍老人）上验证泛化性，并引入更大规模、可复现的HART基准。其二，HomeAsk依赖LLM规划器将问题分解为可观测行为，规划失败或传感器覆盖不足时会直接导致拒答，可探索让规划器显式输出置信度与可观测性推理链，并结合主动询问澄清模糊问题。其三，检索对齐仅用窗口级文本描述，缺乏对长期趋势（如数月规律变化）的显式建模，可引入时间序列聚合模块或分层记忆，把统计测量与语义检索更紧耦合。此外，拒答的“合理性”判定标准较主观，可研究可解释的拒答依据生成与人工一致性评估。

### Q6: 总结一下论文的主要内容

论文针对智能家居环境传感器数据难以直接回答居民及照护者高层次行为问题（如饮食是否规律、夜间是否被打断）的痛点，指出传统人类活动识别依赖封闭标签集、现有问答方法多面向可穿戴设备且默认问题一定可答。为此，作者提出“人类活动检索”（HART）任务：根据自然语言描述检索、解释并随时间聚合传感器数据，同时判断家庭传感器能否观测所问内容。方法上提出HomeAsk系统，借鉴视觉-语言模型，将无标注传感器激活序列与语言对齐，实现无标签检索；回答时由LLM规划器将问题分解为可观测行为，用确定性统计测量匹配窗口，再由第二次LLM调用给出受测量约束的答案或说明无法回答。在三个CASAS家庭、29个照护者访谈问题上，76%的问题-家庭对得到正确结果（有依据的回答或合理拒答）；传感器嵌入检索的平均精度从纯文本基线的0.40提升至0.51。
