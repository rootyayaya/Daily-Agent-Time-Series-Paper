---
title: "From PDF drilling reports to a trusted database: stage-by-stage evaluation of local language models against sensor records and engineer labels"
authors:
  - "Hamed Sahebi"
  - "Dan Sui"
date: "2026-12-05"
arxiv_id: "2612.09022"
arxiv_url: "https://arxiv.org/abs/2612.09022"
pdf_url: "https://arxiv.org/pdf/2612.09022v1"
github_url: "https://github.com/hamedsahebi/forge-drilling-llm"
categories:
  - "cs.CL"
tags:
  - "LLM for document extraction"
  - "PDF to database pipeline"
  - "drilling reports"
  - "sensor records"
  - "tool-using agent"
  - "local language models"
  - "stage-by-stage evaluation"
  - "trust verdict"
  - "industrial data"
  - "time series cross-validation"
relevance_score: 6.5
---

# From PDF drilling reports to a trusted database: stage-by-stage evaluation of local language models against sensor records and engineer labels

## 原始摘要

Operators keep decades of drilling knowledge in PDF reports, yet most studies of large language models (LLMs) start from data that are already structured, and few measure how accurate each extraction step is. We present a pipeline that turns public drilling PDFs from three Utah FORGE geothermal wells into a queryable database with small open models on a laptop with an 8 GB graphics card, and score every stage against a reference the pipeline did not produce. Fixed-layout tables and printed codes are read by word position, vector charts by parsing the drawing, and only free text, variable layouts and raster figures go to the Qwen3-8B and Qwen2.5-VL-7B models; a rule-based layer then gives each value a trust verdict. On six reports labelled blind by a drilling engineer, 92.9% of 591 fields were correct; casing and mud tables read by code were correct on every field, while the activity class reached 62.5%. Against the sensor records behind a drilling-parameter chart, parsing the drawing read 98.5% of 1,075 values correctly and the best vision-model route 47.2%. All 53 values that failed or contradicted a check had been written by the LLM. A tool-using agent answered 52 engineering questions with a mean score of 0.43, and 0.57 with thinking mode and an answer checker (paired p = 0.07). Most wrong answers asked for information the database did not hold. Small local models are useful for free text and unknown layouts, but fixed layouts and vector charts should be read by code.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决钻井行业中PDF报告数据难以转化为可信结构化数据库的问题。钻井作业积累了大量以PDF格式保存的日报、完井报告及图表，其中包含活动时间、钻头与套管使用、泥浆性能、问题及经验教训等关键信息，但工程师只能逐份人工阅读，难以跨井查询与对比。现有基于大语言模型的信息抽取研究多从已结构化数据出发，或使用超大商业模型并只报告整体准确率，既未说明各抽取步骤的错误来源，也未回答工程师最关心的问题：数据库中哪些数值可信、不可信的值由流水线哪一环节产生。此外，将井数据上传云端存在保密顾虑。因此，本文的核心问题是：在普通笔记本的小型开源模型条件下，如何将公共钻井PDF转换为可查询数据库，并针对工程师盲标、传感器记录和作业者NPT标记等独立参考，逐阶段评估表格、图表、自由文本与智能体问答的准确性，从而明确小型模型适用之处与应由代码替代的环节。

### Q2: 有哪些相关研究？

相关研究可分为五类。方法类：早期钻井报告文本挖掘依赖人工标注数据和固定词表，从日报中抽取井深、套管尺寸等，但无法读取表格与图表；文档解析方面，Docling等转换器用专用模型恢复版面与表格，模式驱动抽取让LLM按人工模式转记录，ExtractBench指出模式越宽输出质量越差；图表抽取方面，ChartQA、MatCha、DePlot及CharXiv评测多模态模型读图能力，但均以图旁发表的表格为对照。应用类：石油工程LLM综述指出数据质量与领域数据缺乏是主要障碍，PetroBench显示前沿模型仅答对约三分之二知识题；有工作用超千亿参数模型做摘要、分类与实体抽取，或用Llama 2从历史文档抽取废弃井位置，清晰PDF近100%、图像记录约70%；还有基于Volve数据的工具型智能体，认为工具设计比模型规模更重要。评测类：问答基准与text-to-SQL研究指出问题与库中实际值的匹配是主要难点。幻觉与校验类：自校验在无外部反馈时不可靠，LLM评判存在位置与冗长偏差。本文区别在于：以公开FORGE PDF为对象，用可在8GB笔记本运行的小模型，以传感器记录和工程师标注为独立真值，对每个抽取阶段逐一评分，并补充了作者此前未验证的抽取工作。

### Q3: 论文如何解决这个问题？

论文提出了一条“按内容类型分流、代码优先、模型兜底”的流水线，把三口干热岩井的公开钻井PDF转成可查询数据库，并对每一阶段单独打分。整体框架上，所有处理在8GB显卡笔记本上本地运行，语言模型为Qwen3-8B、视觉模型为Qwen2.5-VL-7B（Ollama，温度0、固定种子），PDF文本、词位置与矢量图用PyMuPDF读取。核心设计是路由：固定版式表格（套管、泥浆、钻头表）和打印的活动代码由小型代码读取器依据词位置定位表头、按最近右边缘赋值，直接替代LLM结果；钻井参数图是带文本层的矢量图，解析器读取路径命令、按图例映射颜色与刻度、以36pt/10分钟的时间轴换算数值，每5分钟采样，越界曲线记为at_max/at_min而不给值。只有自由文本、可变版式和栅格图交给模型：LLM按Pydantic定义的JSON schema逐表填充，并用合理性范围剔除解码错误；视觉模型采用“先转录文字、再描述、后填结构”的顺序，避免编造。随后一个无LLM的规则层为每个值给出pass/fail/conflict/pdf_read/weak/unchecked判定，结果存入17张表的SQLite，且每个值保留来源。智能体为Qwen3-8B，配备run_sql、search_figures、get_figure三个工具，在reason-and-act循环中最多8步，系统提示含钻井术语表与“不得把失败值当事实”等规则，并可选思考模式与答案检查器。创新点在于逐阶段对照非流水线产出的参考进行评估、值级溯源与信任判定，以及“固定版式与矢量图用代码、仅开放内容用模型”的分工。

### Q4: 论文做了哪些实验？

论文围绕将三口 Utah FORGE 地热井的 PDF 钻井报告转为可查询数据库的流水线，分阶段进行了系统评测。实验设置上，使用笔记本 8 GB 显卡运行 Qwen3-8B 与 Qwen2.5-VL-7B 等小型开源模型，固定版式表格和印刷编码按词位置读取，矢量图通过解析绘图读取，仅自由文本、可变版式和栅格图交给 LLM；随后用规则层给出可信度判定。数据集与基准方面：6 份由钻井工程师盲标的报告共 591 个字段，另有 15 份预填校对的 1,515 个字段；图表值以同井同时段 Pason 10 秒传感器记录为参考，20 个测试页共 1,075 个值，全图 101,381 个值；NPT 标志对照作业方 Non-Prod 标记的 400 行；可信判定覆盖 38 份报告 5,230 个值；智能体回答 52 个三级工程问题。对比方法包括代码解析器、视觉模型整页读取与标注条带逐曲线读取、LLM 直接抽取、以及普通智能体、加答案检查器、思考模式等设置。主要结果：盲标字段准确率 92.9%，预填集 97.0%；套管与泥浆表 100%，活动类别仅 62.5%；图表解析正确率 98.5%，最佳视觉路线 47.2%，全图解析 99.4%；53 个未通过或冲突值全部来自 LLM；智能体平均分 0.43，思考加检查器为 0.57（配对 p=0.07）。

### Q5: 有什么可以进一步探索的点？

论文的局限主要集中在三方面：其一，评测仅覆盖单一项目的三口井，且多数报告来自同一软件模板，读者在其他版式上的泛化能力未知；活动类别本身存在约定性，盲标与书面规则亦有出入，标签可靠性受限。其二，视觉模型仅测试了7B规模，栅格图（无矢量底图）仍无法解析，agent仅单次运行、失败归因由单人完成，统计稳健性不足。其三，信任层只能标记已检查项，无法度量漏检，过半LLM值仍为弱校验或未校验。未来可探索：引入更大视觉模型并对栅格图采用多次采样取中位数；将报告叙述文本存为可检索段落并加入全文检索以修复检索类错误；用新留出问题集重新评测改进后的agent；跨模板、跨项目验证读取器的迁移性；以及将信任判定与人工标注结合，构建半监督的置信度校准机制。此外，提示词中示例数值泄漏问题提示需建立评测文档与提示隔离的规范流程。

### Q6: 总结一下论文的主要内容

论文针对钻井知识大量存于PDF报告、而现有LLM研究多从已结构化数据出发且少评估各抽取环节精度的问题，提出一套在8GB显卡笔记本上运行小开源模型的流水线，将美国犹他州FORGE三口干热岩井的公开钻井PDF转为可查询数据库，并用非流水线自产的参考标准逐阶段打分。方法上，固定版式表格与印刷编码按词位置读取，矢量图通过解析绘图获取，仅自由文本、可变版式和栅格图交由Qwen3-8B与Qwen2.5-VL-7B处理，再由规则层给出可信判定。结果显示：工程师盲标的6份报告中591个字段正确率92.9%，代码读取的套管与泥浆表全部正确，活动类别仅62.5%；矢量图解析对1075个传感器值正确率98.5%，最佳视觉模型仅47.2%，且53个校验失败值全部来自LLM。工具型智能体回答52个工程问题均分0.43，启用思考模式与答案检查器后升至0.57。结论是：小模型适合自由文本与未知版式，固定版式与矢量图应由代码读取，后续提升空间在于抽取内容与索引方式而非模型本身。
