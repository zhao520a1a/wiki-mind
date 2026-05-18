<!-- Auto-extracted by KBase Mind from: 徐翔-尽在上下文&mdash;&mdash;JoyCode 的企业级 AI Coding 实践.pdf | 17344 chars -->

## 尽在上下文： JoyCode 的企业级 AI Coding 实践

## 徐翔

### 京东科技 AI 架构师

负责 JoyCode AI Coding 架构设计、Harness 工程建设；过往经 历：先后就职于快手、蚂蚁，专注 AI Coding 领域、图计算领域、图 可视化领域、中台能力建设。

![](image_0.png)

![](image_1.png)

![](image_2.png)

### 目录 01 02 03 企业在编码场景的核心挑战

### JoyCode 的创新解决方案

### 未来趋势：尽在上下文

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

# 企业在编码场景的核 01 心挑战

![](image_14.png)

![](image_15.png)

![](image_16.png)

![](image_17.png)

## 企业在编码场景面临的核心挑战

京东作为电商巨头，业务场景 极其复杂，涉及零售、物流、 金融、健康等多个专业领域。 大量自研框架、中间件和业务 组件构成了独特的技术生态， 这对AI编码工具提出了极高的 专业领域知识要求。 业务场景复杂 从初级开发工程师到资深架构师， 从业务开发到基础架构，从敏捷团 队到传统瀑布模型，京东内部用户 群体呈现出高度多元化的特征。不 同角色对AI编码工具的期望和使用 方式存在显著差异，如何满足多样 化的需求成为一大挑战。

用户画像丰富 企业级开发任务往往涉及跨模 块、跨系统的复杂变更，单次 任务可能需要理解数千个文 件、数十个服务。这种复杂性

导致上下文迅速膨胀，远超模 型的处理能力，形成ffi上下文 爆炸ffi的困境。 复杂长任务 如庞大的代码海洋中，如

何快速定位相关代码、理 解业务逻辑、避免重复造

### 轮子，成为AI编码工具必须

### 解决的核心问题。 超大代码仓

![](image_18.png)

![](image_19.png)

# 02 JoyCode 的解决方案

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

## 企业知识增强

### 企业知识 多模态非结构化知识增强 JoyAgent & JoyContext

设计稿到企业 UI 组件通路

### DongDesign & Relay

### 在线文档、企业知识增强

### JoySpace

"代码在哪里，知识就在哪里" RepoWiki

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

## 在线文档知识增强

### 企业在线文档内容获取。

![](image_28.png)

![](image_29.png)

![](image_30.png)

## 多模态知识增强

### JoyContext 为 JoyCode 提供多模态知识检索服务，

通过内置的知识库查询工具

实现上下文增强。

JoyAgent 则在多模态知识 之上，提供了更加丰富的 能力，用户可以自定义智

能体，配置个性化的 MCP Skills、工作流等。 JoyAgent JoyContext JoyCode JoyAgent MCP Server 知识库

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

## JoyAgent 工作流编排

![](image_41.png)

![](image_42.png)

![](image_43.png)

## JoyContext 多模态检索

![](image_44.png)

![](image_45.png)

![](image_46.png)

## 仓库代码知识增强

### CodeWiki 通过AI能力生成 仓库 Wiki，形成清晰、结 构化、「文字+图片」形式 的知识体系，无需人工逐 行梳理，让文档内容、可

### 视化架构、源码交互一目

### 了然，具备发生变化即时 更新的能力。

![](image_47.png)

![](image_48.png)

![](image_49.png)

## 仓库代码知识增强

![](image_50.png)

![](image_51.png)

![](image_52.png)

## 仓库代码知识增强

![](image_53.png)

![](image_54.png)

![](image_55.png)

## 仓库代码知识增强

![](image_56.png)

![](image_57.png)

![](image_58.png)

## CodeWiki 的核心价值

![](image_59.png)

![](image_60.png)

![](image_61.png)

## D2C-设计&企业组件知识增强

### Design to Code 即设计稿转代码

DongDesign 是京东内部的组件 生态平台。

Relay 是京东内部的设计生态平台。

JoyCode 通过 D2C MCP Server 实现企业级前端代码生成。

![](image_62.png)

![](image_63.png)

![](image_64.png)

## 上下文工程管理

### 以检索为核心 1 超大代码仓，模型如何理解

提供丰富地检索工具，把选择权交给模型

先定位，再读取 2 提供代码行数、片段，减少上下文注入

提供预处理仓库级知识 3 Wiki、代码图索引提前构建

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

## 上下文检索

## 多路检索

### 1 grep_search

**快速关键词检索 查询：maxRetries 精确字符串/正则匹 配 2 inverted_index _search 3 带相关性排序的关键 词匹配**

查询：authentication login

token refresh session

embedding_se arch 4 语义相似度搜索 term_sparse_s each 5 文档与知识库检索 wiki_search

![](image_73.png)

![](image_74.png)

## grep_search

### ✅ 精确性高：正则表达式精确匹配，结果无歧义

### ✅ 性能优秀：ripgrep优化，响应速度较快 ✅ 灵活性强：支持复杂正则表达式模式 ✅ 无索引依赖：无需预先构建索引，即搜即用 ✅ 上下文丰富：提供匹配行前后上下文 优势： ❌ 无语义理解：无法理解查询的语义含义

### ❌ 模式依赖：需要精确的模式或关键词 ❌ 模糊查询弱：对模糊描述无能为力 ❌ 大型仓库慢：在超大代码库中可能较慢 劣势： 查询示例：搜索 class\\s+\\w+、查找 API_KEY 配置项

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

## embedding_search（语义检索）

### ✅ 智能理解：理解自然语言描述，不依赖精确关键

### 词 ✅ 相似度匹配：找到概念相似的代码，即使关键词 不同 ✅ 跨语言支持：不依赖特定编程语言语法 ✅ 模糊查询强：适合不确定具体实现名称的场景 ✅ 概念性强：适合高层次的概念性搜索 优势： ❌ 索引耗时：需要预先建立索引，首次使用较

### 慢 ❌ 外部依赖：依赖远程服务，需要网络连接 ❌ 精度损失：可能有轻微的精度损失 ❌ 存储开销：索引占用存储空间 ❌ 不适合精确查找：精确查找不如grep 劣势： 查询示例："用户认证流程" "错误处理机制" "排序算法实现"，自然语言查询、模糊搜索

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

## wiki_search

### ✅ 专注文档：专注于项目Wiki文档内容

### ✅ 结构化：提供清晰的文档结构 ✅ 高层次：适合理解高层次概念和设计

### 优势： ❌ 范围有限：仅限于Wiki内容，不搜索代码 ❌ 不搜索实现：不包含代码实现细节 ❌ 依赖文档质量：结果质量依赖Wiki维护 劣势： 查询示例："用户认证架构设计" "性能优化最佳实践" "API 调用指南" "项目规范"

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

## inverted_index_search（倒排索引搜索）

### ✅ 灵活匹配：只要匹配任意一个关键词就能找到

结果 ✅ 响应速度快：基于预先建立的索引，查询迅速 ✅ 适合专业术语：对确定的技术术语效果最好

… ❌ 需要索引：依赖预计算的倒排索引 ❌ 无语义理解：纯粹的关键词匹配 … 优劣势： 预先建立关键词到代码块的映射表，就像书籍的目

录索引一样。 关键词来源：代码中的函数名、类名、变量名等 查询时：快速查找包含关键词的所有代码块

排序规则：匹配的关键词越多，排名越靠前 核心原理：

查询示例："auth token login" "UserService UserDAO" 任一关键词匹配

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

## term_parse_search（稀疏检索）

### ✅ 结果更准确：让最相关的结果排在前面

✅ 多词同时出现：优先返回同时包含多个 查询词的代码块 ✅ 精确匹配：适合查找包含特定词汇组合 的代码 … ❌ 依赖关键词提取：关键词提取的质量直 接影响搜索效果 ❌ 不理解语义：无法理解代码的实际含 义，只做字面匹配 优势：

关键词来源：代码中的函数名、类名、变 量名等 计算文档相关性分数，综合考虑以下因

素： 词的重要性（常见词权重低，稀有词权重 高） 词的出现频率（出现越多越相关，但有上 限） 多个查询词是否同时出现

核心原理： 查询示例："user token validate" "fetch request response" 词项共现关系 与倒排索引的区别 InvertedIndexSearch 适合快速定位的 场景，能够快速返回包含目标关键词的

### 文档； TermSparseSearch 更适合需要相关性 排序的场景，能够按相关度高低呈现更 精准的结果。

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

## 大型代码仓上下文理解

### 通过代码图索引实现对大型代码仓，针对仓库级理解，除了 CodeWiki 还为模型提供 Code Graph Search

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

## 大型代码仓上下文理解

### 通过代码图索引实现对大型代码仓，仓库级理解：为模型提供全局理解的工具，如项目复杂度、调用链等

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

## 项目复杂度分析

### 通过圈复杂度、参数数 量、调用数量、依赖数 量、继承深度等等多维度 加权评分

### 可用于重构、项目优化等 场景

![](image_128.png)

![](image_129.png)

![](image_130.png)

## 函数调用链路分析

### 查看代码变更传播影响范 围、循环引用等

![](image_131.png)

![](image_132.png)

![](image_133.png)

## 模型检索策略

![](image_134.png)

![](image_135.png)

![](image_136.png)

## 案例分析

### 项目

https://github.com/continuedev/continue

文件数：2600+

代码行数：64w+

模型：GLM5(thinking)

![](image_137.png)

![](image_138.png)

## 竞品对比

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

![](image_144.png)

![](image_145.png)

![](image_146.png)

## 案例分析

### 项目二

https://github.com/microsoft/vscode

文件数： 4.2w+

代码行数：1000w+

Prompt: 找出 VSCode 中所有参与ffi工作区信任验证ffi流程的组件，包括触发点、验证逻辑、UI 提示

![](image_147.png)

![](image_148.png)

## 竞品对比

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

![](image_156.png)

## 竞品对比-为什么 token 消耗差距会这么大

![](image_157.png)

![](image_158.png)

![](image_159.png)

## 团队智能体

### 多层次智能体协作体系 1

实践经验沉淀的各类内置智能体，如规约编 程、问题修复、前端页面设计等

**内置智能体**

检索工具、短期记忆等是核心 2 上下文管理 3 MCP、Skills、BashTool 丰富地扩展工具 4 用户自定义配置智能体，且支持相互调度

## 自定义智能体

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

## 智能体团队

### 丰富地扩展能力、内置智能体、自定义智能体、智能体自由调度切换

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

## 智能体团队 - 自主调度

### 基于智能体团队的 Harness Engineer 实践：协调智能体、计划智能体、编码智能体、评估智能体

### Orchestrator

作为中央协调器，自主驱动整个开发生 命周期。核心职责包括：

- 无限循环调度Planner、 Generator、Evaluator子智能体
- 管理Sprint状态机和状态转换
- 维护所有Sprint的执行进度
- 确保所有Sprint完成后才进行最 终验收 协调智能体

Planner 负责将用户简短的1-4句话需求扩展为

完整的产品规格说明书和Sprint计 划。核心职责包括：

- 需求分析与功能拆解
- 设计技术架构方案
- 制定最多5个Sprint的迭代计划
- 定义每个功能的验收标准
- 为Generator和Evaluator提供 工作基准 计划智能体 Generator

负责根据产品规格和Sprint计划逐步

实现功能代码。核心职责包括：

- 与Evaluator协商Sprint合同
- 按合同实现所有功能
- 进行自我评估和代码审查
- 确保每个Sprint产出可运行的 增量功能
- 每次Sprint完成后交付给

Evaluator进行QA验证 生成智能体 Planner

作为独立的质量守门人，负责审查和验证。核心 职责包括：

- 审查Sprint合同的完整性和可测试性
- 使用Playwright进行实际浏览器测试验证
- 评估设计质量、原创性、功能完整性、工

艺水平、代码质量等维度

- 决定PASS/FAIL或APPROVE/REJECT
- 拥有项目最终验收的独有权

### （FINAL_APPROVED/ FINAL_REJECTED） 评估智能体

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

![](image_173.png)

![](image_174.png)

![](image_175.png)

![](image_176.png)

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

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

## 智能体团队

### 自主运行 6.5 小 时。

### 每个子代理拥有 独立的上下文窗 口，有效解决上 下文窗口膨胀的 问题。

![](image_191.png)

![](image_192.png)

![](image_193.png)

## 真实场景案例-某能源企业风险防控项目交付

![](image_194.png)

![](image_195.png)

![](image_196.png)

## 某能源企业供应商风险防控项目交付

![](image_197.png)

![](image_198.png)

![](image_199.png)

## 某能源企业供应商风险防控项目交付

![](image_200.png)

![](image_201.png)

![](image_202.png)

## 某能源企业供应商风险防控项目交付

![](image_203.png)

![](image_204.png)

![](image_205.png)

## 某能源企业供应商风险防控项目交付

![](image_206.png)

![](image_207.png)

![](image_208.png)

## 未来 目标

### 1人月 =\> 15人天？ 1人天？

![](image_209.png)

![](image_210.png)

![](image_211.png)

## 总结回顾

## JoyCode 是如何应对挑战的

### 业务场景复杂

### 在线文档、本地多模态、远程智

能体编排、自研组件、UI 设计…

### 知识来源多样化

用户画像丰富 系统提示词、指令、规则、工 具、skills、mcp 自由组合，多

### Agent 自由调度

自定义智能体 复杂长任务

以检索为核心，按需加载； 子智能体在独立上下文窗口运行，仅 将 Summary 回传；其他机制保障

抑制上下文窗口膨胀

### 超大代码仓

CodeWiki 代码即知识的高阶知 识；代码图谱 提供仓库级别的理解 工具；多路索引保证性能和召回率 仓库级理解工具

![](image_212.png)

![](image_213.png)

# 03 未来趋势

![](image_214.png)

![](image_215.png)

![](image_216.png)

![](image_217.png)

## 未来趋势

### 上下文工程仍是核心

在有限的上下文窗口中注 入最准确的信息，仍是我

### 们的目标。

在数百上千次工具调用之 后，保证上下文仍然可以 保持稳定且高效地运行。 模型能力不发生跃迁， Harness 不会消失。 提供尽可能全面且高效的工 具、Agent 驱动机制，让模型 可以灵活自主地进行选择、组

装调用，更好地完成任务。 Harness Engineer 不会彻底消失 从 context7、git nexus、 graphti 再到 supermemory 图技术在 AI Coding 领域的 应用会越来越广泛，甚至可 能会成为不同产品之间的核 心竞争力。 大展宏"图"

![](image_218.png)

![](image_219.png)

## JoyCode 算法团队热情招募-天才计划

### JoyCode 算法团队专注大语言模型在软件开发全生命周期的深度应用，支持代码补全、智能编辑等核 心AI功能优化。

### 课题聚焦代码智能化：基于Code LLM构建代码补全、生成、优化等核心能力，打造世界一流产品。

### 诚邀对 AI Coding 充满热情的你，共同定义下一代智能化开发范式。

## 欢迎投递：xuxiang.118@jd.com

![](image_220.png)

![](image_221.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_222.png)

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)
