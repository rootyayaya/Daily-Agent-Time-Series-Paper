---
title: "Axolotl: Generation of Area Forecast Discussions From AI Weather Models"
authors:
  - "Aristeidis Panos"
  - "John Bronskill"
  - "Rupert Menneer"
  - "Cristiana Diaconu"
  - "Aliaksandra Shysheya"
  - "Katherine Collins"
  - "Shoaib Ahmed Siddiqui"
  - "Ryan Sze-Yin Chan"
  - "Wessel Bruinsma"
  - "Will Tebbutt"
  - "Anna Allen"
  - "Jonathan Weyn"
  - "Miri Zilka"
  - "Richard E. Turner"
date: "2026-12-02"
arxiv_id: "2612.03043"
arxiv_url: "https://arxiv.org/abs/2612.03043"
pdf_url: "https://arxiv.org/pdf/2612.03043v1"
categories:
  - "cs.LG"
  - "cs.CE"
tags:
  - "LLM气象报告生成"
  - "潜空间接口"
  - "多变量时序语义化"
  - "AI气象模型"
  - "自然语言报告生成"
  - "参数高效微调"
  - "LLM-as-a-judge"
  - "领域文本生成"
relevance_score: 6.5
---

# Axolotl: Generation of Area Forecast Discussions From AI Weather Models

## 原始摘要

AI weather models produce increasingly high-dimensional forecasts spanning many variables, atmospheric levels, locations, and lead times. For downstream use, these numerical forecasts often need to be interpreted and transformed into concise, application-relevant information such as area forecast discussions (AFDs). Large language models (LLMs) provide a natural mechanism for this transformation, but require an effective means to connect to the rich forecast state produced by the weather model. We introduce Axolotl, a parameter-efficient framework that connects an AI weather model to an LLM through the weather model's internal latent state. Latent forecast embeddings for the region of interest are projected into the LLM's input embedding space and processed alongside the text prompt. Both model backbones remain frozen, with only lightweight projection and adaptation parameters learned. We compare this latent interface with alternatives based on text summaries of selected variables and the native gridded spatial fields output by weather models. We train and evaluate our system using more than 800,000 paired weather states and forecast targets derived from National Weather Service Area Forecast Discussions. The latent interface achieves the strongest aggregate performance on a multiple-choice meteorological interpretation task, outperforming a frontier model by a margin of 21.8 percentage points. It also performs strongly on open-ended forecast generation where nearly 60% of the generated forecasts receive a score of 6 or 7 on a seven-point scale from an LLM-as-a-judge, while a novel learned weather-state-text evaluator classifies 93.6% of the generations as consistent with the provided weather state.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决如何将AI天气模型输出的高维数值预报有效转化为面向应用的文本预报（如区域预报讨论AFD）这一核心问题。研究背景在于，AI天气模型正快速改变大气预测方式，但其输出通常是涵盖多变量、多层次、多地点和多预报时效的高维网格化数值场；这些数值状态对下游应用而言往往只是中间表示，气象学家、公共机构以及农业、能源、交通、健康等领域用户真正需要的是经过解释、凝练且与决策相关的文本信息。现有方法存在明显不足：若采用手工挑选变量与统计量的文本摘要接口，容易丢弃与具体气象情境相关的信息，并需要大量任务特定工程；若直接使用模型原生的网格化空间场，则信息维度高、接口效率低。大语言模型虽为数值预报到文本的转换提供了自然机制，但关键难点在于如何让LLM有效接入天气模型丰富的预报状态。因此，本文要解决的核心问题是设计一种参数高效、无需预先指定变量的接口，将AI天气模型的内部潜在表示直接连接到LLM，并建立能够同时评估受控气象解释能力与开放式预报生成一致性的评测方法。

### Q2: 有哪些相关研究？

本文的相关研究可按接口方式分为四类。方法类中，早期系统如FoG、SCRIBE、SUMTIME-MOUSAM及WeatherGov语料库采用手工规则或序列化摘要生成预报文本，是本文“统计接口”基线的概念前身；近期工作将预报数据序列化为文本提示前沿LLM（如Hierarchical AI-Meteorologist），或让LLM在沙箱中检索计算（Zephyrus、Zephyrus-R1），后者使用完美ERA5场而非真实预报。视觉类方法将气象场渲染为图像交由VLM处理，包括GPT-4V气象图像解读、WeatherQA、ClimateIQA、CLLMate、英国航运预报VLM微调、SynopticBench及最接近的WeatherSyn（仅用初始时刻热力图，需LLM隐式预报）。潜表示类中，Aquilon是最直接前驱，将单张全球ERA5快照编码后投影给LLaMA并微调编码器，但增益有限。评测类包括AFDBench（序列化单时次JSON写AFD）与WeatherQA等基准。本文区别在于：以冻结AI天气模型1–7天滚动预报的内部潜状态为条件（含时间演变），目标为含数值与近期趋势的自由文本，数据规模超80万且自动构建，并在同等条件下直接比较潜接口、文本统计与网格场三种接口。

### Q3: 论文如何解决这个问题？

论文提出的 Axolotl 框架核心思路是：不把高维数值预报转成文本或网格字段再喂给 LLM，而是直接让 LLM“读取”AI 天气模型的内部隐状态。整体流程为：以 ERA5 初始场驱动 Aurora 天气模型，在 t−12、t、t+12、t+24 小时四个时刻生成 1–7 天滚动预报；对关注区域，将 Aurora 解码前的隐表示按空间对应关系裁剪出 4°×4° 区域，保留全部层次与特征维度，再经一个仅含单层线性层、前后加 RMS 归一化的轻量投影器映射到 LLM 的输入嵌入空间，替换提示词中的占位 token，与包含时间、地点、变量的查询文本一起送入 Gemma-4-E4B-it 生成预报讨论文本。

关键设计有三点：一是双骨干全冻结，仅训练 LLM 中的 LoRA 权重和投影器，可训练参数不足 0.5%，实现参数高效；二是提出三种天气状态接口作对比——变量空间均值文本（Statistics）、二维网格变量（Gridded）和隐嵌入（Latents），以检验“内部表示”是否优于显式选变量；三是单模型多任务、跨区域训练，支持向未见区域的迁移。

创新点在于用天气模型隐空间作为 LLM 与数值预报之间的“原生接口”，避免人工挑选变量造成的信息损失；同时构建了超 80 万条“天气状态—AFD 近端文本”配对数据，并引入学习式天气状态—文本一致性评估器。结果显示隐接口在多选题气象解读任务上领先前沿模型 21.8 个百分点，生成预报近 60% 获 6–7 分，93.6% 被判定与天气状态一致。

### Q4: 论文做了哪些实验？

论文围绕两个任务开展实验。第一个是多项选择（MCQ）气象解读任务：给定某日期、时间和地点的天气状态，模型需从四个选项中选出最匹配的预报陈述；干扰项取自前后7、14或21天且发布时间相近的AFD摘要，以保证气象上合理。第二个是开放式AFD生成任务。数据来自国家气象局AFD，构建了超过80万对天气状态与预报目标。对比三种天气状态输入配置：文本变量统计摘要（Statistics）、原生网格场（Gridded）和AI天气模型潜在表示（Latents），并设Gemma-4-E4B-it零样本基线与Gemini-3.8-Flash前沿模型基线；微调仅训练rank-16 LoRA及投影器，占LLM参数0.47%。结果：Latents在MCQ上综合表现最佳，比前沿模型高21.8个百分点；生成任务中近60%的生成预报在七分制LLM评判下获得6或7分，学习型天气状态-文本判别器判定93.6%的生成与给定天气状态一致。实验还评估了对未来年份和留出区域的泛化，并进行了预测时效与训练集规模消融。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有以下几点。其一，评估依赖LLM-as-a-judge和自训练判别器，二者都可能继承与真实气象语义的偏差，且生成任务缺乏人类专家评分，未来可引入预报员盲评与多评估者一致性分析。其二，系统仅在美国NWS AFD数据上训练，区域与机构单一，跨国家气象机构、跨语言及极端天气（如强对流、台风）场景的泛化性尚未验证。其三，仅以Gemma系列为骨干，且天气模型与LLM均冻结，未来可探索部分解冻、跨模型架构的潜空间对齐，以及多变量、多时效联合建模。其四，潜空间接口虽强，但可解释性弱，可研究投影层的注意力可视化或探针分析，揭示LLM究竟利用了哪些预报特征。其五，当前为离线单次生成，未来可扩展到交互式预报对话、不确定性量化与预报员反馈闭环，并评估生成文本对下游决策的实际价值。

### Q6: 总结一下论文的主要内容

论文针对AI天气模型输出的高维数值预报难以直接用于下游应用的问题，提出将其转化为简洁、应用相关的区域预报讨论（AFD）文本。核心挑战在于如何把天气模型的丰富预报状态有效传递给大语言模型（LLM），以及如何评估开放式预报生成质量。为此，作者提出Axolotl框架：通过天气模型的内部潜在表示建立接口，将目标区域的潜在预报嵌入投影到LLM输入嵌入空间，与文本提示一同处理；天气模型与LLM主干均冻结，仅训练轻量投影与适配参数（少于0.5%）。研究构建了超过80万对天气状态与AFD目标的数据集，覆盖2007—2022年十个预报区域，并设计多选题气象解读任务与开放式预报生成任务，比较文本统计摘要、解码网格场与潜在表示三种接口。主要结论是：潜在接口综合表现最佳，在留出年份多选题上达85.0%准确率，未见区域达80.6%，比前沿模型高21.8个百分点；开放式生成中近60%获得6—7分（七分制），新提出的天气状态—文本一致性判别器将93.6%的生成判为与天气状态一致。该工作为AI天气模型与LLM的耦合及可扩展评估提供了有效范式。
