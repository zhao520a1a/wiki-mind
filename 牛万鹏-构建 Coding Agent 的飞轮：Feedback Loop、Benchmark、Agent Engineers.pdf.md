<!-- Auto-extracted by KBase Mind from: 牛万鹏-构建 Coding Agent 的飞轮：Feedback Loop、Benchmark、Agent Engineers.pdf | 17735 chars -->

## 构建 Coding Agent 的飞轮：

## Feedback Loop、Benchmark、Agent Engineers

### 牛万鹏

### 百度 Comate 研发经理

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录 01 02 03 04 05 Coding Agent在百度落地的效果

Agent Loop的基本框架和问题

Feedback Loop：让 Agent 的行为可观

测 Benchmark：挖掘评测集和发现异常

值

Agent Engineers：把人放到Loop里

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

## Coding Agent在百度落地的效果

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## Coding Agent深入人心，从研发扩散到全员

### Comate全员落地，人人使用

### 人均Query次数增长5倍

相对于人均Tokens统计，我们更专注与人均Query次 数统计，有效、合理的Query更能代表用户对Coding Agent的使用情况。 全员Coding 不仅仅是研发，产品经理、项目经理、交互&视觉设

计师、测试工程师、售前工程师、销售等全员 Coding。 Comate IDE成为主要入口 Comate IDE已经成为百度内Coding Agent的基础 设施，唤起时长占所有IDE的60%以上，JetBrains、 VSCode等传统IDE逐渐退潮。

![](image_25.png)

![](image_26.png)

![](image_27.png)

## Vibe Coding不再是纸上谈兵，古法编程渐行渐远

### 类型一：解决之前大量可以用研发解决，但不会被纳入研发排期的工作

Coding Agent会成为类似俄乌战争中无人机的作用，深刻的改变战场形态。

- 「发现战情」：战线十公里外发现2个敌人
- 「传统战场」：这两个敌人十分安全
- 决策链路：远程火力需要上报到师级首长决策。
- 时效性：等远程炮兵做好准备敌人可能已经跑了。
- 风险：炮兵阵地暴露可能遭致敌人反击
- 「俄乌战场」：一线战士直接操作无人机发动攻击

### 类型二：需求开发、问题排查、自动化测试等真实软件研发活动

Coding Agent加速推动开发者转型，深刻影响研发团队的协作模式。

- 「针对开发者个人」：从 执行者 到 问题提出者，制约效率的不是Tokens消耗速度，而是提出好问题的能力
- 「针对研发团队」：从 大Feature要拆小Task分给多人执行 转变为 直接交给一人+Agent 完成，效率跟高

![](image_28.png)

![](image_29.png)

## 使用Coding Agent完成的任务类别统计

### Coding Agent覆盖所有环节

- 代码探索、问题排查和新功能实现 是Coding Agent的主要场景
- 代码重构、文档撰写以及DevOps相 关代码生成也是高频场景

![](image_30.png)

![](image_31.png)

![](image_32.png)

## Agent Loop的基本框架和问题

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

![](image_37.png)

## Agent Loop的基本框架

核心Loop：驱动Agent运转，感知外部环境变化

### 包含模型、工具以及Agent所运行的环境。很多Agent框架忽略模型本身「特性」

的变化，尝试打造统一的框架适配所有模型，Comate的实践让我们清醒认识到这 是错误的。因此，Agent框架必须能够发现模型的「变化」。 外层Loop：为Agent提供扩展性、鲁棒性

### 通过记忆、Skills等Context来为Agent提供更多接触环境、感知环境的手段，从而

大幅延长Agent的「触角」。通过「压缩」和「Edges（边界情况处理）」来让 Agent具备自愈能力。 Skills 记忆 Edges Tools Env Mode l 压缩 Rules MCP ......

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

## 打造一个通用Agent产品时，构建Agent Loop面对的核心问题

### 对模型解题能力的持续观测，动态调整Agent框架。

1\. 随着模型的「解题」能力越来越强，构建Agent核心原则从「流程定义」变为「状态感知」，不再需要教模型怎么做，只需要告诉 模型现在发生了什么 2. 针对Claude 4.6系列、GPT-5.3/5.4系列模型对与编码的细节处理已经足够优秀，完全不需要Spec Driven Development、 Superpowers等开发模式/脚手架，反而拖累模型效果，浪费上下文

### 构建有效的评测级，重点不再是解题分数而是发现异常值。

1\. 单纯做面向SWE-Bench等通用方法的评测无法真正体现Agent的效果，评测集和对应的评判标准体现了Agent的「调性」 2. 评测单纯看分数是不够的，需要发现异常值，通过异常值发现模型的偏好

### 「人」也是Agent的Tool、Context，需要打破角色分工。

1\. 传统软件研发协作流程将开发者分成前端、后端、测试等各个角色，这种协作适用于「稳定态」的软件，而基于模型构建的Agent 应用是「混沌态」，无法有效适用

![](image_46.png)

![](image_47.png)

## Feedback Loop：让 Agent 的行为可观测

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

## 构建线上Agent执行数据的观测体系

1 工具 2 上下文 3 执行结果 4 执行流程 调用次数 失败率 Tokens消耗

Query和Tool Call的比例 Tool执行时长

失败后自愈比例 Skills激活比例 压缩次数 压缩率

Skills的Tokens消耗 MCP的Tokens消耗 Rules激活比例

Memory触发比例 单Query创建文件数量 单Query更改文件数量

单Query检索代码行数 创建后的文件被更新了多少次

代码解释类任务的执行轨迹 Debug类任务的执行轨迹

功能实现类任务的执行轨迹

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

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

## 实践：MCP和Skills的Tokens消耗对比强烈，推动我们快速优化

###  使用Skills的方式实现MCP动态加载，节省98%的Tokens消耗

 Comate自动为每个MCP Server生成Skill风格的描述，并作为一个虚拟的Skill加载  模型根据Query自动判断是否需要加载整个MCP Server的Tools

System Prompt Tools 内置Tools（10+）

A MCP Tools（10+）

B MCP Tools（10+）

C MCP Tools（10+） System Prompt

Tools

内置Tools（10+） 内置Skill Tool（1） System Prompt

Tools

内置Tools（10+）

内置Skill Tool（1） A MCP Tools（10+）

### 业内主流的方式 Comate的方式，按需加载

![](image_75.png)

![](image_76.png)

![](image_77.png)

## 用Agent分析Agent执行数据，解构任务复杂度

### 将任务分成复杂、中等、简单

- 通过任务类别的不同观测执行时 长、Tools次数、压缩次数等指标
- 不同任务类别在横向、纵向比对的 差异也让我们观测Agent更善于做 什么

![](image_78.png)

![](image_79.png)

![](image_80.png)

## 实践：Bash是GPT系列最喜欢的工具，定向调整

- 随着轮次的增多我们发现GPT系列模 型越来越喜欢调用Bash工具
- 通过Bash做检索，而不是 Grep/Glob
- 通过Bash做编辑，而不是Edit
- 通过Bash做读取，而不是Read
- ...... 这并不代表模型的指令遵循有问

题，而是体现了它的偏好

我们应该提高Bash的权重，而不 是抑制这种行为

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

## Benchmark：挖掘评测集和发现异常值

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

## 从业务本身挖掘评测集，善用Git Blame

### Agent

### · 检查无误则启动另一个独立Agent进行验证

- 验证结果经过Agent和人工检验

启动另一个Agent进行验证

- 检验Agent提取Case的合理性
- 请注意，一条评测Case一般要跨多个 Commit，需告知Agent这样的情况存在 人工检查评测集的合理性并修正

### · 必须是一个Git仓库，且有良好的Commit Message

- 告诉Agent希望提取什么类型的Case作为评测 为Agent提供作为评测集的代码库
- Agent开始逐个分析Commit判断是否适合作 为评测集
- 如果适合则抽象给出评测的Query、验证方法 Agent通过分析Git Logs提取信 息

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

## 评测结果的度量，分析流程和异常值 —— 四象限分析法

## Outcome Score（结果质量 · 权重 60%）

## · Test Pass（实际测试通过，0.5）

### · Functional Correctness（功能正确性，0.2）

- Completeness（完整性，0.1）
- Patch Quality（代码质量，0.1）
- Regression Risk（回归风险，0.1） Execution Score（执行效率 · 权重 40%）
- Problem Understanding（理解能力，0.25）
- Agent Execution Quality（执行质量，0.75）
- Investigation
- Tool Usage
- Control Flow
- Task Management
- Validation
- Craftsmanship Overall Score = 0.6 × Outcome Score + 0.4 × Execution Score

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

## 评测结果的度量，分析流程和异常值

## Outcome / Execution 四象限分析

X 轴：Outcome（结果质量） | Y 轴：Execution（执行效率）

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

## 实践：Agent发现8%的工具无效调用，推动我们调整压缩算法

### 无效工具调用是指在Explore过程中的冗余，在当时的Query轮次下有用，但后续的轮

次没用。这些无用的工具轮次会占用大量的上下文。 在通过分析Agent执行轨迹的时候发现有很多无效的工具调用 疑问 1、主Agent可以自我意识到哪些Tool对

儿已经失效吗？ 2、如果能够意识到，这能否用于压缩？

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

## 实践：Agent发现8%的工具无效调用，推动我们调整压缩算法

「基于当前最新的任务信息，查找历史消息中 不再适用的Tools调用，按照列表形式整理出 来。」

### 「总结历史消息，提炼重点信息。」

用于压缩的Prompt示例

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

## 实践：从评测中发现Tools的执行网络

 Tools的执行网络  不在任何System Prompt和Tool中教模型「你应该这么干（How）」，而是只告知模型「当前的运行状态和什么是好的

（What）」，即Agent框架的目的是构建一个模型能运作的环境，而不是模型必须遵守的执行路径  随着模型的「解题」能力越来越强，构建Agent核心原则从「流程定义」变为「状态感知」，不再需要教模型怎么做，只需要告

诉模型现在发生了什么 当Edit失败后，通常会Read。当Read失败后，通过 会List或Bash。 两个不同Tool经常成对出现 在思考内容中可以观测到模型推理过程中会有一些面 向工具的try catch逻辑，即"某个工具调用失败了我 从思考内容中发现模型的计划 要做什么"。 排查问题时经常通过Bash创建临时文件存储排查日 志，分析完毕后调用Delete工具删除。 Fix类的问题频繁出现临时文件 评测中的异常值

![](image_115.png)

![](image_116.png)

![](image_117.png)

## 实践：从评测中发现Tools的执行网络

### Edit

description：... 1、if you edit thif flie, MUST call Read tool 2、you edit 3 times in this flie，maybe call Read tool

Read

### description：... 1、if you don't find code bolocks，may

call Codebase Search Codebase Seach description：... Run Command description：... 1、if you delete any files or folders，you

MUST call Read or List tool List Dir description：... Tool状态机 Tool Call Tool Result

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

## Agent Engineers：把人放到Loop里

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

## 把人放到Loop里的两层含义

## 1 全员转型 —— 每个人都成为Agent Engineer

- 不只是开发者在用Agent，PM、UE、测试、售前都在用IDE写代码 —— 角色边界正在消失
- 转型的核心不是ffi学会写Promptffi，而是从ffi执行者ffi转变为ffi问题提出者ffi，能力瓶颈从编码速度变成了提出好问题的 能力
- 协作模式从ffi大Feature拆小Task分给多人ffi变为ffi一人 + Agent一竿子捅到底" 2

## 把人看作Agent的工具和Context

- 理解中人是Agent的使用者、监督者。但在实践中，人本身就是Agent Loop的一部分 —— 人提供的判断、审美、 业务知识是Agent无法自己生成的Context
- 当Agent遇到需要产品决策、视觉判断、业务逻辑确认的节点时，"调用人ffi和ffi调用Toolffi没有本质区别

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

## 全员转型推动新的Agent能力产生

### 所有角色都是「一竿子捅到底」，协同Agent开发

所有端。但最终有特定角色做代码审查。 催生了新诉求：Agent全流程验证 由于同时开发前后端，甚至同时开发更多的工程， 这让本地开发调试带来很大的困难，这催生了我们 做异步化，重点建设云端沙盒。沙盒不是一个远程

跑代码的容器，而是：一种可授权、可观测、可回 放、可验证、可交付的 Agent 任务操作空间 反转协作链条，先开发后定义

### 大家针对某个「点子」讨论后很感兴趣，觉得有价

### 值，则马上开发，不需要产品经理、视觉设计师等

做任何设计。开发完毕后做showcase然后再做验 证。 Comate在做全员向Agent工程师的转型 催生了新诉求：PM、UE要原子化 由于很多Feature都是开发先实现，然后在交给 PM和UE做审查优化，为了尽可能降低返工成本需 要PM、UE要将产品的各类素材原子化，作为 Skills内置到项目中。

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_135.png)

## Agent交付的内容不仅仅是代码

### 代码 产物包 验证材料

交付给人的不是ffi一段需要你自己跑起来看看的代

码ffi，而是一个已经跑起来的、可直接体验的工程 产物。PR、构建包、可访问的预览环境—— Agent把ffi写完ffi和ffi能用ffi之间的距离压缩为零。 可执行的工程成果 Agent交付的是自证清白的证据包：自动截图 证明页面渲染正确，录屏展示完整操作流程， 测试报告覆盖边界条件。交付从ffi请你相信我" 变成了ffi请你检验我ffi——Agent主动承担了举

证责任。 可验证的质量证据

### Agent的执行轨迹本身就是一种交付物。它为什

么选择这个方案而不是那个？排查问题时走了哪些 弯路、排除了哪些假设？这些思考链路和工具调用 记录构成了一个完整的决策档案，它让后续的维护 者不用重新走一遍探索的路。 可追溯的决策过程 Agent在完成任务的过程中会接触大量的代 码库结构、业务逻辑、技术约束。这些信息 经过Agent的整理，可以沉淀为变更说明、

接口文档、架构决策记录（ADR），甚至反 哺为项目的Skills和Rules。 可复用的知识沉淀

### 「沙盒」不是一个远程跑代码的容器，而是一种可授权、可观测、可回放、可验证、可交付的Agent任 务操作空间。它让Agent的输出从ffi文本ffi升维到ffi可运行的、有据可查的完整工程成果ffi。

![](image_136.png)

![](image_137.png)

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

## 不是未来，就是现在，我们已经活在Agent的世界

### 活在Agent的世界 1

- 60%的IDE唤起时长已经是AI IDE
- 人均Query次数增长了5倍
- 不是研发在用，是全员在用先开发后定义，先

Showcase再验证，传统的瀑布式流程正在被反转

工作方式已经被重构

- 开周会看一周纪要，我们说ffi大家互换一下 2 Context"
- 解决困难问题，我们说ffi这太废Tokens了"
- 评审方案的时候，我们说ffi你这个Prompt写 得不好" 语言已经被改变 3 · 大Feature不再拆小Task分给多人，而是 一人+Agent一竿子捅到底

### · PM、UE要将素材原子化，作为Skills内置

到项目中，配合Agent随时调用

- 人不再只是Agent的使用者，而是Agent Loop中的Tool和Context——角色边界消 失 组织协作已经被重塑 4
- 善于提出好问题的人，会被Agent成倍放大
- 善于构建Feedback Loop的团队，会以指 数速度迭代Agent能力
- 真正的竞争优势不是ffi用不用Agentffi，而是" 你的飞轮转起来了没有" 效率的放大器，让强者恒强

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)
