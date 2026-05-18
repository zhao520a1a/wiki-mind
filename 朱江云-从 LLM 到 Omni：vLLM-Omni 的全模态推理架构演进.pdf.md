<!-- Auto-extracted by KBase Mind from: 朱江云-从 LLM 到 Omni：vLLM-Omni 的全模态推理架构演进.pdf | 19802 chars -->

## 从 LLM 到 Omni： vLLM-Omni 的全模态推理架构演进

### 朱江云

vLLM-Omni Commiter

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

## About us

### Roger Wang vLLM\&vLLM-Omni Committer Han Gao

vLLM-Omni Committer Hongsheng Liu vLLM-Omni Committer Jiangyun Zhu vLLM\&vLLM-Omni Committer

![](image_5.png)

![](image_6.png)

![](image_7.png)

![](image_8.png)

![](image_9.png)

![](image_10.png)

![](image_11.png)

![](image_12.png)

docs.vllm.ai/projects/vllm-omni/en/latest Wednesday 19:30 PDT

![](image_13.png)

![](image_14.png)

![](image_15.png)

![](image_16.png)

![](image_17.png)

![](image_18.png)

![](image_19.png)

![](image_20.png)

## Our Goal

Build the fastest and easiest-to-use open-source

**Omni-Modality model inference &**

serving engine

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## Omni-Modality models

Omni-modality: Text, image, video, and audio data processing Non-autoregressive Architectures: extend the AR support of vLLM to Diffusion Transformers (DiT) and other parallel generation models Heterogeneous outputs: from traditional text generation to multimodal outputs

![](image_25.png)

![](image_26.png)

![](image_27.png)

![](image_28.png)

![](image_29.png)

## from vllm_omni import Omni

### \# Example prompts.

### inputs = {"prompt": prompt, "multi_modal_data": {"video":

video_frames, "audio": audio_data,},} \# Create an omni with HF model name.

omni = Omni(model="Qwen/Qwen3- Omni-30B-A3B-Instruct") \# Generate texts and audio from the multimodality inputs.

outputs = omni.generate(inputs) vLLM-mni API (1): Omni class

A Python interface for offline batched inference for Qwen3-Omni/Qwen-Image https://docs.vllm.ai/projects/vllm-omni/en/latest/examples/ from vllm_omni import Omni \# Example prompts. inputs = "A cup of coffee on the table" \# Create an omni with HF model name. omni = Omni(model="Qwen/QwenImage-2512")

\# Generate image from multi-modality

![](image_30.png)

![](image_31.png)

![](image_32.png)

![](image_33.png)

## vLLM-Omni API (2): OpenAI-compatible server

### A FastAPI-based server for online serving for Qwen3-Omni

$ vllm serve Qwen/Qwen3-Omni-30B-A3B-Instruct --omni --port 8091

$ curl -sS -X POST http://localhost:8091/v1/chat/completions\\

\-H "Content-Type: application/json" \\ -d '{ "model": "Qwen/Qwen3-Omni-30B-A3B-Instruct", "messages": "Why is this video funny? " "sampling_params_list": $sampling_params_list, }' Server Client

![](image_34.png)

![](image_35.png)

![](image_36.png)

![](image_37.png)

## vLLM-Omni API (2): OpenAI-compatible server

### $ vllm serve Qwen/Qwen-Image-2512 --omni --port 8091

$ curl -X POST http://localhost:8091/v1/images/generations \\

\-H "Content-Type: application/json" \\ -d '{ "prompt": "a dragon laying over the spine of the Green Mountains of Vermont", "size": "1024x1024", "seed": 42 }' | jq -r '.data[0].b64_json' | base64 -d \> dragon.png Server Client A FastAPI-based server for online serving for Qwen-Image

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

## vLLM-Omni serving demo

A Gradio demo for Qwen3-Omni online serving https://docs.vllm.ai/projects/vllmomni/en/latest/user_guide/examples/ online_serving/qwen3_omni/

ComfyUI Integration for low-code

development vllm-playground: A web interface for interacting with vLLM servers https://docs.vllm.ai/projects/vllmomni/en/latest/features/comfyui/ https://github.com/micytao/vllmplayground

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

![](image_50.png)

## Broad Model Support

vLLM-Omni supports 30+ popular omni and diffusion model architectures(growing rapidly)

**Qwen-Omni Qwen-Image BAGEL Z-Image Wan Ovis-Image LongCat SD3 Flux Image/3D**

**StepFun GLM Mitt**io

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

![](image_66.png)

![](image_67.png)

![](image_68.png)

![](image_69.png)

## Contributors

## … Thanks to all the contributors who

## raised issues, participated in discussions, and submitted PRsfi

![](image_70.png)

![](image_71.png)

![](image_72.png)

![](image_73.png)

![](image_74.png)

| vLLM Github Repo |  |  |
| --- | --- | --- |
| https://github.com/vllm-project/vllm-omni |  |  |
| $ uv pip | install | vllm--torch-backend=auto |
| $ uv pip | install | vllm-omni |
|  |  | 4000+ Stars |
|  | Official |  |
|  | release |  |

![](image_75.png)

![](image_76.png)

![](image_77.png)

![](image_78.png)

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

## vLLM-Omni System Walkthrough

### · vLLM-Omni Team

![](image_83.png)

![](image_84.png)

## Goal of the walkthrough

## 1\. Understand how vLLM-Omni processes a multimodal request and generates its multi-modal outputs.

## 2\. Learn where to modify if you would like to make a specific modification/contribution.

![](image_85.png)

![](image_86.png)

![](image_87.png)

![](image_88.png)

Multi-modality models Backbone: AR + DiT Models: Qwen-Image/GLM-Image Tasks: t2i, t2v, i2i...

## Backbone: AR + Spec. Gen.

Models: BAGEL, Hunyuan Image 3.0

**Tasks: t2i, i2i, i2t...**

Backbone: (multi) AR + DiT

Models: Qwen-Omni/Ming-Omni

## Tasks: any-to-any

Yin, Peiqi, et al. "vLLM-Omni: Fully Disaggregated Serving for Any-to-Any Multimodal

Models." arXiv preprint arXiv:2602.02204 (2026).

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

![](image_93.png)

## Multi-modality models: AR/DiT comparison

### AR DiT

Use cases Text generation Multi-modelity generation

Generation process Token-by-token KV Cache based Diffusion step

Bottleneck Prefill: compute bound Decode: memory bound Compute bound

Seq length varied Fixed

Attention Mask causal mask Full mask

parallelism TP/DP/EP/PP/CP/SP TP/EP/USP/CFG

![](image_94.png)

![](image_95.png)

![](image_96.png)

![](image_97.png)

## Main architecture of vLLM-Omni

### imported modified new

vLLM-Omni AR

EntryPoints

APIServer Omni/AsyncOmni OmniStage Model/Layer/Ops OmniConnector（E/P/D/G） LLMEngine Executor Worker ModelRunner Scheduler Cache Engine Diffusion Worker

## ModelRunner

/Pipeline Scheduler DiffusionEngine

Main component：

- Entrypoints: offline/online serving,

OmniStage abstraction for model stages(AR/

## DiT)

- AR module: inherited from vLLM(CB/PA/

Prefix Cache…) and adapted to the Omnimodality model

- Diffusion module: implemented natively and optimized by acceleration components
- Model/Layer/ops: parallelism,

quantization, attention…

- OmniConnector: natively supports E/P/D/ G disaggregation

![](image_98.png)

![](image_99.png)

![](image_100.png)

![](image_101.png)

## vLLM-Omni

AR EntryPoints Model/Layer/Ops

### LLMEngine

**Executor ModelRunner**

(GPU/NPU/XPU) Worker

## (GPU/NPU/XPU)

## Scheduler Cache Engine

Diffusion Worker ModelRunner/

Pipeline Scheduler

DiffusionEngine Hardware Platform (DiT/ViT) Attention Selector current_omni_platform Worker Selector

Hardware-optimized kernel

DiffusionAttentionBackend

RotaryEmbedding AdaLayerNorm FA Sag

**e SDPA Multi-Hardware Coverage:**

CUDA/ROCm/NPU/XPU Composable Inheritance: Reuses vLLM's native platform

capabilities(for AR) via multiple inheritance while adding Omnispecific interfaces. Unified Abstract Interface:

current_omni_platform Op Dispatch: Attention backends and custom

ops are dispatched per-platform

with hardware-optimized implementations. PR \#774 plugin entry hardware implementation

![](image_102.png)

![](image_103.png)

![](image_104.png)

![](image_105.png)

## AutoRegressive(AR) Module Design

OmniARScheduler(vLLMScheduler)

### EngineCore schedule() OmniNewReques tData

scheduler_output

request

additional_information

prompt_embedding

imported modified new

Executor GPUARWorker(GPUWorker)

GPUARModelRunner(GPUModelRunner) additional_informati

on payload

prompt_embedding

payload

### execute_model Pooler_output extract_multimo

**dal_output**

1\. Handles autoregressive generation stages:

- Text generation
- Hidden embeddings
- multimodal latent tokens (e.g.: Talker in Qwen3-Omni)

2\. Extends vLLM's core to support:

- Multimodal inputs/outputs: Processing images,

videos, and audio alongside text

- Prompt Embedding: Passing pre-computed prompt

embeddings between pipeline stages via serialized payloads

- Additional information: Carrying per-request metadata

(tensors, lists) through the pipeline

![](image_106.png)

![](image_107.png)

![](image_108.png)

![](image_109.png)

**Meta data flow D2H2D flow D2D flow**

### · Standardized Unified Abstraction: A

generalized interface that handles heterogeneous data (Text, Image, Audio).

- **Control & Data Plane Decoupling:**

### Metadata travels via lightweight control

signals, while heavy payloads are offloaded to high-performance data planes.

- Hybrid Backend Support: Native support for Shared Memory (SHM) and Mooncake

for distributed transfers.

- Disaggregated Multi-Modal Execution:

Enables seamless communication

between decoupled stages.

- Multi-Instance Scaling: Supports multiple

instances for each omni stage, enabling

**elastic deployment and efficient load**

distribution across distributed clusters. OmniStage-1 Scheduler

Worker

**OmniConnector ModelRunner**

Memory Pool Omni(global scheduler) Transfer engine OmniStage-2

Scheduler

Worker OmniConnector ModelRunner OmniStage-K Scheduler Worker OmniConnector

ModelRunner … N_1 N_2 N_k PR \#215 \#979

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

![](image_120.png)

![](image_121.png)

![](image_122.png)

## When requests arrive

Example: Qwen3-Omni

AR-decoder(Thinker)

Visual Encoder

Text Tokenizer

Code2Wav AR-decoder(Talker) Audio Encoder

![](image_123.png)

![](image_124.png)

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

- Pipeline Between Stages:

## Asynchronous chunked computation

and communication across stages

- Audio Streaming Output: The

waveform is output immediately after Talker generates each token.

- APIServer Support: OpenAI v1/chat/

completions with "stream" argument E2E generation Streaming generation

**PR \#367 \#727 \#951 \#1438**

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

## Async Chunk & Audio Streaming Output

1 / 10 concurrency: 12.4x / 8.2x improves 1 / 10 concurrency: 1.1 x / 1.2 x improves

https://docs.vllm.ai/projects/vllm-omni/en/latest/design/feature/async_chunk_design/

- Qwen3-Omni

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

- Command Line Interface (CLI) Design (PR

\#939)

- **Distributed Deployment Structure**
- **a. Multiple APIServers (PR \#939)**
- b. DP based Scaling for OmniStage
- c. Coordinator for global management
- Scheduling & Routing for load balancing

## Example Multi-Node Deployment Diagram

## PR \#939

![](image_144.png)

![](image_145.png)

![](image_146.png)

![](image_147.png)

![](image_148.png)

## Omni-Modality models Acceleration Support

Model Output Modalities Disaggregated deployment Streaming Async chunk CUDA graph Gradio demo

Qwen2.5-Omni Text/Audio ✅ Only text ❌ ❌ ✅ Qwen3-Omni Text/Audio ✅ ✅ ✅ ✅ ✅ Mittio-Audio Text/Audio ✅ ✅ ✅ ✅ ❌ Qwen3-TTS Audio ✅ ✅ ✅ ✅ ⏳ Bagel Text/Image ✅ Only text N/A Only AR ✅ GLM-Image Image ✅ N/A N/A ✅ ⏳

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

Diffusion Core · Natively implemented and optimized by configuring

### the acceleration layer

- Aligned with the AR arch with model_runner abstraction
- Support step-wise scheduler with continuous batch

for higher SLA

- Connect with AR module to speed up AR+DIT model

inference with OmniConnector

Acceleration Features · Cache backend: Cache-DiT, TeaCache…

- Parallelism: TP/HSDP/SP/CFG/VAE…
- Attention: interface abstraction for third-party integration(FA/SAGE/MindIE-SD…)
- Quantization: FP8/GGUF…
- CPU Offload: module-wise/layer-wise
- Extensions: LoRA Diffusion Module Design DiffusionEngine Diffusion Worker

Scheduler Diffusion Pipeline Prompt

Encode N-step Sampling VAE Decode embed latent DiT

Acceleration Features Attention Backend

Cache Backend Parallelism SP

TP SDPA FA

CacheDiT TeaCache Sparse

CPU Offload

(module-wise,

layerwise) Quantization (FP8/GGUF) Extensions

vllm import native Third-party LoRA

HSDP CFG VAE

Diffusion Model Runner

![](image_177.png)

![](image_178.png)

![](image_179.png)

![](image_180.png)

DiffusionEngine

## vllm_omni/diffusion/

diffusion_engine.py

Request mm prompt:

"Make it play guitar" Scheduler vllm_omni/diffusion/

schedule.py ● Waiting request queue ● Running request queue

● FIFO

- Preprocess
- Add to the scheduler's waiting queue OmniDiffusion

vllm_omni/diffusion/ omni_diffusion.py

- Convert user inputs into

OmniDiffusionRequest

- Initialize DiffusionEngine Omni vllm_omni/entrypoints/ omni.py DiffusionWorker vllm_omni/diffusion/worker/

diffusion_worker.py ModelRunner.pipeline vllm_omni/diffusion/models pipeline_{model}_{task}.py

postprocess generated image/

video When requests arrive

Worker.model_runner

vllm_omni/diffusion/worker/ diffusion_runner.py

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

## Diffusion modules with Acceleration Support

- **X2I**

Model TeaCache cache-DiT SP (Ulysses &

- Ring) CFG-Parallel Tensor-Parallel CPU Offload (Layerwise) VAE-Patch-Parallel FP8-Quantization

Bagel ✅ ✅ ❌ ❌ ✅ ❌ ❌ ❌ FLUX.1-dev ⏳ ✅ ❌ ✅ ✅ ❌ ❌ ❌ FLUX.2-klein ⏳ ⏳ ⏳ ✅ ✅ ❌ ❌ ❌ GLM-Image ❌ ⏳ ❌ ❌ ❌ ❌ ❌ ❌

LongCat-Image ❌ ✅ ✅ ✅ ✅ ❌ ❌ ❌ LongCat-Image-Edit ❌ ✅ ✅ ✅ ✅ ❌ ❌ ❌ Ovis-Image ❌ ✅ ❌ ✅ ⏳ ❌ ❌ ❌ Qwen-Image ✅ ✅ ✅ ✅ ✅ ✅ ❌ ✅ Qwen-Image-2512 ✅ ✅ ✅ ✅ ✅ ✅ ❌ ✅ Qwen-Image-Edit ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌ Qwen-ImageEdit-2509 ✅ ✅ ✅ ✅ ✅ ✅ ❌ ❌ Qwen-ImageLayered ❌ ✅ ✅ ✅ ✅ ✅ ❌ ❌ Stable-Diffusion3.5 ⏳ ✅ ⏳ ✅ ✅ ❌ ❌ ❌ Z-Image ✅ ✅ ✅ ❌ ✅ (TP=2 only) ❌ ✅ ✅

- ⏳ = in progress (PR under review) ·✅ = supported ·❌ = not yet supported

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

![](image_197.png)

![](image_198.png)

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)

![](image_204.png)

![](image_205.png)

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

![](image_219.png)

![](image_220.png)

![](image_221.png)

![](image_222.png)

![](image_223.png)

![](image_224.png)

![](image_225.png)

![](image_226.png)

![](image_227.png)

![](image_228.png)

![](image_229.png)

![](image_230.png)

![](image_231.png)

![](image_232.png)

![](image_233.png)

![](image_234.png)

![](image_235.png)

![](image_236.png)

![](image_237.png)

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

![](image_262.png)

![](image_263.png)

![](image_264.png)

![](image_265.png)

![](image_266.png)

![](image_267.png)

![](image_268.png)

![](image_269.png)

![](image_270.png)

![](image_271.png)

![](image_272.png)

![](image_273.png)

![](image_274.png)

![](image_275.png)

![](image_276.png)

![](image_277.png)

![](image_278.png)

![](image_279.png)

![](image_280.png)

![](image_281.png)

![](image_282.png)

![](image_283.png)

![](image_284.png)

![](image_285.png)

![](image_286.png)

![](image_287.png)

![](image_288.png)

![](image_289.png)

![](image_290.png)

![](image_291.png)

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

## Summary

### 1\. Support Omni-Modality model inference & serving 2. Consistent and unified API interface with vLLM

3\. Native disaggregated deployment for different model stages

4\. Pipeline async streaming for multiple stage engines

5\. Native support for diffusion stage acceleration

![](image_306.png)

![](image_307.png)

![](image_308.png)

![](image_309.png)

## Latest Release and Schedule

- **RC version Inherited new features from latest vLLM**

Matched with vLLM formal release (e.g. v0.19.0rc1 released on Apr 04, 2026 for vLLM v0.19.0)

- **Formal version New features with sufficient tests**

Every 4 weeks (e.g. v0.18.0 released on Mar 28, 2026)

![](image_310.png)

![](image_311.png)

![](image_312.png)

![](image_313.png)

![](image_314.png)

## vLLM-Omni Roadmap

### · vLLM-Omni Team

![](image_315.png)

![](image_316.png)

## Community collaboration

### ● Day-0 Support for xx ● Hardware support ● RL integration with veRL\&veOmni

![](image_317.png)

![](image_318.png)

![](image_319.png)

![](image_320.png)

## Future Roadmap (Overview)

P0:

- CI/CD: Performance monitoring
- Streaming input and multi-turn

### ·Large scale deployment

·Full disaggregation(OmniConnector\&OmniRouter…)

·RL Integration P1:

·Wider model support(Omni\&DiT\&World model…)

·Diffusers backend support

·ModelRunnerV2 support

·Diffusion continuous batching https://github.com/vllm-project/vllm-omni/issues/2136

![](image_321.png)

![](image_322.png)

![](image_323.png)

![](image_324.png)

## vLLM-Omni Networking Hourfi

https://github.com/vllmproject/vllm-omni

https://blog.vllm.ai/ 2025/11/30/vllm-omni.html

https://github.com/vllmproject/vllm-omni/blob/ main/docs/assets/WeChat.jpg

![](image_325.png)

![](image_326.png)

![](image_327.png)

![](image_328.png)

![](image_329.png)

![](image_330.png)

![](image_331.png)

# THANKS

### 大模型正在重新定义软件

Large Language Model Is Redefining The Software

![](image_332.png)

![](image_333.png)

![](image_334.png)

![](image_335.png)

![](image_336.png)
