---
title: "Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift"
authors:
  - "Shivraj S. Bhatti"
  - "Harshal Nahane"
date: "2026-12-15"
arxiv_id: "2612.23805"
arxiv_url: "https://arxiv.org/abs/2612.23805"
pdf_url: "https://arxiv.org/pdf/2612.23805v1"
categories:
  - "cs.AI"
  - "cs.SE"
tags:
  - "LLM Agent"
  - "工业智能体"
  - "工具调用"
  - "精确求解器"
  - "记录漂移"
  - "执行验证"
  - "人机协作"
  - "工业诊断"
  - "可追溯诊断链"
  - "证据路由"
relevance_score: 6.5
---

# Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift

## 原始摘要

Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated aerospace certification plant where approvals lapse, labs drift, and parts share test articles. Offering the solver as an advisory tool while the agent keeps execution yields no gain over the unassisted model. Inverting control, so the agent states what it believes the records say and hands execution to the solver, raises mean performance by 16.0 points (58.5 to 74.5 out of 100), quintuples 3-run reliability (all three runs reach 70 on 10 of 24 episodes, against 2), and points the same way in two open-weight model families (+17.2 and +5.2). Counterfactual replays show that disciplined pre-reuse testing (+29.6 points) drives more of this gain than exact scheduling (+11.8). Checking the agent's stated facts against live tables before execution (flagging mismatches without giving answers) makes the model use the solver on every run (+12.6 points over paired unassisted runs). Finally, when records change mid-horizon after hand-off, only interruptible execution (halting and returning control when records drift) clearly beats the unassisted model (+29.0 points on disrupted cases). Across this plant and a second automotive sourcing pilot, reliability depends on how work and authority are split: letting the agent interpret messy records, letting deterministic software execute and verify, and returning control the moment reality shifts.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文聚焦于工业场景中LLM智能体与精确优化求解器协作的架构设计问题。研究背景是：与软件工程中代码即真值、重试零成本的封闭世界不同，航空航天认证、汽车供应链等物理工业环境是开放的多主体系统，企业记录只是车间现实的滞后影子——供应商资质悄然过期、实验室仪器漂移、多个零件争用同一测试台，这些隐藏的组织事实会让纸面上最优的计划变得非法或延误交付。现有方法的不足在于：静态基准冻结世界、只评最终答案，从不检验智能体提交计划后发生什么；而此前60班次流水线试点中，前沿模型轻信自建模拟器、首班次即锁定全部队列且不再复核，导致48批中47批延误却无任何报错。本文要解决的核心问题是：LLM智能体（解读混乱漂移的记录）、确定性求解器（执行与验证约束调度）与轻量治理检查（记录变化时收回控制权）之间应如何划分工作与权限。论文通过配对航空航天认证基准，比较求解器作为咨询工具、执行交接目标、可中断执行三种角色，发现反转控制权（智能体陈述其认知、求解器执行）可提升16.0分并将三次运行可靠性提高五倍，且中断式交接在记录中途漂移时效果最佳。

### Q2: 有哪些相关研究？

本文的相关工作主要可分为三类。评测基准类：序列智能体基准评估工具使用、办公工作流、业务运营、遥测及运筹学建模，近期工作还引入了任务中途规则变更；建筑领域基准测试跨建筑迁移，但工业企业的漂移会改变结构（标识符、审批、报告覆盖范围），使固定形式估计器拟合错误方程。方法类：建筑控制中，在线更新的固定形式灰箱模型可挽回大部分未见建筑的损失；数字孪生框架大多假设孪生模型持续有效，而本文关注记录与物理现实静默失同步的长时程场景。评测有效性类：单次准确率掩盖多次重复脆弱性的证据及基准有效性清单，直接启发了本文的配对设计、重复运行与运行前上界。与上述工作不同，本文在模拟航空航天认证工厂中研究LLM智能体与精确求解器的配对方式，发现求解器仅作建议工具无增益，而反转控制权（智能体陈述记录认知、求解器执行）显著提升性能与可靠性，并强调可中断执行在记录漂移时的重要性。

### Q3: 论文如何解决这个问题？

论文的核心思路是“反转控制权”：让LLM agent负责解读混乱的企业记录，把执行权交给确定性求解器，并在现实漂移时立即归还控制权。整体框架由三部分组成：精确调度器（数学优化器）、确定性执行器（逐tick执行计划、复用旧报告前先做台架检查、被拒后重新提交）以及可选的执行交接接口。关键技术是结构化状态交接：agent不再用散文猜测排程，而是提交一份类型化事实表，每个零件含九个字段（是否放行、哪份报告覆盖哪些速度点、谁可审核、报废/保留/订购决策、哪些零件共享试验件等）。一旦调用交接工具即不可撤回，执行器运行至第24 tick，除非漂移守卫中断。创新点体现在三层递进接口：一次性执行交接、验证式执行交接（执行前将agent陈述的事实与实时表比对，只标记不一致字段而不给答案）、可中断执行交接（每tick前检查底层记录是否变化，若变化则暂停并指明变更表、归还控制权）。反事实回放表明，复用前纪律性台架检查贡献+29.6分，超过精确调度的+11.8分；验证式交接使模型每次运行都使用求解器（+12.6分）；面对中途记录漂移，只有可中断执行能显著优于无辅助模型（+29.0分）。

### Q4: 论文做了哪些实验？

论文在模拟航空航天认证工厂中开展实验，设置稀缺审核与无约束两种资源机制，共24个episode，评分以“无所作为=0、全知最优=100”的百分比计。基准包括全知oracle（100）、参考控制器（84.9）、贪心调度参考（77.4）、未校准基线（42.2）、朴素脚本（-5.9）等。对比方法涵盖无辅助Agent、Agent+代码沙箱、Agent+贝叶斯估计器、Agent+咨询式求解器、Agent+全部工具，以及一次性执行移交、可中断执行移交等。主要结果：无约束机制下无辅助Agent已达74.6，代码沙箱（+0.7）与咨询式求解器（-2.9）均无显著增益；稀缺审核下，将执行权移交精确求解器使均值从58.5升至74.5（+16.0，95%CI +7.7至+24.2），16/24个episode获胜，三次运行全部达70的episode从2个增至10个，工具调用从54降至37；跨模型族DeepSeek +17.2、GLM +5.2。反事实回放显示复用前测试贡献+29.6、精确调度+11.8；执行前核验事实使移交率达24/24（+12.6）；记录中途漂移时仅可中断移交显著优于无辅助（74.9 vs 45.9，+29.0）。

### Q5: 有什么可以进一步探索的点？

论文的局限主要体现在：认证周期仅25个时间步，更长时域下执行损失可能被放大；多数实验仅用单一模型家族，中途漂移测试仅12对样本；确定性执行器内嵌了手工设计的流程（台架检查与重新提交），使交接同时提供了流程纪律与调度，难以分离二者贡献；读数损失仅在自选交接的运行上测量；合成漂移率与实验室错误率也限制了外部效度。未来可探索的方向包括：构建27与36零件的组合工厂以检验规模效应；将手工流程替换为可学习的验证策略，以解耦“流程纪律”与“精确调度”的贡献；研究代理在控制权返回后如何维护编译规则，以应对未预告变更；以及检验自主代理是否真需要完整的虚拟孪生与本体共享地图，还是仅需文中四类轻量架构接口。此外，计划等价时的程序顺序敏感性（漂移回合中35次委托运行有9次受影响）提示可引入顺序平均或随机化评估，并探索自适应中断阈值与多智能体分工下的权限分配机制。

### Q6: 总结一下论文的主要内容

论文研究工业场景中LLM智能体与精确优化求解器的协作架构问题：企业记录会与物理现实悄然漂移，而长周期决策不可逆。作者构建了模拟航空认证工厂的配对基准（24个扰动/对照回合，25个时间步），并设计组件消融上界。核心发现是：将求解器作为建议工具无益（-2.9分）；反转控制权、由智能体陈述记录理解并交由求解器执行，可将平均分从58.5提升至74.5（+16.0），三次运行可靠性提升五倍，跨模型家族方向一致。反事实回放表明，复用前强制测试（+29.6）贡献大于精确调度（+11.8）。执行前核对事实使求解器使用率升至24/24（+12.6）。当记录中途漂移时，仅可中断执行交接显著优于无辅助模型（+29.0）。结论：可靠的长周期自主性取决于工作与权限的划分——LLM解读杂乱记录，确定性软件执行验证，现实变化时立即交还控制权。
