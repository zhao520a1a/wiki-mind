<!-- Auto-extracted by KBase Mind from: 刘杨-让推理引擎可被&ldquo;看见&rdquo;：大模型推理端到端 Token 级可观测工程实践.pdf | 19009 chars -->

## 让推理引擎可被"看见"

### 大模型推理端到端Token级可观测工程实践

蚂蚁集团可观测架构师 刘杨

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

![](image_5.png)

### 目录 01 02 03 04 06

05 推理全链路可观测体系

传统Trace的局限 Token为中心的可观测方案

经典案例 社区贡献与展望

QA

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

![](image_20.png)

![](image_21.png)

![](image_22.png)

# 推理全链路可观测体系

![](image_23.png)

![](image_24.png)

![](image_25.png)

### 总览

### 以推理为核心的统一观测解决方案

推理云服务 推理云核心组件全覆盖

AI应用 多语言跨协议端到端链路追踪

![](image_26.png)

![](image_27.png)

### 推理云服务：混合云架构 · 核心组件覆盖

蚂蚁主站

Metrics Logs Traces AntCollector (DaemonSet)

蚂蚁主站

DataGW 清洗 · 转换 · 聚合 CeresDB/SLS等 推理核心组件监控覆盖

网关/模型服务层

AIGW ModelService

引擎层（多种部署架构）

单机 PD分离 基础设施层 存储/KV Pool 云网络组件

通算CPU系统指标 智算XPU系统指标

蚂蚁其他站点

Metrics Logs Traces AntCollector (DaemonSet)

推理混合云架构 otlp otlp

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

### 推理云服务：标准化-统一口径 · 消除孤岛

统计/链路指标标准化 — 核心性能指标

## TTFT

Time to First Token 首 Token 延迟 用户等待体验核心指标 覆盖排队 + Prefill 计算 P99 TPOT Time Per Output Token 单 Token 生成时间

流式输出流畅度指标

Decode + KV Cache 效率 AVG E2E End-to-End Latency

端到端时延 全链路服务质量指标 网络 + 排队 + 推理全覆盖 SLA 严格成功率 — 超越 HTTP 200

非严格成功的异常类型： RequestError 请求失败 EmptyOutput 模型输出为空

ErrorCode\>80% 乱码超阈值

Repeat\>80% 重复超阈值

TTFT/TPOT 延迟超阈值

规范统一收益 — 打破数据孤 岛 统计&链路指标规范 精准 FO 支 撑标准化指标为引擎实例/AIGW 节点故障自愈提供决策依

据 弹性扩缩容 基于排队数/TPOT 等弹性策略，实现资源按需使用

统一监控大盘 SRE 与业务方共享同一视角，全平台横向对比

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

### AI应用：端到端分布式追踪

Client Ap

SOFApTrac er AIG OWTLP Engine OTLP SOFA→OTel 协议映射 OTel 原生链路 request_id 精准关联 解决问题

单 TraceId 关联多笔推理请求时的精准定位

AIGW 生成全局唯一 ID

下游组件日志 + Span 统一透传 监控指标 ↔ 链路详情一键跳转 打通指标 → 明细 → Trace 完整闭环 异构协议串联 解决问题 SOFATracer 与 OpenTelemetry 两种协议 Span 串联

SOFA-TraceId → Parent-TraceId SOFA-RpcId → Parent-RpcId 映射 查询时自动扫描跨协议关联

双向可追溯 · 语义一致性保障 多语言接入 接入策略 日志转 Span + 原生 OTLP 并行，按场景选择 Java SOFATracer 日志 → AntCollector → Span Go 原生 OTLP

Python 原生OTLP 渐进式 OTel 覆盖 · 最终全链路统一 SOFATrac er 端到端推理链路

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

## 产品效果：指标下探Trace，快速定界

## 6 / 33 AIGW视角推理服务统计指

### 标

单Trace链路

引擎黑洞？

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

# Token生产不可见

### 传统Trace的局限

![](image_49.png)

![](image_50.png)

![](image_51.png)

## 大模型推理的核心体验指标

### T1 TTFT

### Time To First Token 首字响应时间

用户等多久看到第一个字输出 Tn TPOT Time Per Output Token 每Token平均输出时间

后续字输出快不快，有无卡顿

Acc 精度指标 Accuracy Metrics 回答好不好 答非所问/乱码/复读等异常 \! 核心论点 Key Insight 衡量大模型服务 性能看Token速度，质量看 Token分布与选择

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

## 性能异常：请求变慢，慢在哪

### 引擎黑盒

传统Trace到请求粒度截止，而回复是由Token构成， 逐次吐出来 并发干扰不可见

不知道本请求被谁阻塞、怎么阻塞，大请求对小请求的 拖累完全不透明 关键拆解：慢在哪些Token 其他请求的干扰

性能问题的难点

![](image_58.png)

![](image_59.png)

![](image_60.png)

## 精度难题：答非所问、乱码、复读

### 为什么精度问题难排查？

随机性导致不可复现 同一Prompt，两次调用可能结果迥异，无法稳定复现

错误从某Token蔓延

一旦某Token出错，后续Token受其影响，像多米诺效应

采样参数是黑手 Temperature过高→乱码，过低→复读；错误参数隐匿其中

BOS等特殊Token不显示 特殊Token在网关/引擎日志里面不显示

关键需求：每个Token的概率分布是怎样的

![](image_61.png)

![](image_62.png)

![](image_63.png)

## 归根结底是 Token生产的问题

### 性能异常 某些Token生产耗时过长

精度异常 某个Token被错误选中 并发退化 Token粒度上相互争抢

## 以Token为中心的引擎可观测

![](image_64.png)

## 我们的愿景

# 打造一款ffi显微镜"

### 下探到Token粒度，透视引擎内部的每一个细节

## 让延迟与精度问题无处遁形

![](image_65.png)

# Token为中心可观测方案

![](image_66.png)

![](image_67.png)

![](image_68.png)

## 核心技术挑战

## 1

### 恰当的数据采集

### ▸ 深入理解引擎调度逻辑，结合业务

场景精选关键数据

▸ 粒度太粗无法定位Token级问题； 太细则存储与性能开销爆炸 ▸ 需精准平衡数据粒度与采集成本， 有效刻画影响性能的关键因素 2 复杂异构环境适配 ▸ 三大引擎/三种AI硬件/多种部署架

构/复杂并行与多样调度策略 ▸ 必须深入理解AI Infra各层细节， 逐一适配采集逻辑 ▸ 最终输出统一标准的可观测数据 3 低性能开销要求 ▸ 硬件昂贵，不能影响吞吐，也不能

影响TTFT/TPOT等体验指标 ▸ 生产问题难以线下复现，必须实时 在线大规模采集 ▸ 为还原请求间相互干扰，不能做采 样，需全量采集

核心矛盾：既要深入引擎内部获取Token级精细数据，又要在复杂异构环境中保持极致低开销的实时在线全量采集

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

## 恰当的数据采集：推理引擎迭代循环

1 选取请求，组成批次

从等待队列中挑选请求，组成本次迭代的batch

2 批量执行处理

GPU上执行一次forward

3 每个请求生成一个Token

Sampler从logits中采样，输出一个Token 4

进入下一迭代，循环往复

回到步骤1，直到所有请求完成生成

核心挑战 每次迭代的batch组成不同，请求间干扰模式不同，定位极难

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

## 恰当的数据采集：在粒度与开销之间精准平衡

请求级 (Request) ← 传统Trace已支持

Token级 (Token) ← 我们采集到这里

阶段级 (Phase: 预处理/排队/KVCache/模型forward) ← 我们采集到这里

层级 (Layer: Attention / MLP / MOE) (不采集)

Kernel级 (CUDA Kernel) (不采集)

太粗（仅请求级） 无法回答Token级问题，精度问题/并发干

扰无从排查 太细（到Kernel级） 存储开销爆炸，在线采集不现实，影响推理 性能 我们的选择 仅采集Token粒度及其子阶段数据

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

### 恰当的数据采集：Token粒度性能关键数据

分类 指标 口径 解决什么问题

Token 维度进迭代时刻 请求被调度到引擎迭代的时间 定位调度延迟

出迭代时刻 引擎完成迭代计算，吐出Token的时间 定位计算延迟

Token执行耗时 出迭代时刻 - 进迭代时刻 真正在迭代里的执行耗时

Token调度时延 当前Token进迭代 - 上个Token出迭代 捕获Decode被Prefill中断等场景

Token总耗时 当前Token出迭代 - 上个Token出迭代 用户实际感知的Token产出耗时

执行批 维度 并发请求数 迭代执行批的请求数 粗略刻画迭代负载

并发Token总数 迭代执行批Token数目 精确刻画算力/显存带宽需求

![](image_87.png)

![](image_88.png)

## 异构挑战：多硬件 × 多引擎 × 多部署架构

应用层 灵光 · 阿福 · 码小财

网关与模型服务 AIGW -\> ModelService

模型实例 — 异构架构 单机实例 → 多机实例(PD不分离) → PD分离实例 → PD大EP实例 Conductor调度 · 专家并行EPLB · mP/nD分离

模型执行 — 异构引擎 sglang · TensorRT-LLM · vllm-ascend · vllm 异构硬件资源

GPU/HPU/XPU/CPU · 内存/显存/SSD · 显卡间带宽 · 网卡通信带宽

可观测性必须跨引擎、跨硬件、跨部署模式统一

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

## 低性能开销：技术方案选择

无侵入探针方案（未选） ❌ 无法获取引擎内部Token粒度上下文 ❌ 引擎迭代快，Hook函数签名可能变化，维护成本较高 ❌ 性能不占优势，友商实践百分点开销

侵入式直接埋点（我们的选择） ✅ 直接获取引擎内部丰富上下文 ✅ Token粒度精确数据 ✅ 同步维护引擎代码，稳定可靠

黄色部分为埋点组件，核心执行层基本无侵入，埋点主要集中在API/调度层，最大限度减少性能影响

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

## 低性能开销：极致优化-千分点损失

挑战：768高并发压测下，开启Token粒度可观测后TTFT增长10%+ 对于推理服务，10%的TTFT增长意味着用户体验的明显下降 — 这是不可接受的

四大优化策略

1 埋点逻辑上移 大部分处理放到上层API/调度层，而非引擎核心执行层 避免在热路径上增加计算开销 2 单请求单Trace节点上报 Token粒度数据作为属性附着到请求Trace节点 避免大量Trace节点上报开销，产品侧后置还原

3 高性能序列化 + 批量操作 + 复用 json → orjson 替换，数组批量追加避免反复生成新数组 复用引擎已转换好的detokenize数据 4 异步批量上报 + 完成时上报 Trace上报批量异步执行，不影响主流程 只在请求完成时上报，利用推理服务低QPS特点

TTFT/TPOT千分点损失，吞吐等成本指标无损

生产级大规模运行 推全可观测Trace功能，覆盖vllm-ascend / sglang / TRT公共服务 大规模实时在线采集，无因可观测功能导致的任何故障及性能问题

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

## 产品方案：引擎显微镜-广角镜 VS 高倍镜

### � 引擎并发剖析（广角镜头）

多轨道瀑布图，清晰呈现引擎所有请求的并发、竞争和协 作关系，快速识别资源冲突与性能瓶颈。 � 引擎Token分析（高倍镜）

切换到单个请求角度，观察单Token生成耗时，可视化候 选词概率分布，精准定位延迟与精度根源。

业界首个覆盖多引擎、Token级的深度可观测Trace产品，领先业界，独此一家

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

## 产品方案-Token分析：拆解每个Token耗时

### 核心功能

⏱ Token执行耗时

每个Token的执行耗时、调度延迟精确到毫秒级 � 核心指标 输入/输出/排队/TTFT/TPOT/KVCache传输/预处理

等核心指标

� Token执行所在批负载

Token生产所在批的负载情况

关键拆解：拆解到Token，让性能问题定位不盲目

![](image_113.png)

![](image_114.png)

![](image_115.png)

## 产品方案-选词分析：透视每一个Token背后的模型决策

### 能看到什么？

当前被选中的Token 及其在候选词中的排名

Top-K候选词概率分布 展示前N个候选词的概率值和Token ID

采样参数展示 Temperature / Top-P / Repetition-Penalty 等

洞察：模型问题还是采样参数的不合理

![](image_116.png)

![](image_117.png)

![](image_118.png)

## 产品方案-并发瀑布图：可视化多请求并发

亮蓝色-\>Prefill

橙色-\>Decode ▸ 多轨道瀑布图 每条轨道代表一台机器，色块展示请求执行全过程 ▸ 慢请求条件筛选

### 可按TTFT/TPOT/输入Token数等条件高亮慢请求

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

# 真实线上例子

### 经典案例

![](image_124.png)

![](image_125.png)

![](image_126.png)

### 案例1: TPOT破线

sglang引擎 · 非PD分离 TPOT 54.77ms 破线 Token\#125 调度耗时 6816ms 用户感知耗时 6.85s

发现异常：单个Token用户感知耗时高达6.8秒→ 转到并发视角寻找根因

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

### 根因：Decode被新请求的Prefill中断

请求2的Decode被请求1的Prefill中断 非PD分离下Prefill优先级高于Decode 方案：启用PD分离 / 调整调度优先级

并发瀑布图揭示的根因

请求1 Prefill（大请求，占用全部计算资源）

请求2 被中断等待 6816ms Decode恢复

→

大请求Prefill抢占 → Decode被挂起 用户感知到的6.85s中6.8s在等待调度

![](image_135.png)

![](image_136.png)

### 案例2：答非所问

用户投诉：问的是医疗问题，模型回复了leetcode解题答案

传统手段难点

EOS/BOS在日志和网关中显示为"" 没有Token分析，根本无法发现这个关键信号

![](image_137.png)

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

### 深入：P节点为什么吐出EOS

缓解手段：控制采样参数，尽量选择概率靠前的候选Token。

模型问题 EOS概率高达10%，后续也确认是模型badcase

不低的发生概率 大概10%的发生概率 现象 选中了第四位Token，不是前三

![](image_143.png)

![](image_144.png)

![](image_145.png)

### 案例3：小请求TTFT破线

输入Token 700+ TTFT 7s+ 首Token调度等待 2.25s 调度后执行耗时 4.88s（正常应\<500ms）

发现异常：最后一次prefill所在执行批总共3224 tokens，耗时却高达4.88秒！

怀疑：虽然只有700个token，但是可能chunked prefill执行了两次。

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

### 并发瀑布图：9.6万Token长请求独占引擎

长请求96564 token，独占5次Prefill 其他请求全部在等待调度 大请求结束后问题自动恢复

庖丁解牛：Prefill打包机制导致TTFT膨胀 先验知识：引擎每次Prefill最多执行 16384 个token 长请求5 (96564) Prefill\#1 Prefill\#2 ...\#3\#4\#5 Prefill\#6(14644+其他) Prefill\#7 异常请求4 (700+) 等待调度 2.25s 在\#6中被打包执行 -\> 4.54s 在\#7继续 -\> 336ms Prefill\#6打包多请求拉满16384 token → 耗时4540ms；Prefill\#7仅336ms 异常请求在\#6 + \#7两次执行，总计 (4540 + 336) = 4876ms 结论：等待2.25s + 被大batch打包执行4.88s = TTFT 7s+

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

### 三个案例，三种典型根因

Case 1 性能问题：TPOT破线

现象 Token\#125调度耗时6816ms 用户感知6.85s vs TPOT 54ms 根因

非PD分离架构下 大请求Prefill抢占Decode 方案 启用PD分离架构 定位工具 Token分析 + 并发瀑布图 Case 2 精度异常：答非所问 现象 医疗问题回复leetcode答案 日志和网关中看不到异常

根因 首Token为BOS(begin_of_sentence) 方案 修复PD流水线EOS处理逻辑 定位工具 Token分析 + 选词概率分布 Case 3 性能难题：TTFT异常 现象 700 token请求TTFT 7s+ 调度2.25s + 执行4.88s 根因

96K token长请求独占5次Prefill

后续打包batch拉满16384 token 方案 长请求隔离 定位工具 Token分析 + 并发瀑布图

共同点：传统监控工具无法发现这些根因，引擎显微镜从Token级精准定位

定位模式统一：统计指标异常 → Token级异常发现 →并发视角根因定位 从ffi黑盒猜测ffi到ffi透视定位ffi，平均定位时间从小时级缩短到分钟级

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

# 社区贡献与展望

![](image_161.png)

![](image_162.png)

![](image_163.png)

## 社区贡献：统一三大引擎可观测Trace标准

## 10+ 提交PR数

合入10+个

2000+ 代码变更行

跨三大引擎 3 开源引擎覆盖 vLLM/SGLang/TRT

SGLang 与阿里云共建，贡献Trace可观测能力，对齐vLLM/TRT，形成统一标准

vLLM 贡献Trace可观测能力

### TensorRT -LLM 贡献Trace可观测能力，以及可观测指标

2026年将持续同合作伙伴一起将内部优秀经验回馈社区，拓展在AI推理可观测领域的社区影响力

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

## 展望

01 Profiling Attention / MLP / 卡间通信 分层追踪

从Token级下钻到算子级 02 智能诊断 AI自动识别延迟模式并推荐优化方案 基于历史案例库的智能根因匹配

从ffi人工分析ffi到ffiAI辅助诊断" 03 Talk to Engine

动态hook进程方法，暴露类arthas工具

提供合适context

基于AI Agent进行自然语言诊断与性能分析 04 实时告警 基于Token级指标的异常自动检测 调度延迟 / Prefill抢占 / 重复输出 实时告警 从"事后分析/用户反馈"到"实时感知/主动监控" 愿景：让每一次推理请求都可追踪、可诊断、可优化

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

![](image_173.png)

![](image_174.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)
