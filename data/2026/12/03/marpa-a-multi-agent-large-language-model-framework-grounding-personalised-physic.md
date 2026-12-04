---
title: "MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data"
authors:
  - "Xiaotong Yu"
  - "Joshua Y. Kim"
  - "HaeJin Lee"
  - "Xumou Zhang"
  - "Corinne Caillaud"
  - "Kalina Yacef"
date: "2026-12-03"
arxiv_id: "2612.04820"
arxiv_url: "https://arxiv.org/abs/2612.04820"
pdf_url: "https://arxiv.org/pdf/2612.04820v1"
categories:
  - "cs.AI"
  - "cs.HC"
  - "cs.MA"
tags:
  - "多智能体LLM"
  - "可穿戴时序数据"
  - "个性化报告生成"
  - "XAI时序智能体"
  - "自然语言报告"
  - "健康行为推荐"
  - "时序模式解释"
  - "多模态上下文融合"
relevance_score: 7.5
---

# MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data

## 原始摘要

Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake and user context to generate personalised PA reports containing both descriptive analyses and actionable recommendations. By employing specialised agents, including an eXplainable AI (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional wearable and lifestyle data into recommendations grounded in the user's specific context. We evaluated MARPA with 20 PA experts across five agent configurations. Our results show that adding temporal PA analysis increased report quality by 11.3% over an aggregated metric baseline (Holm-adjusted p = .047), while the full multi-agent integration of temporal, dietary and context agents increased quality by 34.7% (Holm-adjusted p $<$ .001). These findings demonstrate the potential of multi-agent LLM frameworks to convert temporal data on PA, diet and user context into personalised recommendations for healthier PA behaviours.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决如何将可穿戴设备采集的高维时间序列身体活动（PA）数据转化为可落地、个性化的健康行为建议这一难题。研究背景在于：可穿戴设备虽能连续记录自由生活状态下的PA，且PA发生的时间点（如上午某时段）与健康结局及行为改变依从性密切相关，但现有方法大多依赖每日步数、日均MVPA等聚合指标，无法识别用户日常作息中的“机会窗口”，也难以说明“何时、如何”增加活动。现有不足主要体现在三方面：一是基于LLM的方法多对日/周汇总或事件型运动进行推理，缺乏细粒度时间模式分析；二是LLM直接解读原始传感器数据不可靠（如GPT-4数值引用正确率仅约75%）；三是很少融合饮食摄入、用户目标、偏好与约束等情境信息，且存在遗漏医学筛查建议的安全风险。因此，本文核心问题是：构建一个多智能体LLM框架，将可解释时间序列模型（HealthCAT）输出的时间PA模式、饮食摄入与用户情境相结合，在规则化安全门控下生成既描述“用户一周中何时活跃”、又推荐契合其日常作息与偏好的个性化PA报告，并系统评估各智能体与不同基座LLM对报告质量的贡献。

### Q2: 有哪些相关研究？

相关研究可分为四类。方法类：基于加速度计的时间序列分析通常将数据划分为SED、LPA、MPA、VPA等强度并聚合为日均MVPA等指标，Albalak等通过聚类、Feng等按MVPA发生时段分组、Lin等区分个体间与个体内差异来刻画PA时间分布；深度时间序列模型可捕捉长程依赖，XAI方法如AttCAT、HealthCAT提供时间步级解释，但解释难以直接转化为建议。应用类：UbiFit Garden、MyBehavior、Health Mashups、Reflection Companion及JITAI系统（HeartSteps等）利用可穿戴数据个性化PA支持或优化推送时机，但多关注即时提示而非报告中的机会窗口。LLM类：GPTCoach、PH-LLM、PhysioLLM、PHIA、Vital Insight等生成健康洞察，但多依赖聚合指标或预先/按需分析；ReAct、AutoGen、GLOSS、PHA等多智能体框架分工协作，本文在此基础上引入XAI驱动的时间序列智能体并整合饮食与用户情境。评测类：专家多维评分与LLM-as-a-judge（MT-Bench、G-Eval、Prometheus）存在自偏好与家族偏差，本文据此考察跨家族评审面板能否复现PA专家评分。

### Q3: 论文如何解决这个问题？

MARPA的核心是一个分层多智能体LLM框架，将高维可穿戴与生活方式数据转化为个性化体力活动（PA）报告。整体流程由编排器（orchestrator）驱动：首先执行基于规则的安全筛查门控，依据APSS六项问题检查风险因素，任一为“是”即不生成建议、直接转介专业医疗人员，且该门控先于任何LLM调用、不可被生成文本覆盖。通过后，编排器建立跨智能体共享的持久化记忆，按层级顺序调用各专家智能体，每个智能体从记忆中读取相关信息并将结果写回供下游使用。

主要模块包括：用户上下文智能体（偏好与目标两个子智能体并行运行，提炼活动偏好、可行里程碑与约束的实践含义）、膳食摄入智能体（依据WHO健康饮食指南解读FFQ食物组数据，提出一条有据可依的饮食—运动联动行动）、时间序列PA分析智能体（以XAI驱动的HealthCAT编码器Transformer识别用户活跃时段与可促进PA的机会窗口，并用时间窗口评估器对每个候选窗口结合统计、人口学与用户上下文给出接受/谨慎/拒绝三档判定），最后由综合智能体按概览、分析、建议三段式结构撰写报告。

创新点在于：一是将可解释时间序列模型作为“PA专家”嵌入LLM工作流，实现“何时、如何运动”的细粒度建议而非聚合指标；二是设计智能体级与最终报告级双层评估器，前者就地修复错误并允许一次重试，后者做安全与质量双重把关并触发一次重写，所有决策以结构化JSON记录可审计；三是按能力分层调度轻量、中端与旗舰模型，兼顾成本与证据调和需求。

### Q4: 论文做了哪些实验？

论文开展了两项实验，均由体能活动（PA）专家通过 Qualtrics 在线问卷评估 LLM 生成的 PA 报告。实验一比较五种智能体配置（A：仅聚合指标基线；B：加入时间序列 PA 分析智能体；C：B+饮食摄入智能体；D：B+用户情境智能体；E：完整框架），采用 25 个来自 10–15 岁青少年队列的用户画像（佩戴 GENEActiv 加速度计 4–9 天并完成 FFQ），分 C1–C5 五类，每类 5 个，共生成 100 份报告，由 20 名专家按 8 个质量维度、22 道题评分并排序。结果显示：加入时间序列分析使报告质量较基线提升 11.3%（Holm 校正 p=.047），完整多智能体整合提升 34.7%（p<.001）。实验二在完整框架下比较三个 LLM 家族，由 3 名专家描述性评估。此外，研究还对 300 个开放题字段（294 条非空）做主题分析，并用跨家族 LLM 评审团以相同评分标准辅助评估，与专家评分对照。

### Q5: 有什么可以进一步探索的点？

论文的局限主要在于：评估样本较小（20位专家、25个用户画像），且数据仅来自10–16岁青少年队列，虽声称面向一般人群，但泛化性未验证；用户上下文依赖专家构造的persona模板而非真实采集，可能高估个性化效果；LLM-as-a-judge与专家评分的一致性仅作补充讨论，缺乏系统性校准。未来可探索：一是在真实成人及多病共存人群中验证框架，并接入真实用户自报目标与约束；二是引入闭环干预研究，追踪推荐后行为改变而非仅评估报告质量；三是将时序XAI agent与可穿戴原始信号更紧密结合，探索机会窗口的因果归因；四是研究多agent间的冲突消解与安全门控的鲁棒性，例如饮食与运动建议相互矛盾时的仲裁机制；五是降低对闭源大模型的依赖，评估开源模型与隐私本地化部署的可行性。

### Q6: 总结一下论文的主要内容

论文针对可穿戴设备虽能连续记录身体活动（PA）时间序列、但难以转化为可执行健康建议的问题，指出现有方法多依赖日均步数等聚合指标，无法识别日常作息中的机会窗口，也较少融合饮食摄入与用户情境。作者提出MARPA——一个多智能体大语言模型框架，将基于可解释AI的时间序列PA分析、饮食摄入与用户目标、偏好、约束等情境相结合，生成包含描述性分析与个性化建议的PA报告，并设置规则式安全筛查门，对高风险用户转介医生。研究以28个用户画像、24名PA专家和跨家族LLM评审进行评测。结果表明，加入时间序列PA分析使报告质量较聚合指标基线提升11.3%，完整多智能体整合提升34.7%，验证了多智能体LLM框架将时序可穿戴数据转化为个性化、可落地健康建议的潜力。
