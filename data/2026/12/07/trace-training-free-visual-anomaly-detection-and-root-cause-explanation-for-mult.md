---
title: "TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series"
authors:
  - "Shashank Mishra"
  - "Anasuya Chattopadhyay"
  - "Hans Schotten"
  - "Didier Stricker"
  - "Jason Rambach"
date: "2026-12-07"
arxiv_id: "2612.10987"
arxiv_url: "https://arxiv.org/abs/2612.10987"
pdf_url: "https://arxiv.org/pdf/2612.10987v1"
categories:
  - "cs.CV"
  - "cs.AI"
  - "cs.LG"
tags:
  - "多变量时间序列异常检测"
  - "根因解释"
  - "视觉基础模型"
  - "视觉语言模型"
  - "免训练"
  - "依赖感知轨迹渲染"
  - "工业故障诊断"
  - "可解释时序诊断"
relevance_score: 7.5
---

# TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series

## 原始摘要

Multivariate time-series anomaly detection requires identifying not just unusual temporal patterns but deviations in the relationships among variables. Existing visual foundation-model approaches process variables independently or rely on fixed channel-wise renderings that obscure this joint structure; moreover, they focus predominantly on detection and offer limited support for explaining which variables are responsible for an alarm. We present TRACE, a training-free framework for multivariate time-series anomaly detection and root-cause explanation. TRACE introduces a dependency-aware trajectory rendering, a window-level adaptation of parallel coordinates: each timestep becomes one trace across variables ordered by their dependencies, so a window's joint states and cross-variable structure become a single image. A frozen vision encoder compares these renderings with normal reference patterns, enabling anomaly detection from normal reference data at inference, without task-specific training or encoder adaptation. Because the joint rendering that exposes cross-variable anomalies reduces per-variable spatial separability, TRACE decouples detection from explanation: it contrasts an anomalous window with its nearest normal reference and supplies visual and variable-wise deviation evidence to a frozen vision-language model for ranking likely responsible variables. On TSB-AD-M, TRACE achieves 0.436 VUS-PR, the best reported performance among multimodal methods, and delivers root-cause identification on SWaT and MSDS competitive with methods trained on those systems. These results indicate that, given the right rendering, frozen vision and vision-language models already suffice for accurate anomaly detection and actionable root-cause explanation.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

多变量时间序列异常检测不仅需要识别异常的时间模式，还需要捕捉变量之间关系的偏离。现有基于视觉基础模型的方法存在两方面不足：一是将各变量独立处理，或依赖固定的逐通道渲染方式，导致变量间的联合结构被掩盖；二是主要聚焦于检测任务，对“哪些变量应对告警负责”的解释支持有限。本文提出免训练的 TRACE 框架，核心要解决的问题是：如何在不进行任务特定训练、也不微调编码器的前提下，让冻结的视觉模型同时完成准确的多变量异常检测与可操作的根因解释。为此，作者引入依赖感知的轨迹渲染，将并行坐标做窗口级适配，把每个时间步渲染为按变量依赖排序的一条轨迹，使一个窗口的联合状态与跨变量结构凝聚为单张图像；再用冻结视觉编码器与正常参考模式比对实现检测。由于联合渲染会削弱逐变量的空间可分性，TRACE 将检测与解释解耦，通过对比异常窗口与其最近正常参考，向冻结的视觉语言模型提供视觉与逐变量偏差证据，从而对可能负责的变量排序。

### Q2: 有哪些相关研究？

相关研究主要可分为三类。方法类上，基于视觉基础模型的多变量时间序列异常检测方法（如利用冻结视觉编码器将时序转为图像进行检测）与本文最相关，但这类方法通常独立处理各变量或采用固定的逐通道渲染，难以保留变量间的联合结构，且多聚焦检测而缺乏根因解释；TRACE 的区别在于提出依赖感知的轨迹渲染（平行坐标的窗口级适配），将每个时间步渲染为跨变量的一条轨迹，使窗口的联合状态与跨变量结构成为单张图像，并解耦检测与解释，借助冻结视觉语言模型给出变量级偏差证据与根因排序。传统多变量时序异常检测与根因分析方法（如基于重建、预测误差或图结构学习的方法）通常需要任务特定训练，TRACE 则完全免训练，仅依赖正常参考数据。评测类上，TSB-AD-M、SWaT、MSDS 等基准被广泛用于检测与根因评测，TRACE 在 TSB-AD-M 上取得多模态方法中最优的 0.436 VUS-PR，并在 SWaT、MSDS 上的根因识别可与针对这些系统专门训练的方法相竞争。总体而言，本文与现有工作的核心区别在于渲染方式与免训练的解耦式检测—解释框架。

### Q3: 论文如何解决这个问题？

TRACE 的核心思路是"免训练"：不微调任何模型，而是通过巧妙的渲染方式把多变量时间序列的联合结构转成图像，让冻结的视觉基础模型直接完成检测与解释。

整体框架分为检测与解释两条解耦的路径。检测侧的关键创新是**依赖感知轨迹渲染（dependency-aware trajectory rendering）**，它是平行坐标图在窗口级别的适配：先按变量间的依赖关系对变量排序，再把每个时间步画成一条横跨各变量的轨迹，于是整个窗口的联合状态和跨变量结构被压缩成一张单一图像。这张图送入冻结的视觉编码器，与正常参考模式的渲染图进行比对，即可在推理阶段仅凭正常参考数据判定异常，无需任务特定训练或编码器适配。

解释侧则针对一个关键矛盾：暴露跨变量异常的联合渲染会削弱单变量的空间可分性，因此 TRACE 将检测与解释解耦。它把异常窗口与其最近的正常参考窗口做对比，生成视觉证据和逐变量偏差证据，一并交给冻结的视觉-语言模型，由后者对可能负责的变量进行排序，输出根因解释。

创新点可归纳为三点：一是用依赖排序的轨迹渲染替代固定通道渲染，保留变量间联合结构；二是完全免训练，检测仅依赖正常参考数据；三是检测—解释解耦设计，借助 VLM 的推理能力实现变量级根因定位。实验上，TRACE 在 TSB-AD-M 上取得 0.436 VUS-PR，为多模态方法中最佳；在 SWaT 和 MSDS 上的根因识别效果可与针对这些系统专门训练的方法相竞争，说明"正确的渲染 + 冻结的视觉/视觉-语言模型"已足以支撑准确检测与可操作的根因解释。

### Q4: 论文做了哪些实验？

论文围绕检测与根因解释开展了多组实验。检测方面，在TSB-AD-M基准上以VUS-PR为指标，TRACE（CLIP ViT-L/14、mean pooling）取得0.436，优于OpenCLIP ViT-B/16（0.424）和DINOv2（0.380），三者均超过最强基线0.354；分域消融显示相关性排序在Sensor、Medical、Facility等最大域收益明显。组件消融涵盖pooling（mean 0.532优于max 0.469）、kNN邻居数（k=1最优）、窗口/步长与线条样式等，并对比了数值记忆对照（0.366 vs 0.436）。参考数据实验表明仅5个正常窗口即达0.387、10个达0.405，超过MLLM4TS（0.349）、MMPAD（0.354）和xLSTMAD（0.392）；10%记忆污染下性能基本不变；k-center选样在相同预算下显著优于随机采样。合成关系异常诊断中TRACE总体AUROC为0.677，对比逐通道基线0.615，相关性断裂上优势最大（0.872 vs 0.598）。根因解释在SWaT、MSDS及新增SMD上评估：SWaT上R@3为0.510、R@5为0.584，仅次于CondAttr-VAE（0.537/0.601）；MSDS上R@3达0.961；SMD上R@3为0.512，略优于训练的ShaTS（0.509）与CondAttr（0.505）。此外还做了证据组成、VLM骨干（Qwen2.5-VL-32B/7B、InternVL3、Pixtral）、匿名化与短名单规模等消融。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有以下几点。其一，根因评估采用条件协议，只衡量在事件正确前提下的定位能力，未评估端到端影响（误报、漏报、窗口选择），未来可设计端到端评测并研究Stage-1与Stage-2的联合优化。其二，SWaT仅32个攻击、MSDS仅13个事件，RCA置信区间宽到与训练型方法重叠，统计上尚不能确立优势，需在更多标注事件（如SMD已初步验证）上扩大验证。其三，Stage-2受冻结VLM推理能力上限约束，且渲染图无刻度标签，视觉贡献偏全局而非定位性，可探索带轴标注的渲染或轻量适配以增强位置对应。其四，离散/二值执行器窗口均值偏移弱，是主要漏检来源，可引入事件型或状态转移特征。其五，未评估闭源模型与在线流式部署，且依赖变量依赖顺序，可研究依赖图自动学习与顺序鲁棒性。

### Q6: 总结一下论文的主要内容

论文针对多变量时间序列异常检测中难以刻画变量间关系偏离、且现有视觉基础模型方法多独立处理变量或依赖固定通道渲染、缺乏根因解释的问题，提出免训练框架TRACE。其核心是依赖感知轨迹渲染：将每个时间步按变量依赖顺序绘制为一条平行坐标轨迹，使一个窗口的联合状态与跨变量结构凝聚为单张图像；再用冻结视觉编码器与正常参考模式比对实现检测，无需任务特定训练或编码器适配。由于联合渲染削弱了单变量空间可分性，TRACE将检测与解释解耦：把异常窗口与其最近正常参考对比，向冻结视觉语言模型提供视觉及变量级偏差证据，对疑似根因变量排序。在TSB-AD-M上取得0.436 VUS-PR，为多模态方法最佳；在SWaT和MSDS上的根因识别可与针对该系统训练的方法媲美，表明合适的渲染下冻结视觉与视觉语言模型已足以支撑准确检测与可操作根因解释。
