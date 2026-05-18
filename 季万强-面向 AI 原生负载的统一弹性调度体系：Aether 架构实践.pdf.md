<!-- Auto-extracted by KBase Mind from: 季万强-面向 AI 原生负载的统一弹性调度体系：Aether 架构实践.pdf | 12296 chars -->

## 面向 AI 原生负载的统一弹性调度体系： Aether 架构实践

### 季万强

京东零售 高级技术专家

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 团队介绍

### 京东零售九数AI平台

### 九数是京东零售的AI基础设施平台，服务于零 售算法团队，为AI研发全链路提供底层算力、 引擎、平台能力，支撑算法团队的模型开发与 训练推理，提高研发效率，支撑业务增长。

![](image_5.png)

![](image_6.png)

![](image_7.png)

### 目录

01 02 03

04

05 背景与痛点

整体架构设计

## 关键技术挑战

### 业务落地实践

### 总结与展望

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

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

## 背景与痛点

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

### AI原生工作负载的"三驾马车"

### 高吞吐·高算力·低延迟

### 数据处理：高吞吐 · 并行清洗 · 特征工程

高吞吐并行处理，以数据管道为脉络，完成清洗、标注与特征工程，将原始数据转化为

### 高质量"燃料" 模型训练：迭代调优 · 算力密集 · 反向传播

算力密集的迭代探索，在反向传播中驱动参数寻优，于精度与泛化间反复博弈， 追求最优收敛

### 模型推理：低延迟 · 高并发 · 资源弹性

低延迟响应的实时推演，以轻量化部署承载高并发请求，将训练成果转化为业务价值输 出。

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

### 推理服务白天承载高并发

流量，训练任务夜间抢占 算力资源。训推混部场景 下，潮汐式负载波动引发 资源争抢，如何在保障推 理延迟SLA的同时实现训 练任务的高效利用，成为 调度系统的核心矛盾。 时间复用 万卡级集群中，GPU/NPU 故障、显存ECC错误、网 络丢包等硬件异常从"偶 发 事 件 " 变 为 " 常 态 存 在"。训练任务频繁中断 需检查点恢复，推理节点 抖动影响服务可用性，集 群需具备自愈与韧性调度 能力。常态故障 分布式训练需整卡甚至整 机规格，而集群中大量单 卡、半卡等碎片化资源无 法被大任务有效利用。资 源看似充裕却"看得见用 不上"，导致整体利用率 陷入瓶颈，亟需精细化调 度与碎片聚合能力。 空间错配 集群混部多厂商、多代际 的GPU与NPU，算力规 格、显存容量、算子兼容 性各异。上层框架需适配 底层硬件差异，调度系统 需在异构资源池中实现统 一抽象与智能分配，复杂

### 度呈指数级上升。 硬件多样性

### 训推集群面临的痛点

![](image_36.png)

![](image_37.png)

### 弹性调度架构的关键特性

## 条件 何时触发

### 定义扩缩容的触发机制，

### 是弹性的"感知层" 策略

如何执行 定义扩缩容的行为模式， 是弹性的"决策层" 粒度 以何粒度 定义扩缩容的最小操作单 元，是弹性的"执行层" 速度 多快完成 定义扩缩容的时间响应特 性，是弹性的"效率层"

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

## 整体架构设计

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

### 调度整体架构全景图

Connection Layer Connection

Global Scheduling Layer Job Management Layer Resource Layer Interface Layer

Connection Connection Strict FIFO Best Effort FIFO Gang

REST APIs Aether Job Kubeflow Job Ray Cluster Deployment JDOS K8s Cloud KV DB

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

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

### 如何实现大模型训练、推理、服务的弹性调度和SLA保障

### 用户提供模型、数据/QPS

生成SLA规则 提交任务 终止提交

任务调度 运行时保障与自愈 用户预期 需求

符合 不符合 动态SLA规则

- 人工设置：根究经验预先配置计算所需要的全部卡时
- 自动生成：依据模型复杂度、数据特征等多维指标

1 自适应资源调度

- 资源智能预测：基于集群空闲资源与在线服务的资源需求
- 智能弹性伸缩：基于SLA规则及资源画像，自动实现弹性伸缩

2 3 预测性保障与自愈

- 故障检测：及时发现故障机并将其隔离
- 自动容错：节点故障后可以继续运行
- 弹性计算：可以随时增减作业的节点数量

![](image_71.png)

![](image_72.png)

### 工作流编排 DAG

状态机

规则管理 规则知识库 数据分析器 模型分析器 触发器 资源预测与编排

资源预测模型 任务协调器

资源冲突仲裁 调度器插件 优先级队列插件

资源预留插件

负载感知插件 Aether-Driver（主节点）

探针 计划器 调度器

Aether-Executor（工作节点） 指标采集 进程监控 弹性组网

Ray Aether Brain

弹性调度核心引擎 SLA规则引擎 调度编排引擎 Aether - 弹性计算引擎

![](image_73.png)

![](image_74.png)

### 九 数 机 器 学 习 平 台

1\. 选择模型、数据 SLA规则引擎 调度编排引擎 元数据湖

2\. 生成SLA规则

3\. 返回SLA结果 4. 提交弹性作业

- a. 查找规则 b. 返回规则

5\. 查询作业状态

弹性计算引擎

调度插件

- c. 调用插件 d. 返回结果 2.1 获取元数

据 2.2 返回元数据

样本数据

模型

- e. 创建弹性作业
- f. 监听作业状态 开源框架
- g. 调谐弹性作业 9N LLM 9N Tritum

自研框架 弹性调度核心引擎交互流程

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

![](image_83.png)

### 调度编排引擎核心组件

调度器插件 优先级队列插件

### 资源预留插件

负载感知插件 工作流编排 资源编排 调度器框架

Enqueue 选择作业 DAG 触发器 资源预测

模型 …… Pre Post 作业打分

绑定到集群 资源预占 部署分发

作业历史 工作流编排

- 触发器：条件、定时等
- DAG：完整描述作业的DAG图

调度器框架

- 入队阶段：全局队列统一管理作业
- 排序阶段：排序 + 打分
- 绑定阶段：绑定到具体的K8s集群

2 3 资源编排

- 资源预占：预占K8s集群的资源
- 部署分发：分发到K8s集群

![](image_84.png)

![](image_85.png)

### Aether 核心架构图

Brain Engine Executor Manager

Executor Executor Global Serve Driver Node

Worker Node Proc Proc

Worker Node Proc Proc KV DB

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

### Aether 核心组件

### Brain

- 作业历史服务：收集Aether Job执行历史

Driver

- 优化器：请求Brain获取优化后的参数或资源配比
- 计划器：生成逻辑执行计划
- 调度器：输入执行计划进行调度执行 2 3 Executor
- 弹性组网：分布式动态组网
- 进程监控：训练、推理、服务进程
- 指标采集：负载指标、硬件指标等

Brain 作业历史服务

### Driver Executor

参数优化服务

资源优化服务 智能代理服务 指标采集

进程监控 健康检查 优化器 调度器 计划器

Ray K8s …… 探测器 弹性组网

![](image_99.png)

![](image_100.png)

## 关键技术挑战

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

### Aether 云原生融合

Ray Worker Node Ray Worker Node

弹 性 作 业 资 源 控 制 器 1. 创建弹性作业 Aether Brain KubeRay

2\. 获取作业的资源计划 3. 返回作业的资源计划

4\. 创建Job/Cluster资源

Ray Head Node 6. 提交一个Ray作业 5. 监听Job/Cluster的状态 4.1 创建Ray Head Node Ray Worker Node Aether Driver 4.2 创建Ray Worker

Node

- a. 创建Aether Driver
- b. 上报作业的运行时数据

Aether Executor

- c. 创建Executor d. 上报状态 Ray Worker Node Aether Executor
- d. 上报状态 Procs
- e. 启动并监听

![](image_106.png)

![](image_107.png)

![](image_108.png)

### Aether 动态资源优化与调度

Brain Engine Executor

Manager Executor Executor

Global Serve Driver Node

Worker Node

Proc Proc

Worker Node Proc Proc

KV DB

1\. send resource

plan

2\. create/reclaim

3\. register/unregister

parser scheduler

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

### Aether 自动故障检测与隔离

Brain Engine Executor Manager

Executor

Executor Global Serve Driver Node

Worker Node Proc Proc

Worker Node Proc Proc KV DB collector

{ "gpu": [ "xid", "ecc", "connection"

],"npu": [ "ddr", "hbm", "network"

] } 2. report and request new

1\. isolation

3\. create new 4. report

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

![](image_138.png)

### Aether 动态组网与拓扑自愈

Brain Engine Executor Manager

Executor Executor Global Serve Driver Node

Worker Node

Proc Proc

Worker Node Proc Proc KV DB ElasticAgent

ElasticAgent

collector 1. isolation

2\. report

3\. reclaim/relaunc

5\. unreg

h ister 6. new 7. register

8\. launch worker report

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

### Aether 动态组网与拓扑自愈

启动worker的时序图 节点状态转换图

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

## 业务落地实践

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

### 落地实践：京东零售 – 训练、批量推理、PD分离

某弹性推理作业的扩缩频率 某个集群提供的弹性卡时

训练：有效训练时间占比（ETTR）提升至 97% 批量推理：端到端任务处理时间缩短 10%，资源成本降低 30%

模型服务：部署 PD 分离服务的端到端效率提升 5%

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

## 总结与展望

![](image_168.png)

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

### Aether Roadmap

v0.1

- 弹性推理支持9N-LLM、 vLLM
- 故障诊断支持GPU v0.2
- 弹性训练支持9N-LLM、PyTorch
- 故障诊断支持NPU

### v0.3

### · 支持PD分离部署

### · 支持配置文件的动态更新

v0.4 v0.5

- 弹性推理任务支持异构卡
- 支持aether checkpoint异步保存
- 社区开源第1个版本
- 故障诊断支持更多国产卡

![](image_173.png)

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)
