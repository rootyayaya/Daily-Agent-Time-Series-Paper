---
title: "xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models"
authors:
  - "Young-Seok Kweon"
  - "Gi-Hwan Shin"
date: "2026-12-30"
arxiv_id: "2612.47513"
arxiv_url: "https://arxiv.org/abs/2612.47513"
pdf_url: "https://arxiv.org/pdf/2612.47513v1"
categories:
  - "cs.CL"
tags:
  - "Agentic Time Series"
  - "RAG"
  - "可解释时序分析"
  - "时序报告生成"
  - "医疗时序基础模型"
  - "故障诊断迁移"
  - "证据溯源"
relevance_score: 7.5
---

# xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models

## 原始摘要

Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a cohort, individual risk scores can be difficult to interpret and trust without clinical context and supporting evidence. To provide this context, we propose xSleep-RAG, a retrieval-augmented generation framework that connects disease scores from a pretrained sleep foundation model with relevant clinical literature. The model uses a PSG recording and the subject's age and sex to produce a separate score for each disease. When a user asks about the six-year risk of a particular disease, xSleep-RAG extracts the disease name and uses embedding-based retrieval and reranking to identify the corresponding model output. It then selects the corresponding score, searches PubMed for studies on sleep and the requested disease, and ranks the retrieved articles by relevance. A language model uses the selected score and retrieved abstracts to produce a qualitative risk statement and a separate clinical explanation with citations. On the Sleep Heart Health Study dataset, disease extraction achieved 98.92% accuracy and medical entity linking achieved 100% accuracy among correctly extracted queries. Using the five highest-ranked articles, xSleep-RAG achieved 79.40% citation recall, 60.92% citation precision, and 68.94% citation F1. xSleep-RAG thus adds clinical context to sleep-based disease predictions through explanations that cite the supporting literature.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文聚焦于睡眠基础模型（SleepFM）在疾病风险预测中的可解释性与可信度问题。SleepFM 利用整夜多导睡眠图（PSG）和人口统计学信息，能够对心力衰竭、心肌梗死、卒中、心绞痛及全因死亡等结局输出风险分数，但单个风险分数本身缺乏临床语境和文献证据支撑，临床医生和患者难以判断其含义与可信度。现有睡眠基础模型（如 SleepFM）虽提供了睡眠阶段和生理模态的贡献分析，却未将个体预测与外部临床文献直接关联；而通用医学 RAG 工作（如 Almanac、MedRAG）主要面向文本问答，并未处理“从冻结的时序预测头中定位特定疾病输出”这一结构化检索问题。因此，论文提出 xSleep-RAG，目标是在不修改预训练预测模型的前提下，将自然语言疾病查询映射到 SleepFM 的对应输出，并检索 PubMed 临床文献，生成带有引用、区分模型输出与临床证据的解释性报告。

### Q2: 有哪些相关研究？

相关工作主要分为两条线。第一条是睡眠基础模型与可解释性：PFTSleep 通过掩码/增强信号块重建预训练 Transformer，再用于睡眠分期；SleepFM 采用留一对比目标对齐多模态嵌入，并扩展到疾病时间-事件预测，还分析了不同睡眠阶段和生理模态对疾病预测的贡献，但未将个体预测与临床文献连接；SleepLM 通过对比对齐、caption 生成和信号重建学习 PSG-文本联合表示，支持睡眠描述生成和跨模态检索，但它学习的是新的信号-语言表示，而非解释已有预测器输出。第二条是医学检索增强生成：Almanac 将检索与临床问答结合，并由医生评估事实性、完整性和安全性；MedRAG 提出 MIRAGE 基准（7,663 个问题、5 个医学 QA 数据集），系统比较 41 种语料、检索器和语言模型组合，并强调检索上下文大小和证据放置位置的敏感性。xSleep-RAG 与上述工作的区别在于：检索有两个输出——在冻结预测头中定位疾病输出的索引，以及与该疾病相关的临床文献；它不训练新的信号-语言模型，而是为已有预测器提供文献支撑的解释。

### Q3: 论文如何解决这个问题？

xSleep-RAG 由四个模块组成。首先，输入构建：对每名参与者使用整夜 PSG、年龄和性别，按固定问题模板生成五个查询（四种疾病加全因死亡），年龄归一化为 a/100，性别编码为 0/1。其次，疾病预测与睡眠分期：沿用 SleepFM 发布的通道组织、信号缩放、重采样和滤波流程，使用冻结编码器 Eθ 和冻结人口统计学感知预测头 Hϕ，得到模态嵌入 Zi 和 1065 维预测分数 ri，按查询疾病索引 jd 选取分数 ri,d；在 Cox 比例风险框架下该分数为对数相对风险，并计算两个百分位（同年龄组同性别参照与全队列参照，排除本人、并列取中秩）。睡眠分期头以 5 秒间隔预测 wake/N1/N2/N3/REM，再聚合为 30 秒 epoch 多数阶段，估计总睡眠时间、各阶段时长与比例、睡眠潜伏期、入睡后觉醒和睡眠效率，并由 Qwen3.8-9B-Distill 依据 NSF 建议生成睡眠摘要。第三，检索器：Info Extractor 用 Qwen3.8-9B-Distill 从查询中抽取疾病表达、年龄、性别、物主代词和预测时域，形成 info.json；Head Retriever 将疾病表达与 SleepFM 输出定义（Markdown 文档）做医学实体链接，Qwen3-Embedding-0.6B 检索 20 个候选、Qwen3-Reranker-4B 选出最高条目并返回头索引 jd；Search Engine 通过 NCBI E-utilities 查询 PubMed（ESearch 取 PMID，EFetch 取标题、摘要和元数据）；Relevance Score Evaluator 按疾病特定搜索意图对标题-摘要对打分排序，返回 top-k 文章并保留 PMID/DOI。第四，证据支撑解释：答案生成器接收原始问题、选中结局及原始分数、两个百分位、睡眠摘要和检索文章，输出相对参照组的分数解读、当晚睡眠特征描述、带引用的临床解释和参考文献列表，并以 Yes/No 给出六年二分类预测；结构化记录保留原始 SleepFM 分数，若摘要无适用证据仍可报告模型结果与睡眠摘要。

### Q4: 论文做了哪些实验？

实验使用 Sleep Heart Health Study（SHHS）基线数据。从 5,804 名 SHHS1 参与者中排除 11 名无基线 PSG、21 名年龄截尾或越界、3,608 名记录不足以评估至少一种疾病或生存状态者，最终纳入 2,164 人（967 男、1,197 女），按六年随访确定结局，五类结局阳性数分别为心衰 308、心梗 321、卒中 226、心绞痛 464、全因死亡 289，共生成 10,820 个查询。评估指标包括引用召回 CR、引用精确率 CP、引用 F1 CF1（MiniCheck-Flan-T5-Large 判定句子是否被引用摘要支持，CP 遵循 ALCE 的贡献判据）、Context Relevance@k、Answer Relevance 以及最终二分类的精确率/召回率/F1。结果显示：疾病抽取总体准确率 98.92%（心绞痛 94.59%，其余四类 100%），正确抽取查询的医学实体链接准确率 100%，下游评估保留 10,703 个查询；睡眠分期 epoch 级准确率 85.40%、宏 F1 78.75%、Cohen's kappa 0.798，N1 F1 最低（47.47%），wake 最高（92.66%）。R5 条件下总体 CR 79.40%、CP 60.92%、CF1 68.94%、CRel@5 80.00%、AR 99.42%，二分类精确率 18.02%、召回率 79.73%、F1 29.39%；分结局看心梗 CF1 最高（87.47%），全因死亡最低（51.29%）。R5 与 R10 对比显示 CR 从 79.40% 升至 80.34%、CRel 从 80.00% 升至 82.00%，但 CP 从 60.92% 降至 49.12%、CF1 从 68.94% 降至 60.96%，说明增加检索文章会引入主题相关但不支撑具体论断的引用。

### Q5: 有什么可以进一步探索的点？

论文自述的局限包括：仅使用固定问题模板，未来需测试同义词、缩写和不同措辞下的疾病抽取与实体链接鲁棒性；引用支持性仅由自动检查评估，需临床医生判断解释的实用性和不确定性传达是否清晰；要识别个体记录中哪些特征驱动了 SleepFM 预测，需要单独的特征归因分析。此外，最终二分类精确率和 F1 偏低，部分源于 LLM 未获得风险分数与观测结局的示例映射或预设决策阈值，只能从相对风险、睡眠特征和文献中推断，导致倾向预测阳性；可探索校准的风险阈值、少样本示例或 verifier 机制。检索方面，R10 显示 CP 下降，可研究引用筛选、句子级证据路由或引用验证器。论文还提出将文本解释扩展为语音解释（TTS 与神经声码器、语音转换控制音高节奏），以改善低健康素养人群的理解。从 Agentic Time Series 视角，还可探索多轮追问、证据冲突处理、跨模态证据（睡眠分期、呼吸事件）与文献证据的联合路由，以及把该框架迁移到工业故障诊断中的“分数-证据-报告”链条。

### Q6: 总结一下论文的主要内容

论文提出 xSleep-RAG，一个面向睡眠基础模型疾病预测的检索增强生成框架。它不修改预训练的 SleepFM 编码器和预测头，而是通过自然语言查询抽取疾病表达，用嵌入检索与重排序在冻结预测头的 1065 维输出中定位对应疾病索引，选取对数相对风险分数并计算同年龄性别组与全队列两个百分位；同时从预测睡眠阶段估计睡眠指标并生成睡眠摘要，检索 PubMed 文献并按疾病搜索意图排序，最后由 Qwen3.8-9B-Distill 生成区分模型输出与临床证据、带 PMID 引用的解释和 Yes/No 六年预测。在 SHHS 2,164 名参与者、10,820 个查询上，疾病抽取准确率 98.92%、实体链接 100%，R5 下引用召回 79.40%、引用精确率 60.92%、引用 F1 68.94%、上下文相关性 80.00%、答案相关性 99.42%，二分类 F1 为 29.39%。论文的核心贡献在于把时序基础模型的个体风险分数与可追溯的临床文献证据连接起来，形成“分数—证据—报告”的可解释链路，对可解释时序分析、时序报告生成和证据溯源型 Agent 工作流具有明确借鉴价值。
