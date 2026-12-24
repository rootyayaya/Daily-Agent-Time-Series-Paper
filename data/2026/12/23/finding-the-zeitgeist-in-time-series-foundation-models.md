---
title: "Finding the Zeitgeist in Time Series Foundation Models"
authors:
  - "Felix Divo"
  - "Paul Rabich"
  - "Maurice Kraus"
  - "Ruben Härle"
  - "Simon Kohaut"
  - "Patrick Ahrend"
  - "Devendra S. Dhami"
  - "Kristian Kersting"
date: "2026-12-23"
arxiv_id: "2612.39630"
arxiv_url: "https://arxiv.org/abs/2612.39630"
pdf_url: "https://arxiv.org/pdf/2612.39630v1"
categories:
  - "cs.LG"
tags:
  - "Time Series Foundation Models"
  - "Mechanistic Interpretability"
  - "Sparse Autoencoders"
  - "Feature Characterization"
  - "Automated Captioning"
  - "Semantic Description"
  - "Latent Feature Atlas"
  - "Model Steering"
  - "Unsupervised Interpretability"
relevance_score: 6.5
---

# Finding the Zeitgeist in Time Series Foundation Models

## 原始摘要

Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable temporal patterns. Moving beyond only probing for hypothesized concepts, SAEs cast opaque model internals into disentangled, often monosemantic features. To structure their large latent space, we establish Zeitgeist, an unsupervised method for fully automated characterization of individual latent features. Zeitgeist enables creating a characterizing atlas of activating geometries, captions, frequency, locality, and positional affinity, describing the inner workings of TSFMs. We demonstrate Zeitgeist's generality across 9 TSFMs, spanning 3 architectural families, and provide new insights into their systematic differences in representation structure. Moreover, we show that Zeitgeist's internal representations are not only a tool for interpretability but can also be leveraged for targeted interventions on a TSFM's activations, providing a strong foundation for steering downstream applications.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

时间序列基础模型（TSFM）虽在零样本预测和迁移任务上表现优异，但其内部表征机制仍缺乏深入理解。现有方法主要依赖线性探测，但探测效果受限于预设标签的多样性与完备性——研究者必须事先知道要寻找什么概念，才能识别它，这无法对模型内部进行穷尽式描述。与此同时，稀疏自编码器（SAE）在语言和视觉模型的机制可解释性研究中已展现出强大能力，能够无监督地提取解耦、常为单义的特征，但这一工具尚未在TSFM上得到系统确立。此外，SAE潜在空间规模庞大、结构复杂，如何将其组织为人类可理解的形式仍是一大挑战。因此，本文要解决的核心问题是：SAE能否有效迁移到TSFM以发现可解释的时间模式特征，并如何对海量潜在特征进行自动化、结构化的刻画，从而系统揭示TSFM的内部表征规律并支持下游干预应用。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，稀疏自编码器（SAE）已被用于语言与视觉模型的机制可解释性，通过将隐藏状态分解为稀疏方向实现特征发现，并发展出Matryoshka SAE、Temporal SAE等结构化变体及自动化自然语言解释方法，这些构成了Zeitgeist的方法基础。应用类方面，已有工作将自编码器用于动力系统稀疏潜坐标学习、时间序列分类中的SAE与激活修补结合，以及无隐藏状态访问的黑盒稀疏解释；最接近的是在Chronos-T5-Large上训练TopK SAE并关联合成时序模式，以及在MOMENT上应用SAE研究潜变量引导。评测与探测类方面，探测研究检验TSFM隐藏状态中预定义时序概念的可恢复性及其随层深和模块的变化，另有工作分析秩结构、组件冗余、预测幻觉与信号子空间，以及受控时序干预响应。与这些工作相比，Zeitgeist的区别在于：不依赖预设时序概念标签，而是无监督学习特征并自动刻画其激活模式；突破单模型研究，跨9个TSFM、3个架构家族及多种SAE变体构建可比较的特征图谱，并支持基于观察到的推理模式进行激活引导。

### Q3: 论文如何解决这个问题？

论文提出Zeitgeist框架，通过稀疏自编码器（SAE）对时间序列基础模型（TSFM）的内部表示进行机制可解释性分析。整体流程分为四个阶段：激活提取、SAE分解、特征图谱构建与下游干预。首先，将输入时间序列切分为非重叠patch，从冻结TSFM的隐藏层提取每个patch位置的残差流隐藏状态，聚合成SAE训练数据集。随后采用BatchTopK稀疏自编码器将高维隐藏状态分解为过完备稀疏特征，默认的Temporal SAE（T-SAE）结合嵌套字典前缀重建与对比损失，鼓励同一窗口内相邻patch获得相似的高层编码，且训练全程无需概念标签或监督信号。核心创新在于构建可自动化的特征图谱：对每个潜在特征计算激活频率、位置亲和性（激活在窗口中的位置分布）、局部性（通过扰动上下文并检验激活存活概率判定hop-r局部性）、几何性（对激活patch标准化后层次聚类，区分单几何、双几何与多几何特征），并用LLM对聚类medoid进行少样本描述生成特征标题与分组说明。此外，图谱还可作为干预接口：选取SAE特征作为方向，经解码器得到隐藏状态偏移量，以强度α注入指定位置的隐藏状态，实现冻结模型上的定向激活操控，为下游预测应用提供可解释的干预基础。该方法在9个TSFM、3类架构家族上验证了通用性。

### Q4: 论文做了哪些实验？

论文围绕五个研究问题展开实验。首先在9个TSFM上验证Zeitgeist的通用性，涵盖编码器Transformer（Chronos-2、Chronos-2-Synth、Chronos-Bolt）、解码器Transformer（TimesFM-3.0、Toto-2.0、T0）、循环/混合模型（TiRex、TiRex-2）及MLP-Mixer（TTM-R3），所有模型保持冻结。训练与探测数据来自KernelSynth（100万条长度1024的单变量序列）和GIFT-Eval预训练语料（每个数据集取前5000条、截断至1024步），共88.9M tokens、1.4M序列。此外构建含14个合成时间概念的受控探测数据集，用于评估线性探针与SAE的特征恢复能力。

对比方法包括监督线性探针、T-SAE、BatchTopK和Matryoshka三种SAE架构。主要结果：在Chronos-2第3/7/11层，监督线性探针几何平均F1达0.999–1.000，T-SAE为0.640–0.797，BatchTopK为0.685–0.795，Matryoshka为0.653–0.747。SAE稀疏化对预测的影响以GIFT-Eval CRPS变化衡量：第3层中位数+20.19%、几何均值+27.24%，第11层降至+8.73%和+14.39%，说明后层受稀疏化影响更小。超参数消融显示扩展因子影响有限，稀疏参数k强烈影响特征可解释性与FVU的权衡；混合语料相比仅KernelSynth使单/双几何特征比例提升（如第11层单几何+4.5%、双几何+7.7%）。跨深度分析发现所有模型hop-0局部性随层数下降，而几何性在Transformer和循环模型中基本稳定、在TTM-R3中下降。最后通过干预实验证明所识别特征可用于定向引导模型预测。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要在于：Zeitgeist 的特征刻画仍以无监督统计描述为主，缺乏与下游任务性能的因果验证；SAE 的稀疏度、字典规模等超参数对特征可解释性的敏感性尚未系统分析；实验覆盖 9 个 TSFM 但以预测类任务为主，对异常检测、分类等任务的表征差异探讨不足。未来可探索的方向包括：一是建立特征—行为因果链，通过激活修补或特征消融量化单个特征对预测误差的贡献，实现可验证的机制解释；二是将 Zeitgeist 图谱用于模型编辑与对齐，例如定位并抑制虚假相关特征以提升分布外鲁棒性；三是跨架构比较可进一步扩展到时序—语言多模态基础模型，检验稀疏特征是否具有跨模态迁移性；四是引入人类可读的时序概念标注基准，评估自动 caption 的语义保真度。此外，SAE 特征是否稳定跨随机种子、能否支持组合式干预，也是值得深入的方向。

### Q6: 总结一下论文的主要内容

本文研究时间序列基础模型（TSFM）的内部表示可解释性。针对TSFM内部机制理解不足、线性探测依赖预设概念的问题，作者首次将稀疏自编码器（SAE）大规模应用于TSFM，从隐藏层激活中无监督地提取稀疏、可解释的特征。方法上，提出Zeitgeist自动化解释框架，从激活几何形态、文本描述、频率、局部性和位置亲和性五个维度刻画SAE潜在特征，构建可跨模型比较的特征图谱。实验覆盖9个TSFM、3类架构，验证了SAE能恢复已知时间概念，并揭示层深使特征从局部转向依赖上下文等规律。结论表明，Zeitgeist不仅能系统刻画TSFM内部表示，其潜在特征还可作为干预方向，用于定向调控模型预测，为下游应用奠定基础。
