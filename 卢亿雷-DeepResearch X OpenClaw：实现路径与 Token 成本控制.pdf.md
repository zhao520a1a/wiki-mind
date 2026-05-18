<!-- Auto-extracted by KBase Mind from: 卢亿雷-DeepResearch X OpenClaw：实现路径与 Token 成本控制.pdf | 22923 chars -->

## DeepResearch X OpenClaw：实现路径与 Token 成本控制

### 卢亿雷

白海科技创始人 & CEO

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

**目录**

### 01 行业现状与挑战

### 系统架构总览 02 核心技术设计 03

### 配置体系与平台化能力

## 04

### 05 06 Token成本优化及总结展望

### DeepResearch x 龙虾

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

# 行业现状挑战

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

![](image_20.png)

## 为什么需要 Deep Research？

### 传统搜索

### 关键词匹配 单次检索 链接列表 →

## RAG

向量检索 知识增强 单轮问答 → Deep Research 多轮循环研究 自主规划 完整报告输出

### 核心价值：用户不再需要手动搜索、整理、总结 — 智能体自主完成从「问题」到「报告」的 全流程

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## Deep Research 行业竞争格局

2024.12 Google 首发 Deep Research → 2025.02 OpenAI 跟进 → 各厂商快速入局 → 2026 进入成熟竞争期

## 10+ 主要产品/团队 3-30min

报告生成耗时范围 48.9 DR Bench 最高分 (Gemini) 25% 传统搜索量预计下降(2026)

### 主要玩家

Google Gemini 免费可用 · Gemini 3 Pro · DR Bench 领先

OpenAI ChatGPT o3/o4-mini · 技术深度强 · 30次/月(Plus)

Perplexity 速度最快(3-5min) · 100-300引用 · 过程透明

Anthropic Claude 安全审慎 · 多视角推理 · 可验证引用

xAI Grok 实时数据 · 与Perplexity集成 · 快速迭代

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

## 主流 Deep Research 产品深度对比

**维度 Google Gemini OpenAI ChatGPT Perplexity Claude**

底层模型 Gemini 3 Pro o3 / o4-mini 多模型混合 Claude Opus 4

生成耗时 5-20 分钟 5-30 分钟 3-5 分钟 5-20 分钟

报告长度 ~12,000 字 10,000-16,000 字 5,000-10,000 字 视任务而定

引用数量 20-50 20-50 100-300 20-40

研究规划 可编辑计划 自动规划 实时展示 多视角分析

核心优势 搜索生态集成 技术深度 速度与透明度 安全与准确性

主要短板 创意性不足 速度较慢 报告偏短 搜索源较少

市场洞察：Gemini 凭借 DR Bench 48.9 分暂时领先，但各家差距不到 4 分 — 竞争焦点正从「能力」转向「体验」和「生态」

数据来源: [1] DeepResearch Bench RACE Framework [2] 各产品官方文档 & Help Center [3] Bright Inventions AI DR Comparison 2025 [4] Perplexity/OpenAI/Google 官方博客

![](image_30.png)

## 技术趋势与演进方向

### 从 Chat 到 Agent

### · 对话范式已终结

- 竞争转向ffi能办事ffi的智能体
- Gartner: 2026年 40% 企业应 用
- 将嵌入任务型 AI Agent · Agentic Search 成为新战场

深度研究民主化

- 免费额度逐步开放
- ChatGPT 免费用户可用(受限) · Gemini 提供免费 Deep Research
- 技术门槛持续降低 生态与平台竞争
- Google/Microsoft 生态优势凸

显

- 企业 LLM API 份额:Claude

32% · OpenAI 25% · Google

20%

- 企业 AI 投资 370 亿美元 (2025) · 差异化从能力转向体验

### 定位

聚焦企业级场景：可配置的研究流程 · 多搜索源适配 · 多租户隔离 · 双模通信保障稳定性 — 面向 B 端提供可运营的 Deep Research 服务

数据来源: [1] Gartner 2025.08 预测 [2] Menlo Ventures 2025 Mid-Year LLM Report [3] Menlo Ventures 2025 State of GenAI ($37B)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

## Deep Research 落地的核心技术难题

各家产品能力趋同，真正的壁垒在工程落地。以下是我们在实践中识别的共性难题：

### 1 长任务稳定性

研究任务 20-30 分钟是常态，SSE 长连接在这个时间尺度上极不稳定。如何保证内容不丢、进度可追、断点可恢复？

### 2 研究过程的可控性

模型自主循环检索，但用户和运营方需要控制研究深度、指定搜索源、随时终止任务、过滤无关输入。如何在ffi自主" 和ffi可控ffi之间取得平衡？

### 3 多租户下的配置复杂度

不同客户对报告形式、搜索服务、澄清方式的诉求各不相同，且每次调用可能还要临时覆盖。如何设计一套不失灵活 的配置体系？

### 4 多格式输出一致性

同一份报告要输出 PDF、Word、HTML 三种格式，还要精确还原引用角标。Markdown 到三种格式的渲染如何保证 一致？

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

# DeepResearch X 龙 虾

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

## OpenClaw：2026 年第一现象级 AI 项目

## 320K+ GitHub Stars

## 60天超越 React 十年纪录

1,000+

**全球贡献者**

每周活跃提交者 1,000+ 30,000+ Clawhub skills 可扩展 Agent 能力边界

**什么是 OpenClaw？**

奥地利工程师 Peter Steinberger 于2025年11月发布的开源 AI Agent 框架。

核心定位：本地优先、自主执行。用户通过 IM （Slack/Whatsapp等）用自然语言下达指令，AI 自主规划并 执行文件操作、浏览器自动化、数据抓取等复杂任务。

2026.2.14 创始人被 OpenAI 收编，项目移交开源基金会。

数据查询与 2026 年 3 月 20 日

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## OpenClaw的技术架构

Chat channels（聊天渠道）：通过 聊天工具与 OpenClaw 交互， 适配器统一各平台消息格式。

Gateway（网关核心）：Node.js 核心进程，含三大子系统—— Session manager 隔离会话、Lane queue 编排任务、Skill selector 按需注入技能。

Memory system（记忆系统）：双层结构。每日日志提供短期上下 文，MEMORY.md 存储长期信息，/compact 命令压缩时先持久化防 遗忘。

Trigger / heartbeat（触发/心跳）：通过 cron、webhook、Gmail 等机制主动唤醒 AI，无需用户先开口即可行动。

AI model（大模型）：Gateway 将上下文发送给 LLM（Claude、 GPT 或本地模型），返回推理结果和工具调用指令。

Local tools（本地工具）：浏览器控制、Shell 命令、日历邮箱等 50+ 集成，全部运行在用户本地，数据不外泄。

![](image_54.png)

![](image_55.png)

![](image_56.png)

## 「养龙虾」到底在养什么？

操作电脑

浏览器自动化、文件管理、多步骤任务串联

IM 交互 企微 / 飞书 / 钉钉 / Slack /Whatsapp等原生接入

**培育专属 Agent**

持续投喂指令 + 偏好校准 + 经验沉淀

24/7 运行 Token 消耗是对话的百倍至千倍

从「对话交互时代」迈入「行动执行时代」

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

## 全球巨头 + 国内大厂全面入局

海外巨头 OpenAI 收编创始人，整合 Agent 能力；

NVIDIA GTC 发布 NemoClaw / OpenShell 国内「类龙虾」产品全景 智谱 AutoClaw/澳龙 月之暗面 Kimi Claw Minittiax MaxClaw 阿里 CoPaw（开源） 字节 ArkClaw 百度 DuClaw 腾讯 QClaw/WorkBuddy 有道 LobsterAI 小米 miclaw 阿里云 JVS Claw 国内企业动态

智谱、月之暗面、Minittiax、阿里、字节、百度、 腾讯、有道、小米等 13+ 企业集体入局 云端 SaaS + 本地部署两条路线并行

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

## 在 OpenClaw 中实现 Deep Research：要点与难点

### 实现要点

## 1 Skill 插件封装

将 Deep Research 三阶段流程封装为 SKILL.md 插件，复 用 OpenClaw 技能系统 2 多模型路由 利用 OpenClaw 的 model failover 能力，按研究阶段选择 最优模型（规划用强模型、检索用快模型） 3 消息通道适配 通过 OpenClaw 的 23+ 消息通道统一输出研究报告，适配

不同平台的消息长度限制 4 本地数据安全 OpenClaw 本地优先架构天然满足数据隐私需求，研究过 程数据不离开用户设备 核心难点 1 长任务与消息通道冲突 研究任务 20-30 分钟，但 WhatsApp/Telegram 有消息超时和

长度限制，需要增量推送+断点恢复 2 多平台渲染差异 Markdown 报告在 Signal/Slack/Web 中渲染效果不同，需要按 通道自适应格式化 3 Token 消耗放大

Agent 框架增加工具调用上下文开销，单次研究 Token 消耗可 能是直连 API 的 3-5 倍 4 并发与隔离 多用户同时发起研究任务，本地资源有限，需要任务队列管理 与上下文隔离

### 我们的思路

不重新造轮子，而是将成熟的 Deep Research 引擎以 Skill 插件形式集成到 OpenClaw。核心研究能力（规划、检索、生成）由 后端服务提供，OpenClaw 负责通道适配、用户交互和任务管理。下文详述的架构设计正是基于这一分层思路。

![](image_73.png)

# 系统架构总览

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

## 系统架构全景

8 / 29

白海搜索

![](image_79.png)

![](image_80.png)

## DeepResearch模型训练

8 / 29

![](image_81.png)

![](image_82.png)

## DeepResearch模型训练

8 / 29

![](image_83.png)

![](image_84.png)

## 三阶段流程设计

## 1

## 需求分析

### · 意图识别与拒答判断

### · 需求澄清交互

- 自然语言 / 表单式
- 报告形式预判 → 2 研究规划
- 自动生成研究计划
- 复杂度评估
- 用户确认(可跳过) · 搜索策略制定 → 3 深度研究与报告
- 循环检索与分析
- 增量内容输出
- 进度百分比追踪
- 多格式报告生成

![](image_85.png)

![](image_86.png)

![](image_87.png)

![](image_88.png)

## 核心设计原则

## C 可配置性

### 三层配置逐层覆盖 每个环节可定制

灵活适应不同场景

O 可观测性 实时进度百分比 中间处理信息输出 多维数据监控 I 多租户隔离 账户级数据隔离 独立鉴权Token 配置互不干扰 D 双模通信 轮询模式保稳定 SSE模式保实时 按需选择

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

### 通信方案 · 增量输出 · 进度追踪 · 任务控 制 核心技术设计

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

## 通信方案选型：轮询 vs SSE

![](image_99.png)

![](image_100.png)

## 增量内容输出机制

### 内容块设计

{ "task_id": "dr_20240315_001", "blocks": [

{ "block_id": "blk_007", "type": "content", "text": "根据检索结果...", "sequence": 7

} ],"progress": 45, "is_complete": false

}· 每个内容块带唯一编号

- JSON 格式标识，支持客户端拼装
- 增量输出，仅返回新产生内容 输出流程

## 1 模型生成内容片段

2 服务端缓存内容块 + 编号 3 客户端轮询请求 4 返回增量内容块 + 进度 5 客户端拼装渲染 首次轮询返回第三阶段所有已产生历史

![](image_101.png)

![](image_102.png)

![](image_103.png)

## 进度与过程可视化

### 进度百分比 45%

进度 = 当前循环轮数 / 循环轮数硬上限

循环结束 → 固定输出 100% 处理信息 "process_info": [

{ "title": "搜索行业报告", "detail": "检索到 15 篇相关文献..." }, { "title": "分析竞品数据", "detail": "提取了 8 个关键指标..." }

]

### 轮询间输出示意

轮询 \#1 全部已产生历史 t=0s

**→**

轮询 \#2 间隔内新增信息 t=5s

→

轮询 \#3 间隔内新增信息 t=10s → 轮询 \#N 最终内容 100% t=完成

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

## 任务控制：终止与拒答

### 终止研究任务

- 支持研究过程中随时终止
- 终止后释放模型和服务占用
- 保证资源不被长期占用
- 客户端收到终止确认后停止轮询 1. 客户端发起终止 2. 服务端中断模型调用 3. 释放计算资源 4. 返回终止确认 拒答机制
- 对用户输入进行意图识别
- 拒绝与深度研究无关的输入
- 判定拒答时直接终止任务
- 向客户端输出特定拒答标识 开关控制 默认关闭 关闭时跳过拒答判断，直接执行研究任务

![](image_108.png)

![](image_109.png)

![](image_110.png)

## 端到端交互时序

![](image_111.png)

![](image_112.png)

# 三层配置 · 搜索集成 · 报告输出

### 配置体系与平台化能力

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

## 三层配置架构

白海搜索(默认）

![](image_118.png)

![](image_119.png)

## 研究过程可定制

### 澄清形式 自然语言澄清 · 表单式澄清

默认：自然语言 根据场景选择最适合的用户交互方式 研究规划确认

需要确认 · 跳过确认 默认：不跳过 跳过时直接使用模型生成规划执行

### 报告复杂度 简单 · 复杂 · 自动

默认：复杂 影响研究深度、循环轮数和最终质量

报告形式 通用 · 自动 默认：通用 优先级高于需求分析阶段的模型判断

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

## 多格式报告输出

### 纯文本模式 Markdown 渲染结果输出为：

PDF 渲染后的排版文档 Word 可编辑的文档格式

HTML 网页版报告 纯文本 + 可视化报告 在纯文本基础上额外输出：

- 纯文本的 PDF / Word / HTML
- 模型生成的 HTML 可视化报告
- 包含图表、交互式内容

### 文件角标还原

生成 Word & PDF 时，基于 URL 编号结果，使用固定格式替换模型原始输出的 [ref_n] 标记，实现引用角标的精确 还原。 文件支持按需查询、获取和分享。

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

## 外部搜索服务集成

### 白海搜索 默认 标准搜索引擎

内置集成 无需额外配置

百度搜索 可选 中文搜索增强 需提供鉴权凭证 适合中文场景 阿里搜索 可选 多模态搜索 需提供鉴权凭证 适合电商/技术

### 选择逻辑

- 调用接口: 参数指定 \> 账户静态配置 \> 系统默认
- 调用方提供外部搜索服务对应的鉴权凭证

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

## 账户与鉴权管理

### 账户体系

**账户**

唯一 ID + 账户名称

数据完全隔离（输入 & 输出）

Token A (生产环境) 启用 Token B (测试环境) 启用 Token C (已禁用) 禁用 Token 管理 & 数据隔离

Token 管理

- 每个账户可拥有多个鉴权 Token
- Token 支持设置别名（必须）
- 支持新增、禁用和恢复操作 数据隔离
- 传入 DR 服务的所有数据 — 隔离
- DR 服务输出的所有数据 — 隔离
- 不同账户间严格隔离

![](image_134.png)

![](image_135.png)

![](image_136.png)

## 数据监控与服务配置

### 数据监控

支持任意数据 × 任意维度的交叉统计

统计维度 示例数据 账户 调用次数 / Token用量 时间 日均任务数 / 峰值并发

搜索源 各搜索服务调用量

复杂度 简单/复杂任务分布 状态 成功/失败/终止率 服务配置管理

账户级静态配置，通过独立 Config API 管理

基础服务设置

报告复杂度 · 搜索服务 · 拒答开关 外部服务设置 搜索鉴权凭证 · 服务端点配置

偏好设置

报告风格 · 澄清形式 · 个性化项

![](image_137.png)

![](image_138.png)

![](image_139.png)

# Token 消耗优化

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

![](image_144.png)

## Token是智能时代的"电力"与"流量"

Sources: Introl Blog, Sanand LLM Pricing, FinOps Foundation

工业时代 电力 没有电，工厂停摆 电力是一切工业生产的基础 国家电网 = 基础设施 电费 = 生产成本的核心变量

省电技术 = 竞争力 信息时代 流量 / 带宽 没有网，企业脱节 流量是数字经济的血液

CDN / 云计算 = 基础设施 带宽费 = 运营成本的核心变量 流量优化 = 竞争力 智能时代 Token

没有Token，AI停摆 Token是AI Agent思考和行动的燃料

Token优化平台 = 新基础设施 Token费 = AI应用的核心成本 Token优化 = 核心竞争力 谁掌揧 Token 优化能力，谁就掌揧 AI 时代的成本主动权——正如电力之于工业、流量之于互联网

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

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

![](image_164.png)

![](image_165.png)

## Token成本全栈公式

### Total Cost Per Request =

**( Input × P_in ) + ( Output × P_out ) + Retrieval + Embedding + Orchestration + Observability − Cache Input Tokens 30-40% 用户Prompt消耗 Output Tokens 40-50% 模型生成输出**

Retrieval 5-10% RAG检索查询

**Embedding 3-5% 向量嵌入维护 Orchestration 5-15% Agent编排开销**

Cache Savings

\- 10~30% 缓存节省（减项）

![](image_166.png)

![](image_167.png)

## Deep Research Token 成本分析

单次深度研究的 Token 消耗远超普通对话，优化空间巨大

### 需求分析阶段 ~10% 总消耗占比

## Input: 2-5K tokens

Output: 1-3K tokens

澄清问题+研究计划 深度研究阶段 ~75% 总消耗占比 Input: 50-200K tokens Output: 10-30K tokens 多轮检索+上下文累积 报告生成阶段 ~15% 总消耗占比 Input: 20-50K tokens Output: 5-15K tokens 长报告+引用整理

### 核心发现

深度研究阶段占 75% 成本，多轮检索的上下文窗口持续膨胀是主因。Output Token 单价是 Input 的 3-5 倍，控制输出长度的 ROI 最高。 单次研究总消耗可达 80K-300K tokens，Agent 框架（如 OpenClaw）还会额外增加 30-50% 的工具调用开销。

QCon 全球软件开发大会 32 / 36

![](image_168.png)

![](image_169.png)

![](image_170.png)

![](image_171.png)

## Deep Research 龙虾 Token 降本策略全景

### 1 语义缓存 请求前

### 对相似研究请求做语义匹配，

命中则跳过 LLM 调用直接返回

2 Prompt Cache 请求前 固定系统提示词为前缀，利用 API 原生缓存减少重复计费 3 模型路由 请求中 按子任务复杂度分流：规划用 强模型，摘要/提取用轻量模型

### 4 输入压缩与裁剪 请求中 滑动窗口+历史摘要替代全文， 控制每轮上下文长度上限

5 Output 精确控制 响应控制

中间轮次只要结构化摘要不要 全文，Output 单价远高于 Input 6 研究轮次收敛 流程控制 设定信息增益阈值，新一轮检 索无显著新信息时提前终止

QCon 全球软件开发大会 33 / 36

![](image_172.png)

![](image_173.png)

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

## Token 优化实战：行业数据与落地效果

### 按请求生命周期分层优化 请求前

语义缓存 · Prompt Cache

命中即跳过，不产生调用 请求中 模型路由 · 上下文裁剪

选对模型，压缩输入

**响应后**

Output 精控 · 轮次收敛 控制输出量，减少总轮次 行业实测数据 优化手段 实测效果 数据来源

模型路由 o3→o4-mini $10→$0.9 /次 Artificial Analysis

**语义缓存**

↓ ~73%

高重复场景 Redis LangCache Prompt Cache

↓ ~90% 重复前缀 Anthropic/OpenAI 上下文压缩 ↓ ~80% Input tokens

## Zylos Research

**综合叠加**

↓ 60-80% 总成本 多源交叉验证

### 关键结论

单次 Deep Research 原始成本：o3 约 $10/次，o4-mini 约 $0.9/次（Artificial Analysis 实测 10 queries） 组合优化后可控制在 $1-3/次 — 模型路由是 ROI 最高的单一策略，缓存+压缩进一步叠加 先量化再优化，降本不降质 — 全链路 Token 监控 + 研究质量评测（RAGAS）守住质量红线

数据来源：Artificial Analysis, Redis, Zylos Research, Anthropic/OpenAI 官方文档

![](image_179.png)

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

前沿技术

## LLMLingua 提示词压缩

Microsoft Research

### 压缩流程

原始提示词 (845 tokens)

↓ 小模型计算信息熵 ↓ 低信息量Token被剥离

↓ 压缩后 (485 tokens)

2-5x 提示词压缩率，几乎无质量损失 技术演进 V1: 信息熵启发式压缩 V2: GPT-4蒸馏BERT编码器，Token级二分类 已集成: LangChain + LlamaIndex 每次调用隐形节省360+ tokens

![](image_184.png)

前沿技术

## FrugalGPT 模型级联策略

### 小模型 (Haiku / mini)

### 成本极低、速度极快 → 中型模型 (Sonnet / 4o) 平衡性能与成本

→ 旗舰模型 (Opus / o1) 复杂任务兆底

### Stanford研究实证结果

### ↓ 98%

推理成本削减 +4% 核心逻辑

- 小模型先试 + 置信度评估器
- 绝大多数流量在低成本层消化
- 只有复杂任务触发旗舰模型
- 测试集: HEADLINES / OVERRULING / COQA

![](image_185.png)

前沿技术

## 推测解码 Speculative Decoding

### 草稿模型

Draft Model 小、快、推测未来Token序列 →→→

目标模型 Target Model 大、并行验证草稿序列的正确性

## 111% 吞吐量提升

EAGLE-3

60% 预处理消耗降低 Amdocs 3x 吞吐量提升 Snap 80% 延迟缩减 Amdocs

![](image_186.png)

## 总结与展望

### 关键收获

1 双模通信保障稳定 轮询保稳定 + SSE 保实时，按需选择

2 三层配置灵活可控 默认→静态→参数，逐层覆盖满足多样需求

3 开源框架可集成 OpenClaw 等开源 Agent 框架是 Deep Research 落地的有效载体

4 Token 降本 65%+ 缓存+路由+裁剪三层降本，质量不降

5 平台化多租户 账户隔离 + 监控 + 服务配置，可规模化运营

### 未来方向

### 多 Agent 协作 · 更智能的自适应规划 · 多模态研究能力 · 实时数据源接入 · 开源生态持续降本

QCon 全球软件开发大会 35 / 36

![](image_187.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

![](image_192.png)
