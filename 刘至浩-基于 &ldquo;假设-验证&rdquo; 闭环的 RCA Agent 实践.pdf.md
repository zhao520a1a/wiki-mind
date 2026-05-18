<!-- Auto-extracted by KBase Mind from: 刘至浩-基于 &ldquo;假设-验证&rdquo; 闭环的 RCA Agent 实践.pdf | 13617 chars -->

### 基于"假设-验证"闭环的 RCA Agent 实践

### 刘至浩

趣丸科技 高级平台研发工程师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

目录

01 02 03

## 04

困境与挑战

设计与实践

## 案例展示

思考与总结

## 05 未来展望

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

## 困境与挑战

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

### 需求背景

![](image_25.png)

![](image_26.png)

![](image_27.png)

### 理想的样子

坚持"没证据就不乱说"，用证据说话。 严谨可靠 通过持续的系统反馈闭环，不断沉淀总 结、自我进化，像"老司机"。 自我进化

拒绝无效拉扯，目标是一次交互出结论， 不让用户陪着 AI 做填空题 。 结果导向 比"人"快，多方向思考与验证 。 快速排查 RCA根因分析

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

### 现实的样子

容易幻觉，结果不稳定 排障时会"脑补"出看似合理实则完全错误的根因结论。 经验工程化 专家经验难提取，多轮后导致模型逻辑"失焦"。 工具和系统集成麻烦 返回数据二次加工，工具集相互影响，跨团队协作与工具对齐成本高。 长链路时很脆弱 一旦步骤变多、任务变复杂，成功率会明显下降，长链路自主执行尤其脆弱。 生产很难跑"稳"

### ，用户很难"买单"

![](image_33.png)

![](image_34.png)

### Agent 层面

一旦 Observation 带了噪声，整个 Plan 就会很容易跑偏。

Thought Action Observation

- Context 中 Prompt "打架"
- 2-3轮后，成功率骤减
- 低效信息噪音多
- 优化难，常常要追踪"模型 输出 + 工具调用 + 重试 + 上下文变化" 在根因定位场景下

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

### 工具缺陷

Agent 往往面临"心有余而力不足"

- Schema 过于繁琐
- 观测数据的高维与冗余导 致响应体（Payload）通 胀，极易触碰 LLM 的上

下文窗口极限 "可观测"对AI不友 好

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

### 资源层面

- 变更中、干预中
- 业务周期性噪声
- 导致 Agent 提前结束 服务亚健康状态

每个资源有其"画像"，多轮分析后会导致Agent "水土不服"

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

### 用户层面

"并行排查，提升效率。" "没有证据支撑的结论，比没有结论更可怕。"

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

## 设计与实践

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

| Agent 实践 |  |  |
| --- | --- | --- |
| ReAct | Plan-and-Execute | Multi-Agent |
| • 容易在长任务中产生“幻觉” |  |  |
| 或死循环。 | • 初始计划如果出错可能导致 | • 多轮会有噪音。 |
|  | 全盘失败。 | • 智能体间通信与协调成本高昂。 |
| • Token 消耗随步骤增加而剧 |  |  |
| 增。 | • 需要复杂的重计划机制。 | • “责任推诿”，调试难度大。 |
| • 缺乏全局观。 | • 整体响应速度慢。 | • 适合边界明确，协商推理场景。 |
| • 简单、交互性强、具有动态 | • 步骤相对固定的复杂任务 |  |
| 适应性。 | （如数据分析、报告生成）。 |  |

![](image_62.png)

![](image_63.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

### Hypothesis Agent

![](image_69.png)

![](image_70.png)

![](image_71.png)

### Verification Agent Prompting

https://arxiv.org/abs/2405.067 07 Text 1 � 事实： 磁盘已满。 � 规则： 磁盘满属于"严重故障"。所有"严重故障"都会触发报警。

❓ 问题： 当前是否触发报警？ � 答案： 正确 (True) （逻辑闭环） Text 2 � 事实： 内存升高。 � 规则： 磁盘满属于"严重故障"。所有"严重故障"都会触发报警。

❓ 问题： 当前是否触发报警？

� 答案： 未知 (Unknown) （逻辑缺失）

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

### Verification Agent Prompting

标准 (Standard Prompting)

Model Input (示例 Prompt)：

Q: 根据 Text 1～N，判断结论'正在报警'是否正确？

A: 结论是 正确 (True)。

Q: 根据 Text 2，判断结论'正在报警'是否正确？ 思维链 (Chain-of-Thought Prompting)

Model Input (线性推导 Prompt)：

Q: 根据 Text 1～N，判断结论'正在报警'是否正

确？ A: 从'磁盘已满'开始，由于这是'核心故障'，

而核心故障必报警。所以结论是 True。

Q: 根据 Text 2，判断结论'正在报警'是否正确？ 假设检验 (Hypothesis Testing

Prompting)

Model Input (双向验证 Prompt)： Q: 根据 Text 1～N，判断结论'正在报警'是否正

确？ A: 首先假设结论为真：为了满足报警，需满足核心故 障，即磁盘已满。事实确实如此。所以为 True。

Q: 根据 Text 2，判断结论'正在报警'是否正确？ } N } } N N

A: 从'内存升高'开始。内存高说明系统压力大，这属于'核心故

障'。根据规则，核心故障必报警。所以结论是 正确 (True)。 ❌

Input "通过思路去证明 True"，导致模型私自断言了"内存高 = 核心故 障"。 A: 结论是 正确 (True)。 ❌

模型有时会直接凭直觉联想（内存高 -\> 报警）。 A: 首先假设结论为真（正在报警）：规则要求必须满足'磁盘已

满'。但事实是'内存升高'，没提磁盘。无法证实。

接着假设结论为假（没有报警）：这需要证明不满足核心故障。但规

则没定义'内存升高'是否属于非核心故障。无法证伪。

结论：未知 (Unknown)。 ✅

Input 里的"假设检验"范式强制模型在推导 Text 2 时去寻找必要条件，从而

发现了证据链缺失。 AI 的"脑补"比"不知道"更危险；不需要一个'猜对'的 AI，而需要一个

'没证据就不乱说'的严谨专家。

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

### Verification Agent Tools

图片比文字更直观，让结果更有说服力

工具过滤+命名+工件

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

### Hypothesis-Verification Loop

当所有叶子节点均被证伪，或推理达到设定层级 -\> 收敛总结

## DAG

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

### Context Engineering

模型容易过早终止推理（着急收尾），压缩会导致遗漏 关键细节与排障重点。

当一个 Context Window 同时承担'假设'与'验证'任 务时（既当裁判又当运动员），产生证实偏差（结果偏乐 观）。

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

### Context Engineering

验证时新开单独的上下 文窗口，每一次都是 "单独提问"。假设 时，动态把根到该节点 路径注入上下文。

![](image_94.png)

![](image_95.png)

![](image_96.png)

### SubAgent + Feedback

通过用户的反馈，形 成固定的SOP，提升 排查速度。

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

### Memory

1 bits.md 定义诊断套路、过滤已知噪声、约束执行作用域；确保

Agent 在统一标准下一致性、安全的自动化操作。 Monitor Runbook 2 随告警同步推送，内置故障上下文与标准处置步骤;消除信息

差，指导 On-call 工程师快速进入现场并按 SOP 止损。 Memories 3 将人工核实的 RCA（根因）选择性回填至监控器记忆列表;

实现"历史排障经验"资产化，确保同类告警触发时知识的 精准召回。 Datadog Bits AI SRE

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

### Memory

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

思维链 CoT risk-platform-backend- svc 微服务 QPS 瞬时跌幅达 50% 假设（互斥假设） 1 输入 (Input)： H1-H4假设 + 知识库Knowledge + 故障历史。 输出 (Output)： H1：upstream_req_count 流量同步下降 \> 40% 则假设成立。 H2：istio_503_count 503 突增则假设成立。 H3：pod_restart_reason 历史记录含有 OOMKilled 则假设成 立。H4：ck_write_latency 延迟超过 2s 且队列积压则假设成立。 生成验证准则 2 输入 (Input)： 第二步生成的具体查询动作（PromQL / SQL）。 输出 (Output)： 原始事实证据快照。 证据 A： upstream_req_count 为 12k/s，曲线平稳（波动 \< 2%）。 证据 B： istio_503_count 全链路计数为 0。 证据 C： 检测到 2 次 OOMKilled 事件，发生在故障时刻。 证据 D： ch_write_p99 为 200ms（处于正常 Baseline）。 事实取证 3 结果判定 输入 (Input)： 第二步的判定准则 + 第三步的事实证据。 判定逻辑 (Logic Check)： ❌ H1判定失败： 证据 A 与准则冲突（流量未下降）。 ❓ H2判定未知： 证据 B 与准则冲突（无熔断标志）。 ✅ H3判定成功：证据 C 与准则完美匹配。 ❌ H4判定失败： 证据 D 显示数据库响应正常。 4 输入现象： risk-server 告警 - QPS 环比下跌 50%。 输出互斥假设： H1：流量上游故障（外部因素）。 H2：内部熔断机制触发（自保因素）。 H3：节点发生 OOM 重启（资源因素）。 H4：数据库写入延迟引发反压（依赖因素）。

![](image_116.png)

![](image_117.png)

![](image_118.png)

### Benchmark

测试输出质量。无论内部实现如何，

均有效。 最终响应评估（黑盒）

验证代理是否使用了正确的工具序列。 轨迹评估

过程的可控性远比结果的偶然正确重要。

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

### 如何用起来

带着具体问题去寻找答案，进而形成固定解法

![](image_124.png)

![](image_125.png)

![](image_126.png)

## 案例展示

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

### 实践案例

![](image_132.png)

![](image_133.png)

![](image_134.png)

### 实践案例

![](image_135.png)

![](image_136.png)

![](image_137.png)

### 实践案例

![](image_138.png)

![](image_139.png)

![](image_140.png)

### 实践案例

![](image_141.png)

![](image_142.png)

![](image_143.png)

### 实践案例

![](image_144.png)

![](image_145.png)

![](image_146.png)

### 实践案例

![](image_147.png)

![](image_148.png)

![](image_149.png)

### 实践案例

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

## 思考与总结

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

### Agent 演进

![](image_160.png)

![](image_161.png)

![](image_162.png)

### AI Agent：标准化运维的加速器

Agentic AI

## AI Agent

自主决策和问题解决能力。

模型能力、上下文工程、知识库、 记忆、MCP、Skills ...... 反思 AI 局限性并回归工程本质 数据关联体系、可观测（Metrics, Logs, Traces）体系、运维标准化。

![](image_163.png)

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

## 未来展望

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

![](image_173.png)

### 自主决策执行

权限、安全、受控执行、回滚

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

### 根因定位层级

L1: 感知层 确认出事了。 识别异常现象

（Symptom），过滤噪声。 数据 -\> 异常判定

L2: 定位层

确认是谁出的事。 在拓扑中锁定

故障点（如具体微服务、DB 实

例）。 异常 -\> 故障传播路径 L3: 溯源层

确认为什么出事。 挖掘深度原因 （如代码 Bug、配置变更、告警

阈值是否合理）。 故障点 -\> 逻辑根因 L4: 决策层 (Action) 归类，确认怎么解决并验证。 给 出止损动作并监控恢复情况。 根因 -\> 闭环动作

AI 应该是解决"为什么"的问题

![](image_178.png)

![](image_179.png)

![](image_180.png)

### Agent-Native

引用： https://x.com/sandro_vol/status/1993727421867294756

"AI First" 系统应优先考虑对 Agent 友好

过去监控是给人看的，未来监控要给 Agent "看"（提供语义接口 Semantic API）。 "可观测性的语义化" 当你的

logging/tracing/metrics/events 能让 Agent 读起来毫无阻力时，真正的智能运 维才会到来。

![](image_181.png)

![](image_182.png)

![](image_183.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_184.png)

![](image_185.png)

![](image_186.png)

![](image_187.png)

![](image_188.png)
