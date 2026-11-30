---
title: "Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes"
authors:
  - "Tianle Hu"
  - "Hong Chen"
  - "Yenjou Wang"
date: "2026-11-26"
arxiv_id: "2611.35363"
arxiv_url: "https://arxiv.org/abs/2611.35363"
pdf_url: "https://arxiv.org/pdf/2611.35363v1"
categories:
  - "cs.AI"
tags:
  - "Agentic Time Series"
  - "Knowledge Graph"
  - "Local LLM"
  - "Temporal Behavior Interpretation"
  - "Smart Home"
  - "LoRA Fine-tuning"
  - "Rolling Window"
  - "Privacy-preserving"
  - "Natural Language Report Generation"
relevance_score: 7.5
---

# Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes

## 原始摘要

With the rise in aging populations and single-person households, privacy-preserving smart-home behavior monitoring is increasingly essential for daily living analysis and home-care applications. Smart-home sensors continuously record daily activities; however, these data are typically stored as low-level event logs, which are not directly interpretable as meaningful behavioral patterns. This paper presents a knowledge graph (KG)-guided local large language model (LLM) agent for temporal behavior interpretation in smart homes. The proposed system utilizes Home Assistant sensor histories and Qwen2.5-0.5B-Instruct, a lightweight local LLM, to interpret and explain daily behavior patterns. Sensor records are transformed into behavior-level summaries and organized into rolling-window features to capture multi-day changes. The proposed framework further adapts Qwen2.5 using Low-Rank Adaptation (LoRA) with KG-guided input. Experimental results using an external dataset and local Home Assistant data demonstrate that KG-guided fine-tuning improves the stability and consistency of temporal-state interpretation compared to the base model. Additionally, five-day and seven-day windows yield more stable KG-guided interpretations than shorter windows.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文聚焦于智能家居场景中，如何将低层传感器事件日志转化为可理解、可解释的日常行为模式描述，并特别关注多天时间尺度上的行为变化解读。具体挑战有三：第一，智能家居数据通常以低层事件历史或设备状态存储，难以直接解读为有意义的居住模式变化；第二，孤立的传感器事件或单日摘要不足以理解时间行为变化，例如单日活动减少可能只是临时日程调整，而连续多日类似模式则可能指示更稳定的行为转变；第三，尽管本地轻量级大语言模型（LLM）在隐私保护方面有优势，但其有限容量和对数值输入的依赖可能导致解释不稳定或缺乏依据。因此，论文旨在提出一种隐私感知、本地部署、上下文 grounded 的框架，利用知识图谱（KG）引导轻量级本地 LLM 来解读多日智能家居行为变化，生成自然语言解释。

### Q2: 有哪些相关研究？

相关工作主要分为两支。第一支是智能家居感知与时间行为监测：多传感器住宅数据集研究（如 Tonkin 等）展示了室内感知系统能捕捉活动、位置、姿态等行为；CASAS 项目提供了长期环境传感器事件流，广泛用于活动识别和行为分析；近期研究还考虑了布局差异、时间上下文、行为噪声和零样本识别（如 Thukral 等、Xiao 等、Fritsch 等）。但这些工作主要聚焦活动识别、异常检测或数据集构建，缺乏对时间行为变化的显式解读。第二支是 LLM 与 KG 引导的智能家居解释：LLM 已被探索用于从传感器证据生成自然语言解释和活动解读（如 Fiori 等、Civitarese 等）；KG 则提供结构化表示实体、关系和上下文信息的方式（Hogan 等），本体和 KG 方法也被用于支持智能家居推理和语言模型的上下文 grounding（如 Jeong 和 Woo、Cheng 等、Arrotta 等的 ContextGPT）。然而，现有 LLM 和 KG 研究多关注活动识别、解释生成、设备推理或上下文感知活动建模，对连续多日时间行为变化的表示和解读仍探索不足，尤其是当输入为数值日摘要且面向轻量级本地模型时。本文正是在这一空白上提出结合滚动窗口时间表示与 KG 引导的本地 LLM 框架。

### Q3: 论文如何解决这个问题？

论文提出一个五阶段 KG 引导的本地 LLM 框架。首先，Home Assistant 收集传感器历史并将监测区域映射为语义区域（如休息区、入口、储物区、工作区、窗边），然后将历史转换为包含区域级和活动相关特征的每日行为摘要。其次，连续每日摘要被分组为滚动窗口以捕捉多日变化：窗口大小 w 决定包含天数，步长 s 决定移动距离，窗口总数由公式计算；对每个窗口聚合均值区域时长、转移频率、主导区域倾向和活动段变化等特征，并与近期行为基线比较，生成结构化时间状态（如接近基线、上升趋势、下降趋势、碎片化行为、短期波动）。第三，这些时间状态被组织为轻量级 KG 上下文 G_t=(V_t,E_t)，节点表示时间状态和特征，边表示关系，作为紧凑的时间行为证据表示而非大规模本体。第四，使用 Qwen2.5-0.5B-Instruct 作为基础模型，通过 LoRA 在 P95 过滤后的滚动窗口样本和 KG 引导解释结果构成的有监督微调数据集上适配，得到 P95-LoRA Qwen；训练实例输入包含每日行为摘要、滚动窗口时间特征和 KG 时间上下文，目标输出为自然语言解释。最后，本地 LLM 利用窗口 W_t 和 KG 上下文 G_t 预测时间状态并生成解释，即 (y_t, r_t)=LLM(W_t,G_t)，预测的时间状态作为解释是否与结构化证据对齐的中间指标。整个流程完全本地运行以保护隐私。

### Q4: 论文做了哪些实验？

实验使用两个数据源：本地 Home Assistant 原型（部署在 Raspberry Pi 400 上，集成 Aqara FP2 存在传感器，映射为语义区域，收集 2026 年 4 月 6 日至 5 月 23 日共 48 天数据，前 22 天用于本地模型适配，后 26 天作为独立测试期）和外部 CASAS Aruba 数据集（约 220 天单人居住连续观测）。实验包括四部分：第一，百分位阈值选择，比较 P90、P95、P99 和 P95+P99 四种过滤设置对干净天数、滚动窗口数、时间状态熵、SFT 行数和模型性能的影响，发现 P95 在保留行为多样性和稳定性能间较平衡，P95+P99 产生最多 KG 改进案例；第二，窗口大小分析，比较 1、2、3、5、7 天窗口，发现 KG 引导提示在所有窗口下均提升解析成功率和证据一致性，5 天窗口 KG 解析达 100%、证据一致性从 27.27% 升至 81.82%（6 例改进、0 例恶化），7 天窗口 KG 解析 100%、一致性 77.78%；第三，LoRA 微调，使用 P95 过滤后的 185 个干净日记录和 912 个滚动窗口样本构建 SFT 数据集，微调 Qwen2.5-0.5B-Instruct 得到 P95-LoRA Qwen，并与基础模型比较；第四，定性分析和假期案例研究，在 5 天和 7 天窗口下，基础 Qwen 倾向于预测运动碎片化上升，而 P95-LoRA Qwen 能结合 KG 证据（如入口活动减少、休息时间稳定）预测短期波动或新行为模式转变，更接近人工引导参考。

### Q5: 有什么可以进一步探索的点？

论文指出若干局限和未来方向。第一，本地部署仅覆盖 48 天，其中 22 天用于适配、26 天测试，长期评估仍需要以检验更广泛行为和季节变化下的鲁棒性。第二，CASAS Aruba 数据集的传感器配置和居住环境与本地 Home Assistant 原型不同，需要更多智能家居数据集验证方法泛化性。第三，当前时间状态参考主要基于人工提供的上下文信息并用传感器衍生时间证据细化，未来应引入更系统的人工标注来验证生成解释。第四，未来工作将细化时间状态决策规则、增加模糊过渡案例的训练样本以更好区分相似行为模式，并在不同房间布局、传感器配置和居民行为的智能家居数据集上测试，以及评估轻量级语言模型和不同 LoRA 配置以确定 KG 引导解释方法是否能泛化到 Qwen 之外。此外，可探索将 KG 证据路由、多智能体协作和反馈优化机制引入该框架，以提升解释的可追溯性和自适应能力。

### Q6: 总结一下论文的主要内容

本文提出一种知识图谱引导的本地 LLM 智能体框架，用于智能家居中的时间行为解读。方法将 Home Assistant 低层传感器历史转换为每日行为摘要，构建滚动窗口时间表示以捕捉多日变化，并通过基线比较和窗口内趋势生成结构化时间状态，组织为轻量级 KG 上下文。使用 Qwen2.5-0.5B-Instruct 作为基础模型，通过 LoRA 在 P95 过滤后的滚动窗口样本和 KG 引导解释数据上微调，得到 P95-LoRA Qwen。实验在本地 Home Assistant 原型和 CASAS Aruba 外部数据集上进行，结果表明 KG 引导微调相比基础模型提升了时间状态解读的稳定性和一致性，5 天和 7 天窗口比更短窗口产生更稳定的 KG 引导解释；定性案例显示微调模型能结合更广泛的 KG 证据避免将局部短期变化误判为持续行为转变，并在假期相关案例中区分不同生活方式变化类型。论文贡献在于提出隐私感知的本地 LLM 框架、结合滚动窗口时间表示与 KG 证据支持多日行为变化解读，并通过双数据源验证了方法的有效性。
