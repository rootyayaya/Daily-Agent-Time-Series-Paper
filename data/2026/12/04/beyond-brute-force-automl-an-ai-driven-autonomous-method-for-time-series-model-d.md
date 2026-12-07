---
title: "Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery"
authors:
  - "Kumar Saurabh"
  - "Debapriya Das"
  - "Rahul Kumar Singh"
  - "Shanti Swarup Nayak"
  - "Kumarjit Pathak"
date: "2026-12-04"
arxiv_id: "2612.07372"
arxiv_url: "https://arxiv.org/abs/2612.07372"
pdf_url: "https://arxiv.org/pdf/2612.07372v1"
categories:
  - "cs.AI"
  - "cs.LG"
tags:
  - "LLM-driven AutoML"
  - "时间序列预测"
  - "自主实验循环"
  - "模型发现"
  - "M5竞赛"
  - "梯度提升"
  - "特征工程"
  - "实验日志"
  - "测量门控迭代"
relevance_score: 7.5
---

# Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery

## 原始摘要

Large language models can support machine-learning research by proposing code changes, running experiments, interpreting results, and selecting subsequent experiments. Recent systems such as autoresearch, FunSearch, and AlphaEvolve illustrate the potential of this iterative approach. Forecasting presents a distinct challenge: its evaluation depends on empirical error over a held-out future window, rather than an exact verifier, and can therefore be affected by leakage or overfitting. We study whether an LLM-driven propose execute and evaluate loop can be adapted to this setting. The agent modifies a single dataset-agnostic predict function and retains a change only when it improves a frozen, held-out evaluation harness. On the M5 competition benchmark, the resulting sequence of experiments reduces the seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric. During the run, the agent selects a global gradient-boosted model, short autoregressive lags, Tweedie loss, and zero-masking for inactive items. Its largest individual improvement comes from reconstructing the deterministic SNAP calendar signal from information available at the forecast origin, without reading the prohibited calendar table. The experiment journal also records ideas that were tested and rejected, including item-level categorical features, yearly-seasonality lags, and Poisson loss. We describe the system, its experimental trajectory, and the limits of interpreting improvements against a single empirical holdout. The results suggest that autonomous, measurement-gated iteration can be useful for forecasting model discovery, while also highlighting the need for stronger validation across windows and datasets. We release the system as an open-source package

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决的核心问题是：在预测（forecasting）任务中，基于大语言模型的“提议—执行—评估”自主研究循环是否依然有效，以及需要何种约束才能保证其结果有意义。

研究背景方面，近期autoresearch、FunSearch、AlphaEvolve等系统表明，LLM可以在迭代循环中提出代码修改、运行实验并根据结果选择后续实验，从而发现超越已有结果的程序。然而这些成功都依赖于“精确评估器”——例如FunSearch能严格验证候选解并精确度量其规模，搜索无法欺骗目标函数。

现有方法的不足在于：时间序列预测的评估依赖在留出的未来窗口上的经验误差，而非精确验证器，因此结果可能因数据泄漏、对评分窗口的过拟合或针对特定指标的取巧而被不当提升。传统AutoML也主要是在预定义模型或配置集合中进行选择，而非修改预测实现本身。

因此，本文要解决的核心问题是：在缺乏精确验证这一较弱保证下，LLM驱动的自主迭代能否用于预测模型发现；需要哪些纪律性约束（如冻结的留出评估框架、仅保留改进的变更）来保持结果可信；以及该过程的行为揭示了精确目标与经验目标之间的何种差异。作者在M5基准上验证了该循环可将季节性朴素WRMSSE从0.807降至0.542，同时记录了被拒绝的想法，并指出仍需跨窗口、跨数据集的更强验证。

### Q2: 有哪些相关研究？

本文的相关工作主要分为三类。方法类方面，Karpathy 的 autoresearch 是最小原型：人类编写指令文件并定义评估，智能体迭代修改单一训练脚本，保留能降低代理指标的改动；后续 Bilevel Autoresearch 与 Stateful ReAct Agents 分别对搜索过程本身做元优化、提升实验记忆的 token 效率。FunSearch 将预训练 LLM 作为进化循环中的变异算子，维护分岛评分程序种群并采样高分程序作为少样本上下文；AlphaEvolve 把可变单元从单一函数扩展到任意代码块并强化反馈，二者在数学与系统领域均有进展，后续文献众多。应用类方面，自动时间序列预测已有长期积累，涵盖经典统计模型选择、自动化流水线构建及跨多序列训练的现代预测模型，综述总结了预处理、特征工程、超参优化、方法选择与集成等环节的自动化。评测类方面，上述 LLM 驱动搜索的共同特征是评估器精确、可验证，搜索无法作弊。本文与它们的区别在于：预测目标是对留出未来窗口的经验误差，可能因泄漏、过拟合评分窗口或指标特定利用而被改善；本文研究该循环在弱保证下是否仍有效、需要何种纪律，且其搜索机制是让 LLM 直接修改预测实现本身，而非仅在预定义模型或配置集合中选择，因而与传统 AutoML 互补而非替代。

### Q3: 论文如何解决这个问题？

论文将LLM驱动的“提出—执行—评估”自迭代循环迁移到时间序列预测场景，核心是保持三件套结构并缩小可编辑面。整体框架由三部分组成：一是自然语言规则书program.md，规定目标（降低验证集WRMSSE）、循环流程、硬约束与发现纪律，如从朴素基线起步、不直接套用已知配方、每次只改一处、仅当指标下降才保留改动，并要求依据分层误差而非直觉选择下一步；二是唯一可修改的solution.py，代理可自由改动特征、模型族、目标变换、损失、粒度与后处理，唯一固定的是predict函数签名；三是冻结的评测器eval_harness.py与运行器run.py，代理不得修改，负责隐藏留出窗口、仅用训练历史调用predict、打分并记录日志。

关键技术在于用predict契约把搜索对象从“调超参”转为“选模型与造特征”：输入为长表训练面板与序列ID，输出为各序列的预测，代理可拟合全局模型、分组模型、混合模型或统计规则，使同一评测器可适配任意(序列,时间,目标)面板。评测器具备三项性质：按构造留出，预测函数看不到真实未来值；按序列尺度无关，采用官方M5的WRMSSE并对12个聚合层级加权，且以朴素重复预测应复现1.118作为正确性锚点；按规则抗泄漏，要求只用传入面板、滞后与滚动特征先移位再滚动、递归预测时喂入自身预测而非真实值，以替代精确验证器。

迭代流程为：读日志与分层误差、读当前解、针对最弱层级提出单一假设并做小改动、运行实验读取WRMSSE、优于最优则保留并记录原因否则回滚，直至连续多次未改进或达到目标下限；同时维护KEPT/DROPPED特征日志作为记忆与审计记录。创新点在于将经验性留出评估转化为可审计的测量门控搜索，并在M5上将WRMSSE从0.807降至0.542，其中最大单项提升来自在不读取禁用日历表的条件下、仅用预测原点可得信息重建SNAP日历信号。

### Q4: 论文做了哪些实验？

论文在M5竞赛基准上进行实验：数据集包含美国三州10家沃尔玛门店3049种商品的日销量，约3万条底层序列、5800万行，在全部12个聚合层级上按官方WRMSSE（越低越好）评分。实验为单次无人干预运行，由LLM代理自主提出、执行并评估候选方案，共评分31个候选，仅保留在冻结的留出评估框架上改进的方案；起点为季节朴素基线（WRMSSE 0.807，重复上次值锚点为1.118），运行于单台普通机器并施加内存约束。对比方法包括按门店LightGBM、全局模型、Tweedie/Poisson损失、滞后特征与日历特征等。主要结果：WRMSSE从0.807降至0.542，提升33%；关键里程碑为首次梯度提升模型0.648、全局模型0.616、乘数校正0.614、零掩码0.613、高容量全局模型0.608、SNAP日历重建0.553（单次最大增益）、周末校正0.542。被拒绝的想法包括商品级类别特征（升至0.638）、年季节性滞后（0.645）、Poisson损失（0.650）等。

### Q5: 有什么可以进一步探索的点？

论文的核心局限在于：评估依赖单一经验留出窗口，无法区分真实提升与对特定窗口的过拟合，且防泄漏规则靠智能体自觉遵守而非验证器强制，指标漏洞也可能被利用。未来可探索：一是构建多窗口滚动验证与跨数据集（不同频率、预测步长、协变量结构）的泛化评估协议，甚至引入对抗性泄漏检测器作为硬约束；二是突破单轨迹搜索的局限，引入种群式或多样性保持机制（如岛屿模型、MAP-Elites），避免早期放弃的有希望方向无法回溯；三是让智能体不仅调参选模，还能提出新算法组件或损失函数形式，向真正“发明”而非“迭代”迈进；四是结合因果推断或合成数据注入，检验特征是否含未来信息。此外，内存受限使部分搜索精力耗在工程约束上，可探索分层采样或增量训练以释放建模空间。

### Q6: 总结一下论文的主要内容

论文关注的问题是：LLM驱动的“提议—执行—评估”自动研究循环能否适用于时间序列预测。与代码验证不同，预测评估依赖留出未来窗口上的经验误差，易受泄漏与过拟合影响。方法上，智能体只修改一个与数据集无关的predict函数，仅当改动在冻结的留出评估框架上带来提升时才保留，并配合显式防泄漏规则。在M5基准上，该循环将季节朴素法的官方12级美元加权WRMSSE从0.807降至0.542，提升约33%。智能体依次选择全局梯度提升模型、短自回归滞后、Tweedie损失与非活跃商品零掩码，最大单项增益来自在不读取禁用日历表的前提下重建SNAP日历信号，同时记录并否决了15个无效想法。论文意义在于证明测量门控的自主迭代可用于预测模型发现，并产出可审计的研究轨迹；但也指出单一经验留出窗口无法保证泛化，需跨窗口与多数据集验证，系统已开源。
