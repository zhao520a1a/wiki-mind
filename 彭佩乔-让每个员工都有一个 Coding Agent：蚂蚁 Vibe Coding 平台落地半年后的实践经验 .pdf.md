<!-- Auto-extracted by KBase Mind from: 彭佩乔-让每个员工都有一个 Coding Agent：蚂蚁 Vibe Coding 平台落地半年后的实践经验 .pdf | 14444 chars -->

## 让每个员工都有一个 Coding Agent

## 蚂蚁集团 Vibe Coding 平台落地半年后的实践经验

## 彭佩乔（乔杨）

### 技术专家 蚂蚁集团 - 支付宝 - 体验技术部

![](image_0.png)

![](image_1.png)

![](image_2.png)

### 目录

**01 02 03 04 06 05 我们做了一个什么样的平台 我们落地过程中遇到了什么样的挑战 我们选择的解决方案和实际效果 基于真实用户业务推动的架构升级 一些行业趋势与判断 经验与心得分享**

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

### 用户群体 用自然语

### 言对话，生成前后端

一体的网站，

## 面向集团内部员工，不需要任

## 何技术背景 一句话介绍

### 前端纯静态页面

快速搭建展示型网页，即刻预览 01

### 前端 + 自有接口

灵活接入已有后端，实现数据交互 02 前后端一体化

## 自动生成数据库与API，全栈闭环 03

### 智能体 AI 应用

结合 AI Agent，制作创新形态交互 04

![](image_20.png)

### 像聊天一样开发

自然语言对话，实时预览网站效果 所见即所得 可视化拖拽编辑交

### 分享协作

多人 Vibe 协同、实时分享预

### 2025.7 发布，上线半年，内部 MAU 过万，其中一半是非技术背景的用户，平均对话 12 轮可以发布一个网站

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## Q1 Tokens 消耗极快

重度用户一个月花了 ¥5000，成本压力巨大。 ENCOUNTERED ISSUE 一位 PMO 同事 Vibe 了一个专属 战役管理平台

纯自然语言对话了 2000+ 轮，烧了 6 亿 tokens，最终 vibe 出一个生产级的重磅平台。

![](image_25.png)

- —————
- —————

### —————— aaa

- —————
- —————
- —————
- —————
- ————— abb
- —————
- —————

Agent

- —————
- —————
- —————

aaa

- —————
- —————
- —————
- —————
- —————

abb

- —————
- —————

Before After

精准化 Search / Replace

～80% Tokens Off

System Prompt

Tools Schema

Repo Map

Open file

User Message 1k

### 2k 10k 5k 200

AI Coding 场景 Cache 命中率可以做到很高 200 / 18,200 ≈ 1% Stable

Stable Stable Stable Change

![](image_26.png)

## 一位 PMO 同事 Vibe 了一个专属 战役管理平台

纯自然语言对话了 2000+ 轮，烧了 6 亿 tokens，最终 vibe 出一个生产级的重磅平台。

## Q2

超长轮次变傻 百轮对话后，Agent 出现健忘和逻辑混乱。

ENCOUNTERED ISSUE

![](image_27.png)

…… ……

通用型压缩方案，意图保留不稳定 不一定适配垂类平台 …… …… ……

…… …… …… …… ……

Memory.md /compact

Memory Userttiessage

Index /tool_results/

./search.json

./data.json ./analyze.json ./… /skills/ ./supabase.md

./tailwind.md

./shadcn.md ./…

/code_indexing/ 最近用户消息 ./… + 意图 + 项目总结 + 索引

![](image_28.png)

## 一位 PMO 同事 Vibe 了一个专属 战役管理平台

纯自然语言对话了 2000+ 轮，烧了 6 亿 tokens，最终 vibe 出一个生产级的重磅平台。

## Q3

巨型项目卡顿 文件数量庞大，Agent 响应变慢还改的不准

ENCOUNTERED ISSUE

![](image_29.png)

……

……

……

Tool Call

… …… …… Tool A ??

Tool A

## Results

… …… …… /tool_results/ ./search.json

./data.json

./analyze.json

./…

Agent 可以从上下文中主动 加载 / 卸载 外部信息 卸载

index 索引

Tool_A_Result.json

Recall

加载

Tool / MCP 等体积较大的执行结果不再占用宝贵的上下文

import a;

import b;

- —————
- —————
- —————
- —————

a.ts

- —————
- —————
- —————
- ————— b.ts
- —————
- —————
- —————
- ————— 通过构建 file graph 提高 Agent 分析查找效率 在 简单易撞关键词 场景 ref 效率远高于 grep

![](image_30.png)

## 一位 PMO 同事 Vibe 了一个专属 战役管理平台

纯自然语言对话了 2000+ 轮，烧了 6 亿 tokens，最终 vibe 出一个生产级的重磅平台。

## Q4

数据库门槛高 业务人员无法用精确的技术语言描述表结构。

ENCOUNTERED ISSUE

![](image_31.png)

根据意图全自动完成 SQL / CRUD 设计，每个版本均有 快照可以回滚

确保用户的意图可以准确的变成对应的持久化设计 我要做个投票

// DDL.sql CREATE TABLE xxx

…… ALTER TABLE yyy

…… // service.ts

api.CRUD(); …… // view.tsx

…… 我要做个投票

需要数据持久化 数据库建表

User / Options / Votes

CRUD API

…… DataBase Snapshot V1

…… DataBase Snapshot V2

…… DataBase Snapshot V3 …… ……

DataBase Snapshot V..

…… // DDL.sql CREATE TABLE xxx

…… …… …… 需要数据持久化 ……

![](image_32.png)

| 来越多，我们也逐渐将服务这个场景的经验升级成了项 ——— 新架构上线阶段数据表现 | (12月 → 次年1月) 目 中新的 Agent 架构。 |  |  |
| --- | --- | --- | --- |
| +109% | +60% |  | -23% |
| 月活用户 | Tokens | 账单 | 人均消耗 |

![](image_33.png)

## 由真实用户大型项目推动的 底层技术升级

### Agent Agent 架构跃迁

去 workflow 自主决策 Skills 化

随着基模能力越来越强的一些经验：不用再 教 AI 做事，可以完全打破传统工作流模式。

赋予工具让其自主决策，极致释放模型灵活 性、自主性，真正才有 "智能" 的感觉。 Memory 文件即记忆 自动卸载 语义索引 记忆召回 让 AI 自行决策记忆的加载与卸载。消费后释 放以节省上下文，保留语义化索引，确保随 时可以精准唤起。 Context 超大工程管理 内置脚手架 最佳实践 工程索引 预置前端 AI 场景最佳实践。建立全局代码索 引让 AI 照着规范复用，确保超大规模的项目 代码依然可迭代。

![](image_34.png)

## 一群 HR 同事开始自助搭建 内部流程 & 管理平台

从一场面向 HR 的 AI 工具培训开始，Ta 们也开始陆陆续续成了 AI 加持下的 "超级个体"

Q1 AI 听不懂黑话

大量蚂蚁内部私有知识库和特定缩写，模型无法理解。

ENCOUNTERED ISSUE 自助将 知识 skills 化

![](image_35.png)

![](image_36.png)

![](image_37.png)

## 一群 HR 同事开始自助搭建 内部流程 & 管理平台

从一场面向 HR 的 AI 工具培训开始，Ta 们也开始陆陆续续成了 AI 加持下的 "超级个体"

Q2 员工信息不通

HR 系统需要频繁调取和验证员工组织架构数据。

### ENCOUNTERED ISSUE

预置 组件与技能、AI 可以自由发挥

![](image_38.png)

![](image_39.png)

![](image_40.png)

## 一群 HR 同事开始自助搭建 内部流程 & 管理平台

从一场面向 HR 的 AI 工具培训开始，Ta 们也开始陆陆续续成了 AI 加持下的 "超级个体"

Q3 敏感数据保障

HR 许多系统需要高敏感数据安全保障 ENCOUNTERED ISSUE

数据环境隔离、独立数据权限角色

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

## 一群 HR 同事开始自助搭建 内部流程 & 管理平台

从一场面向 HR 的 AI 工具培训开始，Ta 们也开始陆陆续续成了 AI 加持下的 "超级个体"

Q4 内部生态割裂 业务流程无法与日常办公协同软件打通。

ENCOUNTERED ISSUE

一站式 内部文档打通 / 钉钉打通 / 搜索 / …

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

## 靠对话 "说" 上线的 营销活动

没有研发资源的运营，抱着试试看的态度对接，最终全程 Vibe Coding 完成了 C 端活动。

Q1

高保真还原难 C端营销活动对视觉和动效还原度要求极高。

ENCOUNTERED ISSUE

设计稿.sketch 设计稿.png ……

中间产物 React

### D2C 多模态

…… Coding Agent 随着 多模态基模发展

设计稿.png 多模态 Coding Agent

React Before

After

已具备 Coding Agent 能力

![](image_51.png)

## 靠对话 "说" 上线的 营销活动

没有研发资源的运营，抱着试试看的态度对接，最终全程 Vibe Coding 完成了 C 端活动。

## Q2

客户端适配

移动端布局、客户端环境适配、移动网关与用户体系。

ENCOUNTERED ISSUE

预置 脚手架 自带移动端网关调用示例

示例自带注释 索引 到外部 LLMs.txt 文档库

![](image_52.png)

## 靠对话 "说" 上线的 营销活动

没有研发资源的运营，抱着试试看的态度对接，最终全程 Vibe Coding 完成了 C 端活动。

## Q3

大流量高并发

提供企业级的高性能基础设施，轻松抗住大流量并发。

ENCOUNTERED ISSUE 写的快

发的快 高性能

AI Coding 时代的 敏捷迭代

![](image_53.png)

## 靠对话 "说" 上线的 营销活动

没有研发资源的运营，抱着试试看的态度对接，最终全程 Vibe Coding 完成了 C 端活动。

写的快 发的快 高性能 AI Coding 时代的 敏捷迭代 挂的快 自动构建期测试、运行时异常监控、离线任务扫描、自动修复

但是，AI 永远替代不了真正的程序员

AI Coding 时代，高级程序员的价值只会更高

![](image_54.png)

## AI 产品，就是要让 AI 可以 更低门槛的 被更多人使用

用更普惠的方式，让非技术群体也可以获得 AI 平权，可以助力更多的工作岗位的同事成为超级个体

5000 创作者 600亿 tokens

### 最近 30 天企业内部，使用本产品数据

![](image_55.png)

## 从「垂类」走向 「全能」

用户永远不会跟着你的想法来使用产品，用户只在乎这个 AI 产品用的顺不顺手

文档、表格、PPT 类创作

通用型 Web 应用创作 海报、创意、营销类制作

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

## 从「垂类」走向 「全能」

用户永远不会跟着你的想法来使用产品，用户只在乎这个 AI 产品用的顺不顺手

文档 不同项目之间

如何跨场景、跨模态的信息互通？

### 图片 代码 知识 ……

Agent

1 2 如何多人实时协同？ Workspace

Session Session Session

### User A User B User C

### 2、一个通用型 Agent 直接操作所有内容

### 1、信息在 Agent 间传递

![](image_63.png)

## 从「垂类」走向 「全能」

用户永远不会跟着你的想法来使用产品，用户只在乎这个 AI 产品用的顺不顺手

### 1 一切内容都是文件

2 一切文件都用 Git 管理

3 一切会话都在 WorkTree 中发生

**AI 时代的软件设计哲学：**

"一切流程都围绕 AI 友好来设计"

AI 原生掌握的技能，才是未来的一等公民 利用成熟的软件体系，快速、简单、健壮 的解决了刚刚的 2 个问题

![](image_64.png)

## 未来的基建必须 天生 AI 友好

基础设施的受众正在发生根本性转移：从面向 Developer 转向面向 Agent。

## Interface 保障 AI 会写

AI 没学过的语法，未来推广将寸步难行。编程界面和知识库必

### 须对齐业界流行方案，降低 AI 的学习与生成门槛。

ENCOUNTERED ISSUE Docs 保障 AI 会用 文档的第一读者从人类变成了机器。基础能力必须 IaC 化， 提供结构化的 API 和机器可读的接入指南。

ENCOUNTERED ISSUE

## llms.txt

ENCOUNTERED ISSUE

流量入口 Token 化

### 未来平台的关键不再是 GUI，GUI 甚至可以腐化，但 llms.txt

或 readme_for_agents.md 将成为最核心维护的资产。 CLI ENCOUNTERED ISSUE 不可被 AI 驱动 = 淘汰 未来不支持 CLI、无法被 Agent 调用的软件可能天生就低人一 等，不能融入 AI 自动化工作流的产品将加速被淘汰。

![](image_65.png)

## AI 时代的用户，不在意过程 只在意结果

从拿 AI 当工具，到拿 AI 当队友，AI Native 时代 = 信任 AI，放手让它干

## Product 交付才是核心

Coding 过程越来越不重要。能让用户舒服地用起来，能真正

### 拿来落地业务需求，产品才算有价值。平台的核心壁垒将从

"如何将需求变成代码" 转移到 "如何保障用户需求交付"。 ENCOUNTERED ISSUE Infra ENCOUNTERED ISSUE Token 就是 未来的电 没人在意程序底层是 Code 执行还是 LLM 执行，智能化和

"懒人化"是不可逆的趋势。

"用 Claude Code 的程序员，现在连 git push 都懒得自己敲了。"

![](image_66.png)

## 一些额外的 经验与思考 分享

关于 Agent 工程的发展，关于让 AI 执行确定下任务的约束方法论

### AI 时代的架构师，第一设计优先级是：面向变化

### "任何事情都有可能在 3 个月之后发生巨大的变化"

![](image_67.png)

## 一些额外的 经验与思考 分享

关于 Agent 工程的发展，关于让 AI 执行确定下任务的约束方法论

### Spec Driven ? 约束 Test Driven ? 可执行约束

Harness Driven ? 解放范式 从 Agentic 开始 释放 LLM 的潜力

Vibe Coding 让 Agent 在 真实环境 中长时间运行，

利用 验证 - 反馈 - 修复 闭环， 持续达成 用户预期的目标交付，

才是工程的最终追求。 LLM 永远倾向尽快结束对话 Model + Harness = Agent

![](image_68.png)

## 一些额外的 近期 AI 圈技术热点 的想法

关于知识管理、关于自进化的 Agent 体系

HermesAgent

### HermesAgent VS OpenClaw AutoResearch Train -\> Keep / Revert 自学习、自进化 LLM Wiki

## Karpathy-Inspired

Claude Code Guidelines Karpathy Karpathy 泛知识管理 PlainText + Bash Wiki 式哲学 Coding Agent 行为优化 释放原生 AI 潜力 + 驾驭 AI 行为，永恒的双轨话题

### 91k 73k 46k

![](image_69.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)
