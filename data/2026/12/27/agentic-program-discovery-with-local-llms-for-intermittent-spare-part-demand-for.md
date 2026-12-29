---
title: "Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting"
authors:
  - "Rafet Sifa"
  - "Thiago Bell"
  - "Tobias Deußer"
  - "David Berghaus"
date: "2026-12-27"
arxiv_id: "2612.43594"
arxiv_url: "https://arxiv.org/abs/2612.43594"
pdf_url: "https://arxiv.org/pdf/2612.43594v1"
categories:
  - "cs.LG"
  - "cs.AI"
tags:
  - "LLM Agent"
  - "程序发现"
  - "间歇性需求预测"
  - "备件需求"
  - "局部LLM"
  - "可读程序"
  - "预测规则生成"
  - "工业应用"
  - "评估方法"
relevance_score: 7.5
---

# Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting

## 原始摘要

We investigate whether an LLM agent, running on local hardware, can write the forecasting rule for intermittent spare-part demand, where most items record no demand in most months. On three real-world collections, covering spare parts for Royal Air Force aircraft and two collections of automotive parts, the agent finds short, readable programs that are competitive with Croston-type smoothing, an intermittent state-space model, a Tweedie Gaussian process and a global neural forecaster, at a fraction of their computational cost. We also find a problem with the way forecasters are commonly compared on these collections. Recent work averages a root scaled error item by item and under that average the in-sample median, which has no fitted parameter, beats every fitted forecaster we ran, including our programs. We therefore report two alternative aggregations of the same error that avoid this problem.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文关注间歇性备件需求预测问题。此类需求的特点是大多数物料在大多数月份没有订单，历史序列表现为长串零之间夹杂偶发订单，预测难度大。现有方法主要有两类：一是Croston及其偏差修正、TSB等平滑规则，虽计算廉价、每物料仅存一两个数，但函数形式固定；二是间歇状态空间模型、Tweedie高斯过程、全局神经网络等拟合模型，灵活性更高，但需对每个物料在每个预测起点重新拟合，或对整个目录重新训练，计算开销大。本文的核心问题是：能否让运行在本地硬件上的LLM智能体自动编写预测规则，在不接触需求数据的前提下，生成简短可读、可检查的NumPy程序，以远低于拟合模型的成本达到有竞争力的预测精度。同时，作者发现常用评估指标（逐物料均方根缩放误差再取平均）存在缺陷：无参数的样本内中位数竟能击败所有拟合方法，原因是大量物料在测试窗口无需求，逐物料开方放大了它们的权重。因此本文还致力于用两种替代聚合方式修正比较问题。

### Q2: 有哪些相关研究？

相关研究主要分为三类。方法类方面，间歇需求预测传统上以Croston方法及其改进为代表：Syntetos与Boylan修正其偏差，Teunter等以需求概率替代间隔，Svetunkov与Boylan提出发生部分按序列选择的状态空间模型；Damato等将高斯过程与Tweedie似然结合以建模零膨胀与重尾，本文复用其代码、数据管道与评分协议；后续研究比较局部与全局模型，发现无注意力的TiDE是最强轻量神经预测器。此外，移动免费游戏中“是否购买”与“购买频次”的树模型规则预测也处理了类似零膨胀需求。评测类方面，Hyndman与Koehler提出尺度误差并指出百分比误差在含零序列上失效；Kolassa指出计数数据的多种常用指标会被非均值预测最小化，本文进一步揭示逐项平均根尺度误差导致样本内中位数击败所有拟合预测器的问题，并提出两种替代聚合方式。LLM程序搜索类方面，EVIL演化Python/NumPy程序用于事件序列与时序推断，在时间点过程和马尔可夫跳过程上媲美基础推断模型；另有工作反复编辑单个短NumPy程序得到紧凑的时序异常检测器。本文沿用此类“单程序迭代编辑并依据实测分数选择”的循环，将其应用于间歇备件需求预测，且部署规则无需模型或索引。

### Q3: 论文如何解决这个问题？

论文提出一种基于本地LLM智能体的程序发现框架，让模型自动编写间歇性备件需求预测规则。整体流程为：智能体在连续对话中反复提出候选Python程序，每个程序定义forecast(history, horizon)函数，仅接收单个物料的只读一维历史序列，返回长度等于预测期的有限非负向量。运行器在SEARCH数据上对每个候选程序打分，并将分数追加到对话中，驱动模型迭代改进；会话结束时取SEARCH上最优的五个不同有效程序在SELECT上评估一次，冻结最佳者。

关键技术包括：一是严格的沙箱执行，每个候选在全新解释器、空环境、无特权网络命名空间中运行，限制内存、CPU时间和进程创建，通过导入钩子仅允许NumPy与纯Python，并叠加语法树静态检查；二是整体拒绝机制，任一物料出现异常、形状错误、非有限值或负值即拒绝整个程序，防止只处理简单物料刷分；三是通过打乱物料子集重跑并要求预测完全一致，检测隐藏状态与非确定性；四是上下文管理策略，将旧对话压缩为分数与模型自述改动，完整保留当前最佳程序与近期对话，保证提示不超预算。

创新点在于：不设接受规则、不做爬山式贪心，所有有效尝试都保留在对话中；种子程序仅为历史均值，不透露任何统计量或好规则形态；生成的程序短小可读，计算成本远低于Croston类平滑、间歇状态空间模型、Tweedie高斯过程和全局神经预测器，且性能具竞争力。

### Q4: 论文做了哪些实验？

论文在三个真实间歇性备件需求数据集（英国皇家空军飞机备件及两个汽车零部件集合，共10,503个物品）上开展实验。对比方法包括：无拟合参数的朴素规则（零预测、样本内中位数、历史均值、非零需求均值）、Croston-SBA、TSB、iETS状态空间模型、TweedieGP高斯过程、TiDE全局神经预测器，以及四个本地开源LLM（gpt-oss-20b、DeepSeek-V4-Flash、Qwen3.5-35B-A3B、Gemma-4-E4B）各运行3个会话×30次迭代发现的程序（共1,080个提案）。评估采用RMSSE，并比较三种聚合方式：逐项聚合、池化全期聚合与horizon totals聚合。主要结果：在逐项聚合下，样本内中位数（0.648）击败所有拟合方法，作者指出该聚合在稀疏数据上具有误导性；在池化聚合下，TweedieGP最优（1.259），gpt-oss-20b发现程序次之（1.260），历史均值1.274，oracle上限1.134；horizon totals下TweedieGP为1.445，发现程序约1.472–1.494。配对bootstrap显示gpt-oss-20b与TweedieGP无显著差异（Δ=+0.001，区间含零，39%胜率），其余模型略逊。成本方面，发现程序无需拟合、预测仅0.352秒、状态0.08MiB，而TweedieGP拟合需32,122秒、状态126MiB。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在：仅使用三个数据集和单一测试窗口，bootstrap 重采样的是物品而非未来时期；测试窗口需求水平普遍下降，使“预测略低于历史均值”的规则获得与间歇性无关的优势，若需求上升该优势将反转；16k 上下文限制导致早期尝试被截断，30 次迭代虽显示大部分收益在前三分之一，但未验证更多迭代的影响；本地模型预训练数据可能包含这些公开数据集，存在泄漏风险；且未评估库存结果（如订货量）。未来可探索：在非公开需求数据上验证以避免泄漏；测试需求上升或平稳场景以剥离收缩效应；引入库存成本、服务水平等下游指标；尝试更长上下文与更多迭代、不同聚合方式；以及将程序发现扩展到多物品联合规则或分层预测，并研究程序可解释性对业务决策的实际价值。

### Q6: 总结一下论文的主要内容

论文研究本地运行的开源LLM智能体能否为间歇性备件需求自动编写预测规则，这类需求多数物品在多数月份无需求记录。研究在三个真实数据集（英国皇家空军飞机备件及两个汽车零部件集合）上开展，智能体离线生成7至38行可读程序，无需将需求序列输入提示词，预测时无需模型、每物品仅存一个值。结果显示，这些规则在两种误差聚合方式下与Croston型平滑、间歇状态空间模型、Tweedie高斯过程和全局神经预测器具有竞争力，且计算成本低数个数量级，每模型生成耗时不到一小时。论文还揭示常见评估问题：按物品逐项平均根缩放误差时，无拟合参数的样本内中位数竟优于所有拟合预测器，因此提出两种替代聚合方式以规避该偏差。结论指出规则本质是近期加权水平估计，未含新预测思想，但验证了本地LLM智能体自动发现可解释预测规则的可行性，并强调评估聚合方式对结论的重要影响。
