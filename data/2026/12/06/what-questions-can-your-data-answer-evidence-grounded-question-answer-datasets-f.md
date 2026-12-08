---
title: "What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records"
authors:
  - "Ashraf Abdul-Muumin"
  - "Himanshu Tripathi"
  - "Aniruddha Chattopadhyay"
  - "Md Erfan"
  - "Ahmed Ryan"
  - "Yuxin Zi"
  - "Baaba-Yakuub Abdul-Muumin"
  - "Noorbakhsh Amiri Golilarz"
  - "Md Rayhanur Rahman"
  - "Kaushik Roy"
date: "2026-12-06"
arxiv_id: "2612.10029"
arxiv_url: "https://arxiv.org/abs/2612.10029"
pdf_url: "https://arxiv.org/pdf/2612.10029v1"
github_url: "https://github.com/chirix33/traceforge"
categories:
  - "cs.CL"
  - "cs.AI"
tags:
  - "时序问答数据集"
  - "证据溯源"
  - "过程记录"
  - "事件日志"
  - "可验证问答"
  - "人类审核"
  - "时间推理"
  - "LLM评估"
  - "工业传感器解释"
relevance_score: 6.5
---

# What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records

## 原始摘要

Researchers evaluating temporal reasoning in language models build benchmarks from simulations, system logs, and reports - process records, yet often lack clarity on what insights can be derived from such data. Specifically, there is lack of clarity on the types of questions that the underlying records can verify or contain enough context to answer. We introduce TraceForge, a python library and web application for building and auditing verifiable question-answer sets anchored around events in process record data. TraceForge drafts a compact plan for reading a variety of data files. Deterministic code executes the relevant event data extraction while recording exact evidence sources. Rule-based checks then evaluate which of five question types each record supports - Direct, Predictive, Counterfactual, Explanatory, and Clarification. TraceForge routes all the steps through human review stages before finally crafting the question and answer sets. We demonstrate TraceForge on process records from four domains - Cyber threat intelligence reports, Unitree H2 humanoid robot event logs, MuJoCo simulation trajectories, and healthcare records from simulated type 1 diabetes patients. We provide comprehensive domain expert acceptance analysis across acceptance, rejection, evidence validity, and reasons for acceptance or rejection across different model families and experimental settings. We release the code, documentation, question answer sets, and human review results.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文关注的是过程记录数据（如仿真轨迹、系统日志、报告等）中“数据究竟能回答哪些问题”这一被忽视的前提性问题。研究背景在于，大量真实世界数据以过程记录形式存在，研究者常用这类数据构建语言模型时序推理基准，但往往并不清楚底层记录能够验证或包含足够上下文来回答哪些类型的问题。现有方法的不足体现在两方面：一是缺乏对可回答问题类型的系统界定，基准构建常脱离证据支撑；二是人工梳理数据可回答范围既耗时又易受疲劳等人为因素影响，难以全面且可验证地完成。本文要解决的核心问题是：如何以可验证证据为锚点，自动且可审计地生成过程记录问答集。为此作者提出 TraceForge，通过模型生成读取计划、确定性代码抽取事件并记录精确证据来源、基于规则判定记录支持的五类问题（直接、预测、反事实、解释、澄清），并在各阶段引入人工或领域专家审核，从而明确并验证过程记录数据能够回答的问题范围。

### Q2: 有哪些相关研究？

相关研究主要分为三类。第一类是标注工具，如brat、INCEpTION、doccano、Label Studio和POTATO，它们支持对已知格式（多为文本）进行人工标注，并可由模型给出候选标签。TraceForge的区别在于起点更早：先推断未见文件的布局，输出的是带答案的问题而非片段标签。第二类是用代码和评审构建问题集的工作。语言模型可低成本标注数据并生成训练集；与TraceForge最接近的是用代码构建问题的系统，如SimPhysQA（本文物理数据来源）针对固定布局和模式的物理仿真生成问题，TS-Skill的SKEvol生成时间序列问题、用元数据和代码构建答案、对照信号验证并由人工筛选。这类系统面向布局和问题类型预先固定的窄领域基准，而TraceForge从未见文件出发，先判定过程记录实际支持哪类问题，并给出拒绝理由和来源证据，再生成QA对。第三类是数据读取与记录工作，读取计划类似RML等数据映射语言，但由模型起草、用户批准；相比逐文档模型阅读更省成本，相比模型写抽取代码更准确，且以确定性代码运行、保持人类可读，每个包还附带数据表。总体而言，TraceForge在支持时间序列与事件日志、读取新布局、检查问题类型支持度以及隐藏答案等方面均优于上述工具。

### Q3: 论文如何解决这个问题？

TraceForge 的核心思路是将“问题生成”建立在可验证的过程记录证据之上，通过“确定性抽取 + 规则判定 + 多阶段人工审核”的流水线，确保每个问答对都能追溯到原始数据中的具体事件与字段。整体框架分为三个阶段，并落地为八步工作流（Dataset、Model、Reading、Gate 1、Gate 2、Build、Gate 3、Package），每步都配有自动处理与人工检查。

主要模块包括：一是结构化阅读模块，由 LLM 起草紧凑的读取计划，再由确定性代码执行事件、时间戳、实体、读数与匹配重跑的抽取，并记录精确证据来源，避免模型直接生成事实；二是规则化问题类型判定模块，基于抽取结果检查每条记录支持五类问题（Direct、Predictive、Counterfactual、Explanatory、Clarification）中的哪些，并给出判定规则与缺失条件说明；三是证据锚定的问答构建与审计模块，Build 阶段先封存答案、仅依据已验证事实撰写问题，Gate 3 由用户或外部专家逐条对照封存答案与源记录审核；四是打包导出模块，将问题、检查回执与数据表放入公开部分，将答案与审核决定放入私有部分，防止测试答案泄漏。

创新点在于：以确定性代码执行抽取并保留字段级证据链接，使问答可审计；用规则而非模型判断问题类型是否被数据支持，明确“数据能回答什么”；引入三道人工审核门与公私分离导出机制，兼顾可验证性与防泄漏。

### Q4: 论文做了哪些实验？

论文在四个领域六个数据集上评估TraceForge：物理（SimPhysQA三个划分：2个示例运行、8个匹配对、197次运行的机械臂测试集）、网络安全（ChronoCTI的94份公开威胁报告）、健康（simglucose中30名模拟1型糖尿病患者两天的记录，各重跑一次）、机器人（MuJoCo中Unitree H2人形机器人的120条抓放事件日志，其中45条重跑时去掉腕部推力）。实验分三阶段：Gate 1阅读实验中，对三个模型家族（GPT-5.6 Sol、Gemma 4 31B、Qwen3.6 27B）共198次阅读试验，变化可见信息与指令措辞，初始87次与手写参考阅读器一致，经至多五次标准计划编辑后升至154次；GPT-5.6 Sol对措辞最不敏感（93–100%正确判定），Qwen开启推理后仅结构输入准确率从50%升至93%，但每次运行需30–40分钟，而GPT-5.6 Sol约1分钟、中位成本0.46美元。Gate 2规则检查显示三个模拟域支持全部五类问题，ChronoCTI因无匹配重跑而拒绝反事实问题，最终构建330道问题。Gate 3由领域专家评审178个抽样条目，总体接受率91.6%（163/178），15个实质性错误中14个来自两类问题；模型作为评审者与专家一致率为69%–89%，86次分歧中74次为模型误报，说明其适合作预筛选而非替代专家。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在三方面：其一，除网络威胁情报使用真实报告外，物理、健康与机器人基准均依赖仿真数据，MuJoCo 缺少完整接触物理，健康数据来自模拟1型糖尿病患者，真实临床队列与真实机器人日志的验证仍待补足；其二，每个领域仅一位专家参与验收，外部专家缺席时以自检替代，专家覆盖与标注一致性存在偏差风险；其三，缺乏正式用户研究计时与下游训练收益评估，难以证明该数据对模型时序推理能力的实际提升。未来可探索：引入多专家交叉标注与一致性度量，扩展到真实工业设备与临床数据，补充接触物理更完整的仿真环境；将生成的问答集用于微调或评测时序推理模型，量化下游收益；还可研究五类问题（直接、预测、反事实、解释、澄清）的难度分层与证据溯源粒度，并探索自动化证据审计与跨领域迁移能力。

### Q6: 总结一下论文的主要内容

论文针对从过程记录（如仿真、日志、报告）构建时序推理基准时缺乏清晰度的问题，提出核心疑问：底层数据究竟能验证或支撑哪些类型的问题。为此，作者开发了 TraceForge——一个用于构建与审计可验证问答集的 Python 库及 Web 应用。方法上，TraceForge 先为各类数据文件生成紧凑的读取计划，由确定性代码执行事件数据抽取并记录精确证据来源，再通过规则检查判定每条记录支持五类问题（直接、预测、反事实、解释、澄清）中的哪些，所有步骤均经人工审核后才生成问答集。作者在四个领域（网络威胁情报报告、人形机器人事件日志、MuJoCo 仿真轨迹、1 型糖尿病医疗记录）上演示了系统，并给出跨模型族与实验设置的专家接受度分析，涵盖接受、拒绝、证据有效性及原因。结论表明，该方法使事件锚定的问答集更易审计、更难泄漏，帮助用户在构建基准前明确数据能回答什么问题。
