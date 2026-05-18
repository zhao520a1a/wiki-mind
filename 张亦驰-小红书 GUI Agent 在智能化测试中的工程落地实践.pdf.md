<!-- Auto-extracted by KBase Mind from: 张亦驰-小红书 GUI Agent 在智能化测试中的工程落地实践.pdf | 15436 chars -->

## 大家多年打磨的 UI 自动化是否真实提效了？

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

![](image_5.png)

![](image_6.png)

![](image_7.png)

## 小红书 GUI Agent 在智能 化测试中的工程落地实践

像做 AI Coding一样做自动化测试

### 冬司（张亦驰）

小红书 · GUI Agent 方向负责人

![](image_8.png)

![](image_9.png)

### 目录

01 02 03 04

05

业务背景与痛点

整体方案设计 执行引擎 Code as Action

知识库与主动学习

总结与展望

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

![](image_22.png)

![](image_23.png)

![](image_24.png)

## 业务背景与痛点

Why We Started — The Pain of Traditional Test Automation

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

## 传统 UI 自动化的结构性困境

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## 先定位元素 → 再写代码 →

再调试。一个点击操作背后 是抓坐标、写 XPath、调试 三步，半小时起步 时间成本高 跨端成本 ×3 iOS / Android / 鸿蒙控件 和坐标完全不一致，同一功 能三端三套脚本，维护量 ×3

### 维护成本失控

XPath 是静态的但版本一直

在变，小红书每周一版—— 结构性矛盾 断言能力弱 困境一：自动化脚本维护难 传统断言只能做简单的元素 存在性判断，无法理解语义

### 和视觉内容

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

## 困境二：用例执行只占一部分

### 测试方案与环境,

15%

撰写测试用例, 20% 执行测试用例,

### 50% 横向沟通, 15%

- 执行用例占一大半，但也只有 50%

### · 测试方案和用例生成加起来占了 35%

测试投入时间分布：

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

## 自然语言表达力的优势

### 自动化Python代码 自然语言用例

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

## 自动化测试的演进的三个阶段

Stage 1 \<2024-02 传统自动化 解决稳定用例固化回放 的成本 → Stage 2 2025-06

### AI 增强与提效

通过提升脚本泛化能力

降低用例撰写、维护成 本 视觉模型足够强 → Stage 3 2025-10 自主执行 Agent 自主探索 + 自我 学习 自主创建用例并执行，

### 无需人工参与 GPT 5.4 Opus4.6

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## 阶段一：Maestro

### · 重点在录制生成

### · 纯工程脚本

### · 维护&更新困难

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

## 阶段二：Midscene.js

### · 解决了原子动作泛化

### · 解耦掉具体的环境与设备

### · 用例生成和维护依然需要大量人工参与

![](image_59.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

## 阶段三 探索与泛化 —— 探索与局部落地

### 提测文档 PRD 设计稿

### Agent 自主探索 + 自我学习，根据需求与代码变更创建与构造测试用例

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

## 实战验证 — 春节大促全量落地

26年春节大促期间，GUI Agent 在全业务线中实现规模化落地

自动化执行

## 75%

自动化率 106 × 428

## 设备种类 × 场景组合

68% 兼容性 Bug 自动召回率 12.3w+

### 累计自动化执行用例/次

### AI 用例生成

92% 用例采纳率 66% 需求覆盖率 63%

### 用例渗透率 核心场景固化

600+ S0 核心 Case 常态化运行 人工平替

### 版本回归测试

### 零人工

DSL 免发版项目测试

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

## 方案整体设计

Architecture Overview

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

![](image_83.png)

## 可自动化用例分布

70- 8可0自动%化 功能回归、流程验证、多机型兼容性检查、接口联动验 证、DSL 验证

## 15- 可2辅0助自%动化

偶现问题、复杂业务逻辑组合 bug、多端联动场景

### （App下单→后台发货→查看物流）

5-10% 短期无法自动化

### 极端用户路径、暴力回归、物理设备特殊状态（弱网、 低电量）、视觉审美判断

策略：达到 80% 的普通测试水准，而不是如何取代最顶尖的测试专家

### 依赖个人品味、大量业务经验、洞察力

的疑难缺陷目前来看大模型很难发现

### 虽然这些非常规用例占所有"用例数"的

### 极少数，但是这些非常规缺陷占 bug 数的大多数 容易被模型解决

![](image_84.png)

![](image_85.png)

![](image_86.png)

![](image_87.png)

## 关键问题与解法对应

### 1 执行过程泛化 → Code-as-Action + 自然语言 SDK

2 模型执行成本高 → 脚本固化 · 零 Token 回归

3 灵活性 vs 确定性 → 三层架构分离关注点，确定性前置

4 需求理解困难，窗口大小有限

→ 分层知识库 · 按需检索

5 经验性测试，暴力边界用例 → 自我学习 · 知识沉淀

6 模型迷失/跑偏 → 路径引导 · 操作图谱

脚本执行：成本、泛化 上下文管理：需求理解、去幻觉

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

## 三层架构设计

### 业务意图层

人类编写 · 版本控制 结构化自然语言描述测试意图，人类唯一需要深度参与的部

### 分 可执行代码层

LLM 生成 · CI 回归

确定性测试代码日常 CI 回归，"零" Token 成本 Agent 探索层

### LLM 实时执行 · 按需触发

Agent 与 App 实时交互探索，用于初始生成和自修复诊断

### ，生成详细测试计划、测试用例

要求确定性 \> 95% 只允许局部纠偏 要求不修改用例意图的基础

上探索，只允许泛化用例

### 前置 review，意图确认前置

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

## 小红书 GUI Robot 技术架构

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

## 执行引擎

智能规划与生成

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

## 执行引擎-三个关键问题

1 执行过程泛化

### → Code-as-Action + 自然语言 SDK

2 模型执行成本高 → 脚本固化 · 分离视觉执行器

3 灵活性 vs 确定性

### → 三层架构分离关注点，确定性前置

环境错误/执行错误/用例错误/歧义/模型出错

### 视觉模型和 opus 太贵

意外的弹窗要不要自己关，算不算 bug？

### 设计稿和 PRD 冲突，怎么算对？

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

## 执行引擎-整体架构

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

## 执行引擎-视觉识别 skill

### 元素定位

语义理解 + DOM 结构 + 视觉识别三层定位方案，

抹平端差异 返回：

调用：

## 统一驱动

### 统一操作 API 封装三端（Android/iOS/鸿蒙） Driver 差异

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

![](image_120.png)

## 执行引擎-视觉断言 skill

### 结果断言

### 多模态理解页面截图 → 语义断言 → 输出断言结

### 论 + 置信度 返回： 调用：

## 指令预处理

### 动态识别弹窗和业务分支，根据执行结果实时更新指 令序列；

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

### 执行引擎-终端控制 skill 终端控制 环境准备 最简单又最难的坑

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

### 执行引擎-自然语言控制能力演示

### "启动小红书 APP，搜索香辣鸡 腿的美食攻略，找 到点赞数超过1万 的笔记，点赞井评 论""真好吃！

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

### 执行引擎-纯视觉模型能力的限制

### 断言失败 case： 页面内容为竹子

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

### 执行引擎-当前视觉模型的局限 1. 业务不理解 2. 精度与智能程度不够 3. 受到预训练数据的影响 计划生成

![](image_143.png)

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

## 计划生成-代码 vs ToolCall

### Code-as-Action vs ToolCall 核心对比

### 对比维度 ToolCall Code-as-Action 结论

可固化性 每次都要调 LLM 无法沉淀为资产 验证通过 → 固化为代码 CI 零 Token 回归 Code 胜出

调试能力 黑盒调用

只能看日志排查 生成标准代码 IDE 单步调试 + Review Code 胜出

表达力 受限于预定义工具集 无法组合复杂逻辑 代码表达无上限 支持自定义断言 Code 胜出

执行成本 每次回归都消耗 Token 每做一个行为就是一次模型请求 固化后零 Token 执行 一次能生成 N 个行为动作，可编程 Code 胜出

遵循性 训练到模型内 依赖模型的 coding 能力 ToolCall 胜出

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

### 计划生成-执行流程

![](image_153.png)

![](image_154.png)

![](image_155.png)

![](image_156.png)

![](image_157.png)

## 固化后脚本示意

### 用例执行完成之后，自动根据 探索过程生成完整的用例执行 脚本。

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

## 计划生成-用例 Case

![](image_163.png)

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

## 知识库与主动学习

Knowledge Management & Memory System

![](image_168.png)

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

## 知识库面临的挑战

### 模型钻进死胡同 -\> 路径引导 纯自己探索，不能理解业务，容易跑偏绕

远再回来 信息分散 -\> 一个大仓 分散在仓库 md、内部文档平台、用例平 台、QA 私人知识库

### 难以沉淀为资产 -\> 自动沉淀 维护知识库成本太高，很多时候不维护只

是因为维护太贵 内容过载-\> 主动清理 记忆太少重复踩坑，太多产生幻觉

![](image_173.png)

![](image_174.png)

![](image_175.png)

![](image_176.png)

## 知识库-分级上下文

### 跨项目

跨需求

单需求

碎片记忆

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

## 知识库 – 目录分层标准

L0 摘要层 快速索引，帮助 Agent 判断是否需要深入查 看

200 行上限 · 自动淘汰过期内容

L1 概览层 功能模块概览，提供导航方向

2000 行上限，提供本目录下的层级结构，作为路由

L2 详情层 完整的测试知识与经验记录

按需逐层检索 · 置信度阈值过滤

### 所有上下文都在仓库内，跟代码在一起 — 像 AI Coding 一样管理测试知识

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

## 知识库 - 路径引导

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

## 路径引导 – 图谱生成

![](image_197.png)

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

### 页面节点概要 · 触发路线 · deeplink · 布局结构 · 核心动线

![](image_203.png)

![](image_204.png)

![](image_205.png)

![](image_206.png)

![](image_207.png)

## 路径引导流程

![](image_208.png)

![](image_209.png)

![](image_210.png)

![](image_211.png)

![](image_212.png)

## 路径引导思路

### 字段 含义 怎么用

recalledPaths 图谱中已有的精确路径 优先使用，每个 node 有截图和操作

suggestedPaths 图谱没有、AI 推导的路径 次选，步骤加 ⚠ 待验证

missingKnowledge 图谱空白项 在用例里标注，反馈给图谱维护同学

**confidence.overall 整体置信度 0-100 \< 60 要人工 review**

## 存量召回：100% 增量召回：75% 高置信度占比：90%

![](image_213.png)

![](image_214.png)

![](image_215.png)

![](image_216.png)

![](image_217.png)

## 总结与展望

Knowledge Management & Memory System

![](image_218.png)

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

## 关键成果

· 对于新需求，增量节点的推导，用例覆盖 75%

· 存量需求路径覆盖 95%

· 用例执行稳定性 98%

· 单用例执行成本 1$

· 回归推理不消耗 Token

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)

## 总结

### · Code-as-Action：代码生成比 ToolCall 表达能力更好、容易变更、也更经济

### · 脚本固化：日常回归走工程脚本，AI 只在生成/自愈时介入，但整体一套方案

### · 分层知识库：像写代码一样管理测试知识，会话记忆、长期记忆、知识库、知 识图谱，各司其职

![](image_227.png)

![](image_228.png)

![](image_229.png)

![](image_230.png)

## 几个坑

"

### 让人来做决策和制定标准，让 Agent 来做执行和探索；不要一开始就试 图让 Agent 独自端到端解决所有事情

### "重点不是打造通用 Agent，而是基于 Coding Agent 做 GUI 的 Harness，把 UI 自动化从脆弱脚本升级成可理解、可执行、可验证的智 能系统。 "

### 好的自动化 Agent 不是评测集里迭代出来的，提示词和上下文都是真实 场景下跑出来的；不要为短期指标做工程硬编码

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

## 未来展望

### 全业务覆盖

电商场景验证后，同一套知识图谱架构向

搜索、IM、广告铺开 一套方法论，驱动全 App 质量体系 扩大自进化范围 每次执行都是学习机会——故障复盘、对 话记录自动入库 知识图谱持续生长，系统越跑越聪明

### 质量动作前置

Agent 介入需求评审阶段，从读懂 PRD 到生成用例，Testing、Coding 可以是一套上下 文 测试不再是研发末端的补丁，而是设计的一部分

![](image_235.png)

![](image_236.png)

![](image_237.png)

![](image_238.png)

# THANKS

### 让人回到真正需要判断力的地方

Agent is Not Replacing Engineers, It is Freeing Them

冬司（张亦驰） · 小红书

QCon 北京 2026

![](image_239.png)

![](image_240.png)

![](image_241.png)

![](image_242.png)

![](image_243.png)
