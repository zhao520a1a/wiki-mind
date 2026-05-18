<!-- Auto-extracted by KBase Mind from: 郭勇良-复杂业务场景下 RCA Agent 的探索实践.pdf | 26684 chars -->

## 复杂业务场景下RCA Agent的探索实 践

### 郭勇良

### 快手 资深服务端架构师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

### 01 02 03

### 业务场景的落地挑战

## 背景和痛点

### 总结和展望 核心机制和架构设计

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

## 要解决的问题

### 背景和痛点

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

### AI浪潮之下.. 编码工作大体上已被攻克

### 软件工程被解决了吗？

![](image_23.png)

![](image_24.png)

![](image_25.png)

## AI Coding后，组织效能 和 个人效能 间仍存在巨大差

### 距 大型公司（微软） + 成熟团队

### 的"典型工作日"分配 为什么需要RCA Agent

微软《Today was a Good Day: The Daily Life of Software Developers》 5971 份有效响应（响应率 15.5%）平均从业年 限 10 年。

《2025年DORA报告：人工智能辅助软件开发现状调查报

告》 OpenClaw在一场史上最大版本的更新后，因激进、无兼容层的破 坏性重构，大量用户反馈插件瘫痪、功能失效。 AI Coding是不够的 "排障是下个待解问题" 随着人对代码掌控下降， "AI排障从可选项变为必选项"

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

## 我们要解决什么场景？

### 基础设施层 中间件层 业务层 容器故障 节点故障 网络故障

Cache异常

DB异常 MQ异常 核心指标下跌

风暴告警 跨系统传播 业务层异常是 用户体验、收入 的直接体现 业务逻辑可能随时调整，是易变的

业务问题是ffi无法预测步骤数量ffi的开放问题

业务层问题特点 � RCA Agent 同样的"时长下跌"问题：

### · 可能是Redis慢查询、GC、基础设施异常、代

码bug

- 每种根因的排查路径截然不同且无法预先枚举。
- 这种情况下，需要LLM动态决策下一步做什么 （继续追踪日志？查找变更、回滚版本？）

### 问题场景….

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

![](image_41.png)

### 四个挑战：理解业务、对抗噪声、衡量不确定性、对抗幻觉 业务场景落地挑战

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

## 外源 内源 主动 被动 大主播口播、导致直播

### 送礼量尖峰

3.1日-3.5日，全国中小

学开学，用户流量下跌 暴雪停课、春种秋收等

### 导致的流量上涨

业务玩法、安全策略变 更导致指标下跌 活动放量引流，导致用 户点击量提升 程序 / 配置 变更导致故障 压测、演练、逃生事件 Nginx宕机、DB宕机

Redis层大Key热Key 服务容量不足 主动&被动 / 内部&外部 并存：

外部原因有相当一部分占比，这部分难以归因。 噪声和信号并存： 很多告警是噪声、但也有非常重要的"信号"。 并非都是故障：

很多"信号"是预期内的、少部分预期外外引发故障。 巨大的状态空间： 排查内部链路指标之外，也要考虑外部外部因素。 挑战一：如何让AI理解业务

业务现实十分复杂 可能引起告警或指标波动的事件

![](image_47.png)

![](image_48.png)

## 理解业务：业务场景案例 —— 请求异常上涨

A A部门服务 B部门服务

### 主站服务

### 快手 APP ！用户请求异常上涨！

A服务是核心业务入口服务，指标异常。

直接下游有100+，包含多部门服务，成功率全部正常。 首先，是不是问题？

- 是外部有热点事件发生，用户涌入？
- 还是内部有啥变更影响了？

### 其次，假设是问题怎么排查？

### · 拉所有下游owner逐一确认？

- 变更列表中所有可疑变更全部回滚？
- 扩大到业务域范围上升？ 可用率 99.99%

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## 理解业务：业务场景案例 —— 真实根因

A B C D E F A部门服务 B部门服务

主站服务 推荐质量下降 配置发布、引入 bug 失败率增加 服务Core

dump 内部降级 快手 A的直接下游有100+，全部正常

APP 请求正常，实际接口字段缺失 ！用户请求异常上涨！ 推荐质量下降导致 用户反复请求刷新 反常识：

### 推荐质量下降反而导致了请求量的

增加。 异常传播中断： 中间服务降级、导致故障链路被 "掩盖"，传导中断。 跨部门协同：

即使机制完善、效率再高，也有信

### 息传递成本和折损。 一次排障，大量人员参与….

![](image_54.png)

![](image_55.png)

![](image_56.png)

## 理解业务：业务场景案例 —— AI怎么解？

A B C D E F A部门服务 B部门服务

主站服务

推荐质量下降

配置发布、引入bug

失败率增加

服务Core dump 内部降级 快手 A的直接下游有100+，全部正常

APP

### 请求正常，实际接口字段缺失

### ！用户请求异常上涨！

Log Trace

Metrics

### 三板斧是否足够？

断点1： Metric无法关联，

依赖业务经验 断点2： Metric正常

业务Log缺失

### � 技术指标外，必须理解业务

![](image_57.png)

![](image_58.png)

![](image_59.png)

## 理解业务：建立业务上下文

### 代码是唯一真实的文档 GIT Log Trace

Metric

### sChange Event 如：某业务错误码语义、 开关变更的逻辑影响 Claude Agent SDK

### 单库任务平均耗时30分钟.. PI Coding Agent

单库任务平均耗时5分钟.. 换轻量库

新的效率瓶颈：多库关联分析（3-5个

### Repo）

链路服务多、SDK依赖复杂、一次排障涉及多个仓 库

5min \* （3 - 5）= 15min ～25min+

累计耗时依然无法满足实时分析需求 通过读取链路相关代码，建立业务理解 Coding Agent实时代码分析：

GIT GIT GIT GIT � 慢、累计耗时长

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

## 理解业务：建立业务上下文

### 低抽象导致的低效率

### 代码虽然真实，但是抽象层次极低 人也记不住每一行代码…

![](image_68.png)

![](image_69.png)

![](image_70.png)

## 理解业务：建立业务上下文

业务资产 1.业务语义标准库

### 2.指标拓扑图谱 Code value

（eg. 25667） 业务Label （eg. 用户未授权） 提取错误码、metrcs标注含义

Feature Flag

建立开关对接口、上下游关系业务影响

### 离线沉淀：通过coding agent生成关系

### 抽象 离线生成

在线生成 在线沉淀：无业务资产时自动生成SKILL

� PI Coding SDK

知识库 检索

Fallback 创建SKILL 生成技能

沉淀 GIT 分析 3.开关变更影响地图 GIT

### GIT GIT

GIT 业务代码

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

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

## 理解业务：总结

### 本质是消除人和AI间的Context代差

� � RD

Log Trace Metrics

� Agent 指标关系

### 评论量 关联 推荐下发量 关联 兜底触发量等；

代码逻辑 错误码28801表示"需升 级"；

### 开关A可能影响xx下游；

业务常识

大主播口播可能导致流量上涨； 中小学开学可能让请求下降

### 运维事件/外部事件

### 今天下游有压测/演练，流量上升；

故障注入可能导致错误率上升。 信息、信息、信息 Change Event

![](image_85.png)

![](image_86.png)

![](image_87.png)

![](image_88.png)

## 挑战二：如何对抗噪声

值班工程师时间分配

### 关键洞察：噪声占比 \> 75%，真正需要关注的告警不足 25%

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

## 对抗噪声：告警疲劳的危害

### 一个P2+case的复盘…

一个指标、不定时波动报警，值班RD接收后点击静默

### 快速偏离

15min后业务指标迅速偏离，无感

### 知

### 原因：该告警7天内报警次数超过15次，接麻了

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

## 对抗噪声：如果让Agent处理全部告警

快手主站告警事件总量月均2～3w（要求接手率的部分）

单次深度排查Token消耗 全量告警 � Agent � Tool ReAct循环 完整的Agentic推理一次消耗10w～100w Token

### 月均100亿+Token 年化数百万RMB

Claude sonnet模型计价

### 除成本不可控外、时间也无法保证 交互次数不可控

![](image_100.png)

![](image_101.png)

![](image_102.png)

## 对抗噪声：置信度评估

### 【入水口】接入归因的告警

告警置信度评估

归因排障推理

识别&过滤告警噪声

识别问题告警根因

识别头部告警、重复告警的模式规律，建立告警画像，作为Agent的"外部记忆"

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

## 对抗噪声：推理阶段的证据淹没

### 过滤误报噪声之后… 推理阶段仍然存在噪声...

告警置信度评估 归因排障推理 识别&过滤告警噪声

识别问题告警根因

【入水口】接入归因的告警

一些CASE： 指标A波动

服务刚好有GC， 但是不足以影响业务

当系统庞大到一定程度技术指标波动极其频繁。

� 误判

指标B波动 刚好发布高峰期， 时段内500+关联变 更 � 误判 指标C波动 下游扇出大有200+， 单服务抖动概率高 � 误判

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

## 对抗噪声：证据分级

层级越高，证据质量与可靠性越强。

### 因果性强证据 关联线索证据 灰色证据

循证 RCA 流程 (引入循证医学思想)

1\. 问题发生

定义问题，收集数据

2\. 证据检索 工具/ 知识库/案例检

索 3. 证据评估 可靠性与适用性分级 4. 根因分析 结合最佳证据与现场数据深度分析 指标拓扑DAG关联

直接因果推断

背景上下文 原始信号 告警触发（阈值告警）

用户反馈（工单客诉）

外部事件趋势（热点、节假日、天气） 单点观测证据 单一metrics/trace/log异常 工程师经验 多源融合证据 metrics/tracs跨源对齐 链路关联变更 服务直接变更

历史故障模式匹配 单服务技术指标异常

静态服务依赖关系 源码实锤

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

## 挑战三：如何衡量不确定性

### 生产级agentic系统共识

- 找good case超级容易，比如happy path 、cherry-pick例子；
- 彻底消除bad case极其困难，edge cases、silent error等问题层出不穷。

演示只管顺利的路径，生产90%是坏情况

### PS：bobng是XerpaAI CTO 相比程序的确定性 ——》 不确定性是AI常态

同一个问题输入，多次路径、结论可能不同

### 类似蝴蝶效应，状态空间的轻微扰动， 都会造成结果偏差

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

## 衡量不确定性：真实案例 —— 优化变负优化

A B 单实例问题

RPC可用性抖动 问题：单点抖动

### 优化：增加【维度分析工具】

B Pod AZ Region

维度分析

### 结果：整体准确度反而劣化 � Agent 访问量下降是单实例问题…. 送礼金额波动是单实例问题…. 搜索量下降是单实例问题…. 单实例问题发生频

率高，导致…. 引入经典异动分析算法

与传统软件的"确定性修复"不同：

你优化了1 个bad case，可能又引入了3 个新

### 的。

Agent开发的残酷真相

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

## 衡量不确定性：评价体系建立 —— Benchmark平台

到一定程度后、必须引入Benchmark。

### Benchmark是新meta "测试和评估是这里最难的问题"

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

## 衡量不确定性：评价体系建立 —— Benchmark平台

故障发生 Case收集阶段 智能归因

专家标注 加入评测 数据转储 评测Agent

效果对比 评测集设计，目标：覆盖真实问题空间 来源线上真实故障场景，经专家标注后沉淀入库

每个任务结构化包含：场景上下文、任务描述、依赖数

据、预期结果

评测结果评估，目标：衡量模型效果

构建自动化评分体系，通过有效线索进行量化评估。

核心指标 线索命中率 输出对比 预期效果评分 评测数据构造，目标：复现真实排障环境

"快照式ffi存储策略：只存储在推理过程中查询过的数据。

快手每天产生巨量监控数据，存在数据过期问题，只

存储包含下游链路执行数据 Case评测阶段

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

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

## 挑战四：对抗幻觉

### 提示词1（直接询问）

→ 结果几乎完全不准确 提示词2（工具约束）

→ 结果非常精准

这是中国时间（UTC+8）：2025-11-24 21:07:01

请帮我转换成时间戳

这是中国时间（UTC+8）：2025-11-24 21:07:01

请运行Python脚本帮我转换成时间戳 一个有趣的CASE PS：在claude opus4模型下

### 关键洞察：LLM是概率预测器，不擅长数值计算类任务

![](image_152.png)

![](image_153.png)

![](image_154.png)

## 对抗幻觉：用工程提高确定性

### 当确定性要求超过一定程度时，工程化封装Tool/Skill是更优解。

实际场景 —— 识别监控图片简单趋势 LLM识别 多模态识别：幻觉严重、依赖样式

时序数据识别：耗token、计算出错

孤立森林算法进行召回+通过k-sigma 算法及切片相似度过滤进行降噪

### 延迟缩短、Token消耗降低、确定性增强 传统机器学习算法

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

## 对抗幻觉：算子进化

特定算法 Eg：识别监控图谱趋势

标准化算子

Eg：监控图谱趋势算子 抽象封装

算子库

趋势识别 降噪 特征提取 画像计算 … … 自动化持续进化引擎

AutoResearch CodeAct

自动迭代最佳算子参 数、不同算法得分对比 自动识别可工程化算法，编 写和优化算子代码

真实数据 评估系统

通过算子提升确定性，构建Harness层持续迭代

### 接口标准化 可复用 参数可调节 强确定性

![](image_161.png)

![](image_162.png)

![](image_163.png)

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

![](image_169.png)

![](image_170.png)

![](image_171.png)

## 核心机制和架构设计

### 一些Agent的设计思考&落地形式

![](image_172.png)

![](image_173.png)

![](image_174.png)

![](image_175.png)

![](image_176.png)

## 演进的路径

### AI+归因的发展路线

### Rule Base

### 根据对业务的理解，将处理流程

编排成代码step by step运行 纯规则驱动 if else

### SOP +Prompt

本质上是将if else用自然语言描

### 述了一遍，让AI按步骤执行

通过Prompt编排SOP AI Workflow

通过Workflow编排流程、提取公 共能力到MCP中提升扩展性

Workflow + MCP

### AI Agent

给定Tool、Skill、CLI让Agent自 主决定何时继续何时停止 完全Agentic自主化

![](image_177.png)

![](image_178.png)

## 从Workflow演进到Agent，一定更优吗？

### 大部分场确景定W性orWkfolorkwf可low以以更低成本 优势 (Pros) · 稳定可控，执行结果具有高度确定性

- 逻辑白盒化，易于排查、回溯和调试

局限 (Cons) · 严重依赖预设 SOP，步骤缺乏灵活性

- 仅能覆盖有限且可枚举的已知故障场景
- 维护成本随场景增加呈指数级上升

### AI Agent

### 优势 (Pros) · 具备自主规划能力，动态决策排障步骤

- 擅长处理发散、跨系统的复杂不完全信息 挑战 (Challenges) · 大模型存在表现不稳或产生"幻觉"的风险
- 极度依赖完善的工程约束与多维评测保障
- 工具无限膨胀时容易导致推理能力下降

### Agent不是"更智能"的代名词，而是"更灵活"的代价

对于跨系统传播、多信号并发、根因高度不确定的开放性问题，无法简单地被静态 SOP 所覆盖，这正是引入 AI Agent 的 核心价值所在 确定性↑ 延迟↑ Token↑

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

## 告警分层治理思路

Agent处理（深度推理） 场景：核心指标突变、可用性下降 目标：加速归因 Workflow处理（浅层归因 ）

场景：特定系统告警、单点异常 目标：快速归因 / 自动处置 告警抑制、降无效投入

场景：日常抖动、节假日波动 告警噪音 目标：源头降噪（智能告警、策略治理）

简单问题 复杂问题

### Workflow快思考 + Agent慢思考

![](image_189.png)

![](image_190.png)

## 快思考 —— 确定性Workflow

### 针对系统类告警：

比如Redis可用性降低、连接数量波动，JAVA异常等问 题往往有固定的排查SOP、可枚举的排查步骤。 确定性高： Step By Step的排查流程可以明确步骤，只需要制定精

准的排查流程往往就可能快速取得效果。 快速出结论： Workflow中和LLM交互次数是可控的，可以保证在告

警发出同时也完成归因分析。 Workflow = 确定可控

![](image_191.png)

![](image_192.png)

![](image_193.png)

## 慢思考 —— MultiAgent架构

SubAgent领域封装

长任务异步执行 Agent Team通信

类似服务领域拆分，将同领

域Tool封装成SubAgent。 比如涉及到要代码分析的，

需加快复杂问题排查速度、

避免排查阻塞。

缩短排查路径，避免反复确 认。但管理难度增大，需防 止上下文污染。

![](image_194.png)

![](image_195.png)

![](image_196.png)

![](image_197.png)

![](image_198.png)

![](image_199.png)

## Agent自进化 —— 自动构建案例集

### 如何低运维成本保证效果？ Agent自动构建案例集/经验库

让模型在当前工具集的条件下进行自我探索，用这种机制将good case的推理路径积累起来。 （积累的few-shot路径，后续同样可以用于RL）

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

## Agent记忆 —— 信息组织

ALERT xx可用性下跌

RCA Agent Agent Memory

### 业务经验fact

告警画像信息 初始化Context

离线业务资产

推理/思考

工具调用 react agentic search Hook记录、采集

触发归因

RD录入

推理结论 纳入Benchmark 筛选/评估 过程few-shot

关键发现总结 memory save

case save

memory task

### 整理/合并

### 告警策略维度 服务维度

全局维度 RD脑中的经验-业务事实

告警统计数据-历史洞察 Agent历史推理-过往记录 "单实例问题很难引发业务指标的波动", "送礼请求突增可能和大主播口播、直播间送

礼弹窗有关",

xx告警具有周期性，每天凌晨1点偏离30%。

xx告警虽然维持一定的告警频率，但本次告

警偏离幅度明显超过历史均值。

语义匹配，发现过往曾经推断过x次类似线 索的case，推断原因为xx。 长期业务记忆 场景化SKILL 总结/沉淀 cc task 构建 git

![](image_204.png)

![](image_205.png)

![](image_206.png)

![](image_207.png)

![](image_208.png)

![](image_209.png)

![](image_210.png)

![](image_211.png)

![](image_212.png)

![](image_213.png)

## 产品交互 —— OpenClaw带来的启示

### 从Claude Code到Open Claw，增量是什么？

![](image_214.png)

![](image_215.png)

![](image_216.png)

![](image_217.png)

![](image_218.png)

## 产品交互 —— 从ChatBot到AI Native

### 从人触发的ChatBot模式，走向AI自主驱动的AI Native模式

终态：自动接管并驱动实现"问题感知-\>归因排障-\>协同处

置-\>处置建议/分级自动处置-\>经验沉淀(自学习)"自闭环。 以Chatbot的产品形式对外提供能力。 面向的场景包括"排障" 、 "巡检"等。 用户在对话框内提问，Agent推理给出完整分析报 告。 � � RD � Agent 输入问题 自动拉群 实时推送

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

![](image_224.png)

## 落地成果 —— 核心指标运营

### 结果指标 过程指标

缩短故障MTTR

(真正形成的故障样本集过 少，可能面临较大波动和 不确定性。 需要结合过程 指标收益综合评估)

· 有效线索率

· 归因准确率

· 归因时长

整体准确率80%+，推理准确率60%+（含线索）

![](image_225.png)

![](image_226.png)

![](image_227.png)

## 经验沉淀 —— 踩坑和认知

## 1

### LLM层频繁失败

### 调用不稳定，业务层必须建立Failover机制，确

保服务可用性。 2 API 接口不匹配 不同LLM切换后，参数结构与返回格式差异导 致API层兼容性问题。 3 模型性能差异 实验结论表明，不同模型在同一任务上的推理能 力与耗时存在显著差距。

## 4

### 数据缺失处理

当上下文缺失时，需设计降级策略或主动追问机制， 而非产生幻觉。 5 重试 vs 立即失败 警惕Agentffi钻牛角尖ffi，如遇到错误服务名，避免自 作主张修改导致数据失真，应适时Fail Fast。 本质是软件工程 拥抱不确定性

Agent 应用开发回归本质仍是软件工程。核心在于构建健壮的错误处 理、故障预防及容错能力体系。 分布式系统本身即在对抗环境不确定性，而 AI 将进一步放大这种不确定 性，系统设计需从ffi确定性交付ffi转向ffi概率性容错ffi。

![](image_228.png)

![](image_229.png)

![](image_230.png)

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

![](image_237.png)

![](image_238.png)

![](image_239.png)

![](image_240.png)

## 总结和展望

![](image_241.png)

![](image_242.png)

![](image_243.png)

![](image_244.png)

![](image_245.png)

## 从面向人到面向Agent

### "拿着旧地图，找不到新大陆"

### �� 面向人（现状） 1 上下文有限

**只能处理高度抽象、结构化数据。对应着目前的监控曲线、告警规**

则要足够简单。 2 高度分工 造成经验孤岛。现代软件工程高度分工，人只了解领域内知识，跨 领域沟通成本高。 3 信息即权利 �� 面向Agent（新范式）

## 1 可处理无限的更复杂数据

能够直接消费多模态、多源异构数据，不仅仅局限于简单的指标和 日志。 2 上下文同步成本更低 共享记忆机制，链式推理无需人工中转，打破知识孤岛。

## 3 透明即效率

Agent取代协调功能，自动获取信息、识别关键服务、生成排查方向。 权限隔离和分散的平台信息造成的信息孤岛：谁掌握更多信息，谁 就掌握主动权。

![](image_246.png)

![](image_247.png)

![](image_248.png)

![](image_249.png)

![](image_250.png)

![](image_251.png)

## 核心沉淀

### "Agent发展非常快，很多两个月前的结论就已过时。我们能积累下来什么？"

可复用的（稳定层） 问题域业务资产

可观测性领域知识与专家经验沉淀

Eval评价体系

完备的测试、评估与体系、故障标注库 结构化案例集 历史经过验证、归因推断成功的过程记录 人机协作模式

### 明确何时交给人、何时交给Agent

容易被颠覆的（易变层） 具体框架与工具选型 LangChain / Spring AI / AutoGPT 等快速迭代工具

协议与规范 随着SKILL和CLI的流行，MCP 逐渐被抛弃 Prompt描述

随业务迭代、模型能力提升而变化的提示词工程 模型选型 基座模型能力的快速更迭

![](image_252.png)

![](image_253.png)

![](image_254.png)

![](image_255.png)

![](image_256.png)

![](image_257.png)

![](image_258.png)

![](image_259.png)

![](image_260.png)

![](image_261.png)

![](image_262.png)

![](image_263.png)

![](image_264.png)

## 未来演进

### 向更加 AI Native自主化、AI自进化 的方向演进 关键挑战 可解释性 | 安全边界 | 人机信任建立

### 1 辅助决策 人工主导

AI提供建议与洞察，辅助人进行可观测数 据的智能分析。 角色：AI作为副驾驶 (Copilot) 2 自主执行 Agent执行，人审批 Agent自主执行告警分析、根因定位、自

动修复，人负责关键节点的审批与监督。 角色：AI作为代理人 (Agent)

3 自我进化 AI自主闭环 AI自主优化自身的观测策略、告警规则和 修复手段，持续学习进化，无需人工干预。

角色：AI作为自主系统 (Autonomous)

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

# THANKS

### 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_281.png)

![](image_282.png)

![](image_283.png)

![](image_284.png)

![](image_285.png)

![](image_286.png)
