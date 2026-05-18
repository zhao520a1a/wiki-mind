<!-- Auto-extracted by KBase Mind from: From Computer Use to Datacenter Use for AI.pdf | 7039 chars -->

## From Computer Use to Datacenter Use for AI

### 演讲者

谈鉴锋 蚂蚁集团操作系统研发经理 周天昱 蚂蚁集团高级开发工程师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03 04 06 05 引言：AI 开发者被基础设施ffi劝退"

AKernel 架构：Monorepo + AI 辅助的工程实

践 开发者体验：像调用本地函数一样使用数据中心

一站式部署：一键从零到多云

Agent 时代三大技术支柱

实践验证与总结展望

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

![](image_20.png)

![](image_21.png)

### AI 开发者正在被基础设施ffi劝退" 引言

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

### 模型能力 基础设施

开发者体验 模型能力日趋强大 大模型推理与 Agent 能力持续突破 Computer Use 已经实现 Datacenter Use 才是 AI 基础设施的终局

基础设施使用门槛居高不下

从资源接入、调度器、网络配置到监控体 系——无论个人还是企业，都不可避免陷入 开发者体验严重滞后 "Build Your Own Clusterffi泥潭

依赖冲突、部署复杂、运维繁重

团队间重复造轮子

### AI 原生基础设施的三大挑战

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

### All powered by AI, 从研发到部署， 再到监控和问题排查。 AI Native DevOps

从 single server 到公有云，一键部署 Deploy anywhere 面向 agent 生态设计，可拓展

### Friendly SDK/CLI

### Checkpoint/restore, 镜像加速，分布

式数据存储 Advanced Feature A Datacenter Use F A D AKernel 的回答

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

### Monorepo + AI-powered AKernel 架构

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

## AKernel Develop

### 统一代码库（Monorepo）+ 14 个 Git Submodule

从沙箱运行时、资源管理、网络到 SDK 与调度，全栈组件集中管理 通过 submodule 锁定外部依赖版本，消除分布式多仓库的版本矩阵爆炸问 题

### AI 辅助开发：\<=3 人全栈团队

80% 代码由 AI 辅助生成，覆盖 Go/Rust/Python/C++ 多语言栈 无传统的需求/研发/测试/运维分工，一人端到端负责，打破ffi基础设施必须 大团队ffi的固有认知

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

## AKernel on Public Cloud

![](image_57.png)

![](image_58.png)

![](image_59.png)

### 像调用本地函数一样使用数据中心 开发者体验

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

## Sandbox/FaaS/Spark/... Sandbox SDK

from akernel_sdk import Sandbox

with Sandbox(cpu=2000, memory=4096) as sb:

sb.commands.run("python train.py")

- 自定义镜像
- checkpoint/restore
- 双向代理（本地 to sandbox, sandbox to 本地）
- 多种可选的 sandbox 运行时（gvisor, firecracker 等）

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

## 基于开源标准方案的监控体系（metric/log/trace）

### 实时资源监控

### Sandbox 创建链路 trace

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

### Terraform 一键从零到多云 一站式部署

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

## 一站式部署：Terraform + Helm，10 分钟就绪

### 多云 Terraform 模块化部署

已支持阿里云 ACK 与华为云 CCE 仓库内置 Skill，claude code 自动部署

### Helm 自动编排核心组件

所有集群组件 Helm Chart 一键部署

### 极简运维闭环

ak CLI：list / delete / exec / ... Grafana 仪表盘与日志自动生成，开箱即用

![](image_82.png)

![](image_83.png)

![](image_84.png)

### Agent 时代的核心基础设施能力 三大技术支柱

![](image_85.png)

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

## 1 核心运行时（C++/Python/Go）+ 函数系统 + 数据系统，协

同构成完整分布式执行引擎 2 数据系统提供高性能分布式缓存，支持跨节点、跨资源类

型的高效数据流动 3 RL 训练数据高效流通 Agent 多实例间状态共享

Spark 分布式计算 openYuanrong 分布式调度与数据系统

![](image_90.png)

![](image_91.png)

## 极致冷启动：AFaaS 安全沙箱（OSDI'25）

性能指标 10ms 节点侧冷启动，40ms 端到端延迟 相较传统容器方案（秒级启动）提升 2 个数量级

技术实现 nanovisor（gVisor）fork distill-fs（Rust FUSE）镜像按需懒加载 Dragonfly P2P 加速镜像分发

核心应用场景 Agent Sandbox 高并发冷启动（蒸馏、RL、评测、Serving）

![](image_92.png)

![](image_93.png)

## 状态持久化：Checkpoint / Restore 全链路支持

### · SDK、调度器到节点端全栈实现，完整 覆盖 Agent 生命周期的状态快照与恢 复链路

### · Agent 长期待机时挂起释放资源，唤 醒后从断点继续

### · 应用于多 Agent 长会话状态迁移，带 状态的快速启动

![](image_94.png)

![](image_95.png)

![](image_96.png)

# 从真实场景到未来演进

### 实践验证与总结

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

## 典型场景

### Agentic RL 全链路（蒸馏、RL、评测）

### Serverless Function

### Spark 大数据处理

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

## 总结：AKernel 核心价值与展望

Monorepo + \<=3 人团队 + 80% AI 辅助，覆盖 Go/Rust/Python/C++ 多语言栈，为中小团队提供 可借鉴路径

可持续的工程范式

1 端到端 40ms 冷启动 Checkpoint/Restore

Sandbox API 开箱即用

Agent friendly

### 2

基于 Terraform 的多云部署（阿里云 ACK + 华为云

CCE）+ Helm Chart 一键编排，10 分钟从零到可用

集群 一键部署，随处运行

未来演进方向

XPU 支持

Win/macOS/Android sandbox

![](image_110.png)

![](image_111.png)

# THANKS

### 让 AI 开发者专注于模型与应用，而非基础设施

AKernel — From Computer Use to Datacenter Use

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)
