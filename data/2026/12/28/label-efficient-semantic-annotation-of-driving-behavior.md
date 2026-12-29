---
title: "Label-Efficient Semantic Annotation of Driving Behavior"
authors:
  - "Osho Osho"
  - "Suchetana Chakraborty"
date: "2026-12-28"
arxiv_id: "2612.44468"
arxiv_url: "https://arxiv.org/abs/2612.44468"
pdf_url: "https://arxiv.org/pdf/2612.44468v1"
categories:
  - "cs.LG"
  - "cs.IR"
tags:
  - "semantic annotation"
  - "LLM reasoning"
  - "multivariate sensor streams"
  - "driving behavior"
  - "knowledge-guided"
  - "label-efficient"
  - "interpretable descriptors"
  - "human-in-the-loop"
relevance_score: 6.5
---

# Label-Efficient Semantic Annotation of Driving Behavior

## 原始摘要

Annotating driving behavior in naturalistic settings is critical for road safety and driver monitoring systems, yet it is constrained by the scarcity of labeled data and the cost of manual annotation. Driving data record high-frequency, multivariate sensor streams rich in behavioral information, but turning them into interpretable labels requires expert annotation that does not scale. We introduce AutoLabel, a knowledge-guided framework that annotates driving behavior directly from raw sensor data without instance-level labels; human input is limited to a predefined behavior taxonomy and a small set of expert rules, specified once. AutoLabel formulates behavior discovery as a single objective over representations, clusters, and their temporal coherence. Semantic grounding is then performed by a large language model that reasons comparatively over interpretable descriptors under the expert rules, assigning each discovered behavior a label with an agreement-based confidence. On three real-world driving datasets, AutoLabel achieves up to 97.8% macro-F1, outperforms the closest annotation-based method by more than 20 points, and performs comparably to label-efficient methods that require labeled data.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决自然驾驶数据中驾驶行为语义标注的规模化瓶颈问题。研究背景在于，道路交通事故每年造成大量伤亡，构建智能交通系统需要准确、可解释的驾驶行为表征，而现代车辆虽能持续产生高频多变量传感器数据（IMU、GPS、CAN总线等），但将这些原始信号转化为人类可解释的行为语义（如激进、谨慎、正常）依赖专家人工标注，成本高昂且难以扩展——仅一小时50Hz采样数据就约有18万个时间步，人工标注不可行。现有方法存在明显不足：早期基于规则阈值的方法虽可解释，但固定数值阈值难以跨车辆、传感器和交通条件迁移，也无法捕捉多维细微行为；半监督、自监督等标签高效方法虽减少了对密集标注的依赖，但仍需人工输入来赋予学习到的表征以语义，且不产生显式语义标签；近期将大语言模型用于标注的尝试多假设时间边界明确，而真实驾驶行为是连续、重叠且依赖上下文的。此外，安全关键事件极为罕见（常低于2%），类别分布严重不平衡，信号在视觉上相似，行为转换短暂微妙，公开数据集缺乏可靠的实例级标签。因此，本文的核心问题是：如何在不依赖实例级人工标注的前提下，从原始高频驾驶传感器数据中生成可解释、时间上一致的语义行为标注，且使人工投入和模型调用次数不随数据规模增长。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，早期专家系统采用规则启发式（如加速度阈值判定激进驾驶）和模糊逻辑控制器将传感器测量映射为语言描述符，虽透明但依赖固定数值阈值，跨车辆与场景适应性差；近期表征学习方法从无标签或部分标签时序数据中提取潜在行为结构，但目标在于表征学习而非语义标注，仍需下游监督或任务特定映射才能获得语义标签。评测与标注类方面，ConAnnotate 框架用对比学习嵌入原始信号并借助 LLM 比较查询嵌入与少量原型来推断标签，是最接近本文的工作，但其假设预定义类别词表、清晰的类内结构和明确的时间边界，难以应对自然驾驶中行为平滑过渡、时间重叠与语义模糊的特点。标签高效学习类包括数据增强、半监督与自监督（对比学习、TS2Vec 式时序表征）方法，它们减少但未消除对标注的依赖，且通常需伪标签、监督任务头或下游分类器赋予语义。此外，基于 LLM 的时序方法如小样本多变量分类（patch 卷积编码器加 LoRA 适配）和 SensorGPT（文本合成传感器数据）分别受限于时序模式一致性和确定性文本到信号映射，难以刻画细微、依赖上下文的行为。本文 AutoLabel 的区别在于：无需实例级标签，仅需一次性给定行为分类体系与少量专家规则，将行为发现建模为表征、聚类与时间一致性的单目标优化，再由 LLM 在专家规则下对可解释描述符做比较推理完成语义接地，并以一致性置信度输出标签，从而直接实现语义标注而非仅学习表征。

### Q3: 论文如何解决这个问题？

AutoLabel 采用两阶段框架，在无实例级标签的条件下直接从原始传感器数据生成驾驶行为标注。整体目标是学习映射 φ：ℝ^{T×d}→C^T，将每个时间步归入预定义分类体系 C（低、中、高三级激进程度），监督仅来自分类体系 C 和少量专家规则 R。

第一阶段为潜在结构发现。首先将记录切分为重叠窗口（长度 w、步长 s），用 CNN–BiLSTM 编码器提取窗口嵌入，并配以解码器重建输入。训练目标由重建损失与相邻窗口余弦损失组成：前者保留运动信息，后者施加表示层面的时间连续性软约束（两者互补，避免嵌入坍缩到单一方向）。随后对 ℓ2 归一化嵌入执行 K-Means（k-means++ 初始化）得到聚类中心与初始分配，聚类数由分类体系大小固定。为消除边界效应和短时噪声造成的虚假切换，将分配序列建模为线性链 CRF，一元势取到最近中心的距离，成对势为 Potts 惩罚（切换代价 λ，按簇内平均平方距离自适应设定），用 Viterbi 算法精确求解，等价于联合目标中的平滑步骤。

第二阶段为知识引导的语义落地。由于嵌入不可解释，方法回到传感器通道，对速度、纵向加速度、车头时距等计算均值、标准差和尖峰计数等可解释描述符（尖峰阈值由无标签数据的差分标准差自适应确定）。将专家规则以自然语言写入提示，每轮从各簇随机抽取一个窗口的描述符，一次性提交给 LLM 进行跨簇比较推理，输出各簇类别；重复 R 轮有效查询，以多数投票确定簇标签，并以投票一致率作为置信度。最后将簇标签传播到窗口，再按多数投票聚合为时间步标签。

创新点在于：将表示学习、聚类与时间一致性统一为单一目标并在表示层和分配层双重施加时间连贯性；用 LLM 基于定性规则和可解释统计量完成比较式语义对齐，无需任何实例标签，且置信度可量化。

### Q4: 论文做了哪些实验？

论文在三个真实驾驶数据集上评估AutoLabel：NGSIM US-101（2000条车辆轨迹，约30.8小时，10Hz）、UAH-DriveSet（40次行程，超8.33小时，含正常/疲劳/激进驾驶）和自建数据集（10次行程，15小时，城市与高速道路，智能手机IMU/GPS加视频）。所有数据统一为10Hz、4个输入通道（速度、纵向加速度、时间车头时距、逆空间车头时距），按70%/30%划分训练/测试记录，无记录重叠。对比方法包括标签高效表示学习基线TS-TFC、TimesURL、TS2Vec、MHCCL（使用10%标注训练窗口）以及基于标注的ConAnnotate。AutoLabel不使用任何实例级标签。结果显示：在NGSIM US-101上准确率96.09%、宏F1 96.15%，为最佳；在UAH-DriveSet上宏F1最高达97.76%（准确率97.48%，TimesURL准确率略高为98.10%）；自建数据集上TimesURL略优（98.20% vs 97.28%），差距不足1个百分点。相比ConAnnotate，宏F1分别提升21.74、21.44和21.05个百分点。各类别F1均保持在94%以上，高激进类别虽占比最小（5.35%–23.80%）仍表现稳健。

### Q5: 有什么可以进一步探索的点？

论文的局限性与可探索方向主要有：其一，AutoLabel 依赖预先定义的行为分类体系和少量专家规则，规则设计本身带有主观性，跨数据集、跨驾驶文化或不同传感器配置时规则迁移性存疑，未来可研究规则的自动归纳或从领域知识库中检索生成规则。其二，语义对齐完全交由 LLM 比较式推理完成，LLM 的幻觉与标签偏差可能影响置信度校准，可探索多模型投票、检索增强或引入人在回路的不确定性主动询问机制。其三，实验仅在三个数据集上验证且类别为低/中/高三级激进度，粒度较粗，未来可扩展到更细粒度的行为类型（如跟车、变道、急刹）及多模态数据（视频、生理信号）。其四，聚类数与时间一致性超参的敏感性、在线流式场景下的增量标注能力尚未充分讨论，可研究自适应聚类与持续学习框架。此外，可探索将置信度用于下游风险预警，形成“标注—诊断—反馈”闭环。

### Q6: 总结一下论文的主要内容

论文针对自然驾驶数据中行为标注依赖专家、成本高且难以规模化的问题，提出AutoLabel框架，实现无需实例级标签的驾驶行为语义标注。方法分两阶段：第一阶段通过单一目标联合优化表示学习、聚类与时间平滑，先用CNN-BiLSTM编码器结合重构损失与余弦一致性损失学习窗口嵌入，再以K-Means聚类并用Viterbi算法求解带切换惩罚的CRF实现时序平滑；第二阶段由大语言模型依据预定义行为分类体系和少量定性专家规则，对可解释统计描述符进行相对比较推理，为每个聚类赋予语义标签及基于一致性的置信度。在三个真实驾驶数据集上，AutoLabel宏F1最高达97.8%，较最接近的标注方法提升逾20个百分点，并与需标注数据的标签高效方法表现相当，且人工输入与LLM调用次数不随数据规模增长。
