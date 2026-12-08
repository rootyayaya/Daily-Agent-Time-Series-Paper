---
title: "QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance"
authors:
  - "Deying Song"
  - "Xueying Ding"
date: "2026-12-05"
arxiv_id: "2612.08834"
arxiv_url: "https://arxiv.org/abs/2612.08834"
pdf_url: "https://arxiv.org/pdf/2612.08834v1"
categories:
  - "cs.LG"
  - "cs.AI"
tags:
  - "multi-agent"
  - "claim verification"
  - "time-indexed data"
  - "quantitative finance"
  - "replication"
  - "role separation"
  - "temporal leakage"
  - "auditable workflow"
  - "LLM agent"
  - "empirical validation"
relevance_score: 7.5
---

# QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance

## 原始摘要

Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspecified methods, temporal leakage, omitted domain frictions, and mismatched dataset scopes let error-free scripts yield invalid verdicts. The challenge is particularly exemplified in quantitative finance. In this work, we build QuantCrew, a three-role agentic system with role-specific skills, inter-agent gates, and finance-specific safeguards for auditable paper-to-code replication of published quantitative-finance studies. On QPaperBench, our five-study benchmark spanning online portfolio selection, factor asset pricing, and stock-movement prediction with alternative data, QuantCrew reconstructs primary results, surfaces empirical failures, and withholds unsupported verdicts whenever sample dates, protocols, or data scopes diverge. On Cover's Universal Portfolios, workflow ablations and a single-agent baseline show that reliable replication depends on independent role separation, bidirectional protocol clarification, runtime-feedback repair, explicit safeguards, and sufficient compute and reasoning headroom. Together, these results show that role-separated verification makes AI-assisted empirical research more reliable and auditable, informing the design of multi-agent systems for data-science automation.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于数据密集型科学（尤其是量化金融）中的“论文到代码”实证复现与结论核验问题。研究背景是：已发表的实证结论在复现、多重检验校正或发表后评估中经常被削弱，且错误具有不对称代价——在量化金融中，假阳性会误导建模与资金配置，而不确定的检查则浪费算力与分析师时间。现有方法的不足体现在三方面：通用多智能体编排器以任务完成为成功标准，而非可验证的分析与溯源记录；科学助手能生成可运行脚本，却缺少基于原文的规则和独立测试判据；金融智能体平台虽连接市场数据，但审计揭示其存在前视泄漏、幸存者偏差、遗漏交易摩擦和未经验证的叙述等问题。更关键的是，在时间索引数据上，即使脚本无报错，也可能违反论文设定或泄漏未来信息。核心困难包括：方法描述不充分导致关键选择被静默臆造；时间与经济有效性要求时点信息集、时序切分和交易成本核算；不同研究设计（因子定价、在线组合选择、文本加价格预测）与数据范围差异大，需要智能体在规格或数据不匹配时拒绝给出未经验证的结论。因此，本文要解决的核心问题是：构建一个具备角色分离、双向协议澄清、运行时反馈修复和金融专用防护机制的多智能体系统，在固定数据集上可审计地复现异构量化金融研究，并核验其结论，在证据不足时主动保留判断。

### Q2: 有哪些相关研究？

本文的相关研究可分为三类。方法类方面，AutoGen、MetaGPT、ChatDev、LangGraph 建立了对话协调、角色分工与状态图控制，后续工作用多智能体强化学习训练协作策略并联合演化编排图与提示；DOVA、WebSwarm、HearthNet 等将角色分离用于研究与边缘协同。但这些系统把代码生成与实证验证耦合在一起，而 QuantCrew 将读论文（QuantReader）、写代码（QuantCoder）与独立测试（QuantBench）分离，以锁定记录、有界反馈和沙箱执行串联。应用类方面，FinGPT、FinNLP、FinRobot 提供领域模型与市场数据工具，多智能体系统被用于交易团队、因子投资与商品 ETF 构建，MadEvolve、TaxAgent 等分别演化交易规则与模拟财政政策；但市场仿真显示 LLM 交易者可能引发投机与内生不稳定，审计也记录了前视泄漏、幸存者偏差、遗漏交易摩擦等问题。QuantCrew 不生成交易信号，而是通过时间截断、前视探针、漂移持仓交易成本与范围核验的声明账本验证已发表研究。评测类方面，SciCode 揭示推理与可运行代码的差距，PaperBench 用分层评分卡评测机器学习论文复现，但缺少时间泄漏探针与数据范围不匹配时的弃权机制；QPaperBench 则同时评测复现保真度与审计记录。

### Q3: 论文如何解决这个问题？

QuantCrew采用三角色多智能体架构来解决量化金融论文复现中的可靠性问题。其核心思路是将复现过程拆分为三个必须独立判断的环节——论文规定了什么、如何编码实现、结果是否验证了声明，并分别交由QuantReader、QuantCoder和QuantBench三个角色承担，从而避免单一控制器在阅读、编码、测试间共享上下文所导致的规范漂移、自评偏差和目标泄漏。

整体框架由中央控制器按固定顺序编排，智能体之间传递锁定的结构化记录而非开放式对话。关键设计包括：一是角色分离与技能路由，每个角色配备专属任务与领域技能（如Reader的red_flag_scan、Coder的protocol_resolution、Bench的robustness_auditor），而非简单增加智能体数量；二是双向协议澄清与门控机制，当论文省略实现细节时，Coder须提出显式选择，Bench逐一审批后方可由Reader锁定规范，未解决缺口直接终止运行；三是独立测试先行，Bench在编码前依据论文来源编写验收测试，并设有修订与重试上限；四是运行时反馈的有界修复，执行暴露数值偏差时允许有限次修复，全部实验通过才算完成，否则在运行清单中记录未解决问题与部分发现。

在金融领域专项防护上，QuantBench实施三项检查：数据加载器应用声明的时间截断并隐藏留出标签；通过扰动未来观测检验前视偏差，并从市场漂移持仓重算换手率以核验毛收益、成本与净财富；比较发表数值前校验样本、方法与指标是否匹配，近似匹配标记为代理，不匹配的声明不予评估。消融实验表明，可靠复现依赖于角色独立分离、双向协议澄清、运行时反馈修复、显式防护以及充足的计算与推理余量。

### Q4: 论文做了哪些实验？

论文在自建的QPaperBench基准上开展实验，该基准包含五项量化金融研究：在线投资组合选择（Cover Universal Portfolios、PAMR、OLMAR）、因子资产定价（Fama–French五因子）和基于另类数据的股票走势预测（StockNet）。QuantCrew在冻结本地数据上完成五次全系统复现，共消耗1.8637亿token、816次模型调用，通过940项金融专项检查中的869项（92.4%）以及全部329项通用代码检查。五项研究未加权平均得分73.48%，分别为StockNet 85.71%、Universal Portfolios 79.13%、OLMAR 77.60%、PAMR 67.81%、Fama–French 57.16%。关键复现结果包括：Universal Portfolios在NYSE(O)上达到初始财富27.0552倍，双股票校验相对误差2.24×10⁻¹⁴；PAMR达5.1384×10¹⁵（原文5.14×10¹⁵）；Fama–French将32个组合606个月的月均绝对alpha从0.1774%降至0.1214%（原文0.182%至0.103%）。此外，论文在Universal Portfolios上进行六项单因素消融和单智能体基线对比：单智能体基线得分降至31.43%，关闭协议澄清或遮蔽运行时反馈修复同样为31.43%，而削减算力、放宽保障、减少顺序推理三项消融仅得2.00–2.43%，均在早期门控处中止。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在三方面：其一，QPaperBench仅覆盖五项研究、三大金融子领域，基准规模有限，结论的泛化性有待在更广的资产类别与市场（如衍生品、高频、跨市场）上验证；其二，系统依赖论文文本与数据的可得性，对数据私有、描述模糊或含大量图表公式的论文，规格锁定与复现可能失效；其三，消融显示语义审查几乎可省，说明当前验证仍偏重可执行测试，对方法学合理性的深层语义审计不足。未来可探索：构建更大规模、跨学科的复现基准；引入检索增强与外部数据溯源以处理数据缺失；将时间泄漏、交易成本等金融防护抽象为可迁移的通用时序防护规则，推广至其他时间索引数据领域；并研究多智能体角色分离与计算预算间的权衡，设计自适应门控以降低算力开销。

### Q6: 总结一下论文的主要内容

论文关注数据密集型科学中实证结论复现困难的问题，尤其量化金融领域：方法描述不清、时间泄漏、忽略交易摩擦和数据范围不一致，会使无报错代码得出无效结论，而LLM智能体往往重任务完成、轻证据可靠性。为此作者提出QuantCrew，一个三角色智能体系统：QuantReader基于论文原文锁定规范，QuantCoder生成模块化实现，QuantBench执行编码前验收测试、前视偏差与交易成本检查，并在样本日期、协议或数据范围不符时拒绝给出结论。在覆盖在线组合选择、因子资产定价和另类数据股价预测五个研究的QPaperBench上，系统能重建主要结果并暴露实证失败。消融与单智能体基线表明，可靠复现依赖角色分离、双向协议澄清、运行时反馈修复和显式防护，为可审计的AI辅助实证研究提供设计依据。
