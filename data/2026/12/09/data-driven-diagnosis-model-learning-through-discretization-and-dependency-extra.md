---
title: "Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction"
authors:
  - "Lukas Moddemann"
  - "Alexander Diedrich"
  - "Ingo Pill"
  - "Henrik Sebastian Steude"
  - "Oliver Niggemann"
date: "2026-12-09"
arxiv_id: "2612.14756"
arxiv_url: "https://arxiv.org/abs/2612.14756"
pdf_url: "https://arxiv.org/pdf/2612.14756v1"
categories:
  - "cs.LG"
  - "cs.AI"
tags:
  - "时间序列离散化"
  - "异常检测"
  - "可解释性"
  - "根因诊断"
  - "依赖提取"
  - "符号推理"
  - "工业CPS"
  - "TimeSHAP"
  - "无监督诊断模型学习"
relevance_score: 7.5
---

# Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction

## 原始摘要

Model-based diagnosis identifies the underlying causes of abnormal system behavior and requires operational observations and an expressive system representation. However, these representations are typically constructed by domain experts, making their construction and maintenance resource-intensive. Meanwhile, cyber-physical systems continuously generate time-series data that remain largely underutilized for diagnosis model learning. Automatically deriving diagnosis models from these data therefore remains an open challenge.
  To address this gap, we introduce DeepAutoDiag, an integrated methodology combining sequential discretization, anomaly detection, and component dependency extraction. Building on previous work, DeepAutoDiag introduces topology-oriented sequential state representations and replaces heuristic component mappings with dependencies learned directly from discretization models. Explainability methods, such as TimeSHAP, identify input signals relevant to each learned symbolic state. The relevance scores are combined with state-conditioned deviations from nominal signal behavior to select diagnostically relevant components. The resulting symbolic modes, anomaly symptoms, and component dependencies are encoded in predicate logic and used for root-cause reasoning within a satisfiability solver.
  We evaluate our methodology on two cyber-physical system benchmarks and a real-world application using data from the International Space Station. The results demonstrate that DeepAutoDiag can derive diagnostically useful system descriptions from time-series data without requiring manually specified diagnosis models, while preserving the interpretability of consistency-based diagnosis.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于信息物理系统（CPS）故障诊断中诊断模型难以自动获取的核心难题。研究背景是：CPS 日益复杂且持续演化，而基于模型的一致性诊断需要显式、最新的系统模型来刻画组件间诊断相关依赖；这类模型通常由领域专家手工构建与维护，随系统规模与生命周期变化，成本高且易与实际系统不一致，导致误诊或漏诊。与此同时，CPS 在运行中持续产生大量多变量时间序列数据，但这些数据并未被直接用于诊断推理。现有数据驱动方法虽能检测模式或偏差，却无法产出一致性诊断所需的显式符号系统描述；已有的离散化方法（如 Discret2DeepDive）多基于逐点观测，忽略趋势、延迟与状态转移等时间依赖，且语义相似状态在潜空间中未必邻近，组件依赖也未被显式表示，限制了可解释性与诊断可用性。因此，本文要解决的核心问题是：如何从连续多变量时间序列中自动学习结构化、保留拓扑关系的符号系统状态，并自动提取诊断相关的组件依赖，将其编码为谓词逻辑以支持一致性诊断中的根因推理，从而在无需人工指定诊断模型的前提下保持诊断的可解释性。

### Q2: 有哪些相关研究？

本文的相关研究可分为四类。方法类：基于模型诊断（MBD）通过撤销组件正常性假设实现根因推理，但依赖专家构建的系统模型；故障检测与隔离（FDI）及灰盒神经网络残差生成器虽减少建模负担，但残差到故障候选的结构映射仍需人工指定。神经符号集成方面，已有工作将机器学习与诊断推理结合，或用大语言模型抽取文本诊断知识，但未直接从原始多元时间序列学习逻辑诊断模型；Granger因果、PC、NOTEARS及图神经网络可学习变量间结构关系，却不刻画一致性诊断所需的状态相关组件依赖。离散化类：GMM等聚类方法、VAE及类别VAE、VQ-VAE、Kalman VAE分别处理离散与时序表示，SOM-VAE引入拓扑组织但未用GRU/LSTM显式建模输入序列时序依赖，本文在其基础上扩展循环编码器。可解释性类：LIME、LRP、Integrated Gradients、Occlusion及TimeSHAP、WindowSHAP提供特征归因，但面向单个序列决策，本文将其与状态条件偏差结合以导出组件依赖。异常检测与自动机学习类：时序VAE、TCN-VAE、图注意力网络用于残差生成，AALpy支持随机自动机学习，Discret2DeepDive整合离散化、残差检测与自动机转移分析。区别在于：上述工作仍依赖启发式专家知识指定组件依赖，且学习到的符号状态缺乏显式拓扑组织，DeepAutoDiag正是针对这两点局限提出改进。

### Q3: 论文如何解决这个问题？

DeepAutoDiag 的核心思路是将多元时间序列自动转化为可用于逻辑推理的诊断模型，整体框架由三个衔接的阶段构成。

第一阶段是拓扑导向的序列离散化。论文在原有 Discret2DeepDive 的序列离散化基础上，引入拓扑导向的 SOM-VAE，使学习到的符号状态不再只是按时间行为聚类，而是显式按照状态之间的相似性组织在自组织映射的拓扑结构上。这样得到的符号状态既保留了时序动态特征，又携带了结构信息，为后续依赖提取提供更丰富的表示基础。

第二阶段是基于可解释性的组件依赖提取。这是论文的关键创新：它不再依赖专家启发式地指定组件映射，而是直接从离散化模型中学习依赖关系。具体做法是用 TimeSHAP 等可解释性方法计算各输入信号对每个学习到的符号状态的贡献度（相关性分数），再将该分数与“状态条件下信号偏离名义行为的程度”相结合，从而筛选出对诊断真正相关的组件，形成组件依赖。

第三阶段是逻辑编码与根因推理。学习到的符号模式、异常症状和组件依赖被统一编码为谓词逻辑规则，送入可满足性（SAT）求解器中进行一致性诊断与根因推理。由于整个流程保持了符号化、逻辑化的表示，最终诊断结果仍具备一致性诊断的可解释性。

整体创新点可概括为：用拓扑结构化的离散状态替代无序聚类状态；用可解释性驱动的、数据学习得到的依赖替代人工启发式映射；并将三者串成端到端流水线，在无需手工诊断模型的前提下，从时间序列中自动导出诊断有用的系统描述，同时在两个信息物理系统基准和国际空间站真实数据上验证了有效性。

### Q4: 论文做了哪些实验？

论文在两个信息物理系统基准测试和真实国际空间站（ISS）数据上评估了DeepAutoDiag方法。实验设置包括：利用多变量时间序列数据，通过拓扑导向的SOM-VAE进行序列离散化，结合TimeSHAP可解释性方法提取与各符号状态相关的输入信号，并将相关性得分与状态条件下的标称信号偏差结合以选择诊断相关组件；最终将符号模式、异常症状和组件依赖编码为谓词逻辑，在可满足性求解器中进行根因推理。对比方法方面，论文与先前工作Discret2DeepDive进行对比，后者采用启发式组件映射且符号状态未按相似性组织。主要结果表明，DeepAutoDiag能够从时间序列数据中自动推导出具有诊断价值的系统描述，无需人工指定诊断模型，同时保持基于一致性诊断的可解释性。在ISS真实数据上的应用验证了该方法在实际场景中的有效性，证明其可替代依赖领域专家手工构建诊断模型的传统方式，降低模型构建与维护的资源开销。

### Q5: 有什么可以进一步探索的点？

论文的主要局限在于：依赖提取仍以状态级相关性分数与偏差阈值为核心，阈值选择对诊断敏感度影响较大，且未系统评估噪声、传感器缺失或分布漂移下的鲁棒性；符号状态数量与序列长度需人工设定，缺乏自适应机制；依赖关系被编码为静态逻辑约束，难以刻画工况切换下的时变依赖。未来可探索：一是将依赖提取建模为可学习的选择过程，用诊断反馈端到端优化相关性阈值与状态粒度；二是引入不确定性量化，把概率化符号状态映射为软逻辑约束，提升对噪声和漂移的鲁棒性；三是结合因果发现方法区分相关性与真实因果依赖，减少虚假组件关联；四是扩展到在线增量学习，使模型随系统演化持续更新；五是在更多真实CPS上验证跨系统泛化能力，并研究诊断解释与领域专家知识融合的混合建模范式。

### Q6: 总结一下论文的主要内容

论文针对信息物理系统故障诊断中人工构建诊断模型成本高、时序数据难以直接支持逻辑推理的问题，提出DeepAutoDiag方法。其核心是将连续多变量时间序列转化为符号系统状态，并自动提取组件依赖关系，从而在无需人工指定诊断模型的情况下学习可用于一致性诊断的逻辑描述。方法上，DeepAutoDiag结合序列离散化、异常检测与组件依赖提取：采用带GRU层的拓扑导向SOM-VAE学习符号状态，利用TimeSHAP等可解释性方法识别与各状态相关的输入信号，并结合状态条件下的信号偏差选择诊断相关组件，最终将符号模式、异常症状和组件依赖编码为谓词逻辑，交由可满足性求解器进行根因推理。在兩個信息物理系统基准和國際空间站真实数据上的实验表明，该方法能从时序数据中导出具有诊断价值的系统描述，同时保持基于一致性诊断的可解释性。
