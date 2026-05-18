<!-- Auto-extracted by KBase Mind from: 闫文亮-让开关自我消亡：AI 赋能的 Feature Flag 全生命周期治理.pdf | 11574 chars -->

## 让开关自我消亡：

## AI 赋能的 Feature Flag 全生命周期治理

### 闫文亮

### 快手 资深服务端架构师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03 04 05 Feature Flag价值与隐形技术债

AI治理Agent：从Demo到工程落地

安全护栏：三重校验 + 双引擎架构

自进化：双Agent驱动系统自愈

总结与展望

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

# 从业务刚需到技术债陷阱

### Feature Flag价值与隐形技术债

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## 真实的故障

### 如果你是这个需求的研发，你的心情会怎么样？

![](image_25.png)

![](image_26.png)

![](image_27.png)

## 什么是Feature Flag

![](image_28.png)

![](image_29.png)

![](image_30.png)

## Feature Flag的价值

### 是我们迭代路上的好帮手

![](image_31.png)

![](image_32.png)

![](image_33.png)

## Feature Flag的价值

![](image_34.png)

![](image_35.png)

![](image_36.png)

## 代码中几步之内必有开关

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

## 开关多带来的问题

### 短视频服务，每秒会调用开关15亿次

![](image_41.png)

![](image_42.png)

![](image_43.png)

## 过期开关没拉到推全的值

![](image_44.png)

![](image_45.png)

![](image_46.png)

## 治理困境

![](image_47.png)

![](image_48.png)

![](image_49.png)

## 治理困境

![](image_50.png)

![](image_51.png)

![](image_52.png)

## 治理困境

![](image_53.png)

![](image_54.png)

![](image_55.png)

## AI时代加速技术债累积

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

## 传统治理方式的的局限

业务不停用

![](image_61.png)

![](image_62.png)

![](image_63.png)

## AI打破死循环

![](image_64.png)

![](image_65.png)

![](image_66.png)

# 治理Agent的演进与工程落地

### 从Demo到工程落地

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

## 治理Agent的演进与工程落地

## 快手开关治理发展历程

### 培养业务自主下线开关意识 治理消息推送 2023

每个季度组织专项清理

人工推动业务同学治理 效率低，效果差，反弹快 运动式治理 2025 推出AI开关治理Agent 核心目标帮业务提效

减少人工介入 AI开关治理 不再是任用AI治理开关

而是让开关自己驱动自己下线 实现生命周期的智能化治理 AI Native开关治理(进行中)

![](image_72.png)

![](image_73.png)

## AI治理开关初尝

![](image_74.png)

![](image_75.png)

![](image_76.png)

## 治理Demo搭建

### Bad Case 提示词调优

### 思维链（Cot）

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

![](image_83.png)

## 逻辑错误引起足够重视

![](image_84.png)

![](image_85.png)

![](image_86.png)

## 多轮对话

![](image_87.png)

![](image_88.png)

![](image_89.png)

### 基于Session的多轮对话实现

### 多轮对话 类比AI对话框

### 我们平时使用AI对话框的时候，也经常发现大模型一次 性返回的内容不符合我们的预期，于是我们会采用追问 的方式，或者补充更多信息的方式进行多轮对话。

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

## 校验模块强卡控

![](image_94.png)

![](image_95.png)

![](image_96.png)

## 第一道安全护栏 – 编译/逻辑错误拦截

![](image_97.png)

![](image_98.png)

![](image_99.png)

## 第二道安全护栏 – 人工拦截兜底

![](image_100.png)

![](image_101.png)

![](image_102.png)

## 评审模型独立推理

3个互不依赖的LLM分开判断，不共享上下文偏见 投票胜出 2个或2个以上通过，才通过

大模型检查

### 只要Review结果的确定性达不到100%，所有的修改结果还是需要100%的人工参与度

![](image_103.png)

![](image_104.png)

![](image_105.png)

## 大模型检查

![](image_106.png)

![](image_107.png)

![](image_108.png)

## AST引擎：用确定性的程序检测代替人工兜底复核

规则 规则原子化，一个规则只做一件事情 有向图 有向图驱动流程，级联触发规则

打造AST引擎，如果和AI引擎修改的结果一致，就不再人工复核

![](image_109.png)

![](image_110.png)

![](image_111.png)

## 双引擎架构协作范式

![](image_112.png)

![](image_113.png)

![](image_114.png)

## 治理Agent的整体流程

![](image_115.png)

![](image_116.png)

![](image_117.png)

## AST一定是正确的吗？

### 流水线测试兜底

集成测试 流量录制回放diff

### 将治理压力由业务转向平台

平台不是只提供提效工具，也要承担责任 之前是业务有bug，改错了，业务自己负责 现在是AST有bug，平台负责

### AST引擎和AI引擎同时改错的概率几乎为0

两者互补，且互相反哺

![](image_118.png)

![](image_119.png)

![](image_120.png)

## 有AST引擎了，还需要AI引擎吗？

## VS

### AST不支持的代码一定会改错，到时候无法发现，那就还是需要人工100%的review

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

# 让治理系统具备自我迭代、自我修复、自我优化的能力

### 自我进化：人工到系统自升级

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

## 治理系统的进化刚需：规模一上来，人工维护就失效

### 效率低 1 人工Review排队，问题积压

人力成本浪费 2 AI大部分改的都是正确的，人力投入在无效review

滞后强 3 AST引擎和校验插件更新速度慢 规模增长 VS 人工维护能力 治理需求 人工维护能力

人工维护带来的三大困境

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

## 评测体系：让优化有"据"可依

### 1、AI改代码

基于trace存储AI的提示词和返回 2、结果标注 AI修改的结果，需要人工进行review并标注

### 3、看板搭建 讲标注的结果可视化

4、错误分析

### 错误分析溯源

5、针对优化 针对标注结果进行针对性优化

比如优化prompt，优化检测插件 6、效果评测 优化后跑评测case 看优化的效果 评测体系

![](image_138.png)

![](image_139.png)

## 评测体系：让优化有"据"可依

### 1 数据分析层

2 评测执行层

3 结果标注层

4 数据采集层

评测系统的技术架构 数据采集 + 结果标注

![](image_140.png)

![](image_141.png)

![](image_142.png)

## 让每一次人工复核，都变成治理系统进化的燃料

### 持续迭代

正向飞轮 通过评测会使正确率提升

### 正确率提升会减少人工标注的量

评测通过 -\> 减少人工标注 人工对治理结果进行标注 人工标注 -\> 系统自优化

### 系统自动进化

优化完成 -\> 自动评测

![](image_143.png)

![](image_144.png)

![](image_145.png)

![](image_146.png)

## 让每一次人工复核，都变成治理系统进化的燃料

### 检测插件能力不足，有盲区 未覆盖（检测缺口），规则强度不足

### 进化方向 本质 把漏过的风险类型沉淀为可复用的检测能力

AST规则僵化，误判率高 误伤正确变更，识别不足 进化方向 本质

### 把"正确但被推给人工"的案例沉淀为规则

如何进化 漏检：人工复核后AI是错的 误判：人工复核后AI是对的

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

## 双Agent专项升级

### 人工标注结果 分流依据

修改正确 or 修改错误 自动判定并路由到专项Agent

### 正确 错误 AST能力升级Agent

解决：正确被推给人工（误判） 检测插件升级Agent 解决：风险漏过（漏检） 分析 定位原因

自主修复 优化AST规则

### 定位 发现盲区 自动补齐

新增风险识别 自动评测 历史/新Case评测 自动评测

### 历史/新Case评测 产生报告 汇总结论输出报告

产生报告 汇总结论输出报告 生产上线 评测通过直接上线 生产上线 评测通过直接上线

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

## 双Agent专项升级

![](image_161.png)

![](image_162.png)

![](image_163.png)

![](image_164.png)

![](image_165.png)

## 整体流程

![](image_166.png)

![](image_167.png)

![](image_168.png)

## 整体架构

## AI基建 LLM 会话存储 多轮对话 模型切换 提示词

工具层 代码检索 检测层 编译检测 逻辑检测 AST检测 大模型检测

评测 结果标注 看板 回测 报告

自 进 化 Agent

## 源代码拉取 提交MR 流水线调用

开关治理Agent整体架构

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

## AI Native：全生命周期

### 之前工作的局限

之前做的所有工作，其实都集中在开关生命周期的最后一个环节——"删除ffi，这是很片面的

真正的AI Native开关治理，应该覆盖开关的全生命周期

### 智能创建 在需求研发阶段，就让AI参与进来

AI根据需求场景，判断是否需要使用开关 判断开关的作用（灰度放量、功能回滚等） 给开关打上分类标签

预设开关的下线时间和条件 把脑子里的经验，沉淀下来作为AI的上下文 创建之初，就具备ffi可自动治理ffi的属性 智能删除 基于创建时的上下文，自动删除 根据开关的预设条件 根据业务迭代情况 根据用户使用数据

自动判断开关是否已经无用 无需人工介入，自动完成下线和代码清理 实现开关的ffi自我消亡" 智能变更 智能灰度放量：根据风险等级，自动分级

智能自动巡检，变更过程巡检系统/业务指标 异常自动回滚 动态调权与智能熔断 AI参与变更计划，变更巡检，变更阻断

AI参与变更，避免人工忘记放量和巡检 人工变更伙伴

![](image_180.png)

![](image_181.png)

![](image_182.png)

# 总结与展望

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

![](image_187.png)

## 实践总结：Harness Engineering（驾驭工程）

![](image_188.png)

![](image_189.png)

![](image_190.png)

## 成果展示

### AI累计下线1500+开关，删除代码60000+行

### AI治理当前准确率在98%以上，AST引擎和AI引擎的拟合率在80%以上

![](image_191.png)

![](image_192.png)

![](image_193.png)

## AI时代的工程治理新范式

![](image_194.png)

![](image_195.png)

![](image_196.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_197.png)

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)
