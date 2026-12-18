---
title: "Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation"
authors:
  - "Sambal Shikhar"
  - "Lee Ming Xiang"
  - "Zhaksylyk Kabashev"
  - "Jean Lahoud"
  - "Sandesh Bharadwaj"
  - "Sunil Kumar Sahu"
  - "Onkar Pandit"
  - "Martin Takáč"
  - "Rao Muhammad Anwer"
  - "Federico Castanedo"
  - "Hisham Cholakkal"
date: "2026-12-17"
arxiv_id: "2612.29327"
arxiv_url: "https://arxiv.org/abs/2612.29327"
pdf_url: "https://arxiv.org/pdf/2612.29327v1"
categories:
  - "cs.CL"
tags:
  - "LLM for Time Series"
  - "Multivariate Time Series"
  - "Domain-Specialized LLM"
  - "Time Series Report Generation"
  - "Semantic Description"
  - "Expert-Reviewed Benchmark"
  - "Post-training (DPO/GRPO)"
  - "Inference-time Optimization"
  - "Industrial Sensor Interpretation"
  - "Feature Selection"
  - "Structured Context Construction"
  - "Petrophysics"
  - "Well-Log Interpretation"
relevance_score: 8.5
---

# Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation

## 原始摘要

Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophysical categories and three reasoning levels, from single-formation interpretation to cross-formation and multi-well synthesis. To make raw LAS logs usable by LLMs, we develop Petrophys, a Python petrophysics library that turns million-token depth-indexed logs into compact, lithology-aware structured contexts with reproducible calculations; Dynamic Feature Selection (DFS) then cuts the context supplied to the model by up to 70%. We also present WellLog-LLM, a domain-specialized model family built on three open backbones: K2-Horizon-3.7B, K2-Horizon-7B, and Qwen3.5-27B. Each backbone is post-trained with DPO and GRPO, then refined through inference-time Group Relative Context Optimization (GRCO). On the full benchmark, GPT-5.6 Luna (high) leads with an Overall score of 71.4. WellLog-LLM-27B reaches 66.9, on par with one of the strongest open-weight models, the 763B DeepSeek V4.1 Flash, with 28x fewer parameters, and WellLog-LLM-7B comes within one point of it with 109x fewer. Both surpass the 1T-parameter Kimi-K2.6 and are on par with or better than the closed-source Gemini 2.5 Pro, and WellLog-LLM-3.7B is on par with Kimi-K2.6. Post-training raises the Overall score of every backbone by 9 to 11 points. Project page: https://welllogbench.com/ Petrophys: https://welllogbench.com/petrophys/ Hugging Face: https://huggingface.co/datasets/EnergyAI-MBZUAI/WellLogBench

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于测井解释这一油气行业核心任务，旨在解决大语言模型（LLM）能否可靠处理长序列、多变量、按深度索引的测井测量数据并给出专家级解释的问题。研究背景在于，测井解释需要同时完成长记录中的证据定位（单个LAS文件可含30余条曲线、超200万token，而关键层段可能仅数米厚）、多变量信号整合（如高电阻率既可能指示油气也可能指示致密岩石）、竞争性因果推断（低密度读数源于孔隙还是井壁垮塌）、多步数值链式计算（泥质含量→孔隙度→含水饱和度→产层判定）以及物理约束校验，现有LLM系统多停留在调用岩石物理工具或岩性分类，而石油地球科学基准多为知识考试，均未针对基于LAS证据的长篇、层段级与跨井解释进行评估。因此，本文的核心问题是：如何构建首个经专家审核的测井推理基准（WellLogBench，含1,075个问答对、覆盖六类岩石物理任务与三个推理层级），并配套开发将原始测井数据转为紧凑结构化上下文的Petrophys工具库与动态特征选择方法，同时通过DPO→GRPO→GRCO后训练打造领域专用模型WellLog-LLM，以验证紧凑开源模型能否在该任务上逼近甚至媲美超大参数模型。

### Q2: 有哪些相关研究？

相关研究可分为四类。一是科学与地学推理评测：ScienceQA、MMLU等通用科学基准不涉及岩石物理及其数据格式；K2、GeoGalactica、OceanGPT、ClimaQA、EarthSE等地学LLM与基准多从论文、教材或图表构建问题，侧重知识而非对原始测量的推理。二是测井机器学习：涵盖储层物性估计、岩相分类、物理约束模型、测井基础模型以及曲线预测与补全，但多针对单一任务，未涉及长上下文多步解释。三是石油工作流中的LLM与基准：已有工作通过领域预训练、报告撰写及调度测井处理工具的智能体切入，但多以任务准确率或案例评估；FormationEval、PetroBench等石油QA基准为选择题或简答题式知识测试，不含测量数据，前沿模型在FormationEval上已超97%。四是长上下文时序推理：LongBench、RULER以文本为中心，时序评测显示零样本推理存在持续差距，SciTS表明将长科学信号序列化为文本会削弱LLM表现，这促使本文采用结构化上下文。本文与上述工作的区别在于：首次构建经专家审核、面向超长多变量LAS测井上下文的多步解释基准WellLogBench，并提供Petrophys结构化转换、DFS上下文压缩及领域专用WellLog-LLM，填补了现有基准缺乏测量数据与长程推理评估的空白。

### Q3: 论文如何解决这个问题？

论文的核心方法是构建一套从数据到模型再到推理的完整管线。首先，针对原始LAS测井文件超过200万token、LLM难以直接处理的问题，作者开发了开源岩石物理库Petrophys：先按岩性分段（避免跨岩性平均导致统计失真），对齐地层分层并标准化岩性编码，再对每段依次执行数据QA/QC、岩石物理曲线推导（泥质含量、孔隙度、含水饱和度、渗透率，采用岩性相关标定）、规则标记（RESFLAG、SEALFLAG、PAY_FLAG等专家验证标志）和上下文组装，将百万级token压缩为平均约6万token的岩性感知结构化上下文，并支持单地层、跨地层、多井三种输出模式。其次，针对长上下文预算问题，采用两种查询条件化策略：动态特征选择（DFS）让中间LLM仅读取上下文schema与问题，选出任务相关键路径，将单地层输入token削减最多70%；跨地层/多井问题则用两阶段层次分解，先在各上下文独立得出局部发现，再汇总为比较性答案，成本随单元数近似线性增长。第三，构建WellLog-LLM领域专用模型族（基于Qwen3.5-27B、K2-Horizon-7B、3.7B三个开源骨干），后训练流程为DPO（约1.5万偏好对，固定DFS输入以聚焦证据解释差异）→GRPO（Dr. GRPO形式，奖励取科学对齐、必需答案覆盖、响应守卫三者最小值，无需价值模型）→推理时GRCO（冻结权重，从强/弱答案对比中学习自然语言规则库并注入提示）。创新点包括首个专家审核基准WellLogBench、可复现的Petrophys上下文工程、DFS与层次分解的长上下文管理，以及GRCO规则蒸馏，使27B模型以28倍更少参数达到与763B模型相当的水平。

### Q4: 论文做了哪些实验？

论文在WellLogBench基准上进行了系统评测。基准包含1,075个经专家审核的问答对，覆盖六类岩石物理任务和三个推理层级，实验使用其中60%的公开划分（646题），其余429题作为私有测试集。评测采用双LLM-as-a-Judge协议，按13个子指标归入四个维度：响应充分性（RA，权重40%）、可信度（20%）、风格（20%）和岩石物理解释质量（20%），总分按0.4RA+0.2Trust+0.2Style+0.2RQ计算，均为0–100分。对比方法包括闭源模型GPT-5.6 Luna、Gemini 2.5 Pro，开源模型DeepSeek V4.1 Flash（763B）、Kimi-K2.6（1T），以及基于K2-Horizon-3.7B/7B和Qwen3.5-27B三个骨干、经DPO+GRPO后训练和GRCO推理优化的WellLog-LLM系列。主要结果：GPT-5.6 Luna以71.4分领先；WellLog-LLM-27B达66.9分，与763B的DeepSeek V4.1 Flash相当而参数少28倍；7B版本仅低约1分、参数少109倍；两者均超过1T参数的Kimi-K2.6，并与Gemini 2.5 Pro持平或更优；3.7B版本与Kimi-K2.6相当。后训练使各骨干总分提升9–11分。此外，专家与LLM评委的一致性ICC(A,1)=0.721，更换评委模型后Pearson r≥0.91、排名ρ≥0.96。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向包括：其一，基准目前仅覆盖六类岩石物理任务与三级推理，缺少对不确定性表达、缺失测井曲线补全、跨井对比一致性等真实工作流的系统评测，未来可扩展至多模态（岩心图像、地震剖面）联合推理。其二，DFS 虽压缩上下文达70%，但选择策略的可解释性与对稀有岩性/薄层的敏感性尚未充分验证，可探索任务自适应或可学习的特征选择，并引入反事实评测检验信息损失。其三，后训练依赖 DPO/GRPO 与推理时 GRCO，计算开销与泛化到未见盆地/新测井仪器的能力有待检验，可研究参数高效微调与领域持续学习。其四，评测以 LLM 评分与专家 rubric 为主，可加入物理一致性约束（如孔隙度-密度关系）作为可验证奖励，降低幻觉风险。其五，公开/私有划分与排行榜机制可进一步引入对抗性题目与污染检测，提升基准可信度。

### Q6: 总结一下论文的主要内容

本文针对测井解释这一需要长序列、多变量数值推理的工业任务，提出首个经专家审核的基准 WellLogBench，包含来自三个盆地40口公开井的1075个问答对，覆盖六类岩石物理任务与单层、跨层、多井三个推理层级，经逾千小时专家审核构建。为解决原始LAS文件超200万token难以输入LLM的问题，作者开发开源库Petrophys，将深度索引测井转化为岩性感知的结构化上下文，并用动态特征选择（DFS）将输入压缩至多70%。在此基础上构建领域专用模型族WellLog-LLM（基于3.7B、7B、27B三个开源骨干），采用DPO→GRPO→GRCO后训练与推理时规则库优化。结果显示，27B模型总体得分66.9，以少28倍参数媲美763B开源模型，7B模型以少109倍参数仅差1分，均超越万亿参数模型并与闭源Gemini 2.5 Pro相当；后训练使各骨干提升9至11分，验证了针对性后训练可显著缩小开源小模型与大型系统的差距。
