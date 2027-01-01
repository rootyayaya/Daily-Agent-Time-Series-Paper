---
title: "Heuristic Learning for Time Series Forecasting: Beating Neural Forecasters with Code and Common Sense"
authors:
  - "Du Yin"
  - "Yue Tan"
  - "Lindong Xie"
  - "Jing Du"
  - "Xiachong Lin"
  - "Ruiyi Yang"
  - "Wilson Wongso"
  - "Toan Nguyen"
  - "Xiaobao Song"
  - "Hao Xue"
  - "Flora Salim"
date: "2026-12-31"
arxiv_id: "2612.50186"
arxiv_url: "https://arxiv.org/abs/2612.50186"
pdf_url: "https://arxiv.org/pdf/2612.50186v1"
github_url: "https://github.com/lixus7/HeurTS"
categories:
  - "cs.LG"
tags:
  - "LLM代码生成"
  - "时序预测"
  - "可解释规则"
  - "自反思"
  - "无权重模型"
  - "启发式学习"
  - "时序基础模型对比"
relevance_score: 7.5
---

# Heuristic Learning for Time Series Forecasting: Beating Neural Forecasters with Code and Common Sense

## 原始摘要

Neural networks forecast time series well because they learn the behaviour of real series from data. We ask whether a large language model (LLM) can write such knowledge down as a program instead. In HeurTS, the LLM reads the past of a dataset and writes a forecaster that contains no trained weights and runs without the LLM. The LLM knows sound methods but not always when they apply, so we let it study its early errors and write down eleven short observations on the behaviour of real series. On seven standard datasets, the average forecast of programs by two LLMs has a 9.0% lower squared error than the best of thirteen models trained on the same data. On data recorded after the knowledge cutoff of both LLMs, it is more accurate than six pretrained models, and the programs improve every one of these models when they correct its forecasts. Since the programs can be read, we also show which of their rules make them accurate.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决的核心问题是：能否让大语言模型（LLM）将其对真实时间序列行为的先验知识写成可读的程序，从而在不依赖任何训练权重的情况下，与神经网络预测器竞争甚至超越它们。研究背景在于，神经网络（如PatchTST、Chronos-2、TimesFM）虽能通过数据学习序列规律，但其知识被锁定在权重中，难以解释且需要大量训练数据；而LLM本身掌握关于道路、天气、商店营业等常识，并具备编写代码的能力。现有方法的不足体现在：LLM虽知道合理方法，却常不清楚这些方法何时适用——例如，一个简单复制上周模式的程序会在公共假日后的第七天错误地预测空荡道路。因此，本文提出HeurTS框架，让LLM阅读数据集历史并编写不含训练权重、运行时不调用LLM的预测程序；同时通过让LLM分析早期错误，提炼出十一条关于真实序列行为的简短观察，以弥补其“常识缺口”。最终目标是验证这种“启发式学习”程序在标准数据集及知识截止后新数据上，能否达到甚至超过训练与预训练神经预测器的精度，并揭示哪些规则使其准确。

### Q2: 有哪些相关研究？

主要相关工作可分为三类。方法类中，Informer、Autoformer、PatchTST、iTransformer 等 Transformer 预测器与 DLinear 线性模型均需在每个数据集上训练权重；SCNN、ST-Norm、CycleNet、FAN 等则把周期、分解等结构先验手工写入网络。HeurTS 的区别在于由 LLM 直接写出预测程序及大部分常数，程序不含训练权重且推理时不调用 LLM。应用类中，Chronos、TimesFM、Moirai 在大规模序列集合上预训练，FLAIR 以固定流程免训练预测；HeurTS-General 让 LLM 写出类似流程，HeurTS-Tailored 还可与这些预测器组合以修正其输出。评测与知识利用类中，LLMTime 让 LLM 以文本续写序列，RuleCast 让 LLM 提出规则并筛选，TESS 将文本转为预测器可用的量，TopoBrick 由智能体选择外生变量；这些方法多由人提供知识或仅辅助已有模型，而 HeurTS 让 LLM 自主总结十一条观测并独立完成预测。程序生成类中，FunSearch、AlphaEvolve、LLM-SR、EVIL、RecursiveECG 等用 LLM 搜索或修订程序，ERA、SEATS、BuildEvo、TS-RSI 面向预测库或规则改进；HeurTS 不依赖树搜索或验证分数迭代，而是让 LLM 依据早期误差一次性写出可读程序。

### Q3: 论文如何解决这个问题？

HeurTS的核心思路是让大语言模型把预测知识写成可读的程序代码，而非训练神经网络权重。整体框架分为三个层次：通用程序、历书（almanac）与定制程序。首先，LLM在不看数据的情况下编写通用预测程序，其基本策略是生成多个简单预测、在历史上回测并加权组合。由于LLM知道方法但不确定何时适用，作者让Claude Opus 5.6在练习序列上分析早期错误，总结出十一条关于真实序列行为的观察（如节假日效应、趋势衰减等），每条包含模式、常见错误与补救措施，两个LLM据此重写程序并在练习集上迭代改进，最终由HeurTS-General组合多个程序输出。其次，针对近期历史无法反映的未来事件（如圣诞节），让gpt-6.3-astra仅凭数据源描述编写历书，记录各月常规水平与特殊日期效应；固定代码分三步应用历书：从历史中剥离季节与特殊日效应、由预测器预测调整后序列、再将未来效应加回并按历史响应缩放。第三，定制程序让LLM扮演新分析师，接收数据集描述、截止某日的历史值及G作为起点，通过“起草—回放评估—修订”的写作循环反复改进，脚本校验后锁定代码。创新点在于：程序不含训练权重却可包含手工常数；预测器可替换为任意预训练模型；程序可读，能揭示哪些规则带来精度提升。

### Q4: 论文做了哪些实验？

论文设置了三类测试。第一类为长时域预测，使用ETTh1、ETTh2、ETTm1、ETTm2、Weather、ECL、Traffic及四个PEMS交通数据集等十一个标准数据集，预测步长为96、192、336和720，与在同一数据上训练的13个模型（如DLinear、iTransformer、PatchTST、FITS、AsyTO等）及预训练模型Chronos-2对比。第二类为GIFT-Eval公开基准，含7个领域97个预测任务，与Chronos-2、Chronos-3、Moirai-2、TTM-R3等预训练模型比较。第三类为54个近期数据源（河流、油价、城市服务等），仅评估2026年11月1日之后的值，与六个预训练模型对比。指标包括MSE、MAE、MASE和CRPS。主要结果：在七个标准数据集上，HeurTS-Tailored的平均平方误差比最佳训练模型AsyTO低9.0%；与Chronos-2读取相同720步历史相比，平方误差低33.3%、MAE低18.2%；在GIFT-Eval上MASE低5.9%、CRPS低7.6%；在54个近期数据源上MASE低12.8%、CRPS低15.2%，且其程序可使全部六个预训练模型更准确（MASE降低2.1%至9.1%）。消融显示，加入十一条观察使平方误差降低5.6%，读取数据集历史并定制程序带来最大提升。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有四点。其一，LLM 写出的程序依赖其对数据历史的“阅读”，当序列极短、非平稳或存在结构性突变时，先验知识可能误导；未来可研究程序的自适应修正机制，让程序在运行中根据新数据在线调整规则而非固定不变。其二，当前评估集中于常见基准与公开数据源，缺乏对极端事件、缺失值、多变量耦合场景的系统检验，可探索将程序化知识与轻量在线学习结合，在保持可读性的同时获得分布漂移下的鲁棒性。其三，程序由 LLM 一次性生成，虽可读但规则组合空间未被充分搜索，未来可引入程序合成与符号搜索，自动发现更优规则并给出置信度。其四，程序与预训练模型的融合仅通过单一函数接口，可探索更细粒度的模块化组合，让程序负责可解释的结构先验、模型负责残差建模，并研究何时应信任程序规则、何时应回退到学习模型。

### Q6: 总结一下论文的主要内容

本文提出HeurTS框架，探索大语言模型能否将时间序列预测知识写成程序而非依赖训练权重。问题定义为：给定序列近期历史、预测步数与日期等基本信息，由LLM一次性生成可读源码，运行时不再调用LLM，输出10%至90%分位数。方法上，先让LLM从早期错误中提炼出十一条关于真实序列行为的文字观察，再结合实践数据反馈，由两个LLM分别开发通用程序HeurTS-General；进而让LLM阅读数据集历史，写出针对特定数据集的定制程序HeurTS-Tailored，并配合LLM撰写的“年历”处理季节与特殊日期效应。主要结论：在七个标准数据集上，两个LLM定制程序的平均平方误差比十三个同数据训练模型中的最佳者低9.0%；在知识截止后采集的五十四个公开数据源上，其精度超过六个预训练模型，且能进一步修正这些模型的预测；程序可拆解分析，周末与工作日区分等规则贡献最大。
