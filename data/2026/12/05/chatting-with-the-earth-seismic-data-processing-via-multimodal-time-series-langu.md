---
title: "Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models"
authors:
  - "Salvador E. Blanco"
  - "Jingxiao Liu"
  - "S. Mostafa Mousavi"
date: "2026-12-05"
arxiv_id: "2612.08456"
arxiv_url: "https://arxiv.org/abs/2612.08456"
pdf_url: "https://arxiv.org/pdf/2612.08456v1"
categories:
  - "cs.LG"
  - "cs.AI"
  - "physics.geo-ph"
tags:
  - "多模态时间序列语言模型"
  - "地震数据处理"
  - "思维链推理"
  - "可解释性"
  - "故障诊断"
  - "参数高效微调"
  - "软提示"
relevance_score: 8.5
---

# Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models

## 原始摘要

Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck. We extend OpenTSLM, a tokenized time-series language model, and demonstrate its use for end-to-end seismic data processing and source parameter estimation. By treating patched, three-component continuous physical waveforms as multimodal tokens, we align raw seismograms with the latent semantic space of a pre-trained LLaMa 3.2 1B parameter backbone. Under a parameter-efficient fine-tuning (PEFT) framework using Low-Rank Adaptation (LoRA) adapters, the model achieves 99.8% accuracy in event classification, alongside high-precision temporal phase picking (P-wave Mean Absolute Error of 0.067 s) and accurate earthquake magnitude estimation. Crucially, we leverage the model's inherent Chain-of-Thought (CoT) reasoning to generate natural language rationales alongside numerical predictions, reducing borderline classification errors by 52.2%. Finally, we illustrate the practical applicability of these linguistically derived picks in a preliminary proof-of-concept localization of two 2026 California earthquakes with epicentral errors within 30 km. These results establish the viability of multimodal conversational foundation models for physical time-series reasoning and interactive operational seismology.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文旨在解决传统地震深度学习模型的两个核心瓶颈：一是“黑箱”问题，即模型只能输出数值预测（如震相拾取、震级估计），无法提供物理依据或自然语言解释，导致分析师难以信任和验证；二是任务专用性，传统模型需针对每个任务从头训练，缺乏零样本泛化能力，难以适应分布外数据。作者提出将连续三分量地震波形视为多模态令牌，直接对齐到预训练大语言模型（LLaMa 3.2 1B）的语义空间，从而在保留高精度数值预测的同时，利用LLM的思维链（CoT）推理能力生成逐步自然语言解释，实现交互式、可解释的地震数据处理。这 bridging 了物理波形与人类可读推理之间的模态鸿沟，将地震深度学习从刚性数值预测转向可对话的诊断工作流。

### Q2: 有哪些相关研究？

相关工作主要分为三类：1）任务专用地震深度学习模型，如CRED、EQTransformer、PhaseNet用于事件检测和震相拾取，MagNet用于震级估计，这些模型精度高但缺乏解释性且任务单一；2）地震基础模型，如SeisCLIP（多模态对比预训练）、SeisT（多任务Transformer）、SeisLM（自监督波形基础模型）、SeismicXM（跨任务单台基础模型），它们提升了泛化性但仍为数值预测系统，无自然语言推理能力；3）LLM适配的时间序列模型，如Time-LLM、OpenTSLM（通用时间序列语言模型）和SeisMoLLM（地震LLM适配），其中SeisMoLLM虽用LLM但替换了语言生成头，保留任务专用数值头，不支持对话式CoT。本文扩展OpenTSLM，首次将软提示多模态LLM用于地震波形，保留生成式CoT和交互提示能力，与上述工作形成鲜明对比。

### Q3: 论文如何解决这个问题？

论文采用OpenTSLM-Soft Prompting架构：首先对三分量波形进行最小-最大归一化，并划分为非重叠patch，通过1D卷积和Transformer编码器得到patch嵌入；然后通过MLP投影层将嵌入映射到LLaMa 3.2 1B的隐藏空间，形成时间序列令牌Zi。为保留原始幅度信息，将每个Zi与包含该分量均值和标准差的文本描述Tdesc交错排列，并与任务提示Tpre/Tpost拼接成统一序列。LLM主干冻结，仅通过LoRA适配器（秩16，更新1.2%参数）微调，同时训练编码器和投影层。对于回归任务，复用MLP投影器作为回归头（权重绑定），避免浮点数的文本离散化误差。训练分两阶段：先用事件-噪声分类任务预热编码器和投影层，再多任务LoRA微调。推理时，模型可自回归生成CoT理由后再输出分类或数值，实现可解释预测。

### Q4: 论文做了哪些实验？

实验基于STEAD数据集，抽取20万条三分量波形，按震级、震中距和信噪比分层，划分80/10/10训练/验证/测试。评估任务包括：1）波形分类（地震 vs 噪声），基础准确率99.8%，加入CoT提示后错误减少52.2%，达到99.9%；2）震相拾取，P波MAE 0.067s，S波MAE 0.244s；3）震源参数估计，震级MAE 0.436，距离MAE 15.7km；4）消融实验显示P波拾取性能随训练数据量从24k到160k提升，MAE从0.388s降至0.067s；5）应用案例：对2026年加州两次地震进行定位，震中误差在30km内。与专用模型和基础模型对比，本文在检测任务上媲美SOTA，但在拾取和回归任务上数值精度略低，优势在于唯一支持自然语言CoT和交互提示。

### Q5: 有什么可以进一步探索的点？

局限性包括：1）均匀patch化会模糊高频P波初动，导致“视觉幻觉”，未来可探索多尺度patch或自适应小波；2）单台数据限制距离估计精度，可扩展为多台波形同时输入，利用自注意力进行三角定位；3）训练数据仅20万条，零样本泛化到全球不同构造区域需在SeisBench等多区域基准上扩展；4）当前仅概念验证了两次地震定位，需系统评估业务化性能；5）可探索混合架构，将高分辨率地震编码器（如SeisLM）与LLM结合，兼顾精度与可解释性；6）CoT理由可用于自动审计数据集标签错误，值得进一步开发为数据清洗工具。

### Q6: 总结一下论文的主要内容

本文提出OpenTSLM-Seismic，将三分量地震波形通过patch化、1D卷积和Transformer编码，再经MLP投影到LLaMa 3.2 1B的语义空间，以软提示方式与文本令牌交错，利用LoRA进行参数高效微调。模型在STEAD数据集上实现99.8%的事件分类准确率（CoT提示下99.9%），P波拾取MAE 0.067s，震级MAE 0.436，距离MAE 15.7km，并首次在连续波形上生成自然语言思维链解释，错误率降低52.2%。应用案例显示LLM衍生的震相拾取可用于地震定位（误差<30km）。论文论证了多模态对话基础模型在物理时间序列推理和交互式地震监测中的可行性，为可解释、可对话的工业时间序列分析提供了新范式。
