<!-- Auto-extracted by KBase Mind from: 黄东旭-The Age of Autonomous Systems 自主系统的时代.pdf | 8053 chars -->

## The Age of Autonomous Systems 自主系统的时代

黄东旭

PingCAP TiDB 联合创始人兼 CTO

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 关于我

黄东旭

- TiDB 联合创始人 CTO，软件工程师 / 创业者
- Agentic Engineering 推动者和实践者
- Token 日消耗量 \> 100M， 峰值 \> 1B
- 分布式数据库 TiDB，及其云服务 TiDB Cloud
- 新一代 Agent Native Infra 产品线：db9.ai / mem9.ai / drive9.ai

![](image_5.png)

![](image_6.png)

![](image_7.png)

### 今天聊点啥？

## Coding is (almost) solved Software is not

![](image_8.png)

![](image_9.png)

## 软件的构建 软件的形态 软件的未来

![](image_10.png)

![](image_11.png)

## 软件的构建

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

![](image_22.png)

### 执行载体 思考载体

## 计算机发展史：关于抽象的历史

![](image_23.png)

![](image_24.png)

### 计算机诞生之初：

硬件即是执行载体也是思考载体 编程语言诞生后： 硬件：执行载体

代码：表达意图的媒介（工具），思考载体 计算机发展史：关于抽象的历史

![](image_25.png)

![](image_26.png)

### 这次是载体级别的变革。

## 为什么这次不一样？

![](image_27.png)

![](image_28.png)

### 代码第一次

## 从思考载体变成了执行载体 为什么这次不一样？

![](image_29.png)

![](image_30.png)

### 那个我们所围绕的、作为核心思考载体的"代码时代" 已经结束了。 软件的生产实现民主化。 为什么这次不一样？

![](image_31.png)

![](image_32.png)

### 上一次类似转变对社会产生的产生的影响： 诞生了整个软件行业 这次呢？ 为什么这次不一样？

![](image_33.png)

![](image_34.png)

### 从一个新闻说起

![](image_35.png)

![](image_36.png)

![](image_37.png)

### 大概从去年 11 月份开始: - GPT 5.2 / Opus 4.5 - Codex / Claude Code Agent 已经能够独立完成长程复杂软件任务

### 仔细想想， 复杂的软件永远可以通过拆解模块以降低局部的复杂 性，所以这意味着什么？

![](image_38.png)

![](image_39.png)

### 纯黑盒开发变成可能，我的实践是：已经是现实

### 3 个月 / 100 万行代码 / 基础软件项目 / 已经上线 / 100% 无人工

![](image_40.png)

![](image_41.png)

### ？ 今天的思考媒介是什么？

![](image_42.png)

![](image_43.png)

## Goal + Context + Constraints

## 今天的思考媒介是什么？

（目标工程） （上下文工程） （环境管理）

![](image_44.png)

![](image_45.png)

### Goal: Skills (Superpower, Gstack …) / … Context: Harness Engineering / Ralph Loop / RAG / Memory

### / … Constraints: Sandboxes / Environment Engineering / 自动化测

### 试 / CICD / Lint … 今天的思考媒介是什么？

![](image_46.png)

![](image_47.png)

### 人与 Agent 的协同模型

Human（高 entropy / 低频决策）

- 定义目标（what & why）
- 约束系统（constraints / invariants）
- 做最终决策（approval / tradeoff）
- 设计架构（system boundary）
- PRD / Spec / success criteria
- 环境工程 Agent（低 entropy / 高频执行）
- 实现代码（implementation）
- 生成测试（tests）
- 运行实验（exploration）
- 做局部优化（local optimization）
- 需要设计成持续运行系统

Agent （低 entropy / 高频执行） Agent （低 entropy / 高频执行）

Agent 之间需要交流，任何工作都需要多 Agent 的多轮次迭代 Agent 之间不能共享各自 Context，但是需要共享项目上下文

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

### 从旧时代的废墟中，有哪些会留下？

![](image_53.png)

![](image_54.png)

### 朴素的软件工程 复杂性管理 需求分析 项目管理 Harness Engineering is still good engineering

![](image_55.png)

![](image_56.png)

## 软件的形态

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

### 软件使用逻辑变了

过去： 软件的形态是静态的。 程序员设计成什么样，用户就只能 用什么样。

·UI 是固定的

·功能是固定的

·用户路径是设计好的 这意味着什么？

![](image_62.png)

![](image_63.png)

![](image_64.png)

### 软件使用逻辑变了

### 现在： 软件开始没有固定形态了。 UI / 交互不再是核心接口

### "意图"才是接口

![](image_65.png)

![](image_66.png)

![](image_67.png)

### 一个思考题

### 为什么古老的 UNIX 哲学（CLI） 在当下 Agent 时代又开始复兴？

![](image_68.png)

![](image_69.png)

### 一个思考题

### UNIX 从来并不是一个静态的操作系统 而是一套通过组合动态生成软件的体系

cat log | grep 'error' | wc -l VS

![](image_70.png)

![](image_71.png)

![](image_72.png)

### 两个软件的主战场

机器（数据库/操作系统/云/编译器/…）: 效率驱动

### 人类 （GUI/行业需求/娱乐/…）：价值驱动

你的行业/工作在这根轴的哪个位置？

![](image_73.png)

![](image_74.png)

### 软件市场从纺锤形向两极聚集，中间的软件市场被挤压

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

### 靠近人的一端，正在发生的变革

从 Claude Code 到 OpenClaw 到 Slock

过程舒适（给人的情绪价值）+ 结果扎实 （传播） （留存）

下一次革命是人类交互体验的革命：键盘 -\> 鼠标 -\> 触控平板 -\> ？

交互改进的核心：人类的输入 (交互) 是否能让 Agent 交付更好的结果？

![](image_79.png)

![](image_80.png)

### 靠近机器的一端，正在发生的变革

基础软件的逻辑： 从给人用 -\> 给 Agent 用

例子： 从 TiDB Cloud 到 TiDB Cloud Zero

问题： 为 Agent 设计的云服务会是什么样？

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

![](image_87.png)

### 以 Agent 为中心的软件体验设计

Agent Experience：

- 最小化 Tool Use 摩擦
- 最大化信息密度
- 相信模型能力，减少人为设计

例子： Agent Onboarding

![](image_88.png)

![](image_89.png)

## 软件的未来

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

### 上一次类似转变对社会产生的产生的影响： 诞生了整个软件行业 这次呢？ 为什么这次不一样？

![](image_95.png)

![](image_96.png)

### 以 Gstack 为例子，谈谈未来的软件形态

Claude Code

GStack

第一个受到广泛关注的 Agent-Native '软件'

Gstack 在把 Claude Code 作为操 作系统使用

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

### Skill 的未来

Skill 的问题：

- 结构化程度不足（无法开发复杂 Skill）
- 缺乏可观测/调试性

也许会出现更好的抽象，但是满足以下条件：

- 更复杂更完整
- 自然语言描述，人和机器协同生成
- 有一定的结构化，可以 Debug
- 会伴随着环境分发和运行
- 蒸馏人类专家知识

![](image_101.png)

![](image_102.png)

### 软件的"寒武纪大爆发"

软件的开发门槛变低 / 灵活性提升 大量长尾需求可以被满足

![](image_103.png)

![](image_104.png)

![](image_105.png)

### 为什么我们还在讨论编程？

### 今天以编程作为的核心能 力的 Agent 形态是被设 计出来的

### A 社的战略方向： 编程是表达世界和影响世界 的最通用手段，也是通往 AGI 的道路

![](image_106.png)

![](image_107.png)

![](image_108.png)

# THANKS

大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)
