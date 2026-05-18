<!-- Auto-extracted by KBase Mind from: 马云雷-AIOps Agent在运维RCA场景下的研发范式与数据飞轮实践.pdf | 16831 chars -->

## AIOps Agent在运维RCA场景的研发范式与 数据飞轮实践

### 马云雷

### 阿里云-云原生可观测-高级技术专家

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03 04 AIOps 业务场景介绍

UModel：构建数字孪生的世界模型

Benchmark：建立进化的基线

AgentLoop：从运行时数据到 Agent 可靠性飞轮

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

![](image_16.png)

![](image_17.png)

## AIOps业务场景介绍

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

## 算法驱动时代：

### · 核心方案：基于统计/ML算法/CNN模

型

· 典型能力：时序预测/异常检测/根因分 析

· 致命痛点：泛化能力差（单点能力,换场 景即失效） AIOps 发展历史和现状 AIOps 1.0 – 算法驱动时代(2018- 2023)

AIOps 2.0 – Agentic 系统化时代 (2023- Agentic 时代： 核心方案：Agentic 方式驱动探索与推理 典型能力：异构数据自主理解、按需读取上下 文 核心进化：从单点算法走向全局系统化工程 AIOps核心需求 可观测 异常检测 故障诊断 自动修复

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

## 能力说明 场景标签 健康巡检 根因定位

### 容量评估 变更分析

数据解读 趋势预测

模式分类 异常检测 噪声抑制 资源盘点 实体筛查 依赖梳理 关联分析

智能取数 数据审计 溯源取证

具备规划和推理能力，能排查复杂问题，给出决策建议 支持对多种可观测数据的解读和分析，从海量数

据中提炼关键信息

基于拓扑感知实体关系，支持根据实体检 索关联的可观测数据集

支持使用自然语言对日志/时序库的 SQL/PromQL 生成及原始数据查询

L4辅助 决策 L3深度洞察

### L2拓扑感知

L1 基础查询 AIOps 能力表和进化路径

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

## UModel · 统一数据模型 日志 指标 链路 事件 剖析 拓扑

基于大模型智能体协同与知识数据融合推理的智能运维

Memory · 记忆 Tools · 工具 LLM Planning & Reasoning · 任务规划

故障预警 工具集 故障诊断 工具集 故障定位 工具集 企业自建工具集 数据 工具集

通用算子 工具集 可观测算子 云原生知识库 工具集

上下文 短期记忆 长期记忆

企业自建知识库

工具编排 多智能体与人机协作

运维大模型 模型压缩 模型增强 权限 & 配额 观测/评估/数据集/调优

数字员工 & 多端支持 AgentLoop持续迭代 自研 Agentic AI：多智能体协同与知识融合推理

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

## AI-Native 研发范式下的三类挑战与解法

### 研发 测试 CI/CD 发布 观测

研发 离线评测 CI/CD 发布 观测 数据集 在线评测 传统研发范式 AI-Native研发范式

### 路径确定

测试覆盖率可以做到足够高 线上SLA相对有保障 模型结果的不确定性：

- 输出非确定、难以穷尽验证

### · 需要持续评测与回归 上下文获取的不确定性：

- 异构数据的理解难度
- 需要按需读取 挑战 1：上下文不完整 -\> UModel 让 Agent 读到异构上下文：Log / Trace / Metric / 配

### 置 / 拓扑 / 知识；

### 把碎片化数据统一为可检索、可推理的世界模型。 挑战 2：质量不可度量 -\> Benchmark

建立可测、可复现、可对比的任务与指标； 用离线评测和在线观测持续衡量真实质量。 挑战 3：迭代不可持续 -\> AgentLoop 让线上 Case、Trace、反馈持续回流； 沉淀高质量数据集，驱动上下文、模型与 Agent 持续优 化。

![](image_47.png)

![](image_48.png)

## UModelti构建数字孪生的世界模型

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## 10 UModel：解决上下文问题

走向 Production 的第一步，不是追更大的模型，而是把复杂的云原生世界描述清楚。 真实痛点：数据孤岛与语义缺失

拓扑盲区：日志、指标、链路彼此割裂，Agent 难以理解实体关系。 语义缺失：格式和系统常识不统一，模型容易在复杂诊断中"脑

### 补"。 破局之道：构建世界模型（UModel）

把日志、指标、链路、拓扑、变更、配置统一到同一套语义与格式。 从"看单点数据"变成"懂统一世界"，支撑诊断、影响分析、容量

### 评估。 核心价值：可复用的 Agent / Benchmark 底

座关系定义：实体拓扑给模型"导航仪"。 语义丰富：标准化指标和日志语义，降低 Agent 理解门槛。

UModel 是 AIOps 的"底座中的底座"：数据、知识、行动进入同一套模 型，Agent 和 Benchmark 才有复用基础。

![](image_54.png)

![](image_55.png)

![](image_56.png)

## 可观测世界模型UModel 应用示例

服务 服务 实例 数据库 K8s

Pod MySQL Redis K8s Node

DB错误 LogStore Redis访问日志 LogStore 业务日志 LogStore 变更事件 EventStore

CI/CD

Job 发布人 查看关联指标 问题根因 分析报错

发 现 问 题 查看关联事件 查看关联日志

Code Repo

K8s Deploy

K8s 集群

操作日志

LogStore

Redis指标 MetricStore

MySQL指标

MetricStore

业务指标

MetricStore Pod指标

MetricStore

Deploy指标

MetricStore ECS ECS指标

MetricStore 查看详细调用链 调用链

LogStore APM 技能 K8s 技能

kubectl 工具 集 Jira 工具集 CI/CD 技能 DBA 工具集

DBA 技能

怀疑&论证 业务 对象

K8s 技能

kubectl 工具 集

ENI ENI指标 MetricStore 主机事件 EventStore 云助手 工具集

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

## Benchmark：建立进化的基线

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

## 为什么做 Benchmark：Agent 质量没有基线，就没有工程化迭代

RCA 场景不是单题问答，而是多步诊断链路；没有可复现基线，每次优化都很难判断真实收益。 传统优化的问题 Benchmark 带来的基线

反馈慢

上线后依赖客户反馈或人工排查，问题发现慢，噪声也大。 归因难 改 Prompt、工具、策略之后，不知道影响范围，也不知道是哪一 步起作用。 回归缺失 修好一个 Bad Case，可能退化另一类 Case；没有稳定回归集，很

难规模化迭代。 真实任务 把复杂拓扑、脏数据、多类故障、多层 Ground Truth，沉淀成可

复现 Case。 统一指标

围绕检测、定位、证据、行动、验证建立统一度量，而不只看最终 答案。 持续回归 每次改动都能可对比、可复现、可追责，把优化从感觉变成数据。

Benchmark 的本质不是"打分"，而是把不可控的线上 RCA 经验转成可复现、可对比、可回归的研发反馈。

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

## 怎么做 Benchmark：从 Case 到评估闭环

把线上失败、仿真故障和专家经验统一成任务，再用自动执行、智能评分和研发闭环持续驱动迭代。

### 1 统一任务

Case 题库 / 故障注入 / Ground Truth UModel 对齐实体、关系与数据语义

### 2 自动执行

受控上下文与工具集 自动运行 Agent，捕获 Trace / Trajectory

### 3 智能评分

规则评估根因、证据、动作是否命中 LLM-as-a-Judge 评估推理质量

### 4 研发闭环

接入 CI/CD、发布门禁、失败建单 回流数据集，进入 AgentLoop

做 Benchmark 不是建一个静态榜单，而是让每次线上失败都能变成下一轮可验证的改进。

![](image_83.png)

![](image_84.png)

![](image_85.png)

## AgentLoop：在线持续迭代调优

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

## AgentLoop基于运行时数据的全链路数据飞轮

Agent Trace Metric Log

采集

DataSet LogStore 去重 清洗 分析

### 评估 观测 人工打标/加入数据集 人工打标/加入数据集 RL 回测 评估 部署

Benchmark 的瓶颈：

### · 数据是静态的

- 无法覆盖线上的所有

### case 运行时调优的三个方向：

### · 训模型

### · 调试Agent

- 上下文自动调优

### 具体任务：

· 观测实际运行的Case

· 收集 Good/Bad Case

· 积累数据集

· 反馈调优 在线数据飞轮： 全栈可观测 -\> 语义可观测 -\> 数据流水线 -\> RL 训练 -\> 在线/协同进化

![](image_91.png)

![](image_92.png)

## 构建 Agentic 观测底座：从全栈数据采集到高维语义洞察

### 全栈可观测

· IaaS & CaaS： 深度覆盖 GPU、 RDMA 网络、CPFS 存储等核 心算力指标与容器状态

· PaaS & MaaS ： 纳管大模型

推理/训练日志，及各核心 AI 组

件运行状态。

· APP： 深入 Agent 业务逻辑， 实现应用侧多轮交互与工具调用 的全链路追踪。 采集

· 统一标准： 深度融合高质量接入： 全面拥抱开源与低开销上报 OpenTelemetry协议，统一 Log / Trace / Metric 数据语义。

· 无侵入探针： 面向大模型量身定 制，无缝覆盖主流 Agent 框架， 实现业务零代码修改接入。

· 极致传输： 开源LoongCollector 高性能边缘采集，支持断点续传， 保障海量高并发日志的稳定上报。 观测

·兼容传统： 完整保留传统的微服务 调用关系与基础资源视图。

·面向 AI 应用的全新语义视图：

·Session： 完整还原用户与 Agent 的多轮对话历史。

·Topic： 按主题区分会话。

·Semantic Trace： 追踪长周期 、异步复杂任务的执行状态。

- Context： 深度解构大模型 Prompt & Response 及消耗细节。 精准还原 RAG 检索结果与 Tool Use 的实时上下文。 高质量接入：全面拥抱开源与 低开销上报 视角跃迁：从系统监控到 AI 开 发者 Debug 工作台 纵向打通：覆盖"算力-模型- 应用"的全栈感知

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

## 基于向量的语义分析能力：从指标观测到语义观测

LLM 应用的关键信息在 Prompt / Response / Trajectory 中；语义分析要同时解决"看得懂"和"大规模成本可控"。 为什么：观测对象变了

从指标到语义 传统指标能看到数量和耗时，LLM 日志

的核心信息在长文本语义里。 从单点到主题 同类问题需要语义搜索和聚类，才能发现 重复主题与共性失败。 从排查到闭环 语义标签、主题簇和相似 Case，会进入 后续数据集与 Benchmark。 怎么做：向量化分析链路

chunki ng -\>

tokeniz

e -\> batch -\> Embeddi

ng

向量索引 / 混合检索

面向两个核心任务 语义搜索 TopK / 阈值 向量聚类 主题 / 相似 Case 工程挑战：成本和吞吐

Embedding 是语义可观测的核心成本， 规模上来后，瓶颈会从算法变成吞吐和单 价。 GPU 批处理：打满负载 成本 0.01/M token 规模 日均 1 万亿 token

语义可观测的难点不是"能不能向量化"，而是在生产规模下把成本打下来。

![](image_104.png)

![](image_105.png)

## 语义可观测：开发者视角的Trace

### 传统 Trace：

### · 关注微服务视角

- 关注组件调用关系
- 关注延时等结构化信息 LLM 应用的数据特征：
- 主要信息在模型的输入输出中
- 长文本富含语义信息
- 关注Agent的执行轨迹 微服务视角 Agent 视角 重复 step 折叠
- 会话视图：关注用户角度的交互记录
- 主题视图：关注同一主题的交互记录
- 链路图：关注Agent的运行step和调用链路
- 上下文视图：关注模型输入输出的拆解和映射

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

## 从Trace到Trajectory：以标准化信息获得洞见

### Trajectory:

· 对 Agent 每一轮的信息进行标准化

· 标准化 MDP（State,CoT,Action,Observe)

· 关注轮次内的信息流动

· 关注轮次间的状态变化

· 标准化信息辅助 debug/后训练 传统 Trace:

· 关注调用关系

· 有 LLM 调用、工具调用、截图等 Trace MDP

RL Debug

无论for Human，还是for Agent，标准化都有利于降低熵

![](image_111.png)

![](image_112.png)

![](image_113.png)

## 构建高质量数据集：把运行时数据变成可训练资产

数据集不是日志归档，而是 AgentLoop 中用于回测、训练和上下文优化的核心资产。 从运行时数据到数据资产

## 1 标准化输入

Trace / Trajectory / Metric / Log Good/Bad Case / 人工反馈

## 2 清洗与标注

去重、过滤、质量评估 自动标注 + 人工复核

## 3 沉淀高质量样本

RL 数据集 / Benchmark 回归集 上下文召回样本 / 黄金轨迹

数据集质量决定后续 RL、回测评估和上下文召回的上限。

运行时数据 -\> 标准化轨迹 -\> 高质量样本 -\> 回测 / RL / 召回优化

![](image_114.png)

![](image_115.png)

![](image_116.png)

## 流水线核心挑战和方案：漏斗式降低大模型调用量

核心原则：低成本算子前置，只把高价值和高不确定样本送入昂贵模型与人工环节。 从全量运行时数据到高质量数据集

原始运行数据 Trace / Log / Metric / Feedback 全量

精确去重 / 模板去重 先过滤重复样本和稳定模板 CPU

采样 / 近似去重 控制进入后续链路的数据规模 CPU

小模型预筛 / 规则评估 低成本判断质量、主题和风险 小模型

大模型评估 /

Agentic 标注 高价值 / 高不确定样本 大模型 人工复核 关键样本专家确认 人工

输出：高质量数据集 / Benchmark 回归集 / RL 样本

落地系统 降本来自顺序：先去重和采样，再小模型筛选，最后才进入大模型与人工。

![](image_117.png)

![](image_118.png)

![](image_119.png)

## RL训练解决方案

### RL 设计： 1. 一键对接数据集 2. Rollout,Train 无状态API化， 采用池化GPU 3. Reward沙箱化运行 4. 客户端负责整合训练流程

### 池化RL设计的优势： 1. 多租户分时利用GPU，降低成本 2. GPU无状态，GPU/CPU任务解耦

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

在线实时调优：Agent的在线进化 两个趋势： 1. 模型能力越来越强 2. Agent架构标准化 仍存在的问题： 1. Agent在企业内场景 仍面临工具和知识的 短板，需要探索和试 错 2. 企业内的数字员工缺 乏信息共享 研发 运行 日志 数据集 Skill 训模型 改代码 离线调优 在线调优

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

## 企业级数字员工的协同进化

### Agent 数字员工的协同进化： 1. 黄金轨迹 2. 工具调用经验 3. 数字员工 Agent 共享信息

### 4\. 权限管控 Agent Agent AgentLoo p 数据采集 数据采集 数据采集 Skill 分发 数字员工协同进化

### 成功率 推理步数 Token消耗

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

## 总结

### UModel 解决语义和上下文问题 统一日志、指标、链路、事

件、拓扑 让 Agent 从"看数据"到 "懂世界" 为 Benchmark 和 Agent 复用上下文 Benchmark 建立质量基线 真实环境 + 任务 + 指标 可对比、可复现、可闭环 从凭感觉优化到可量化迭代 AgentLoop 形成运行时数据飞轮 Trace -\> Trajectory -\> 高 质量数据集 漏斗式流水线降低模型调用 成本 RL、在线进化、协同进化持 续优化

从统一世界模型，到可度量基线，再到可持续优化的 AIOps Agent 工程闭环。

![](image_132.png)

![](image_133.png)

![](image_134.png)

# THANKS

![](image_135.png)

![](image_136.png)

![](image_137.png)

![](image_138.png)

![](image_139.png)
