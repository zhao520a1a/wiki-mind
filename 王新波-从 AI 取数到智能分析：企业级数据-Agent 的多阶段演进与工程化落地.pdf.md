<!-- Auto-extracted by KBase Mind from: 王新波-从 AI 取数到智能分析：企业级数据-Agent 的多阶段演进与工程化落地.pdf | 12612 chars -->

## 从AI取数到智能分析

## 企业级数据Agent的多阶段演进与工程化落地

### 王新波

### Shopee · Data Infra

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03

04

05 背景与挑战 Text2SQL 技术演进之路

Data Agent 工程体系

基于 Skill 的场景化分析支持

总结与展望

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

### 从 BI 演进到 AI 原生数据消费 背景与挑战

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

### BI 演进的四个阶段

### 1.0 传统 BI 静态报表 依赖数据团队编写 SQL

2.0 自助式 BI 平台化拖拽式配置 但仅 8% 用户是编辑者 3.0 增强分析 ML 辅助数据准备与推荐 分析仍由人驱动

数据消费门槛逐步降低，但分析仍由人驱动 ——————▸ AI 原生时代：从取数到智能分析

### 4.0 AI 原生 Agent

自然语言交互 · 个性化学习 · 主动提供见解

第二章 Text2SQL 技术演进

### Multi-Agent · 个性化 · 语义建模 突破取数门槛，让 AI 理解问题

第三章 Data Agent 工程体系 元数据治理 · 评测 · 运营闭环 让 Agent 在生产环境可靠运行 第四章 Skill 场景化分析 将专家经验沉淀为标准化流程 AI 不只取数，还主动分析

![](image_25.png)

![](image_26.png)

### 用户提问 → Embedding

向量检索 → 基于召回表元数据 构建Prompt → LLM 生成 SQL → SQL 结果 学术 Benchmark

### Spider SOTA 准确率 85-91%

Spider 2.0 (真实企业数据) GPT-4o

## ~10% Diana 第一版效果

找表 MRR@10 56% Text2SQL 执行准确率 39% 近 30 天有访问的表有近百万张 · LLM: GPT-4o-mini

基于 RAG 的Workflow 在企业级OLAP场景下效果不佳

第一版架构及存在的问题

![](image_27.png)

![](image_28.png)

# 三次跃迁：Multi-Agent · 个性化 · 语义

### 建模 Text2SQL 技术演进之路

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

### 用户的负反馈暴露了五大核心问题： 1 找表不准

只用 Hive 元数据，缺 少业务规则和数据口

径、计算逻辑错误

无法理解数仓模型层 级，MRR低 2 SQL 语义错误

3 混用多种 SQL 方言， 准确率仅 60%左右 SQL 语法错误 4 各 Agent 入口隔离，体 验割裂，等待时间长 交互体验差 5 评估集脱离实际生产环 境，不敢直接交给业务 用 评测缺失 基于 LLM 的 Text2SQL：理想 vs 现实

![](image_34.png)

![](image_35.png)

### 每次跃迁都由真实生产痛点驱动 跃迁1

### RAG Workflow → Multi-Agent

\+ 元数据渐进式披露 -- 解决找数

及体验割裂问题 Multi-Agent 跃迁2 用户画像 + 记忆，从千人一面到 个性化及跨Session记忆 个性化 跃迁3

### 语义模型 + 辅助建模 Agent，

### 突破准确性天花板

### 语义建模 跃迁4

FileSystem-as-Context + Sandbox，为复杂 Agent 提供底 座 工程底座 跃迁5 从取数走向场景化分析 Skill 机制 Shopee Data Agent 的五次关键跃迁

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

### Multi-Agent 架构

Supervisor + 专业子Agent + Human-in-the-Loop

Supervisor Layer 专业 Agent Layer

### Supervisor Agent 背景知识加载

意图识别 任务编排与调度

Data Scope Clarity Agent

### 业务域定位 百万表 → 域内数百表 Data Discovery Agent

### 域内表发现 数百表 → 候选表

Generate SQL Agent

SQL 生成

候选表 → 最终 SQL Human-in-the-Loop

确认业务域 Human-in-the-Loop

### 确认候选表 执行 SQL

润色 · 可视化 用户问题输入

![](image_43.png)

![](image_44.png)

### L3 L2 L1 百万级表 → 域内数百张，基于意图识别 + 用户背景

### L1 业务域定位

数百表 → 数张候选，语义检索 + 热度排序 L2 域内表发现

### 候选表 → 完整字段 + 业务规则

L3 深度知识展开 层间确认节点，让用户纠偏

Human-in-the-Loop

### 元数据渐进式披露（Progressive Disclosure）

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

### L1 表名、字段、描述 — 基础层

### Hive 表元数据 语义压缩 + 结构化提取 — 文档层 L2

Mart 知识文档 L3 业务规则、术语映射 — 业务层Topic 运营知识

### L4 高质量 SQL 样例 — 样例层

Sample SQL & Data SQL 生成策略与四层知识体系

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

### 用户画像 (静态) 高效

组织架构、角色、Region、数据权限，让 Agent 在对

话前就ffi认识ffi用户 用户记忆 (动态) 准确 跨会话偏好——常用表、口径确认、术语映射，让

Agent 越用越懂用户 用户画像 + 用户记忆 双层个性化体系

![](image_57.png)

![](image_58.png)

### 语义模型——突破 Text2SQL 准确率天花板

### 纯 Text2SQL 的三重挑战 1 业务语义理解

GMV 用哪个口径？活跃用户怎么定义？

缺少业务规则，语义错误频发 2 表关联推理 几十张表之间怎么 Join？ 数仓层级复杂，关联路径难以推理 3 SQL 物理实现

分区怎么选？函数语法是否正确？

多方言混杂，语法错误率高 三层复杂度叠加 → 准确率很难提升 语义模型：数据抽象层 1 业务语义映射 将业务术语（GMV、活跃用户）映射到

物理表字段和计算逻辑

2 指标与维度定义 预定义标准指标、维度、过滤条件 LLM 不再从零推理业务逻辑 3 屏蔽底层复杂度 LLM 面对的是业务概念，不是Raw 物理表——Join 路径、分区策略已封装

语义前置 → LLM 复杂度大幅降低，准确率突破天花板

![](image_59.png)

![](image_60.png)

### Text-to-DSL / Text-to-SQL 混合 Workflow

### 语义模型——突破 Text2SQL 准确率天花板

![](image_61.png)

![](image_62.png)

![](image_63.png)

### AI 生成草案 + 专家审核确认 = 人机协同建模

Table元数据 表结构 · 字段描述 · 数仓层

级 SQL 日志

查询模式 · 字段共现 · 聚合

### 方式 BI 报表元数据

看板定义 · 指标口径 · 维度

### 配置 →

→ → 语义建模 Agent

▸ 指标推荐 ▸ 维度识别

▸ 关联路径发现

▸ 术语映射补全

→

语义模型 草案 ↓

数据专家 审核-修改-确认 → 语义模型

上线

人机协同：AI 大幅降低建模成本，专家把关质量 → 更多业务域可以快速接入语义模型

语义模型——辅助语义建模 Agent

![](image_64.png)

![](image_65.png)

### 语义建模与循环优化

语义建模 正向循环

AI 辅助建模 语义驱动查询 反馈优化模型 专家审核确认 1 2

4 1 AI 辅助建模

基于元数据 + SQL 日志 + BI 报表自动推荐指标和维度定义

语义驱动查询

语义模型驱动 Text-to-DSL 查询，提升准确率

3 反馈优化模型 查询反馈回流优化语义模型，形成正向循环

4 专家审核确认 AI 生成草案，数据专家审核确认，人机协同

建模 → 查询 → 验证 → 优化

![](image_66.png)

![](image_67.png)

# 基础设施 · 元数据治理 · 评测 · 运

### 营闭环 Data Agent 工程体系

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

### 技术底座与质量保障全景

### Data Agent 工程体系概览

技 术 体 系 评 测 体 系 面向主题选表 基于执行的 准确性比较 运 营 体 系 主动反馈 知识管理 文件系统上下文 隔离环境 Agent工具箱 Agent Skills

知识管理 知识检索 文件操作工具

分布式文件系统 指令执行环境 Sandbox 沙箱 内置工具箱 MCP 注册 Skill Builder

Skill 管理 反馈管理 运营后台

行为挖掘

反馈Review 知识优化

线上采纳率 Online 测试

测评集 评估执行 结果评分

LLM生成问题 人工Review

任务管理 任务执行 结果收集 LLM Based 准确性比较 个性化 用户画像 Memory

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

### 元数据治理：AI 辅助治理流程

Table Group 分组 + AI 生成描述 + 业务方 Review + 血缘扩散

### 1

Table Group 分组

按业务域和数仓层级 对表进行分组 同一 Group 内的表

共享相似的业务语义 2 AI 批量生成描述 LLM 基于表名、字段名、 列类型等元信息 自动生成语义描述 每个 Group 批量处理 3 业务方 Review

业务方逐条审核 AI 生成的描述 采纳 / 修改 / 补充 确保描述准确 4 血缘扩散 已治理表的描述 通过血缘关系 自动扩散到下游表

痛点：大量 Hive 表没有描述 方案：AI + 人协同 + 血缘扩散

![](image_86.png)

![](image_87.png)

### 大量 Hive 表没有描述 → Text2SQL 的ffi致命伤

### " 642%

人工治理 2000+ 张 → 扩散治理 15w+ 张表

### 效率提升

AI 生成语义描述被业务方采纳的比例 70%

### AI 描述采纳率

### 67%

### 40 列表治理时间：30min → 10min

治理时间节省 +15pp Find Data 精确度最大提升 15 个百分点

### 找表精确度提升 元数据治理：AI Agent 效果的隐形天花板

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

### 运营闭环：线上效果 ≠ 线下评测效果

### 反馈采集 + 人工标注

### 平台收集分析显式反馈（点赞/点踩）+ 隐式反馈

（拷贝 SQL、执行等）行为； 数据同学标注 Agent 结果对错； 知识管理 & Topic 运营 业务方定制分析主题、补充各类型业务知识；AI + 人协同优化 效果验证 & 数据回流 Test Session 快速验证新知识/规则效果；效果看

板实时监控；标注数据 + 用户记忆回流辅助自研 模型训练 线上反馈驱动 · 持续优化闭环

![](image_92.png)

![](image_93.png)

# 将专家分析经验沉淀为标准化流程

### 基于 Skill 的场景化分析支持

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

### Skill：将专家分析经验沉淀为标准化流程

### 示例：归因分析 Skill

## S 1 指标下钻 拉取时间序列数据

### S 2 维度拆解 按国家/品类/渠道分解 S

3 变化因子定位 计算各维度贡献度 S 4 根因排序 按影响大小排序 S 5 结论输出 生成结构化分析报告

![](image_99.png)

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

### Skill：将专家分析经验沉淀为标准化流程

### 示例：Skill 执行流程

![](image_111.png)

![](image_112.png)

![](image_113.png)

### Agent 在 Sandbox 中逐步执行 Skill

### 可复用 一次定义，全员触发，沉淀组织级分析经验

可信赖 固定流程保证严谨性，中间过程可追溯

可扩展 业务方自主定义新 Skill，形成ffi分析即服务"

Skill 执行与三大核心价值

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

### Agent First架构 · AI 员工 总结与展望

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

### 一 从推理辅助到Agent操作系统 Agent Harness演进

### 从ffi为人查数据ffi到ffi为 Agent 消费数据" 二

Agent-First 基础设施 三 1.0 工具 → 2.0 助手 → 3.0 劳动力

- Agent基于Trigger的主动分析
- Agent 自主进化

### 从AI工具到AI员工

### 四 持续评估/可追溯/可控性

Agent 治理 Data Agent 能力全景与面向未来的关键判断

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

# THANKS

### 从AI取数到智能分析

### Diana · Shopee Data Agent

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)
