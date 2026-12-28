---
title: "MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms"
authors:
  - "Xuewei Chen"
  - "Gou Tan"
  - "Pengfei Chen"
date: "2026-12-24"
arxiv_id: "2612.41219"
arxiv_url: "https://arxiv.org/abs/2612.41219"
pdf_url: "https://arxiv.org/pdf/2612.41219v1"
categories:
  - "cs.SE"
  - "cs.AI"
tags:
  - "LLM故障诊断"
  - "多模态融合"
  - "指标-日志融合"
  - "大数据平台"
  - "时序异常诊断"
  - "参数高效微调"
  - "DoRA适配器"
  - "特征token化"
  - "工业故障诊断"
  - "可解释诊断"
relevance_score: 7.5
---

# MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms

## 原始摘要

Fault diagnosis is important for timely recovery in big-data platforms. Existing multimodal methods combine metrics and logs for fault diagnosis. However, metrics collected within a monitoring window can provide limited information for distinguishing fault types. Existing studies mainly examine the effect of removing metrics and provide limited evidence about fault diagnosis under this condition. We define such cases as metrics-insufficient faults (MIFs) and construct HadoopMIF to evaluate fault diagnosis under this condition. HadoopMIF pairs metrics and logs from the same monitoring window and records collection groups for evaluation. We propose MIF-Diag to combine diagnostic information from logs with complementary information from metrics. We extract features from both sources and use feature tokenization to convert them into a fixed-length sequence of embeddings for a pretrained large language model. We train DoRA adapters for fault detection and transfer the learned parameters to initialize fault classification. In group cross-validation on HadoopMIF, metrics alone yield a mean Cause Macro-F1 of 41.89%. Joint inputs achieve 89.72%, an improvement of 11.49 percentage points over logs alone. With fault detection decisions fixed, adapter transfer improves Cause Macro-F1 by 1.30 percentage points over direct fault classification training. After separate training on public Spark data, the fault detection model achieves 87.77% mean binary Macro-F1.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

大数据平台故障诊断对及时恢复至关重要，现有方法多融合指标与日志。然而，监控窗口内采集的指标信息量有限，难以区分故障类型，现有研究主要考察移除指标的影响，对指标可用但信息不足的情形缺乏证据。本文定义“指标不足故障”（MIFs），即指标在窗口内对区分故障类型提供有限信息的情形，并构建HadoopMIF数据集，包含Hadoop集群四个节点在正常及13种注入故障下的配对指标与日志，共4512个样本、101个采集组，记录采集组标识以支持按组划分。核心问题是如何在指标信息不足时，结合日志中的诊断信息与指标中的互补信息实现准确诊断。为此提出MIF-Diag，提取指标数值特征与日志内容及统计特征，经特征词元化转为定长嵌入序列，输入预训练大语言模型，并采用两阶段DoRA适配器迁移，先训练故障检测再初始化故障分类。实验表明，仅用指标平均Cause Macro-F1为41.89%，联合输入达89.72%，较仅用日志提升11.49个百分点。

### Q2: 有哪些相关研究？

相关研究主要分为四类。故障诊断与基准数据集方面，Hadoop故障研究识别了配置、资源、网络和执行问题；基于图的方法结合日志与指标对Hadoop和Spark故障分类。现有数据集各有侧重：Loghub提供HDFS和Hadoop日志，Exathlon提供Spark注入异常的时间序列，Hades提供Spark配对指标与日志用于二分类异常检测，但均缺少带故障类型标签和采集组标识的配对数据，HadoopMIF正是针对指标信息不足场景构建的。基于日志的方法包括Drain模板提取、DeepLog事件序列建模、LogAnomaly、LogBERT自监督学习、LogRobust、NeuralLog直接学习日志表示、LoFI故障描述抽取，以及LogFormer、LogLLaMA、LogLLM、UnseenLog等预训练模型适配方法。基于指标的方法有Anomaly Transformer和TimesNet。多模态方法如SCWarn、Hades、UAC-AD、FFAD、ICeTEA主要面向异常检测，而本文聚焦指标信息不足下的故障分类。预训练模型适配方面，One Fits All、Time-LLM、NetLLM支持特征令牌化，LoRA和DoRA用于参数高效微调；MIF-Diag在此基础上采用特征令牌化与两阶段DoRA适配器迁移，将检测阶段参数用于初始化分类任务。

### Q3: 论文如何解决这个问题？

MIF-Diag的核心思路是将日志中的诊断信息与指标中的互补信息融合，并借助预训练大语言模型实现指标不足场景下的故障诊断。整体框架分为特征提取、特征令牌化、DoRA适配器迁移和两阶段推理四个部分。

在特征提取阶段，指标按节点组织，经缺失值中位数填充、标准化和PCA降维后，四节点拼接得到128维指标特征；日志按节点和10秒时间窗划分为16组，去除占位符后统计词频、组件-词对、上报组件与严重级别，经TF-IDF加权和截断SVD得到每组24维内容特征，再拼接8维统计特征，标准化后形成512维日志特征，最终输入为640维向量。特征令牌化将向量切分为32组、每组20维，分别经线性投影和层归一化映射到主干隐藏空间，前置可学习前缀令牌后直接通过inputs_embeds送入冻结的Qwen3.5-2B主干，避免依赖词表查找，使输入长度与日志条数无关。

关键技术是DoRA适配器：与LoRA仅学习低秩更新不同，DoRA分离权重幅度与方向并同时学习二者，仅作用于六个全注意力层的q_proj和v_proj（秩8、缩放16）。分类时拼接最后两层隐藏状态，经可学习查询的注意力池化得到表示h，再由含512和256隐藏层的多头输出故障类型、组件和节点。

创新点在于两阶段DoRA适配器迁移：先训练二分类故障检测模型，再将其适配器参数迁移初始化诊断模型，重新初始化投影、池化、分类头与优化器后联合训练三个任务；推理时由检测模型判定正常或异常，异常时排除正常类后预测故障类型及组件、节点目标。

### Q4: 论文做了哪些实验？

论文在HadoopMIF和Spark公开数据集上开展实验。HadoopMIF含4,512个样本，采用三折分层分组交叉验证，按采集组划分并剔除依赖区间重叠样本，每折测试集约1,461–1,528个样本。评价指标以Cause Macro-F1为主，辅以Binary、Component和Node Macro-F1，并采用2,000次分组bootstrap计算95%置信区间。对比方法包括传统分类器（LR、RF、XGBoost、SVM）、神经分类器（MLP、参数匹配MLP、Transformer、CNN1D）、日志方法（NeuralLog、LogLLM及其Qwen配置）和多模态方法（Hades、UAC-AD、TVDiag、晚期融合）。主要结果：MIF-Diag联合输入在三随机种子下Cause Macro-F1为89.72%±0.56%，略高于XGBoost的89.43%±0.41%，种子84时达90.37%，Component和Node分别为95.70%和93.67%；仅用指标为41.89%，仅用日志为78.23%，联合输入较日志提升11.49个百分点，较晚期融合提升4.40个百分点。适配器迁移在固定检测决策下较直接分类训练提升1.30个百分点。在Spark数据上，故障检测模型平均Binary Macro-F1达87.77%。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向包括：其一，HadoopMIF仅覆盖Hadoop生态的13类故障，跨平台（如Spark、Kubernetes）泛化性尚未验证，未来可构建多平台MIF基准并检验迁移能力；其二，MIF-Diag相对XGBoost的平均优势仅0.29个百分点且排名随种子波动，说明LLM融合的增益尚不稳定，可探索更鲁棒的特征token化与适配器正则化策略；其三，当前仅做离线诊断，未涉及在线流式场景下的增量学习与概念漂移适应；其四，指标不足的判定依赖人工定义，可引入不确定性估计自动识别MIF样本并动态调节模态权重；其五，DoRA适配器迁移仅用于检测到分类，未来可扩展到根因定位与故障传播链推理，并结合可解释性分析揭示指标与日志的互补机制。

### Q6: 总结一下论文的主要内容

论文针对大数据平台中监控窗口内指标信息不足以区分故障类型的“指标不足故障”（MIF）问题，定义该场景并构建HadoopMIF数据集，包含4个节点、13种注入故障类型、4,512个样本及101个采集组，配对同一窗口的指标与日志并提供分组标识。方法上提出MIF-Diag：从指标和日志提取数值特征，经特征词元化转为固定长度嵌入序列输入预训练大语言模型Qwen3.5-2B，采用DoRA适配器微调，并通过两阶段适配器迁移——先训练故障检测再初始化故障分类，同时预测故障类型、组件和节点。实验采用三折分组交叉验证，MIF-Diag平均Cause Macro-F1达89.72%，较仅日志提升11.49个百分点，仅指标为41.89%；适配器迁移较直接训练提升1.30个百分点；在公开Spark数据上检测模型二分类Macro-F1达87.77%。结果表明日志与指标信息互补，联合建模可有效缓解指标不足问题。
