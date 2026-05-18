<!-- Auto-extracted by KBase Mind from: 赵庆杰-从一次会话到亿级并发：构建可扩展、可隔离的 AI Agent 运行环境.pdf | 19854 chars -->

## 构建可扩展，可隔离的 AI Agent 运行环 境

### 阿里云 AgentRun 产品技术负责人：赵庆杰

### InfoQ 2026 · AI Agent Infra

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

AI Agent 时代的基础设施变革

**Agent Infra 的核心挑战与设计原则**

阿里云 AgentRun 企业级 Agent 平台

**关键技术能力深度解析**

客户实践与案例分享 未来展望与总结

![](image_5.png)

![](image_6.png)

![](image_7.png)

![](image_8.png)

![](image_9.png)

## AI Agent 时代的

## 基础设施变革

### 从 Prompt Engineering 到 Harness Engineering

![](image_10.png)

![](image_11.png)

![](image_12.png)

![](image_13.png)

![](image_14.png)

## 企业级 Agent 开发面临的六大挑战

### 1 开发模式多样 难以持续演进 不同层次开发者需要无代码/低代码/ 高代码多种模式，期望持续演进

2 高性能安全 执行环境难构建 Agent 需安全隔离的执行环境运行代码 自建成本高、性能差、安全隔离困难 3 模型和工具 服务稳定性差 Agent 依赖大模型和外部工具服务 缺乏统一的容错和治理机制

### 4 效果评估和 持续优化困难 Agent 运行是黑盒，无法评估效果 不知道如何优化，成本不透明

5 企业数据安全 和合规挑战 涉及知识库、用户数据等敏感信息 数据安全和合规是最大顾虑 6 多 Agent 协同 缺乏基础设施 Agent 间通信、状态管理、失败恢复 分布式编排与调度复杂度高

![](image_15.png)

![](image_16.png)

## AI 工程方法的三次演进

### Prompt Engineering 2022-2024 关注如何表达需求 打磨单次对话里的指令 研究怎么提问、给出示例 Context Engineering

2025 关注怎么提供恰到好处的信息 上下文裁剪、压缩、按需检索 在有限 context window 下组织背景 资料 Harness Engineering 2026 关注如何构建系统 运行环境 + 工具调用 + 记忆 + 评估 Agent = LLM + Harness

### 核心洞察：一旦模型能力过线，瓶颈就会外移。智力本身不再是瓶颈，瓶颈转移到了系统层。

![](image_17.png)

![](image_18.png)

## Agent = LLM + Harness: 六大关键组件

### Memory & Context 记忆与上下文管理 Agent 应该看到什么 信息 Tools & Skills 工具与技能 扩展 Agent 的行动能 力 Orchestration

编排与协调

任务拆分、推进与收 敛 Infra & Guardrails 基础设施与保障 沙箱、权限、失败恢 复 Evaluation 评估与验证 验证闭环与自动修正 Observability 追踪与观测 执行轨迹、日志、监 控

信息层（准备信息）→ 执行层（推动执行）→ 反馈层（复盘结果）

![](image_19.png)

![](image_20.png)

## 为什么 AI Agent 基础设施成为核心竞争力

### 训练即部署 Agent 能力的上限由环境质量决定

Cursor 用真实用户 coding 环境训练 Composer Windsurf: 环境质量对模型表现影响最大

Harness 被模型吸收 模型公司把ffi模型+Harnessffi当整体优化 tool search、programmatic tool use 等

能力已被模型内生化

### Harness 即数据飞轮

### 真正有价值的数据：Agent 跑出来的执行轨迹

Harness 不再只是脚手架 而是模型能力生成的土壤 Multi-Agent 协同时代

从个人 Vibe Coding 到多 Agent 协同开发 峰值日消耗 12 亿 Token

需要完善的 CI/CD 与 Harness 体系

![](image_21.png)

![](image_22.png)

## 阿里云 AgentRun

## 企业级 Agent 平台

### 以高代码为核心、生态开放、灵活组装的一站 式 Agentic AI 基础设施平台

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

## 函数计算 AgentRun 助力企业加速 AI 创新

### 高代码 低代码 MCP\&SDK MCP 灵活定制，稳定运行

### AgentScope LangChian ADK CrewAI Qoder 智能生成 Dify AiStudio

### 可观测 Observability 运行时 Runtime 沙箱 Sandbox Agent 评估 Evaluation 记忆/知识库

Context Eng. 模型接入

Model Connector 凭证管理

Credential 开箱即用，快速验证 百炼 ModelScope Mem0 Ragflow

### 函数计算

Agent 运行时 浏览器 沙箱 Code 沙箱AIO 沙箱

… 网关 AI Gateway

开源/微调模型 Higress on PAI & FC & ACS CMS 2.0 Langfuse OTS ADB 是以高代码为核心、生态开放、灵活组装的一站式 Agentic AI 基础设施平台，为企业级 Agent 提供开发、调试、部署、运 维的全生命周期管理。助力企业和开发者专注于 AI 业务创新，无需自建和管理底层基础设施，让 Agentic AI 真正进入企业生产环境。

超级 Agent Agent 市场 智能

客服

Art Agent

行政 助手

工具/市场 MCP SKills Function

Call

模型 市场 Promote ComfyUI Flow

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

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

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

## 函数计算 AgentRun：产品定位与架构

### 以高代码为核心、开放生态、灵活组装的一站式 Agentic AI 基础设施平台 为企业级 Agent 提供开发、调试、部署、运维的全生命周期管理

### 构建 高低代码一键转换

拥抱主流 AI 开发框架

AgentScope/LangC hain/ADK Qoder 智能生成 运行时 开箱即用 Sandbox Agent/Code/Brows

er/AIO 安全隔离、高性能 毫秒级弹性 部署 全栈 Serverless 极致弹性、按需付费 免运维 零到百万级并发

稳定 AI Gateway 治理 模型 Fallback 熔断降级 并发控制 效果 全链路可观测

Agent/Rag/Tool 评 估 数据飞轮 持续优化 安全 VPC/IDC 互通

数据不出域 凭证管理 权限隔离

![](image_70.png)

![](image_71.png)

## AgentRun 四大核心优势

Serverless 基础设施

- 自动应对 0 到百万级并发

### · 毫秒级冷启动和弹性伸缩

- 按量付费，不使用不计费
- 无需管理服务器/容器/K8s 零运维、极致弹性、按量付费

企业级

### Runtime 与安全隔离

- 高性能多语言 Sandbox
- 多维度隔离(会话亲和/请求隔离)
- 统一模型代理、熔断降级
- MCP 标准化治理 高性能、高安全、开箱即用

开源开放 无框架锁定

- 兼容 AgentScope/LangChain 等 5+ 框架
- 无代码一键转高代码
- 深度集成 RAGFlow/Mem0
- 模块化使用，可散件集成

数据不出域，灵活集成，平滑演进

### 全链路

可观测与评估

- 端到端全链路 Trace
- 细粒度成本归因
- 实时性能监控、智能异常诊断
- Agent/Rag/Tool 多维度评估

看得清、管得住、优化快

![](image_72.png)

![](image_73.png)

## AgentRun 赋能 Agent 研发全生命周期闭环

### 01 POC 验证 无代码 60 秒快速创建 02 构建 Build 低代码/高代码框架集成

03 部署 Deploy Serverless 零运维弹性 04 运行 Runtime 企业级 Sandbox & Gateway

### 08 强化学习 RL 基于业务数据持续提升

### 07 微调 Fine-tune Trace 生成数据集微调 06 评估 Evaluate

Agent/RAG/Tool 多维评估

05 观测 Observe 全链路 Trace 实时监控 数据驱动 · 持续迭代 · 越跑越好

![](image_74.png)

![](image_75.png)

## 关键技术能力 深度解析

### Runtime & Sandbox / 上下文工程 / 可观测与 评估

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

## 企业级 Runtime 与安全隔离：Agent & Sandbox 运行时

### Agent Runtime AgentScope / LangChain LlamaIndex / CrewAI / ADK

轻量化函数 毫秒级弹性 Code Sandbox 多语言代码执行环境 内置 Python/Node/Java 安全隔离，防数据泄露 支持 Skills 挂载 Browser Sandbox 浏览器自动化环境 Web 爬取与信息提取 表单填写与页面交互 截图与内容分析 AIO Sandbox 全能沙箱环境 Computer Use 能力 复杂工作流编排 GPU 算力解耦

## 百 函数 & 万 会话

## 级 规模

毫 冷启 秒 动加 级 速 60%↓ 平均 TCO 降低

![](image_81.png)

![](image_82.png)

## 会话亲和与隔离 / Sandbox 实例动态挂载

### 会话亲和 & 会话隔离 会话亲和（MCP 场景强诉求）

同一用户请求始终路由至同一实例 避免 SessionID 丢失和工具调用失败 支持 MCP SSE / Streamable HTTP / Header Field / Cookie 四种亲和类型 会话隔离（Sandbox 场景强诉求） 一个 Session 独占一个函数实例

避免不同请求间的数据残留和泄漏 POSIX 标准多租存储安全实践框架

Sandbox 实例动态挂载 传统架构的问题 多租户数据共享有安全风险 无法满足每个实例路径不同的需求

挂载存储路径变化不确定 Serverless AI 解决方案 会话粒度存储粘性 会话与特定租户存储子目录强绑定

层次化纵深防御体系 mount /user-id/session-id 独占目录

![](image_83.png)

![](image_84.png)

## 上下文工程：记忆系统 / 知识库 / MCP & Skills

### Memory 系统

### · 情景记忆 / 语义记忆 / 技能记忆

- 全量会话记忆与会话缓存
- 记忆可追溯、可定义、可优化
- 采用开源 Mem0，数据不出域 知识库 / RAG
- 插拔式支持企业知识库
- 拥抱开源 RAGFlow
- 上下文模式 + 工具模式
- 跨平台知识检索 MCP & Skills
- MCP + Function Call 双协议
- 海量工具一键集成
- AI 自动生成工具代码
- Skills 支持 Sandbox 和动态挂载

可插拔设计：生态开放、灵活组装 —— 一键托管或绑定已有部署（VPC/IDC），企业数据不出域

![](image_85.png)

![](image_86.png)

## 全链路可观测与 Agent 评估

### AI 全栈统一监控

基于 Prometheus 构建 AI 全栈监控大盘

模型性能分析 Token 成本分析 GPU 资源异动分析 端到端链路追踪 基于 OpenTelemetry Trace 全链路追踪

用户终端 → 网关 → 模型应用 → 模型服务 → 外部工具

### Agent 质量评估

在线评估：运行时 Trace 自动评估

离线评估：Trace 生成数据集对比实验 评估指标：LLM / Tool / Token / Score

数据飞轮持续提升 反馈评估 → 数据标注 → 测试集回放 → 模型微调 → 持续迭代 清晰捕捉变更对质量的影响

![](image_87.png)

![](image_88.png)

## 模型运行时与 AI Gateway 治理

### Serverless 模型运行时 开箱即用的模型部署

内置 vLLM / SGLang / Ollama / LMDeploy

最快 30s 转化为 OpenAI 兼容 API 2 万+ 热门模型一键托管到云上环境 弹性交付 DevPod 二次开发 弹性交付 GPU，低峰缩 0 CPU/GPU/MEM 算力解耦 1/N GPU 卡灵活切分

AI Gateway 治理能力

统一模型代理 支持 30+ 模型服务提供商直连 通义千问 / DeepSeek / OpenAI / Gemini 企业级治理 多模型负载均衡与 Fallback 并发控制与限流 响应缓存与超时控制 统一凭证管理 Token 用量统一管理

![](image_89.png)

![](image_90.png)

## AgentRun 企业级实战

### FunClaw — 基于 AgentRun 打造企业级 Agentic AI 助手方案

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

## 企业级 Agentic AI 整体方案架构

### FunClaw 企业级 Agentic AI 助手平台

超级 Agent

### 智能中枢 / 任务编排 多渠道接入

钉钉 / 飞书 / 企微 / WebUI 全场景能力 对话 / 编程 / PPT / 自动化 用户交互

### FunAgent 企业级 Agent 组装工厂与运营中台

生态广场

### Agent / 模型 / 工具 / Prompt

低码构建 Agent 创建 + 提示词工程 知识中枢 知识库 / 记忆 / 工具 / 技 能 双模管理 管理员后台 + 用户界面

业务用户

### AgentRun Agentic AI 硬核引擎与运行底座

运行内核

### Agent Runtime + Sandbox

资产中心 模板 / Prompt / 工具 数据智能 知识库 / 记忆 / 模型服务 可观测性 全链路 Trace + 监控大盘 AI Infra

### FunClaw 是 AgentRun 团队自研并实战验证的企业级方案

![](image_96.png)

![](image_97.png)

## FunClaw 平台架构图

![](image_98.png)

![](image_99.png)

![](image_100.png)

## 超级 Agent：智能中枢与能力生态

### 超级 Agent 作为统一智能中枢，以自然语言为入口完成任务理解、拆解、编排与执行。

### 智能分发与任务编排

### · 具备自然语言理解和意图识别能力

- 将复杂需求智能分解为多个子任务
- 自动选择最合适的 Agent 或工具执行
- 从对话到 PPT 制作，统一入口完成
- 实现真正的一站式 AI 服务体验 能力生态整合管理
- 支持创建自定义 Agent，连接万种能力
- 注册接入外部平台 Agent 和工具
- 构建个性化能力生态系统
- 可视化统一管理所有能力资源
- 打破平台壁垒，让 AI 能力形成协同效应

两种交互模式：简单任务直接响应；复杂任务进入多 Agent 协作，由 Manager 拆解、Worker 执行、系统汇总。

![](image_101.png)

![](image_102.png)

## FunClaw 企业级部署与安全隔离

### 一键部署安全加固方案

### · 开源一致体验，资源用量可预估

- Serverless 隔离运行环境，支持大规模弹性扩展
- 中心化 AI 网关避免 API Key 泄露
- 全链路日志审计，HTTPS 加密访问 FC Sandbox 自定义部署
- MicroVM 级别运行环境隔离
- 会话隔离：一会话一实例
- 动态挂载独立存储，结束自动清零
- VPC 安全组 + 网络 ACL 白名单

### 运行隔离 网络隔离 存储隔离 权限隔离 会话隔离

五重安全防线：每个会话独享函数实例，任务结束即销毁，零残留

### 企业级管理：SSO 集成 / 组织权限 / 资产中心 / 灰度发布 / 全链路审计合规

![](image_103.png)

![](image_104.png)

## FunClaw 一键部署架构与弹性计费

### 基于阿里云 Serverless 构建完整部署链路，可一键拉起云端 FunClaw 实例。

模型支持：智谱 GLM-5 / 千问 Qwen3.5-Max / DeepSeek 等主流基座模型

### 弹性计费模式

### · 活跃计费：CPU 利用率高时正常计费

- 闲置计费：CPU 低负载时自动降本
- 日间扩容 / 夜间缩容，自动伸缩
- 资源用量可预估，统一出账 安全加固特性
- HTTPS 访问加密
- 黑白名单权限隔离
- SLB 统一入口监听
- 全链路 SLS 日志审计 NAS/OSS 文件系统
- 静态角色描述文件（SOUL.md）
- 每日记忆文件 + Skills 文件
- 记忆可编辑 / 抽取 / 复用
- 快速上传导入多种 Skills

![](image_105.png)

![](image_106.png)

## Agent Infra 的

## 核心挑战与设计原则

### 从开发者痛点到 Harness Engineering 最佳实 践

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

## Harness 设计原则：信息层 —— 精准比求全更重要

### Trick 1: 渐进式披露 把信息做成分层加载系统

Level 1: CLAUDE.md — 元规则入口

Level 2: SKILL.md — 按需调用能力包

Level 3: 参考文件/脚本 — 完成任务的细节 Trick 2: Tools 越少而精越好 Agent 的强大不在于工具箱里有多少把扳手

Claude Code 约 20 个工具，仍在审视是否需要

Vercel 精简工具后速度和可靠性显著提升

### Trick 3: Context Window 甜蜜区间 上下文利用率超过阈值后性能开始下降

Opus 4.6 长上下文维持七成检索命中率

顶级工程师保持 context 利用率在 60% 以下

Trick 4: Subagent 做 Context 隔离 复杂任务分配给独立 subagent 每个 subagent 在更小更干净的 context 中 主线程只做调度和收口 (Context Firewall)

![](image_112.png)

![](image_113.png)

## Harness 设计原则：执行层与反馈层

### 执行层：给 Agent 一套执行规划 Research → Plan → Execute → Verify

每个阶段单独 session，单独 context "Enter plan mode for ANY non-trivial task"

"If something goes sideways, STOP and re-plan immediately — don't keep pushing." —— Claude Code 负责人 Boris Cherny

人最该介入的地方：事前规划而非事后审核 一行糟糕的计划，长出几百行糟糕的代码 反馈层：Agent 的复利飞轮

"Anytime you find an agent makes a mistake, you take the time to engineer a solution such

that the agent never makes that mistake again." —— Mitchell Hashimoto

构建反馈闭环：

- 有效验证手段使产出质量提升 2-3 倍
- 自动迭代模式：做→验→不过→继续
- 每次失败都让系统永久变好 Autoresearch 闭环思路：

提出 idea → 实验 → 观察 → 保留/丢弃 → 循环

![](image_114.png)

![](image_115.png)

## Multi-Agent 协同：从 Vibe Coding 到 Coordination Engineering

### Agent 层级与 组织架构

### · 放弃ffi一台机器ffi上持续聊天模式

### · 角色划分：Dev / Architect /

Memory Keeper

- Ground Rules 注入所有 Agent Harness Engineering

基础设施需求

- Sandbox：安全隔离执行环境
- Team Memory：团队记忆系统
- Agent Dropbox：协作文件共享
- Agent 邮箱：独立通信系统
- CI/CD：完整回归测试环境 从 L1 到 L4 的演进
- L1 Prompt Engineering
- L2 Context Engineering
- L3 Harness Engineering
- L4 Coordination Engineering
- 最终：Intention Engineering

![](image_116.png)

![](image_117.png)

## 未来展望 与总结

### AI Agent Infra 的下一步

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

## AI Agent 基础设施的未来趋势

### 从 Harness 到 Coordination

### L1 问答质量 → L2 认知边界 → L3 执行闭环 → L4 组织协同

Multi-Agent Networks 成为下一代产品形态 类似ffiAgent 协作版飞书ffi：监工看板 + 协作 IM 平台

Agent 原生存储与数据范式 文件系统 + SQL 的融合（Agent-Native Storage） Agent 需要的不只是数据库，而是ffi理解一切ffi的存储平台

支持百亿级 Agent 租户的存储云平台

### 模型与 Harness 深度耦合 模型公司端到端做 Harness，应用公司也开始训模型

Continuous Learning: 基于自己的 Harness 和业务数据做开源模型 RL

"每行代码的保质期可能只有 2 个月" 企业级 Agent 基础设施平台 Serverless + 安全隔离 + 开源开放 + 全链路可观测 无代码到高代码平滑演进，CI/CD 天然集成

阿里云 AgentRun：做企业级 Agent 的最佳运行底座

![](image_123.png)

![](image_124.png)

## 总结：AI Agent 基础设施的核心要点

### 行业趋势

- AI 工程方法持续演进：Prompt → Context → Harness Engineering
- 核心竞争力转向系统层：Harness = 环境 + 工具 + 记忆 + 评估
- Multi-Agent 协同从实验走向生产，需要完善基础设施

### AgentRun 的答案

- Serverless 基础设施：零运维、极致弹性、0 到百万级并发
- 企业级 Runtime：高性能 Sandbox、会话亲和/隔离、动态存储挂载
- 开源开放：兼容主流框架、数据不出域、平滑演进
- 全链路可观测：Agent 不再是黑盒，数据飞轮持续提升效果 一句话总结

### 大模型正在重新定义软件 —— AgentRun 让企业级 Agent 跑得更快、更稳、更安全。

![](image_125.png)

![](image_126.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)
