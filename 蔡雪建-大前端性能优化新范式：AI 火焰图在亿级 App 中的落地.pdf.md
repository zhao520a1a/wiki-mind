<!-- Auto-extracted by KBase Mind from: 蔡雪建-大前端性能优化新范式：AI 火焰图在亿级 App 中的落地.pdf | 13781 chars -->

## 大前端性能优化新范式

### — AI火焰图在亿级App中的落地

### 蔡雪建

快手/大前端性能负责人

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

目录

### 01 为什么需要AI分析火焰图?

02 FlameEye的AI技术实现

03 FlameEye的AI评测体系

04 总结和展望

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

### 为什么需要AI分析火焰图？ 背景

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

### 背景：快手性能发展历程

基础可观测、可归因 聚焦全局视角

基础化 2022 指标体系：全页面、全指标覆盖

评价体系：优平比 → 健康度

归因体系：指标归因 → 成因归因

优化体系：全方位专项治理

体系化 2025 AI First x 性能 以 AI 为先，优化现有流程，提升

局部效率 智能化（Agent） 2026 AI Native x 性能 为 AI 而生，重构研发体系，释放 系统价值 智能化（Agentic）

![](image_23.png)

![](image_24.png)

### 背景：大前端火焰图的"巴别塔"问题

前端火焰图 Android火焰图 iOS火焰图 鸿蒙火焰图

自研火焰图

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

### 分析门槛 火焰图分析高度依赖专家经

验，新人难以快速上手 分析效率

海量Trace 需人工逐层分 析，过程耗时耗力 分析孤岛 火焰图分析专家有限，难以 规模化支撑业务需求 分析覆盖 人工分析容易遗漏问题，导 致优化不彻底 背景：大前端火焰图分析的挑战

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

### 1 支持大前端的全部性能分析维度 (启动、

卡顿、功耗...) ，并打通各平台，实现发 现、分析、解决全环节的AI自主化建设 Agent一站式分析火焰图

2 可选择火焰图的局部片段进行对话分析， 或基于一键分析结果进行更深入的分析 Agent对话分析火焰图 3 支持批量火焰图分析，找出共性问题或版

本间劣化问题

Agent批量火焰图分析 背景：FlameEye介绍

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

## 从专家经验到工程科学

### FlameEye的AI技术实现

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

### FlameEye：设计理念

### 抓取火焰图 专家分析 产出分析报告 业务解决

过去 Human In The Loop

### 现在 Human On The Loop

自动抓取 自动分析 自动解决

监督者 上传 产出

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

### FlameEye：拆解思路

解决问题 分析问题

发现问题 基于沙盒进行性能优化、性能验证，并在优化 完成后自主创建ttierge Request

沙盒式问题解决

全面打通线上监控平台、线下拦截工具，并赋 能开发者一键智能抓取

无死角问题发现

多平台、多维度路由分析 → 指标级、成因级、源 码级协调分析 专家级问题分析

### 性能优化全流程

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

### FlameEye：发现问题-有哪些场景？

![](image_71.png)

![](image_72.png)

![](image_73.png)

### 发现问题 线上 线下 优化 全面打通线上平台

### Keep Hyper Radar

全面覆盖线下工具

DevTools AppLab OpenClaw智能抓取

### adb-skills kuaishou-uri-skills

发出指令

抓取Trace 返回Trace 智能分析 FlameEye：发现问题-全面打通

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

### FlameEye：分析问题-整体思路

### 火焰图 LLM 数据库 编排者

LLM 专家策略 自 进 化 LLM 专家策略 自 进 化 … Agent群

路由 1 ~ N

## MCP

汇总 调用

结果 返回 合成者 Skill s LLM 返回 多份场景 合成 记忆系统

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

### FlameEye：分析问题-编排者

![](image_111.png)

![](image_112.png)

![](image_113.png)

### FlameEye：分析问题-Agent群

### 有火焰图数据库、分析场景， AI能否自主完成分析？

![](image_114.png)

![](image_115.png)

![](image_116.png)

### FlameEye：分析问题-Agent群

### 以页面启动为例

- 分析起点、结束点是哪里？
- 分析的关键链路是什么？
- 涉及的巨量上下文怎么处理？

![](image_117.png)

![](image_118.png)

![](image_119.png)

### FlameEye：分析问题-Agent群

规则引擎 界定问题 性能监控

组织上下文 过滤界外无效信息 识别界内关键信息

分割界内关键信息 压缩上下文

相同Slice聚合

大模型引擎

Prompt

系统提示词

用户输入 Skills

Perfetto Log Perf-domain

KRAG

专家经验、历史案例

Memory

分析记录、历史会话

场景 火焰图 Use Result Use Result

分析结论

### ⭐"双引擎"驱动：规则引擎致力于领域划分、聚焦上下文，大模型引擎致力于垂直领域经验

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

![](image_144.png)

### FlameEye：分析问题-最后一公里

![](image_145.png)

![](image_146.png)

![](image_147.png)

### Step1 基于火焰图识别性能问题 性能现象

### Step2 基于火焰图Slice映射代码位置

代码定位 Step3 结合函数和调用链，理解代码 语义 代码理解 Step4 结合代码逻辑判断根因和可 做功空间 根因分析

### FlameEye：分析问题-最后一公里

### 深度结合业务领域知识，从现象到本质的"跃迁"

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

![](image_166.png)

### FlameEye：分析问题-最后一公里

### 规 则 引 擎 预 处 理

分析Agent

火焰图抓取 代码定位 代码理解 根因分析 Web端：源码天然可回溯

移动端：精准插装、Slice对齐

com.k.b.a.j.k.f.e.c.\#func

com.k.a.cfifunc

com.k.afifunc 插装 可朔源

源码可见

源码服务

MCP 全链路朔源：支持多源仓库

路由 标准化接口：封装代码读取 能力 主仓库：核心业务

子仓库：依赖模块

搜索引擎

依赖解析

![](image_167.png)

![](image_168.png)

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

### FlameEye：分析问题-合成者

![](image_182.png)

![](image_183.png)

![](image_184.png)

### 分析问题：反馈沉淀与能力进化

![](image_185.png)

![](image_186.png)

![](image_187.png)

### FlameEye：解决问题

沙盒环境 修复大模型 提示词

分析结论 CentOS 仓库管理

git、lfs、gitlab

编码管理

Code CLI

File Shell

创建MR 拉分支 修复 验证 提代码

思考 观察 loop

### ⭐"沙盒"修复：构建可靠、定制的沙盒环境，赋予AI自由探索和解决问题的能力 大前端研发范式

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

### FlameEye：案例

Klaw, 帮我抓一下快手精选页的火焰 图，并用FlameEye分析下卡顿问题，

并直接优化下

自动触发解决问题Skill，已完成代码

修改与MR提交，以下是Review链接：

\*\*\*\*\*\*\*\*\*\*

好的！正在自动抓取火焰图... 火焰图抓取成功，开始使用FlameEye

Skill进行火焰图分析

火焰图分析完成，共发现了如下5个性 能问题：\*\*\*\*\*\*\*\*\*\*\*

Step1: 火焰图抓取 Step2: AI分析问题

Step3: 自主代码性能优化 Trace文件

解决问题Pormpt 分析结论 Step4: 人工Review

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

![](image_204.png)

![](image_205.png)

![](image_206.png)

![](image_207.png)

### FlameEye：成果

### 分析次数 5000次

### 火焰图分析

用户数150+

## 采纳率 80% 反馈记录

### 持续优化 业务收益

### 30%↓

多页面启动耗时

### 10+业务场景 40%↓ 多页面发热率

![](image_208.png)

![](image_209.png)

![](image_210.png)

![](image_211.png)

![](image_212.png)

![](image_213.png)

![](image_214.png)

![](image_215.png)

## 工具能力评价与持续优化

### FlameEye的AI评测体系

![](image_216.png)

![](image_217.png)

![](image_218.png)

![](image_219.png)

![](image_220.png)

### FlameEye：评测体系-整体思路

**Prompt调 整 上下文优化**

... 人工输

入 评测样本 评测执行

样本集 输入 / GroundTruth

自动生 成 规则评估器

equals/regex加权计分

脚本评估器

JS沙箱 / 自定义逻辑 LLM 评估器 万擎 / 自定义语义评估

评测指标 通过率 / SLA / Token消耗

评测结果

评测复盘 失败样本 / 失败原因

评测记录

分析报告 / 对抗验证 / 裁判评估

猎手 对抗 裁判

![](image_221.png)

![](image_222.png)

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)

![](image_227.png)

![](image_228.png)

![](image_229.png)

![](image_230.png)

![](image_231.png)

![](image_232.png)

### FlameEye：评测体系-落地方案

评测执行环境 评测指标

猎手Agent调用

问题全面分析·找超 集 对抗Agent验证 问题对抗分析·找子 集

裁判Agent评估 LLM综合判定·置信

度 人工Review 确认有效问题·沉淀 通过率 SLA Token 消耗 子集 结论 评测结果

指标变 化 对抗结

果 裁判评 估

猎手记 录 人工评估 人工审核分析结果后调整分析系统

评测结果反哺

性能&成本优化 通过指标变化合理调整

评估结果反哺

通过评估结论迭代预处理步骤、Prompt

BadCase沉淀

异常分析结果沉淀到RAG经验数据库

超集

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

![](image_237.png)

![](image_238.png)

![](image_239.png)

![](image_240.png)

![](image_241.png)

![](image_242.png)

![](image_243.png)

![](image_244.png)

![](image_245.png)

![](image_246.png)

![](image_247.png)

![](image_248.png)

### FlameEye：评测体系-案例

对抗评测

裁判评测 人工Review

![](image_249.png)

![](image_250.png)

![](image_251.png)

![](image_252.png)

![](image_253.png)

## AI时代的工程新范式

### 总结和展望

![](image_254.png)

![](image_255.png)

![](image_256.png)

![](image_257.png)

![](image_258.png)

### FlameEye：总结

### 拆解

逻辑 发现问题Agent 分析问题Agent 解决问题Agent 无死角 问题本质 安全可靠

做功 路径

全方位

覆盖 线上 线下 优化

### 编排者 双引擎 合成者

多平台 多场景 多格式 数据库 场景 大模型引擎

规则引擎

评测 体系 沙盒

仓库管理

### 编码管理

### 猎手Agent 对抗Agent 裁判Agent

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

### FlameEye：未来展望 – AI Native时代

L1：AI辅助 人主导 A辅助

### L2：AI协作 L3：AI主导

### 人与AI深度协同 AI自主完成部分环节

AI自主闭环（Agentic）

AI端到端自主交付

90%工作有AI完成 人仅少量介入

![](image_272.png)

![](image_273.png)

![](image_274.png)

![](image_275.png)

![](image_276.png)

![](image_277.png)

![](image_278.png)

![](image_279.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_280.png)

![](image_281.png)

![](image_282.png)

![](image_283.png)

![](image_284.png)
