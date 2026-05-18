---
name: kbase-llm-wiki
description: "在 KBase Mind 客户端内，为当前 Vault 生成和维护 AI Wiki（_wiki 层、frontmatter、图谱索引）。触发词：生成 wiki、更新 wiki、wiki 健康检查、知识库整理、'帮我整理知识库'、'知识库有哪些主题'。"
---

# KBase Wiki（本机 Vault）

本 Skill **仅针对 KBase Mind 桌面客户端 + 当前打开的 Vault**：将原始材料整理为 **`_wiki/` 下的 Wiki 页面**，并通过每篇文档的 **YAML frontmatter** 驱动 **`_wiki/.graph.json`（元数据/图谱索引）** 与 **`_wiki/index.md`（人类可读总索引）**。

核心理念（来自 Karpathy LLM Wiki）：
- "LLM 负责编写和维护 Wiki；人类负责阅读和提问。"
- "Wiki 是一个持久的、不断积累的知识产物。"

## 架构：原始层与 Wiki 层

| | 说明 |
|--|--|
| **原始文档（源）** | 相对 Wiki 而言，**Vault 里除 `_wiki/` 以外的内容，在语义上都可视作「原始数据」**：既包括显式的 **`raw/`**（推荐把可 ingest 的源材料集中放在此），也包括 **Vault 根下其它文件夹、散落的 `.md` 等**——只要用户或任务约定把它们当作编译 Wiki 的材料。**支持的源文件格式**：`.md`（Markdown）、`.pdf`、`.docx`、`.pptx`、`.xlsx` 等（非文本格式由应用自动生成同名侧车 `.md` 文件，见下文）。**不计入源、勿当作 ingest 正文的对象**：**`_wiki/`**（产出层）、**`.kbase-mind/`** 等应用元数据目录，以及 `.git`、`.obsidian`、`.claude` 等工具配置目录（除非用户明确要求处理其中某文件）。路径一律以 **Vault 内相对路径** 写入 `sources`。 |
| **Wiki 层** | 位于 **`_wiki/*.md`**，由本 Skill 的 Ingest / 人工协作维护。配合 **frontmatter + 侧车 + 应用** 生成索引与图谱。 |

**不要**在 Wiki 流程里随意改写上述**源**文件的正文；更新源材料应走 Vault 既有的导入/同步能力。

## 本机 Wiki 层与元数据索引

Wiki 与 **当前 Vault 根目录**（对话/工具的工作根路径）绑定。

1. **目录（相对 Vault 根）**
   - **`_wiki/`**：Wiki 页面（`.md`）。
   - **`_wiki/.graph.json`**：知识图谱数据。由 Agent 在编译过程中根据所有 Wiki 页面的 **frontmatter**（及已合并的侧车元数据）汇总生成图节点列表（id、title、type、seeAlso、sources 等），供图谱视图使用。**每次 Ingest / Lint 后必须更新此文件**。
   - **`_wiki/index.md`**：全局入口索引，按主题/类型聚合；本地 Wiki 变更后由应用或本流程配合刷新。
   - **`_wiki/log.md`**：Wiki 编译专用 append-only 日志（推荐）。所有 Wiki 编译（Ingest / Lint / Query 存档）的日志条目**只写入 `_wiki/log.md`**，不写 Vault 根的 `log.md`（根目录的 `log.md` 若存在，属于用户自己的通用日志，本流程不读不写）。Agent 读取近期编译记录时也**只读 `_wiki/log.md`**。
   - **`.kbase-mind/`**：同步状态等实现细节，**不参与** Wiki 正文编辑。

2. **侧车（源文与知识库页绑定）**  
   若某 Markdown 在客户端已绑定知识库页面：使用 **`与源文同路径的 *.md.kbase.json`**（如 `raw/foo.md` ↔ `raw/foo.md.kbase.json`），承载 `kbase_repo`、`kbase_page_id` 等。**勿把** `kbase_*` 写进 Wiki 正文。

3. **每篇 Wiki 必须有完整 frontmatter（索引就绪条件）**  
   在 `_wiki/` **新建或更新**任意页面时，文件顶部 **YAML frontmatter** 至少包含：`title`、`type`（取值见下 **`type` 允许值**）、`sources`（指向 Vault 内源路径或稳定标识）、`seeAlso`、`confidence`、`created` / `updated`。  
   客户端据此更新 **`_wiki/.graph.json`** 与 **`_wiki/index.md`**；缺失或残缺会导致图谱与索引不完整。  
   *应用内「编译为 Wiki」时，应一次性产出带完整 frontmatter 的 `_wiki` 稿件。*

4. **`type` 允许值**（与产品侧校验对齐）：`archive`（Query 存档快照，不参与级联更新）、`comparison`、`concept`、`entity`、`faq`、`howto`、`reference`（如总索引类页面）、`source-summary`。不要使用未列出的值（例如 ~~`index`~~，请用 `reference`）。

Wiki 详细结构与示例见 `references/` 目录。

## 初始化

若尚无 **`_wiki/`**，可创建该目录。首次出现 Wiki 内容后，由应用生成或刷新 **`_wiki/.graph.json`**、**`_wiki/index.md`**；**`_wiki/log.md`** 若采用，首条可为空或仅占位标题。

若 Query / Lint 时找不到 `_wiki` 或索引，提示用户先完成一次 **Ingest** 或确认 Vault 路径正确。

---

## Ingest

从 Vault 中的原始材料编译为 Wiki。支持两种模式：

- **交互模式**（默认）：先汇报摘要，用户确认后再大规模写入。
- **自动模式**：用户明确要求（如「全量 ingest，不用问我」）时跳过确认。

### 批量处理策略（重要）

当待处理文件较多（特别是 PDF 文件超过 10 个）时，**必须使用 Task 工具分批处理**，避免单会话上下文累积超过 API 限制：

1. 主 Agent 先查看现有 Wiki 上下文（index.md、graph.json）
2. 将文件列表分成每批 **5–10 个文件**
3. 对每批使用 **Task 工具**派发子 Agent：
   - 子 Agent 指令：“使用 kbasemind_read_file 读取以下文件，提取核心实体、关键事实、关系，然后编译为 Wiki 页面写入 _wiki/”
   - 子 Agent 内完成读取、提取、写入 Wiki 文件的全流程
4. 所有批次完成后，主 Agent 统一更新 **index.md**、**graph.json**、**log.md**

少量文件（≤ 10 个）可直接在当前会话处理，无需分批。

### 步骤

1. **锚定 Vault**：确认工作目录为当前 Vault 根。
2. **枚举原始材料**：默认优先扫描 **`raw/`**；若用户指定其它路径或「整库除 `_wiki`」类范围，则按约定或协商列出待处理文件（仍应排除 **`.kbase-mind/`**、**`_wiki/`** 及明显纯工具目录，除非用户点名）。支持 `.md`、`.pdf`、`.docx`、`.pptx`、`.xlsx` 等文件。**增量**时可对比文件 **修改时间** 与 **`_wiki/log.md`** 中最近一次 ingest 时间戳，或仅处理用户点名的文件。
3. **读取现有 Wiki 上下文**：打开 **`_wiki/index.md`**、**`_wiki/log.md`**（若有）、**`_wiki/.graph.json`**（若有），并浏览 **`_wiki/*.md`** 了解已有主题与交叉引用。
4. **读取源内容**：对每篇待处理文件读取内容。**⚠️ 非文本文件（PDF/DOCX/PPTX/XLSX 等）**：应用会自动在同路径生成侧车文件（如 `论文A.pdf` → `论文A.pdf.md`），**直接读取该 `.pdf.md` / `.docx.md` 侧车文件即可**，不要用 Read 工具读取原始二进制文件（会导致 API 请求体超限报错）。如果侧车文件不存在，用 Bash 工具执行 `ls <文件路径>.md` 确认，缺失时提示用户在客户端重新打开 vault。
5. **结构化提取**：对每篇做深度分析。提取：**核心实体**、**关键事实与数据点**、**关系与依赖**、**与已有 Wiki 的关联/冲突**、**开放问题**。
6. **与用户讨论关键发现**（交互模式）：汇报后再编译；自动模式跳过。
7. **编译 Wiki 页面**：新内容归入已有页面或新建页面；矛盾处标注来源，不自行裁决。
8. **级联更新**：检查其他 `_wiki` 页面是否需同步修订；**`type: archive` 的页面不参与级联**。
9. **深化自检**：补全泛泛段落、补交叉引用。
10. **更新 `_wiki/index.md`**：条目格式见 `references/index-template.md`。
11. **追加 `_wiki/log.md`**：记录本次 ingest 摘要（若使用日志文件）。
12. **落盘**：将所有变更写入 **`_wiki/*.md`**，**每篇含完整 frontmatter**。同时根据所有 `_wiki/*.md` 的 frontmatter 重新生成 **`_wiki/.graph.json`**。

### Wiki 文章格式

见 `references/page-template.md`。要点：

- **YAML frontmatter**：承载 title、type、sources、seeAlso、related、created、updated、confidence 等；与侧车（`*.md.kbase.json`）中的补充 ident 分工见上文。
- 正文使用 `[[文件名.md]]` 链到 `_wiki` 内其他页面（文件名在 `_wiki` 下唯一）。
- **Sources** 应对应到具体论点与源路径，而非笼统「整本书」式引用。

### Wiki 文章质量标准

每篇须满足：有具体事实/数据/示例；主要声明有 source；实体关系说清楚；标出知识空白；See Also / 正文链接完整。

### Post-Ingest

更新 **`_wiki/index.md`**；若使用 **`_wiki/log.md`**，追加类似：

```
## [YYYY-MM-DD HH:MM] ingest | <主要文章标题>
- Created: <新建条目>
- Updated: <更新条目>
- Depth: <浅层/中等/深入> (覆盖 N 篇源文件，提取 M 个实体)
Notes: <说明>
```

---

## Query

基于本机 Wiki 回答用户问题。

### 步骤

1. 读 **`_wiki/index.md`** 或 **`_wiki/.graph.json`** 定位相关页面，再读对应 **`_wiki/*.md`**。
2. 综合回答并附引用；**优先 Vault 内 Wiki**，少用模型臆测。
3. 按需选用段落、表格、列表等形式输出。
4. 默认仅对话输出；用户要求存档再写文件。

### 存档

用户明确要求把回答写入 Wiki 时：

1. 在 **`_wiki/`** 新建一页，参见 `references/archive-template.md`；`type: archive`，Sources 指向所参考的 Wiki；**不参与后续级联**。
2. 不合并进旧文；更新 **`_wiki/index.md`**，摘要前缀 `[Archived]`。
3. 若用 **`_wiki/log.md`**，追加 `query | Archived: <标题>` 条目。

---

## Lint

Wiki 健康检查：可自动修复项 + 仅报告项。

### 自动修复项

- **索引一致性**：`_wiki/index.md` 与 **`_wiki/*.md`** 实际文件对齐；缺条补条，死链标 `[MISSING]`。
- **内部链接**：`[[...]]` 与 markdown 链接指向存在的 `_wiki` 文件。
- **Sources**：frontmatter 里 `sources` 指向的源文件若已不存在 → 从列表移除该条，正文可加 `[源已删除]`，并更新 frontmatter。
- **See Also**：补明显缺失、删已失效链接。

### 报告项

事实矛盾、过时内容、孤立页、高频无独立页概念、缺跨主题引用、存档页所引源文已大变等。

### Post-Lint

若使用 **`_wiki/log.md`**：`## [YYYY-MM-DD HH:MM] lint | <N> issues, <M> auto-fixed`。

---

## 规则

- **非文本文件（PDF/DOCX/PPTX/XLSX 等）禁止用 Read 工具直接读取**。应用会自动生成同名侧车文件（如 `论文A.pdf.md`），读取该侧车文件即可获得提取后的纯文本。侧车文件以 `<!-- Auto-extracted by KBase Mind -->` 注释开头。
- **不要**在未授权情况下改写 **源**（含 **`raw/`** 与 Vault 内其它作为源的非 `_wiki` 文件）的正文；Wiki 只写在 **`_wiki/`**。侧车 `.pdf.md` 等文件也不要手动修改，它们由应用自动维护。
- 原始材料已删除时，按 Lint 规则清理 Wiki 中的 source 与正文提示。
- **sources** 须指向**原始文档路径**（如 `raw/论文A.pdf`），不要指向侧车文件（`raw/论文A.pdf.md`）。侧车文件是应用内部的提取缓存，不是源。
- 矛盾不仲裁，标注来源差异。
- 每次 ingest 后刷新 **`_wiki/index.md`**（及应用若依赖的图谱索引）。
- **`_wiki/log.md` 只追加**（若采用）。
- **新建/更新 Wiki** = 编辑 **`_wiki/*.md`** + **完整 frontmatter** + 更新 **`_wiki/.graph.json`**（根据所有 Wiki 页的 frontmatter 汇总）。

## 约定

- `_wiki/log.md` 中时间戳建议 **`[YYYY-MM-DD HH:MM]`**（使用用户本地时区），便于与文件 `mtime` 或增量策略对照。
- frontmatter 的 `updated` 表示知识内容最后实质变更时间；`created` 为首版时间。
- 写入面：Ingest 动 **`_wiki/*.md` + `_wiki/index.md` + `_wiki/log.md`**；Query 存档同上；纯 Query 不写文件；Lint 视修复情况改 `_wiki/` 下的 index/wiki/log。
- **`archive` 类型**不参与级联更新。

## Schema 自演进

流程与字段若与实现不一致，应把改进反馈回本 Skill（及团队模板），使约定与客户端行为一致。
