<!-- Auto-extracted by KBase Mind from: 裴彤 - 从 AIOps 到 Agent Ops：故障定位 Agent 的设计与实践.pdf | 13083 chars -->

## 从 AIOps 到 Agent Ops: 故障定位 Agent 的设计与实践

### 裴彤

快猫星云 AI 产品研发负责人

![](image_0.png)

![](image_1.png)

![](image_2.png)

### 目录

**01 从 AIOps 到 Agent Ops 02 设计思考与实现方案 03 Flashcat AI Agent 的落地实践 04 可观测性智能化未来效果展望**

![](image_3.png)

![](image_4.png)

![](image_5.png)

![](image_6.png)

![](image_7.png)

![](image_8.png)

![](image_9.png)

![](image_10.png)

![](image_11.png)

![](image_12.png)

![](image_13.png)

![](image_14.png)

![](image_15.png)

# 01 从 AIOps 到 Agent Ops

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

## 从 AIOps 到 AgentOps

### Observable 传统监控，可观 测性的起点 异常检测、告警降

噪、根因维度分析

**AI assists Human Dashboard、告警、 人工分析**

Data for Human

**Intelligent**

AIOps 时代 Copilot Copilot、AI 问答、 Workflow 自动化 Human + AI 协同 引入大模型的阶 段 Agent Agent、Tool/Skill、 ReAct、Planning

AI takes actions 以 Agent 为核 心的运维系统 数据应用智能化 数据建设智能化 系统交互智能化

![](image_20.png)

![](image_21.png)

## Agent 如何与业务系统进行交互

### 数据接入与集成

### AI 能查询数据是前提

- Metric
- Log
- Trace
- Event
- 基础设施

### 面向 Agent 的数据抽象

- 数据接进来 ≠ AI 能有效利用
- 建设结构化知识图谱

![](image_22.png)

![](image_23.png)

## Agent 如何理解业务系统

缺少推理依据 放大幻觉问题 结论存在误导 全局信息量太大，一个服务异常时，不知 道该分析哪些指标、日志，上下文爆炸

发现一个异常点，就认为是根因，甚至基于 某些异常点过度归因，错误推断因果关系 证据不足时，无法明确给出结论，或给出一些

"正确的废话"，结论似是而非，缺乏指导性 Agent 面临的问题

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

## Agent 如何理解业务系统

### 为什么需要知识图谱

### 仅有 Metrics / Logs / Traces 时

- 缺乏结构（不知道谁依赖谁）
- 缺乏语义（不知道服务是干什么的）
- 缺乏因果（不知道异常如何传播）

![](image_32.png)

![](image_33.png)

![](image_34.png)

## Agent 如何理解业务系统

service instance pod database mq job

实体 （Entity）

属性 （Attribute） 指标 Trace 元信息 日志元信息 事件 容量 SLO 关系 （Relation） 调用关系（A → B） 部署关系（pod → node） 依赖关系（service → db）

### 知识图谱

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

## 全局查看系统状态 快速收敛故障范围

### 快速下钻 分析故障根因 全面完成

### 巡检和隐患排查

### "可观测"的 知识图谱 Agent 如何理解业务系统

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

## Agent 智能化的目标效果

### 智能化目标效果

- 数据建设智能化：一句话创建知识图谱、监控视图
- 数据应用智能化：模型日常巡检、智能故障定位
- 系统交互智能化：自然语言交互操作可观测系统

![](image_50.png)

![](image_51.png)

![](image_52.png)

## Agent Ops 的数据闭环

数据生产：数据采集、接入 1

知识图谱：人机共建，Agent 驱动

### 2

数据应用：基于知识图谱进行故障定位

![](image_53.png)

![](image_54.png)

# 02 设计思考与实现方案

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

## 知识图谱的自动建设

### 数据治理没有捷径…

- Garbage in garbage out
- 数据和知识将成为最重要的资产 但可以利用 AI 加速
- 接入 Metric 数据源 -\> 自动发现关键指标、实

体

- 接入日志源 -\> 自动关联实体和日志
- 接入事件源 -\> 自动关联实体和事件 知识图谱如何生成

![](image_59.png)

![](image_60.png)

![](image_61.png)

## 知识图谱的自动建设

### 用规则约束数据

### 模型直接生成知识图谱

- 数据持续更新，Token 成本高
- 幻觉错误累加，数据逐渐不可用
- 可解释性差，治理难度高

### 模型生成规则，规则生成数据

- 不描述具体的数据，而是描述数据的生成方式
- 实体规则：描述知识图谱的节点和属性
- 下钻规则：描述知识图谱的依赖关系
- 模型发现规则，规则定期执行，更新知识图谱数据

![](image_62.png)

![](image_63.png)

![](image_64.png)

## 知识图谱的自动建设

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

## 知识图谱如何帮助 Agent 推理

### 知识图谱如何帮助 Agent 推理

### 从现象到根因

- 某服务异常 → 下钻日志、trace
- 沿调用链向上游/下游传播分析
- 有效约束思考范围

![](image_70.png)

![](image_71.png)

![](image_72.png)

## 知识图谱如何帮助 Agent 推理

### ✅ 结构化增强模型理解，实现简单

❌ 浪费上下文空间，多跳推理强依赖模型能力 Graph as Context

✅ 可解释性强，graph 查询路径就是推理路径 Graph as Tool ❌ 多轮 tool call，复杂场景下推理时间长，消耗大

✅ 避免无效探索，分析路径可控 ❌ 太强的约束可能限制模型的探索，错过真正根因

Graph as Planner 几种不同的使用策略 用于具体的细节分析，例如从日志

中提取异常原因，给模型提供充足 的上下文 用于下钻分析和关联关系的探索， 给模型足够的自由度

用于约束整体流程和搜索空间，避 免分析过程跑偏

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

## 知识图谱如何帮助 Agent 推理

### 假设 - 验证

Graph As Validator

**在知识图谱中找到根因 对象 B**

B 的确实有问题 找不到或无法验证

结论中明确"不确定"， 避免误导 B 指标完全正常

得到明确结论 继续分析其他根因 A 服务异常，怀疑根因 是 B 服务

![](image_81.png)

![](image_82.png)

## Harness 实践

### 上下文信息的选择和过滤

Metric：[timestamp , value] ，大部分时 间戳和数据值是不重要的，真正有用的是整 体趋势和异常点 Log：故障时刻，经常会瞬间产生大量重复

的错误日志

传统算法前置处理

趋势分析、异常点检测 日志聚类去重、关键词提取 大模型分析 最终结论

**通过工程和算法手段， 提升确定性，减少耗时和 Token 直接分析效率低下、浪费 Token**

![](image_83.png)

![](image_84.png)

## Harness 实践

### 可观测场景下 Single-Agent 的瓶颈

分析日志 再分析 trace

### 再分析事件 总结生成结论

### Single-Agent

Lost in the middle

上下文超限

![](image_85.png)

![](image_86.png)

## Harness 实践

### SubAgent 共享上下文

只提供必要的信息 MainAgent

生成共享上下文 SubAgent：日志分析

SubAgent：Trace 分析

SubAgent：事件分析

SubAgent：指标分析

共享上下文信息 故障背景 当前异常指标 故障对象元信息

业务知识库 …

MainAgent 总结生成结论

![](image_87.png)

![](image_88.png)

## Workflow vs Agent

### Workflow 仍有存在的意义

Workflow：解决"确定的问题" Agent：解决"不确定的问题"

- 提供结构化能力
- 确定性的场景从 Workflow 出发，约束流程不走偏
- Workflow as Skill
- 提供非结构化决策
- 长尾问题交给 Agent 自主规划解决
- 不是用 Agent 替代 Workflow，而是让 Agent 学会在合适的时候使用 Workflow

![](image_89.png)

![](image_90.png)

## Skill / Tool 的设计思考

### Skill 和 Tool 的设计和优化

Skill：面向任务，包含流程、经验和最佳实践 Tool：通用、单一职责、可组合

- 描述步骤和经验
- 确定性的逻辑，使用脚本实现，稳定性远好于直接用自 然语言描述
- ❌ "先调用 A，再根据 A 返回的 x 字段调用 B, …"
- ✅ "使用 python 执行 a.py"
- Agent-Friendly：语义清晰、参数复杂度低
- 非必要不加载，减少模型选择难度
- 安全边界：Ops Agent ≠ 通用 Agent，在灵

活性和安全中进行取舍

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

## Agent 的记忆系统

### Agent + Memory

故障现场、指标、日志、事件

SubAgent 结论 短期记忆 支持单次推理

知识图谱：下钻关系、拓扑关系

业务知识库、Skill：最佳实践、排障经验 结构化记忆 提供系统认知 长期记忆 跨事件复用，自我学习 历史 case：过去是否发生过类似故障？当

时的现场、上下文、对话内容 时间衰减、淘汰维护机制

![](image_95.png)

![](image_96.png)

# 03 Flashcat AI Agent 的落地实践

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

## Flashcat AI Agent 的落地实践

### 基于开源夜莺（Nightingale）实现的统一可观测性产品，包括完整的指标、日志、链路、事 件等维度的观测能力。

面向稳定性保障场景进行了增强，帮助用户快速发现故障，定位故障，是企业保障服务稳定

**运行的支撑平台。**

Flashcat 具备增强AI分析能力，加速故障的智能分析定位，已取得了实质进展，未来将在智 能化方向继续大力投入。

![](image_101.png)

![](image_102.png)

![](image_103.png)

## Flashcat AI Agent 的落地实践

**Flashcat AI Agent**

Metric Log Trace Event 数据集成

LLM AI 集成 Skill 灭火图：可视化的知识图谱 指标信息 下钻信息 拓扑关系 业务知识库

Agent Core ReAct Workflow Plan

### Memory

Context/Session Embedding/Graph

### File System

## Runtime

Tool Sandbox

Cron Scheduler

## Observability

数据生产、交互、应用 智能化闭环

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

## Flashcat AI Agent 的落地实践

### 接入数据

![](image_133.png)

![](image_134.png)

![](image_135.png)

## Flashcat AI Agent 的落地实践

### 创建知识图谱 - "灭火图"

![](image_136.png)

![](image_137.png)

![](image_138.png)

![](image_139.png)

## Flashcat AI Agent 的落地实践

### 知识图谱 - "灭火图"

![](image_140.png)

![](image_141.png)

![](image_142.png)

## Flashcat AI Agent 的落地实践

### 知识图谱 - "灭火图"

![](image_143.png)

![](image_144.png)

![](image_145.png)

## Flashcat AI Agent 的落地实践

### 基于知识图谱的故障定位

![](image_146.png)

![](image_147.png)

![](image_148.png)

## Flashcat AI Agent 的落地实践

### 基于自然语言的智能巡检

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

# 可观测性智能化未来效果展望 04

![](image_154.png)

![](image_155.png)

![](image_156.png)

![](image_157.png)

## 可观测性智能化的未来

### Vibe Coding 时代，可观测性越来越重要

- 开发范式变化：从"可控代码"到"概率系统"
- 面向可观测性的代码开发
- 从 review code 到 review observability data

### 可观测性系统的进化

- 基于反馈闭环持续优化
- 从"规则驱动"转向"经验沉淀 + 自我学习"
- 从"工具平台"到"智能中枢"

![](image_158.png)

![](image_159.png)

## 持续进化、自主学习的 Agent 基座

**反馈闭环 通过长期记忆，达到自主学习、自我进化的效**

果，通过丰富的"经验"进一步提升故障发现和定 位准确性 自主学习、持续进化 从故障 case 中进一步补全关联关系、记忆异常模 式，完善知识图谱数据

**数据自我完善**

从人工触发故障定位，到主动发现可疑故障，降 低告警遗漏风险 主动发现故障 基于观察和人类反馈，逐渐积累历史 case 经验， 形成长期记忆和知识 记忆、知识沉淀

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)
