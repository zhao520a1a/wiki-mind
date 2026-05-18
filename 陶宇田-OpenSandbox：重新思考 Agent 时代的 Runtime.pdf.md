<!-- Auto-extracted by KBase Mind from: 陶宇田-OpenSandbox：重新思考 Agent 时代的 Runtime.pdf | 7787 chars -->

## OpenSandbox: 重新思考 Agent 时代的 Runtime

### 陶宇田

### 阿里巴巴高级技术专家

![](image_0.png)

![](image_1.png)

![](image_2.png)

### 目录

**01 02 03 04 06 05 AI Agent 执行环境的新挑战 OpenSandbox 的核心设计 池化调度与极速交付 Agent 场景下的安全执行 典型应用场景 未来演进方向**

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

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

# AI Agent 执行环境的新挑战

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

## Agent Workload 的新要求

- 需要文件系统、命令执行、服务访 问和长连接
- Runtime 既要能执行，也要能承 载 IDE / Browser / Notebook
- 外网访问必须可控，而不是简单的 开关 Autonomous Agent
- 需要大规模并发交付和环境一致性
- 单环境冷启动可接受，批量交付放 大控制面成本
- 必须快速回收，避免评测系统资源 堆积 批量评测
- 需要海量短生命周期环境
- 希望高吞吐交付，同时兼顾复用和 成本

### · 运行环境本身会影响训练效率和可 重复性 RL / 训练

### 共性诉求：高并发、短生命周期、可控联网、统一执行与统一访问 不同场景的表象背后，是同一组 Runtime 约束被不断放大

![](image_24.png)

![](image_25.png)

## 为什么传统 Docker / K8s 不够

### 它们能运行任务，但并不是为 Agent 时代的执行模式设计的

- **单环境没问题，批量交付时对象创建和状态同步 成本迅速上升**

### · 吞吐瓶颈常常不在执行本身，而在控制面协调

批量交付时，控制面写放大明显 传统容器路径 Agent Runtime 真正需要

- HTTP、SSE、WebSocket、IDE、VNC通常分别

处理

- 业务方被迫理解底层端口、网络和暴露方式

### 访问路径分裂，交互体验不统一

- 先定义生命周期和执行能力，再决定底层如何承 载
- 让 SDK 面向稳定抽象，而不是基础设施细节 统一执行契约
- 服务访问、联网策略、交互式入口都进入平台治

理

- 表达"允许访问哪些域名、通过什么入口访问" 统一访问与细粒度安全控制

### 问题不在于容器能不能跑，而在于缺少一层面向 Agent 的统一执行模型

![](image_26.png)

![](image_27.png)

# OpenSandbox 的核心设计

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## OpenSandbox: 从容器抽象到协议抽象

### 它不是单一 Runtime 实现，而是一套稳定的能力边界

### SDK Layer

SDK Layer Runtime Layer Specs Layer

### Sandbox Instances

Python / JS / Java / C\# / Go 等多语言统一接入 Lifecycle / Execution / Access / Policy 契约稳定暴露

### Docker / K8s / Custom Runtime 独立演进

Commands / Filesystem / Interpreter / Services 统一承载

![](image_35.png)

![](image_36.png)

## 先定义契约，再实现 Runtime

### SDK / 业务 逻辑 1

· create / get / list / delete

· renew / pause / resume / endpoint

· 把环境生命周期抽象成标准接口

Lifecycle Protocol 3

- FQDN 级 egress policy
- 统一表达连网能力和约束
- SDK 与 Runtime 解耦 Network / Policy Contract 2
- commands / filesystem / code interpreter
- metrics / session / background execution

### · 把"进去之后怎么做事"抽象清楚 Execution Protocol 4

- endpoint + proxy 统一承载服务访问
- HTTP / SSE / WebSocket / IDE 一致暴露
- 让交互式 Agent 也有统一入口

Access Contract Protocol-First 的目标，不是 API 数量，而是稳定的能力边界 只感知统一 sandbox 语义

### 价值：上层依赖的是 Runtime Contract，而不是具体 Runtime 实现

![](image_37.png)

![](image_38.png)

# 池化调度与极速交付

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

## 极速交付：Pool + BatchSandbox

### 1 Pool 把批量创建环境建模成统一

### 对象和批量分配语义

### 维护预热资源，降低从 0 到 可用环境的等待成本 2 BatchSandbox 3 为评测和训练场景交付成批

可用的运行环境 Sandbox Delivery 4 按需注入异构任务或补丁， 支持更复杂工作负载 Optional Tasks 从资源预热到批量分配，重构的是交付链路本身

![](image_43.png)

![](image_44.png)

## 为什么快：优化的是系统级交付效率

### 不是某个环境启动更快，而是批量交付路径更短

### 传统 K8s 路径

- 创建 N 个资源对象
- N 次状态同步与回写
- 控制面成本随规模接近线性增长

### OpenSandbox 路径

- Warm Pool + BatchSandbox
- 更少对象写入与更少协调步骤
- 吞吐优化发生在系统交付层

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

# Agent 场景下的安全执行

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## 隔离、联网、访问治理三位一体

### Isolation gVisor / Kata / Firecracker 等

secure runtime，为不可信工作

负载建立更强隔离边界 Controlled Egress

### FQDN Egress Control

DNS 域名控制 + L4 / nftables

过滤，表达"允许访问哪些服务" Access Governance 通过 Ingress / Server Proxy 统

一暴露访问面，把服务访问纳入 平台治理和审计入口 AI 时代的安全不是简单禁网，而是可控联网与可控执行

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

# OpenSandbox 典型应用场景

![](image_59.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

## 实际案例：Autonomous Agent 的执行架构演进

### OpenSandbox 角色 "运行器" -\> "运行时工作空间" 关键能力 生命周期、安全容器、Egress Control

### 场景特点 长程任务、行为管控、可控联网

![](image_63.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

## 实际案例：Coding Agent 大规模评测架构

### OpenSandbox 角色 提供评测执行层 关键能力 批量交付、环境隔离、环境可复现

### 场景特点 高并发、强隔离、环境一致

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

## 实际案例：Agentic RL 后训练基础设施

### 通过标准化环境申请，批量交付与安全执行，支撑大规模 Agentic RL 训练

### OpenSandbox 角色 提供训练执行环境层 关键能力 Sandbox Pool、生命周期管理

### 场景特点 高吞吐、短生命周期、训练闭环执行

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

# 未来演进方向

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

## OpenSandbox 未来演进

### 状态管理 K8s Pause / Resume 能力

更完整的长会话生命周期管理

极速交付 Fast Sandbox Scheduling

Client-side Sandbox Pool 工作区持久化 Persistent Volume / Workspace Continuity

OSS / NAS / PVC 统一挂载能力 可观测能力 OpenTelemetry Instrumentation

Metrics / Tracing / Audit 从"沙箱运行时"演进到"Agent 执行平台"

![](image_87.png)

![](image_88.png)

# THANKS

### 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)
