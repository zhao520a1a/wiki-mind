<!-- Auto-extracted by KBase Mind from: 李云鑫-从 Copilot 到 Director：多模态智能体如何接管 AIGC 流程.pdf | 21749 chars -->

## 从Copilot到Director: 多模态智能体如何接管AIGC流程

## 李云鑫

计算机科学与技术学院 哈尔滨工业大学（深圳）

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

目录

### 01 AIGC智能化的挑战与路径

02 基座模型与核心技术突破

03 从 Copilot 到 Director

04 通用 AIGC 智能体的构想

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

# AIGC智能化的挑战与路径

![](image_18.png)

![](image_19.png)

![](image_20.png)

![](image_21.png)

![](image_22.png)

## 从工具堆砌到智能整合

### 技术红利：单点效率飞跃

文生图、文生视频等工具成熟，内容产出速度大幅提

### 升，单点生成能力爆发。 落地困境：流程繁琐反成负担

工具越多，创作越复杂，手动搭建工作流耗时耗力， AIGC从"解放"变为"消耗"。 核心本质：仍处于工具辅助阶段

当前AIGC缺乏真正的智能主导，更多是作为辅助工

具，尚未实现全流程自动化。 复杂的AIGC工作流：节点繁琐，操作门槛高

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

![](image_31.png)

## 以语言智能为核心的AIGC智能体

## 规划无逻辑

长叙事、结构化内容无整体思路，工具只 会单点执行，缺乏全局规划能力。

## 调用无统筹

多模态工具各自为战，无法用统一指令协 同，导致执行过程碎片化。

评估无标准 生成内容的连贯性、一致性不稳定，无法 自主校验，人工评估成本高。 核心解法：构建以语言智能为中枢的AIGC智 能体，不仅能精准理解我们的创作需求，还 能进行推理和规划，并向所有多模态工具发 出统一指令，实现全流程的智能调度。

![](image_32.png)

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

## 以语言智能为核心的AIGC智能体

##  构建一种能够处理多种模态（如文本、图像、视频、音频等）数据的多模态 智能体模型，支持复杂任务规划与长程交互式推理  设计高效的多模态智能体框架，旨在驱动智能体与复杂环境进行自主、深度 的交互，并实现基于经验的持续学习与性能进化

### 大模型智能体 智能体

### 系统 环境

### （应用实践） 基座模型 框架设计 推理规划

## 经验学习

![](image_45.png)

![](image_46.png)

# 支撑 AIGC 智能体跃迁的底层能力

### 基座模型与核心技术突破

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

![](image_51.png)

## 以大语言模型为核心，率先提出了多模态数据理解的多专家混合架构，

### 突破大模型跨模态协同交互瓶颈，构建了统一多模态理解大模型 模型架构 渐进式三阶段训练策略

Uni-MoE: Scaling Unified Multimodal Large Language Models with Mixture-of-Experts. IEEE TPAMI 2025

语言智能原生的全模态大模型 Uni-MoE-1.0

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

## 语言智能原生的全模态大模型 Uni-MoE-2.0-Omni

## 从统一多模态理解，迈向理解与生成兼备的综合型多模态大模型， 通过渐进式架构演进与训练，将大语言模型逐步拓展为全模态大模型

Dense LLM Audio Encoder Vision Encoder

### Text

### Audio Encoder

### Vision Encoder

**Text MoE-LLM Audio Encoder Vision Encoder Qformer MLP Codec Decoder VAE Decoder Audio Encoder Vision Encoder Codec Decoder Text**

Alignment Pretraining Expert Warmup SFT for MLP Mixture-of-Experts SFT & Annealing & RL Uni-MoE-2.0-Omni Audio & Image Training 大语言模型 全模态大模型

Uni-MoE 2.0: Scaling Language-Centric Omnimodal Large Model with Advanced MoE, Training and Data, 2025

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

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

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

![](image_99.png)

![](image_100.png)

## 语言智能原生的全模态大模型 Uni-MoE-2.0-Omni

## 从统一多模态理解，迈向理解与生成兼备的综合型多模态大模型， 通过渐进式架构演进与训练，将大语言模型逐步拓展为全模态大模型

### 模型架构 语音生成 图像生成

Uni-MoE 2.0: Scaling Language-Centric Omnimodal Large Model with Advanced MoE, Training and Data, 2025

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

![](image_112.png)

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

![](image_118.png)

![](image_119.png)

## 语言智能原生的全模态大模型 Uni-MoE-2.0-Omni

## 在85项基准评测中，Uni-MoE-2.0-Omni（75B Tokens）实现了最优或极具竞争力 的性能；在76项可对比任务中，超越 Qwen2.5-Omni（1.2T Tokens）逾50项

### z 关键优势领域

 视频理解8项任务平均提升 5%  全模态理解4项任务平均提升

### 7%

 视听推理任务最高提升 4%

### z 专项性能突破

 语音问答：5项任务上领先 4.3%

 长语音理解：词错误率降低 4.2%

 图像处理：5项指标上领先 7%

Uni-MoE 2.0: Scaling Language-Centric Omnimodal Large Model with Advanced MoE, Training and Data, 2025

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

## 语言智能原生的全模态大模型 Uni-MoE-2.0-Omni

## 自研并开源统一多模态大模型Uni-MoE系列，得到国内外同行的广泛关注

Uni-MoE 2.0: Scaling Language-Centric Omnimodal Large Model with Advanced MoE, Training and Data, 2025

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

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

![](image_149.png)

![](image_150.png)

![](image_151.png)

![](image_152.png)

![](image_153.png)

![](image_154.png)

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

## 智能体模型：模型构建

## UI-TARS: 通过引入统一动作建模、推理思维链以及迭代式在线强化学习，将通用 视觉-语言模型扩展为纯视觉驱动的GUI智能体模型，提升模型的规划推理能力

### 模型架构 动作空间 实验结果

UI-TARS: Pioneering Automated GUI Interaction with Native Agents, 2025 (Github Star 27K+, 单篇引用400+)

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

![](image_174.png)

![](image_175.png)

![](image_176.png)

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

## 智能体模型：迭代式强化学习

## VIPO-R1: 融合GRPO-Verifier-DPO循环的迭代策略优化，增强对采样数据的利用率 通过GRPO的主动探索和DPO的定向优化，提升推理逻辑的一致性和答案的准确性

VIPO-R1: Cultivating Video Reasoning in MLLMs via Verifier-Guided Iterative Policy Optimization, 2025

(Explore) (Target) (Direct)

![](image_191.png)

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

![](image_197.png)

## 智能体模型：迭代式强化学习

## · Uni-MoE-2.0-Think 在视觉数学任务上相较于监督微调变体实现平均4.5%的提升

## · Uni-MoE-2.0-Omni 能够在生成最终图像前输出完整的思维推导过程

### 实验结果 样例展示

### 模型推理能力稳定提升

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

![](image_204.png)

![](image_205.png)

## 智能体模型：多目标强化学习

## 针对模型工作流规划不准的问题，提出了多元奖励驱动的强化学习算法，构建了涵盖工 作流节点、结构和信息准确性的多元奖励机制，显著提升了智能体的工作流规划能力

ComfyUI-R1: Exploring Reasoning Models for Workflow Generation, 2025

多元奖励驱动的深度强化学习

多方面

工 作 流 推 理 模 型 节点匹配奖励 工作流结构奖励 信息准确性奖励

### 节点

### 工作流 信息 幻觉

学习 反馈 策略 梯度 优化 模型 节点F1 工作流F1 幻觉通过率 GPT-4o

（OpenAI） 0.50 0.29 0.70

### Claude 3.7 （Anthropic） 0.51 0.35 0.74 ComfyUI-R1 0.62 0.51 0.96 节点调用更准确，任务规划更合理，幻觉现象更少

我们的 7B 模型实现了 96% 的幻觉通过率；节 点级和图级 F1 分数，超越了采用闭源模型（如 GPT-4o 和 Claude 系列）的最先进方法。

![](image_206.png)

![](image_207.png)

![](image_208.png)

![](image_209.png)

![](image_210.png)

![](image_211.png)

![](image_212.png)

![](image_213.png)

![](image_214.png)

![](image_215.png)

![](image_216.png)

![](image_217.png)

![](image_218.png)

智能体模型：多目标强化学习 指令工作流和执行结果对比工作流和执行结果 指令 工作流和执行结果

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)

# 四大视觉生成智能体实践

### 从 Copilot 到 Director

![](image_227.png)

![](image_228.png)

![](image_229.png)

![](image_230.png)

![](image_231.png)

## 从辅助执行到统筹主导

## Director Copilot

基于多模态大模型的自主动画制作智能体， 从简短叙事指令中自动生成连贯、内容丰富 的可控动画视频，实现从创意到成片的全 流程自动化。 Anim-Director 面向 ComfyUI 的智能助手，自动推荐节点 与模型、一键构建可视化工作流，解决复杂 参数配置难题，已接入ComfyUI官方插件，

落地阿里国际、RunningHub AIGC云平

## 台。ComfyUI-Copilot

由导演、摄影、评审、后期制作四大智能体 协同工作，通过 MCTS 驱动的片段生成与 叙事感知选择，从纯文本输入生成全局逻辑 连贯、视觉一致的多角色、多场景动画长片。 Anittiaker 虚拟 3D 空间中的端到端电影自动化多智 能体框架，遵循创意开发、剧本创作、镜

### 头调度的工业化流程，实现从创意到虚拟

影片的全自动协作生成。 FilmAgent 视觉生成智能体实践

### 从简化操作到自主创作

## 从单点辅助到全流程主导

![](image_232.png)

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

![](image_237.png)

## AIGC 助手：ComfyUI-Copilot

## 提出多智能体AIGC助手ComfyUI-Copilot，以多模态大模型为核心，结合自研节点、 模型知识库及调试工具，实现工作流的自动化构建和调优

用户输入任务 模型检索知识 生成工作流 调试修复 结果验证

![](image_238.png)

![](image_239.png)

![](image_240.png)

![](image_241.png)

![](image_242.png)

![](image_243.png)

![](image_244.png)

![](image_245.png)

![](image_246.png)

![](image_247.png)

![](image_248.png)

![](image_249.png)

## AIGC 助手：ComfyUI-Copilot

## 开源影响 ComfyUI GitHub 研发的AIGC助手 ComfyUI Copilot 已作为原生插件被国际著名创

## 意设计软件ComfyUI官方集成 项目获得GitHub星标

### 4.8K，曾位居GitHub全站

### 热榜第1

### 演示视频

ComfyUI-Copilot的核心功能包括：工作流自动生成、ComfyUI工具问答、节点和

模型和推荐、Debug调试、参数寻优、提示改写等，显著降低ComfyUI使用门槛

ComfyUI-Copilot: An Intelligent Assistant for Automated Workflow Development. ACL 2025

![](image_250.png)

![](image_251.png)

![](image_252.png)

![](image_253.png)

![](image_254.png)

![](image_255.png)

![](image_256.png)

![](image_257.png)

![](image_258.png)

![](image_259.png)

![](image_260.png)

![](image_261.png)

## AIGC 智能体：电影智能体 FilmAgent

## 首个基于多智能体协作的电影生成框架

### 3D电影 工作室 俯瞰图 搭建3D虚拟电影片场，专业知识驱动的导演、 编剧、演员和摄像智能体

### 引入多智能体合作机制，通过协同反馈以提升 剧情的连贯性、动作的准确性、镜头的合理性

FilmAgent: A Multi-Agent Framework for End-to-End Film Automation in Virtual 3D Spaces. SIGGRAPH Asia 2024

![](image_262.png)

![](image_263.png)

![](image_264.png)

![](image_265.png)

![](image_266.png)

## AIGC 智能体：动画智能体 Anim-Director

## 首个基于多模态大模型的动画视频生成智能体

### 无需人工干预，多模态大模型管控视频生成所有过程， 细化、评估和迭代工具生成的内容 在视频的多个场景转换之间， 大幅提升了视觉连贯性和质量

Anim-Director: A Large Multimodal Model Powered Agent for Controllable Animation Video Generation. SIGGRAPH Asia 2024

![](image_267.png)

![](image_268.png)

![](image_269.png)

![](image_270.png)

## AIGC 智能体：动画智能体 Anittiaker

## 多智能体协作，引入多镜头动画评估智能体AniEval和启发式视频生成策略MCTS-Gen

Anittiaker: Multi-Agent Animated Storytelling with MCTS-Driven Clip Generation. SIGGRAPH Asia 2025

![](image_271.png)

![](image_272.png)

![](image_273.png)

## AIGC 智能体：动画智能体 Anittiaker

## 引入首个面向多镜头动画的评估框架 AniEval：从文本视频对齐、视频一致性、动作质量 和整体视频质量四个方面对多镜头动画进行全面评测，兼顾单镜头质量与镜头间的衔接

Anittiaker: Multi-Agent Animated Storytelling with MCTS-Driven Clip Generation. SIGGRAPH Asia 2025

面向多镜头动画的多角度评估框架 AniEval (14方面) 本方法 Anittiaker 可连贯地表达故事，并保持角色一致

![](image_274.png)

![](image_275.png)

![](image_276.png)

![](image_277.png)

![](image_278.png)

## AIGC 智能体：动画智能体 Anittiaker

## MCTS-Gen：每个视频片段作为树节点，长视频生成转换为路径搜索问题

### 扩展：在当前路径的末端节点生成若干个 候选视频片段，并使用评价指标对它们进 行打分和排序

模拟：基于打分结果，继续生成新的扩展 片段，用于探索不同的可能路径

回传：子片段的得分会向上传递，更新父 节点的整体评价分数

选择：从候选片段中挑选出得分最高的片 段加入到生成路径中，然后重复这一过程， 逐步扩展完整的视频序列

![](image_279.png)

![](image_280.png)

![](image_281.png)

## AIGC 智能体：动画片 小王子

![](image_282.png)

![](image_283.png)

![](image_284.png)

## AIGC 智能体：宣传片 《哪吒之魔童降世》票房突破80亿美元

![](image_285.png)

![](image_286.png)

![](image_287.png)

## AIGC 智能体：广告片

## 可口可乐广告 品牌橙汁广告

![](image_288.png)

![](image_289.png)

![](image_290.png)

![](image_291.png)

## AIGC 智能体：AIGC-Claw

### Web 前端

可视化创作面板

飞书/微信集成 IM 对话式交互 素材资产留存 高质量成片交付

### 全流程自动化生成

一句话灵感→成片，将分散的AIGC工具链整合

为统一的自动化工作流。 分镜驱动的可控创作

基于结构化的剧本与精细的分镜规划，提升角

色一致性、画面风格及镜头语言的可控性。 灵活修改与无限续写

支持编辑剧情、角色、分镜等任意中间产物，

同时支持故事的无限续写，集数随心扩充。

https://github.com/HITsz-TMG/AIGC-Claw

![](image_292.png)

![](image_293.png)

![](image_294.png)

![](image_295.png)

![](image_296.png)

![](image_297.png)

![](image_298.png)

![](image_299.png)

![](image_300.png)

![](image_301.png)

![](image_302.png)

![](image_303.png)

![](image_304.png)

![](image_305.png)

![](image_306.png)

![](image_307.png)

![](image_308.png)

![](image_309.png)

## AIGC 智能体：AIGC-Claw

### 程序员男主之前天天被老板PUA，最后惨遭裁员。后来用OpenClaw 创建一人公司，翻身收购原老板公司。

第一集：被优化 第二集：深夜启程

与首单突破 第五集：收购星耀 ...... 续写 第六集：新生与回望 第七集：技术反噬 与坚守伦理

![](image_310.png)

![](image_311.png)

![](image_312.png)

![](image_313.png)

![](image_314.png)

![](image_315.png)

![](image_316.png)

## AIGC 智能体系列工作外部评价 开源AIGC系列工作FilmAgent, Anim-Director, Anittiaker, 得到国内外同行的广泛关 注

海外博主分享推荐 浏览量32w+ HuggingFace每日论文\#1

美国知名电影制 片人与导演黄路 对FilmAgent进 行了高度评价， 获得25万人的关 注。

![](image_317.png)

![](image_318.png)

![](image_319.png)

![](image_320.png)

![](image_321.png)

![](image_322.png)

![](image_323.png)

![](image_324.png)

![](image_325.png)

![](image_326.png)

![](image_327.png)

![](image_328.png)

![](image_329.png)

![](image_330.png)

![](image_331.png)

![](image_332.png)

![](image_333.png)

![](image_334.png)

![](image_335.png)

![](image_336.png)

![](image_337.png)

![](image_338.png)

![](image_339.png)

![](image_340.png)

![](image_341.png)

![](image_342.png)

![](image_343.png)

![](image_344.png)

![](image_345.png)

![](image_346.png)

![](image_347.png)

![](image_348.png)

![](image_349.png)

![](image_350.png)

![](image_351.png)

![](image_352.png)

![](image_353.png)

# 通用 AIGC 智能体的构想

![](image_354.png)

![](image_355.png)

![](image_356.png)

![](image_357.png)

![](image_358.png)

## 测试时算力驱动的动态推理

### 统一框架下的测试时算力扩展

### · 在生成过程中自主实现多轮次的推理、 生成与自我评估闭环。

- 以算力换质量，缓解模糊Prompt带来 的对齐问题。
- 引入"视觉交织思维链"，打通抽象叙 事与具象画面。
- 以生成中间态为视觉上下文，实现"所 见即所思"的多模态逻辑深度解构。 视觉交织思维链实现多轮解构
- 引入端到端的智能体强化学习，将智 能体的认知与生成过程进行解耦。
- 在自我博弈中，推动智能体的审美水 准与工具策略自主进化。 多级奖励的 Agentic RL

![](image_359.png)

![](image_360.png)

![](image_361.png)

![](image_362.png)

![](image_363.png)

## 通用AIGC智能体构想

深度整合底层工具智能 与高层叙事智能，构建 具备理解力与执行力的 双引擎。 双层能力整合 具备可自主迭代的学习 能力，通过多级奖励与 多维批判机制持续优化 生成路径。 自主迭代进化 拥有跨模态灵活迁移能 力，可适配文本、音视 频等多模态创作场景， 实现能力高效复用。 跨模态灵活迁移 实现从"输入需求"到 "输出完整内容"的全

### 链路闭环，让交付产物

### 从可用、好用到实用。 端到端自主创作

![](image_364.png)

![](image_365.png)

## Takeaways

### · AIGC的演进方向，是从Copilot辅助协作走向Director全流程主导。

· 语言智能是多模态智能体的"大脑"，搭配全模态基座模型、强化学习等方法，才能实现思考推理、 工具规划与自主决策。

· 四项智能体应用（ComfyUI-Copilot, FilmAgent, Anim-Director, Animaker）展示了从工作流辅助 构建到长视频内容创作的全流程接管能力。

· 持续优化现有智能体，完善通用智能体的自主学习与迭代能力，让内容创作不再被技术流程束缚，每 个人都能靠想法产出专业内容。

![](image_366.png)

![](image_367.png)

# THANKS

## 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_368.png)

![](image_369.png)

![](image_370.png)

![](image_371.png)

![](image_372.png)
