<!-- Auto-extracted by KBase Mind from: 晁岳攀 (鸟窝)-智能体架构的降龙十八掌：从原型到工程落地的&ldquo;生死取舍&rdquo;.pdf | 8989 chars -->

## 智能体架构的降龙十八掌

### 晁岳攀

百度资深工程师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

目录

01 02 03 Agent 模式速览

OpenClaw 分析

Hermes Agent 分析

## 04 AutoResearch 实战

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

## 模式介绍 Agent 模式速览

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

### 明星产品Agent的实现有啥套路？

Agent Loop 不就是下面的代码吗？ 为啥我们做出的智能体远达不及明星产品(CC、OpenClaw等)？

![](image_23.png)

![](image_24.png)

![](image_25.png)

### 建造明星产品的基础

## 01

根据场景选择最合适的 LLM LLMs

上下文(内存)管理

Memory 用最有效的资料生成最精确的、 最全面的结果 RAG 选择合适的架构模式，在 Agent Loop

上层层构建

架构模式

在最简单的Agent Loop上(发动机)

堆砌复杂的产品（豪华跑车） Tools 02 04 03

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

### RAG 模式

RAG（检索增强生成）通过从外部数据源获取数据来增强 LLM 的输出

朴素 RAG

基本方法包括文档分块、索引、基于语义相似性的检索和生成。 高级 RAG 通过检索前技术（查询重写、分解）和检索后步骤（重新排序、摘

要）提高检索精度。 模块化 RAG

一种灵活的、专门化的架构，它将流程分解为功能组件（搜索、检 索、生成），这些组件可以进行定制和重新排列，例如在专门的引 擎中。 混合 RAG

结合密集检索（向量搜索）和稀疏检索（关键词搜索），以确保语

义理解和精确的关键词匹配。

纠正性 RAG （CRAG） 集成自我验证机制，对检索到的文档进行批判，如果信息不可靠，

则触发重新评估或替代搜索。 Agentic RAG 使用自主代理进行规划、选择工具、迭代推理和解决复杂的多跳查询。 上下文 RAG 利用聊天历史和对话状态来改进检索，解决对话式 AI 中的"上下文盲点"

问题。 HyDE（假设文档嵌入） LLM 生成查询的合成假设答案，然后将其用于语义搜索以查找真实的相似 文档。 图 RAG 利用知识图谱结构化实体关系，支持多跳推理和全局信息聚合。

![](image_33.png)

![](image_34.png)

### Agent 架构模式

![](image_35.png)

![](image_36.png)

![](image_37.png)

### Agent 架构模式

![](image_38.png)

![](image_39.png)

![](image_40.png)

### Agent 架构模式

![](image_41.png)

![](image_42.png)

![](image_43.png)

### Memory 管理模式

![](image_44.png)

![](image_45.png)

![](image_46.png)

## OpenClaw 分析

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

### Tool Use 模式

模式概念

Tool Use（工具调用）是 Agent Loop 中模型与外部世界交互的核心机制。当模型判断需要执行操作（读写文件、 运行命令、搜索网页等）时，生成结构化的 tool_call 请求，由运行时调度执行并将结果注入对话上下文，形成 调 用 → 执行 → 观测 的闭环。

![](image_52.png)

![](image_53.png)

![](image_54.png)

### ReAct 模式

模式概念

ReAct（Reasoning + Acting）是一种将 推理 与 行动 交织的 Agent 执行范式，由 Yao et al. (2023) 提 出。OpenClaw 在其嵌入式 Agent 运行时中实现了完整的 ReAct 循环，核心特征是：

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

### 多智能体 模式

核心概念

OpenClaw 采用多智能体 + 层级式多 智能体架构：

- 多智能体：并列的顶级智能体
- 层级式: 主 Agent 按需生成专用子 智能体，子智能体可继续嵌套生成， 形成有深度的智能体树。

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

### 双循环架构模式

核心思想

将 Agent 运行时拆分为外层循环（错误恢复）和内层循 环（推理执行），实现关注点分离：

- 内层专注对话流程
- 外层专注系统韧性。 设计优势

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

### Memory 管理模式 - 内置

![](image_70.png)

![](image_71.png)

![](image_72.png)

## Hermes 模式

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

### Tool Use 模式

Hermes 围绕ffi让 Agent 自己更强大ffi——能学、能问、能搜、能委派； OpenClaw 围绕ffi让平台更健壮ffi——多平台安全、类型严格、开发者友好。

【工具系统】Agent 的手

- 自注册机制：每个 .py 文件调用 registry.register()，

启动时 importlib 自动发现

- 工具集粒度控制： enabled_toolsets / disabled_toolsets 按任务场景组 装工具包
- 运行时自适应：check_fn() 动态检查可用性，

coerce_tool_args() 自动修复 LLM 参数类型

- 澄清工具：clarify() — Agent 主动向用户提问，结构 化多选交互 【技能系统】Agent 的程序性记忆
- 运行时动态创建技能：Agent 完成复杂任务后，主动将成功经验沉淀为可复 用技能
- skill_manage(create) — 创建新技能，写入 SKILL.md + 子目录
- skill_manage(edit/patch) — 编辑、修补已有技能内容
- skill_manage(write_file/remove_file) — 添加或删除引用文件 （references/templates/scripts）
- skill_manage(delete) — 删除不再需要的技能
- 后续遇到同类任务 → skill_view() 加载完整步骤，直接复用
- 渐进式披露：4 层 token 节约
- skills_categories() → 几十个 token
- skills_list() → 几百个 token
- skill_view() → 几千个 token
- skill_view(file_path) → 按需加载子文件
- 安全扫描：skills_guard 检测 prompt 注入模式

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

### Agent Loop 模式

两者都有完整的容错能力（认证轮转、模型回退、上下文压缩）

- Hermes 把容错内嵌在单循环中用 continue 无缝恢复: Hermes 额外多了 per-turn 主模型恢复和 LLM 参数自动修复
- OpenClaw 把容错抽到外层循环重新调用内层: OpenClaw 额外多了循环检测器和 thinking 降级。

【核心差异】

![](image_82.png)

![](image_83.png)

![](image_84.png)

### ReAct 模式

- Hermes 对所有 provider 统一保留推理内容用于上下文回放，Hermes 的 Agent 在后续 turn 中能看到之前的推理过程。
- OpenClaw 只对 Anthropic 保留推理，其他 provider的推理在会话历史中被丢弃， OpenClaw 的 Agent（非Anthropic）会丢失这部分上下文。

【核心差异】

![](image_85.png)

![](image_86.png)

![](image_87.png)

### LLM Wiki

【核心差异】

![](image_88.png)

![](image_89.png)

![](image_90.png)

## AutoResearch 模式

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

### AutoResearch 是什么？

自主完成「提假设 → 改代码 → 训练 → 评估 → 决策」的完整研究循环

设计哲学

- � 单文件约束 — Agent 只改 train.py，diff 可审查，爆炸半径可控
- ⏱ 固定 5 分钟 — 每轮实验等时，公平比较，杜绝ffi跑得久 = 跑得好"
- � 单一指标 — val_bpb（越低越好），没有多目标博弈
- � Git 即实验记录 — 好的 commit，差的 reset，git log = 完整研究轨迹

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

### AutoResearch 如何自主运行？

研究循环 — 无限迭代，优胜劣汰，约束

为什么值得关注

- 最小可行 Agent 系统 — 3 个文件、1 个 GPU、1 个指标，即可运转
- 人机分工清晰 — 人定方向（program.md），机器执行试错（train.py）
- 可复现可审计 — 每一步实验都有 git commit，results.tsv 全记录
- 范式启发 — 证明了「AI 做实验」不是未来，是现在

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

### AutoResearch for development 架构

![](image_104.png)

![](image_105.png)

![](image_106.png)

### AutoResearch for development 架构

![](image_107.png)

![](image_108.png)

![](image_109.png)

### AutoResearch 思想实践

回放：https://asciinema.org/a/896260

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)
