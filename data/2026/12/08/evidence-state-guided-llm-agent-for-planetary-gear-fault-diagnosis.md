---
title: "Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis"
authors:
  - "Shunan Luo"
  - "Wanqiang Liu"
  - "Yinbo Wang"
  - "He Dai"
  - "Xinhua Long"
date: "2026-12-08"
arxiv_id: "2612.13230"
arxiv_url: "https://arxiv.org/abs/2612.13230"
pdf_url: "https://arxiv.org/pdf/2612.13230v1"
github_url: "https://github.com/AnziiLuo/PlanetGearDiag-Agent"
categories:
  - "cs.AI"
tags:
  - "LLM Agent"
  - "工业故障诊断"
  - "证据状态"
  - "工具调用"
  - "可追溯报告"
  - "行星齿轮箱"
  - "振动分析"
relevance_score: 8.5
---

# Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis

## 原始摘要

Planetary-gear fault diagnosis requires multiple signal-processing tools and physical interpretation to relate complex vibration features to gear kinematics and fault mechanisms. Such investigations typically depend on experts to select analyses and integrate their results into diagnostic judgments. This study develops an evidence-state-guided large language model (LLM) agent to coordinate this process. Following deterministic initialization, the LLM selects further examinations, interprets numerical results, and revises diagnostic hypotheses using accumulated evidence. The framework combines diagnostic context construction, controlled tool execution, and evidence-grounded hypothesis assessment. An evolving evidence state retains physical references, analytical observations, and their links to candidate hypotheses, guiding subsequent decisions and making diagnostic conclusions traceable. A recorded session demonstrates the workflow from initial signal examination to report generation. A process assessment of four LLM configurations across five diagnostic cases shows how the agents extend analyses, inspect frequency components, and adapt actions to tool feedback. Targeted inspections recover weak components omitted from broader summaries, whereas planning and adaptation to tool feedback prove more consistent than the interpretation of method boundaries and the use of counterevidence. These results demonstrate the feasibility of LLM-organized signal analysis and evidence synthesis for planetary-gear fault diagnosis, while highlighting the need for greater consistency between numerical evidence and diagnostic interpretation. Code and representative investigation reports are available at https://github.com/AnziiLuo/PlanetGearDiag-Agent.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

论文针对行星齿轮箱故障诊断中振动信号复杂、多分析工具协同困难、诊断过程依赖专家经验且难以追溯的问题，提出一种证据状态引导的LLM智能体框架。传统方法需要专家选择信号处理工具、解释数值结果并结合齿轮运动学与故障机理进行综合判断，而基于学习的分类模型虽能输出故障标签，却缺乏与物理观测的明确联系，可解释性不足。论文旨在让LLM智能体协调多种信号分析工具，在确定性初始化后自主选择后续检查、解释数值结果、基于累积证据修订诊断假设，并生成带有可追溯证据链的诊断报告。核心挑战包括：如何在有限上下文内保留大量数值细节、如何将分析请求转化为满足前置条件的工具调用、以及如何处理重叠证据和竞争性假设的评估。

### Q2: 有哪些相关研究？

相关工作主要分为三类。第一类是行星齿轮箱振动诊断的信号处理方法，如Inalpolat和Kahraman研究行星轮布置与相位对调制边带的影响，Feng和Zuo建模齿轮损伤的幅频调制，Duan等研究谱相关解调，Guo等研究振动分离、同步平均和窄带解调。第二类是基于学习的故障诊断，如Shi等开发双向卷积LSTM从振动和转速数据中学习时空特征进行故障识别与定位，但这类方法通常缺乏可解释性。第三类是LLM在故障诊断中的初步探索，如Qaid等将振动频谱编码为文本进行分类和解释分析，Lee等研究统计摘要、LLM系统架构和上下文长度对诊断的影响并指出重复诊断周期的局限，Predictive Maintenance MCP将LLM交互与确定性振动分析工具及持久执行记录连接。本文在此基础上，进一步研究LLM智能体如何协调信号处理工具与物理解释，并引入证据状态机制实现可追溯的诊断推理。

### Q3: 论文如何解决这个问题？

论文提出证据状态引导的LLM智能体框架，包含三个核心机制。第一，诊断上下文构建：控制器在每次决策前从物理上下文、证据记录和假设状态确定性地重建诊断摘要，仅展示选定的分析观测、排名前三的假设及其支持指数和置信标签；完整输入由固定系统指令、冻结的初始化快照、累积交互历史和动态尾部组成，动态尾部包含当前摘要、剩余预算和条件指导。证据查找和频谱检查两种检索操作允许智能体访问存储的数值细节而不重复分析。第二，受控诊断执行：LLM提出动作及理由，控制器解析参数、检查方法前置条件（如包络分析频带有效性、阶次分析所需相位数据），决定是否派发；执行记录保留实际使用的参数和结果，失败或部分成功提供结构化反馈指导后续决策。第三，基于证据的假设评估：确定性归因规则将观测链接到候选假设，通过分组去重、相关调制贡献递减和上限限制避免重叠证据的重复支持；支持指数由先验、正支持、矛盾惩罚、缺失检查惩罚和跨方法一致性奖励计算，并经过饱和函数和有界LLM调整；最终化检查要求排名边际不足时声明区分性证据或明确保留歧义，并检查局部故障怀疑和组件定位覆盖。

### Q4: 论文做了哪些实验？

论文通过一个记录诊断会话和过程评估两部分验证框架。记录会话使用GPT-6配置处理1800 rpm太阳轮转速下的振动记录（单通道20 kHz采样120秒，无转速计），控制器允许40步决策。确定性初始化建立物理参考和基线观测，包括625-703 Hz包络分析结果和7200-7700 Hz频带冲击性。前三个决策检查状态、记录发现并查阅方法，第四步请求7200-7700 Hz包络分析，控制器解析参数、执行带通滤波和希尔伯特包络提取，并按默认频带扩展规则同时执行625-703 Hz伴随频带，产生两个数值调用和三个证据记录，更新假设状态后进入下一步决策。过程评估使用四种LLM配置在五个诊断案例上运行，分析智能体如何扩展分析、检查频率成分并适应工具反馈。结果显示针对性检查能恢复宽泛摘要遗漏的弱成分，规划和适应工具反馈比方法边界解释和反证据使用更一致，同时指出数值证据与诊断解释之间需要更高一致性。

### Q5: 有什么可以进一步探索的点？

论文的局限性包括：数值设置（如调整上限、置信阈值、排名边际阈值）为固定启发式选择而非统计校准；支持指数是操作性的而非后验故障概率；最终化检查仅验证证据声明存在，不验证其区分价值；LLM调整可能引入与数值证据不一致的解释。未来方向包括：将启发式参数替换为基于数据的校准方法；增强反证据的识别和使用一致性；引入更严格的证据验证机制（如自动检查声明证据的实际区分能力）；扩展到更多故障类型和工况；与领域知识库更深度集成以支持方法边界解释；探索多智能体协作或自进化技能机制以提升诊断流程的稳定性和可迁移性。

### Q6: 总结一下论文的主要内容

论文提出一种证据状态引导的LLM智能体框架，用于行星齿轮箱故障诊断。框架通过确定性初始化建立物理参考和基线观测，随后LLM在迭代调查中选择分析工具、解释数值结果并修订诊断假设。证据状态持续保留物理参考、分析观测及其与候选假设的链接，指导后续决策并使诊断结论可追溯。控制器负责参数解析、前置条件检查和执行记录，基于证据的假设评估结合确定性归因规则与有界LLM调整，最终化检查确保竞争假设的歧义得到明确处理。记录会话展示了从初始信号检查到报告生成的完整工作流，过程评估表明智能体能有效扩展分析并适应工具反馈，但也揭示了数值证据与诊断解释之间需要更高一致性。该工作证明了LLM组织信号分析和证据综合用于行星齿轮故障诊断的可行性。
