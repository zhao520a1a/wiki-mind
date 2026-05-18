<!-- Auto-extracted by KBase Mind from: 石孝钢-京东零售 AIGC 百亿素材供给实践.pdf | 10419 chars -->

## 艺术·技术·算术： 京东零售 AIGC百亿素材供给实践

### 石孝钢 京东零售 产品经理

从生成能力到规模化生产系统

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

![](image_5.png)

## 目录

### · 引言：电商AIGC应用落地，不只是生成问题

· 艺术：美学到生产力的量化

· 算术：ROI视角下的Token经济学

· 落地：从架构到业务 "双引擎"产品矩阵

· 总结&展望

· 技术：跨越Demo到生产的鸿沟

![](image_6.png)

![](image_7.png)

![](image_8.png)

## Nano Banana很强，接上API就算落地应用吗？

###  生成量？成功率？  可用率？总成本？  对生意有多大帮助？

![](image_9.png)

![](image_10.png)

![](image_11.png)

![](image_12.png)

## 平台级的AIGC应用落地挑战

## 百亿动销商品 \* 十余种素材类型 \* 高频促销活动

![](image_13.png)

![](image_14.png)

![](image_15.png)

## 引言-电商AIGC应用落地，不只是生成问题

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

## 电商AIGC应用落地，不只是生成问题

### 生意问题

控制问题 体验问题 输入需求 模型/系统 输出结果

评测基准 ｜ 模型编排 ｜ 交付确定性

平台/品牌规则 ｜ 美学指引｜品类知识 投入产出 ｜ 数据飞轮 ｜ 精细化管理

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

## 一个统一框架 & 一套落地系统

## 技术 艺术 算术

产品化 统一承载 & 上下游工作流融入 怎么做 Doing things right

做什么 Doing right things 值得吗 Worth doing

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

## 艺术：美学到生产力的量化

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

## 审美陷阱，好看 = 好卖 ？

###  传统 IAA 工作：美学打分、质检去劣  痛点：审美语境下的高美学分数与购物语境下的高点击转化适配度低

![](image_43.png)

![](image_44.png)

![](image_45.png)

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

## 电商的多样性需求难以用统一审美标准评价

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

## 电商务实设计维度聚焦

0 1 2 3 4 5 商品 场景 信息 情绪 促销 0 1 2 3 4 5 商品 场景 信息 情绪 促销 0 1 2 3 4 5 商品 场景 信息 情绪 促销 0 1 2 3 4 5 商品 场景 信息 情绪 促销 0

1 2 3 4 5 商品 场景

信息 情绪 促销  将素材设计要素拆解为 [商品x场景x情绪x信息x促销] 5维蓝图

 美学&合规解耦：合规&一致性等红线指标解耦至可控生成阶段控制&质检

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

![](image_72.png)

## [美学评价] 转为 [数据驱动的学习探索] 范式

Max ΔROI 策略 生成 A/B 实验 知识 蒸馏 观察 思考 行动 0 1 2 3 4 5 商品 场景 信息 情绪 促销  数据驱动：基于场域x品类的优质素材分布作为探索起点，自动化进行观察-思考-行动的探索迭代

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

## 美学系统成为大脑, 决定 [做什么]

###  快慢思考系统兼顾任务的效率和质量：[系统一 肌肉记忆]\*[系统二 深度推理]

 优化目标：log

### 푋� �� 푋�푏푎� 相对基线的XTR提升

① 系统一

快思考 肌肉记忆 (简单任务快速处理)

任务请求 1、商品图文信息Fsku 2、请求意图 I int 3、任务上下文Extt ② 系统二 慢思考 深度推理

（意图强化PE ） 命中 任务张量 St 1、商品图文信息Fsku 2、任务提示词Pt 3、5维设计蓝图 dt 4、任务上下文Extt+1 知识张量 Nt 1、品类x场域TOP素材

2、用户行为偏好 3、时间-节庆大促 是 否

美学系统 生成系统 分发系统 XTR feedback  明确意图  简单指令  模糊意图

 多路径任务  前置系统一失败任务  未收敛训练任务

![](image_78.png)

![](image_79.png)

![](image_80.png)

## 技术：跨越Demo到生产的鸿沟

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

## 能生成 ≠ 能交付

Demo：抽卡成功就是胜利 生产：出街素材出错就是事故

### 10次中有1次Good Case 100次中有1次Bad Case

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

| “万能模型”只是美好的愿景 |  |
| --- | --- |
|  | ReferenceNet |
|  | ControlNet |
|  | Segment |
| 端到端 | ≠ 最优解 |
| MOE | ≠ 万能解 |
| 工程编排 | \> 万能模型 |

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

## [Hardcoding] 转为 [分层模型矩阵+智能调度]模式

###  分层模型矩阵：将执行链路拆解为4个核心阶段，每个阶段都有n个可选模型(成本&效果不同)  智能调度网络：基于模型节点能力&负载情况，在��=1 4 ��动作空间中输出DAG执行路径规划at

前处理节点 生成节点 后处理节点 质检节点 智能 调度 网络

### · 能力定义

- 实时负载ρ
- I/O成本

### · SLA时延 任务张量 St ,Pt ,dt

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

## 能力涌现\#1

### TooBad\!-节点质量可用率过低 (Not)GoodEnough\!-降级节点质量足够好

### Skip\!-端到端架构折叠

### CatchAllfi柔性容灾降级 TooHard\!-超出当前系统能力 智能 调度 网络

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

## 执行层模型路由系统成为手, 决定【怎么做】

###  优化目标：通过率&算力消耗综合最优Vtt

low

任务张量 St 1、商品图文信息Fsku 2、任务提示词Pt 3、5维设计蓝图 dt 4、任务上下文Extt+1 是 否 执行系统

feedback 美学系统 智能调度网络 执行生成&质检 通过 分发系统

XTR Too Hard 是 否

![](image_116.png)

![](image_117.png)

![](image_118.png)

## 组织协同的契约

### 评测集构建 可用率跟踪

效果数据回流打通 调度链路建设落地实现

高可用&资源优化 优化每个节点的

模型效果、速度、推理成本 工程 产品 算法

![](image_119.png)

![](image_120.png)

![](image_121.png)

## 算术：ROI视角下的Token经济

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

## 0 2 4 6 8

### 效果

成本 吞吐 不可能三角 不谈算力成本的AIGC提效，都是耍流氓 所有技术决策本质上是Q-T-C的博弈

### 效果

更好的效果，就要更大参数量的模型 成本高、吞吐低

成本 要控制成本，就不能无限制堆卡

也同时要压缩模型参数规模 吞吐

### 更大的吞吐量，要堆卡的同时

还要控制推理强度、步数

精细化运营-AB实验 实时素材填充

### 批量素材治理

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

## 系统整体优化目标：业务回报\>生产成本

### 业务乘数 XTR净提升(相对品类基线) 算力支出

###  算力预算：通过业务乘数vt调控，在实际应用场景中，以商品或展位的曝光获取能力做等效  北极星指标：奖励函数的最大化  能力涌现\#2：算力闲时的普惠&峰值周期的重保

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

## 从架构到业务

## —— 具象化落地的"双引擎"产品矩阵

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

## 两层产品体系

### 上层：探索引擎

独立可交互的设计智能体，业务Case收集&美学系统优化 下层：增长引擎 嵌入工作流的"生成微服务"，执行系统的极限运筹

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

## 探索引擎 —— 独立可交互的"设计智能体"

图像/视频素材生成 AI模特库 A/B试验投放 知识沉淀

生产效率提升90%+，成本降低超99% 200+AI模特永久免费，千人千面能力验证 A/B试验效率提升90%+，生成即可投放 品类tt场域知识洞察、HardCase样本沉淀

Oxygen Vision官方链接：https://ai.jd.com/

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

![](image_163.png)

## 增长引擎 —— 嵌入工作流的"生成微服务"

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

![](image_168.png)

![](image_169.png)

![](image_170.png)

## 1000w+ +29%

## AIGC素材日供给量 A/B实验XTR指标

### 阶段性成果 100w+ 服务商家数量

![](image_171.png)

![](image_172.png)

![](image_173.png)

## 总结&展望

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)

## · 行业卷模型，业务卷ROI

## · 素材供给，正在从"面向人"到"面向Agent"

## 展望未来

![](image_180.png)

![](image_181.png)

![](image_182.png)

# THANKS

### 技术·艺术·算术

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

![](image_187.png)
