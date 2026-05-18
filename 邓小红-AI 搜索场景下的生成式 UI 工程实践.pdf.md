<!-- Auto-extracted by KBase Mind from: 邓小红-AI 搜索场景下的生成式 UI 工程实践.pdf | 21199 chars -->

## AI 搜索场景下的生成式 UI 工程实践

### 邓小红

### 百度 资深工程师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01

02

04 03 引言 AI 搜索应用中的 UI 工程实践

生成式 UI 自动化产线的工程探索

总结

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

# 引言

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

## 运行主流程 引言｜交互范式的变化

近年来，大语言模型能力爆发式增长，涌现了大量以 AI 对话、生成式、智能体等形态为主的 AI 应用。

用户 提问 结果 服务层 LLM UE 前端 AI 应用

组件

文本流 动态界面 用户以自然语言表达 "想要什么"，UI 逐步成为模型生成的重要部分。 如何用协议描述动态 UI？如何规模化生成动态 UI？ 协议传输

![](image_23.png)

![](image_24.png)

# AI 搜索应用中的 UI 工程实践

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

# AI 搜索应用中的 UI 工程实践

### Markdown 扩展协议

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## AI 搜索应用中的 UI 工程实践｜ 标准 Markdown 下的需求

标准 Markdown 即可满足

微调标准 Markdown 结构化越来越多

交互越来越复杂

需求越来越复杂 标准之下 要扩展的内容越来越多 … 常规富文本 加点颜色 加点按钮

### 加点结构化 加点联动 加加加

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

## AI 搜索应用中的 UI 工程实践｜ 标准 Markdown 下面临的问题

标准化问题：功能样式越 来越复杂，模型该怎么描 述 该怎么抽象协议？ 规范化问题：功能交互越 来越复杂，组件怎么建设 该怎么抽象组件？ 效率问题：原有业务资产 怎么复用到新业务中 该怎么复用？

### 速度压力：功能数量越来 越多，同时对性能有要求 该怎么保证性能？

![](image_44.png)

![](image_45.png)

## AI 搜索应用中的 UI 工程实践｜ Markdown 扩展协议

### Markdown 扩展协议：一套面向 LLM（大语言模型） 的统一 Markdown 扩展规范，标准化 UI 描述与数 据传输，确保可移植、可扩展且安全。

配套协议解析 - Marklang

框架无关 Markdown 语法扩展 CSR & SSR 同构

GFM 原生支持 数据 / 视图分离

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

## Markdown 扩展协议 ｜ 该怎么抽象协议？

### · Markdown 表达能力有限

- 无法承载复杂 UI / 组件
- 扩展方式碎片化
- LLM 输出不稳定

### 问题

核心抽象：扩展协议 选基准规范 基于 GFM 规范。

在 Commonttiark 基础上加入表格、

列表等扩展特性 Directive 扩展 name + content + attributes

分层语义

:内联 ｜::块级 ｜:::容器 定扩展形态

定扩展规范

### : 为修饰符，ml 为前缀

内联指令：:ml-name[content]{key=val}

块级指令：::ml-name[content]{key=val}

容器指令： :::ml-name[content]{ … } ::: 数据容器：:::ml-data{ … } :::

- 不破坏标准 Markdown
- 统一语法形态
- 易解析
- LLM 语义友好
- 可扩展 抽象原则
- 标准化扩展
- 声明式定义
- 安全隔离
- 数据解耦 设计原则

![](image_50.png)

![](image_51.png)

## Markdown 扩展协议 ｜ 协议示例

### 数据容器扩展 块级结构化扩展

### 内联结构化扩展 内联扩展 基础扩展增强

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

## Component Mapping

### Markdown 扩展协议 ｜ 怎么抽象组件&怎么复用？

### 讨论怎么抽象组件和复用之前，先看从 Markdown 扩展协议到渲染呈现是怎么实现的？

Extended Markdown 前面文本timl- poi{data="poi-1"} … 后面文本

Directive AST (Unified Pipeline)

Remark(mdast) Remark Parse Remark GFM Remark Markers Remark Directive

Rehype(hast)

Rehype Katex Rehype Highlight

Custom Rehype Plugin Custom Remark Plugin Rehype Stringify

Remark Rehype (mdast -\> hast)

insert DOM ml-\* 指令 Transformers

ssr handler csr handler

内置指令 外接指令 mdast 变换 hast 变换 Typing 流式渲染上屏

Markdown = DSL

AST = 中间层 Component = 渲染目标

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

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

## 容器框架 Markdown 扩展协议 ｜ 怎么抽象组件&怎么复用？

### 框架结构 主体容器 公共操作 业务组件 多领域业务组件/主题库 电商 / 汽车 教育 / 医疗 …

LUI 引导 过程思考 Markdown 内容 富媒体 / 图表

消费满足 经营转换 … 设计系统（统一设计语言）

布局 边框/间距 内容排版 样式风格

样式状态 动画/主题… 原子组件（跨端一致性）

布局导航 基本输入 按钮/文本 简单筛选输入 多媒体 动态展现 复杂筛选输入 状态提示 浮层反馈 弹窗反馈 原 子 资

### 产

业 务 分 层 设计统一、语义统一、跨端(pc/mobile)、多渲染(csr/ssr) 、工具化输出

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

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

![](image_98.png)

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

![](image_111.png)

![](image_112.png)

![](image_113.png)

## Markdown 扩展协议 ｜ 怎么保证性能？

### 问题：扩展协议(指令/插件/打字机)带来丰富 能力的同时，叠加了多层运行开销 解决：按需加载·缓存复用·增量更新·渲染隔离

### 插件体积过大 & 加载时机 按需加载 + 缓存复用

- Loaded -\> Loading -\> dynamic import
- promise 复用防重复
- cachedInstance 无变化直接复用，不重建

### 2 流式渲染开销 分段渲染

- SSR hydrate 支持 SSR 模式，复用服务端 DOM
- 针对不同模式，隔离重建 、离屏渲染

### 3 Pipeline 重建 & AST 操作频繁 Pipeline 缓存 & 批量操作

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

## Markdown 扩展协议 ｜ 协议应用

结果1 UI SSE 内容展现

输入框 markdown text

markdown directive text

Markdown directive data

结果2

底部

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

# AI 搜索应用中的 UI 工程实践

### JSON 结构化协议

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

## AI 搜索应用中的 UI 工程实践 ｜ JSON 结构化协议的背景

### 聚合不同行业信息但不同行业数据结构、效果定制不同，如何保证在同一运行环境内复用组件且分发规范？

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

![](image_138.png)

![](image_139.png)

## AI 搜索应用中的 UI 工程实践 ｜ JSON 结构化协议

### 协议构成：

UI Schema：描述 UI 的结构

· 节点类型：容器节点、内容节点

· 节点描述：节点属性、子节点、逻辑控制(条件& 循环)、交互行为。内部允许动态插值。

Data Model：描述渲染所需的静态值

及上下文变量值。可分段传输。

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

## JSON 结构化协议 ｜ 协议示例

无动态值 有动态插值 有内置扩展数据

有动态值 + 逻辑

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

## JSON 结构化协议 ｜ 协议应用

回答

UI SSE 内容展现

输入框 UI Sche ma UI 组件 顶部 提问 UI Data (Markdown

1) UI Data (Markdown

2) UI Data (goods data)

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

## AI 搜索应用中的 UI 工程实践｜ 协议对比

协议 Markdown 扩展协议 JSON 结构化协议

协议定位 内容优先：文本增强 + Directive 结构优先：Schema + Data

结构模型 弱结构：内容 + 局部指令 树结构：组件嵌套 + 作用域

表达能力 中：文本为主 + 扩展组件 高：任意组件树 + 逻辑控制 + 交互行为

核心优势 生成成本低、流式天然友好 模板表达自然、声明式重渲染友好

适用场景 LLM 流式输出、内容为主 + 轻交互 多行业结构化卡片、复杂布局

![](image_161.png)

![](image_162.png)

![](image_163.png)

![](image_164.png)

![](image_165.png)

## AI 搜索应用中的 UI 工程实践｜ A2UI 协议

### A2UI

- v0.8.1 structured output
- v0.9 Prompt first
- 指令驱动： UI 操作流
- 扁平结构：adjacency list + ID 引用
- 显式状态更新、更偏状态驱动协议

![](image_166.png)

![](image_167.png)

![](image_168.png)

![](image_169.png)

## AI 搜索应用中的 UI 工程实践｜ 适用场景

Markdown 扩展协议 JSON 结构化协议

### 实际应用：内容优先 + 结构优先 的双协议分层体系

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

## AI 搜索应用中的 UI 工程实践｜ 整体架构设计

### 协议层 解析渲染层 展现层 Markdown 扩展协

### 议 JSON 结构化协议 Marklang SDK

### Dynamic UI SDK

Design Token

分层组件化 配套设施 UI 协议 管理平台化 CLI / Skill 工具化

UI SDK UI 原子资产 平台&工具 AI 搜索 文心助手 Baidu App 电商 汽车 ….

![](image_185.png)

![](image_186.png)

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

![](image_197.png)

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

![](image_204.png)

## AI 搜索应用中的 UI 工程实践｜ Cosui 对外开源

### 已在 Github Baidu 开源

### Github: https://github.com/baidu/cosui 官网：https://baidu.github.io/cosui/

![](image_205.png)

![](image_206.png)

# 生成式 UI 自动化产线的工程探索

![](image_207.png)

![](image_208.png)

![](image_209.png)

![](image_210.png)

![](image_211.png)

## 可交互 视频 图文 更多内容形态满足

## 生成式 UI 自动化产线的工程探索｜ 探索思考

![](image_212.png)

![](image_213.png)

![](image_214.png)

![](image_215.png)

![](image_216.png)

![](image_217.png)

![](image_218.png)

## 生成式 UI 自动化产线｜ 快速验证

### 1 2 3 4 抽取 query & 提取需求 AI 工具雏型生产

### 设计规范对齐 & 人工微调

快速试验上线

### 检索次数

单 query 检索次数

上线前 上线后 点击量

单 query 点击量

上线前 上线后

### 验证可行性 效果上线 效果收益

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

| 生成式 UI 自动化产线｜ 量产需考虑的问题 |  |
| --- | --- |
| 体验增益 | 设计约束 |
| • 什么时候出？ | • 产品下的设计规范 |
| • 出了是不是用户体验更好？ | • 功能精细化的设计要求 |
| 研发约束 | AI 不稳定性 |
| • 研发规范 | • 内容正确性问题 |
| • 运行隔离 | • 生产效果质量不稳定 |
|  | • 生产速度不确定 |

![](image_224.png)

![](image_225.png)

## 生成式 UI 自动化产线｜ 产品体验增益？

### 1 产品体验增益

### ❌ 有快捷答案

### · 今天天气怎么样？

- 长江有多长？ ✅ 信息密度高或需要动手

### · 长江经过哪些地区？

- 小孔成像原理是什么？ 什么场景适合出 ？

### 做什么做多少判断？

- 不能无限做、该做什么做多少？

![](image_226.png)

![](image_227.png)

## 生成式 UI 自动化产线｜ 产品体验增益？

1 产品体验增益

### ❌ 有快捷答案

### · 今天天气怎么样？

### · 长江有多长？

✅ 信息密度高或需要动手

- 长江经过哪些地区？
- 小孔成像原理是什么？ 什么场景适合出 ？

### 做什么做多少判断？

- 不能无限做、该做什么做多少？

解决：例行 query 评估 覆盖天花板

Query 评估 当 q=xxx

### 是否能出？

### 出了是不是用户体验更好？

覆盖 Query 抽象聚类

- 行业分类
- 预想实现方案
- 用户需求场景
- 交互形态 理想占比 实际占比 工具排产

### 先验：指导工作方向

后验：指导工作过程&细粒度拆解

判断理想和实际之间的 Gap

｜组件分类｜排产原因｜功能描述｜query 集｜优先级｜预估收益｜

![](image_228.png)

![](image_229.png)

![](image_230.png)

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

## 生成式 UI 自动化产线｜ 设计&研发约束问题？

### 2 设计约束

### 3 研发约束 AI 自主发挥生成不符合产品下的设计要求

- 颜色问题：颜色不对、需要用主题色、暗黑下颜色不明显、 日间要白色、夜间要黑色、A业务要蓝色、B业务要紫色、C 业务要橙色 等等…
- 文字间距问题：文字不对齐、间距太小、太大、太粗、太 细、太丑，这里少1px，那里加 2px 、等等…
- 功能布局问题：浮层在左边、功能多要2栏分布、功能少则 独占一行、上下布局必须有标题、用户滑动操作要有震动 等

### 等…

- 代码要求：日志打点要求、日夜间下不同处理要求、通信要求
- 性能要求：代码体积限制，避免无用冗长代码
- 运行环境要求：多实例问题

![](image_235.png)

![](image_236.png)

## 生成式 UI 自动化产线｜ 设计&研发约束问题？

### 2 设计约束 解决：规范对齐&规则沉淀 、CLI & skill 工具校验评估

### 3 研发约束 AI 自主发挥生成不符合产品下的设计要求

- 颜色问题：颜色不对、需要用主题色、暗黑下颜色不明显、

日间要白色、夜间要黑色、A业务要蓝色、B业务要紫色、C 业务要橙色 等等…

- 文字间距问题：文字不对齐、间距太小、太大、太粗、太

细、太丑，这里少1px，那里加 2px 、等等…

- 功能布局问题：浮层在左边、功能多要2栏分布、功能少则

独占一行、上下布局必须有标题、用户滑动操作要有震动 等 等…

- 代码要求：日志打点要求、日夜间下不同处理要求、通信要求
- 性能要求：代码体积限制，避免无用冗长代码
- 运行环境要求：多实例问题 制定设计规范 明确 AI 自由发挥区、功能规范限制区

Design Token & 研发规则 & 组件沉淀 已有 Design token 规范输入 + AI 生产规范组件沉淀

CLI & skill 工具校验评估

- 确定性内容：脚本处理、校验+自动修复
- 非确定性内容：大模型+skill 处理、校验自动评估及修复
- 生产时 + 编译时 + 运行时处理

![](image_237.png)

![](image_238.png)

![](image_239.png)

![](image_240.png)

![](image_241.png)

![](image_242.png)

![](image_243.png)

## 4 AI 不稳定性 解决：自动评估 + 例行评估、持续优化

- 内容正确性：已有规范，仍存生产错误、本身生产错误
- 生产质量不稳定：已有规范，仍存非预期

### 生产时

### 生产后

### · few shot + tool use

- 生产中进行自动校验修复
- 生产后自动评估
- 人工 + 专家评审
- 工具 + 人工干预 周期性评估 · 周期性评估效果，根据评估结果

不断优化工程 生成式 UI 自动化产线｜ AI 不稳定问题

![](image_244.png)

![](image_245.png)

![](image_246.png)

![](image_247.png)

![](image_248.png)

![](image_249.png)

## 4 AI 不稳定性 解决：自动评估 + 例行评估、持续优化

- 内容正确性：已有规范，仍存生产错误、本身生产错误
- 生产质量不稳定：已有规范，仍存非预期
- 生产速度不确定

支持离线、在线生产两种模式

### 生产时 生产后

- few shot + tool use

### · 生产中进行自动校验修复

### · 生产后自动评估

- 人工 + 专家评审
- 工具 + 人工干预 周期性评估 · 周期性评估效果，根据评估结果

不断优化工程 解决： 例行 评估

工程 优化 批量 生产

### 评估&

上线 运行& 反馈 1M3W 2M2W 2M3W 3M2W

评分趋势 大模型 大模型+ Harness 大模型+ Harness + 人工

工作流程

生成式 UI 自动化产线｜ AI 不稳定问题

- 效果先行验证
- 生产结果与规范收敛
- 工程实现与上线 工作模式

![](image_250.png)

![](image_251.png)

![](image_252.png)

![](image_253.png)

![](image_254.png)

![](image_255.png)

![](image_256.png)

![](image_257.png)

![](image_258.png)

## 生成式 UI 自动化产线｜ 产线工程

产线生产 Query 需求挖掘 Query 筛选&分类 价值下发 Query 策略匹配

离线式直出 在线运行 在线式渐进式出 知识工程

多来源数据采集 工具处理清洗入库

任务规划 多 Agent 产线 多类型子产线 子产线批量生产 产线意图识别 工具调用生产(生产+自修复) 达标产出

自动产线平台化

版本管理

批量生产 工具

功能实现 样式规范 代码规范

文件操作 静态检查 性能测试 内容评估

数据读取

模板固化 多业务处理 人工 人工验收 + 专家评审 人工干预 多端处理 组件规范

意图评估 效果评估 数据检索 日志分析 流程固化 反馈 效果评估 召回

![](image_259.png)

![](image_260.png)

![](image_261.png)

![](image_262.png)

![](image_263.png)

![](image_264.png)

![](image_265.png)

![](image_266.png)

![](image_267.png)

![](image_268.png)

![](image_269.png)

![](image_270.png)

![](image_271.png)

![](image_272.png)

![](image_273.png)

![](image_274.png)

![](image_275.png)

![](image_276.png)

![](image_277.png)

![](image_278.png)

![](image_279.png)

![](image_280.png)

![](image_281.png)

![](image_282.png)

![](image_283.png)

![](image_284.png)

![](image_285.png)

![](image_286.png)

![](image_287.png)

![](image_288.png)

![](image_289.png)

![](image_290.png)

![](image_291.png)

![](image_292.png)

![](image_293.png)

![](image_294.png)

## 生成式 UI 自动化产线的工程探索｜落地成果

### 9+ 学科类型 1000+ 交互式组件

多端&多形态 亿级流量场景稳定运行 5+ 业务线接入

![](image_295.png)

![](image_296.png)

![](image_297.png)

![](image_298.png)

![](image_299.png)

![](image_300.png)

![](image_301.png)

![](image_302.png)

![](image_303.png)

![](image_304.png)

![](image_305.png)

![](image_306.png)

![](image_307.png)

![](image_308.png)

![](image_309.png)

![](image_310.png)

![](image_311.png)

![](image_312.png)

![](image_313.png)

![](image_314.png)

![](image_315.png)

![](image_316.png)

![](image_317.png)

![](image_318.png)

# 总结

![](image_319.png)

![](image_320.png)

![](image_321.png)

![](image_322.png)

![](image_323.png)

## 总结

### AI 搜索应用中的 UI 工程实践

· Markdown 扩展协议 & JSON 结构化协议的设计思路

· 协议落地中关键问题的解决方案

· 已在 GitHub baidu/cosui 开源

生成式 UI 自动化产线的工程探索

· 从快速验证到批量化生产的路径

· 平台化产线的工程架构

· 产品、设计、研发及 AI 不稳定性的工程兜底

![](image_324.png)

![](image_325.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_326.png)

![](image_327.png)

![](image_328.png)

![](image_329.png)

![](image_330.png)
