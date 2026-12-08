---
title: "Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs"
authors:
  - "Xiang Zheng"
  - "Ning Xu"
date: "2026-12-07"
arxiv_id: "2612.11187"
arxiv_url: "https://arxiv.org/abs/2612.11187"
pdf_url: "https://arxiv.org/pdf/2612.11187v1"
categories:
  - "cs.LG"
  - "cs.AI"
  - "physics.ao-ph"
tags:
  - "LLM Agent"
  - "权重编辑"
  - "物理引导"
  - "动力学不匹配"
  - "AI天气模型"
  - "无反向传播"
  - "线性探针"
  - "前向扰动"
  - "稳定滚动"
  - "气候误差"
  - "风暴路径方差"
  - "ERA5"
  - "WeatherBench 2"
  - "模型修复"
  - "智能体工作流"
relevance_score: 7.5
---

# Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs

## 原始摘要

Pretrained AI weather models rival numerical weather prediction on medium-range forecasts, yet long autoregressive rollouts can drift seasonally, weaken ageostrophic circulations, damp small-scale kinetic energy, or blow up. Retraining with physical losses is costly, and gradient fine-tuning with practical short-horizon backpropagation struggles to suppress slow drift. We introduce Physics-Guided Mechanistic Weight Editing, realized by Weight-Space Programming (), a backpropagation-free framework in which LLM agents localize and repair dynamical mismatches inside frozen models. Using linear probes and controlled forward perturbations on interior activations, builds compact edits that are screened against ERA5 interannual variability, WeatherBench 2 short-range skill, and constant-twin shortcut checks. On held-out 2020 data, reduces the annual climate errors of SFNO and Pangu-Weather by up to 76% and their storm-track variance error by up to 85%, and extends the stable rollout of FourCastNet from 7.9 to 101.6 days, while lowering the mean day-5 RMSE of all three models. Ablations show that the agents' structure keeps gradient-trained modules stable and skilful, whereas generic adapters either diverge or trade short-range skill for stability, and that a closed-form write-back fitted to the short-range target alone is less consistent over the year. Code is available at github.com/AGI-2030/WSP-Weather.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决预训练AI天气模型在长程自回归滚动中出现的动力学失配问题。尽管FourCastNet、SFNO、Pangu-Weather、GraphCast等模型在中短期（1–10天）预报上已达到甚至超过业务数值预报水平，且推理成本极低，但短期精度并不保证动力学保真度：当模型被自回归滚动数月到一年时，会逐渐偏离大气吸引子，表现为季节漂移、非地转环流减弱、中尺度涡动能衰减、风暴路径方差失真，甚至数值发散。现有方法存在明显不足：用专家设计的守恒量或最优传输物理损失从头重训练代价高昂，需要定制的物理损失工程；而基于实际短时窗反向传播的梯度微调难以抑制缓慢的动力学漂移，往往在改善长期稳定性的同时损害短期预报技巧。此外，机制可解释性虽已在视觉和Transformer中证明内部表示可被读取和编辑，但在科学机器学习中，大型预训练动力模型的内部表示是否支持物理引导、因果可验证的权重编辑，以及这种靶向后验编辑能否在长程动力学保真度上超越梯度微调，仍是未解问题。因此，本文的核心问题是：如何在不重新训练、不依赖反向传播的前提下，定位并修复冻结AI天气模型内部的动力学失配，同时保持短期预报技巧，并建立可防捷径、可客观验证的评估标准。

### Q2: 有哪些相关研究？

本文的相关研究主要可分为三类。方法类方面，一是AI天气模型与长时动力保真度研究，涵盖FourCastNet、SFNO等神经算子、Pangu-Weather等三维Transformer及GraphCast等图网络，WeatherBench 2建立了标准化评估，但自回归滚动存在谱阻尼、温湿漂移与爆炸问题；现有对策多为混合可微动力核心、多步推演重训、不变测度或最优传输吸引子损失，依赖人工动力摘要且需从头重训。本文则在冻结预训练权重上事后修复动力失配，无需主干反向传播。二是机制可解释性与权重编辑，从通道级视觉剖析发展到ROME、MEMIT的秩一与大规模事实编辑及稀疏自编码器，LoRA等参数高效微调则注入通用低秩适配器；本文通过受控消融直接比较通用梯度适配器与可解释性引导的物理模块，表明前者在一年期自回归滚动下灾难性失效。应用类方面，LLM智能体用于科学发现，迭代提出、执行并验证代码或模型编辑，但存在奖励黑客风险；本文采用Teacher–Student–Controller分离诊断、实现与沙箱验证，并引入常量孪生拒绝与留出数据防捷径。

### Q3: 论文如何解决这个问题？

论文提出物理引导的机制性权重编辑（Physics-Guided Mechanistic Weight Editing），并通过“权重空间编程”（Weight-Space Programming, WSP）实现。其核心是在不重新训练、不反向传播的前提下，由 LLM 智能体在冻结的预训练 AI 天气模型内部定位并修复动力学失配。

整体框架采用“教师—并行隔离学生—控制器”的闭环架构。教师检查当前参考编辑的验证记分卡，生成按物理失配优先级排序的任务卡，将高层诊断推理与代码级试错解耦；两个相互隔离的学生沙箱从同一参考与任务卡出发，并行探索不同的修复假设，以避免单一轨迹锁定于次优解；控制器在干净沙箱中重建每个提交，进行两级筛选。

关键技术包括：一是可采纳性约束，候选编辑须通过 AST 静态检查与运行时检查，满足零输入零输出、小输入有界、参数预算受限、禁止空间网格维度查表等条件，杜绝隐藏常数与位置查找表；二是无梯度构造，智能体通过线性探针与受控前向扰动测量内部激活对目标物理量的方向敏感性，求解带侧效应惩罚的解耦岭回归写回，或校准波数选择性谱算子；三是统计验证，候选须通过 ERA5 年际变率、WeatherBench 2 短期技巧、常数孪生捷径检验，以及配对移动块自助法与精确置换检验，确保短期技巧不退化且长期稳定性显著提升。

创新点在于用 LLM 智能体替代梯度微调，以紧凑、可验证的内部编辑抑制慢漂移，实验中将 SFNO 与 Pangu 的年气候误差降低至多 76%、风暴路径方差误差降低至多 85%，并将 FourCastNet 稳定滚动从 7.9 天延长至 101.6 天。

### Q4: 论文做了哪些实验？

论文在留出2020年数据上开展跨架构评测，覆盖SFNO、Pangu-Weather 6h和FourCastNet v0三种预训练模型，采用统一协议：6个短期初始化时刻的day-5 WeatherBench 2 RMSE，以及3个成员、每个1460步（1年）的自由运行气候与动力学基准（稳定时长、月气候RMSE、年谐波误差、T2m异常W1距离、2.5–6d Z500风暴路径方差误差）。对比方法包括原始未修改检查点、原生损失梯度微调（GD Native Loss）和带漂移与环境正则的梯度微调（GD Drift & Env. Reg.），另有Sinkhorn最优传输基线置于附录。主要结果：SFNO季节T2m误差降低76%至0.43 K，气候RMSE降19–33%，异常W1降36%，风暴路径误差降26%；Pangu-6h气候Z500/T2m RMSE降55–59%，季节误差降66%，风暴路径误差降85%；FourCastNet稳定滚动从7.9天延长至101.6天（12.8倍），且三者day-5 RMSE均下降。消融实验在SFNO上进行四路对照（Original、AdapterGD、StructGD、WSP），并设置无LLM的Ridge与闭式CLS基线；结果显示StructGD稳定但季节误差回升至0.86 K、诊断违规36.0，AdapterGD短期技能退化5.75%且换开发年后27.4天发散，WSP诊断违规最低（25.3，Original为61.0），闭式解虽降5日a1误差41%但全年季节误差升至1.06 K。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有以下几点。其一，修正仍不完整：FourCastNet 稳定滚动仅约101.6天，SFNO仍残留南极冷偏差与冬季湿度权衡，说明单一编辑难以覆盖多变量耦合误差，未来可探索多误差联合定位与编辑冲突消解机制。其二，实验仅针对少量物理误差，编辑数量增加后的计算成本与编辑间相互作用尚未评估，可研究编辑的模块化组合、优先级排序与自动化剪枝。其三，当前编辑在推理阶段施加，未融入训练过程，未来可将物理引导的权重编辑作为正则或初始化嵌入训练，考察其对模型容量与泛化的长期影响。其四，LLM智能体的诊断依赖线性探针与受控扰动，对非线性、非局地误差的识别能力有限，可引入因果干预或稀疏自编码器提升可解释定位精度。此外，跨模型、跨气候 regime 的迁移性与编辑的可逆性也值得系统评估。

### Q6: 总结一下论文的主要内容

论文针对预训练AI天气模型在长程自回归滚动中出现的季节漂移、非地转环流减弱、小尺度动能衰减甚至发散等问题，提出物理引导的机制权重编辑方法，并以“权重空间编程”（WSP）实现。该框架无需反向传播，由LLM智能体借助物理诊断、线性探针和对内部激活的受控前向扰动，定位并修复冻结模型中的动力学失配，生成紧凑编辑，并用ERA5年际变率、WeatherBench 2短期技巧和常数孪生捷径检查进行筛选。在2020年留出数据上，该方法将SFNO和Pangu-Weather的年气候误差最多降低76%，风暴路径方差误差最多降低85%，把FourCastNet稳定滚动从7.9天延长到101.6天，同时降低三个模型第5天平均RMSE。消融表明智能体设计的编辑结构比通用适配器和纯闭式写回更稳定一致。结论认为LLM可有效诊断物理误差并设计干预，但校正仍不完整，计算成本与多编辑交互有待评估。
