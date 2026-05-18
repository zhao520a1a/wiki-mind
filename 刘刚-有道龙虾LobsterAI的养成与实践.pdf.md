<!-- Auto-extracted by KBase Mind from: 刘刚-有道龙虾LobsterAI的养成与实践.pdf | 20479 chars -->

## 有道龙虾LobsterAI的养成 与实践

### 刘刚

### 网易有道

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03 04

有道龙虾产品全景 有道龙虾的起源

架构选型与设计实践

Vibe Coding实践

3

05 未来规划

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

# 有道龙虾产品全景

### 全场景个人助理 Agent

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## 工具碎片化的困境

### ·写文档 → 工具 A

·做表格 → 工具 B

·搜信息 → 工具 C

·发邮件 → 工具 D

·做 PPT → 工具 E

每天在 5-10 个工具间反复切换

·写文档 → 工具 A

·做表格 → 工具 B

·搜信息 → 工具 C

·发邮件 → 工具 D

·做 PPT → 工具 E 更深层的问题

工具不互通 — 搜完信息还得手动粘贴

无法自动化 — 重复性工作每天手动执行

不记得你 — 每次从零开始

只能坐在电脑前 — 离开就无法操控

![](image_25.png)

![](image_26.png)

## 什么是有道龙虾

打造 PC 端全场景个人助 理 Agent，深度覆盖数据 分析、文档处理、PPT 生 成、视频制作、邮件工作 流等日常生产力场景。 全场景Agent助理 告别繁琐的命令行配置。 作为一款标准的 PC 桌面 端应用，双击即可完成安 装，为用户提供零门槛、 沉浸式的 AI 交互体验。 极简安装开箱即用 国内大厂首个全面开源的 Agent 级产品。2026 年 2 月上线首周 GitHub Star 突破 3000，与全球 开发者共建开放的 AI 生 态。 100%开源龙虾 告别全量文件云端上传， 支持本地构建知识库与代

### 码执行。完美兼容本地私

### 有化大模型，让企业敏感 数据真正留在本地。 数据隐私安全可控

![](image_27.png)

![](image_28.png)

## 开源开放的AI生态

![](image_29.png)

![](image_30.png)

![](image_31.png)

## OpenClaw 创始人公开称赞

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

## 有道龙虾 — 全场景 Agent 助理

### 一句话驱动

"帮我分析数据，生成报告，发到邮箱" 技能文档/表格/PPT/视频/搜索/邮件 定时任务 "每天 9 点收集科技新闻" 手机远程操控

钉钉/飞书/Telegram/Discord 越用越懂你 记忆系统，跨会话记住偏好 跨平台 macOS / Windows / Linux

![](image_36.png)

![](image_37.png)

## 有道龙虾-功能概览

![](image_38.png)

![](image_39.png)

![](image_40.png)

## 有道龙虾-Skill

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

## 有道龙虾-定时任务和MCP

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

## 有道龙虾-多Agent和多机器人

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

## 有道龙虾-核心功能

只需要输入最终目标（比 如"帮我分析这份财报并 做成 PPT"），它会自己 思考第一步干什么、第二 步干什么，遇到问题自主 调用工具解决。 Agentic 架构 内置丰富 Skills 技能，自 动执行复杂工作流；深度 支持 MCP 协议，一键打 通本地与企业外部数据孤 岛。 Skills & MCP 支持自然语言设定灵活周 期任务，后台独立静默运 行互不干扰，完成后自动 将结果推送到指定频道， 实现 7×24 小时工作流闭 环。 定时任务 全面打通钉钉、飞书、企 微等主流 IM。一部手机即 可随时远程唤醒 Agent 派

### 发任务，不在电脑前，也

### 能用手机微信/钉钉指挥它 干活。手机端控制

![](image_53.png)

![](image_54.png)

## 使用案例

场景 1 每天需要追踪行业动态

每天早上自动获取最新资讯， 无需手动操作。 用户输入

### USER

"每天早上 9 点，搜索 AI 领域最新新闻，生成一份 Word 日报，发到我邮箱" 最终产出

✓ 全程无人值守，第二天打开邮箱就能看到

执行流程 1 定时任务触发 scheduled-task

### 2 搜索并抓取新闻 web-search

3 生成 .docx 日报 docx

4 发送邮件 imap-smtp-email

![](image_55.png)

![](image_56.png)

## 使用案例

场景 2 出差路上临时需要处理

### 任务

手机上发一句话，桌面 Agent

### 自动完成复杂任务。

### 用户输入

USER "基于电脑上 XX 的资料，结合竞品 XX 最近的融资 新闻，整理成一页 PDF 发给我" 最终产出

✓ 手机上发一句话，桌面 Agent 自动完成

执行流程

1 IM 消息触发 IM gateway 2 搜索抓取新闻 web-search

3 生成 PDF 报告 pdf

4 IM 回复文件 IM gateway

![](image_57.png)

![](image_58.png)

## 使用案例

场景 3 销售/运营每天下载报表

进行数据分析

### 从数据下载到分析再到发送，

Agent 一条龙搞定。 用户输入 USER "帮我下载 XX 平台昨天的销售数据，根据要求 xxx，

生成一份数据报表，发送到 xxx 邮箱" 最终产出

✓ 从数据下载到数据分析再到邮件发送，Agent 一条龙搞定

执行流程 1 数据下载 2 匹配用户需求 3 生成数据报表

4 发送到指定邮箱 imap-smtp-email

![](image_59.png)

![](image_60.png)

## 使用案例

场景 4 HR 自动简历筛选

### 自动化筛选简历，HR 只需最终

### 审阅微调。 用户输入

USER "帮我把 XX 网站上近 7 天未筛选的简历，按如下要 求筛选出来，具体要求为：XX" 最终产出

✓ 简历筛选自动完成，用户只需审阅微调

执行流程

### 1 抓取招聘网站简历

2 按要求自动筛选 3 生成筛选报告

### 4 发送完成提醒

![](image_61.png)

![](image_62.png)

## Claw类产品对比

![](image_63.png)

![](image_64.png)

![](image_65.png)

# 有道龙虾的起源

### 从chat工具到全场景个人助理 Agent

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

## 有道龙虾的起源

### 团队：AI+教育

### 硬件产品

词典笔、答疑笔

### 小P老师

K12全科答疑 Chat模式

### 视频讲解

基于用户输入生成2分钟图文讲解视频 教育场景AI Agent

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

## 有道龙虾的起源

### 突破垂类Agent边界，布局通用场景

### 现有痛点

垂类Agent能力局限，仅能解决单一场景问题，普适性不足

### 需求洞察

2025年AI编程Agent工具普及，非技术人员急需易用的AI办公工具

### 原型诞生

基于Claude Agent SDK，开发产品原型，适配普通用户交互逻辑

![](image_75.png)

![](image_76.png)

## 有道龙虾的演进

### FisherChat

### 支持多种模型，主要给产品研发 团队使用

大模型chat工具 FisherChat

### 基于claude-agent-sdk构建，支 持skill，扩展使用场景

### 支持skill调用，扩展办

公场景 FisherChat 受到OpenClaw启发，增加IM和

定时任务功能 支持IM和定时任务

### LobsterAI

作为开源项目，积极拥抱 OpenClaw生态 内核切换为 OpenClaw

![](image_77.png)

![](image_78.png)

## FisherChat

### 团队内部工具

### Chat功能

支持多种模型，内置支持 OpenAI（GPT 系列）、Anthropic （Claude 系列）、Google（Gemini 系列）、DeepSeek、 Ollama（本地模型）等主流提供商

### Skills功能

基于claude-agent-sdk构建，支持skill，扩展使用场景

### 项目管理

支持为不同使用场景创建独立的 Project，配置专属 System Prompt 指定工作目录，让 AI 在明确上下文中工作 多会话管理，历史记录持久化存储

![](image_79.png)

![](image_80.png)

![](image_81.png)

## FisherChat

### 开源桌面Agent

### 定时任务

支持通过桌面端软件，IM 机器人设定定时任务

### MCP

支持MCP功能，允许用户安装第三方MCP工具

### IM

支持IM软件：钉钉，飞书，Telegram和Discord

![](image_82.png)

![](image_83.png)

![](image_84.png)

## LobsterAI

### 有道龙虾

### OpenClaw内核

内核从claude-agent-sdk切换为Openclaw运行时

### 多Agent

支持配置多个agent，提升不同场景的使用效率

### IM多机器人

飞书，钉钉，QQ等支持多机器人配置

![](image_85.png)

![](image_86.png)

![](image_87.png)

# 架构选型与设计实践

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

架构选型 有道龙虾技术框架 Electron框架 跨平台，支持windows，mac和linux 模型支持友好 React框架 React框架实现UI层渲染 模型支持友好 Typescript 静态类型，有利于构建复杂项目 模型支持友好 28

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

## 有道龙虾架构-claude-agent-sdk内核

### 整体架构

### anthropic格式

第三方模型需要转换为anthropic格式

### IM 机器人

基于飞书，钉钉，Telegram等平台开放API实现 连接，状态，富媒体信息需要处理

### 沙箱

Qemu+自定义镜像 windows运行较慢，需开启硬件加速

![](image_98.png)

![](image_99.png)

![](image_100.png)

### OpenClaw 一个开源的、自托管的AI Agent执行框架

### 从"对话"到"执行"

不只是像 ChatGPT 那样聊天，而是能接管键盘、鼠标、浏览器和终端执行任务。 全天候自主运行

支持 7×24 小时在线，甚至在你睡觉时也能自动处理邮件、监控数据或编写代码。 强大的连接性

原生支持 WhatsApp、Discord、Slack等通讯工具。 持久化记忆

具备基于 Markdown 和上下文压缩技术的长效存储能力，比普通聊天机器人更懂你的习 惯。

![](image_101.png)

![](image_102.png)

![](image_103.png)

## OpenClaw

### 数据见证奇迹——OpenClaw 的现象级爆发

### 垂直式爆发

2026 年 2 月起，GitHub Star 曲线呈 90 度垂直上升，被社区称为"龙虾大爆炸"。 星标里程碑

72 小时： 狂揽 100,000+ Stars（创 GitHub 历史最快纪录）。 60 天： 突破 300,000 Stars，正式超越 React（10年积累）和 Linux，登顶 GitHub 实用软件榜首。 流量冲击

官网一周内录得 2,000,000+ 次独立访问。

![](image_104.png)

![](image_105.png)

![](image_106.png)

## OpenClaw生态

### OpenClaw内核的优势

### 生态成熟

第三方支持会更好，例如微信，QQ等 Skill 插件生态（ClawHub）：内置上万种开箱即用技能（办公、开发、运 维等）

### 功能高度复用，避免重复造轮子

原有功能可快速迁移、封装、复用，不需要重新设计交互与调度。 新功能如多agent可直接复用

### 长期维护成本低

桌面端系统环境复杂，降低修复bug成本 社区活跃，问题修复、功能迭代更快

![](image_107.png)

![](image_108.png)

![](image_109.png)

## OpenClaw生态

### OpenClaw内核的劣势

### 桌面应用vs服务

LobsterAI是桌面应用，对交互响应速度要求较高 OpenClaw是个服务，一些配置变更必须重启网关，导致响应慢

### 问题响应速度慢

部分功能如IM依赖第三方，bug修复需要等待 OpenClaw自身的一些bug，需要等待官方修复

### OpenClaw问题

OpenClaw 目前处于极高速迭代期，API 变更频繁，需要投入人力进 行版本对齐 OpenClaw功能多，依赖复杂，运行占用资源较高

![](image_110.png)

![](image_111.png)

![](image_112.png)

## 有道龙虾架构

### OpenClaw内核架构

### OpenClaw运行时

agent核心功能通过OpenClaw实现

### IM机器人

通过OpenClaw的插件实现

### MCP

MCP Bridge：在 LobsterAI 侧启动 MCP server → 发现工具 → 转为 OpenClaw 的自 定义工具注入

![](image_113.png)

![](image_114.png)

![](image_115.png)

## 设计实践-OpenClaw

### 集成方案

### 源码集成

实现函数级别的功能调用，灵活性强 同一个进程，数据共享方便，功能延迟低 侵入性较强, OpenClaw升级成本较高

### 独立进程（runtime）

只能通过OpenClaw提供的接口调用功能 OpenClaw runtime独立，OpenClaw升级成本较低 通过patch形式实现必要的功能修改（OpenClaw版本） 已有功能和OpenClaw独立存在，方便功能迭代和替换

![](image_116.png)

![](image_117.png)

![](image_118.png)

## 设计实践-OpenClaw

### runtime构建

### 源码管理

支持版本配置

### 插件管理

OpenClaw插件配置

### Patch管理

patch支持不同OpenClaw版本

![](image_119.png)

![](image_120.png)

![](image_121.png)

## 设计实践-OpenClaw windows启动慢

![](image_122.png)

![](image_123.png)

![](image_124.png)

## 设计实践-OpenClaw windows启动优化

![](image_125.png)

![](image_126.png)

![](image_127.png)

## 设计实践-OpenClaw启动流程

![](image_128.png)

![](image_129.png)

![](image_130.png)

## 设计实践-MCP

### MCP功能

### MCP管理

提供MCP的应用市场 允许用户安装自定义的MCP

![](image_131.png)

![](image_132.png)

![](image_133.png)

## 设计实践-MCP核心设计

![](image_134.png)

![](image_135.png)

![](image_136.png)

## 设计实践-MCP启动流程

![](image_137.png)

![](image_138.png)

![](image_139.png)

## 设计实践-MCP 工具调用

![](image_140.png)

![](image_141.png)

![](image_142.png)

## 设计实践-IM会话同步

![](image_143.png)

![](image_144.png)

![](image_145.png)

## 设计实践-IM会话同步机制和局限性

45 流式事件 — 实时但可能丢失 (WebSocket 断连/重连) chat.history — 权威但有延迟 (limit=50 滑动窗口) sessions.list — 被动发现 (10s 轮询, limit=200) WebSocket 传输 — 自动重连 2s→30s，可能中断

![](image_146.png)

![](image_147.png)

![](image_148.png)

## 设计实践-IM会话同步问题

![](image_149.png)

![](image_150.png)

![](image_151.png)

## 设计实践-History-First 与对账算法

![](image_152.png)

![](image_153.png)

![](image_154.png)

## 设计实践-事件缓冲机制

48 缓冲: pendingUserSync=true 期间所有 chat/agent 事件进入 bufferedChatPayloads / bufferedAgentPayloads 预取: reconcileWithHistory 获取用户消息写入 SQLite (最多 2 次重试) 回放: pendingUserSync=false 后按 seq 排序合并回放，保证消息顺序正确

![](image_155.png)

![](image_156.png)

![](image_157.png)

## 设计实践-双路径完成机制

49 缓冲: pendingUserSync=true 期间所有 chat/agent 事件进入 bufferedChatPayloads / bufferedAgentPayloads 预取: reconcileWithHistory 获取用户消息写入 SQLite (最多 2 次重试) 回放: pendingUserSync=false 后按 seq 排序合并回放，保证消息顺序正确

![](image_158.png)

![](image_159.png)

![](image_160.png)

## 设计实践-数据存储与设计决策

![](image_161.png)

![](image_162.png)

![](image_163.png)

## 设计实践-IM会话同步数据流

![](image_164.png)

![](image_165.png)

![](image_166.png)

## 设计实践-配置同步与密钥安全

### 三层分离架构

### 配置层

OpenClawConfigSync 构建 openclaw.json，所有密钥使用 ${VAR} 占位符替代

### 密钥层

Secret Environment Variables openclaw.json中敏感信息使用环境变量保存 OpenClaw启动时动态注入

### 运行时层

Gateway Process Gateway 启动时从环境变量解析占位符，获取 真实密钥发起 API 调用

![](image_167.png)

![](image_168.png)

![](image_169.png)

## 设计实践-密钥安全

![](image_170.png)

![](image_171.png)

![](image_172.png)

## 设计实践-配置同步

### 配置同步流程

### 触发时机

用户修改 LLM 供应商 / IM 频道配置 Agent / Skill / MCP 配置变更 工作目录变更 / 会话启动前

### 原子写入

问题：写入中途崩溃writeFileSync 写到一半崩溃 → 半截 JSON → Gateway 启动失败 解法：tmp + rename 先写入 .tmp-{timestamp}，再 fs.renameSync() 覆盖。rename 是文件系统的原子操作 — 要么完 成，要么不发生

![](image_173.png)

![](image_174.png)

![](image_175.png)

## 设计实践-AGENTS.md

### AGENTS.md 受控注入

### 用户内容与系统配置

用 HTML 注释标记分区，让用户自由编写的内容与系 统自动管理的策略安全共存。 注入的策略

System Prompt— 用户在设置中配置的系统提示词 Web Search Policy— 指导模型使用 browser/web_fetch Exec Safety Policy— 删除操作前必须确认 Memory Policy— 记忆持久化的 write-before-confirm Scheduled Task Prompt— 定时任务引擎指引

### 设计保证

幂等：内容相同时跳过写入，不改 mtime 原子：同样使用 tmp → rename 模式 降级：无用户内容时加载 bundled 模板

![](image_176.png)

![](image_177.png)

![](image_178.png)

## 设计实践-变更检测与重启策略

### 重启策略

### 无操作

配置和密钥均未变更 → 不重启、不写入、零开销

### 热加载

仅 openclaw.json 内容变更 → 原子写入文件， Gateway 文件监听自动加载

### 硬重启

密钥变更 / IM 绑定变更 / 显式请求 → 停止进程 → 注 入新 env → 重新 spawn

![](image_179.png)

![](image_180.png)

![](image_181.png)

# Vibe Coding实践

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

Vibe Coding 实践 有道龙虾：Vibe Coding 什么是 Vibe Coding？ 由 Andrej Karpathy 提出： 编程不再是逐行编写代码，而是与 AI 协作的"对 话式创作" 核心转变： 从关注语法转向关注意图和结果 Vibe Coding目标 利用 vibe coding 快速验证商业想法 追求"极速迭代"而非"过度工程化" 探索vibe coding的能力边界 积累vibe coding的软件管理经验 58

![](image_187.png)

![](image_188.png)

![](image_189.png)

## AI能力开发等级

![](image_190.png)

![](image_191.png)

![](image_192.png)

Vibe Coding 实践 AI编程成本 Coding Plan 成本较低 限流，限速，限制产品 适合个人开发和小团队 适合中小规模开发项目 企业端Token付费方案 成本较高 服务较为稳定 适合大团队中大规模的项目 未来开发 传统开发，成本优势 AI开发，效率优势 60

![](image_193.png)

![](image_194.png)

![](image_195.png)

## Vibe Coding 实践

### 舒适期

### 项目规模小，复杂度低

代码生成质量高 开发流程：需求-\>计划-\>执行-\>验证 循环

### 开发任务分配

类似工单系统，智能派单，高效流转 功能开发跟人无关

### 代码合并

冲突较少，ai基本可以解决 回归测试问题少，成本低

![](image_196.png)

![](image_197.png)

![](image_198.png)

## Vibe Coding 实践

### 痛苦期

### 项目规模大，复杂度高

AI倾向使用局部最优方案，忽略整体架构 拆东墙补西墙 头疼医头脚疼医脚

### 无法按时交付软件

发版时，多个PR合并冲突多 已有功能会被修改

### AI模型幻觉

分析代码时有概率产生错误信息

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

Vibe Coding 实践 项目管理经验 Spec-Driven Development 规范驱动开发，尤其是核心业务模块 文档中包括功能，设计，测试，边缘用例等 Test-Driven Development PR时提前发现问题 单元测试和集成测试尽量覆盖 E2E测试，覆盖核心功能 方案评审 开发需要对模型方案进行详细评审 开发需要对项目架构层面有详细了解 重要模块需要设计评审 63

![](image_203.png)

![](image_204.png)

![](image_205.png)

# 未来规划

![](image_206.png)

![](image_207.png)

![](image_208.png)

![](image_209.png)

![](image_210.png)

## 从 Chatbot 到 Claw（Agent OS）

![](image_211.png)

![](image_212.png)

![](image_213.png)

## Claw 类产品的新机遇

![](image_214.png)

![](image_215.png)

![](image_216.png)

## Q\&A

## 欢迎 Star & Contribute & 试用

### Github 仓库 https://github.com/netease-youdao/LobsterAI

### 有道龙虾官网 https://lobsterai.youdao.com

![](image_217.png)

![](image_218.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)
