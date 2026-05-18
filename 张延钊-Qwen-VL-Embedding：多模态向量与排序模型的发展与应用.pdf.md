<!-- Auto-extracted by KBase Mind from: 张延钊-Qwen-VL-Embedding：多模态向量与排序模型的发展与应用.pdf | 11164 chars -->

## Qwen3-VL- Embedding: 统一多 模态表征与排序

## 张延钊 通义实验室算法工程师

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

目录 01 02 03 背景介绍：什么是表征与排序模型

### 方法介绍：模型、数据、训练与算法

### 结果介绍：评估与使用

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

## 将文本，图片等对象映射为向量，应用于检索、分类和聚类等NLP核心任务

### 背景介绍-Embedding模型是什么

### 检索

从大规模数据中找到最相关 的文本 聚类 根据文本相似度进行聚类、分 析 根据文本和标签的向量相似 度进行分类

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

## 1 词袋模型：早期统计方法，稀疏向量表示 TF-IDF / BM25

2 Skip-gram / CBOW word2vec：分布式词向量，捕捉语义关

系 3 预训练模型：上下文感知的深度表示学习 BERT / Sentence-BERT

Qwen3-VL- Embedding，Gemini- Embedding

大语言模型：统一多模态表征与排序

背景介绍- Embedding Model 历史

![](image_22.png)

![](image_23.png)

## 对比学习：拉近正样本距离，推远负样本距离

### 背景介绍- Embedding Model 训练过程

### Query 北医三院

### Positive

## Negative

### 北京大学第三医院

## 北京大学医学部

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

## Embedding检索 → Rerank重排序 → LLM生成

### 背景介绍- RAG范式下的Embedding与Rerank

Vector DB

Embedding

Model

Query Response

LLM

Retrieved

## contexts

Corpus Embedding

Model

Q Indexuery QP Ranking

Retrieved

contexts

![](image_28.png)

![](image_29.png)

### Cross-Encoder架构：Query和Document联合编码，捕捉深层交互关系 背景介绍- Rerank 模型介绍

![](image_30.png)

![](image_31.png)

![](image_32.png)

## 支持多种类型文本数据 背景介绍- Qwen3-Embedding/Reranker

代码 记忆

## 网页 法律条款 工具描述 本地知识库 Qwen3 Embedding/Reranker

![](image_33.png)

![](image_34.png)

## CLIP VS VLLM Based Embedding

### 背景介绍-多模态Embedding

这台车的售价？ MLLM model Image Encoder

Projector

LLM MLLM

CLIP model 这台车的售价？

单独处理文本/图片，无法建模混合模态输入关系 From scratch训练Image encoder，需要大量图文对数据 接受任意模态输入，直接输出向量 基于MLLM continue train，数据量需求更低

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

## 支持将文本、图像、视频的对象表征为向量，提供基于向量的相似度计算能力

### 背景介绍- Qwen3-VL-Embedding/Reranker

![](image_39.png)

![](image_40.png)

![](image_41.png)

## 方法-模型架构

### Qwen3-VL-Embedding  双塔模型  基座：Qwen3 VL Dense 模型

 表征获取方法：Last Pooling

 指令遵循 Qwen3-VL-Reranker  Cross Encoder

 基座：Qwen3 VL Dense 模型  分数获取方法：下一词预测为 yes 的概率  指令遵循

![](image_42.png)

![](image_43.png)

![](image_44.png)

### 总量3亿：文本1亿、代码1500万、图片1亿、视觉文档3000万、视频5000万

### 方法-训练数据组成

 总数据量：3亿  数据构成：  文本数据：1亿  代码数据：1500万  图片数据：1亿  视觉文档数据：3000万  数据来源  开源数据  内部数据  合成数据

![](image_45.png)

![](image_46.png)

![](image_47.png)

### 粗粒度质量过滤 → 细粒度类别标注→ 类别均衡采样 方法-数据合成

1\. 粗粒度质量过滤：过低分辩率、异常 宽高比、静态场景、损坏片段 2. 细粒度类别标注：

- A. 使用VLM标注图像、视频类别
- B. 过滤低置信度、低文本图像相关 性数据
- C. 类别均衡采样

![](image_48.png)

![](image_49.png)

### 图像(分类/问答/检索) + 视频(检索/分类/问答/片段) + 数据挖掘(召回/过滤/难负样本)

### 方法-数据合成 多任务数据合成

图像分类 图像问答 图像检索

视频分类 视频问答 视频检索 片段检索

数据挖掘  召回：基于 embedding 模型，重新用合成数据的 query 召回 candidate  过滤：  正样本过滤：过滤召回相关度低的正样本  负样本挖掘：基于正样本相关性分数选择难负样本

![](image_50.png)

![](image_51.png)

### 一阶段：完全基于合成数据，使用开源模型进行初步过滤，优化目标：对比学习 方法-训练策略-对比式预训练

![](image_52.png)

![](image_53.png)

![](image_54.png)

### 二阶段：Embedding: 多任务对比学习 | Reranking: 监督微调 | 高质量+合成数据 方法-训练策略-多任务对比学习

![](image_55.png)

![](image_56.png)

![](image_57.png)

### 三阶段：Reranker标注相关性 → 模型蒸馏 → 模型融合提升未蒸馏任务性能 方法-训练策略-(模型蒸馏+融合)

![](image_58.png)

![](image_59.png)

![](image_60.png)

### 多种负样本策略对比学习：批次内/难负样本/跨查询文档负样本 + 假负样本过滤 方法-优化目标

 多种负样本：  批次内其他文档作为负样本  查询自身的难负样本  查询与其他查询作为负样本  文档与其他文档作为负样本  对于分类任务：只使用难负样本  对于高质量多模态数据：只使用批次内负样本与难负样本  假负样本过滤

![](image_61.png)

![](image_62.png)

![](image_63.png)

![](image_64.png)

![](image_65.png)

### CoSent: 细粒度相关性 | Distillation: 学习reranker | SFT: 生成式微调

### 方法-优化目标

### CoSent Loss

 对 InfoNCE 的推广，适用于相关性标注更细粒度的时候

### Distillation Loss

 基于交叉熵，让 embedding 模型学习 reranker 的相似度评估

### SFT Loss

 基于生成式模型的监督微调优化目标训练 reranker

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

### MMEB-V2平均性能SOTA；图像检索、视频检索、视觉文档检索均SOTA 评估-多模态

![](image_71.png)

![](image_72.png)

![](image_73.png)

### 通用文本表征评估：MMTEB Qwen3-Embedding SOTA 评估 - MMTEB

![](image_74.png)

![](image_75.png)

![](image_76.png)

## 相较于Embedding模型进一步提升检索能力

### 评估 - Reranker多模态检索

![](image_77.png)

![](image_78.png)

![](image_79.png)

### Reranker在视觉文档任务上平均性能取得SOTA 评估 - 视觉文档检索任务

![](image_80.png)

![](image_81.png)

![](image_82.png)

## 支持截取维度与量化降低存储与计算开销（4-16倍存储成本降低）

### 评估-模型特性 - 维度截断与表征量化

 模型性能随截取的维度下降而下降，但在最开始的时候下降平缓；  可以通过截取维度与表征量化来降低部署时的存储与计算开销

![](image_83.png)

![](image_84.png)

![](image_85.png)

## 模型性能随输入视觉粒度提高呈上升趋势，但存在边际效应

### 评估-模型特性 - 输入视觉粒度

![](image_86.png)

![](image_87.png)

![](image_88.png)

## 文本分类任务 / 文本检索任务

### 使用样例 - 文本类型任务

 文本分类任务  文本检索任务

- 任务描述：将一篇新闻文章自动归类到预定义的主题类别中，如体育、科 技、财经、娱乐等。
- 输入： "昨日NBA总决赛迎来抢七大战，湖人队最终夺冠。"
- 标签： 体育
- 用户查询（Query）："身份证到期了怎么办理换证"
- 候选文本片段：
- 身份证换领指南：本人携带旧身份证、户口本到户籍所在地派出所申请…
- 如何补办丢失的学生证？需携带本人身份证到学校教务处填写申请表……
- 护照有效期不足6个月怎么办？建议尽快申请换发新护照（需携带身份证）……
- Top1： 文本 1："身份证换领指南：本人携带旧身份证、户口本到户籍所在地派出所申请换证，可 提前3个月办理。"

![](image_89.png)

![](image_90.png)

## 图像分类任务 / 图像检索任务

### 使用样例 - 图像类型任务

 图像类任务  图像检索任务 Instruct: 对给定的动物图片进行分类

Doc1: 猫（0.95）

Doc2: 狗（0.05）

Instructti寻找符合给定描述的图片 Query： 一个戴着红色帽子的人在 泥泞的道路上骑车 0.7 0.2

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

## 视频分类任务 / 视频检索任务

### 使用样例 - 视频类型任务

 视频分类任务  视频检索任务 Instruct: 对给定的电视节目进行分类 Doc1: 体育赛事（0.8）

Doc2: 新闻报道（0.1）

Instruct: 寻找符合给定描述的视频 Query: 棒球手击中了棒球

0.9 0.1

![](image_96.png)

![](image_97.png)

![](image_98.png)

![](image_99.png)

![](image_100.png)

### 视觉文档检索任务（OCR Free，更好的图像理解能力）

### 使用样例 - 视觉文档检索

Query：美国第三季度营收 Top1:

![](image_101.png)

![](image_102.png)

![](image_103.png)

### 短视频 / 电商 / 安防 等垂直领域应用

### 垂域多模态检索

## · 电商

Query: 北欧极简风格的浅灰色 布艺客厅沙发

- 安防 Query: 右下角的白猫
- 短视频 Query: 厨师在锅中翻炒的烹饪过程片段

![](image_104.png)

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

### ModelScope / HuggingFace / GitHub / API 如何使用

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

### 统一多模态表征与排序：架构、数据、训练、性能、开源

### 总结 01 统一多模态架构

基于 Qwen3-VL 构建 Embedding 与 Reranker，支持文本、图像、视频、视觉文档

### 02 大规模多模态训练

3 亿多模态数据，三阶段渐进式训练：对比预训练 → 多任务联合学习 → 蒸馏与融合

### 03 全面 SOTA 性能

MMEB-V2、MMTEB 等多项评估均取得最佳性能，视觉文档检索优势显著

### 04 开源可用

ModelScope / HuggingFace / GitHub / API 多渠道发布，支持维度截断与量化降低部署成本

![](image_118.png)

![](image_119.png)

### 统一多模态表征与排序

未来规划 01 全模态统一：文本，图像，视频，音频

02 效果/效率持续优化

03更多领域覆盖：自动驾驶，医疗图像，多模态记忆，…

04为人类检索场景服务-\> 为Agent 场景服务

![](image_120.png)

![](image_121.png)

# THANKS

## 感谢聆听

![](image_122.png)

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)
