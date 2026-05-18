<!-- Auto-extracted by KBase Mind from: 施凯-Agent 记忆系统在 eBay 支付风控团队的探索与实践.pdf | 25779 chars -->

## Agent Memory in eBay Payment Risk: Exploration & Practice

## Name: Kai Shi

### Title: Staff Engineer

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

## Agend a 01 02 03 04 05 The Background Introduction

Initial Version of Agent Memory Practice

The Knowledge Graph in Agent memory

Memory Evolution

Memory Evaluation

06 Takeaways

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

![](image_20.png)

![](image_21.png)

# Background

## Build the Agent to help the EDP migration

![](image_22.png)

![](image_23.png)

![](image_24.png)

![](image_25.png)

![](image_26.png)

## Migrate Risk Checkpoints to ebay Decision Platform

### · The eBay Decision Platform (EDP) is a managed platform for setting up and maintaining risk

checkpoints. It is primarily a configuration driven solution that allows you to build checkpoints without writing any code, supports flexible decision orchestration and enables complex decision flows. · EDP Migration：Migrate diverse risk-control checkpoints into the eBay Decision Platform by

### converting Java business logic to YAML configurations, while preserving business functionality and ensuring consistent risk-control decisions. Migrate

![](image_27.png)

![](image_28.png)

![](image_29.png)

![](image_30.png)

## Agentic way for EDP Migration

### Opportunities Challenges The Agent Memory System is the key to implement the Agentic way for EDP migration.

Agents excel at understanding existing implementation logic and converting it into another form (e.g., Java to Python) for public, well-documented patterns

### · Logic-to-implementation conversion

· Efficient repetitive migrations

Using Agents for tedious, repetitive migration

tasks can significantly improve efficiency and

reduce effort

· Internal concept gap LLMs lack precise understanding of internal enterprise concepts and a holistic view of business processes

· Limited business overview

Limited global awareness of internal business context leads to errors and inconsistencies

![](image_31.png)

![](image_32.png)

## 1 KV cache reuse across requests

### via prompt caching. Reduces

### compute cost for fixed prefixes; not semantic memory. In-Weights memory

### Knowledge encoded in model 2 parameters during training. Always

available, but immutable at runtime. In-Cache Memory 3 The active context window – conversation history, injected docs, tool results. Flexible but tokenlimited and session scoped.

In-Context Memory 4 Persistent storage outside the model – vector DBs, knowledge graphs, databases. Survives sessions, scale without limit, retrieved on demand. External Memory Types of Agent Memory Engineering Perspective Memory types

![](image_33.png)

![](image_34.png)

![](image_35.png)

![](image_36.png)

## Requirements Identification: Agent Status at eBay

### In-Weights Memory

### Pre-trained weights ✓ Claude Model itself (Sonnet / Opus)

Code understanding, language, reasoning, tool use — baked in

### Immutable at runtime, fully transparent across all sessions

In-Context Memory Active context window ✓ ~190k token context window

### Conversation history + CLAUDE.md + tool results all injected Vanishes when session ends, /compact extends lifespan

### In-Cache Memory

KV Cache reuse △ Prompt Cache (infrastructure layer, invisible to user) Fixed prefixes like CLAUDE.md auto-cached, reduces API cost

### Not semantic memory, uncontrollable, very short lifespan

### External Memory Persistent cross- session retrievable storage

✓ CLAUDE.md (manually authored) global / project / directory hierarchy, auto-injected at session start △ Auto Memory (self-learning, v2.1.59+) Claude auto-writes Markdown notes, still injected into context, 200-line cap

✕ Vector search / Knowledge graph / Structured

### DB Not natively supported — requires MCP Server extension

eBay adopts Claude Code eBay engineers mainly use local

Claude Code in their daily work. Each

### department develops its own skills, most of which are built on the MCP

server provided by the core platform team.。

![](image_37.png)

![](image_38.png)

![](image_39.png)

![](image_40.png)

![](image_41.png)

![](image_42.png)

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

![](image_48.png)

![](image_49.png)

# Agentic RAG and Long-term memory

## Initial solution

![](image_50.png)

![](image_51.png)

![](image_52.png)

![](image_53.png)

![](image_54.png)

## The Overview of the Agent Memory System

### Initialization Phase

Pre-defined graph traversal for known tasks. Schema-aware generation + self- validation for unknown queries. 02 Growth Phase

Skills encode how to act — completing the Episodic / Semantic / Procedural memory architecture. 03 Retrieval phase

Pre-defined graph traversal for known tasks. Schema-aware generation + self- validation for unknown queries. 04 MCP server interface

Skills encode how to act — completing the Episodic / Semantic / Procedural memory architecture.

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

![](image_60.png)

![](image_61.png)

## The Memory Initialization Phase

Sources Pre-chunk Cleaning Chunking Chunk Enrichment Embedding & Store

- ·· ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▶ ▶ ▶ ▶ Ingestion & Cleaning We normalize content from wiki, Google Docs, GitHub, and Git pages; clean and standardize text,

tables, and images; then chunk so embeddings

capture clean, structured content. Chunking & Enrichment

Documents are split into semantically coherent,

### configurable chunks. Each chunk and its LLM summary

are embedded, enabling exact and semantic retrieval. Embedding & Store ★ Final stage (completed in this project): merge chunk and summary embeddings, build the vector index,

persist all vectors, and index metadata (source, position, tags) for filtered retrieval. Text Cleaning Table Conversion

Image Process Merge Embeddings Build Vector Index Persist to VectorDB Index Metadata Metadata Embed the Chunk Summarize Chunk Embed Summary Doc

Understandi ng Chunking Read Chunk Config ··· git page gitHub google doc wiki

![](image_62.png)

![](image_63.png)

![](image_64.png)

![](image_65.png)

![](image_66.png)

![](image_67.png)

![](image_68.png)

## The Memory Retrival Phase

### · Multi‑perspective query enhancement: extract entities/acronyms/time/app; favor internal terminology and expansions

· Hybrid retrieval and re‑ranking: keywords + semantic; merge and dedupe; re‑rank by evaluation score

· Hyperparameters: prompt, strategy_mode, topN, evaluate_score, necessary filters

· Accuracy first: raise threshold τ, widen recall topN; accept higher latency

· Outputs: results + scores + filters + brief expansion trace; log parameters and confidence

![](image_69.png)

![](image_70.png)

![](image_71.png)

## The Memory Growth Phase

### · Non‑personalized growth: excludes user preferences

### · Feedback‑informed growth: incorporates agent conversation feedback

### · Prompt craftsmanship: creating your own prompt is key to surfacing information you're interested in

![](image_72.png)

![](image_73.png)

![](image_74.png)

## Advantages of the solution

### 1

### Effectively assists with migration tasks, including error handling, concept Q\&A, and operational guidance High accuracy for specified queries

### 2 By employing intelligent chunking and querying, we improved chunk semantic completeness and query coverage High Query Recall

3 The implementation approach is clear and well- defined—an advanced Retrieval-Augmented Generation (RAG) implementation that is highly reusable. Simple, straightforward implementation

![](image_75.png)

![](image_76.png)

## This memory system cannot provide higher autonomy to the

### Agent Unable to perform effective exploration

### Strong memory search performance for specified queries, but

requires continuous user input and cannot provide the agent with a global view to plan better exploration paths Procedural memory conflicts A centralized memory system aggregates user uploads. Preferences and facts are easy to revise; some memories aren't

simple substitutes and must coexist. Moreover, incorrect procedural memories can persist in the system, providing the agent with misleading information. The Limitations of the Solution

![](image_77.png)

![](image_78.png)

# Knowledge Graph

![](image_79.png)

![](image_80.png)

![](image_81.png)

![](image_82.png)

![](image_83.png)

## Why Knowledge Graph

### 1

### Global Perspective

### Some questions require following a chain: "which

variables flow into models used by rules in checkpoint A?" Vector search cannot traverse edges. A knowledge graph makes every hop explicit. Vector retrieval only finds locally similar chunks. A knowledge graph captures the full system topology — how checkpoints, rules, models, and variables connect — enabling questions no single chunk can answer. 2 Multi-hop reasoning 3 When the question is precise — "all checkpoints in environment X that depend on variable V" — fuzzy retrieval introduces noise. Graph traversal supports exact filtering, path constraints, and aggregation. Structured query

![](image_84.png)

![](image_85.png)

## Hybrid Knowledge Graph Schema

WHAT

### 01 Static Schema

Predefined node types and relationships — Checkpoint, Rule, Model, Variable. Versioned and frozen after stabilization. Rebuilt

only when the system structure changes. 02 Dynamic Schema No predefined types. Entities and relationships emerge automatically from written events — migrations, corrections, triage decisions. The schema grows with the system. checkpoi nt

WHY

### 01

Static alone is too rigid Real systems have exceptions, history, and edge cases that don't fit a fixed schema. A frozen graph cannot capture what happened — only what exists. 02

Dynamic alone is too loose Without a structural backbone, queries lose precision. There is no stable anchor for cross-layer joins, versioning, or deterministic traversal. 03

Hybrid gives both Deterministic traversal on the static layer. Contextual recall on the dynamic layer. The two meet at shared entity_id — one query, two memory types. QCon

![](image_86.png)

![](image_87.png)

![](image_88.png)

![](image_89.png)

![](image_90.png)

![](image_91.png)

![](image_92.png)

## Strategies to Build the Static Graph Schema

### Use case–driven

### Define the minimal core and necessary extensions based on key query/inference scenarios. Stability first

### The core should converge on validated, general concepts, avoiding the sinking of business-specific details into it. Alignable

Design stable access nodes for core entities, and, as the graph expands, ensure that through unified semantics or explicit mapping rules, different subgraphs can recognize the entity as the same object and participate in the same querying and merging processes.

![](image_93.png)

![](image_94.png)

## Claude 01 Generate Explores codebase & configs, drafts JSON with

extraction_logic

### for every entity &

### relationship › Human 02 Review

Edits extraction_logic, adjusts id_field conventions, confirms or rejects entity types › Claude 03 Execute Strictly follows JSON rules, pauses on ambiguity, never self-interprets › Claude 04 Validate Counts extracted vs expected, flags orphan nodes, reports undeclared types JSON Schema Contract

{ "label": "Agent", "source": "agents/\*.py", "id_field": "class_name", "extraction_logic": "Find classes inheriting BaseAgent, use class name as node ID", "properties": { "tools": "parse self.tools list", "memory_type": "check memory= param"

} } Human

edits this Alignable anchor Why This Works ◈ Human owns the rules extraction_logic is plain language written by the human. Claude executes, never interprets. ◉ Stability-first by default JSON naturally encodes stable entities first. Dynamic relationships added in later iterations. ◎ Alignable via id_field

A single id_field convention ensures static and dynamic layers merge cleanly. Claude code-Driven Knowledge Graph Extraction Workflow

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

![](image_107.png)

![](image_108.png)

## Building the Skill

### 01 Describe Goal & Boundary Natural language spec Tell Claude Code: Data source(code/rules), input (schema.json), output

(written nodes + validation report), and constraints (label-scoped delete, MERGE not CREATE). 02 Claude Code Generates Skill File Auto-generated .md Claude drafts the .claude/agents/kg-builder.md with YAML front matter (tools, description) and a structured prompt encoding all 6 pipeline steps. 03 Review & Embed schema.json Path Human review gate

Human reviews the skill file. Key edit: point the skill at the human- approved schema.json so it never reads an unreviewed file. 04 Run Once — Ver Acceptance signal ify Output

### Trigger the skill. Claude Code installs deps, fetches data, executes

extraction logic, writes to Neo4j, and prints a node-count diff as the

acceptance signal. What the Skill Looks Like --- name: kg-builder

description: Build KG schema from codebase using JSON spec

### tools: - bash

- read_file --- \# Pipeline 1. Install deps

### 2\. Fetch source data

3\. Load schema.json \<- reviewed

4\. Clear by label 5. Extract & MERGE 6. Validate & report When It Runs Trigger: claude kg-builder in project root Input: schema.json (human-approved) Output: node count diff + orphan report Re-runnable: full rebuild each time Build a Agent Skill for KG construction

![](image_109.png)

![](image_110.png)

![](image_111.png)

![](image_112.png)

## Are Agent Skills also a form of Memory？

Procedural Memory "I know how to do X"

In humans How to perform tasks, skills, habits and automatic behaviors

In Agent system

Claude Code Skills Predefined queries + dynamic generation + verification of sufficiency and necessity

^ calibrates via past

experience provides schema for generation

### Episodic Memory "I remember X" In humans

Personal experiences, conversation history, temporal events

In Agent system

Temporal events are persisted in graph form. Semantic Memory "I know X" In humans Factual knowledge, concepts, entities and their relations In Agent system Knowledge Graph Checkpoint / Rule / Variable structured entities and relationships

![](image_113.png)

![](image_114.png)

![](image_115.png)

![](image_116.png)

![](image_117.png)

## Where Are We

Solved What existing KG + Skills gave us 01 Knowledge Structure Static KG Checkpoint → Rule → Model → Variable dependencies

are explicit, queryable, and maintainable via schema.json

02 Intelligent Query Routing Query Skills Pre-defined graph traversal for known tasks. Schema- aware generation + self-validation for unknown queries. 03 Procedural Memory Memory Types Skills encode how to act — completing the Episodic / Semantic / Procedural memory architecture.

Still Open What existing KG cannot handle Knowledge Conflict

In development and migration, multiple versions of the same

entity co-exist across environments. The graph has no confidence mechanism to determine which version is the source of truth. dev rule R v2.1 vs prod rule R v2.0 — which one does the query

reflect? Structure vs. Semantics Gap Graph traversal finds explicit edges. Vector search finds

semantic similarity. But real questions span both — and no single query can bridge them today. "Which rules with a history of issues depend on variable V?"

![](image_118.png)

![](image_119.png)

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

# Memory Evolution

![](image_125.png)

![](image_126.png)

![](image_127.png)

![](image_128.png)

![](image_129.png)

## 01 Ambiguity & Entity Alignment

The same concept carries different names across checkpoints. When new knowledge is written in, there is no mechanism to

recognize it as an existing entity. Before risk_score

(checkpoint A) riskScore (checkpoint B) ✕ After entity resolution risk_score (checkpoint A) riskScore (checkpoint B) SAME_AS Without resolution, cross-checkpoint queries return incomplete

results — the graph looks connected but has silent gaps. 02 Interaction Feedback Loop User feedback during interaction is itself new knowledge —

a correction, a judgment, a refined procedure. A static

graph has nowhere to put it. User interacts

with Agent \>

Gives feedback or correction \> Feedback becomes new memory

New memory can take three forms:

Graph edge structural update Event node episodic record Skill update procedural memory Each interaction is a learning opportunity. Ignored feedback

### is lost knowledge. A memory that cannot correct itself is just a snapshot. Knowledge evolves — so must memory.

### Why Memory Must Evolve

![](image_130.png)

![](image_131.png)

![](image_132.png)

![](image_133.png)

![](image_134.png)

![](image_135.png)

![](image_136.png)

![](image_137.png)

## 01 Bi-temporal Model

### When it happened vs. when we knew

Every fact carries two timestamps: the time the event occurred and the time it was written into the graph. This lets the Agent

reason about the past without being confused by late-arriving or corrected information. Supports "what did we know at time T?" queries 02 Entity Resolution New knowledge finds its home When a new node is written in, Graphiti checks whether it already exists under a different name or alias. If it does, it creates a SAME_AS edge rather than a duplicate node — keeping the graph complete and connected. Directly addresses the ambiguity problem

03 Conflict Resolution

### Contradictions are adjudicated, not overwritten

When two facts contradict each other, Graphiti does not silently overwrite. It retains both versions with their validity windows, and uses recency and source confidence to determine which is

currently authoritative. No more silent MERGE overwrites 04 Hybrid Retrieval Graph traversal + semantic search in one query A single query can combine structured graph traversal (follow explicit edges) with vector-based semantic search (find conceptually related nodes). The two modes complement each other — closing the gap that Cypher alone cannot bridge. Resolves the Structure vs. Semantics Gap

What is Graphiti

![](image_138.png)

![](image_139.png)

![](image_140.png)

![](image_141.png)

![](image_142.png)

![](image_143.png)

### Static KG holds structure — Graphiti holds what happened and what we learned Static KG

Checkpoin

t · Rule · Model · Variable · Business Logic + Graphiti Events · Decisions · Feedback · LearnedBehaviors Structural Events

### Written during development & migration

Migration Record A checkpoint was migrated using approach X. Special handling

applied to field Y due to legacy exception in environment Z. Exception Annotation

Checkpoint C has a non-standard behavior: condition A triggers path B instead of default path D. Reason: downstream dependency constraint. Business Description Update A new business rule was added to Checkpoint E: transactions

above threshold T now require secondary validation. Interaction Events Written during Agent interactions User Correction Agent suggested approach X for migrating checkpoint A. User corrected: approach Y is required because of constraint B. This judgment is now part of memory. Triage Judgment Production issue traced to variable V returning null under

condition C. Root cause confirmed. Resolution: add null guard at rule R. Stored as episodic record. Skill Refinement After repeated corrections on checkpoint type X, a new procedural rule is formed: always check dependency chain depth before proposing migration order. Example query spanning both layers: "Which checkpoints with past migration issues depend on variable V?" → graph traversal + episodic

recall, unified. How We Use It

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

Memory is not a database. It's an organism — it grows, corrects itself, and gets smarter with every interaction. Semantic Memory Static KG

### Knows the structure

Checkpoint → Rule → Model → Variable. The stable skeleton of the system. Queryable, maintainable, rebuilt on demand. Stable · Explicit · Structural

Episodic Memory Graphiti Knows what happened

Migration decisions, exceptions, user corrections, triage resolutions. Every event

is timestamped, resolved, and searchable. Temporal · Evolving · Contextual Procedural Memory Skills Knows how to act

Pre-defined queries for known tasks. Dynamic generation for unknown ones. Refined over time by feedback from Episodic memory. Executable · Adaptive · Learned

Grows new knowledge from every event Corrects conflicts resolved by recency + confidence Learns feedback refines

procedural skills Memory as an Organism

![](image_155.png)

![](image_156.png)

![](image_157.png)

![](image_158.png)

![](image_159.png)

![](image_160.png)

![](image_161.png)

![](image_162.png)

# Memory Evaluation

![](image_163.png)

![](image_164.png)

![](image_165.png)

![](image_166.png)

![](image_167.png)

## The Evaluation Targets

### Correctness Agent retrieves the correct

memory (migration record, exception, rule). Measured by contextual recall and precision

against ground truth. Retrieval Faithfulness Final response is faithful to retrieved content, traceable to a real memory node, with no hallucinated procedures or migration approaches. Answer Safety After any memory update (e.g., KG version bump or new Graphiti event), previously correct answers remain correct; validated via golden cases and

## scheduled regression runs. Regression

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

## Single Query Evaluation with DeepEval

### How It Works

Every Skill execution produces an evaluation triple: the original question (input), the memory nodes retrieved from KG

\+ Graphiti (context), and the Agent's final answer (output). This triple is fed to DeepEval, which scores each metric independently. Results are logged and aggregated into a per- run report.

Input → Retrieved Context → Output →DeepEval When It Runs ⏱ Scheduled Weekly automated run — the baseline

cadence � KG Version Bump Whenever a new version of the Static KG is released ▶ Manual After a migration batch, or when

regression is suspected 01 ContextualRecallttietric Coverage How much of the relevant memory was actually retrieved? Catches the case where a partial graph query misses critical nodes. 02 ContextualPrecisionttietric Precision

Of everything retrieved, how much was actually relevant? High precision means no noise — retrieved context stays on-topic. 03 Faithfulnessttietric No Hallucination

Does the final answer stay grounded in what was retrieved? Any claim not traceable to a memory node is a faithfulness violation. 04 AnswerRelevancyttietric On-Target

Did the Agent actually answer the question that was asked? Guards against technically faithful but irrelevant responses.

![](image_179.png)

![](image_180.png)

![](image_181.png)

![](image_182.png)

![](image_183.png)

![](image_184.png)

![](image_185.png)

![](image_186.png)

## Task Level Regression with Agent and Skills

### What is a Golden Case?

Task "Migrate the variable x to EDP?" Expected

The actual migrated variable by Human Actual The result of the migration by Agent

load_golden_cases Skill — Execution Flow

Load Read golden cases file → Validate format Load .json golden cases. Each case must have question, expected_answer, expected_sources. Abort if schema invalid. Execute

Run Agent query → Capture triple For each case, invoke the three-layer query Skill. Capture input / retrieved context / output as evaluation triple. Score

Evaluation Skills scoring → Compare vs expected Run all four metrics against each triple. Compare the actual result vs expected result. Give each task a score. Report Score trend per case → Aggregate

report Check each golden case's score and its trend. For items with significant score drops, use an Agent to analyze differences in search strategies and resulting outputs.

![](image_187.png)

![](image_188.png)

![](image_189.png)

![](image_190.png)

![](image_191.png)

# Takeaways

![](image_192.png)

![](image_193.png)

![](image_194.png)

![](image_195.png)

![](image_196.png)

## Think big, start small. Begin with real-world

problems and define the question precisely. Start smart Let industry developments propel your work, not disrupt it. Choose wisely Favor small, focused combinations over large, all-in-one platforms; defer nonessential work. Execute

### efficiently

### Never forget to assess and measure. Evaluate rigorously

![](image_197.png)

![](image_198.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_199.png)

![](image_200.png)

![](image_201.png)

![](image_202.png)

![](image_203.png)
