<!-- Auto-extracted by KBase Mind from: 郭清沛-Ming-Flash-Omni：全模态统一大模型的关键技术与实践.pdf | 16226 chars -->

## Ming-flash-omni： 全模态统一大模型的关键技术与实践

## 郭清沛

### 蚂蚁集团百灵多模态基础模型技术负责人

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

## 多模态大模型发展趋势: 更多模态、理解生成一体化

模态

任务 多 模 态 单 模 态 理解 生成 理解生成统一

- 图文理解：Qwen-VL 系列（阿里通义）、 Kimi2.5（Moonshot）、 InternVL系列（上海AI Lab）、Seed-VL系列 （字节）
- 语音理解：QwenAudio系列（阿里通

义），Whisper

### （OpenAI） 主要覆盖图像、视频、

音频等两个及以上模态， 例如：

- Qwen-omni 系列
- 紫东太初（中科院）
- Longcat-Omni(美团) · 语音U\&G：Qwen-Omni （阿里通义）， Baichuan-Omni（百 川），MiniCPM-O(面

壁) · 图像U\&G：JanusPro(Deepseek)、Bagel （字节）、MetaQuery

(Meta) · 视频U\&G： OmniVideo(上海AI Lab）

- 图像生成：QwenImage (通义)、SD3、 Midjourney
- 视频生成：包括 seeddance（字节），

Veo （Google），

keling（快手），

- 语音生成： QwenTTS、Seed-TTS、 VoiceBox（Meta）
- 3D 生成：Genie 3 （Google） 多模态生成
- 生成视频&音频： Wan2.2-S2V(阿里通 义)、 HunyuanVideoFoley（腾讯）

跨模态生成

- OmniHuman-1.5（字节）
- Gemini 3,0 (Google)、

GPT-4o/GPT-5

（Open AI) · 蚂蚁 Inclusion AI：

Ming系列 ，开源领域 首个全模态理解与生 成统一模型 应用需求和技术发展将推动 多模态模型走向全模态理解和生成统一架构

从应用上看

- 未来超级入口的需要，人的自然交互形式是"认知"（理解）与 "表

达"（生成）的闭环，全模态的交互是人类感知物理世界的主要方 式(除触觉外)。 从技术上看, 统一的目标是"协同" 全模态统一大模型:

- 模态统一：音、视、图、文 模态协同理解;
- 任务统一ti：理解和生成任务协同

![](image_5.png)

![](image_6.png)

![](image_7.png)

## 全模态统一大模型相关概念和定义

### 原生多模态、全模态大模型、理解与生成统一、全模态统一大模型

![](image_8.png)

![](image_9.png)

![](image_10.png)

## 构建全模态统一大模型的核心挑战

全模态统一大模型的每一项 核心技术突破，都将引发行 业范式的深层变革

 模态统一-原生多模态 技术突破: 视觉感知成 为LLM的标配，消除语 言模型与多模态模型之 间的界限；

 任务统一-统一表征范 式的突破: 终结理解与 生成的长期割裂，实现 全模态能力的真正合一

![](image_11.png)

![](image_12.png)

![](image_13.png)

![](image_14.png)

![](image_15.png)

## Ming-flash-omni 全模态统一大模型的解决方案

### 基础问题 范式迁移

![](image_16.png)

![](image_17.png)

![](image_18.png)

## Ming-flash-omni 全模态统一大模型的解决方案

### 基础问题 范式迁移

![](image_19.png)

![](image_20.png)

![](image_21.png)

## Ming-flash-omni模态统一：跨模态融合架构

## Multi-Router[1]:融合模态特征，兼顾模态差异

基于MoE的跨模态融合架构：音、视、图、文协同训练 [1] Jing, L., Gao, Y., Wang, Z., Y., Wang, W., ... & Guo, Q. (2025). EvottioE: Expert Evolution in Mixture of Experts for Multimodal Large Language Models. AAAI 2026

[2] Gao, Y., Lan, W., Zhao, H.,, Liu, S., & Guo, Q. (2025). AnyExperts: On-Demand Expert Allocation for Multimodal Language Models with Mixture of Expert, CVPR 2026 similar expert distributions for image and text AnyExperts[2]: 按需激活，每个token重要度不同,何必强制统一K? 效果对比: Multirouter v.s Single Router

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

## Ming-flash-omni模态统一：跨模态融合架构

**基于MoE的跨模态融合架构： 音、视、图、文协同训练**

[1] Gao, Y., Lan, W., Zhao, H.,, Liu, S., & Guo, Q. (2025). AnyExperts: On-Demand Expert Allocation for Multimodal Language Models with Mixture of Expert, CVPR 2026

AnyExperts[1]: 按需激活，每个token重要度不同,何必强制统一K? 可视化 重要token 效果对比: TopK v.s AnyExperts

![](image_29.png)

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

![](image_34.png)

## Ming-flash-omni 全模态统一大模型的解决方案

### 基础问题 范式迁移

![](image_35.png)

![](image_36.png)

![](image_37.png)

## Ming-flash-omni模态统一: 音、视、图、文模态协同训练

### 全模态协同训练[1]

 各模态的数据量不同  任务复杂度不同，收 敛速度不一致

数据配比/训练阶段规划 +

[1] Guo, Q., Song, K., Feng, Z., Ma, Q., Gao, S., ... & Zhou, J. (2025). M2-omni: Advancing omni-mllm for comprehensive modality support with competitive performance.

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

## Ming-flash-omni 全模态统一大模型的解决方案

### 基础问题 范式迁移

![](image_43.png)

![](image_44.png)

![](image_45.png)

## 模态统一训练范式迁移: 原生统一方案

早期多模态融合（即使在较低 视觉 Token 比例下）能让模 型更自然地学习平衡的表示， 从而获得最佳的全模态性能。

## [1]

[1]Team, K., Bai, T., Bai, Y., Bao, Y., Cai, S. H., Cao, Y., ... & Shang, Z. (2026). Kimi K2. 5: Visual Agentic Intelligence.

![](image_46.png)

![](image_47.png)

![](image_48.png)

## 构建全模态统一大模型的核心挑战

![](image_49.png)

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

## Ming-flash-omni 全模态统一大模型的解决方案

![](image_54.png)

![](image_55.png)

![](image_56.png)

## Ming-flash-omni : 全模态理解和图像/语音生成任务统一

### 1）集成生成任务同时，保持理解效果 2） 实现理解能力促进生成

[1] AI, I., Gong, B., Zou, C., Zheng, D., Yu, H., Chen, J., ... & Huang, Z. (2025). Ming-lite-uni: Advancements in unified architecture for natural multimodal interaction.

[2] Xu, J., Guo, Z., He, J., Hu, H., He, T., Bai, S., ... & Lin, J. (2025). Qwen2.5-omni technical report. 分阶段训练：全模态理解侧训练+ 生成侧训练

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

## Ming-flash-omni : 图像理解和生成任务统一存在的问题

### Ming-flash-omni 基于Meta-Query方案的图像生成 获取的是高层语义，缺乏细粒度、结构及文字信息：

图像生成和编辑任务 细粒度视觉知识（属性、空

间关系）无法有效传递至生 成端。 缺乏端细粒度感知 图像编辑任务 缺乏 参考图 结构化信 息，ID难保持 缺乏ID保持及参考图

结构理解能力 文字生成 语义 -\> 文字 缺乏低层特征 缺乏高保真文字生成能力

![](image_62.png)

![](image_63.png)

## Ming-flash-omni : 图像理解和生成任务统一解决方案

### 一种理解和生成的统一表达: 生成式分割 即 编辑

### 构造理解和生成的统一目标，

提升生成侧细粒度感知能力

核心思路 精确编辑依赖

### 精确感知 准确编辑物体，必须先精确感知其边界——感知

成为生成的前提条件。 编辑质量提供理

解监督信号 生成质量直接反映理解精度，两者优化 目标自然统一。 获得精细空间

**语义控制**

有效解决文本到图像生成中的组合性难 题。

解决方案

**图像生成和编辑任务**

细粒度视觉知识（属性、空

间关系）无法有效传递至生

**成端。 缺乏端细粒度感知**

![](image_64.png)

![](image_65.png)

### Ming-flash-omni : 图像生成和理解任务的协同

### 指代分割任务 图像编辑任务 一种理解和生成的统一表达: 生成式分割 即 编辑, 分割任务 -\> 图着色任务(图像编辑任务)

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

![](image_71.png)

## Ming-flash-omni : 图像理解和生成任务统一解决方案

### 图像编辑任务 缺乏 参考图 结构化

### 信息，ID难保持

缺乏ID保持及参考图

结构理解能力 文字生成 语义 -\> 文字 缺乏低层特征 缺乏高保真文字生成能 力 1 结构级信息流 参考图像 → VAE编码 → 与噪

声潜变量拼接 → 自注意力增强 参考图结构和身份一致性

2 语义级信息流 参考图像 → 可学习查询 token → 全局语义编码 → 提升编辑内

### 容保真度与准确性 ByT5编码 进行字节级编码

表示 条件融合 与可学习查询

**token结合输入 Prompt提取**

从用户Prompt提

取文字内容 像素渲染 生成像素级精确 文字

Glyph特征 生成字形特征表示

**解决方案 ID保持：双信息流设计**

高保真文字生成：Glyph-ByT5路径

![](image_72.png)

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

## Ming-flash-omni : 语音理解和生成任务统一解决方案

### 基于连续自回归的极简架构，实现在一句话音色克隆

中，对于方言、情绪、语速、语调、音量的细粒度控 制，并且支持长播客生成，实现数学、化学公式的正确 朗读

方言控制

· 只需提供任意一句话即可克隆音

色，说出地道的粤语和四川话

### · 在 WSYue-TTS-Eval 和 WSC-TTS- Eval 上的粤语和四川话生成准确

率 96% 和 86% 情感控制

- 一句话音色可控支持通过指令来控制音频

**的喜怒哀乐**

### · 在 CV3-Eval Emotional 上的平均 acc 为 78%，高于 CosyVoice3；

- 中性情感prompt音频生成带情感的音频效 果突出 音色设计

### · 支持自然语言定义音色

- **内置 100+ 精品音色、以及经典角色音**

色，无需 prompt 音频，直接获得音色 矩阵

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

## Put it all together: Ming系列能看、能听、能说、能画的全能AI

### 首个模态支持上全面对标GPT4o的开源模型ti输入音频、视频、图片、文本，输出文本、图片、语音

## Image Understanding

Video Understanding Image Generation Audio Generation

Audio Understanding

Ming-lite-omni Qwen2.5-Omni

MetaQuery-XL Janus-Pro 7B Kimi-Audio Qwen2.5-VL

Audio Chat

粤语：麻烦介绍一下杭州 杭州有着悠久的历史，如西湖、 灵隐寺、雷峰塔等著名景点 Image Editing

Make the sheep wear tiny glasses

Image Generation

Image Style Transfer

A photo of a toaster A photo of a cake Kawaii

Video Chat Q: 请描述视频内容 A: 视频中一位女性 正在做瑜伽 Visual Grounding

GUI Understanding

OCR Q: Where is the Shih Tzu in the image?

Answer in [x0, y0, x1, y1] format. A: [0, 608, 100, 923]

Q: In the given image, could

you find and tell me the coordinates of search bar?

Aticlick(x=0.384,y=0.082)

日期：2016-12-01

18:14

机号：039单号： 000056

收银员：0121

货号 数量单价 金额

味全每日C胡萝卜蔬果 原汁300ml

146838 16.00 6.00

Ming-Omni Ming-lite-omni v1.5

![](image_81.png)

![](image_82.png)

![](image_83.png)

![](image_84.png)

![](image_85.png)

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

![](image_98.png)

## Put it all together: Ming系列能看、能听、能说、能画的全能AI

### 首个模态支持上全面对标GPT4o的开源模型ti输入音频、视频、图片、文本，输出文本、图片、语 音

### �Model Scaling? 是否随着模型尺寸增大，全模态 理解和生成效果提升?

 GitHub: https://github.com/inclusionAI/Ming  Hugging Face: https://huggingface.co/inclusionAI/Ming- flash-omni-2.0  ModelScope: https://www.modelscope.cn/models/inclusionAI /Ming-flash-omni-2.0

![](image_99.png)

![](image_100.png)

![](image_101.png)

![](image_102.png)

## Model Scaling: Ming-Flash-Omni

### 首个千亿参数规模的开源全模态统一大模型

![](image_103.png)

![](image_104.png)

![](image_105.png)

![](image_106.png)

## Ming-flash-omni 全模态统一大模型的解决方案

![](image_107.png)

![](image_108.png)

![](image_109.png)

## 任务统一：Ming在统一模态表征的探索

### MingTok[1] MingTok-Audio[2] 语音和图像可以使用相同的

### 泛式实现统一表征：

[1] Huang, Z., Zheng, D.,... & Zhou, J. (2025). Ming-UniVision: Joint Image Understanding and Generation with a Unified Continuous Tokenizer. [2] Yan, C., Jin, H., ... & Huang, Z. (2025). Ming-UniAudio: Speech LLM for Joint Understanding, Generation and Editing with Unified Representation.  用连续表征对理解和生成任务效果最好  Latent 低维表征做自回归输出  Semantic高维表征做自回归输入

![](image_110.png)

![](image_111.png)

![](image_112.png)

![](image_113.png)

![](image_114.png)

## 构建全模态统一大模型的核心挑战

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

### Ming-flash-omni : 训练优化-数据异构/模型异构

![](image_120.png)

![](image_121.png)

![](image_122.png)

### Ming-flash-omni : 训练优化-数据异构/模型异构

## Audio Vision

## Sequences with diff-length

Packed sequences

### 30 gpu, PP:3 DP:10

### Encoder Forward Encoder Encoder-F Encoder Backward

**90 gpu, PP:3 DP:10**

### Encoder-B LLM 360 gpu, PP:5 EP:8 DP:9 LLM

Projector vision token padding token

**sequence**

grad activation 针对非对称架构带来的流水线气泡，采用

**灵活并行策略（Flexible Parallelization）独**

立配置组件参数，实现端到端训练效率

69.7%提升 。

![](image_123.png)

![](image_124.png)

## 百灵ttiing系列开源后在社区受到了广泛关注

### 多模态大模型Ming-Omni 开源的多个版本在huggingface同类模型趋势榜单(any to any)位列榜首， 并入选huggingface热点论文榜。

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

### Ming-flash-omni : 图像生成能力展示

![](image_130.png)

![](image_131.png)

![](image_132.png)

### Ming-flash-omni : 语音合成能力展示

### 基于构造高质量方言生成数据集构建， 通过文本指令来生成地道的方言 跨语种方言生成 情感风格音色设计 方言音色设计 基于高质量audio caption指令数据，实现多样化的音色设计能

### 力，从方言到情感、到角色，细粒度打造目标音色

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

## Ming-flash-omni Skill：让 OpenClaw能看、能听、能说、会画

## 体验升维，具备活人味的 专属数字管家

## One Skill is ALL you need

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

## Ming-flash-omni 应用：给 OpenClaw 装上眼耳嘴和身体

### name: generate_my_photo

description: Generate photos of me (the

```
assistant) in various locations using
my reference image (me.png) and the
```

```
image_text_to_image skill. Append a
voice message. Ming-Omni API
User: 在吗？发一张照片来
```

### Image edit: image_text_to_image text_to_speech

### (语音) 看，我在旅

### 游呢 Load Skill 一键接入生图、语音功能 API: https://zenmux.ai/inclusionai/ming-flash-omni-2.0

![](image_143.png)

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

## Ming-flash-omni 应用：给 Claude code /OpenClaw装上眼耳嘴和身体

![](image_149.png)

![](image_150.png)

![](image_151.png)

# THANKS

## 统一全模态，不只是"把模态放在一起" 而是让架构、算法、训练、工程一起闭环

### 蚂蚁百灵 Ming 系列全模态模型

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

![](image_156.png)
