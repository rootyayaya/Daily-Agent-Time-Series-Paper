---
title: "Geospatial Observability for GeoAIOps: Integrating Time-Series Monitoring Infrastructure into Spatial Informatics"
authors:
  - "Taiping Liu"
  - "Kangyu Liang"
  - "Yifei Wang"
  - "Guiping Hu"
  - "Ziheng Sun"
  - "Lizhi Wang"
date: "2026-12-28"
arxiv_id: "2612.44949"
arxiv_url: "https://arxiv.org/abs/2612.44949"
pdf_url: "https://arxiv.org/pdf/2612.44949v1"
categories:
  - "cs.AI"
tags:
  - "geospatial observability"
  - "time-series monitoring"
  - "spatial-temporal data"
  - "LLM agent"
  - "evidence traceability"
  - "industrial monitoring"
  - "Prometheus"
  - "alerting rules"
  - "reproducible evidence"
  - "GeoAIOps"
relevance_score: 6.5
---

# Geospatial Observability for GeoAIOps: Integrating Time-Series Monitoring Infrastructure into Spatial Informatics

## 原始摘要

Geospatial artificial intelligence for operations (GeoAIOps) aims to detect, investigate and respond to events whose meaning depends on where they happen, such as smoke reaching a city or a ship entering a closed zone. What a monitor can later establish depends on where spatial aggregation happens and which evidence is kept. We define geospatial observability, the capacity to establish how spatial observations, reference data and executed evaluations produced a geographic decision, and build it into Prometheus, an open-source monitoring system. Spatial results enter its query engine as virtual series, so one rule can combine time-series, geometry and reference stores. The geometry store durably acknowledged 1.19 million positions per second, 2.72 times the rate of TimescaleDB with PostGIS, and a version-correct index cut 99th-percentile latency for moving-point queries from 627 to 9 ms. In a replay of June 2023 wildfire smoke over 48 US air-quality sites, rules combining readings, smoke polygons and satellite fire detections matched a separate reconstruction in all 25,200 alert states and 257 notifications. Across timing settings, the smoke alert started 24-43 times if one polygon could outlast the hold and at most seven otherwise. In a road-network replay, four retained evaluations verified all 920 alert transitions but dated only 8 of 451 episode onsets. In a harbour replay, native and exporter-based rules raised identical alerts. For a zone drawn afterwards, one native expression covered past and incoming positions, whereas an exporter supplied membership only from then on. A language-model agent gathered reproducible evidence on that zone.

## Q&A 论文解读

### Q1: 这篇论文试图解决什么问题？

这篇论文试图解决地理空间观测与连续监控系统融合中的核心问题。研究背景是：野火烟雾、船舶进入禁区、道路拥堵等事件的意义取决于发生地点，需要像IT运维中Prometheus那样对空间观测进行持续监控、告警和事后验证。现有方法的不足在于：实时GIS平台虽能按空间条件开关事件，但缺乏告警生命周期；空间数据库和流处理器能计算时变关系，却不提供告警管理；时序数据库通常只存数值而非几何；常见的exporter桥接方案只暴露预先选定的指标，会丢弃后续规则或调查所需的对象身份，导致无法判断是某个站点持续超标还是每轮都有不同站点超标。本文要解决的核心问题是：当空间观测进入连续监控时，规则可以在哪一点进行聚合、必须保留哪些记录，才能使地理告警事后可验证。为此论文提出“地理空间可观测性”概念，并在Prometheus中实现，使规则能同时组合时序、几何与参考数据，保留对象身份与评估证据，从而支持可验证的地理告警。

### Q2: 有哪些相关研究？

相关研究可分为四类。空间数据库与流处理类：移动对象数据库（如SINA）和连续查询处理器增量维护时空结果，GeoFlink、GeoMesa、TrajMesa、MobilityDB等支持流式空间查询与时态几何，但它们停留在“计算空间关系”层面，缺少将关系转化为受监控状态的操作层（规则调度、告警生命周期、通知路径）。时序监控类：Gorilla压缩浮点序列，Prometheus将本地时序存储与规则评估器耦合，每个标签集携带独立告警状态；但地理观测（如带属性的卫星扫描、多变顶点多边形）难以用“单值+标签”建模，InfluxDB Flux Geo仅支持点。GIScience与传感网类：时间GIS、O&M/SensorThings标准、地理传感网、复合事件识别及灾害监测系统（洪水、火山、地震预警）侧重观测表达与快速告警，但不覆盖告警后的验证与留存几何的回溯检验。可观测性与溯源类：控制论可观测性、软件可观测性、地理溯源与NEXUS，以及数据库理论中“视图决定查询”的判据，为本文定义“地理可观测性”提供理论基础；AIOps与AIOpsLab关注在线服务事件生命周期，GeoAI/自主GIS侧重地理分析。本文区别在于：将IT运维的监控基座引入空间信息学，使地理过程本身成为被监控系统，在单一表达式中融合时序、几何与参考数据，并支持覆盖感知的零值发射与参考版本标识，这是上述工作均未文档化的能力。

### Q3: 论文如何解决这个问题？

论文的核心思路是把“地理空间可观测性”直接内建到开源监控系统 Prometheus 中，构建 GeoPrometheus。整体框架上，四类数据进入同一进程：数值序列沿用原有时间序列存储与摄取路径；带时间戳的几何观测进入专用存储 GeoStore；参考图层与带键属性表载入带版本的内存目录。查询入口分三类：原生 Prometheus 接口保持原路径，交互式空间查询走 GeoQuery 接口，定时查询走规则管理器，三者统一使用扩展语言 GeoPromQL。GeoPromQL 在 PromQL 基础上增加空间与表函数，其解析器构建语法树，规划器把表达式切分为数值阶段与空间阶段，执行协调器按序执行并在阶段间传递结果；纯数值表达式原样交给原生引擎，混合表达式则由协调器提供 HybridQueryable 存储接口，按需转发普通指标请求或返回空间阶段结果。关键技术包括：将空间结果作为“虚拟序列”进入查询引擎，使一条规则可同时组合时间序列、几何与参考存储；GeoStore 面向完整几何观测设计，支持版本正确的索引，实测每秒持久确认 119 万个位置，移动点查询 99 分位延迟从 627 ms 降至 9 ms；引入覆盖感知的零值发射，区分“无检测”与“无证据”；明确对象键、空间支撑、报告键与评估版本四个角色，并给出区域级与对象级持续条件的判定顺序。创新点在于把可验证性形式化为记录充分性判据，使告警可被独立重建与审计，并用语言模型智能体在该机制上收集可复现证据。

### Q4: 论文做了哪些实验？

论文围绕GeoPrometheus系统开展了多组实验。系统将空间观测能力集成到Prometheus中，通过GeoStore存储几何数据、版本化内存目录管理参考图层，并用GeoPromQL统一查询时序、几何与参考数据。性能测试显示，几何存储持久确认速率达每秒119万位置，为TimescaleDB+PostGIS的2.72倍；版本正确索引将移动点查询的99分位延迟从627毫秒降至9毫秒。在2023年6月美国48个空气质量站点的野火烟雾回放中，结合读数、烟雾多边形与卫星火点检测的规则与独立重建结果在全部25,200个告警状态和257条通知上完全一致；不同时序设置下，若单个多边形可超出保持期，烟雾告警触发24至43次，否则最多7次。道路网络回放中，四条保留评估验证了全部920次告警转换，但仅对451次事件起始中的8次给出时间。港口回放中，原生规则与基于导出器的规则产生相同告警；对事后划定区域，原生表达式可覆盖历史与新增位置，而导出器仅从当时起提供成员关系。此外，语言模型智能体在该区域上收集了可复现证据。

### Q5: 有什么可以进一步探索的点？

论文的局限与可探索方向主要有三。其一，可观测性判据依赖“可容许执行历史”的类别定义，若参考数据版本、对象标识映射或迟到报告的可容许范围放宽，现有记录（如仅保留成员关系）便不足以支撑独立验证，未来可研究自适应证据保留策略与最小充分记录集的自动推导。其二，区域级与对象级判定需不同运算顺序，论文仅给出二者分离的形式化，尚未提供统一查询语言或代价模型来权衡存储与验证开销，可探索在Prometheus规则层引入对象键连续性算子及证据压缩。其三，实验集中于烟雾、路网与港口回放，缺乏对高移动性、多源异构几何（如轨迹线、动态多边形）及对抗性迟到数据的压力测试；此外LLM代理仅“收集可复现证据”，可进一步研究代理自动生成可验证规则、定位证据缺口并量化生态谬误下的决策不确定性。

### Q6: 总结一下论文的主要内容

论文针对地理空间事件持续监控中空间聚合位置与证据留存决定告警可验证性的问题，提出“地理空间可观测性”概念，即监控系统能够确立空间观测、参考数据与已执行评估序列如何共同产生地理决策的能力。方法上，作者将时间戳几何、静态空间图层、键值属性表与数值序列集成到Prometheus规则求值器中，通过GeoPromQL编译器将表达式划分为空间与数值阶段，并以虚拟序列形式返回原生查询引擎；同时设计GeoStore几何原生时序存储，支持完整点、扫描、线与多边形观测的持久化摄入及版本正确的空间索引。主要结论包括：GeoStore在同步持久化下每秒确认119万个位置，为TimescaleDB加PostGIS的2.72倍，移动点查询99分位延迟从627毫秒降至9毫秒；野火烟雾回放中规则与独立重建在25200个告警状态和257次通知上完全一致；道路网络回放中保留的评估可验证全部920次告警转换，但仅能确定451次事件起始中的8次。
