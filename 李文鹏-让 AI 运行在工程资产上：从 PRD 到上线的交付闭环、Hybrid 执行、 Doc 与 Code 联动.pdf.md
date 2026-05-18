<!-- Auto-extracted by KBase Mind from: 李文鹏-让 AI 运行在工程资产上：从 PRD 到上线的交付闭环、Hybrid 执行、 Doc 与 Code 联动.pdf | 5398 chars -->

## 让 AI 运行在工程资产上 从 PRD 到上线的交付闭环

### 李文鹏

好未来 – 前端专家

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录

01 02 03 0 4 业内痛点、数据、趋势

SOP 六阶段实践

Harness 高 ROI 全景

从多人协同 – 全栈小队的转变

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

## 体感快了 20%，实测慢了 19%

### 用 AI 开发工具 ≠ 个人提效

![](image_18.png)

![](image_19.png)

![](image_20.png)

## 现状与共鸣：AI 写代码已不是问题

哈佛 联合 美国效能公司（518 家企业 、11.4万工程师、2亿记录） 代码量 +8.5% 任务耗时 -8.7% 功能交付量 ≈ 0 增长

### 国内某万人研发的公司调研 编码效率 +30% 到 40%

需求交付效率基本不变

### 用 AI 开发工具 ≠ 个人提效 ≠ 组织提效，从 PRD 到上线，每一环都可能是断点。

### Thoughtworks 交付周期中编码时间占比 40%

![](image_21.png)

![](image_22.png)

![](image_23.png)

## 行业趋势

他们的共同点：资产完备 + 验证闭环 + 新项目 概念层 顶级实践 Prompt Engineering → Context Engineering → Harness Engineering 从优化提示词，到管理上下文，再到构建 Coding Agent 运行的完整工程体系

OpenAI： 3~7 人团队、100 万行代码、5个月、零手写

### Stripe：每周 1000+ 可直接部署生产的 Agent PR

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

## 从提示词到工程体系

![](image_28.png)

![](image_29.png)

![](image_30.png)

## SOP 就是资产生产线

基座闭环 输入：代码变更 + Spec +

Design 输出：归档快照 + 基座回写 Release 输入：Diff + Spec

输出：Review 报告 + 测试建议

### Review

输入：项目代码 输出：MVP 基座 OnBoard 输入：PRD 输出：spec.md Spec

输入：Work Item 输出：代码 + 测试

Implement

输入：Spec + 基座 输出：Design + OpenAPI + Work Items Design & Plan

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## 解法：MVP 文档基座 + 自然生长

### 成本低 → 不改工作方式 → 团队顺手就用 → 自然进入 SOP 轨道

![](image_35.png)

![](image_36.png)

![](image_37.png)

## 解法：Spec 不是文档，是需求契约

正排期迭代延期数量降低到 0 用户故事 谁在什么场景下做什么事儿 功能需求 系统必须具备哪些能力

成功标准 做到什么程度算完 待确认项 全暴露但只有阻塞级打断工作流

流程改造：需求评审 → Spec Review（产研测共识 - 小时级）→ 技术评审（只聊技

### 术）

![](image_38.png)

![](image_39.png)

![](image_40.png)

## 从 Spec 到可执行设计

![](image_41.png)

![](image_42.png)

![](image_43.png)

## Work Item：Hybrid Execution 的前提

### 没有清晰的交接包，就没法决策谁来做

![](image_44.png)

![](image_45.png)

![](image_46.png)

## Hybrid Execution Protocol

Hybrid 不是ffiAI 能用就用ffi，是一个有判断标准的协作协议

### Agent 总成本 = 准备成本 + 验证成本 + 返工风险

![](image_47.png)

![](image_48.png)

![](image_49.png)

## 缺口门禁：Agent 执行前的自检

### 把ffiAI 乱写一通再人工返工ffi变成ffi先确认再动手"

![](image_50.png)

![](image_51.png)

![](image_52.png)

## Review：输入不只是 diff

AI 提的 PR，审核时间是人提的 4.6 倍

![](image_53.png)

![](image_54.png)

![](image_55.png)

## Review 输出：技术审查 + 测试补充建议

### 平均打回轮次：3 – 1.5，公共模块变更导致的线上bug数：0

![](image_56.png)

![](image_57.png)

![](image_58.png)

## 迭代归档：这次到底改了什么

![](image_59.png)

![](image_60.png)

![](image_61.png)

## 基座回写：文档自然生长的闭环

### 在条流水线上自然长出来的文档资产

![](image_62.png)

![](image_63.png)

![](image_64.png)

## 越治理，越高效

### 每次迭代都进化的文档资产和代码资产双飞轮

![](image_65.png)

![](image_66.png)

![](image_67.png)

## 飞轮效果/复利曲线

### 平台和工具会迭代，资产跟着团队走

![](image_68.png)

![](image_69.png)

![](image_70.png)

## 验证回路：AI 测试 AI 修复

![](image_71.png)

![](image_72.png)

![](image_73.png)

## 背景：模型能力跃升

![](image_74.png)

![](image_75.png)

![](image_76.png)

## 流程分级

### 流程的价值不在于存在，而在于匹配

![](image_77.png)

![](image_78.png)

![](image_79.png)

## 前后端分工到全栈小队

### 流程的价值不在于存在，而在于匹配

![](image_80.png)

![](image_81.png)

![](image_82.png)

## Harness 全景

Velocity is dead. Long live delivery.

### 在一个模型能力和生成速度人人都有的世界里，真正的竞争力是你团队的流程、资产、和最终交付的产品本身

![](image_83.png)

![](image_84.png)

![](image_85.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)
