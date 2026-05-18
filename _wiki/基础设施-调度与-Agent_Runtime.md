---
title: 基础设施、调度与 Agent Runtime
description: 深入探讨 AI 时代的基础设施架构，涵盖 K8s + Ray 调度范式、统一弹性调度体系、Agent Runtime 设计、可扩展运行环境等关键技术
tags:
  - AI基础设施
  - K8s调度
  - Ray
  - AgentRuntime
  - 弹性调度
  - Serverless
  - 沙箱隔离
sources:
  - 当 K8s 遇见 Ray：大模型时代 AI Workload 调度的通用范式.pdf
  - 季万强-面向 AI 原生负载的统一弹性调度体系：Aether 架构实践.pdf
  - 吴杰-从烟囱到积木：基于 openYuanrong 的 AI Infra 实践.pdf
  - 陶宇田-OpenSandbox：重新思考 Agent 时代的 Runtime.pdf
  - 赵庆杰-从一次会话到亿级并发：构建可扩展、可隔离的 AI Agent 运行环境.pdf
  - From Computer Use to Datacenter Use for AI.pdf
  - 陈彪-ZillizTown：基于 Milvus 与 Claude Code 打造企业版 OpenClaw.pdf
seeAlso:
  - 企业级应用与行业实践
  - Agent架构-多智能体-群体智能
  - AIOps_-_SRE_-_运维
  - AI Coding 平台与工程实践
---
# 基础设施、调度与 Agent Runtime

## 概述

AI 时代的基础设施正在经历深刻变革。从 K8s 到 Ray，从传统容器调度到 AI 原生负载的统一弹性调度，从单次会话到亿级并发运行环境，Agent Runtime 正在重新定义软件架构。本文深入探讨 AI Workload 调度的通用范式、面向 AI 原生负载的弹性调度体系、Agent 时代的 Runtime 设计以及可扩展的 AI Agent 运行环境。

## K8s + Ray：大模型时代 AI Workload 调度的通用范式

### AI 基础设施技术栈发展趋势

**核心趋势**：

* Ray 社区保持高位稳定，持续活跃，是 AI 基础设施的重要组成部分

* vLLM 增长最迅猛，2025 年达到 8,627 commits

* K8s 从高速扩张期过渡到成熟稳定期

* Ray 国内落地广泛：蚂蚁、阿里、腾讯、字节、华为、深度求索、月之暗面等

**典型应用场景**：

* 多模态数据处理（国内头部科技公司广泛使用）

* 强化学习（RL）

* 在线推理（Inference）

* 云服务（Cloud）

### AI Workload 的三大类型

#### 1. 多模态数据处理

**核心挑战**：

* 异构资源：CPU 密集型（抽帧/格式转换）、GPU 密集型（OCR/ASR/模型推理）

* 动态分配：各阶段动态调整资源量/并发度，背压感知 + 自动扩缩

* 高容错：局部故障（OOM、GPU error、pod 回收）Pipeline 重启，容错粒度为 Stage/Pod/进程

**Ray 解决方案**：

* Process Pool（CPU + GPU + memory）：批量数据处理

* 动态资源分配与弹性伸缩

* 细粒度容错机制

#### 2. 强化学习

**核心特点**：

* 多角色：PPO 包含 Actor、Critic、Reward、Reference 四个独立运行时

* 并行策略：各角色有独立的运行时和并行策略、资源需求

* 非线性流水线：任务在角色间多播传递，多个异构角色的协同调度

**调度模式对比**：

* **Multi-Controller（SPMD）**：无全局视角，跨角色编排任务流困难

* **Single-Controller（MPMD）**：中心 Driver + 异构角色，全局视角统一编排跨角色任务流，角色粒度独立容错

### K8s & Ray：职责分工

| 维度     | K8s                | Ray                       |
| ------ | ------------------ | ------------------------- |
| 定位     | 集群基础设施层            | 应用计算引擎层                   |
| 资源管理   | 大规模物理节点资源          | Ray cluster（pod 组网）资源     |
| 生命周期管理 | 容器/Pod             | Worker 进程                 |
| 调度     | Pod → 物理节点         | Worker 进程 → Ray Node（Pod） |
| 弹性     | Cluster Autoscaler | Ray Autoscaler            |
| 接口     | YAML 声明式           | Python 编程式                |

### KubeRay：连接 K8s 与 Ray 的桥梁

**核心 CRD**：

* **RayCluster**：集群管理，声明式创建/删除 Ray 集群

* **RayJob**：作业管理，自动创建 RayCluster → 提交 Job → 执行完毕 → 自动回收集群

* **RayService**：服务管理，部署 Ray Serve 在线服务，支持滚动升级和流量管理

**协同调度**：

* K8s：分配资源给 Ray

* Ray：分配资源给任务

### 云原生联邦架构

**核心挑战**：

* 大规模云原生基础设施通常存在联邦架构（上百个 K8S 物理集群）

* CPU 算力和 GPU 算力的物理集群隔离

* Data 平台和 AI 平台底层两套基础设施

* 融合计算的范式与算力基础设施的矛盾

**峰峦联邦方案**：

* 单层/双层调度，支持不同业务场景

* 统一管理高优、低优、异构资源

* 多种手段挖掘在线空闲资源，进一步扩充资源供给

* Data + AI Infra 统一架构，支持 1w 卡以上（规模提升 5 倍+）

### 跨层协同调度

#### 1. 跨层弹性调度

**业务场景**：多模态数据处理（离线推理）

**痛点**：

* 资源配置和任务画像不匹配

* 用户资源选择很难顾及运行时效率

* 通过人工配置异构资源折算产能，不准确且效率低

**解决方案**：

* 运行时资源调整

* 运行时故障检测

* 运行时产能评估（算子 + 预期产能）

#### 2. 跨层自动化容灾

**业务场景**：强化学习

**痛点**：

* Ray RL 框架层无法感知 K8S 算力层故障

* 故障卡导致任务失败，人工确认、原因分析、重启任务，故障处理时间长

* 同一张故障卡导致多个任务失败

**解决方案**：

* 节点内故障感知 + Ray 集群内标记 + K8S 算力层标记

* 故障机替换 + 任务重启续训

* 训练自动化容灾

## 面向 AI 原生负载的统一弹性调度体系：Aether 架构实践

### AI 原生工作负载的"三驾马车"

#### 1. 数据处理：高吞吐

* 高吞吐并行处理

* 以数据管道为脉络

* 完成清洗、标注与特征工程

* 将原始数据转化为高质量"燃料"

#### 2. 模型训练：高算力

* 算力密集的迭代探索

* 在反向传播中驱动参数寻优

* 于精度与泛化间反复博弈

* 追求最优收敛

#### 3. 模型推理：低延迟

* 低延迟响应的实时推演

* 以轻量化部署承载高并发请求

* 将训练成果转化为业务价值输出

### 训推集群面临的四大痛点

#### 1. 时间复用

* 推理服务白天承载高并发流量

* 训练任务夜间抢占算力资源

* 训推混部场景下，潮汐式负载波动引发资源争抢

* 在保障推理延迟 SLA 的同时实现训练任务的高效利用

#### 2. 常态故障

* 万卡级集群中，GPU/NPU 故障、显存 ECC 错误、网络丢包等硬件异常从"偶发事件"变为"常态存在"

* 训练任务频繁中断需检查点恢复

* 推理节点抖动影响服务可用性

* 集群需具备自愈与韧性调度能力

#### 3. 空间错配

* 分布式训练需整卡甚至整机规格

* 集群中大量单卡、半卡等碎片化资源无法被大任务有效利用

* 资源看似充裕却"看得见用不上"

* 导致整体利用率陷入瓶颈

#### 4. 硬件多样性

* 集群混部多厂商、多代际的 GPU 与 NPU

* 算力规格、显存容量、算子兼容性各异

* 上层框架需适配底层硬件差异

* 调度系统需在异构资源池中实现统一抽象与智能分配

### Aether 弹性调度架构的核心特性

**四大维度**：

1. **条件（何时触发）**：定义扩缩容的触发机制，是弹性的"感知层"
2. **策略（如何执行）**：定义扩缩容的行为模式，是弹性的"决策层"
3. **粒度（以何粒度）**：定义扩缩容的最小操作单元，是弹性的"执行层"
4. **速度（多快完成）**：定义扩缩容的时间响应特性，是弹性的"效率层"

### Aether 核心架构

**三层架构**：

1. **Global Layer**：Brain（作业历史服务、参数优化服务、资源优化服务、智能代理服务）
2. **Engine Layer**：Driver（优化器、计划器、调度器）
3. **Executor Layer**：Executor（弹性组网、进程监控、指标采集）

**四大核心能力**：

1. **云原生融合**：Ray + K8s 深度集成
2. **动态资源优化与调度**：基于实时负载预测的智能调度
3. **自动故障检测与隔离**：GPU/NPU 故障感知与自动标记
4. **动态组网与拓扑自愈**：分布式训练网络自动重组

### 业务落地实践

**京东零售训练、批量推理、PD 分离**：

* 训练：有效训练时间占比（ETTR）提升至 97%

* 批量推理：端到端任务处理时间缩短 10%，资源成本降低 30%

* 模型服务：部署 PD 分离服务的端到端效率提升 5%

## 从烟囱到积木：基于 openYuanrong 的 AI Infra 实践

### Agentic AI 负载对分布式系统带来的新挑战

#### 1. Agent 服务的挑战

* 固定 session 并发数导致负载不均衡

* Session 运行过程中的线程 CPU 负载低（LLM 推理 10%-15%，Agent 执行 20%-40%，工具执行 40%-60%）

#### 2. 沙箱系统的挑战

* 装载动态生成代码的一次性沙箱，快速启动 + 快速回收

* 抽象成"函数调用"的沙箱成为 AI Agent 基础设施

#### 3. 分布式 KV Cache 的变化

* 从全局前缀共享到会话间时分共享

* Agent 会话内共享历史 KV Cache，会话间不共享

#### 4. RL 系统的挑战

* Agentic RL 推动从训推同步共卡到训推异步分离

* 推理长尾导致 1/3 左右的 NPU 时间浪费

* 训推资源固定导致模型实例负载不均衡

### openYuanrong Serverless 分布式计算引擎

**发展历程**：

* 2019-2020：FaaS 函数计算底座

* 2021-2023：通用分布式计算底座，从 FaaS 到微服务/大数据/HPC

* 2024-Now：Serverless 异构计算，Serverless AI 底座

**核心能力**：

1. **分布式函数系统**：大规模函数调度、高性能函数互调
2. **分布式数据系统**：数据对象/数据流、分布式异构多级数据缓存
3. **多语言运行时**：Python | Java | C++ 多语言单机体验分布式编程

### 面向 Agentic AI 负载的关键技术实践

#### 1. Agent 技术实践

* **基于有状态函数的分布式 Agent Runtime 方案**：支持 Session 亲和、高并发

* **Session 动态迁移**：提升集群负载均衡和资源利用率

* **大规模 Session-沙箱调度**：低资源占用的大规模统一预热池

#### 2. Agentic RL 技术实践

* **基于 openYuanrong 单集群实现**：训推跨集群协同问题

* **模型参数异步更新**：利用 CPU 实现模型参数训推格式的分布式并行转换

* **样本数据高速传输**：作为 TransferQueue 数据面后端，实现 TB 级样本的分布式存储和高速传输

* **集合调度**：实现多个 RL 任务动态共享 NPU 资源空泡，提升集群 NPU 利用率 10%

### 业务收益

**Agent 场景**：

* 单 Agent 万级 session 并发

* Agent 毫秒级故障恢复

* 分布式 KV Cache 访问性能提升 1 倍以上

* 大模型推理实例秒级启动

**RL 场景**：

* 异步训推端到端时延减半

* 集群 NPU 资源利用率提升 10%

* 训推参数同步时延从分钟级缩短至秒级

## OpenSandbox：重新思考 Agent 时代的 Runtime

### Agent Workload 的新要求

**共性诉求**：

* 高并发、短生命周期、可控联网、统一执行与统一访问

**三大场景**：

1. **Autonomous Agent**：

   * 需要文件系统、命令执行、服务访问和长连接

   * Runtime 既要能执行，也要能承载 IDE/Browser/Notebook

   * 外网访问必须可控，而不是简单的开关

2. **批量评测**：

   * 大规模并发交付和环境一致性

   * 单环境冷启动可接受，批量交付放大控制面成本

   * 必须快速回收，避免评测系统资源堆积

3. **RL / 训练**：

   * 需要海量短生命周期环境

   * 希望高吞吐交付，同时兼顾复用和成本

   * 运行环境本身会影响训练效率和可重复性

### 为什么传统 Docker / K8s 不够

**核心问题**：

* **吞吐瓶颈**：批量交付时，控制面写放大明显，控制面成本随规模接近线性增长

* **访问路径分裂**：HTTP、SSE、WebSocket、IDE、VNC 通常分别处理，业务方被迫理解底层端口、网络和暴露方式

* **缺少统一执行模型**：先定义生命周期和执行能力，再决定底层如何承载

### OpenSandbox 的核心设计

**Protocol-First 设计**：

1. **Lifecycle Protocol**：create/get/list/delete、renew/pause/resume/endpoint
2. **Execution Protocol**：commands/filesystem/interpreter/services、metrics/session/background execution
3. **Network / Policy Contract**：FQDN 级 egress policy，统一表达连网能力和约束
4. **Access Contract Protocol**：endpoint + proxy 统一承载服务访问，HTTP/SSE/WebSocket/IDE 一致暴露

**核心价值**：上层依赖的是 Runtime Contract，而不是具体 Runtime 实现

### 池化调度与极速交付

**Pool + BatchSandbox**：

1. **Pool**：把批量创建环境建模成统一对象和批量分配语义，维护预热资源
2. **BatchSandbox**：为评测和训练场景交付成批可用的运行环境
3. **Sandbox Delivery**：按需注入异构任务或补丁，支持更复杂工作负载
4. **Optional Tasks**：从资源预热到批量分配，重构的是交付链路本身

**优化效果**：不是某个环境启动更快，而是批量交付路径更短

### Agent 场景下的安全执行

**三位一体安全体系**：

1. **Isolation**：gVisor/Kata/Firecracker 等 secure runtime，为不可信工作负载建立更强隔离边界
2. **Controlled Egress**：FQDN Egress Control，DNS 域名控制 + L4/nftables 过滤，表达"允许访问哪些服务"
3. **Access Governance**：通过 Ingress/Server Proxy 统一暴露访问面，把服务访问纳入平台治理和审计入口

**核心理念**：AI 时代的安全不是简单禁网，而是可控联网与可控执行

### 典型应用场景

#### 1. Autonomous Agent 的执行架构演进

* **OpenSandbox 角色**："运行器" → "运行时工作空间"

* **关键能力**：生命周期、安全容器、Egress Control

* **场景特点**：长程任务、行为管控、可控联网

#### 2. Coding Agent 大规模评测架构

* **OpenSandbox 角色**：提供评测执行层

* **关键能力**：批量交付、环境隔离、环境可复现

* **场景特点**：高并发、强隔离、环境一致

#### 3. Agentic RL 后训练基础设施

* **OpenSandbox 角色**：提供训练执行环境层

* **关键能力**：Sandbox Pool、生命周期管理

* **场景特点**：高吞吐、短生命周期、训练闭环执行

## 从一次会话到亿级并发：构建可扩展、可隔离的 AI Agent 运行环境

### AI Agent 时代的基础设施变革

**AI 工程方法的三次演进**：

1. **Prompt Engineering（2022-2024）**：关注如何表达需求
2. **Context Engineering（2025）**：关注怎么提供恰到好处的信息
3. **Harness Engineering（2026）**：关注如何构建系统

**核心理念**：一旦模型能力过线，瓶颈就会外移。智力本身不再是瓶颈，瓶颈转移到了系统层。

### Agent = LLM + Harness

**六大关键组件**：

1. **Memory & Context**：记忆与上下文管理（Agent 应该看到什么信息）
2. **Tools & Skills**：工具与技能（扩展 Agent 的行动能力）
3. **Orchestration**：编排与协调（任务拆分、推进与收敛）
4. **Infra & Guardrails**：基础设施与保障（沙箱、权限、失败恢复）
5. **Evaluation**：评估与验证（验证闭环与自动修正）
6. **Observability**：追踪与观测（执行轨迹、日志、监控）

**分层架构**：信息层（准备信息）→ 执行层（推动执行）→ 反馈层（复盘结果）

### 企业级 Runtime 与安全隔离

**Agent Runtime**：

* **轻量化函数**：毫秒级弹性

* **Code Sandbox**：多语言代码执行环境，内置 Python/Node/Java

* **Browser Sandbox**：浏览器自动化环境

* **AIO Sandbox**：全能沙箱环境，Computer Use 能力

**百函数万会话级规模**：

* 毫秒冷启动，60% 降速加速

* 平均 TCO 降低

**会话亲和与隔离**：

* **会话亲和**：同一用户请求始终路由至同一实例，避免 SessionID 丢失和工具调用失败

* **会话隔离**：一个 Session 独占一个函数实例，避免不同请求间的数据残留和泄漏

### 上下文工程：记忆系统 / 知识库 / MCP & Skills

**Memory 系统**：

* 情景记忆 / 语义记忆 / 技能记忆

* 全量会话记忆与会话缓存

* 记忆可追溯、可定义、可优化

**知识库 / RAG**：

* 插拔式支持企业知识库

* 拥抱开源 RAGFlow

* 上下文模式 + 工具模式

**MCP & Skills**：

* MCP + Function Call 双协议

* 海量工具一键集成

* AI 自动生成工具代码

### 全链路可观测与 Agent 评估

**AI 全栈统一监控**：

* 基于 Prometheus 构建 AI 全栈监控大盘

* 模型性能分析、Token 成本分析、GPU 资源异动分析

* 基于 OpenTelemetry Trace 全链路追踪

**Agent 质量评估**：

* 在线评估：运行时 Trace 自动评估

* 离线评估：Trace 生成数据集对比实验

* 数据飞轮持续提升：反馈评估 → 数据标注 → 测试集回放 → 模型微调 → 持续迭代

## From Computer Use to Datacenter Use for AI

### AI 原生基础设施的三大挑战

1. **开发者体验严重滞后**：

   * 从资源接入、调度器、网络配置到监控系统——无论个人还是企业，都不可避免陷入"Build Your Own Cluster"泥潭

   * 依赖冲突、部署复杂、运维繁重

   * 团队间重复造轮子

2. **模型能力日趋强大，但基础设施使用门槛居高不下**：

   * 大模型推理与 Agent 能力持续突破

   * Computer Use 已经实现，Datacenter Use 才是 AI 基础设施的终局

3. **AI Native DevOps**：

   * All powered by AI，从研发到部署，再到监控和问题排查

   * 从 single server 到公有云，一键部署 Deploy anywhere

### AKernel 架构：Monorepo + AI 辅助的工程实践

**核心特点**：

* **统一代码库（Monorepo）+ 14 个 Git Submodule**：从沙箱运行时、资源管理、网络到 SDK 与调度，全栈组件集中管理

* **AI 辅助开发**：≤3 人全栈团队，80% 代码由 AI 辅助生成，覆盖 Go/Rust/Python/C++ 多语言栈

* **无传统分工**：一人端到端负责，打破"基础设施必须大团队"的固有认知

### 开发者体验：像调用本地函数一样使用数据中心

**Sandbox SDK**：

```python
from akernel_sdk import Sandbox

with Sandbox(cpu=2000, memory=4096) as sb:
    sb.commands.run("python train.py")
```

**核心能力**：

* 自定义镜像

* checkpoint/restore

* 双向代理（本地 to sandbox，sandbox to 本地）

* 多种可选的 sandbox 运行时（gvisor, firecracker 等）

### 一站式部署：Terraform + Helm，10 分钟就绪

**多云 Terraform 模块化部署**：

* 已支持阿里云 ACK 与华为云 CCE

* 仓库内置 Skill，Claude Code 自动部署

**Helm 自动编排核心组件**：

* 所有集群组件 Helm Chart 一键部署

**极简运维闭环**：

* ak CLI：list/delete/exec/...

* Grafana 仪表盘与日志自动生成，开箱即用

### Agent 时代的核心基础设施能力

**三大技术支柱**：

1. **分布式执行引擎**：核心运行时（C++/Python/Go）+ 函数系统 + 数据系统
2. **高性能分布式缓存**：数据系统提供高性能分布式缓存，支持跨节点、跨资源类型的高效数据流动
3. **RL 训练数据高效流通**：Agent 多实例间状态共享

### 极致冷启动：AFaaS 安全沙箱（OSDI'25）

**性能指标**：

* 10ms 节点侧冷启动，40ms 端到端延迟

* 相较传统容器方案（秒级启动）提升 2 个数量级

**技术实现**：

* nanovisor（gVisor）fork distill

* fs（Rust FUSE）镜像按需懒加载

* Dragonfly P2P 加速镜像分发

**核心应用场景**：Agent Sandbox 高并发冷启动（蒸馏、RL、评测、Serving）

## ZillizTown：基于 Milvus 与 Claude Code 打造企业版 OpenClaw

### 入口在迁移，软件在改变

**流量入口迁移（2025-2026，12 个月集中爆发）**：

* 2025.03 AWS CLI Agent 发布

* 2025.08 Sentry MCP Server 发布

* 2025.09 Cloudflare 首个远程 MCP Server

* 2026.03 飞书 Lark CLI 开源，200+ 命令，30,000,000 用户

**核心洞察**：

* 用户通过浏览器和 App 使用软件 → 用户通过 Agent 使用 Skills

* 它们不是在做 Agent，而是在为 Agent 做接口

* 不适配 Agent 的软件，就像 2010 年没做移动端

### OpenClaw 多做了哪一步？

**人与 Agent 之间的两段距离**：

* **效率距离**：已解决 ✓，Claude Code/Cursor/Windsurf/Copilot 都做到了

* **物理距离**：突破点 ★，被困在电脑前 → IM 接入飞书/Telegram，随时触达手机上指挥 Agent

**Coding Agent 对比**：

| Agent       | 效率距离 | 物理距离     |
| ----------- | ---- | -------- |
| Claude Code | ✓    | ✗ 终端     |
| Cursor      | ✓    | ✗ IDE    |
| Windsurf    | ✓    | ✗ IDE    |
| Copilot     | ✓    | ✗ IDE/终端 |
| OpenClaw    | ✓    | ✓ IM 接入  |
| ZillizTown  | ✓    | ✓ 飞书     |

**核心原因**：335K Stars 核心原因不是功能多，是触达方式变了。效率距离所有人都在做，物理距离才是 OpenClaw 爆火的原因。

### Skills 是新的 App

**传统软件 vs Skills**：

| 维度   | 传统软件         | Skills          |
| ---- | ------------ | --------------- |
| 开发者  | 专业团队         | 一个人就能写          |
| 开发周期 | 月 \~ 年       | 分钟 \~ 小时        |
| 载体   | 代码 + GUI     | Markdown 文本     |
| 管理   | 部署 / 运维 / 升级 | Git + PR Review |
| 核心逻辑 | 用代码固化流程      | 用文本打包知识         |
| 变更成本 | 高（改代码+重新部署）  | 低（改一行就生效）       |

**关键发现**：

* 小模型 + 好 Skills > 大模型无 Skills

* 人类领域知识是瓶颈，模型无法自己生成有效 Skills

* 模型 = CPU，Agent = OS，Skills = App

### 技术选型与架构

**Agent 的六个核心技术要素**：

1. **上下文窗口**：单次推理的工作记忆上限
2. **系统提示**：始终在上下文的指令，定义 Agent 的身份、角色、行为规则
3. **技能**：领域知识包，按需加载用完释放
4. **工具接口**：连接外部系统的标准协议
5. **长期记忆**：跨会话的持久化信息
6. **子代理**：委派子任务给独立 Agent 执行

**ZillizTown 架构**：

* **LLM 层**：Anthropic Claude（Opus/Sonnet/Haiku）

* **Agent Runtime 层**：Claude Code（50 万行代码）

* **Skills + MCP 层**：78 Skills + 4 MCP

* **IM 层**：飞书触达

* **存储层**：Hub + Connector + WebSocket，Mem（跨会话记忆），PostgreSQL 持久化，Milvus 向量数据库

### OpenClaw vs ZillizTown

**OpenClaw（单人架构）**：

* 聚焦单人效率

* 一条 EventStream 所有消息、事件、工具调用串成一条线

* 层级委派：父 Agent 派子 Agent，子 Agent 不能横向沟通

* 手动 Session：用户自己点"New Conversation"切换会话

**ZillizTown（企业级多人架构）**：

* 既支持单人工作，又支持多人协作

* **Hub**：中心路由，avatarId → connectorId → WebSocket，精确送达

* **Room**：共享空间，多个 Avatar 看得见彼此的消息、接力讨论

* **A2A 对等通信**：Avatar 主动找 Avatar，不需要父子关系

* **自动 Session**：消息到达系统自动创建，一人可多会话并行

### Hub + Connector = A2A 协作网络

**N 个 Avatar 不是 N 个工具 —— 是一张 N × (N-1) 条路径的协作网络**：

**100 个 Avatar 的协作路径对比**：

* **OpenClaw·层级委派**：N - 1 = 99 条协作路径（树形结构 · 父→子单向）

* **ZillizTown·Hub+Connector**：N × (N - 1) = 9,900 条协作路径（网络结构 · 任意对等）

**三大核心能力**：

1. **A2A 协作**：Avatar 主动找 Avatar，对方自主判断接受或拒绝
2. **集体记忆**：所有 Avatar 的经验 → Milvus，任何 Avatar 可语义搜索
3. **治理内生**：Hub 天然的审计/限流/灰度点

### 记忆有分工，搜索也有分工

**记忆的分工·两层各司其职**：

* **短期记忆**（MEMORY.md + CLAUDE.md）：工作台上的便签，每次启动自动注入

* **长期记忆**（Milvus 向量数据库）：硬盘上的档案库，按需语义检索召回

**搜索的分工·三种形态并存**：

1. **传统 RAG**：被动 · 一次性，用户查询 → 检索文档 → 拼进 prompt → 生成
2. **Skills RAG**：渐进式披露 · 按需加载，Agent 匹配 description → 加载全文 → 执行 → 释放
3. **Agentic Search**：自主决定 · 基于向量检索，Agent 自主决定搜什么 → Milvus 语义检索 → 注入上下文

### 配置即人格 + 自我进化

**人格是三层配置的叠加**：

* **L1 CLAUDE.md（骨架）**：定义 Avatar 是谁，系统保护部分不可被改，用户自定义部分可改

* **L2 Skills（能力）**：能力的外化，装什么 Skills，就成为什么人

* **L3 MEMORY.md（规则 + 记忆）**：运行时形成的铁律，不只是记事 —— 承载强制行为约束

**自我进化**：Avatar 自己改自己

* 能学技能：install\_skill / remove\_skill

* 改性格：update\_claudemd

* 写规则：日常自动追加 + 写入强规则

**透明重启流程**：写配置 → kill + --resume → 上下文恢复 → 新能力可用

## 未来展望

### AI Agent 基础设施的未来趋势

1. **从 Harness 到 Coordination**：

   * L1 问答质量 → L2 认知边界 → L3 执行闭环 → L4 组织协同

   * Multi-Agent Networks 成为下一代产品形态

2. **Agent 原生存储与数据范式**：

   * 文件系统 + SQL 的融合（Agent-Native Storage）

   * 支持百亿级 Agent 租户的存储云平台

3. **模型与 Harness 深度耦合**：

   * 模型公司端到端做 Harness

   * 应用公司也开始训模型

   * Continuous Learning：基于自己的 Harness 和业务数据做开源模型 RL

4. **企业级 Agent 基础设施平台**：

   * Serverless + 安全隔离 + 开源开放 + 全链路可观测

   * 无代码到高代码平滑演进，CI/CD 天然集成

### 技术演进方向

1. **状态管理**：K8s Pause/Resume 能力，更完整的长会话生命周期管理
2. **极速交付**：Fast Sandbox Scheduling，Client-side Sandbox Pool
3. **工作区持久化**：Persistent Volume / Workspace Continuity，OSS/NAS/PVC 统一挂载能力
4. **可观测能力**：OpenTelemetry Instrumentation，Metrics/Tracing/Audit

### 组织与人才变革

1. **平台化发展**：大企业转向底层 AI 能力平台化建设，上层由轻量化作战单元灵活迭代
2. **雇佣关系重构**：传统雇佣关系逐步弱化，企业与人才从上下级管理转向"平台 + 个体"的合作共生模式
3. **技术平权加速**：AI 大幅降低技术开发门槛，实现广泛技术平权，行业格局加速重构
4. **职业安全感重构**：组织扁平化与岗位融合打破传统职业边界，个体职业韧性比技术深度更能决定长期生存空间

