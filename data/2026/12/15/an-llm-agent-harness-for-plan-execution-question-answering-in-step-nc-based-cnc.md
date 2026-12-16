---
title: "An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining"
authors:
  - "Mingkang Zhang"
  - "Wenlei Xiao"
  - "Songyuan Xue"
date: "2026-12-15"
arxiv_id: "2612.24264"
arxiv_url: "https://arxiv.org/abs/2612.24264"
pdf_url: "https://arxiv.org/pdf/2612.24264v1"
categories:
  - "cs.CE"
  - "cs.AI"
tags:
  - "LLM Agent"
  - "Tool Calling"
  - "Evidence Routing"
  - "Plan-Execution QA"
  - "CNC Machining"
  - "Industrial Time Series"
  - "Semantic Layer"
  - "Verifier"
  - "Abstention"
  - "STEP-NC"
  - "Conversational Monitoring"
  - "LLM Harness"
relevance_score: 7.5
---

# An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining

## 原始摘要

Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what was planned for it, and how execution compared with the plan. This paper presents a large language model (LLM) agent harness for plan-execution question answering in STEP-NC-based CNC machining. The harness is the program around the LLM. It processes and checks the data, while the model only interprets the question and writes the answer. The harness links the STEP-NC plan and the execution data through the workingstep. It gives the agent typed query tools that return evidence, reports data availability and checks the numbers in each answer. We evaluated it on 1245 automatically scored questions over 24 machining tasks from four production machine tools with different CNC systems. The harness answered 97.5% correctly, against 27.1% for a re-implemented CNC-Talks baseline. With the same execution data, it already reached 40.4%, mainly on abstention and out-of-scope questions. Accuracy on questions about workingsteps, the plan and plan deviations rose from at most 13% for the baseline to above 95%. Ablations show that unit normalisation in the semantic layer is essential. In stress tests, asking the model to revise unsupported numbers did not remove them. The gains hold across five LLMs from three vendors, which all exceed 92%. Thus, the harness connects conversational monitoring with the machining plan.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决STEP-NC数控加工中“计划—执行”联合问答的问题。研究背景是：CNC机床虽能实时采集主轴转速、进给、轴位置等时间戳执行数据，但操作员难以直接使用，现有对话式监控系统（如CNC-Talks）仅基于执行数据，无法回答“当前运行哪个工步、该工步计划是什么、执行与计划偏差如何”等问题；同时计划数据与执行数据普遍未建立关联，G代码不含工步信息，STEP-NC虽以工步组织特征、刀具与工艺参数，却尚不支持自然语言查询。现有方法的不足在于：直接让LLM连接数据会编造内容、需自行完成计划表与执行表的连接及单位换算（如m/s与mm/min）、无法判断数据缺失而难以可靠弃答、且模型自我校验不可靠。因此本文核心问题是：如何构建一个LLM智能体harness，在模型之外以程序完成数据处理与校验，通过工步语义层连接计划与执行数据，提供带证据的类型化查询工具并检查答案中的数值，从而实现可靠的计划—执行问答。

### Q2: 有哪些相关研究？

相关研究可分为三类。方法类：CNC-Talks 用三个智能体分别识别问题、写 SQL、组织答案，基于 MTConnect 执行信号，无加工计划数据；Chat with MES 用 LLM 智能体替代 MES 界面，55 条请求正确率 80%；Liu 等将 LLM 与故障知识图谱结合用于 CNC 故障诊断；RAG 与 text-to-SQL 路线依赖文本检索或 SQL 自纠，难以处理时序与表格数据的过滤、聚合和连接。应用与数据集成类：数字线程工作（Hedberg 生命周期框架、Bernstein 上下文增强、Helu 计划-制造数据关联）及 NIST 实验尝试连接设计、制造与检测数据，但需人工介入；Tiwari 等将机床数据投影到刀具路径，仅做几何对齐而非特征、刀具与计划工艺对齐；STEP-NC 方向（Xu 综述、原型链、Xiao 的边云系统按 workingstep 标注数据、MetaFactory 动态数据结构）使工步级数据可用，但不支持自然语言查询。评测类：现有工作多为概念验证，CNC-Talks 仅 9 题人工评分，缺乏可复现的自动评分基准。本文区别在于：以 harness 连接 STEP-NC 计划与执行数据，提供带证据的类型化查询工具、数据可用性报告与答案数值校验，并在 1245 题自动评分基准上评测，填补了计划-执行问答与可复现评测的空白。

### Q3: 论文如何解决这个问题？

该论文提出一个围绕LLM的“harness”框架，将数据处理与校验放在LLM之外，模型只负责理解问题与撰写答案。整体架构分四层：数据层读取STEP-NC计划（MAR包中的ISO 14649工艺文件）与执行数据（每100ms采样的CNC信号、刀具与事件记录）；语义层以workingstep为键将计划与执行数据连接，并做单位归一化（如进给m/s转mm/min、转速r/s转rpm），同时剥离步骤名后缀得到工艺类别；工具层提供类型化查询工具（如step_at_time、plan_vs_execution、provenance、data_availability等），每个结果附带证据来源与四级证据等级（Plan、Measured、Derived、Platform record）；检查层执行三项校验：数据可用性检查（缺失时返回“unavailable”并触发弃答）、数值证据检查（提取答案中每个数字并在工具结果中比对，允许1.1%相对误差与单位换算，不支持的数字退回一次要求模型补查或删除）、以及最多12轮工具调用的限制。智能体采用ReAct式交替选择工具与读取结果，系统提示规定事实与数字必须来自工具、缺失数据须声明、答案须注明步骤与时间范围、无关问题声明超出范围。创新点在于面向加工领域的语义层设计（以workingstep对齐计划与执行、计划单位预转换）以及“代码检测问题、模型仅负责修订”的双重防伪造机制；消融显示语义层单位归一化至关重要，且让模型自行修正无依据数字并不可靠。

### Q4: 论文做了哪些实验？

实验在24个加工任务（来自4台不同CNC系统的生产机床，共580个计划工步、388个执行工步、1013.5分钟加工、约1460万信号样本）上构建1245道自动评分问题，涵盖8类（A概览、B时间窗信号、C生产追踪、D计划查询、E工步执行、F计划与执行对比、G溯源与拒答、O域外）。对比方法为重新实现的CNC-Talks三智能体基线。设置三种数据条件：C0仅执行数据、C1加工步标签、C2加入STEP-NC计划，主模型qwen-plus，温度0。主要结果：C2总体准确率97.5%（三次运行97.5/97.3/97.8%），基线27.1%，同数据C0为40.4%；C至F类由C0的≤14.0%升至C2的95.6%–99.7%。消融显示单位归一化最关键：工具返回原始单位时计划查询从95.6%降至77.7%，总体94.2%。跨模型测试中5个LLM（qwen-flash/plus/max、deepseek-chat、glm-4.5）在C2均超92%（92.5%–99.1%），提升65.3–72.6点。压力测试24题显示证据检查未能阻止弱模型编造数值（qwen-flash无检查22.2% vs 有检查13.9%）。改写鲁棒性测试中qwen-plus稳健，qwen-flash不稳健。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有四。其一，校验层作用有限：数值证据检查在完整工具结果下几乎不触发，字段级检查虽能标出96%的编造值，但模型在被告知数值无依据后仍不修正，说明"让模型自我修订"不可靠，未来应研究确定性执行策略（删除数值、强制弃答）及更细粒度的语义级证据绑定。其二，失败模式集中在语义理解而非数据：计划与执行混淆29次、概念混淆12次、误读结果32次，可通过扩展工具返回结构化判定字段（如顺序一致性、工具更换次数）与概念本体约束来缓解。其三，鲁棒性不足：qwen-flash对改写敏感，且循环程序、重复事件日志导致计数错误，需探索查询意图规范化与事件去重机制。其四，评测仅覆盖四台机床、单一语言与自动评分问题，未来可扩展到多语言、开放域追问、跨任务迁移，并研究小模型边缘部署下的延迟—准确率权衡与长程多轮对话中的状态一致性。

### Q6: 总结一下论文的主要内容

本文针对STEP-NC数控加工中计划数据与执行数据割裂、现有对话式监控系统无法回答工序级问题（如当前运行工序、计划内容及执行偏差）的难题，提出一种LLM智能体框架（harness）。其核心思路是将数据处理与校验交由模型外的程序完成，模型仅负责理解问题与撰写答案。方法上，构建以workingstep为键的语义层，关联STEP-NC计划与执行数据，并提供返回证据的类型化查询工具，同时检查数据可用性并核验答案中的数值。在四台不同数控系统的24个加工任务、1245道自动评分问题上评估，框架准确率达97.5%，远超重实现的CNC-Talks基线（27.1%）；工序、计划及计划偏差类问题准确率从基线最高13%提升至95%以上。消融实验表明语义层单位归一化至关重要，且增益在五个LLM上均超过92%，证明该框架有效打通了对话式监控与加工计划。
