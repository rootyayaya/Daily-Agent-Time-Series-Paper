---
title: "HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting"
authors:
  - "Chiyue Wang"
  - "Dong She"
  - "Yang Gao"
  - "Zhanpeng Jin"
date: "2026-11-27"
arxiv_id: "2611.36854"
arxiv_url: "https://arxiv.org/abs/2611.36854"
pdf_url: "https://arxiv.org/pdf/2611.36854v1"
categories:
  - "cs.AI"
  - "cs.CL"
  - "cs.HC"
tags:
  - "传感器语言模型"
  - "任务感知证据选择"
  - "可穿戴传感器"
  - "IMU/sEMG"
  - "滚动记忆"
  - "任务阶段定位"
  - "下一动作预测"
  - "多模态时序理解"
  - "证据路由"
  - "上下文推理"
relevance_score: 6.5
---

# HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting

## 原始摘要

Interactive wearable agents operating in continuous hand-object tasks must infer not only the current motion, but also its position in the task flow and the likely next action. In this setting, the relevant evidence is query-dependent: current-action understanding, task-stage localization, and next-action forecasting may require different sensor and contextual inputs. We present HandContextLLM, a sensor-language model for continuous hand-task understanding and forecasting. The model combines IMU/sEMG sensor encoders, predicted rolling memory built from its previous outputs, and a frozen Task-Aware Context Selection policy that selects task-relevant evidence according to the query role. We evaluate HandContextLLM on HandContext, a benchmark constructed from self-collected multimodal wearable data and covering current-action understanding, task-stage localization, and conditional next-action forecasting. The results indicate that predicted memory helps recover task progress, sEMG provides useful cues for conditional forecasting, and task-aware evidence selection improves aggregate headline performance relative to fixed input configurations. These findings support sensor-language designs that treat evidence selection as part of task-level context reasoning rather than as a fixed preprocessing choice.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文关注连续手部—物体交互场景下的可穿戴智能体：它不仅要识别当前动作，还要判断该动作在任务流程中的位置，并预测下一步动作。现有基于窗口的活动识别方法擅长局部动作分类，Sensor2Text、SensorLLM、LLaSA、HMotionGPT 等传感器—语言模型也支持更丰富的交互，预测类工作则建模未来活动，sEMG 也被证明对低延迟意图检测有价值。但这些方法都未回答一个关键问题：关于“当前动作”“任务进度”“未来动作”的查询，是否应当接收相同的证据。论文指出，上下文的有用性取决于查询的时间角色：局部窗口能识别当前动作却难以定位阶段，预测历史可消解歧义，但无关或错误历史又会干扰预测；在相同文本条件下，IMU 与 sEMG 对条件式下一动作预测的贡献也不同。因此，本文的核心问题是：如何根据查询角色进行任务感知的证据选择，而非采用固定输入配置。为此作者提出 HandContextLLM 与 HandContext 基准，围绕 IMU/sEMG 贡献、仅用自身预测构建滚动记忆、以及任务感知证据选择能否优于固定策略三个研究问题展开，并用 TACS 策略在状态类任务中提供 IMU、sEMG 与预测记忆，在预测类任务中选择 sEMG，以验证证据选择应作为任务级上下文推理的一部分。

### Q2: 有哪些相关研究？

现有研究主要可分为三类。第一类是多模态手部传感与肌电解码，如ReactEMG、emg2pose、ActionSense、MyoKi等工作证明IMU与sEMG具有互补性，但多聚焦于单一解码或融合任务；本文不开发新的sEMG解码器，而是考察不同模态在不同时间角色查询下的效用差异。第二类是传感器—语言对齐，包括IMU2CLIP、Sensor2Text、SensorLLM、SensorLM、LLaSA、SensorQA，以及面向手部的HMotionGPT、WACU和EMG侧的AEMG、LLM-sEMG，它们实现了对手部传感数据的语义访问；本文进一步追问：输入给语言模型的传感与历史证据是否应随查询的时间角色而变化。第三类是连续活动跟踪与预测，如基于预测IMU信号的前瞻预测、联合识别—分割—预测工作，以及DailyLLM、Health-LLM、ProMemAssist和ZARA。这些方法使用的上下文来自结构化特征、用户信息、认知工作记忆模型或参考知识库，而非模型自身在任务展开中的动作预测；HandContextLLM则以自身预测构建滚动记忆，并将历史视为任务相关证据而非恒定有益的输入。总体而言，本文填补了多模态手部传感、传感器—语言交互与活动预测三者的交叉空白。

### Q3: 论文如何解决这个问题？

论文提出的核心方法是 HandContextLLM，一个面向连续手部任务理解与预测的传感器-语言模型，其设计原则是“证据应与查询的时间角色相匹配”。整体框架包含四个关键组件：一是模态编码器，IMU 与 sEMG 信号分别经一维时间分块和轻量 Transformer 编码为紧凑的传感器 token，以刻画窗口内动态；二是多传感器适配器，将 TACS 选中的传感器 token 融合并投影到 Qwen2.5-7B 的嵌入空间，实现传感器与语言的对齐；三是预测式滚动记忆，模型维护最近 k=3 条自身预测的“动作卡”（含动作描述、动词、物体、置信度与任务状态摘要），以队列方式更新，从而在不使用真实历史标签的情况下提供任务进度的文本估计；四是任务感知上下文选择（TACS）策略，这是一个在测试前全局固定、仅依赖查询类型的确定性策略：状态导向查询（当前动作理解、任务阶段定位）选用 IMU、sEMG 与预测记忆，预测导向查询（下一动作预测）则选用 sEMG 并配以当前动作文本条件与场景先验。

训练时仅优化传感器适配器与 LoRA 参数，Qwen2.5-7B 主干保持冻结；选择任务用交叉熵损失，生成任务用 token 级负对数似然。推理时由冻结的 TACS 选择上下文，模型输出预测，当前动作结果再回写记忆。创新点在于将证据选择视为任务级上下文推理的一部分而非固定预处理，并用预测式记忆替代 oracle 历史，配合冻结策略保证评估的一致性。

### Q4: 论文做了哪些实验？

论文在自建的 HandContext 基准上开展实验，该基准基于自采集的多模态可穿戴数据构建，采用参与者无关的测试集划分，覆盖当前动作理解、任务阶段定位和条件下一动作预测三类任务。评价指标为：选择类任务用准确率和宏F1，生成类任务用ROUGE-L、BLEU-4和BERTScore-F1，并定义CoreAvg为五项头条任务（选择准确率与生成ROUGE-L）的平均；结果以100轮90%测试集子采样的均值±标准差报告。

实验分三组。第一组与直接读取压缩IMU/sEMG文本的LLM基线对比，包括Local Qwen2.5、Local Qwen3、Qwen-Flash、Kimi-K2.5、DeepSeek和Gemini-Flash-Lite。HandContextLLM在五项头条指标上全部最优，CoreAvg达78.7，而最强基线Qwen-Flash仅51.4；例如当前动作选择准确率90.2、阶段定位90.4、下一动作选择95.9，生成任务ROUGE-L分别为55.8和61.4。

第二组为模态消融与参考模态对比，涉及IMU、sEMG、眼动、压力、动捕、视频及IMU+sEMG组合。结果显示任务依赖性明显：仅sEMG在条件预测上最强（Next-Generate ROUGE-L 61.2、Next-Select 95.9），但阶段定位仅11.6；完整模型CoreAvg为78.8。

第三组为记忆与上下文选择消融，比较无记忆、错误记忆、打乱记忆和完整模型。有TACS时阶段定位达90.3，无记忆仅27.7；错误记忆使CoreAvg降至45.7，打乱记忆虽提升阶段定位却损害下一动作选择（70.3），说明时间错配的记忆有害。TACS的CoreAvg为75.6，高于固定输入配置的71.9。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在三方面：其一，预测滚动记忆依赖模型自身输出而非真实历史，错误记忆与打乱记忆的对照实验表明不准确的历史会误导推理，且缺乏对早期记忆错误的恢复机制；其二，TACS 是冻结的任务级策略，既非逐实例学习，也无法自适应证据漂移或信号质量变化，规则化选择可能在新用户、新任务上失效；其三，离线基准未评估延迟、资源占用与用户交互，难以反映真实可穿戴部署表现。

未来可探索的方向包括：将 TACS 改为可学习、可在线自适应的证据选择器，引入信号质量与置信度反馈实现动态重加权；设计记忆纠错与回溯机制，利用不确定性估计检测并修正错误历史；结合蒸馏与量化压缩模型以满足端侧实时性；并引入闭环用户交互评测。此外，可探索跨被试、跨任务的泛化与少样本适配，以及多模态证据选择的可解释性分析。

### Q6: 总结一下论文的主要内容

论文关注连续手部—物体交互场景中可穿戴智能体对动作理解与预测的需求，指出现有方法难以同时判断当前动作、任务阶段和下一步动作，且不同查询所需证据不同。为此提出 HandContextLLM，一种传感器—语言模型，融合 IMU/sEMG 编码器、由模型历史输出构建的预测滚动记忆，以及冻结的任务感知上下文选择策略，按查询角色动态选取任务相关证据。作者构建 HandContext 基准，覆盖当前动作理解、任务阶段定位和条件下一动作预测三类任务。实验表明，预测记忆有助于恢复任务进度，sEMG 为条件预测提供有效线索，任务感知证据选择相较固定输入配置提升整体性能。结论强调应将证据选择视为任务级上下文推理的一部分，而非固定的预处理步骤。
