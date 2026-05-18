<!-- Auto-extracted by KBase Mind from: 吴杰-从烟囱到积木：基于 openYuanrong 的 AI Infra 实践.pdf | 28709 chars -->

## 从烟囱到积木：基于openYuanrong的AI Infra实 践

### 吴杰

### 华为 系统软件架构师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 Agentic AI负载对分布式系统带来的变化和挑战

openYuanrong Serverless分布式计算引擎简

介 03 openYuanrong面向Agentic AI负载的关键技术

## 实践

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

## session

### 微服务实例 微服务实例 微服务网关 请求1 请求2

请求3 请求1 请求2 请求3 Agent实例 Agent实例

Agent网关 请求1 请求2 请求1 请求1 请求2

Session 1 请求1

请求2 Session 2 请求2 Session 1 状态 Session 2 状态 session状态： 1. 历史上下文 2. 内部任务状态 3. … Session路由

![](image_16.png)

![](image_17.png)

![](image_18.png)

## Agent服务的挑战：提升长程session并发度和资源利用率

### Agent实例（忙） Agent实例（闲） Agent网关 Session状态 Session 状态

### Session路由

### Session状态 Session 状态

- 问题1. 固定session并发数导致负载不均衡

### 等待 LLM推 理 Agent 执行 等待 工具

调用 Session运行时间占比

### LLM推理 Agent执行 工具执行 10%~15% 20%~40% 40%~60%

### 问题2. session运行过程中的线程cpu负载低

![](image_19.png)

![](image_20.png)

![](image_21.png)

## 沙箱系统的挑战：启动+回收速度提升一个数量级以上

### 装载动态生成代码的一次性沙箱，快速启动+快速回收 沙箱池 Serverless计算平台 沙箱 LLM 生成代码 Agent"用后即焚" 快速启动 快速回收

图片来源：https://www.anthropic.com/engineering/managed-agents

抽象成"函数调用"的沙箱成为AI Agent基础设施

provision({}resources) execute(name, input) -\> String

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

## 大模型推理服务：回顾分布式KV cache系统

### 分离式推理架构下的KV cache点对点异步传输 历史缓存加速

Prefill 实例 Prefill 实例 Prefill 实例 Decode 实例 Decode 实例 Prefill 实例 Prefill 实例 Prefill 实例

Decode 实例 Decode

实例 分布式KV cache

put put put

get get P/D模型实例之间无法基于同步 集合通信编程协调KV cache传输

分布式KV cache提供异步的 put/get接口实现KV cache传输 分布式KV cache 大模型推理服务集群 DDR+SSD 请求1 请求2 分布式KV cache池化管理集群存 储介质实现历史缓存加速

![](image_26.png)

![](image_27.png)

![](image_28.png)

## 分布式KV cache的变化：从全局前缀共享到会话间时分共享

### Agent 1 …… 第i轮 推理 工具 执行 第i+1轮推理 工具执行 Agent 2 工具执行 …… 第i轮 推理 工具 执行

第i+1轮推理 NPU 1 分布式缓存 DDR+SSD Agent1

推理 Agent2 推理 Agent1 推理 Agent2 推理 Agent-1

推理历史缓存 Agent-2 推理历史缓存 … …… ① ② Agent n NPU n ③ 基于前缀树全局管理

不同请求的历史KV cache Agent会话内共享历史KV cache，会话间不共享

### 图片引用 https://arxiv.org/abs/2312.07104

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

### 强化学习推动AI Infra控制面的架构演进，Ray/openYuanrong等分布式框架成为基础 组件

### OpenStack （资源平面） 应用 Kubernetes

（微服务控制面+资源平面）

### 微服务框架 （微服务数据面） Kubernetes

（AI Infra控制面+资源平面）

### AI框架

（AI Infra数据面） AI推理服务 Multi Controller AI训练

Kubernetes （细粒度的异构资源平面） 强化学习 Single Controller

AI框架 （AI Infra数据面） Ray/Monarch/Pathways/

openYuanrong （AI Infra控制面） 容器即微服务 微服务控制面下沉 平台只管资源 不感知应用 同构容器 AI Infra控制面下沉 异构动态负载 AI Infra控制面上移

### 离线预设的固定控制逻辑 应用基于业务逻辑 编程表达控制逻辑

![](image_33.png)

![](image_34.png)

![](image_35.png)

## 强化学习系统的变化： Agentic RL推动RL系统从训推同步共卡到训推异步分 离

### 推理请求完成时间的累计分布： 90%的请求都在61%的时间内跑

### 完了，95%的请求在73%的时间 内跑完了。推理长尾导致了1/3左 右的NPU时间浪费。 NPU

NPU NPU NPU NPU NPU

Req0推理

Req 1 Req2 Req 3 空泡 空泡 空泡 参 数 重

排 空 泡 训 练 参 数 重 排 Req4推理 Req5 Req6 空泡 空泡

空泡 Req 7 空 泡 训 练 Rwd Ref

Rwd Ref 参 数 重 排 参 数 重 排 Agentic mode RL采样阶段存在长尾推理请求 训推共卡架构导致NPU资源空泡 训推共卡架构下，Agentic model长短采样任务导致NPU资源空泡

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

## 分离式异步训练核心功能：模型参数异步更新&样本异步传输

### 训练引擎 推理引擎 Rollout worker

Rollout worker

Rollout worker …… Train worker Train worker

Train worker ……

Single controller 样本异步传输

python rpc python rpc 模型参数异步更新 DDR CKPT v1 CKPT v2 …

prompt response reward … xx yy zz … xx yy zz … 样本数据 (KV)

高速传输

样本数据 (KV) 高速传输 模型参数 (KV) 高速传输 模型参数 (KV) 高速传输

![](image_40.png)

![](image_41.png)

![](image_42.png)

## RL系统的挑战： Agentic RL的训推+环境的跨集群协同问题

### Kubernetes服务集群 Kubernetes训练集群 CPU集群 NPU集群 沙箱 沙箱 Agent 轨迹采集 Rollouter Trainer 推理服务 沙箱池 RL系统

代码 代码 应用逻辑 模型推理 训练任务 样本数据 模型参数

由于训练集群缺乏沙箱能力，Agentic RL需要另外部署一个集群，带来复杂度和资源效率问题

CPU利用率：15W+ core，\<15%

![](image_43.png)

![](image_44.png)

![](image_45.png)

### RL系统的挑战：Agentic RL模型实例负载不均衡问题，需要多任务动态调度共享资源 空泡

主对话 任务 先导 实验任务

1 中控 先导任务 RL 蒸馏任务 VL 任务 通用 规划任务 先导 实验任务 2

中控 规划任务 固定的推理资源池 固定的训练资源池

推理 空泡 推理 训练 训练 …训练 … 模型实例

模型实例

模型 实例 Kubernetes 主对话 任务 先导 实验任务 1 教育任务 1 中控 先导任务 RL 蒸馏任务 VL 任务 通用 规划任务 先导 实验任务 2 中控 规划任务

JOB JOB JOB JOB JOB JOB JOB JOB JOB JOB 教育任务 2 推理输出token个数

训练轮次 推理资源 训练资源 推 理

### 空

泡 推理 训 练 训

### 练

空 泡 … … 训 练

通过训推分离异步可以缓解长尾样本导致的资源空泡，但无法彻底消除空泡

训推资源 推 理 推理 训 练 空泡 动态调度其它RL任务的模型实例填充资源空泡，提升集群资源利用率 NPU集群 Kubernetes NPU集群 Multi RL Task Scheduler

教育任务 1 教育任务 2 进程 NPU 进程 NPU NPU 进程 NPU 进程

进程 NPU 进程 NPU NPU 进程 NPU 进程 多卡资源成为基础调度单元，集合通信动态重组+模型状态快速切换

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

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

![](image_65.png)

## RL系统的挑战：Multi Agent RL下的资源利用率问题

### Multiple Agent RL场景，训练阶段只选取Top K个Agent进 行训练，其它Agent空闲等待，导致集群资源利用率低 路径生成过程

### · 主Agent：调用子Agent；调用工具；返回结果

### · 子Agent：调用工具；返回结果给主Agent

采样 训练 主Agent A1_Agent A2_Agent

### An_Agent …… Reward

计算每个采样组的方差，挑方差最大的Top K个Agent训练

主 A1 主 A2 … 采样组

包含1个主路径和m个采样路径（替换A1） 主

路径 采样组 采样组 采样组 采样组 Agent RL训练流程 主 Agent A1 Agent

A2 Agent …… 请求

### NPU NPU NPU

![](image_66.png)

![](image_67.png)

![](image_68.png)

### 总结： Agentic AI多样负载带来的需求容易形成烟囱式架构，带来复杂度和资源效率问题

大模型推理 AI Agent应用 Agentic RL

分布式 KV cache Ray Agent 服务系统 沙箱系统 模型参数 异步更新 样本数据 异步传输 多卡资源动 态共享调度 Session亲和 高并发 快速启动 快速回收 Session缓存

时分复用 控制面 Python RPC KV存储

高速传输 KV存储 高速传输 集合调度 快速切换 CKPT缓存 快速保存 快速加载 Kubernetes CPU集群 Kubernetes

NPU集群

![](image_69.png)

![](image_70.png)

![](image_71.png)

### 目录

01 02 Agentic AI负载对分布式系统带来的变化和挑战

openYuanrong Serverless分布式计算引擎简

介 03 openYuanrong面向Agentic AI负载的关键技术

## 实践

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

## openYuanrong Serverless分布式计算引擎发展历程

2019~2020 2021~2023 2024~Now

### YuanRong: A Production General-purpose Serverless System for Distributed Applications in the Cloud (ACM SIGCOMM '24)

FaaS 函数计算底座 事件触发 无状态、短时运行应用、不支持互调 有状态函数 通用分布式计算底座 从FaaS到微服务/大数据/HPC 有状态、长时运行、函数互调、极致弹性 Serverless异构计算 Serverless AI底座 从通算到AI训练/推理/强化学习/Agent 原生支持NPU/灵衢等异构硬件

![](image_83.png)

![](image_84.png)

![](image_85.png)

## openYuanrong Serverless 分布式计算引擎 分布式内核

### openYuanrong：Serverless分布式计算引擎，单机体验编程，极致分布式运 行性能 通算/智算多样分布式负载 异构算力集群（鲲鹏 | 昇腾 | …）

### 函数系统 大规模函数调度 | 高性能函数互调 数据系统

### 数据对象/数据流 | 分布式异构多级数据缓存 多语言函数运行时和分布式编程接口

Python | Java | C++ 微服务 大数据分析 HPC AI Agent AI 训练 AI 推理 … openYuanrong致力于以一套统一的分布式内核架构支持各类通算/智算分布式应用，屏蔽集群底层硬件

### 复杂互联和分布式处理细节，充分发挥集群算力优势，实现单机体验编程、极致分布式运行性能

CentOS/Ubuntu/EulerOS/…

…

### veRL vLLM Spark … adapter FaaS Agent Runtime RLXF

分布式内核抽象 函数

### 单机OS抽象 函数状态 函数调用 数据对象/流

核心功能 1. 类单机的分布式编程，支持python/c++/java多

### 语言，部分接口提供ray的兼容适配层 2. 分布式异构数据系统，可用于kv cache、ckpt缓 存、模型参数更新等场景 3. CPU/NPU资源极速弹性伸缩，LLM秒级扩容 4. 多租隔离 进程 进程私有内存 IPC 进程间共享内存

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

## 多语言函数运行时：多语言单机体验分布式编程

### public JsonObject process(String request, Context

context) { // 省略业务逻辑若干行... // 库存管理函数调用另一出库函数"outbound" Function func = new Function(context, "outbound");

// 隐藏分布式调度、注册发现、弹性、LB、RPC通

信 ObjectRef\<JsonObject\> ref = func.invoke(request);

JsonObject resp = ref.get(); // 获取调用的结果 return resp;

} @yuanrong.invoke def mc_simulation(spot): \# 省略若干行单次蒙特卡洛模拟逻辑

return … if __name__ == "__main__": n = 100 s = …

\# invoke快速返回异步future

\# for循环隐藏n次分布式并行函数调度执

行 futures = [mc_simulation.invoke(s) for i in range(0, n)] \# 同步阻塞获取n个并行处理结果

outputs = yuanrong.get(futures)

方式1：原生函数编程 方式2：少量修改自动分布式并行

@yr.instance

class Bill(): def __init__(self, customerName) self.customerName = customerName

self.totalttioney = 0 def add(self, money):

self.totalttioney = self.totalttioney + money return self.totalttioney def get(self): return self.totalttioney

\# 调用ffi记账ffi应用 instance = Bill.invoke("Jimmy") instance.add.invoke(1234) ret = instance.get.invoke();

\# 打印出1234 print(yr.get(ret)) （无状态） （有状态）

![](image_90.png)

![](image_91.png)

![](image_92.png)

## 函数系统：大规模分布式动态函数调度

### · 分布式分级调度：分级可扩展，避免中心单

点调度瓶颈，支持大规模分布式集群细粒度

### 函数调度

### · 动态生命周期管理：支持运行中动态创建/删

### 除实例，支持自动休眠、唤醒、迁移

- 高效资源利用：快照极速冷启动，自动水平/ 垂直弹性和跨节点迁移充分利用各节点资源

### · 实例间支持原生互调：根据实例ID互调，地

址无关（不暴露IP），迁移友好，原生支持

### 分布式异步调用 LocalScheduler

(FunctionProxy) …

### LocalScheduler

(FunctionProxy)

Domain scheduler Fn Fn FrontEnd 外部调用

### 优先本地低时延调度 实例空闲时自动释 放资源

Fn Fn FrontEnd RUNNING IDLE SLEEPING 函数调用 特征分析 动态驱逐

### 释放资源 跨节点调度（如本 地资源不足、指定

资源等）和迁移

### 快照极速冷启动

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

## 数据系统：近计算高性能分布式内存数据多级缓存

### 多语义分布式数据访问

· Object用于共享访问同一对象数据，支持

Future、自动引用计数、可变、多副本

· Stream传递连续无界数据流，解耦多实例 节点 function 本地共享内存 function 本地共享内存 function 节点 节点 本地共享内存 节点 本地共享内存

节点 本地共享内存 function function function function function function

分布式互联网络 近计算分布式内存共享

- 同节点访问支持本地共享内存免拷贝读写
- 跨节点自动同步用户无感，再次访问走本地共享 内存 get

function1 function2

object put object访问模型

invoke 数据系统 stream function3 function4 I/O

stream

分布式pub/sub I/O stream访问模型 object 分布式invoke/put/get

![](image_97.png)

![](image_98.png)

![](image_99.png)

## 数据系统：基于异构内存对象实现点对点数据异步高速传输

技术方案

- 扩展分布式数据对象功能，支持异 构内存对象如HBM

### · 通过分布式数据对象的读写表达点

对点异步传输语义

- 对于生产者和消费者都就绪的数据 对象，数据系统全局排序下发通信

算子，解决死锁和并发问题

数据系统 Runtime1 应用代码 Runtime2 1

### a 命名数据对象发布 命名数据对象订阅

### 3 收发两端按照协调一致的Send、

Recv通信算子下发顺序触发通信

### 命名对象

### 发布订阅

通信算子下发

顺序控制 P2P通信域创建

### Root信息管理

### P2P通信顺序生成

put(keys, blobs) 通信域按需创建

4 2 控制消息图标： 对象发布订阅配对 P2P通信顺序生成 通信域按需创建

Data Client 应用代码

### Data Client

get(keys, blobs) 数据流图标： 卡间直通传输 HBM数据块 1b 5 完成通信算子下发后， 清理对象元数据

![](image_100.png)

![](image_101.png)

![](image_102.png)

### 目录

01 02 Agentic AI负载对分布式系统带来的变化和挑战

openYuanrong Serverless分布式计算引擎简

介 03 openYuanrong面向Agentic AI负载的关键技术

## 实践

### 3.1 Agent技术实践

### 3.1 Agentic RL技术实践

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

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

## 基于有状态函数的分布式Agent Runtime方案

openYuanrong数据系统

### Jiuwen Agent函数

Agent运行时 是否存在 Session

ID对应的实 例 弹性创建并发实例， 设置初始并发度 返回函数实例 是 否

Jiuwen Client FrontEnd Jiuwen Agent函数

FaaS-Scheduler

1）curl –H "X-Session: xxx"

/serverless/v1/functions/invocations

Agent运行时 Agent运行时

Sandbox函数

2）Acquire (Session ID) 2.1）Create

3）Invoke 4）TTL Delete

4.1 调用沙箱

## 2.加载Session 6.同步Session

3\. 返回 Session 返回

Session

5.保持Session

## 1\. Session 请求 4.1. 执行请求

4.2. 请求返回

openYuanrong public String handler(String event, Context context)

{ …… session = context.getSession();

List\<String\> histories = session.getHistories(); ……

EventPayload payload =

parseEvent(event); …. histories.add(payload.getEntry()); …. }

![](image_118.png)

![](image_119.png)

![](image_120.png)

## Session动态迁移提升集群负载均衡和资源利用率

### Agent 函数实例 1 （4C8G） Agent 函数实例 2

### （4C8G） Session ... Session NN

负载均衡 迁移长时任务回收空闲实例，提升资源利用率

空闲资源 Agent 函数实例 1 （4C8G） Session 1 （1~3小时） 空闲资源

Agent 函数实例 ... （4C8G） Session ... （1~3小时）

Agent 函数实例 N

（4C8G）

Session N

（1~3小时）

空闲资源 Session N （1~3小时） Session NN openYuanrong数据系统 FrontEnd FrontEnd

### 修改Session路由 修改Session路由

### 状态(KV)迁移 状态(KV)迁移

![](image_121.png)

![](image_122.png)

![](image_123.png)

## 大规模session-沙箱调度

低资源占用的大规模统一预热池

Code Tool

### 最小规格池 按需动态调整规格 快速回补

Frontend

Session路由缓存 Agent

### Session调度器

Session路由/弹性/迁移

Frontend

Session路由缓存 网关

OS 沙箱快照 CPU集群

### 数据系 统 调用Tool 调用Code … 技术方案

- 沙箱超售：按最小资源规格预热多个沙 箱，在分配任务运行后垂直调整资源规格

### · 沙箱快速回补：基于镜像快照，秒级回补 预热的沙箱实例

- Session并行调度：分离session路由和

### session资源调度，基于一致性hash实现多

调度器扩展

![](image_124.png)

![](image_125.png)

![](image_126.png)

## 数据系统：基于内存对象聚合管理KV cache

objIdi meta sz off0 off1 off2 padding buf1 buf2 keys 数据系统: 主机共享内存Layout：

block1i block2i block1j block2j

### objIdj meta sz off0 off1 off2 padding buf3 buf4

### 模型层1 模型层2 模型层40 … vLLM Cache Engine: LLMReq对应的KV Blocks HBM Layout：

Block索引号 i j

Put(objs, {{hbm-blksi}, {hbm-blksj}}

Gather HBM Blocks到连续共享内存  合并KV cache减少对象元数据开销，16个32

层1MB对象put/get元数据开销 \< 1ms  Block索引号相同的KV cache合并为同对象， 确保相同前缀的KV cache同时换入换出

![](image_127.png)

![](image_128.png)

![](image_129.png)

## 推理服务集群缓存资源在Agent会话之间高效时分复用，提升推理集群吞吐 20%+

数据系统 （DDR+SSD）

Agent-1 Session-i 推理历史缓存Agent-2 Session-k 推理历史缓存

… frontend Agent-1 Agent-2 Agent ……

推理函数实例 …… 推理函数实例 vLLM 本地缓

存管理 推理请求+ 间隔预测 推理请求+ 间隔预测 推理请求+ 间隔预测

推理函数实例 vLLM 本地缓

存管理

缓存换入/换出/迁移 缓存换入/换出/迁移

session上下文缓存调度

技术方案

- 会话级推理历史缓存管理：面向Agent会话管理多轮请求 的历史缓存，结合高速网络实现异构多级缓存和高速迁移
- Session上下文缓存调度：基于Agent多轮请求间隔预测， 提前控制缓存的换入/换出，提前迁移缓存确保负载均衡 难点：预测工具调用时长 下图是实测分布（s）

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

### 目录

01 02 Agentic AI负载对分布式系统带来的变化和挑战

openYuanrong Serverless分布式计算引擎简

介 03 openYuanrong面向Agentic AI负载的关键技术

## 实践

### 3.1 Agent技术实践

### 3.1 Agentic RL技术实践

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

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

## 基于openYuanrong单集群实现Agentic RL示例（CodeAgent）

### Kubernetes NPU集群 函数沙箱 函数沙箱 Agent函数 Rollouter Trainer

推理服务

openYuanrong 轨迹采集 模型推理

代码 代码 应用逻辑 训练任务

样本数据 模型参数 openYuanrong AgentRuntime veRL/openYuanrong RLXF 函数调用

函数调用

![](image_149.png)

![](image_150.png)

![](image_151.png)

## 基于openYuanrong实现模型参数异步更新

训练模型参数

### NPU

T0 NPU T1 推理 函数实例

推理模型参数 Node DDR 数据对象 DDR NPU T0 NPU T1 NPU T2 NPU T3

### 训练函数实例 T0 T1 T2 T3 Node T0 T1

训推格 式转换 NPU T0 NPU T1 推理 函数实例 Node

### DDR 1 D2H RH2D D2D 2 3 4

openYuanrong 技术方案

### · 将需要更新的模型参数从训练任务的HBM卸载

到DDR，每个参数分片对应一个数据对象

### · 利用CPU实现模型参数训推格式的分布式并行

### 转换

- 推理函数实例使用模型参数及分片编号作为对

### 象名称，从远程DDR获取对象至本地HBM

- 推理实例可从其他推理实例的HBM中获取对象

### 至其本地HBM

Checkpoint engine兼容接口 Checkpoint engine兼容接口

![](image_152.png)

![](image_153.png)

![](image_154.png)

### openYuanrong作为TransferQueue数据面后端，实现RL样本数据分布式KV存储和高 速传输

openYuanrong数据系统提供：

### · TQ的KV后端分布式存储能力

### · KV跨节点的高速传输能力

### TransferQueue相关文档参考：

https://verl.readthedocs.io/en/la

test/data/transfer_queue.html

https://github.com/TransferQueue

### /TransferQueue openYuanrong

Actor Generator

Actor Trainer

### Reward Transfer Queue Controller ……

强化学习样本表格示例

### TQCli TQCli TQCli TQCli Node DDR/SSD 推理/计算任务各自生产样本特定的列 训练任务按行消费样本

Node DDR/SSD 样本 KV

样本 KV Node DDR/SSD 样本 KV openYuanrong数据系统作为样本的数据面 实现TB级样本的分布式存储和高速传输

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

## 集合调度实现多个RL任务动态共享NPU资源空泡，提升集群NPU利用率 10%

函数集合实例_1 函数集合实例_1 函数集合实例_2

openYuanrong 模型实例_1 模型实例_2

函数集合调度 RL框架 基于函数集合Single Controller编程

推理 引擎 推理 引擎 推理 引擎 推理 引擎

状态 状态 状态 状态 推理

引擎 推理 引擎

推理 引擎 推理 引擎 状态 状态 状态 状态

推理 引擎 推理 引擎 推理 引擎

推理 引擎 状态 状态 状态 状态 函数集合切换 函数集合状态管理

动态负载信息 空泡资源 动态调度

拓扑感知放置 集合实例1 状态

集合实例2 状态 部署阶段 切换阶段 高速互联网络 技术点

- 函数集合共享资源调度：结合RL负载识别NPU有效资源空泡

并更新全局资源视图，结合拓扑重调度其它函数集合的多卡

多进程实例来填充空泡

- 函数集合状态极速切换：多卡多进程状态一致性换入换出， 基于HBM-DDR的高速网络将切换速度从秒级优化到百毫秒，

使能NPU资源高效共享 NPU NPU

NPU

NPU NPU NPU NPU NPU

模型实例

模型 实例 模型 实例 模型实例 模型实例 模型实例 模型 实例

模型实例 模型实例 集合调度效果示意图

![](image_159.png)

![](image_160.png)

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

![](image_172.png)

![](image_173.png)

## 10%

### NPU 卡1 NPU 卡2 NPU 卡3 … 异构函数1

### 主Agent 异构函数2 A1_Agent NPU 卡1 NPU 卡2 NPU 卡3 … 异构函数1 主Agent 异构函数2 A1_Agent FunctionEnd FunctionEnd AS_IS 异构函数创建时分配物理资源

### TO_BE 函数创建时分配逻辑资源， 运行过程动态绑定物理资源

静态绑定 ② 动态绑定，资源复用 资源空闲 资源占用闲置 资源使用

### 占用但闲置浪费 分布式缓存 Agent状态数据 数据系统

① 自动休眠 释放资源

### 技术方案：

### · 异构函数实例动态调度：在 实例初次调度和再次唤醒时，

根据各节点动态更新的实时 异构资源视图，动态选取合

### 适的节点和NPU卡运行实例

- 异构函数自动休眠和唤醒：

### 当异构函数实例空闲时，利

用数据系统实现快速休眠， 释放算力资源；当有业务请

### 求时快速唤醒，并充分利用

空闲资源加速计算

![](image_174.png)

![](image_175.png)

![](image_176.png)

## openYuanrong支持一行代码平替Ray核心接口

### 修改方法：

……

### import ray import ray_adaptor as ray …… 更多示例参考：

### https://gitee.com/openeuler/ray- adapter/blob/master/README.md

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

## 统

### Session亲和 高并发 快速启动 快速回收

Session缓存 时分复用 控制面 Python RPC KV存储 高速传输 KV存储 高速传输 集合调度 快速切换 快速保存 快速加载 openYuanrong Kubernetes CPU+NPU集群

函数系统（服务/沙箱/Python RPC/集合调度） 数据系统（状态/KV cache/存储/高速传输） 大模型推理

AI Agent应用 Agentic RL

![](image_181.png)

![](image_182.png)

![](image_183.png)

## 场景

openYuanrong 分布式训练框架 AI Agent框架

小艺Serverless AI平台

### SFT

高性能CPKT

故障自愈 强化学习框架 分布式推理框架 强化学习 异步训练 异构资源共享调度 大模型推理服务 历史缓存加速 秒级弹性 PD/EPD/AF分离 AI Agent服务

秒级弹性 Session亲和

安全隔离 调用 调用 调用 模型更新 训练数据 模型团队 模型团队 端侧应用 端侧应用 业务收益：

- Agent

###  单Agent万级session并发

###  Agent毫秒级故障恢复

 分布式KV cache访问性能提升1倍以上  大模型推理实例秒级启动

- RL  异步训推端到端时延减半  集群NPU资源利用率提升10%

###  训推参数同步时延从分钟级缩短至秒级

![](image_184.png)

![](image_185.png)

![](image_186.png)

## openYuanrong v0.8.0 正式发布，面向 Agentic AI 全面升级

### 2026年4月13日，openYuanrong 团队正式发布

v0.8.0。新版本为 Agentic AI 场景全面升级，强 化对 Agent、强化学习、推理等场景的支持。多语 言运行时新增 Session 抽象与 wait/notify 交互原 语，支持 Agent 多轮会话与异步交互。调度方面支 持安全沙箱的管理和与 Session 弹性迁移，实现实 例资源动态聚合。数据系统支持分布式异构多级缓 存与 RDMA 协议，提升 KV Cache 跨机访问与样 本传输效率。 openYuanrong 开源以来受到了大家的广泛关注和欢

### 迎，并已开始落地互联网、AI、金融等各行业核心 场景。感谢每一位参与 openYuanrong 项目贡献的 开发者，同时欢迎更多的开发者加入我们！ openYuanrong开源仓地址

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)
