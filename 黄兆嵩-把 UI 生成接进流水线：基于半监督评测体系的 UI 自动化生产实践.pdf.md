<!-- Auto-extracted by KBase Mind from: 黄兆嵩-把 UI 生成接进流水线：基于半监督评测体系的 UI 自动化生产实践.pdf | 15432 chars -->

## 当UI生成接进流水线:

## 基于半监督评测体系的 UI自动化生产与投放实践

### 黄兆嵩

### 蚂蚁集团

![](image_0.png)

![](image_1.png)

![](image_2.png)

### 目录 01 02 03 04 05 序章：新时代体验技术面临的变革

**第一章：如何生成高质量UI 第二章：如何在LUI中应用AI生成 第三章：如何实现有效的监督 & 迭代优化 总结与展望**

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

![](image_14.png)

![](image_15.png)

![](image_16.png)

![](image_17.png)

![](image_18.png)

## 新时代体验技术 序面临的变革

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

时代体验技术面临的变革新

1\. GUI供给无法满足需求，CLI用户体验受损 序章 第1阶段

### 「不同需求」 第2阶段

「不同数据」 第3阶段

### 「不同用户」 不同阶段的千人千面需求

部分主流Chat APP

UI 仍处于「以文本为主的初级阶段」 & 初级阶段 LUI

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

时 代 体 验 技

### 术

面 临 的 变 革 新

### 2\. From 传统的预研发模式 To 自动生成的几个典型场景 & 仍然面临的挑战

### 序 章 产品POC

「需求」To UI

前端实现

「Design」To UI

自动生产

「Data」To UI

生产上 - "不会用、完不成、不通过" 迭代上 - "效果怎么优化？效果优化了吗？"

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

### 如何生成高质量UI 第一章

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

成高质量界面生

## 3\. 为了构建流水线，痛苦的Prompt研发过程

### 第一章

- 每个prompt上千字 - 版本管理 - 多人合作写一个prompt - 改动牵一发而动全身

"我服了，每次改prompt像在写短篇小说"

WORKBENCH 「Prompt 工作台」

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

成高质量界面生

## 4\. 定义/调试 「UI生成链路」的工作台

## 第一章

WORKBENCH 「Prompt 工作台」

![](image_47.png)

![](image_48.png)

![](image_49.png)

成高质量界面生

## 5\. 辅助编辑、辅助Mock、辅助调试

## 第一章

## 数据绑定

变量定义 试运行 调试预览

- 数据属性绑定 - 自动生成Mock - 自定义数据格式
- 单次 /批量试运行 - 生成结果可视化
- 回顾与对 比 链路编辑 Prompt 编排
- 模块化增删 - Prompt copilot - 多模态 「

」 「 」 「 」 WORKBENCH 「Prompt 工作台」

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

成高质量界面生

6\. UI生产线 第一章 Chat 工作台

单个UI生成/精修

生产流水线 批量生产

WORKBENCH 「Prompt 工作台」

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

生 7. 高产量流水线上通常不会有人工精心编写的产品设计文档

### PROMPT OPTIMIZER

「需求改写」 - 一句话需求、没有产品、交互设计 - 界面布局和交互凌乱 - 功能不全 - 只能说刚刚达到用户需求（及格分） "这个是快速验证的项目，没有产品文档"

成高质量界面 第一章

![](image_60.png)

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

前 后 成高质量界面生 8. 需求改写 -更缜密的业务逻辑 -和合理的页面布局

**第一章**

PROMPT OPTIMIZER

「需求改写」 "根据数据生成一个账单页面"

{

"suggestContentId":1, "userIntent":"查询当前及未来账单详情， 包括待还金额、消费明细、未入账交易和退 款状态",

"suggestService":…

} 带知识库 的 Agent

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

**成 高 质 量 界 面 生 9. 需求改写。更多案例 第 一 章**

前 后

PROMPT OPTIMIZER 「需求改写」 前 后

**"帮我做一个To-Do List" "帮我做一个中老年用户运动步数统计展示页"**

### Gemini 3

Claude 4.5

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

生 10. 设计稿还原总得修改

### COMPONENT DETECTOR 「组件检测」 - 布局不对 - 位置有偏差 - 视觉走差容易遗漏

设计稿还原 - "细节上有偏差"

成高质量界面 第一章

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

成 高 质 量 界 面 生 11. 基于2w+UI标注数据集训练「组件检测」模块， 还原位置、布局更加精准

第 一 章

COMPONENT DETECTOR 「组件检测」 生成链路 后 前 Claude 4.5

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

![](image_87.png)

前 生

12\. UI检测+无多模态能力模型。执行设计稿还原效果 COMPONENT DETECTOR 「组件检测」

后 Kimi k2 成高质量界面 第一章 设计稿

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

成高质量界面生 13. 基于组件检测的 还原度比对功能

### 第一章

COMPONENT DETECTOR 「组件检测」

质量走查 辅助标注 异常检测

![](image_93.png)

![](image_94.png)

![](image_95.png)

成高质量界面生

### 13\. AI生成的页面难以达到业务产品的视觉质量要求

### 第一章

STYLE RETRIEVER 「风格召回」 - Mac 表情包 - 不符合预期的 圆角、阴影

- 字体、 大小
- 蓝紫

色渐变

- 五颜六 色的ICON "你这个上不了线啊"

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

成高质量界面生 14. 管理业务设计风格的仓库与自动录入

## 第一章

STYLE RETRIEVER 「风格召回」

RAG +生成链路

![](image_101.png)

![](image_102.png)

![](image_103.png)

成高质量界面生 15. 风格应用效果

第一章

## STYLE RETRIEVER 「风格召回」

"根据数据生成一个账单页面"

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

成高质量界面生 16. 风格狂暴 - 提供千张优质UI风格模版库 第一章

**STYLE RETRIEVER 「风格召回」 需求重写 "帮我设计一个淘宝球鞋商品的详情页" 用户输入**

"扁平化、移动端、商品页面、促销"

RAG & 重排序 选取参考

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

### 如何在LUI中应用AI生成 第二章

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

生 17. UI生成在AI应用落地的双重挑战

## STREAM RENDER

### 「流式渲染方案」

**"怎么这么慢" 成于 LUI 应用 第二章**

边输出边渲染 / 减少输出内容 增加复用率

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

生 18. 等待智能体输出 & UI生成输出

## STREAM RENDER

「流式渲染方案」

成于 LUI 应用 第二章 渲染引擎 业务智能体 用户

### LUI 界面 UI生成

HTML代码输出 能不能减少输出内容？

![](image_136.png)

![](image_137.png)

![](image_138.png)

生 19. 实时生成UI - 流式输出协议

**STREAM RENDER 「流式渲染方案」**

渲染引擎

### Skill

**业务智能体 用户 LUI 界面**

流式输出协议

终端方案的流式输出协议 流式生成渲染效果

- 组件引用
- 动态渲染

## 成

于 LUI 应 用

第 二 章 边输出边渲染 / 减少输出内容

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

生 20. 实时生成UI - 流式解析输出，最后添加逻辑

## STREAM RENDER

**「流式渲染方案」**

成于 LUI 应用

**第二章**

渲染引擎

Skill

业务智能体

## 用户

LUI 界面

流式输出协议

渲染逻辑 最后执行script 设置缓冲区 边输出边渲染 / 减少输出内容

![](image_143.png)

![](image_144.png)

![](image_145.png)

生 21. 实时生成UI - 先加载资源、然后开始渲染

## STREAM RENDER

「流式渲染方案」 成于 LUI 应用

## 第二章

第一阶段 加载资源/初始化 第二阶段 流式渲染

**渲染引擎 Skill**

业务智能体

用户

LUI 界面 流式输出协议 边输出边渲染 / 减少输出内容

![](image_146.png)

![](image_147.png)

![](image_148.png)

![](image_149.png)

![](image_150.png)

成于 LUI 应用生

**22. 后端往前端传递的消息协议 第二章**

## STREAM RENDER

「流式渲染方案」 增量协议 - 补全web结构

- Diff + 增量协议 传输
- 解析渲染

**渲染引擎**

Skill

业务智能体

用户 LUI 界面

流式输出协议

边输出边渲染 / 减少输出内容

![](image_151.png)

![](image_152.png)

![](image_153.png)

HTML代码的改进 方案

**成于 LUI 应用生 23. 实时生成UI - HTML or React 代码生成方案 第二章**

STREAM RENDER

「流式渲染方案」

## 渲染引擎

Skill

业务智能体

用户 LUI 界面 流式输出协议 边输出边渲染 / 减少输出内容

![](image_154.png)

![](image_155.png)

![](image_156.png)

![](image_157.png)

成 于 LUI 应 用 生

## 24\. 实时生成UI - 更多产物类型的例子

第 二 章

**STREAM RENDER 「流式渲染方案」 渲染引擎 Skill 业务智能体 用户**

LUI 界面

流式输出协议 终端DSL方案 「账单」 Web DSL方案 HTML / React方案

边输出边渲染 / 减少输出内容

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

生 25. UI生成-召回方案 存量数据都有

## RUNTIME RENDER

**「TOC 运行时渲染方案」 成 于 LUI 应 用 第 二 章 增加复用率 如何给 不同的用户 在不同场景下 购买同一个商品时，展示不同的页面**

相似的人 买相似的产品，可以用同一组页面

![](image_163.png)

![](image_164.png)

![](image_165.png)

![](image_166.png)

成 于 LUI 应 用 生

## 26\. UI生成-召回方案 借助UI仓库，实现秒级响应、一人N面

**第 二 章 RUNTIME RENDER 「TOC 运行时渲染方案」**

如何给 不同的用户 在不同场景下 购买同一个商品时，展示不同的页面

数据冷启动 用户 UI 召回

- 用户特征
- 商品数据结构
- 日期特征
- 业务特征 增加复用率

![](image_167.png)

![](image_168.png)

![](image_169.png)

![](image_170.png)

![](image_171.png)

![](image_172.png)

![](image_173.png)

生 27. 解决方案总结

RUNTIME RENDER 「TOC 运行时渲染

**方案」 成于 LUI 应用 第二章**

边输出边渲染 / 减少输出内容 增加复用率

数据冷启动 UI 召回 UI 仓库 相似性过低

离线生成

渲染引擎 Skill 业务智能体 流式输出协议

- 组件引 用
- 动态渲染

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

![](image_181.png)

### 如何实现有效的监督 & 迭代优化 第三章

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

现有效的监督& 迭代优化实 28. 质量监督是UI生产到上线的关键关卡。

### 第三章 UI QUALITY ASSESSMENT 「UI评估」

"这个生成完，让我们产品把把关"

![](image_186.png)

![](image_187.png)

现有效的监督& 迭代优化实 28. 质量监督是UI生产到上线的关键关卡。

**第三章**

UI QUALITY ASSESSMENT 「UI评估」

"个人旅行足迹"

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

![](image_192.png)

1 现 有 效 的 监 督 & 迭 代 优 化 实 29. 规则体系

第 三 章

UI QUALITY ASSESSMENT 「UI评估」

Das A K, Mueller K. Misvisfix: An interactive dashboard for detecting, explaining, and correcting misleading visualizations

using large language models[J]. IEEE Transactions on Visualization and Computer Graphics, 2025.

官方提供规则 业务录入规则 对齐 遮挡 层级架构 主题色 文案风格 Major Issues 规则录入 2 违规 & 自动评价 3 报告输出 严重扭曲数据感知 或引入重大误解风 险的问题 （e.g., 误导性的 颜色编码、伪造 数据） Minor Issues 影响可读性或清晰

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_199.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

![](image_204.png)

![](image_205.png)

![](image_206.png)

![](image_207.png)

现有效的监督& 迭代优化实 30. UI自动化评估 & 人工标注

## 第三章

UI QUALITY ASSESSMENT 「UI评估」

\- 人审重合率：68.57% - 人审通过重合率：43.75%

\- 人审拒绝重合率：100%

![](image_208.png)

![](image_209.png)

![](image_210.png)

现有效的监督& 迭代优化实 31. 生成链路自动迭代流程

**第三章 UI QUALITY ASSESSMENT 「UI评估」**

## 自动迭代优化链路

上线下线、审核 触发

![](image_211.png)

![](image_212.png)

![](image_213.png)

![](image_214.png)

![](image_215.png)

## 总结与展望

**业务Agent 运行时渲染召回方案 生产平台 生成式UI链路调试平台 UI流水线生产平台**

基建 多模态知识库 大模型 数据库 视觉/评测模型 ……

流式渲染方案 生产 用户 & LUI应用 交互场景 工具集

## Skill 能力输出 风格化 组件检测 需求改写

流式渲染引擎 页面声明协议 增量消息协议 动态渲染器 优化 UI管理平台 UI仓库 UI评测 UI标注 UI审核 召回 支撑

![](image_216.png)

![](image_217.png)

![](image_218.png)

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)

![](image_230.png)

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

| 几 个想法 |  |  |
| --- | --- | --- |
| UI | UI | 交 |
| 生 | 生 | 互 |
| 成 | 成 | 形 |
| 的 | 的 | 态 |
| 动 | 内 |  |
| 机 | 容 |  |
| 需 | 组 | C |
| 求 | 件 | LI ？ |
| 驱 | 使 |  |
| 动- | 用 |  |
|  |  |  |
| 时 | 产 |  |
| 代 | 品 |  |
| 变 | 生 |  |
| 革 | 成 |  |

![](image_237.png)

![](image_238.png)

## 总结与展望

## TO BE SOON

提高生成质量

「链路调试工作台」&「工具」 应用到LUI 「流式渲染方案」&「UI 召回」

质量监督

「半监督质量评估」&「规则体系」&「自动迭代」 Claude Code Skill 集成

## 平台：

Claude Code 深度集成 & 产品个性化资源管理/知识库 READY

![](image_239.png)

![](image_240.png)

![](image_241.png)

# THANKS

## 黄兆嵩 山糕

### 蚂蚁集团

![](image_242.png)

![](image_243.png)

![](image_244.png)

![](image_245.png)

![](image_246.png)
