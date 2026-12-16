---
title: "Testable knowledge from past evaluations guides anomaly detector selection across processes"
authors:
  - "Ziyang Wang"
  - "Gengyuan Xu"
  - "Haotian Yang"
  - "Chongyang Pan"
  - "Tianchi Yuan"
  - "Chunhui Zhao"
date: "2026-12-15"
arxiv_id: "2612.24635"
arxiv_url: "https://arxiv.org/abs/2612.24635"
pdf_url: "https://arxiv.org/pdf/2612.24635v1"
categories:
  - "cs.AI"
tags:
  - "Agentic Time Series"
  - "模型选择"
  - "可追溯知识库"
  - "LLM Agent"
  - "工业异常检测"
  - "证据推理"
  - "知识演化"
relevance_score: 8.5
---

# Testable knowledge from past evaluations guides anomaly detector selection across processes

## 原始摘要

No single anomaly detector performs best across industrial processes, and rankings from past evaluations record which detector worked without indicating when it will work again. We show that past evaluations and the published literature can be converted into testable claims about which temporal patterns and relationships among variables favor particular detectors. Each claim is linked to its supporting evidence and the conditions under which it holds. On 213 cases from 16 industrial datasets, language model agents test these claims by evaluating at most five of 122 configurations per case, and revise them when measurements conflict. Experience accumulated across cases raised the top-five selection rate from 39.9% to 54.5% in all 10 folds, with a mean selection rank of 12.16, and the framework achieved the best mean rank among seven selectors on 50 nonindustrial cases without domain-specific knowledge. Detector-selection experience can thus be tested and revised, not merely stored.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文针对工业时间序列异常检测中“没有单一检测器在所有过程上最优”的困境，试图解决如何将过去评估记录和文献知识转化为可检验、可修正的适用性声明，从而指导新案例的检测器选择。传统元学习或自动选择方法只输出排名，不说明检测器在何种时序模式与变量关系条件下更优，也无法在新证据出现时撤回或修正判断。作者希望让LLM Agent在有限评估预算下，基于带证据链的条件性知识进行选择，并在测量冲突时修订知识，使检测器选择经验成为可测试、可演化的知识而非静态存储。

### Q2: 有哪些相关研究？

相关工作包括：1）工业异常检测方法库（如PCA、SFA、SSA、KMeansAD、Crossformer、Anomaly Transformer等）及基准研究（TSB-AD、mTSBench），表明检测器性能随数据集变化；2）元学习与算法选择（CBF、Meta-kNN、Meta-Regressor、IndMRec），它们从元特征预测性能或排名，但不显式存储适用条件；3）LLM Agent工作流（ReAct、Self-Refine、Reflexion、ExpeL、MLAgentBench、TimeAgent），支持工具调用、反思和经验复用，但尚未用于检测器选择知识的可检验化；4）知识库与RAG（RAPTOR层次检索、HuggingGPT），用于多粒度证据检索。本文与这些工作的关系是：将元学习排名与LLM Agent的反思/修订能力结合，构建三层可追溯知识库，把排名转化为带条件的可检验声明，并在跨案例中演化。

### Q3: 论文如何解决这个问题？

论文提出一个多Agent框架，包含四个核心组件：1）Feature2Semantic Agent：从滑动窗口提取143个元特征，利用BLS-RecMap和SHAP筛选关键特征，再通过规则与LLM将数值特征转为自然语言数据描述；2）三层知识库：L3存原始文献/报告，L2存案例知识、技术知识与反思知识，L1存模型画像，层间链接支持证据追溯；3）证据引导的迭代选择：Orchestrator协调四个工具（元特征分析、先验排名、评估验证、RAG），Evi-synthesis比较测量与证据，Action-plan决定下一步，每案例最多评估5个配置，基于开发集AUROC选择；4）知识反思与管理：Reflection Agent生成结构化报告，Management Agent将经验写入L2并更新L1模型画像，记录适用条件。当新案例测量与声明冲突时，Agent修订条件或推荐，形成“选择-修订”闭环。

### Q4: 论文做了哪些实验？

实验在16个工业数据集的213个案例上进行，候选库含22种方法、122个配置，每案例最多评估5个。10折交叉验证下，方法在所有折均优于最佳固定检测器，平均选择排名12.16（对比最强基线IndMRec 27.09、TimeCopilot 26.53），Top-5选择率从39.9%提升至54.5%。在50个非工业案例上，无需领域知识更新即取得最佳平均排名18.48和最高平均AUROC 0.794。消融实验显示移除先验排名、Feature2Semantic或知识库均降低五项指标；迭代推理1-5轮性能逐步提升但增益递减；在5个LLM骨干上均优于Prompt-only；跨数据集知识演化实验（PSM、TEP）表明案例经验在文献覆盖稀疏时补充作用更明显。

### Q5: 有什么可以进一步探索的点？

局限性包括：候选模型库和知识库规模有限，可扩展自动模型发现与细粒度能力画像；数据表征可加入更多运行与时间特征以支持上下文敏感选择；评估机制目前主要依赖AUROC，未来可纳入计算效率、检测延迟和鲁棒性等多准则；非工业基准上F1普遍偏低，阈值策略需改进；知识修订的自动化程度和冲突解决机制可进一步研究；跨领域经验迁移的边界条件（如文献覆盖度）需更系统刻画。

### Q6: 总结一下论文的主要内容

论文提出一个基于LLM Agent的工业时间序列异常检测器选择框架，将过去评估和文献转化为带证据链的可检验适用性声明。框架通过Feature2Semantic将时序元特征转为语义描述，利用三层可追溯知识库检索证据，并在有限评估预算下进行证据引导的迭代选择；案例完成后由反思与管理Agent将经验写入知识库，实现知识演化。在213个工业案例上，方法平均排名12.16，Top-5选择率54.5%，显著优于六种基线；在50个非工业案例上无需领域适配即取得最佳平均排名和AUROC。实验表明检测器选择经验可以被测试、修订和跨过程迁移，而非仅存储排名。
