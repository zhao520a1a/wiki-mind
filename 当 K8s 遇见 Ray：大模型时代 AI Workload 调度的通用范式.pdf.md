<!-- Auto-extracted by KBase Mind from: 当 K8s 遇见 Ray：大模型时代 AI Workload 调度的通用范式.pdf | 21640 chars -->

# 当K8s遇见Ray

## 宋顾杨 腾讯TEG Ray引擎负责人

### Ray开源社区Committer

### 大模型时代 AI Workload 调度的通用范式

## 李冲 博士

### 腾讯 高级工程师 Ray开源社区调度专家

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

## 目录 01 02 03 04 05 AI 基础设施技术栈发展趋

### 势 Ray-based AI workload 调度

### K8s + Ray 调度通用范式

### K8s + Ray 在腾讯内的落地实践

## 未来展望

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

![](image_18.png)

![](image_19.png)

# AI基础设施技术栈发展趋势

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

## Open Source Landscape

### github.com/antgroup/llm-oss-landscape

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

## Pod 1 Pod 2 …… Pod N

Ray-based Infra K8s Ray Core Ray Data Ray Train Ray Serve PyTorch vLLM Data Processing

### PretrainingPosttrainingServing&

Inference

LLM apps

& Agent Agentic RL

Pytorch vLLM

### Ray

### K8s

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## vLLM + Pytorch + Ray + K8s

### Ray Summit 2025

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

## 社区活跃度

5年趋势

**vLLM：增长最迅猛，2025年达到 8,627 commits，显示出极高的社区活跃度**

Verl ：作为新星项目，2025年实现爆发式增长，潜力巨大 Kubernetes ：从高速扩张期过渡到成熟稳定期，社区持续活跃（年均7587commits）

Ray ：保持高位稳定，持续活跃，是 AI 基础设施的重要组成部分

Spark ：表现稳健，作为大数据领域的基石，维护力度依然强劲 Flink ：呈现明显下降趋势，进入成熟稳定期，开发重心可能转向维护

**年度 Commits 统计详情**

项目 2021 2022 2023 2024 2025 总计 Kubernetes 9,037 7,169 7,511 7,082 7,137 37,936 Ray 3,988 4,680 4,766 3,195 5,136 21,765

Flink 4,085 3,218 2,036 1,734 1,096 12,169

Spark 3,085 3,218 4,109 3,762 3,410 17,584 vLLM - - 614 3,361 8,627 12,602 VERL - - - 50 1,808 1,858

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

## More Open Source project

Data-processing Data-Juicer 5.8k Daft 5.1k Nettio Curator 1k+ RayDP 360 DeltaCat 267 Cosmos Curate

### 137 Pre-training Post-training（RL） veRL 18.6k OpenRLHF

8.9k SLIME 3.5k AReaL 3.4k ROLL 2.7k SkyRL 1.5k Nettio-RL 1.3k Serving & inference

vLLM 50k+ AIBrix 4.6k Ray Serve Built-in

LLM-apps & Agents

ROCK 318 Agentic-Ray 100+

Syftr

### 326 Powered by Ray Data Built-in

### Ray Train Built-in DLRover 1.6k

### Ray 周下 载量 趋势

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_51.png)

![](image_52.png)

![](image_54.png)

![](image_55.png)

![](image_57.png)

![](image_58.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_71.png)

![](image_72.png)

![](image_74.png)

![](image_75.png)

![](image_77.png)

![](image_78.png)

![](image_80.png)

![](image_81.png)

![](image_83.png)

![](image_84.png)

![](image_86.png)

![](image_87.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_123.png)

![](image_125.png)

## Ray 国内落地情况

核心场景：多模态数据处理 (国内头部科技公司广泛使用) 强化学习 (RL) 在线推理 (Inference) 云服务 (Cloud)

**蚂蚁集团特色场景 在线学习 图计算**

搜推离线索引 隐私计算

其他细分场景

Agent Sandbox

阿里巴巴 预训练 (Pre-training)

Bilibili 流批一体 (Streaming/Batch)

小红书 蚂蚁 阿里 蚂蚁 字节 阿里 腾讯

蚂蚁 华为 字节 腾讯 阿里 字节 深度求索 月之暗面

### Powered by 华为 腾讯

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_131.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

![](image_139.png)

![](image_141.png)

![](image_142.png)

![](image_144.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_150.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

![](image_156.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

![](image_164.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

![](image_170.png)

![](image_172.png)

![](image_174.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

# Ray-based AI workload 调度

![](image_197.png)

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

## AI Workload：多模态数据处理

## 异构资源

### · CPU 密集型：抽帧/格式转换

### · GPU 密集型：OCR/ASR/模型推理 动态分配

- 各阶段动态调整资源量/并发度
- 背压感知 + 自动扩缩 高容错

## CPU

### 预处理

GPU 预处理 GPU 模型推理 CPU Output 批 量 数 据 Resource Pool (CPU + GPU + memory)

· 局部故障：OOM, GPU error, pod 回收, etc. · 局部故障 Pipeline 重启

· 容错粒度：Stage/Pod/进程

![](image_203.png)

![](image_204.png)

![](image_205.png)

![](image_206.png)

![](image_207.png)

![](image_208.png)

## AI Workload：强化学习

## 4 多角色

### · PPO: Actor, Critic, Reward, Reference

### · 独立的 运行时, 并行策略，资源需求

## HybridFlow: A Flexible and Efficient RLHF Framework,

### EuroSys'25

非线性流水线

- 任务在角色间多播传递 多个异构角色 (Runtime \* Parallelism \* Resources ) 的协同调度

![](image_209.png)

![](image_210.png)

![](image_211.png)

![](image_212.png)

![](image_213.png)

![](image_214.png)

![](image_215.png)

## AI Workload：强化学习

## 低灵活性 自然表达异构角色 低容错 单点故障 通信组崩溃

### · Pathways: Asynchronous Distributed Dataflow for ML, Proceedings of 5th

## MLSYS Conference

### Single-Controller (MPMD)

· 中心 Driver + 异构角色

· 中心 Driver：全局视角，统一编排跨角色任务流

· 角色内部保持 SPMD

· 角色粒度独立容错

Multi-Controller (SPMD)

- 用于主流分布式训练框架 (FSDP, Megatron, etc.)
- 同构进程，同步 Barrier, 集合通信

## 无全局视角

跨角色编排任务流

- HybridFlow: A Flexible and Efficient RLHF Framework, EuroSys'25

![](image_216.png)

![](image_217.png)

![](image_218.png)

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

## AI Workload：调度需求

## 4 异构资源

### · 管理与调度 CPU、GPU 等多种异构计算资源

## 动态分配

### · 根据实时负载，动态分配计算资源 Single-Controller

### · 原生支持 MPMD, 统一编排任务流

## 高容错

### · 局部故障不影响全局任务，自动重新调度 + 恢复状态

![](image_224.png)

![](image_225.png)

![](image_226.png)

![](image_227.png)

![](image_228.png)

![](image_229.png)

![](image_230.png)

## Ray：编程 API 示例

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

![](image_237.png)

![](image_238.png)

![](image_239.png)

![](image_240.png)

![](image_241.png)

![](image_242.png)

![](image_243.png)

![](image_244.png)

![](image_245.png)

![](image_246.png)

![](image_247.png)

![](image_248.png)

![](image_249.png)

![](image_250.png)

![](image_251.png)

## Ray：调度能力

## 异构资源 动态分配 高容错 Single-Controller

![](image_252.png)

![](image_253.png)

![](image_254.png)

![](image_255.png)

![](image_256.png)

![](image_257.png)

![](image_258.png)

![](image_259.png)

![](image_260.png)

![](image_261.png)

![](image_262.png)

![](image_263.png)

![](image_264.png)

![](image_265.png)

![](image_266.png)

![](image_267.png)

![](image_268.png)

![](image_269.png)

![](image_270.png)

![](image_271.png)

![](image_272.png)

## Ray：调度能力

## 异构资源 动态分配 高容错 Single-Controller

![](image_273.png)

![](image_274.png)

![](image_275.png)

![](image_276.png)

![](image_277.png)

![](image_278.png)

![](image_279.png)

![](image_280.png)

![](image_281.png)

![](image_282.png)

![](image_283.png)

![](image_284.png)

![](image_285.png)

![](image_286.png)

![](image_287.png)

![](image_288.png)

![](image_289.png)

## Ray: Driving RLHF Workload

## https://verl.readthedocs.io/en/latest/hybrid_flow.htmlfioverall-execution-diagram

异构角色：decorated by ray.remote 异构资源调度 Ray Driver: 编排/分发任务

![](image_290.png)

![](image_291.png)

![](image_292.png)

![](image_293.png)

![](image_294.png)

![](image_295.png)

![](image_296.png)

## Ray：Overall Architecture

### Worker Node Object Store

## (Shared Memory) Driver Worker Raylet

### Head Node Global Control Storage

Backend Storage Dashboard Worker Node Object Store (Shared Memory) Worker Worker

Raylet 集群元数据管理 分布式调度 + 本地进程管理 调度决策：选择Worker Node 创建计算单元 (进程) 调度策略: · Round-Robin

· 堆叠水位

· Node Affinity

· Label Affinity

## · Gang Scheduling

### · Data Locality 远程调用 (gRPC/RDMA)

![](image_297.png)

![](image_298.png)

![](image_299.png)

![](image_300.png)

## 分布式计算引擎对比: 调度能力

### Spark Flink PyTorch Ray 计算范式 BSP (批处理) 流式 SPMD 无范式 (通用分布式) 异构资源 有限 不支持 不支持 支持

## (进程粒度异构资源需求) 动态分配 不支持 (静态 DAG)

不支持 (静态 DAG) 不支持 (静态通信组) 支持 (动态创建/销毁进程) 容错 粗粒度 (RDD Lineage 重算) 粗粒度 (Checkpoint 回滚) 粗粒度 (整组重启) 细粒度 (进程级重启) Single-Controller 支持 支持 不支持 支持 Ray: 最大程度满足 AI workload 调度需求

![](image_301.png)

![](image_302.png)

![](image_303.png)

![](image_304.png)

![](image_305.png)

![](image_306.png)

![](image_307.png)

![](image_308.png)

![](image_309.png)

# K8s + Ray 调度通用范式

![](image_310.png)

![](image_311.png)

![](image_312.png)

![](image_313.png)

![](image_314.png)

![](image_315.png)

## Ray: 部署方式

### AWS Microsoft Azure Google GKE

### 国外三大主流云厂商齐聚Ray Summit，探讨 K8s + Ray 云服务

![](image_316.png)

![](image_317.png)

![](image_318.png)

![](image_319.png)

![](image_320.png)

![](image_321.png)

## Ray: 生产环境快速落地

大规模资源池统一管理

需要 K8s 作为底层基础设施

容器化部署、服务发现、存储编排

监控、运维、权限体系

![](image_322.png)

![](image_323.png)

![](image_324.png)

![](image_325.png)

![](image_326.png)

![](image_327.png)

## K8s & Ray: 职责分工

### K8s Ray

定位 集群基础设施层 应用计算引擎层

资源管理 大规模物理节点资源 Ray cluster (pod 组网) 资源

生命周期管理 容器/Pod Worker 进程

调度 Pod → 物理节点 Worker 进程 → Ray Node (Pod)

弹性 Cluster Autoscaler Ray Autoscaler

接口 YAML 声明式 Python 编程式

![](image_328.png)

![](image_329.png)

![](image_330.png)

![](image_331.png)

![](image_332.png)

![](image_333.png)

## K8s & Ray: 协同调度

## KubeRay Operator: 连接 K8s 与 Ray 的

### 桥梁 Physical Resources

## (CPU/GPU/MEM/Disk,

### etc.)

## K8s Cluster KubeRay Operator

### Ray Cluster

### Head Node Worker Node

### AI Workload

Data Proc Inference Training

Ray Scheduler CRD 功能 描述

RayCluster 集群管理 声明式创建/删除 Ray 集群，管理 Ray node 对应的

Pod 配置，支持自动扩缩容 RayJob 作业管理 自动创建 RayCluster → 提交 Job → 执行完毕 →

### 自动回收集群。适合批处理/一次性任务

RayService 服务管理 部署 Ray Serve 在线服务，支持滚动升级和流量管理。

### 适合在线推理 K8s: 分配资源给 Ray

Ray: 分配资源给任务

![](image_334.png)

![](image_335.png)

![](image_336.png)

![](image_337.png)

![](image_338.png)

![](image_339.png)

![](image_340.png)

![](image_341.png)

# K8s + Ray 在腾讯内的落地实践

![](image_342.png)

![](image_343.png)

![](image_344.png)

![](image_345.png)

![](image_346.png)

![](image_347.png)

## 腾讯 TEG Ray 平台架构

R a y 平 台 架 构 多模态数据管道 数据平台 强化学习训练 在线PD分离推理 广告样本与训练 因果推断 ComfyUI

机器学习平台 Ray 调度内核

### 分布式调度 异构调度 数据面调度

通用分布式

## 数据处理

Ray Data Iceberg 开放湖仓 流式处理

通用分布式 训练

### Ray Train 故障检测 自动续训

通用分布式 在线服务 Ray Serve 负载均衡器 服务发现与编排

DAGFlow 离在线一体

### 峰峦

K8S 云原生架构 kuberay 联邦调度

CPU、GPU、XPU… GPU 在离线混部 弹性、潮汐资源 单层联邦调度 双层联邦调度 全局智能调度

![](image_348.png)

![](image_349.png)

![](image_350.png)

![](image_351.png)

![](image_352.png)

![](image_353.png)

![](image_354.png)

![](image_355.png)

![](image_356.png)

![](image_357.png)

![](image_358.png)

![](image_359.png)

![](image_360.png)

![](image_361.png)

![](image_362.png)

![](image_363.png)

![](image_364.png)

![](image_365.png)

![](image_366.png)

![](image_367.png)

![](image_368.png)

![](image_369.png)

![](image_370.png)

![](image_371.png)

![](image_372.png)

![](image_373.png)

![](image_374.png)

![](image_375.png)

![](image_376.png)

![](image_377.png)

![](image_378.png)

![](image_379.png)

## 云原生联邦架构

### 腾讯内云原生环境特点

### \- 大规模云原生基础设施通常存在联邦架构

- 生产环境存在上百个 K8S 物理集群
- CPU算力 和 GPU算力的物理集群隔离

### \- Data平台和AI平台底层两套基础设施

Ray落地挑战：融合计算的范式与算力基础设施的矛盾

\- "CPU + GPU"统一调度难

\- "数据处理 + 推理" 融合计算难

### \- "Data + AI"统一平台难

虚拟集群统一接入 apiserver scheduler

proxy

apiserver syncer aggr-apiserver

### workload-syncer translator

### workload- scheduler workload

s pods policy workload s controll

er 统一资源湖 峰峦联邦方案：单层/双层调度，支持

### 不同业务场景 在线资源  统一管理高优、低优、异构资源

 多种手段挖掘在线空闲资源，进一步扩充资源 供给 GPU 集群

GPU 集群

GPU 集群 GPU 集群

### GPU 集群 GPU 集群 CPU 集群

CPU 集群

### CPU 集群

### CPU 集群 CPU 集群

CPU 集群 CPU 集群 CPU 集群 CPU 集群

CPU 集群 CPU 集群 CPU 集群 峰峦 K8s 联邦架构

### AI资源 大数据资源 低优算力资源

![](image_380.png)

![](image_381.png)

![](image_382.png)

## 云原生联邦架构

## 核心需求是要实现Ray跨K8S集群的联邦调度

K8S-CPU集群K18S-CPU集群2K8S-GPU集群

Po d Po d Po d Po d Po d Po d Po

d Po d Po d 二层 Ray 调度 Cluster Ray Cluster 调 度 器 创建Ray集群 二层调度方案 创建Deployment K8S-CPU集群K18S-CPU集群2K8S-GPU集群

Po d Po d Po d Po d Po d

Po

d Po d Po

d Po d deployment Ray Cluster

standalone组网方案 deployment deployment

平台 创建Ray集群 kuberay联邦 K8S-CPU集群K18S-CPU集群2K8S-GPU集群 Po d Po

d Po d Po d Po d Po d Po d Po d Po d Sub-Ray Cluster Ray Cluster 创建Ray Cluster 平台 创建Ray集群 Sub-Ray Cluster Sub-Ray Cluster

### kuberay kuberay kuberay

### 放弃kuberay，形成了"K8S + 中 间层 + Ray"三层调度系统，复杂 度增加 放弃kuberay 继承原生kuberay的Cluster/job管 理、autoscaling、history server管 理等能力

![](image_383.png)

![](image_384.png)

![](image_385.png)

![](image_386.png)

![](image_387.png)

![](image_388.png)

![](image_389.png)

![](image_390.png)

![](image_391.png)

![](image_392.png)

![](image_393.png)

![](image_394.png)

## 云原生联邦架构

### 基于 virtual kubelet 的架构 Data Infra、AI Infra 分离架构

最大瓶颈：一个 Pod 对应一个 AI 服务

最大支持 2k 卡 演进 新一代架构

**Kuberay 联邦架构 Data + AI Infra 统一架构**

支持 1w 卡以上 (规模提升5倍+)

![](image_395.png)

![](image_396.png)

![](image_397.png)

![](image_398.png)

![](image_399.png)

![](image_400.png)

![](image_401.png)

![](image_402.png)

![](image_403.png)

## K8s + Ray 协同方向一：跨层弹性调度

### 业务场景：多模态数据处理（离线推理） 业务痛点：资源配置和任务画像不匹配

### （2）用户资源选择很难顾及运⾏时效率 华南 CPU Pods

预处理 IO 瓶颈 华北 GPU Pods 推理 华南 GPU Pods

预处理 推理

CPU 瓶颈

（1）通过人工配置异构资源折算产能，不准确且效率低

混部 GPU \* ?卡 \* ?台 高优 GPU \* ?卡 \* ?台

### 混部 CPU \* ?核 \* ?台

高优 CPU \* ?核 \* ?台

\+= ？亿 / 天 产能 如何评估 CPU 预处理

## GPU

模型

GPU 模型 CPU 后处理

**批 量**

数 据

![](image_404.png)

![](image_405.png)

![](image_406.png)

![](image_407.png)

![](image_408.png)

![](image_409.png)

![](image_410.png)

![](image_411.png)

![](image_412.png)

## K8s + Ray 协同方向一：跨层弹性调度

### 解决方案

运行时 资源调整

运行时 故障检测 运行时 产能评估 算子 + 预期产能

![](image_413.png)

![](image_414.png)

![](image_415.png)

![](image_416.png)

## K8s + Ray 协同方向二：跨层自动化容灾

### 业务场景：强化学习 业务痛点：任务对故障敏感，缺乏故障感知能力

### （1）Ray RL 框架层无法感知 K8S 算力层故障

K8S 算力层

RL 框架层 训练

故障卡导致任务 失败 人工确认

原因 重启 任务

故障感知 故障GPU卡屏蔽

故障处理时间长

### （2）Ray RL 框架层无法参与 K8S 算力层故障机发现

K8S 算力层 RL 框架层 训练任务1 故障卡导致任务

失败

未感知故障卡

训练任务2 同一张故障卡

导致任务失败

同一故障卡导致多个任务失败

Pod 1 Pod 2 …… Pod N

![](image_417.png)

![](image_418.png)

![](image_419.png)

![](image_420.png)

![](image_421.png)

![](image_422.png)

## K8s + Ray 协同方向二：跨层自动化容灾

### 解决方案

### K8s apiserver kuberay

### Ray Cluster

日志服务

### Ray Dashboard Train Monitor

Dashboard Agent Dashboard

### Agent 同步日志 标记故障机 节点内故障感知 节点内故障感知

训练任务故障感知

### Head

worker worker 训练任务 重启 故障机替换 算力

故障感知 标记故障机 故障机替换 替换续训

### 故障标记

故障感知 训练自动化容灾 节点内感知 任务级感知 算力层感知 Ray集群内标记

K8S 算力层标记

## 故障机替换

### 任务重启续训

![](image_423.png)

![](image_424.png)

![](image_425.png)

![](image_426.png)

![](image_427.png)

![](image_428.png)

![](image_429.png)

![](image_430.png)

![](image_431.png)

![](image_432.png)

![](image_433.png)

![](image_434.png)

![](image_435.png)

# 未来展望

![](image_436.png)

![](image_437.png)

![](image_438.png)

![](image_439.png)

![](image_440.png)

![](image_441.png)

## 腾讯TEG

### Ray 面向多模态数据处理、预训练、强化训练、在线

推理、Agent应用等场景，建设更通用的分布式 底座和平台，强化调度、通信、存储等通用分布 式能力 更通用的分布式底座 We are hiring 欢迎联系 更强的技术团队 目前实现的 kuberay 联邦架构需要接入层感知， 不是一个完全的联邦调度方案；未来需要收敛到

## K8S + Ray 技术栈内部，增强易用性和普适性

### 更原生的Ray联邦架构

在 训练 + 推理 统一到 Ray 计算范式的基础上， 解决Agentic RL 场景更广泛的调度统一问题，如 Agent和Sandbox运行环境 更统一的Agentic RL Infra 未来展望

![](image_442.png)

![](image_443.png)

![](image_444.png)

![](image_445.png)

![](image_446.png)

![](image_447.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_448.png)

![](image_449.png)

![](image_450.png)

![](image_451.png)

![](image_452.png)
