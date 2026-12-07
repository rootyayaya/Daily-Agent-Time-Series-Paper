---
title: "RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models"
authors:
  - "Xihao Piao"
  - "Zheng Chen"
  - "Yasuko Matsubara"
  - "Yasushi Sakurai"
date: "2026-12-04"
arxiv_id: "2612.07602"
arxiv_url: "https://arxiv.org/abs/2612.07602"
pdf_url: "https://arxiv.org/pdf/2612.07602v1"
categories:
  - "cs.AI"
tags:
  - "LLM judgment"
  - "time series foundation model"
  - "rule translation"
  - "forecasting"
  - "backtest gating"
  - "language model"
  - "frozen model interface"
  - "covariate effect"
  - "quantile loss"
  - "fev-bench"
relevance_score: 7.5
---

# RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models

## 原始摘要

Reading a forecasting task, a language model can judge which real-world rules govern it: a closed store sells nothing, a running total never decreases, an electricity price moves with the published load forecast. Such judgments are often right and sometimes wrong, and a time series foundation model (TSFM) cannot be told them: it reads only numbers through a fixed interface. How can we check such judgments and translate them into the language of a frozen TSFM? We propose RuleCast, which translates these judgments (laws) into the interface of a frozen TSFM: it (1) drops every law that the history refutes, (2) translates the rest by one of three generic operators, projecting the output, re-representing the input, or adding the effect of a driving covariate, chosen per model interface, and (3) keeps a translation only if it improves a backtest that ends before the forecast period. It needs no training and at most one language-model call per task and model. RuleCast is Consistent: wherever it translates, its forecasts obey the laws that the original TSFMs break, and its projections provably never increase the quantile loss when the law holds. It is Source-agnostic: it improves all three TSFMs with laws from either of two open language models and from history statistics alone, and on 30 held-out tasks from other benchmarks it makes no task worse. It is Interface-aware: its driver operator halves the error of two univariate TSFMs on German electricity prices. It is Reliable: laws that raise the error by 19-42% when applied as stated become a gain once checked and gated. On the 100 tasks of fev-bench, with any of the three sources of laws, RuleCast lowers the average error of Chronos-2, TimesFM-2.5 and TiRex by 0.8-0.9%, 2.5-3.2% and 1.0-2.3%, by up to 52% on single tasks, and lifts the univariate TimesFM-2.5 above the covariate-reading Chronos-2 on the fev-bench leaderboard.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决的核心问题是：如何将语言模型对现实世界规则（如“关门的商店不卖货”“累计总量不会减少”“电价随公布的负荷预测变化”）的判断，可靠地翻译并注入到一个冻结的时间序列基础模型（TSFM）中，使其预测遵守这些规则。

研究背景是：TSFM 只通过固定接口读取数字（上下文窗口，部分模型支持协变量），没有接收规则的位置，因此常做出违反常识的预测——例如在门店关闭日仍预测约6000的销量、在风电充裕时预测出正电价、让累计病例数下降。语言模型可以仅凭任务列名判断哪些规则适用，但这些判断有时正确有时错误，且无法直接传给 TSFM。

现有方法的不足在于：直接把语言模型给出的规则套用到模型上，反而会使误差上升19%–42%；同一规则通过不同接口通道传递效果差异巨大（同一重写对 TimesFM-2.5 降低89%节假日误差，却使 Chronos-2 误差扩大8.5倍），说明“选对通道”比“选对规则”更关键，而简单设计缺乏校验、通道选择与门控机制。

因此本文要解决的是：在无训练、无任务特定规则的前提下，自动检验规则是否被历史数据反驳、按模型接口选择投影输出、重表示输入或加入驱动协变量三种通用算子进行翻译，并用截止于预测期之前的回测门控，只保留能降低误差的翻译，从而让冻结 TSFM 的预测既遵守真实规则又不被错误规则伤害。

### Q2: 有哪些相关研究？

相关研究可按类别梳理。方法类包括：时间序列基础模型（Chronos、Chronos-2、ChronosX、TimesFM、Moirai、TiRex及TimeXer等），本文将其接口视为给定，研究外部知识如何安全进入；以语言模型直接预测的工作（LLMTime、Time-LLM、GPT4TS），本文与之相反，语言模型不产出数字、不被训练，只陈述类型化事实；文本条件预测（Time-MMD、Context is Key、ChatTime、TaTS），其中TESS最接近，用冻结语言模型读取新闻并映射为时间原语嵌入PatchTST，但本文读取任务描述而非事件文本，陈述可被历史反驳的法则，用确定性算子作用于冻结模型且给出分位数损失不增的保证。围绕冻结TSFM的语言模型工作包括TimeCopilot、TSci、TimeRSI、PostTime、ELF及三篇双冻结预印本，它们或搜索程序、或学习残差修正、或只用单一通道，本文则追问知识应以何种通道、何种形式安全到达。应用与评测类涉及fev-bench基准与预测对账、判断性调整、基于规则的预测；理论类借鉴凸集投影不增距离的结论，将其转化为“法则为真时翻译安全”的设计规则，并以历史检验和回测门控处理不真的法则。

### Q3: 论文如何解决这个问题？

RuleCast 的核心思路是：不改动冻结的 TSFM，而是把语言模型（或历史统计）给出的“现实规则判断”翻译成该模型接口能接受的输入/输出变换。整体框架分四步。

第一步“陈述规则”。规则有四种类型：边界（如销量非负）、规则（协变量固定取值，如关门则销量为零）、单调（累计量不下降）、驱动（已知未来协变量驱动目标）。来源可插拔：一是用 Qwen3-32B 对每个任务和模型做一次贪心调用，只给元数据、历史分位数摘要和近期误差，不暴露原始数值与日期；二是完全不调用语言模型，直接从历史统计中读出同类规则。

第二步“历史检验”。边界、规则、单调判断按目标列在首个预测日前的全部历史上检验，违反超过 0.5% 即丢弃；整数判断要求历史全为整数。只有“定义性”判断才做投影，“典型性”判断交给门控；驱动是因果性的，保留后交给门控。

第三步“翻译”。每个存活判断映射到三种通用算子之一：project 把分位数投影到边界、规则值或 max(q, last)，单调再取沿预测期的运行最大值、整数再取整；re-represent 改变模型输入，如把单调序列改为增量预测后逐层求和，或对规则步做掩码；drive 用闭式岭回归（λ=1）在上下文上拟合目标对协变量的效应，让 TSFM 预测残差再把已知未来协变量的效应加回每个分位数。投影总在最后执行，并设有越界回退保护。

第四步“门控”。每个候选在官方预测期之前的回测窗口上评分，取回测误差最低者，平局保留原预测，官方窗口从不参与选择。创新点在于：无需训练、每任务至多一次语言模型调用；投影在规则成立时可证明不增加分位数损失；算子按模型接口选择，因而对单变量与读协变量的 TSFM 都适用。

### Q4: 论文做了哪些实验？

论文在fev-bench 0.8.0的100个任务（覆盖能源、零售、健康、出行、经济等领域，使用官方窗口与horizon，指标为0.1–0.9分位数的scaled quantile loss）上评测了Chronos-2、TimesFM-2.5和TiRex三个TSFM，通过官方fev-bench wrapper调用。对比基线为各模型原始预测，误差变化用任务误差比的几何平均衡量，并统计改善/恶化超过2%的任务数。规则来源包括Qwen3-32B、gpt-oss-120b两个语言模型以及纯历史统计。主要结果：三种规则来源下，RuleCast分别将Chronos-2、TimesFM-2.5、TiRex的平均误差降低0.8–0.9%、2.5–3.2%、1.0–2.3%，单任务最高降52%；每个模型改善8–12个任务、恶化1–6个。德语电价上driver算子使两个单变量模型误差减半（−51%、−52%），Rossmann最高−45%至−53%，英国COVID-19累计量−33%。投影在法则成立时从不增加分位损失（178,330条预测无一变差）。错误法则直接应用会抬升误差19–42%，经历史检验与门控后转为0.3–0.8%的增益。此外在30个其他基准的留出任务上无任何任务变差，最大增益2.7%。

### Q5: 有什么可以进一步探索的点？

论文的局限主要集中在三点：其一，规则来源依赖语言模型判断，而判断可能比事件本身更窄（如把圣诞周仅判为两天假期），且历史无法揭示任务语义时语言模型应发挥的作用缺乏专门基准检验；其二，重表示算子（如对累积量取增量）在转折点处可能失效，且回测窗口无法预见未来突变，说明门控机制存在时序盲区；其三，驱动算子仅在近似线性关系下有效，规则与累积量仅覆盖每模型两三个任务，属案例研究，且驱动与掩码算子未在无协变量的留出基准上验证。未来可探索：构建语义不可由历史推断的专用基准；引入对分布漂移或转折点的在线检测以增强门控；将规则翻译扩展到多变量与非线性驱动关系；以及让语言模型不仅提供规则，还输出置信度或规则适用范围，从而与回测门控形成更细粒度的融合。

### Q6: 总结一下论文的主要内容

论文针对一个核心问题：语言模型能判断哪些现实规则支配预测任务（如关店无销量、累计量不下降），但这些判断可能出错，且冻结的时间序列基础模型（TSFM）只能读数字，无法接收规则。为此提出RuleCast，无需训练、每任务至多一次语言模型调用，将规则翻译进冻结TSFM的接口：先用历史数据剔除被否证的规则，再按模型接口选择投影输出、重表示输入或加入驱动协变量效应三种通用算子进行翻译，最后仅在预测期之前的回测中确有改进时才保留该翻译。主要结论是RuleCast具备一致性（翻译后预测遵守原模型违反的规则，且规则成立时投影不增加分位数损失）、来源无关性（两个开源语言模型及历史统计得到的规则均能提升三种TSFM，在30个留出任务上不使任何任务变差）、接口感知性（驱动算子使两个单变量模型在德国电价上误差减半）和可靠性（原本使误差上升19-42%的规则经检验与门控后转为增益）；在fev-bench 100个任务上平均误差降低0.8-3.2%，单任务最高降52%，并使TimesFM-2.5在排行榜上超过Chronos-2。
