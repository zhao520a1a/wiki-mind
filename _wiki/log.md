---
title: Wiki 编译日志
type: reference
---

# Wiki 编译日志

## [2026-04-22 17:00] ingest | 整库 Ingest 完成（14 主题 72 文档）

**范围**：全部 72 篇文档，按 14 个主题聚合生成 Wiki

### Created

主题 Wiki 文档（14 个）：

1. [[Agent-记忆与知识管理]] - 5 篇源文档（记忆系统、Mem0、知识沉淀）
2. [[AI-Coding-平台与工程实践]] - 9 篇源文档（JoyCode、Vibe Coding、Harness Engineering）
3. [[AIOps-SRE-运维]] - 8 篇源文档（RCA Agent、Feature Flag、智能诊断）
4. [[测试自动化-UI自动化]] - 5 篇源文档（GUI Agent、生成式 UI、半监督评测）
5. [[多模态-图像生成-语音]] - 6 篇源文档（自回归视觉、vLLM-Omni、多模态检索）
6. [[Agent架构-多智能体-群体智能]] - 6 篇源文档（多智能体工程、群体进化、自主系统）
7. [[企业级应用与行业实践]] - 6 篇源文档（企业 AI 全景、垂域模型、代码债务治理）
8. [[基础设施-调度与-Agent_Runtime]] - 7 篇源文档（K8s+Ray、Aether、OpenSandbox）
9. [[可观测性-质量保障-安全]] - 5 篇源文档（Agent 可观测、评估工程、安全防御）
10. [[具身智能-机器人-IoT]] - 4 篇源文档（VLA/VA 模型、机器人操作、数据闭环）
11. [[推荐系统-搜索-数据分析]] - 2 篇源文档（生成式推荐、DataAgent）
12. [[组织变革-团队协作-产品]] - 3 篇源文档（液态超级团队、AI 产品进化）
13. [[教育-游戏-娱乐]] - 3 篇源文档（医疗 Agent、教培应用、AI 游戏引擎）
14. [[交互范式-生成式UI]] - 2 篇源文档（RMCP 范式、生成式 UI）

### Updated

- [[_wiki/index.md]]：主题 Wiki 导航，14 个主题全覆盖
- [[_wiki/.graph.json]]：主题级知识图谱，建立 seeAlso 交叉引用

### 优化

- 文件名统一使用中文，去除下划线（如 `AIOps-SRE-运维.md`）
- 建立 14 个主题之间的知识关联

### Depth: 高（覆盖 72 篇源文件，14 个主题，主题级知识图谱）

### Notes

- 按主题聚合而非单文档生成 Wiki
- 每个主题 Wiki 聚合多源文档，建立 seeAlso 关联
- 完整 YAML frontmatter 元数据体系

---

## [2026-04-22 16:20] ingest | 多模态 / 图像生成专题

**范围**：多模态和图像生成相关文档（4篇）

### Created

- [[自回归模型在视觉生成领域的应用]] - 字节跳动 AR 视觉生成
- [[vLLM-Omni全模态推理架构演进]] - vLLM-Omni 推理框架
- [[Qwen-VL-Embedding多模态向量与排序模型]] - 阿里通义多模态检索
- [[从Computer-Use到Datacenter-Use-AI基础设施]] - 蚂蚁 AKernel AI基础设施

### Updated

- [[_wiki/.graph.json]]：新增 4 个节点

---

## [2026-04-22 15:30] ingest | 记忆与知识库专题

**范围**：上下文、记忆、知识库相关文档（9篇）

### Created

- [[大规模多模态记忆平台-MemoryLake]]
- [[火山引擎-Mem0-记忆中间件]]
- [[Agent-记忆系统-eBay支付风控]]
- [[小米运维知识沉淀闭环实践]]
- [[AI-运行在工程资产上-Harness-Engineering]]
- [[DeepResearch-深度研究系统与Token成本控制]]
- [[ZillizTown-基于Milvus与Claude-Code的企业版OpenClaw]]
- [[Ming-Flash-Omni-全模态统一大模型]]
- [[理解与生成一体化-统一多模态大模型的自回归路线]]

### Updated

- [[_wiki/index.md]]：新增 9 个条目
- [[_wiki/.graph.json]]：生成 9 节点的知识图谱