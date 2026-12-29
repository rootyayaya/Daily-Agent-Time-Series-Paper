---
title: "CLEAR: Contextual Learning based Explanations for Anomaly Reasoning"
authors:
  - "Vikash Sharma"
  - "Mayank Jauhari"
  - "Vipul Joshi"
  - "Anurag Tripathi"
  - "Amir Raza"
date: "2026-12-26"
arxiv_id: "2612.42518"
arxiv_url: "https://arxiv.org/abs/2612.42518"
pdf_url: "https://arxiv.org/pdf/2612.42518v1"
categories:
  - "cs.LG"
tags:
  - "可解释异常检测"
  - "LLM解释生成"
  - "对比学习"
  - "人类反馈微调"
  - "金融发票异常"
  - "模型无关框架"
  - "上下文语义解释"
relevance_score: 7.5
---

# CLEAR: Contextual Learning based Explanations for Anomaly Reasoning

## 原始摘要

Erroneous or fraudulent invoices present significant risks to financial operations in online marketplaces, and anomaly detection offers a better solution to mitigate those risks. Despite advances in machine learning-based anomaly detection, the black-box nature of these models limits their adoption in Finance, where manual review is required. Human investigators often struggle to review numerous flagged invoices due to the absence of clear, contextual explanations, resulting in only 40% of true defects being detected by investigator. We propose CLEAR, a multi stage model-agnostic framework that combines contrastive learning and large language models (LLMs) to generate context-rich, human-readable explanations. CLEAR projects anomalous examples into a latent space to find semantically similar, non-anomalous counterparts and identifying key distinguishing features using localized interpretable models. These features are passed to a context-aware LLM fine-tuned with historical investigator feedback to generate concise summaries, improving investigation efficiency from 40% to 50% and enabling estimated substantial annual savings while providing interpretability through real-case comparisons and contextual semantics.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决金融领域发票异常检测中机器学习模型可解释性不足的问题。研究背景是：大型企业每年处理数亿张发票，其中错误或欺诈发票带来巨大财务风险，企业虽已部署深度学习等ML模型主动标记可疑发票，但金融合规要求禁止仅凭模型预测自动取消发票，每张被标记发票都必须由人工调查员审核并给出理由。现有方法的不足在于：SHAP、LIME等传统模型无关解释技术假设特征独立，依赖输入空间的合成扰动，可能违反数据流形，生成数学上合理但语义无效的解释；其输出通常只是原始特征名上的非结构化重要性分数，缺乏语义丰富性和叙事基础，调查员面对“feature_132使风险增加0.18”之类的信息难以获得可操作洞察。这导致被标记发票中仅40%的真实缺陷被调查员正确识别，其余60%因缺乏解释和可操作洞察而被遗漏，形成严重的运营瓶颈。本文的核心问题是：如何在不修改底层预测架构的前提下，为任意异常检测模型生成上下文丰富、人类可读、语义有效且可审计的解释，以弥合机器学习预测与人工决策之间的鸿沟，提升调查员审核效率。

### Q2: 有哪些相关研究？

相关研究主要分为四类。方法类方面，传统可解释模型如逻辑回归和决策树虽透明但难以捕捉复杂模式；SHAP用于解释自编码器重构误差，LIME采用局部代理模型，Anchors提供高精度if-then规则，但这些方法依赖合成扰动且忽略上下文或时序依赖。基于嵌入检索的解释方面，Dang和Nguyen利用图嵌入检索相似欺诈案例，但可能遗漏交易细节。对比学习方面，Zhang等人证明对比学习可提升欺诈检测中正常与异常样本的分离能力，但需谨慎采样且面临类别不平衡问题。LLM解释生成方面，Park将异常分数转化为自然语言叙述，但存在幻觉、数据 grounding 弱和审计困难等挑战。本文CLEAR与上述工作的区别在于：结合对比嵌入、局部可解释模型和领域适配LLM，生成基于真实数据、可审计且符合监管要求的上下文解释，避免合成扰动，并通过提示控制将幻觉风险降至最低。

### Q3: 论文如何解决这个问题？

CLEAR采用四阶段串行架构，以模型无关的后验可解释性框架叠加在任意异常检测模型之上。第一阶段，在历史数据上训练异常检测器Mc为新输入分配异常分数；由于高维表格数据上传统距离检索判别力差，另训练一个基于对比学习的嵌入模型Me来捕捉语义与上下文模式，并将所有正常样本编码进稠密嵌入空间作为检索语料库。第二阶段，对每个被Mc标记为异常的样本，用Me生成其嵌入并通过近似K近邻搜索检索出top-K个最相似的正常案例，构成语义和行为上有依据的对照同伴组，用于对比推理。第三阶段，利用这K个邻居与异常样本训练局部代理模型（如随机森林）来近似Mc的局部决策边界，从中提取区分异常与同伴组的top-N判别性特征。第四阶段，领域适配的LLM结合提取的N个特征与上下文邻居，生成结构化自然语言解释；该LLM经历史调查员反馈微调，具备领域知识与特征间上下文理解能力，确保解释有据可依、便于审计且与模型行为语义一致。创新点在于：用对比学习嵌入替代高维距离检索以提升语义相似性检索质量；以局部代理模型提取可解释判别特征实现对比式归因；将检索到的正常同伴案例与判别特征共同输入经反馈微调的LLM，生成上下文丰富、人类可读的解释，从而将调查员缺陷检出率从40%提升至50%，并通过真实案例对比与上下文语义提供可解释性。

### Q4: 论文做了哪些实验？

论文在包含六百万条结构化商业发票的专有数据集上评估CLEAR框架，该数据集提取了210个衍生特征用于异常检测。实验设置包括：深度学习分类器作为异常检测器、SCARF对比学习嵌入模型、K=200的近似KNN邻居检索、随机森林局部代理模型选取前N=5个关键特征，以及基于5万条标注发票微调的Gemma-7b生成解释。对比方法为SHAP+LLM和LIME+LLM。主要结果包括三方面：反事实响应性测试在1000条随机发票上进行，CLEAR达93.0%，较SHAP+LLM（76.0%）和LIME+LLM（68.0%）分别相对提升22.4%和36.8%；对齐分数用Jaccard指数衡量，CLEAR为0.71，较SHAP+LLM（0.58）和LIME+LLM（0.49）分别相对提升22.4%和44.9%；A/B测试显示调查员效率从基线40.2%提升至50.1%，相对提升25%，统计显著（p=0.02），SHAP+LLM和LIME+LLM分别为44.3%和42.9%。

### Q5: 有什么可以进一步探索的点？

论文的局限性主要体现在：CLEAR目前仅在发票异常这一相对同质的场景中验证，对比样本的检索依赖潜在空间中语义相似度的度量，若异常模式稀有或跨域分布差异大，检索到的“正常对照”可能缺乏代表性，导致解释失真；此外，框架多阶段串联（对比学习、局部可解释模型、LLM生成），误差会逐级累积，且LLM微调依赖历史调查员反馈，存在反馈偏差与标注成本问题。未来可探索的方向包括：一是将CLEAR扩展到异构数据集与多模态场景（如文本、表格、图像混合的金融单据），设计领域自适应的对比样本检索策略；二是引入不确定性量化与解释置信度评估，让调查员了解解释的可靠程度；三是构建人机协同的闭环反馈机制，将调查员的采纳/否决行为在线更新到LLM与检索模块，缓解反馈偏差；四是探索轻量化本地模型替代LLM以降低部署成本与隐私风险，并系统评估解释质量对检测率提升的因果贡献。

### Q6: 总结一下论文的主要内容

论文针对金融场景中异常发票检测模型缺乏可解释性、人工审核效率低（仅识别40%真实缺陷）的问题，提出CLEAR框架。该方法是一个模型无关的多阶段事后解释框架：首先用对比学习训练嵌入模型，将异常样本投影到潜在空间并检索语义相似的历史正常样本作为对照；再用局部代理模型识别区分异常与正常样本的关键特征；最后将特征与上下文邻居输入经调查员反馈微调的LLM，生成简洁、可读、符合领域语义的解释。实验表明，CLEAR在反事实响应性上较SHAP+LLM和LIME+LLM分别提升22.4%和36.8%，对齐分数提升22.4%和44.9%；A/B测试显示调查员效率显著提升25%（从40.2%到50.1%），并带来可观年度节省。其意义在于以真实案例对比替代合成扰动，弥合模型性能与人类决策之间的鸿沟，推动可信AI在金融领域的落地。
