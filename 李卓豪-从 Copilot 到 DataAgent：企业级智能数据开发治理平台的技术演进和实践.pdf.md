<!-- Auto-extracted by KBase Mind from: 李卓豪-从 Copilot 到 DataAgent：企业级智能数据开发治理平台的技术演进和实践.pdf | 22395 chars -->

## 从Copilot 到 DataAgent：企业级智能 数据开发治理平台的技术演进和实践

## 李卓豪

### 网易智企.数帆数据开发治理平台技术负责人

![](image_0.png)

![](image_1.png)

![](image_2.png)

![](image_3.png)

![](image_4.png)

### 目录 01 02 03 04 06 05 背景与演进历程：从Copilot到

DataAgent

核心技术架构实现 关键能力的技术实现

落地挑战与评估体系

未来展望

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

### 从Copilot到DataAgent 背景与演进历程

![](image_20.png)

![](image_21.png)

![](image_22.png)

![](image_23.png)

![](image_24.png)

## 数据开发治理平台在数据价值链路中的定位和业务痛点

### 数据应用产品：ChatBI、智能问数

数据开发治理：EasyData

NDH：Hadoop & AI 支撑底座

指标、表、模型映射

集群任务诊断 Cli、Skills

![](image_25.png)

![](image_26.png)

![](image_27.png)

| AI浪潮下需求痛点 |  |  |  |
| --- | --- | --- | --- |
| 新项目实施，数据建设初 | 对于持续稳定发展的业 | 存储计算资源不断消耗， | 新人如何快速的熟悉数据 |
| 始化效率有不断提升的需 | 务，基线不断地添加新任 | 每年都需要运动式的治 | 架构、安全可靠地工作； |
| 求：企业存量数据标准词 | 务，如何高效的保障基线 | 理，上任务容易下任务难 | 如何专注数据设计自身， |
| 典挖掘、批量数据入仓、 | 产出，系统性降低风险是 |  | 而不是数据存储、计算引 |
|  | 核心业务关注，能否智能 |  |  |
| 核心字段发现等 |  |  | 擎特性 |
|  | 重构数仓 |  |  |
| 初始化效率低 | 数仓基线优化 | 资源持续优化 | 研发效率提升 |

![](image_28.png)

![](image_29.png)

## 1 自然语言实现短链路典型单一场

景，比如具体表权限申请、数据

### 服务API创建

ChatAPI 2 通过模型微调实现数据开发、 自助分析取数SQL补全，提升

### 研发效率 SQL提示补全

3 进一步开发提效，SQL生 成、优化、纠错、数据质量

### 任务、词典提取、找表

Copilot 4 模版业务场景数仓智能 化一键构建

AutoETL Copilot探索：提升开发效率

![](image_30.png)

![](image_31.png)

## 业务自建Ai应用 OpenAPI \&MCP 面向解决具体问题

### 用户自定义的工作流程 场景Skills

更好的产品体验 、企业安全

端到端场景需求 内嵌DataAgent

### 数据开发的vibe coding 数据开发的sdd

Cli Tools

P 全场景 端到端 C A D Agent技术爆发：从ffi开发ffi到ffi全场景ffi的范式跃迁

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

# 核心技术架构实现

![](image_43.png)

![](image_44.png)

![](image_45.png)

![](image_46.png)

![](image_47.png)

## Copilot 架构

业务层 Dify Copilot（辅助开发） 代码生成 代码纠错 代码解释 Agent（自主决策） SQL Copilot

代码补全 治理 Copilot 质量规则 标准分词 智能找数 元数据 Copilot

生成补全 安全 Copilot 敏感识别 分类分级 运维 Copilot 失败诊断 任务优化

智能数据集成与调度

智能质量监控与修复

智能数据治理与审计 智能数据查询与分析 知识库管理 LLM管理 供应商 模型

### 安全管理

### 访问审计 访问控制 系统知识

业务、行业知识 监控分析

反馈收集 配额控制 埋点统计 行为分析 接入层 OpenAPI WebAPI 应用层 离线开发 自助分析 任务运维 数据地图 数据质量 数据标准 前端交互

数据层 RDS ES PG 接入层 ED库 Kafka OpenAPI MCP 基建层 云厂商 LLM LLM 插件 OpenAI LLM 网易有灵 LLM AI APP 插件 Dify Coze CoreAgent MCP Client SDK 任务数据 表数据 标签数据 函数数据 知识库 业务数据 用户评价 召回评价 评价体系 Copilot架构

![](image_48.png)

![](image_49.png)

## Copilot能力跃进：从通用LLM到企业知识增强

LLM 的局限

### ? 幻觉风险

### 生成不存在的字段、SQL语 法错误 \! 语境缺失

不懂内部术语、表关

系、业务规则

T 知识滞后 无法感知最新业务变更 和数据 X 输出随机 相同问题每次答案不一

样 知识增强 Copilot

用户查询输入 意图理解解析 知识检索 (RAG) LLM 增强生成

企业级精准回答 知识库

知识库核心价值

M 记忆沉淀 历史SQL、最佳实践复 用 C 语境感知 表关系、业务术语理解

R 规范统一

标准定义、口径一致性 S 效率提升 秒级响应、降低重复工 作 知识增强跃迁 \! ✓

![](image_50.png)

![](image_51.png)

## 知识库架构

离线开发 UDF ES 离线开发 自助分析 点赞代码 UDF 代码 元数据 样例数据 分区信息 数据源

表数据 主题域 分层 指标 维度 标签 度量 主键 治理标签 备注 业务数据 数仓加工 Dify加工

知识库管理

SQL片段 表元数据 UDF 指标 系统函数 系统常量 加工数据 登记数据 系统知识库 SQL模 板 SQL片段 专业术语 业务流程

业务知识库 行业知识库

知识库

向量 数据库 SQL块

多表关系 计算逻辑 内部术语 业务规则 时间参数 多表关系 知识评价 知识召回 知识存储 ES Easy

Copilot 知识加工 向量化 用户评价 命中评价 相似度检测

![](image_52.png)

![](image_53.png)

![](image_54.png)

![](image_55.png)

![](image_56.png)

![](image_57.png)

![](image_58.png)

![](image_59.png)

## AutoETL架构

### 标准化的业务场景模版抽象，

根据数据源实际情况进行AI改写模版

新数据源系统

适配新环境的标准化业务数仓构建 模版引擎生效

![](image_60.png)

![](image_61.png)

![](image_62.png)

## 从 Copilot 到 Agent：可控的自主化演进

### � Copilot 阶段：确定性辅助 ✅ 已解决：知识沉淀、语境感知、 生成质量 ✅ 模式：人主导决策、AI辅助执行

⚠局限：

· 需要人工触发、单步响应

· 被动执行，无法自主规划 � 能力跃迁："执行者ffi到ffi决策者" Copilot Agent

单步响应 → 多步规划 即时生成 → 持续迭代

人类触发 → 目标驱动 辅助工具 → 数字员工

� 分层解耦：通用 + 垂直 ▸ 通用 Agent 底座

意图理解 | 任务规划 | 反思纠错

### ▸ 垂直 Sub Agent 插件

### 数据开发 | 任务运维 | 数据治理

### ▸ 垂直 Tool、Skill

## �演进策略：通用Agent承载不确定性，垂直组件处理确定性，实现可控的自主化

## SQL执行 | 智能运维 | 质量校验

![](image_63.png)

![](image_64.png)

## DataAgent

可观测性 日志 追踪 监控 审计 模型层 OpenAI Anthorpic DeepSeek 本地模型

执行层 数据开发 Tool 数据运维 Tool 数据治理 Tool 知识库 Tool 反馈层

评估 反馈 纠错 安全层

提示词安全 数据安全 Tool权限 记忆层 短期记忆 长期记忆

领域知识 编排层 意图拆解 动态规划 调度 结果评估 反思纠错 仲裁 主Agent (ReAct) SubAgent (配置接入) 数据开发 Agent 任务运维 Agent 元数据 Agent 数据治理

Agent 接入层 SSE WebSocket 事件总线 客户端层 多租户 多会话 流式展示

![](image_65.png)

![](image_66.png)

## DataAgent关键模块

![](image_67.png)

![](image_68.png)

![](image_69.png)

![](image_70.png)

## DataAgent Case：智能运维

� 用户 基线报警：任务 dws_xxx 实例 95021 失败 已阻塞下游 3 个任务 � Agent

收到，正在排查实例 95021 失败原因... ① 调取调度系统执行日志 ② 调取 Spark on Yarn 运行日志 � Agent 诊断完成：OOM（内存溢出）

当前运行内存：4G 根因：数据量增长导致 Executor 内存不足 建议：调整内存至 6G 后重跑 � 用户 确认，调整到 6G 重跑 � Agent 正在执行重跑... 监控中

实例 95021 重跑成功 ✅ 基线恢复正常 ✅ 下游 3 个任务已自动恢复调度 Agent 工具调用链路

� 提取实例ID 报警信息 → 实例ID: 95021 � 调度日志 调用 EasyTaskOps CLI 获取任务执行日志

⚡ Yarn日志 调用 Spark History API 获取 Executor 运行日志

� OOM诊断 模型识别: OutOfttiemoryError 当前内存 4G → 建议 6G ✅ 执行重跑 调用重跑 API，检查状态 SUCCESS，检查基线恢复

![](image_71.png)

![](image_72.png)

# 关键能力的技术实现

![](image_73.png)

![](image_74.png)

![](image_75.png)

![](image_76.png)

![](image_77.png)

## 为什么需要 SQL 片段提取？

## ❌ 通用LLM的真实表现 ✅ SQL片段提取：企业知识资产化

### "造假ffi——编造不存在的表名和字段名

模型不知道你有哪些表，它会猜

"漏条件ffi——遗漏 is_deleted=0 等业务规则

隐性知识，新人也不一定知道 "凭感觉ffi——没有历史范例可参考

每次从零生成，准确率低

"写冗长 Promptffi——用户需手动补全上下文

提示词复杂度 \> 直接手写 SQL 终结ffi造假"

基于真实SQL，表名、字段100%准确

捕获ffi漏条件"

自动沉淀业务规则，is_deleted=0 内置 告别ffi凭感觉" 历史范例即插即用，准确率大幅提升

简化ffiPrompt" 片段即结构上下文，Agent直接召回

## � SQL片段不是文档，是给 Agent 召回的结构化上下文，是 RAG 的精准知识

![](image_78.png)

![](image_79.png)

## SQL片段提取

## � SQL片段 = 带业务注释的 SQL+ 语义描述

采集

### 拆解 匹配 富化 入库

线上真实SQL 只保留SELECT，

### JOIN \<= 2

关联元数据（表、

### 字段、血缘）

补充描述、场景、 注释 向量存储，支持语

义检索

保留

SELECT 片段提取

### 控制表数量

限制库表 保留备注

结构化输出 任务代码

### 关联数据

字段元数据

表元数据

结构化输出

### 字段枚举值 业务规则

原始片段 表注释 字段注释

常量 变量化 代码片段

表名 业务线 代码片段 业务规则

### 片段标题 使用粒度 使用场景

![](image_80.png)

![](image_81.png)

## SQL 片段抽取

① 获取真实代码 业务RDS → 完整SQL ② 片段提取

保留SELECT核心逻辑 ③ 获取关联元数据 表DDL + 字段信息 ④ 结构化输出 综述·粒度·场景·SQL

输入：业务计算回调比率特征的真实SQL

WITH tmp AS ( SELECT material, AVG(video_callback), ... FROM (

SELECT flight_id... FROM iad_dwb_prod.dwb...di WHERE d = '...' AND exposure \> 0 ) ta JOIN (

SELECT mal_id FROM adman.ad_material WHERE d = '...' AND ... GROUP BY mal) tb ON

ta.material = tb.material_id GROUP BY material, flight_id) INSERT TABLE iad_algorithm_prod.link_send_feature PARTITION(d=...)

SELECT ceil(vid_scorett100), vid_sum, ... exp_sum, material, flight_id

FROM tmp 片段及关联的元数据 "表名": "iad_dwb_prod.dwb_evt_iad_ctrfeature_di", adman_adcore_db_ods_prod.ad_material "字段": "material , video_callback, flight_id, content_show_type, ..."

"过滤条件": "d, content_show_type", "SQL片段(去CTE，保留SELECT核心)":

SELECT material, flight_id, AVG(video_callback) vid_score ... FROM iad_dwb_prod.dwb_evt_iad...di

JOIN adman...prod.ad_material ON material = material_idWHERE d = '...' AND exposure \> 0 GROUP BY material, flight_id 结构化输出 【综述】通过dwb_evt_iad_ctrfeature_di表关联ad_material素材表，按素

材×投放计划粒度聚合广告回调指标，构造交叉比率特征。 【粒度】以素材ID×投放计划ID为粒度主体，每行代表一个素材在某个投放计

划下的回调指标聚合值及其交叉比率特征。 【场景】构建广告投放链路中的发送特征，通过视频回调等指标的交叉比率， 刻画素材×计划维度的投放效果，支撑广告投放模型的特征输入与效果预估。 【SQL】 SELECT material, -- 素材ID flight_id, -- 投放计划ID AVG(video_callback) vid_score, -- 视频回调均值 SUM(video_callback) vid_sum, -- 视频回调总和 ... -- 其余比率特征 FROM iad_dwb_prod.dwb_evt_iad...di -- CTR特征明细表 JOIN adman_...prod.ad_material -- 素材维表 ON material = material_id WHERE d = '...' AND exposure \> 0 -- 指定日期且有曝光 GROUP BY material, flight_id

![](image_82.png)

![](image_83.png)

## 如何实现高质量 SQL 生成？

## 常见 ChatBI 方案 数据开发方案

### 自然语言 指标/标签 SQL 自然语言 SQL片段等知识召回 SQL �SQL片段是代码生成的精准知识基础，对代码生成质量至关重要！

## 面向业务用户，依赖预定义指标体系，灵活性受限 面向数据开发 / 分析师，无需预定义指标，灵活可

## 变

![](image_84.png)

![](image_85.png)

## SQL代码生成

### 自然语言 结构化 精准知识 SQL

问题明确&改写 改写模板 行业知识 业务知识 用户问题

改写问题 意图反问 明确&改写 改写问题 表识别

表元数据 SQL片 段 系统知识

多表关系 计算公式

业务规则 知识召回

（语义检索、关键字检索）

知识召回 改写问题 代码生成

输出 SQL 代码生成 生成 SQL

语法纠错 元数据

基于语法 树纠错 输出 SQL 代码纠错 SQL模 板 召回知识

![](image_86.png)

![](image_87.png)

## SQL 代码生成

① 问题改写 自然语言 → 结构化JSON

② 知识召回 表DDL + 字段元数据 ③ 代码生成 改写问题+知识+模板→SQL

用户原始问题

**我要查询唯品会的合约人群包，两部分人取并集，第一部分是30**

天内点击过唯品会/淘宝/京东素材的（点击表和素材标签表关 联），第二部分是美妆兴趣标签等级 ≥ 2 ， 然后这些人还得是装了唯品会 App

改写后结构化JSON "问题类型": "数据查询", "问题改写": "(1)近30天点击过唯品会/淘宝/京东素材用户；

(2)美妆兴趣标签等级≥2的用户。

**(1)并集(2) 再 交集 安装唯品会App的用户", "过滤条件":**

sponsor_group_name : "唯品会/淘宝/京东" tag_name : "美妆" cpm_level :"≥2" app_list :"唯品会" "假设性回复": 假设查询将从广告素材点击行为和美妆兴趣标 签两个维度筛选用户取并集，再与唯品会App安装用户取交

集，返回去重后的user_id 生成SQL SELECT DISTINCT ta.user_id

**FROM ( -- Part1: 30天内点击唯品会/淘宝/京东素材**

SELECT t1.user_id FROM (SELECT dt, murs AS user_id, material_id FROM dwd.dwd_iad_adx_click_di

WHERE dt \>= date_sub(...,30)

**GROUP BY 1,2,3) t1**

JOIN (SELECT d, material_id FROM iad_preformat.dspmaterial_... WHERE sponsor_group_name LIKE '%唯品会%' OR '%淘宝%' OR '%京东%' GROUP BY 1,2) t2

ON t1.material_id=t2.material_id AND t1.dt=t2.d UNION -- Part2: 美妆兴趣标签等级≥2 SELECT murs AS user_id

FROM iad_preformat.dmp_adx_rank_... WHERE tag_name LIKE '%美妆%' AND cpm_level \>= 2 ) AS ta JOIN ( -- Part3: 安装唯品会 App SELECT user_id FROM iad_dwb_prod.dwb_app_install_... WHERE array_contains(app_list,'唯品会') ) AS tb ON ta.user_id = tb.user_id 召回：表元数据 dwd.dwd_iad_adx_click_di murs (user_id), material_id, dt iad_preformat.dspmaterial...tags_dd material_id, sponsor_group_name, d

iad_preformat.dmp_adx_rank..level_dd murs (user_id), tag_name, cpm_level

iad_dwb_prod.dwb_app_install...dd

user_id, app_list 召回：代码片段 SELECT t1.user_id FROM (SELECT dt, murs AS user_id, material_id

FROM dwd.dwd_iad_adx_click_di WHERE dt \>= date_sub(..., 30) GROUP BY 1,2,3) t1 JOIN (SELECT d, material_id FROM iad_preformat.dspmaterial_... WHERE sponsor_group_name LIKE '%唯品会%' OR ... '%淘宝%' OR ... '%京东%' GROUP BY 1,2) t2 ON t1.material_id = t2.material_id AND t1.dt = t2.d

![](image_88.png)

![](image_89.png)

## Data Agent 如何调用工具？

## ❌ 传统方式：GUI 自动化 截图识别 → 脆弱，UI 变更即失效

### 每步都需要 LLM 推理 → 慢且贵 无法批量编排 → 缺乏可组合性 无结构化输出 → Agent 难以解析

✅ CLI 天然适合 Agent 结构化输入输出 → JSON 直接解析

零 LLM 运行时成本 → 确定性执行

管道机制可组合 → 多命令串联编排 对人类可见可调试 → 复现 Agent 行为

## �CLI 不仅是 Agent 的交互方式，更是 Token 效率的最优解

![](image_90.png)

![](image_91.png)

## CLI vs MCP 的核心差距

## MCP 方案 CLI 方案

### MCP 把知识放在了运行时的上下文窗口里 CLI 把知识放在了模型的训练数据里

Schema 注入 ~28,000 tokens

工具选择 ~3,200 tokens

50台设备总计 ~145,000 tokens Schema 注入 0 tokens 命令组合 ~800 tokens 50台设备总计 ~4,150 tokens

## Token 效率差距：35 倍

## �业界验证：钉钉、飞书、企业微信 72 小时内争相开源 CLI

![](image_92.png)

![](image_93.png)

## 我们的选择：为 Agent 设计的 CLI

### ① 默认非交互

Agent 无法处理交互式提示

② 结构化输出 --format json 是标配

③ 快速失败

错误告诉 Agent 怎么修

④ 安全重试 幂等操作 + dry-run 预览

⑤ 渐进式发现

\--help 让 Agent 按需获取 ⑥ 可组合 输出格式一致，管道串联

⑦ 有界响应 限制输出量，高信噪比

![](image_94.png)

![](image_95.png)

## EasyData Cli & Skill

GateWay（HTTP/MCP） Shortcuts (高频快捷命令，手工封装)

Service Commands (1:1 映射OpenAPI)

三层命令 Web API (前端 API) 构建嵌入 定时刷新 Schema管理

全局命令

全局命令 & Flags 全局Flags 配置存储 存储 Token加密存储

Command Schema 存 储 AK/SK 安全认证 OAuth2 EasyData CLI EasyData Cli Skill

配置管理 命令缓存 工作流程 公共Flags

子产品说明

帮助

帮助命令 内省 实时刷新 错误处理 重要规则

使用示例

![](image_96.png)

![](image_97.png)

## EasyData GateWay GateWay

MCP HTTP（OpenAPI、CLI）

### 协议 MCP Schema 内存 数据库 定 时 更

新 主 动 推 送 合法性校验 安全认证 AK/SK

### (个人/客户端) 权限校验 (个人/项目/项目组)

Proxy 请求转发 传递上下文 安全认证

### OAuth2 (Device/客户端)

Scope权限 (资源域ti资源ti操作)

前端 接口 认证 EasyOpenAPI

### 解析包装

OpenAPI MCP Schema task schedule

EasyDMap

OpenAPI MCP Schema

table lineage

EasyTaskOps OpenAPI MCP Schema

instance baseline

单点系统 EasyDev

Cookie 管理 子产品

MCP/OpenAPI Web API � 一个服务 GateWay 作为统一入口

� 两项协议 HTTP + MCP ⚡ 三种能力 OpenAPI + MCP + CLI OpenAPI MCP Tool

## CLI

### Command

GateWay 将子产品的 OpenAPI 元数据 转换为 MCP Schema，再通过 CLI 层暴

露为命令行能力，实现一套架构统一对外

![](image_98.png)

![](image_99.png)

# 落地挑战与评估体系

![](image_100.png)

![](image_101.png)

![](image_102.png)

![](image_103.png)

![](image_104.png)

## 数据准备

### 微调训练数据准备 1

- 转义、中文编码、变量宏定义还原
- 辅助信息：业务小组、表、任务负责人、引 擎类型
- 超长SQL处理：构建大宽表

SQL预先处理

- 锚定业务场景，离线开发、自分析 2
- 基于sql行数
- 基于用户sql文件数
- 识别同一个任务在不同开发环境下的版本
- 识别用户之间copy修改

SQL的筛选 3 · 所有sql 按照时间顺序从小到大排序、遍历；

- 每条新时间戳的sql ，对比其前两小时内的其他sql · 如果2小时内存在一条sql 和当前sql 的 篇幅大小增 加或减小范围小于 1/2 并且 编辑距离小于 avg_word_len \* max(3, sql_word_num/10),则

认为是相似的。

- 删除前两小时内的相似sql，最大时间戳内的相似sql 替换该删除的相似sql。 SQL去重 4
- 基于引擎AST做数据切割
- 正常训练
- 分段训练 + 语法完整性校验
- 拆解为子查询单元
- 分层生成：先 CTE 定义，后主查询 SQL拆解

![](image_105.png)

![](image_106.png)

![](image_107.png)

![](image_108.png)

## 从细节优化模型效果

- 生成和上文风格不一致的错误语句
- 和上文的信息似乎存在严重割裂
- 不懂得从上文推测出补全类型是span补全，写 了一个功能独立的行。
- 重复了与下文重复的sql语句

关联现象

### · 用户临近时间的点击操作序列，以时间戳为顺序

组织

- 用户的SQL代码历史书写记录，用于微调
- 用户对这个SQL补全的评价（赞或踩）、修改意 见反馈入口 其他细节-潜在埋点建议

![](image_109.png)

![](image_110.png)

![](image_111.png)

## Text-to-SQL评估体系

### · 统一评分标准：评估维度清晰、兼顾单个sql 和

整体能力

- 支持规模自动化：能对数百上千条评测样本做全 量回归，支撑版本对比与长期演进
- 支持结果分析：测试过程trace关键链路信息、 给哪些维度、复杂度表现不佳 评测系统目标
- EX：核心指标，是否完全正确
- Intent Match Score，衡量查询意图匹配
- 静态结构对比：SQL结构对比
- 动态结果验证：结果等价判断 评估指标
- 用户提供，即人工整理
- 从线上新sql任务提取
- sql自动复杂度打标
- sql数据整理：sql真实跑通，sql有下游依赖
- sql扩展：主要是做算子变异：select、join、 where、聚合、order 高质量评测集
- 维度设计：表、字段、条件、聚合、加工
- 权重与综合得分
- L1-L6成熟度等级 成熟度分级

![](image_112.png)

![](image_113.png)

## Text-to-SQL评估系统

![](image_114.png)

![](image_115.png)

![](image_116.png)

## 产品AI Native化

![](image_117.png)

![](image_118.png)

![](image_119.png)

# 未来展望

![](image_120.png)

![](image_121.png)

![](image_122.png)

![](image_123.png)

![](image_124.png)

## 场景化Skill

![](image_125.png)

![](image_126.png)

![](image_127.png)

# THANKS

## 大模型正在重新定义软件

### Large Language Model Is Redefining The Software

![](image_128.png)

![](image_129.png)

![](image_130.png)

![](image_131.png)

![](image_132.png)
