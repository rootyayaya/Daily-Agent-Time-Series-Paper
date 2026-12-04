---
title: "LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors"
authors:
  - "Ziqi Zhu"
  - "Guanghui Wang"
  - "Zhihao Lin"
  - "Hao Huang"
  - "Bing Zhu"
  - "Ziyuan Li"
  - "Yingli Liu"
  - "Zhendong Bei"
  - "Peiyang He"
date: "2026-12-03"
arxiv_id: "2612.05082"
arxiv_url: "https://arxiv.org/abs/2612.05082"
pdf_url: "https://arxiv.org/pdf/2612.05082v1"
categories:
  - "cs.LG"
  - "cs.AI"
  - "stat.ML"
tags:
  - "LLM-as-compiler"
  - "时间序列异常检测"
  - "程序合成"
  - "可解释诊断"
  - "无监督异常检测"
  - "TSB-AD-U"
  - "持久化检测器"
  - "LLM推理编译"
  - "数值接口"
  - "统计剖面"
  - "免标签融合"
  - "可检查工件"
relevance_score: 8.5
---

# LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors

## 原始摘要

Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained program then executes without further LLM calls, and a fixed label-free rank fusion produces the final score. Evaluated offline and transductively on TSB-AD-U Eval-350, Opus-compiled programs achieve 0.5498 Average VUS-PR, a +0.0500 gain over a no-LLM Canonical Program and the third-highest result on the leaderboard. Performance increases from Haiku to Sonnet to Opus under a shared protocol, while a matched-size exhaustive primitive bank does not reproduce the Opus gain. An audit of 1,194 programs reveals recurring profile-conditioned activity, persistence, and value-support mechanisms. Together, these results establish detector programming as a third design point between fixed numerical detectors and recurring foundation-model inference: adaptation is compiled into a persistent, inspectable artifact, while score execution remains numerical.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决无监督时间序列异常检测中“检测器偏置难以按序列自适应选择”的问题。不同序列的异常形态各异——突变、季节性破坏、新异子序列需要不同证据，而现有系统要么预先固定统计、几何、预测或重建类检测器的偏置，要么依赖时间序列预训练加目标域适配来学习可迁移表示，二者之间仍缺少一个设计空间：在没有异常标签、也不做逐序列模型训练的前提下，为每条序列构造专属的检测逻辑。

近期基于大模型的检测器虽能灵活适配，却把模型留在打分回路中：需要反复构造上下文（数值、窗口或图像）并多次调用语言/视觉语言模型来识别异常区域，导致打分过程与推理调用强耦合，成本高且难以复用。

因此本文的核心问题是：能否把逐序列的自适应一次性“编译”成可持久保存的可执行检测逻辑，使大模型只在编译阶段参与，而在打分阶段完全退出？为此作者提出 LLMDP-U，让大模型充当检测器编译器，依据参考前缀的统计画像和数值接口生成并验证序列专属的 Python 程序，输出多路连续异常分数，再由固定的无标签秩融合得到最终分数，从而在固定数值检测器与反复基础模型推理之间确立“检测器编程”这第三种设计点。

### Q2: 有哪些相关研究？

本文的相关研究可分为四类。方法类：统计与几何方法（Sub-PCA、Matrix Profile、KShapeAD）及神经网络方法（OmniAnomaly、USAD、Anomaly Transformer）构成固定数值检测器基线，TSB-AD 提供统一评测协议与 VUS-PR 指标；预训练时序模型 Chronos、ChronosAD、Time-RCD、TSPulse、CHARM 侧重零样本或微调迁移检测。LLM 检测类：SigLLM、LLMAD、AnomLLM 等让 LLM 直接输出标签或区间，后续工作加入去季节化、索引感知提示、视觉表示与推理目标，但均将语言模型保留在异常推断回路中；LLMDP-U 则将适配前移到打分执行之前，执行阶段不再调用 LLM。程序合成类：代码模型可依据执行反馈修订程序，ARGOS 通过监督反馈生成可部署 Python 规则，LLM 辅助规则学习将标注判断蒸馏为确定性逻辑；SELECT、LSCP 仅在预定义检测器池上做选择性集成。区别在于，LLMDP-U 将程序合成从规则生成转为应用时无标签的检测器构造：对每条序列把参考前缀画像编译为多个连续打分函数，并以固定数值规则融合，形成介于固定数值检测器与反复基础模型推理之间的第三种设计点。

### Q3: 论文如何解决这个问题？

LLMDP-U 的核心思路是把 LLM 从“打分循环”中移出，改作“检测器编译器”。整体分两阶段：编译阶段，系统将基准给出的参考前缀 x_{1:t0} 汇总为固定 schema 的 JSON 统计画像（边缘统计、稳健 STL 趋势与季节描述、FFT 周期、自相关滞后、变点分段、多尺度候选窗口），LLM 只看到画像而非原始样本，并依据检测器接口与代码生成契约写出 detect_anomalies(series, config) -> (sanity_flag, detector_bank)，输出 T×M 的连续分数矩阵，每列代表一种异常假设。契约禁止内部阈值化或投票，把聚合留给下游固定规则。系统提供 shape_lib 六个子序列原语（matrix-profile discord、字典 kNN 距离、模板归一化互相关、子序列 PCA 重构、周期残差、形状变点），统一分块窗口提取、前缀校准与时间戳回投；编译后可调用原语或自行合成连续分数。保留前进行签名、导入白名单、禁用调用、输出形状与数值有效性校验，并在尖峰与常数序列上做运行时测试，用 sanity_flag 拒绝无响应或过度触发程序，失败可带反馈重生成；标志在验证后丢弃。执行阶段，保留程序在完整无标签序列上运行得到检测器库 D，不再调用 LLM。融合采用固定无标签规则：先对每列做 tie-aware 百分位秩归一化消除尺度差异；再用 PostShare 加权，以参考前缀的中位数与 MAD 标准化，取前缀 0.99 分位为阈值，计算前缀后超额响应占比 q_j，权重 w_j=1+αq_j，偏好异常集中在边界之后的检测器；最后对每个时间点取加权秩最强的 k=⌈√M⌉ 列求平均，得到连续异常分数。创新点在于将适配“编译”为持久、可检查的工件，使分数执行保持纯数值，形成介于固定数值检测器与反复基础模型推理之间的第三种设计点。

### Q4: 论文做了哪些实验？

论文在TSB-AD-U（单变量时间序列异常检测基准）上评估LLMDP-U，主指标为Average VUS-PR。实验使用Tuning-48划分进行方法开发与超参选择，在Eval-350（350条序列、覆盖23个源数据集和9个应用领域）上做最终评测，仅向模型提供信号与前缀边界，采用官方评估协议与VUS-PR/VUS-ROC计算，结果取三次编译的均值±标准差，并用1万次序列级bootstrap估计95%置信区间。对比方法包括排行榜快照中的Time-RCD+MAFT、TSPulse、CHARM、StreamVAE、MMPAD、Sub-PCA等，以及无LLM的Canonical Program和同规模穷举shape_lib原语库两个确定性对照。主要结果：Opus 5编译程序取得0.5498±0.0023 Average VUS-PR和0.9183 VUS-ROC，位列排行榜第三，较Canonical Program提升+0.0500（95% CI [+0.0344,+0.0656]）；共享融合系数α=0.50下仍提升+0.0452。性能随Haiku、Sonnet、Opus递增（0.4959、0.5115、0.5498），而穷举原语库仅0.5016，说明增益并非来自库规模。消融显示加入检测器接口与程序契约带来+0.1752提升；对1,194个程序的审计发现62.1%直接调用原语、34.4%为编译器自写检测器。

### Q5: 有什么可以进一步探索的点？

论文的局限主要集中在四点：依赖参考前缀、采用离线转导式融合、仅面向单变量序列、且只在单一基准族上评估；同时编译中位耗时113秒、单次打分23秒，难以满足在线低延迟场景。未来可探索的方向包括：一是发展在线/因果版本，将前缀假设放宽为滑动窗口自适应重编译，并设计增量式程序更新机制；二是扩展到多变量与跨传感器场景，让LLM编译出能处理通道间依赖的程序；三是研究可复用程序库，把相似序列、同域传感器上编译出的程序做检索与组合，降低每序列的编译成本；四是引入程序级因果性与运行时预算的自动验证，强化validator的约束能力。我的补充思路是：可将编译产物视为可版本化的“检测器资产”，结合程序嵌入做跨序列迁移与冷启动；同时探索人机协同的审计接口，让领域专家修正LLM生成的机制假设，从而在保持数值执行高效的同时提升可解释性与鲁棒性。

### Q6: 总结一下论文的主要内容

论文针对现有基于大语言模型（LLM）的时间序列异常检测器需将模型保留在打分回路中、导致重复上下文构建与推理开销的问题，提出 LLMDP-U 框架。其核心思想是将 LLM 从“异常判定者”转变为“检测器编译器”：给定参考前缀的统计画像与数值接口，LLM 生成并验证一个序列专用的 Python 程序，输出多个连续异常分数；该程序随后无需再调用 LLM 即可独立执行，并通过固定的无标签秩融合得到最终分数。在 TSB-AD-U Eval-350 上，Opus 编译的程序取得 0.5498 的平均 VUS-PR，较无 LLM 的规范程序提升 0.0500，位列排行榜第三；性能随 Haiku、Sonnet、Opus 依次提升，而同等规模的穷举原语库无法复现该增益。对 1194 个程序的审计还揭示了反复出现的画像条件化活动、持续性与值支撑机制。该工作确立了“检测器编程”作为固定数值检测器与反复基础模型推理之间的第三种设计点，使自适应能力被编译为持久、可检查的产物，而打分执行仍保持数值化。
