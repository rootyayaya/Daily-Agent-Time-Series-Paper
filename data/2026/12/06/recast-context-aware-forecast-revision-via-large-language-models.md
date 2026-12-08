---
title: "RECAST: Context-Aware Forecast Revision via Large Language Models"
authors:
  - "Xiyuan Zhang"
  - "Boran Han"
  - "Zhen Han"
  - "Abdul Fatir Ansari"
  - "Andreas Auer"
  - "Rui Wang"
  - "Mononito Goswami"
  - "Alexander Zhang"
  - "Hao Wang"
  - "Michael Bohlke-Schneider"
  - "Bernie Wang"
date: "2026-12-06"
arxiv_id: "2612.09949"
arxiv_url: "https://arxiv.org/abs/2612.09949"
pdf_url: "https://arxiv.org/pdf/2612.09949v1"
categories:
  - "cs.CL"
tags:
  - "LLM增强时序预测"
  - "时序基础模型"
  - "多模态时序预测"
  - "上下文感知预测修订"
  - "LLM与TSFM协作"
  - "文本上下文融合"
  - "预测修订"
  - "基准评测"
relevance_score: 7.5
---

# RECAST: Context-Aware Forecast Revision via Large Language Models

## 原始摘要

Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. Our analysis reveals four key findings: (1) TSFM anchoring makes LLM forecasting robust; (2) Context informativeness, not TSFM backbone choice, determines the value of LLM augmentation; (3) Among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance; and (4) Reinforcement learning improves small open-source models but does not close the frontier gap. These findings motivate RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context. Without task-specific training, RECAST achieves state-of-the-art performance on Context is Key, WhatIfTSF, and MMTS benchmarks, demonstrating that the right collaboration interface between TSFMs and LLMs enables effective multimodal forecasting without specialized architectures or training.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

多模态时间序列预测需要同时利用数值历史与文本上下文进行推理，但现有方法各有短板。时间序列基础模型（TSFM）数值精度高，却只能处理数值输入，无法利用文本信息；大语言模型（LLM）擅长理解上下文，但数值预测精度差；而融合文本与时序表示的多模态方法往往需要针对特定数据集微调，缺乏零样本泛化能力。因此，如何让互补的 TSFM 与 LLM 有效协作，成为一个关键但尚未被系统研究的问题。本文首先系统比较了直接 LLM 预测、TSFM 预测与三种增强范式（TSFM 选择、代码生成、直接修订），发现：LLM 预测只有在以 TSFM 预测为锚点时才会稳健；LLM 增强的价值取决于上下文的信息量而非骨干 TSFM 的选择；直接修订范式表现最稳健；强化学习能提升小型开源模型但无法弥合与前沿模型的差距。基于这些发现，本文提出 RECAST 框架，核心问题是：如何设计一种无需任务特定训练和架构修改的简单协作接口，让 LLM 在给定文本上下文时直接修订 TSFM 的基础预测，从而在零样本条件下实现有效的多模态时间序列预测。

### Q2: 有哪些相关研究？

相关研究可分为三类。方法类：一是时间序列基础模型（TSFM），如 Chronos、TimesFM 等，具备强零样本数值预测能力，但仅接受数值输入、忽略文本；二是多模态时序预测方法，将文本与时间表示融合，但通常需针对数据集微调，缺乏零样本泛化能力；三是直接用 LLM 做预测，语言理解强但数值精度差。应用与范式类：本文系统比较了 TSFM Selection、Code Generation 与 Direct Revision 三种 LLM 增强 TSFM 的范式，发现 Direct Revision 最稳健，并据此提出 RECAST——由 LLM 在给定文本上下文下直接修正 TSFM 预测，无需任务特定训练或架构改动。评测类：现有工作多在 Context is Key、WhatIfTSF、MMTS 等基准上评估，但缺乏对 LLM 与 TSFM 协作接口的系统性分析。本文的区别在于：不设计新的融合架构，而是通过系统实验厘清“LLM 应如何增强 TSFM”，并证明正确的协作接口即可在三个基准上零样本达到 SOTA，优于单独 TSFM、单独 LLM 及其他增强范式。

### Q3: 论文如何解决这个问题？

RECAST 的核心思路是“锚定—修订”：让数值预测能力强的 TSFM 先给出基准预测，再由 LLM 依据文本上下文对其进行修正，从而避免让 LLM 从零开始做数值预测。

整体框架分为两步。第一步，预训练的 TSFM（默认 Chronos-2）仅基于数值历史 x_{1:T} 生成基准预测 x̂_base = F(x_{1:T})，保证预测在数值上可靠。第二步，LLM 以基准预测、历史序列、统计摘要 s 和文本上下文 c 为输入，输出修订后的预测 x̂ = LLM(x̂_base, x_{1:T}, s, c)。该方法与具体 TSFM 和 LLM 均无关，无需任务特定训练或架构修改，全部在推理阶段完成，可零样本迁移到新领域。

关键技术体现在结构化提示的五个组件：一是预计算的紧凑统计画像 s（趋势、季节性、噪声水平、平稳性），让 LLM 无需解析长原始序列即可理解时序动态；二是近期观测与时间戳，包括采样频率和历史/预测窗口的起止时间，使带日期的事件能与预测时间轴对齐；三是完整的基准预测，并明确告知 LLM 这是忽略上下文语义的强基线；四是完整文本上下文；五是最小化的修订指令，要求 LLM 先在 <think> 标签内推理、再在 <forecast> 标签内给出结果，并强调“修订而非重预测”，仅用一个示例说明格式，把文本到数值的映射完全交给 LLM。

创新点在于：基于系统性实证发现——上下文信息量而非骨干模型选择决定增强收益、Direct Revision 对 LLM 能力最鲁棒——提出一种极简的协作接口，无需专门架构或训练即在 CiK、WhatIfTSF、MMTS 三个基准上取得最优性能。

### Q4: 论文做了哪些实验？

论文在三个多模态时间序列基准上评估 RECAST：Context is Key（CiK）、WhatIfTSF 和 MMTS，指标为 MSE、MAE 及 ELO/胜率排名。对比方法包括五类单模态时间序列基础模型（Chronos-2、Moirai-2、TimesFM-2.5、TabPFN-TS、Toto）、三种统计预测器（AutoARIMA、ETS、SeasonalNaive）和两种多模态基础模型（Aurora、Migas-1.5），并设置 Direct LLM、TSFM Selection、Code Generation、Direct Revision 等五种范式统一比较。主要结果：在 CiK 上，RECAST 相对基座 Chronos-2 将 MSE 从 49,833 降至 4,699（降低 91%），MAE 从 43.89 降至 16.85（降低 62%）；在 WhatIfTSF 上，MSE 从 10.66 降至 6.06（降低 43%），MAE 从 1.62 降至 1.22（降低 24%）；在 MMTS 上，MSE 从 2.259 降至 2.236，MAE 略升至 0.598，但 ELO 排名第一（1022.5），Direct LLM 最低（901.1）。总体上 RECAST 在各基准上取得最高 ELO、最高胜率和最低平均排名，说明上下文信息越丰富收益越大，上下文稀疏时仅带来温和提升。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在三方面：一是依赖闭源LLM，带来成本与隐私问题，开源模型经RL微调后仍有性能差距；二是改进幅度与上下文信息量成正比，噪声或无信息上下文下收益有限，且可能继承基预测器的错误；三是修正只是降低而非消除对基预测器质量的依赖。未来可探索的方向包括：开发更优训练技术缩小开源与闭源差距，如蒸馏、偏好对齐或轻量适配器；将框架扩展到图像、结构化元数据等多模态上下文；研究自动评估上下文信息量的方法，实现选择性修正，避免噪声上下文误导。此外，可引入不确定性估计与置信度门控，让LLM仅在上下文足以纠正基预测时才介入；也可设计多步迭代修正或自反思机制，缓解错误继承问题。

### Q6: 总结一下论文的主要内容

论文针对多模态时间序列预测中数值历史与文本上下文需联合推理的问题，指出现有时间序列基础模型（TSFM）数值精确但忽略文本，而大语言模型（LLM）理解上下文却数值精度不足。作者系统比较了直接LLM预测、TSFM预测与三种增强范式（TSFM选择、代码生成、直接修正），得出四点发现：TSFM锚定使LLM预测更稳健；上下文信息量而非TSFM骨干选择决定增强价值；较新LLM版本ELO更高，直接修正最稳健；强化学习可提升小型开源模型但未弥合前沿差距。基于此提出RECAST框架，由LLM在给定文本上下文下直接修正TSFM预测，无需任务特定训练。在Context is Key、WhatIfTSF和MMTS基准上取得最优性能，表明恰当的LLM与TSFM协作接口即可实现有效多模态预测，无需复杂架构或专门训练。
