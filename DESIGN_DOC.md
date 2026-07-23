# Ruyi AssetOps 工业设备智能运维平台 — 设计文档

> **版本**: v0.1.0 | **日期**: 2026-07-23 | **状态**: 原型验证阶段

---

## 目录

1. [项目背景、现实意义、创新性](#1-项目背景现实意义创新性)
2. [需求分析](#2-需求分析)
3. [技术方案](#3-技术方案)
4. [测试方案及结果](#4-测试方案及结果)
5. [安装部署指南](#5-安装部署指南)

---

## 1. 项目背景、现实意义、创新性

### 1.1 项目背景

现代工业制造场景中，设备故障导致的非计划停机是造成产能损失的首要原因。据统计，制造业每年因设备故障造成的损失高达数千亿美元。传统的设备维护模式以**事后维修**（Reactive Maintenance）和**定期维护**（Preventive Maintenance）为主，前者在故障发生后被动响应，后者按固定周期更换部件而不管实际状态——两者均无法在成本与可靠性之间取得最优平衡。

**预测性维护**（Predictive Maintenance, PdM）作为工业4.0的核心技术之一，通过实时采集设备传感器数据（温度、转速、扭矩、振动等），利用统计分析、机器学习和领域知识，在故障发生**之前**识别异常趋势、诊断故障类型、生成维修方案，从而将"被动救火"转变为"主动防范"。

本项目 **Ruyi AssetOps（如意资产运维）** 是一个面向工业设备的**智能运维平台**，基于学术界最新的 AssetOpsBench 框架（IBM Research, KDD 2026 录用）设计理念，融合**多智能体自主编排**（Multi-Agent Orchestration）与**大语言模型增强诊断**（LLM-Augmented Diagnostics），实现从传感器数据采集、异常检测、故障匹配、维修方案生成到工单全生命周期管理的一站式闭环。

### 1.2 现实意义

| 维度 | 传统模式痛点 | Ruyi AssetOps 解决方案 |
|------|-------------|----------------------|
| **故障发现** | 依赖人工巡检，滞后数小时甚至数天 | 实时传感器监测，基于统计模型的秒级异常检测 |
| **故障诊断** | 高度依赖专家经验，知识传承困难 | LLM增强的自动诊断 + 故障案例库匹配，知识可沉淀 |
| **维修决策** | 凭经验制定方案，缺乏标准化 | 结构化维修模板（步骤、物料、工时），一键生成工单 |
| **运维协同** | 信息孤岛，跨角色沟通成本高 | 统一的仪表盘、诊断记录、工单流转，全程可追溯 |
| **知识复用** | 专家经验随人员流动而流失 | ChromaDB向量知识库 + 故障案例库，持续积累与检索 |

### 1.3 创新性

1. **Agent轨迹全记录**：独创7步诊断流水线（设备查询→异常分析→故障匹配→LLM建议→诊断摘要→维修方案→工单创建），每一步的输入/输出/状态均以结构化JSON轨迹记录，实现诊断过程全链路可审计、可回溯。

2. **LLM增强与降级双模式**：系统优先调用大语言模型（DeepSeek/Qwen）生成自然语言诊断摘要和补充性故障模式建议；当LLM不可用时，自动降级为模板化输出，确保系统**永远可用**——即使离线也能输出基本的诊断结论。

3. **多层级知识库融合**：将**结构化故障案例库**（SQL，用于精确的故障模式匹配）与**向量化文档知识库**（ChromaDB，用于语义级RAG检索）结合，兼顾精确匹配与语义泛化。

4. **工业HUD可视化**：前端采用类驾驶舱仪表盘设计（HUD），以SVG拓扑图、雷达图、环形图等实时展现设备健康状态，支持中英文双语切换和暗色/亮色主题。

5. **全离线可运行**：采用SQLite + ChromaDB Embedded + 本地推理，无需依赖任何外部云服务即可完成核心诊断流程（LLM为可选增强）。

---

## 2. 需求分析

### 2.1 功能需求

#### F1. 监控仪表盘（Dashboard）

| 编号 | 功能 | 描述 |
|------|------|------|
| F1.1 | 设备健康率 | 基于异常评分的全局设备健康度百分比环形图 |
| F1.2 | 传感器活跃度 | 活跃传感器数量 / 传感器总数，监控数据采集覆盖度 |
| F1.3 | 实时告警 | 异常评分>0的诊断记录列表（前8条），含设备名、站点、故障模式、风险百分比 |
| F1.4 | 传感器趋势 (24h) | 近24小时传感器读数时间序列曲线，支持多传感器类型叠加对比 |
| F1.5 | 站点分布雷达 | 4个站点（MAIN/SITE_A/B/C）的设备分布雷达图 |
| F1.6 | 资产概览 | 6种资产类别（Chiller/Pump/Conveyor/Compressor/Fan/Motor）设备数量横向进度条 |
| F1.7 | 状态指标 | 设备状态（normal/warning/fault/offline）分布统计卡片 |
| F1.8 | 设备状态 | 正常/告警/故障设备的分类计数与占比 |
| F1.9 | 系统拓扑 | SVG径向拓扑图：中央健康圆盘 + 6颗轨道资产节点，动画粒子 + 发光连线，实时反映设备健康状态 |

#### F2. 设备查询（Devices）

| 编号 | 功能 | 描述 |
|------|------|------|
| F2.1 | 站点筛选 | 按站点（MAIN / SITE_A / SITE_B / SITE_C）过滤设备 |
| F2.2 | 资产类别筛选 | 按资产类别（Chiller / Pump / Conveyor / Compressor / Fan / Motor）过滤设备 |
| F2.3 | 状态筛选 | 按设备状态（normal / warning / fault / offline）过滤设备 |
| F2.4 | 关键词搜索 | 按设备名称或ID模糊搜索，支持分页（20条/页） |
| F2.5 | 查看详情 | 点击进入详情页：基本信息卡片 + 传感器读数卡片（5–10个传感器）+ ECharts时间序列折线图（500点 + dataZoom）+ 近期诊断 + 工单列表 |

#### F3. 诊断与维护（Maintenance）

| 编号 | 功能 | 描述 |
|------|------|------|
| F3.1 | 一键诊断 | 选择设备→执行7步诊断流水线→展示AgentTrace时间线+传感器异常分析+结构化维修方案 |
| F3.2 | Agent轨迹可视化 | 垂直时间线展示每一步工具调用的名称、状态（完成/运行/失败/跳过）、输入输出摘要 |
| F3.3 | LLM故障模式建议 | 展示LLM推荐的额外故障模式标签（紫色药丸），补充案例库未覆盖的模式 |
| F3.4 | 维修方案导出 | 诊断结果支持一键导出为PDF（fpdf2）或Word（python-docx）文档 |
| F3.5 | 工单管理 | 完整生命周期：pending→approved→assigned→in_progress→completed→closed（支持cancelled分支） |
| F3.6 | 故障案例库 | 7种故障模式的卡片式浏览，含故障模式、严重程度、适用资产类别、根因、预计工时 |
| F3.7 | 诊断历史 | 历史诊断记录列表，含匹配故障模式、时间戳、异常评分、摘要摘要 |

#### F4. AI对话（Chat）

| 编号 | 功能 | 描述 |
|------|------|------|
| F4.1 | 多轮对话 | 支持基于conversation_id的多轮上下文记忆，自动记住上次讨论的设备 |
| F4.2 | 意图路由 | 关键词驱动的6级优先级意图路由：诊断>设备列表>设备详情>工单>模糊匹配>通用LLM |
| F4.3 | 数据注入 | 系统提示词强制LLM仅使用实时注入的数据回答，防止幻觉 |
| F4.4 | 对话导出 | 支持导出对话历史为JSON或纯文本 |

#### F5. 知识库（Knowledge Base）

| 编号 | 功能 | 描述 |
|------|------|------|
| F5.1 | 文档入库 | 支持粘贴文本+元数据标签，存入ChromaDB向量库 |
| F5.2 | RAG检索 | 基于ChromaDB向量相似度的语义检索，返回top-N结果含距离分数 |
| F5.3 | 统计信息 | 展示知识库文档总数 |

#### F6. 设置（Settings）

| 编号 | 功能 | 描述 |
|------|------|------|
| F6.1 | 中英文切换 | zh/en双语界面实时切换 |
| F6.2 | 暗色/亮色主题 | Dark/Light主题切换，持久化到localStorage |
| F6.3 | 模型选择 | 支持Qwen3-8B、DeepSeek-V3、DeepSeek-V4 Flash模型切换 |
| F6.4 | 系统信息 | 显示版本号、技术栈组件及数据集信息 |

### 2.2 非功能需求

| 编号 | 类别 | 需求描述 |
|------|------|---------|
| NF1 | **离线可用** | 核心诊断流程（异常检测+故障匹配+维修方案）不依赖外部网络，LLM为可选增强 |
| NF2 | **优雅降级** | LLM不可用时自动切换模板化输出，不影响基本功能 |
| NF3 | **国际化** | 支持中文/英文双语界面；故障案例库和诊断摘要均支持中文 |
| NF4 | **可追溯性** | 每次诊断的完整Agent轨迹以JSON格式持久化存储，可审计回溯 |
| NF5 | **响应式UI** | 仪表盘适配不同屏幕尺寸，主题随系统偏好自动切换 |
| NF6 | **一键部署** | 通过Docker Compose一条命令完成前后端全栈部署 |
| NF7 | **跨平台** | 支持Windows/Linux/macOS本地开发，支持Docker容器化生产部署 |
| NF8 | **可扩展** | 模块化Router/Service/Model架构；MCP协议客户端已预留，可对接外部工具服务器 |

---

## 3. 技术方案

### 3.1 总体设计

#### 3.1.1 设计原则

Ruyi AssetOps 遵循以下核心设计原则：

| 原则 | 说明 |
|------|------|
| **分层解耦** | 表现层（前端）、业务逻辑层（Router → Service）、数据访问层（ORM）严格分离，各层通过定义良好的接口通信 |
| **离线优先** | 核心诊断能力（异常检测、故障匹配、维修方案生成）不依赖外部网络，LLM作为可选增强组件，不可用时自动降级 |
| **轨迹可审计** | 所有诊断操作以结构化 JSON 轨迹完整记录，支持回溯、复现与合规审查 |
| **渐进式扩展** | 从 SQLite 嵌入式数据库起步，可平滑迁移至 PostgreSQL；MCP 协议客户端预留，支持接入外部工具服务器 |

#### 3.1.2 系统分层架构

系统采用四层架构模型，自底向上分别为数据准备层、数据持久层、业务服务层与前端表现层：

```
┌──────────────────────────────────────────────────────────────────────┐
│  Layer 4 — 前端表现层 (React 19 + Vite 6 + TypeScript 5.7)            │
│                                                                      │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│   │Dashboard │  │ Devices  │  │Maintenance│  │   Chat   │           │
│   │  监控仪表  │  │  设备查询  │  │  诊断维护  │  │  AI 对话  │           │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘           │
│        └──────────────┴──────────────┴──────────────┘                │
│                          │  Axios HTTP                               │
│               State: React Context (Theme / i18n)                    │
│               Charts: Apache ECharts 5                               │
│               Style: Tailwind CSS v4 + Custom Design Tokens          │
└──────────────────────────────────────────────────────────────────────┘
                           │  HTTP REST /api/v1/*
                           │  (Vite Dev Proxy → localhost:8000)
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Layer 3 — 业务服务层 (FastAPI + Uvicorn)                             │
│                                                                      │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                   Router Layer (7 个路由模块)                  │   │
│   │  /dashboard  │ /devices │ /diagnostics │ /work-orders       │   │
│   │  /chat       │ /knowledge │ /export    │ /health            │   │
│   └──────────────────────────┬──────────────────────────────────┘   │
│                              │                                       │
│   ┌──────────────────────────▼──────────────────────────────────┐   │
│   │                  Service Layer (7 个业务服务)                  │   │
│   │                                                              │   │
│   │  AgentOrchestrator    AnomalyDetector       FaultMatcher     │   │
│   │  (7 步诊断流水线)       (Z-Score + 移动平均)    (关键词匹配)      │   │
│   │                                                              │   │
│   │  LLMService           KnowledgeService       ExportService   │   │
│   │  (LLM 调用 + 降级)      (ChromaDB 向量检索)     (PDF / Word)    │   │
│   │                                                              │   │
│   │  MCPClient (MCP 协议客户端，预留)                                │   │
│   └──────────────────────────┬──────────────────────────────────┘   │
│                              │                                       │
│   ┌──────────────────────────▼──────────────────────────────────┐   │
│   │                  Schema Layer (Pydantic v2)                  │   │
│   │  请求验证 / 响应序列化 / OpenAPI 文档自动生成                     │   │
│   └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
                           │  SQLAlchemy 2.0 Async
                           │  ChromaDB Embedded
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Layer 2 — 数据持久层                                                 │
│                                                                      │
│   ┌─────────────────────┐    ┌─────────────────────┐                │
│   │   SQLite / PostgreSQL│    │  ChromaDB Embedded   │               │
│   │   (关系型结构化数据)    │    │  (向量化非结构化文档)   │               │
│   │                      │    │                      │               │
│   │   • 6 张核心业务表     │    │  • device_docs       │               │
│   │   • 异步 ORM 操作     │    │  • failure_cases     │               │
│   │   • 自动迁移 (DDL)    │    │  • maintenance_logs  │               │
│   └─────────────────────┘    └─────────────────────┘                │
└──────────────────────────────────────────────────────────────────────┘
                           ▲
┌──────────────────────────────────────────────────────────────────────┐
│  Layer 1 — 数据准备层（离线批处理）                                      │
│                                                                      │
│   AI4I 2020 CSV (10,000 条)                                          │
│        │                                                             │
│        ├── import_ai4i.py ──────► 设备 ×24 / 传感器 ×120              │
│        ├── factory_setup.py ────► 派生传感器 (5 类) + 故障注入          │
│        ├── adjust_demo_data.py ─► 演示场景数据调优                     │
│        ├── localize.py ─────────► 中文本地化                          │
│        └── fix_consistency.py ──► 数据一致性校验                       │
└──────────────────────────────────────────────────────────────────────┘
```

#### 3.1.3 核心数据流

系统的核心业务数据流遵循以下路径：

```
用户操作 (前端 UI)
     │
     ▼
Router 接收请求 (Pydantic 校验)
     │
     ▼
Service 执行业务逻辑
     │
     ├──► AnomalyDetector: 传感器时间序列 → Z-Score / 移动平均 → 异常点列表
     ├──► FaultMatcher: 异常摘要 + 资产类别 → 关键词 Jaccard 匹配 → 故障案例排序
     ├──► LLMService: 结构化诊断数据 → LLM API (DeepSeek) → 自然语言摘要 / 补充故障模式
     ├──► KnowledgeService: 查询文本 → ChromaDB 向量检索 → Top-N 相关文档
     └──► ExportService: 维修方案/工单数据 → PDF (fpdf2) / Word (python-docx)
     │
     ▼
ORM 持久化 (SQLAlchemy AsyncSession)
     │
     ├── 自动 commit (成功)
     └── 自动 rollback (异常)
     │
     ▼
JSON Response → 前端渲染 (ECharts / Markdown / AgentTrace)
```

### 3.2 系统架构

#### 3.2.1 技术栈

| 层级 | 组件 | 选型 | 版本 | 选型依据 |
|------|------|------|------|---------|
| **后端运行时** | 语言 | Python | 3.12 | 数据科学生态（NumPy/SciPy/Pandas）+ 异步支持 |
| | Web 框架 | FastAPI | ≥0.115 | 原生异步、自动 OpenAPI 文档、类型安全 |
| | ASGI 服务器 | Uvicorn | ≥0.32 | 高并发异步事件循环，支持热重载开发 |
| **数据持久层** | ORM 框架 | SQLAlchemy | ≥2.0 | 异步引擎 + async_sessionmaker + 声明式映射 |
| | 关系型数据库 | SQLite (aiosqlite) | ≥0.20 | 零配置嵌入式部署，支持无缝切换至 PostgreSQL |
| | 向量数据库 | ChromaDB | ≥0.5 | 嵌入式 PersistentClient，无需独立服务进程 |
| **AI / 算法层** | LLM 客户端 | httpx (直连) | ≥0.28 | 轻量级 HTTP 客户端，OpenAI 兼容协议 |
| | LLM 模型 | DeepSeek (可切换) | — | 支持 DeepSeek-V3/V4、Qwen3-8B，通过 LiteLLM Channel 扩展 |
| | 统计计算 | NumPy / SciPy / Pandas / Statsmodels | ≥1.26 | 为高级时序分析（STL 分解、假设检验）预留，当前纯 Python 实现 |
| **文档导出** | Word | python-docx | ≥1.1 | 富文本表格、多级标题、CJK 字体支持 |
| | PDF | fpdf2 / reportlab | ≥2.8 / 4.2 | fpdf2 用于轻量 PDF，reportlab 用于复杂布局 |
| **前端运行时** | UI 框架 | React | 19 | 函数式组件 + Hooks + 并发渲染 |
| | 语言 | TypeScript | 5.7 | 静态类型检查，接口定义即文档 |
| | 构建工具 | Vite | 6 | ESM 原生开发服务器 (HMR < 1s)，Rollup 生产构建 |
| **前端基础设施** | 样式方案 | Tailwind CSS | 4 | CSS-first 设计令牌（`@theme`），暗色模式原生支持 |
| | 可视化 | Apache ECharts | 5 | 工业级图表库：时序图、环形图、雷达图、进度条 |
| | 客户端路由 | React Router | 7 | SPA 路由 + URL 查询参数驱动筛选 |
| | HTTP 客户端 | Axios | 1.7 | 拦截器、超时控制、自动 JSON 序列化 |
| **部署** | 容器化 | Docker + Docker Compose | 24+ / v3.9 | 前后端双服务编排，命名卷持久化 |
| | 桌面打包 | PyInstaller | ≥6 | 单文件可执行程序，排除大型科学计算依赖以控制体积 |

#### 3.2.2 后端模块架构

后端采用 **Router → Service → Model** 三层分离架构，各模块职责明确、依赖单向：

```
backend/
│
├── app/
│   │
│   ├── main.py                  # 应用工厂
│   │   ├── lifespan: init_db() + 目录初始化
│   │   ├── CORS 中间件 (可配置来源)
│   │   ├── 7 个 Router 注册 (prefix=/api/v1)
│   │   ├── SPA 回退 (fe_dist/ → 静态文件服务)
│   │   └── GET /health → {"status": "ok", "version": "0.1.0"}
│   │
│   ├── config.py                # 配置中心
│   │   └── pydantic-settings BaseSettings
│   │       ├── DATABASE_URL (SQLite / PostgreSQL)
│   │       ├── LLM 渠道 (DeepSeek / SiliconFlow / OpenAI)
│   │       ├── ChromaDB 路径
│   │       ├── CORS 白名单
│   │       └── AI4I 数据集路径
│   │
│   ├── database.py              # 数据访问基础设施
│   │   ├── create_async_engine (check_same_thread=False for SQLite)
│   │   ├── async_session_factory (expire_on_commit=False)
│   │   ├── get_db() — FastAPI 依赖注入，自动 commit / rollback
│   │   └── init_db() — DDL 自动建表
│   │
│   ├── models/                  # 数据模型层 (SQLAlchemy ORM)
│   │   ├── device.py            # Device — 24 台工业设备
│   │   ├── sensor.py            # Sensor — 120 个传感器 (10 种类型)
│   │   ├── reading.py           # SensorReading — ~50,000 条时序读数
│   │   ├── failure_case.py      # FailureCase — 7 种故障模式模板
│   │   ├── work_order.py        # WorkOrder — 工单生命周期状态机
│   │   └── diagnostic.py        # Diagnostic — 诊断记录 + Agent 轨迹
│   │
│   ├── schemas/                 # 接口契约层 (Pydantic v2)
│   │   ├── device.py            # DeviceBase, Create, Response, Detail, Query
│   │   ├── sensor.py            # SensorResponse, ReadingResponse, ReadingQuery
│   │   ├── diagnostic.py        # DiagnosticResponse, RunDiagnosticRequest, MaintenancePlanResponse
│   │   └── work_order.py        # WorkOrderCreate, Update, Response
│   │
│   ├── routers/                 # 路由控制层 (HTTP 端点)
│   │   ├── dashboard.py         # GET /overview, /recent-alerts, /sensor-trends, /work-order-trends
│   │   ├── devices.py           # GET / (多维筛选分页), /:id (详情), /:id/readings (时序)
│   │   ├── diagnostics.py       # POST /run (诊断流水线), GET /, /:id, /anomaly/analyze, /fault-cases
│   │   ├── work_orders.py       # GET /, POST /, GET /:id, PATCH /:id (状态流转)
│   │   ├── knowledge.py         # POST /documents (入库), /search (RAG), GET /stats
│   │   ├── chat.py              # POST / (多轮对话 + 意图路由), GET /conversations, /:id
│   │   └── export.py            # GET /maintenance-plan/:id, /work-order/:id (format=pdf|docx)
│   │
│   └── services/                # 业务逻辑层 (模块级单例)
│       ├── agent.py             # AgentOrchestrator — 7 步诊断流水线编排
│       ├── anomaly.py           # AnomalyDetector — Z-Score + 移动平均偏差检测
│       ├── fault_matcher.py     # FaultMatcher — 关键词 Jaccard 故障案例匹配
│       ├── llm_service.py       # LLMService — LLM 调用、诊断摘要生成、优雅降级
│       ├── knowledge_service.py # KnowledgeService — ChromaDB 文档入库与向量检索
│       ├── export_service.py    # ExportService — PDF (fpdf2) / Word (python-docx) 文档生成
│       └── mcp_client.py        # MCPClient — Model Context Protocol 客户端 (预留)
│
├── scripts/                     # 数据工程脚本
│   ├── import_ai4i.py           # AI4I 2020 数据集下载 (UCI) + 入库
│   ├── factory_setup.py         # 工厂建模：派生传感器 + 故障渐进注入
│   └── download_cjk_font.py     # CJK 字体下载 (Linux PDF 导出依赖)
│
├── data/
│   └── ai4i2020.csv             # 原始数据集 (10,000 行 × 14 列)
│
├── chroma_db/                   # ChromaDB 向量持久化目录
├── ruyi_assetops.db             # SQLite 数据库主文件 (~7.8 MB)
├── requirements.txt             # Python 依赖声明
├── Dockerfile                   # 容器构建文件
└── .env                         # 环境变量配置
```

**关键设计决策：**

- **Router 只做路由，Service 承载逻辑**：Router 层仅负责 HTTP 参数提取、Pydantic 校验和响应序列化；所有算法、外部调用和业务编排均在 Service 层实现，保证可测试性与可复用性。
- **模块级单例模式**：7 个 Service 类在模块加载时实例化为全局单例（`agent_orchestrator`、`anomaly_detector` 等），避免每次请求重复初始化（如 ChromaDB 客户端连接、LLM HTTP 会话）。
- **TEXT 字段存储 JSON**：`repair_steps`、`materials`、`sensor_data_snapshot`、`agent_trajectory` 等字段以 JSON 文本存储于 SQLite，兼顾结构化查询与灵活 schema 的平衡。
- **自动事务管理**：`get_db()` 依赖注入在请求成功时自动 `commit`，异常时自动 `rollback`，减少样板代码。

#### 3.2.3 前端组件架构

前端采用 **Context Provider → Page → Component** 三层组合模式，状态通过 React Context 纵向注入，数据通过 Axios 横向获取：

```
frontend/src/
│
├── main.tsx                    # 应用入口
│   └── <ThemeProvider>         # 暗色 / 亮色主题 (localStorage 持久化)
│       └── <LanguageProvider>  # 中文 / 英文国际化 (localStorage 持久化)
│           └── <BrowserRouter> # React Router 客户端路由
│               └── <App />     # 应用 Shell
│
├── App.tsx                     # 导航 Shell
│   ├── 侧边栏 (56px) — 6 个导航图标 (SVG)
│   └── <Routes>
│       ├── /             → Dashboard    (监控仪表盘)
│       ├── /devices      → Devices      (设备查询)
│       ├── /maintenance  → Maintenance  (诊断维护)
│       ├── /chat         → Chat         (AI 对话)
│       └── /settings     → Settings     (系统设置)
│
├── stores/                     # 状态与数据层
│   ├── api.ts                  # Axios 实例 (baseURL=/api/v1, timeout=30s)
│   │   ├── 22 个类型化 API 函数
│   │   └── TypeScript 接口定义 (DashboardOverview, Device, DiagnosticResult, WorkOrder ...)
│   ├── i18n.tsx                # LanguageContext + useLanguage()
│   │   └── zh.json / en.json — 377 行完整翻译字典 (含导航、诊断、工单、设置)
│   └── theme.tsx               # ThemeContext + useTheme()
│       └── localStorage 持久化 + <html> class 切换
│
├── pages/                      # 页面组件 (5 个)
│   ├── Dashboard.tsx           # 驾驶舱仪表盘
│   │   ├── 5 卡片 KPI 行 (设备 / 传感器 / 读数 / 诊断 / 工单)
│   │   ├── 3 列网格布局
│   │   ├── DigitalClock — 实时数字时钟
│   │   ├── RadialHub — SVG 径向拓扑图 (中央圆盘 + 6 轨道节点)
│   │   ├── HUDDataTable — 实时告警表 (8 条)
│   │   ├── HUDProgressBars — 资产类别分布横向进度条
│   │   ├── DonutRow — 3 环形图 (健康率 / 工单 / 24h 诊断)
│   │   └── ECharts 雷达图 + 趋势折线图
│   │
│   ├── Devices.tsx             # 设备查询
│   │   ├── 列表模式：4 维筛选器 + 分页表格 (20 条/页)
│   │   └── 详情模式 (:id 路由)：
│   │       ├── 4 信息卡片 (ID / 站点 / 类别 / 传感器数)
│   │       ├── 5-10 传感器读数卡片 (类型 + 数值 + 颜色编码)
│   │       ├── ECharts 多系列时间序列折线图 (500 点 + dataZoom 缩放)
│   │       ├── 近期诊断列表
│   │       └── 待处理工单列表
│   │
│   ├── Maintenance.tsx         # 诊断维护 (4 标签页)
│   │   ├── Tab 1 - 诊断运行：设备选择 + 一键执行 → AgentTrace 时间线 + 传感器异常网格 + 维修方案卡片
│   │   ├── Tab 2 - 工单管理：状态筛选表 + 生命周期操作按钮 + 详情弹窗
│   │   ├── Tab 3 - 故障案例：2 列卡片网格 (模式 / 严重度 / 根因 / 工时)
│   │   └── Tab 4 - 诊断历史：历史诊断记录列表
│   │
│   ├── Chat.tsx                # AI 对话
│   │   ├── 左侧：会话历史侧边栏
│   │   ├── 右侧：消息气泡 (用户 cyan / 助手 dark)
│   │   ├── Markdown 渲染 (表格 / 代码块 / 列表)
│   │   ├── Agent 步骤药丸 (completed / running / error)
│   │   └── 输入框 + Enter 发送 + 建议芯片
│   │
│   └── Settings.tsx            # 系统设置
│       ├── 语言切换 (中文 / English)
│       ├── 主题切换 (Dark / Light)
│       ├── 模型选择 (Qwen3-8B / DeepSeek-V3 / DeepSeek-V4)
│       ├── 知识库管理 (文本粘贴 + 标签输入)
│       ├── 导出卡片 (PDF / Word / Chat JSON)
│       └── 系统信息 (版本 + 技术栈组件)
│
├── components/                 # 通用组件 (3 个)
│   ├── Markdown.tsx            # 轻量 Markdown 渲染器
│   │   └── 支持：表格 (含对齐)、代码块、加粗、有序/无序列表
│   ├── AgentTrace.tsx          # Agent 诊断轨迹可视化
│   │   └── 垂直时间线：7 步彩色状态点 + 工具名 + 输入/输出 JSON 摘要
│   └── icons.tsx               # SVG 图标库 (25+)
│       ├── 导航图标 ×6 (Dashboard / Devices / Maintenance / Chat / Settings / Logo)
│       ├── 资产类型图标 ×6 (Chiller / Pump / Conveyor / Compressor / Fan / Motor)
│       └── 状态图标 ×13 (Check / X / Refresh / Alert / Info / 工具图标 …)
│
└── index.css                   # 全局样式
    ├── Tailwind v4 @theme 指令 — 自定义设计令牌
    ├── 暗色主题 CSS 变量 (deep-900, cyan-neon, purple-neon, gold-400 …)
    └── HUD 视觉效果 (扫描线叠加层 / 网格背景纹理)
```

**关键设计决策：**

- **Context 而非 Zustand**：项目依赖中包含 Zustand，但实际状态管理全部使用 React Context + `useState`。对于当前 5 页面的规模，Context 的复杂度足够且零额外依赖。
- **API 层零抽象**：`stores/api.ts` 直接导出类型化的异步函数，页面组件在 `useEffect` 中调用并管理本地 `useState`。不引入 React Query 等缓存层，保持调用链路透明。
- **ECharts 内联使用**：图表配置直接在页面组件中按需构建（根据 `isDark` 动态切换主题色），未抽取通用 Chart 组件，以保持图表定制灵活性。
- **URL 驱动筛选**：Devices 页面使用 `useSearchParams` 将筛选条件与 URL 查询参数双向绑定，支持浏览器前进/后退导航和链接分享。

### 3.3 数据来源

#### 3.3.1 主数据集：AI4I 2020 Predictive Maintenance Dataset

本项目核心数据来源于 UCI Machine Learning Repository 的 **AI4I 2020 预测性维护数据集**（10,000条记录），这是工业预测性维护领域的标准基准数据集。

**原始数据集字段（14列）：**

| 列名 | 描述 | 数值范围 |
|------|------|---------|
| UDI | 唯一行索引 | 1–10,000 |
| Product ID | 产品标识符 | L/M/H质量等级变体 |
| Type | 产品质量类型 | L (低) / M (中) / H (高) |
| Air temperature [K] | 环境空气温度 | ~295–305 K |
| Process temperature [K] | 工艺过程温度 | ~305–315 K |
| Rotational speed [rpm] | 电机转速 | ~1,100–2,900 rpm |
| Torque [Nm] | 扭矩 | ~3–77 Nm |
| Tool wear [min] | 累计刀具磨损 | 0–253 分钟 |
| Machine failure | 是否发生故障（二值标签） | 0 / 1 |
| TWF | 刀具磨损故障 (Tool Wear Failure) | 0 / 1 |
| HDF | 散热失效故障 (Heat Dissipation Failure) | 0 / 1 |
| PWF | 电源故障 (Power Failure) | 0 / 1 |
| OSF | 过应力故障 (Overstrain Failure) | 0 / 1 |
| RNF | 随机故障 (Random Failure) | 0 / 1 |

#### 3.3.2 派生传感器数据

由于原始AI4I数据集仅有5类物理传感器，工厂初始化脚本（`factory_setup.py`）通过物理公式额外派生5类传感器，使数据更贴近真实工业场景：

| 派生传感器 | 物理公式 | 噪声 |
|-----------|---------|------|
| **Vibration** (振动) | `|Torque - 40| × 0.12 + ToolWear × 0.015` | N(0, 0.5) |
| **Pressure** (压力) | `(ProcessTemp - 270) × 0.1` | N(0, 0.3) |
| **Flow Rate** (流量) | `RotationalSpeed × 0.08` | N(0, 3) |
| **Current** (电流) | `(Torque × RotationalSpeed) / 1200` | N(0, 1.5) |
| **Voltage** (电压) | `380` (恒定380V工业电压) | N(0, 3) |

#### 3.3.3 工厂建模与数据分配

数据通过以下方式组织为工厂模型：

- **24台设备** = 6种资产类别 × 4个站点
- **资产类别**：Chiller（冷水机）、Pump（泵）、Conveyor（传送带）、Compressor（压缩机）、Fan（风机）、Motor（电机）
- **站点**：MAIN（主厂）、SITE_A、SITE_B、SITE_C（三个分厂）
- **120个传感器** = 24台设备 × 5个传感器/设备（根据资产类别配置不同传感器组合）
- **约50,000条读数** = 10,000行AI4I数据 × 5传感器，以轮询方式分配至24台设备

每种资产类别的传感器配置不同：

| 资产类别 | 配置传感器 |
|---------|-----------|
| Chiller | 空气温度、工艺温度、压力、流量、振动 |
| Pump | 压力、流量、电流、振动、工艺温度 |
| Conveyor | 转速、扭矩、电流、振动、刀具磨损 |
| Compressor | 压力、空气温度、工艺温度、振动、电流 |
| Fan | 转速、振动、空气温度、电流、电压 |
| Motor | 转速、扭矩、电流、振动、工艺温度 |

#### 3.3.4 故障注入策略

在数据初始化阶段（`factory_setup.py` + `adjust_demo_data.py`），对故障和告警设备进行**渐进式数据退化**注入：

1. 统计每台设备的故障率（AI4I `Machine failure` 列分布）
2. 故障率最高的**3台 → `FAULT` 状态**；次高的**3台 → `WARNING` 状态**；其余 → `NORMAL`
3. 故障/告警设备的**最后48个数据点**进行渐进放大：
   - **FAULT**: `amplifier = 1.0 + progress × 1.2`（progress从0→1线性增长）
   - **WARNING**: `amplifier = 1.0 + progress × 0.5`
   - 70%概率正向放大，30%概率反向扰动（`2 - amplifier`），制造非单调波动
4. `adjust_demo_data.py` 进一步覆盖特定设备的故障场景，插入已知的异常读数，确保前端演示设备存在明显可见的异常模式

#### 3.3.5 传感器数值基线范围

以下为工厂初始化时设定的各传感器正常值基线范围（`factory_setup.py` 第108行）：

| 传感器类型 | 正常范围下限 | 正常范围上限 | 单位 |
|-----------|------------|------------|------|
| 空气温度 (temperature_air) | 270 | 320 | K |
| 工艺温度 (temperature_process) | 270 | 380 | K |
| 转速 (rotational_speed) | 0 | 6000 | rpm |
| 扭矩 (torque) | 0 | 100 | Nm |
| 刀具磨损 (tool_wear) | 0 | 300 | min |
| 振动 (vibration) | 0 | 50 | mm/s |
| 压力 (pressure) | 0 | 40 | bar |
| 电流 (current) | 0 | 150 | A |
| 电压 (voltage) | 340 | 420 | V |
| 流量 (flow_rate) | 0 | 500 | L/min |

### 3.4 数据处理

#### 3.4.1 故障检测：如何判断机器是否故障

故障检测由 `AnomalyDetector` 服务（`backend/app/services/anomaly.py`）完成，采用**两种互补的统计方法**联合判断：

---

##### 方法一：Z-Score 全局异常检测

**原理**：计算每个传感器读数值相对于该传感器全部历史数据（168小时窗口）的标准化偏差。Z-Score衡量的是"当前数据点偏离均值多少个标准差"，偏离越大，异常越显著。

**公式**：

$$z_i = \frac{x_i - \mu}{\sigma}$$

其中：
- $x_i$ 为第 $i$ 个传感器读数
- $\mu$ 为全部读数均值：$\mu = \frac{1}{n}\sum_{i=1}^{n} x_i$
- $\sigma$ 为样本标准差（ddof=1）：$\sigma = \sqrt{\frac{1}{n-1}\sum_{i=1}^{n}(x_i - \mu)^2}$

**判定阈值**：

| Z-Score 范围 | 判定 | 严重程度 |
|-------------|------|---------|
| $\vert z \vert \leq 3.0$ | 正常 | — |
| $3.0 < \vert z \vert \leq 4.0$ | 异常 | **Warning** |
| $\vert z \vert > 4.0$ | 异常 | **Critical** |

Z-Score = 3.0 意味着数据点偏离均值 3 个标准差——在正态分布假设下，仅约 0.27% 的正常数据会落在此范围外，因此具有较高的统计置信度。

**代码位置**：[`backend/app/services/anomaly.py:35-47`](backend/app/services/anomaly.py)

```python
def detect_zscore(self, values: list[float]):
    mean = self._mean(values)
    std = self._std(values)
    zs = self._zscore(values, mean, std)
    anomalies = []
    for i, z in enumerate(zs):
        if abs(z) > self.z_score_threshold:  # 3.0
            severity = "critical" if abs(z) > 4.0 else "warning"
            anomalies.append({"index": i, "value": values[i], "z_score": round(z, 4), "severity": severity})
    return anomalies
```

---

##### 方法二：移动平均偏差检测

**原理**：Z-Score使用全局均值和标准差，对于**渐进式退化**（如刀具磨损逐步增大）不够敏感——如果整个退化过程都在168小时窗口内，全局均值和标准差会被"污染"，导致Z-Score不显著。移动平均偏差采用**滑动窗口**（窗口大小10），将当前点与紧邻的前10个点比较，从而捕获**局部趋势突变**。

**公式**：

$$d_i = \frac{|x_i - \bar{W}_i|}{\sigma_{W_i}}$$

其中：
- $W_i = [x_{i-10}, x_{i-9}, ..., x_{i-1}]$ 为第 $i$ 点之前的10个历史读数
- $\bar{W}_i$ 为窗口 $W_i$ 的均值
- $\sigma_{W_i}$ 为窗口 $W_i$ 的标准差

**判定阈值**：与Z-Score相同，$\vert d_i \vert > 3.0$ 为异常，$> 4.0$ 为严重异常。

**代码位置**：[`backend/app/services/anomaly.py:49-66`](backend/app/services/anomaly.py)

```python
def detect_moving_average_deviation(self, values: list[float]):
    window = 10
    anomalies = []
    for i in range(window, len(values)):
        window_vals = values[i-window:i]
        w_mean = self._mean(window_vals)
        w_std = self._std(window_vals)
        if w_std > 0:
            deviation = abs(values[i] - w_mean) / w_std
            if deviation > self.z_score_threshold:  # 3.0
                severity = "critical" if deviation > 4.0 else "warning"
                anomalies.append({"index": i, "value": values[i], "deviation": round(deviation, 4), "severity": severity})
    return anomalies
```

---

##### 两方法互补矩阵

| 场景 | Z-Score | 移动平均 | 说明 |
|------|---------|---------|------|
| 突发性异常（如电机骤停） | ✅ 有效 | ✅ 有效 | 两种方法均可检出 |
| 渐进式退化（如刀具磨损累积） | ⚠️ 可能漏检 | ✅ 有效 | 移动平均对局部趋势突变敏感 |
| 持续高位运行（如长期过载） | ✅ 有效 | ⚠️ 可能漏检 | Z-Score发现全局偏离更有效 |

---

##### 设备级异常汇总

单个传感器分析后，对所有传感器的结果进行聚合：

```
传感器分析范围：168小时 (7天) 历史数据
最小数据点要求：≥5
```

**设备异常评分计算公式**（`backend/app/services/agent.py:275-285`）：

$$anomaly\_score = \frac{total\_anomalies}{max(total\_readings, 1)}$$

- `total_anomalies`：该设备所有传感器被检测出的异常点总数
- `total_readings`：该设备所有传感器在分析窗口内的读数总数
- 结果四舍五入保留4位小数

**设备状态判定阈值**（`backend/app/routers/diagnostics.py:134-135`）：

| 异常评分 | 严重级别 | 含义 |
|---------|---------|------|
| ≤ 0.05 | 正常 | 无显著异常 |
| 0.05 – 0.10 | **Medium** | 存在异常，建议关注 |
| > 0.10 | **High** | 显著异常，建议立即检修 |

---

#### 3.4.2 故障匹配：与哪种类型故障匹配

故障匹配由 `FaultMatcher` 服务（`backend/app/services/fault_matcher.py`）完成。当前版本采用**关键词重叠匹配算法**——一种基于Jaccard相似系数的轻量级文本匹配方法。

##### 故障案例库（结构化知识库）

系统预置**7种故障模式**的标准化模板（`failure_cases` 表），每条案例包含：

| 字段 | 内容 | 示例 |
|------|------|------|
| `failure_mode` | 故障模式名称 | "散热失效"、"电源故障" |
| `asset_class` | 适用资产类别 | compressor, pump, chiller … |
| `symptoms` | 症状描述（JSON数组） | `["process_temperature > 315K", "空气温度升高", "冷却风扇异常"]` |
| `root_cause` | 根因分析 | "散热器堵塞导致热量无法有效散发" |
| `repair_steps` | 维修步骤（JSON数组，5步） | 检查→诊断→更换→测试→记录 |
| `required_materials` | 所需物料（JSON数组） | `[{"name": "散热器", "part_no": "RAD-2024", "qty": 1}]` |
| `estimated_hours` | 预估工时 | 2.0–8.0 小时 |
| `severity` | 严重程度 | low / medium / high / critical |

##### 匹配算法步骤

**Step 1：候选项筛选**
```sql
SELECT * FROM failure_cases WHERE asset_class = :device_asset_class
```
仅在与被诊断设备**相同资产类别**的故障案例中搜索。

**Step 2：关键词标记化**
- 异常摘要（anomaly_summary）→ 转小写 → 按空格/标点分词 → 关键词集合 $A$
- 每个故障案例的症状列表（symptoms JSON）→ 合并为文本 → 转小写 → 分词 → 关键词集合 $S_i$

**Step 3：Jaccard相似度计算**

$$match\_score_i = \frac{|A \cap S_i|}{max(|A|, 1)}$$

- $A$：异常摘要关键词集合
- $S_i$：第 $i$ 个故障案例的症状关键词集合
- 得分范围：$[0, 1]$，分数越高表示匹配度越强

**Step 4：排序与输出**
- 所有 `match_score > 0` 的案例按得分降序排列
- 返回完整的故障案例数据 + 匹配得分

**代码位置**：[`backend/app/services/fault_matcher.py:23-54`](backend/app/services/fault_matcher.py)

##### LLM增强模式建议

当 `use_llm=True` 时，在关键词匹配结果之外，额外调用LLM生成 2–3 个**不在现有案例库中**的候选故障模式（`backend/app/services/llm_service.py:113-148`）。这弥补了静态案例库覆盖不全的问题——尤其是面对新型故障或跨类别故障时。

---

#### 3.4.3 维修方案生成：数值标准基线的确定

维修方案的生成通过以下三层机制确定：

##### 第一层：故障案例模板基线

7种故障案例各自定义了标准化的维修参数基线：

| 基线参数 | 来源字段 | 示例 |
|---------|---------|------|
| 维修步骤规范 | `repair_steps` (JSON, 5步) | 诊断检查→备件准备→部件更换→参数校准→试运行验收 |
| 所需物料清单 | `required_materials` (JSON, 含料号+数量) | `{"name": "散热器", "part_no": "RAD-2024", "qty": 1}` |
| 预估工时 | `estimated_hours` (float) | 根据严重程度：2.0h (low) ~ 8.0h (critical) |
| 严重程度 | `severity` (enum) | low / medium / high / critical |

##### 第二层：工单优先级派生

从故障案例模板生成工单时（`backend/app/services/agent.py:251`），优先级由严重程度决定：

```python
priority = "high" if plan.severity in ("high", "critical") else "medium"
```

##### 第三层：LLM诊断摘要（文本增强）

LLM生成的自然语言诊断摘要补充了模板化的维修方案，提供：
- 设备当前状态概述
- 传感器异常点位置的语义描述
- 匹配故障模式的置信度说明
- 建议的具体检查项

LLM调用参数（`backend/app/services/llm_service.py:90-111`）：
- `model`: `deepseek-chat`（可切换为 Qwen3-8B 等）
- `max_tokens`: 500
- `temperature`: 0.3（低温度确保诊断一致性和可靠性）

##### 维修方案生成流程图

```
故障案例库（failure_cases表）
    │
    │ asset_class匹配
    ▼
关键词Jaccard匹配 ──→ Top-1 匹配案例
    │                      │
    │ match_score > 0?     │ match_score = 0?
    │ (有匹配)              │ (无匹配)
    ▼                      ▼
结构化维修方案         默认通用方案
├─ failure_mode        ├─ failure_mode: "未知故障"
├─ repair_steps (5步)  ├─ repair_steps: 通用检查步骤
├─ materials (料号)    ├─ materials: 标准备件清单
├─ estimated_hours     ├─ estimated_hours: 4.0
└─ severity            └─ severity: medium
    │
    │ (可选) LLM增强
    ▼
LLM生成诊断摘要
├─ 自然语言描述
├─ 补充故障模式建议
└─ 工单描述文本
    │
    ▼
持久化 Diagnostic + WorkOrder
```

---

### 3.5 算法实现

#### 3.5.1 知识库搭建

Ruyi AssetOps 维护了**两套互补的知识体系**：

##### 知识库A：结构化故障案例库（SQL）

| 属性 | 说明 |
|------|------|
| **存储** | SQLite `failure_cases` 表 |
| **内容** | 7种预定义故障模式（TWF/HDF/PWF/OSF/RNF/热失控/过度振动） |
| **结构** | 每条案例包含故障模式、症状(JSON)、根因、维修步骤(JSON)、物料(JSON)、工时、严重程度 |
| **检索方式** | `asset_class` 筛选 + 关键词Jaccard匹配 |
| **优势** | 精确匹配、结构化、可直接生成维修方案和工单 |
| **局限** | 覆盖有限（仅7种），关键词匹配对语义变化敏感 |

##### 知识库B：向量文档知识库（ChromaDB RAG）

| 属性 | 说明 |
|------|------|
| **存储** | ChromaDB PersistentClient (`chroma_db/`) |
| **嵌入** | ChromaDB内置嵌入模型（all-MiniLM-L6-v2） |
| **集合** | `device_docs`（设备文档）、`failure_cases`（故障案例）、`maintenance_logs`（维修日志） |
| **检索方式** | 向量余弦相似度搜索 |
| **接口** | `POST /api/v1/knowledge/search` — 语义级RAG查询 |
| **优势** | 支持语义模糊匹配、可无限扩展、持续积累 |

##### 知识库更新流程

```
用户/SME输入文本
    │          ┌─────────────────────┐
    │          │  POST /knowledge/   │
    │          │     documents       │
    │          └────────┬────────────┘
    │                   │
    ▼                   ▼
ChromaDB嵌入向量     故障案例库
   (RAG)              (SQL)
    │                   │
    ├─ device_docs      ├─ TWF / HDF / PWF / OSF / RNF
    ├─ failure_cases    ├─ 热失控 / 过度振动
    └─ maintenance_logs └─ (可扩展添加新案例)
```

**代码位置**：
- 知识库服务：[`backend/app/services/knowledge_service.py`](backend/app/services/knowledge_service.py)
- 知识库路由：[`backend/app/routers/knowledge.py`](backend/app/routers/knowledge.py)

---

#### 3.5.2 Agent调用知识库的7步诊断流水线

诊断流水线由 `AgentOrchestrator`（[`backend/app/services/agent.py`](backend/app/services/agent.py)）实现，整个流程严格遵循**工具调用范式**，每一步记录输入/输出/状态，形成完整的可审计轨迹。

```
┌──────────────────────────────────────────────────────────────────┐
│                    AgentOrchestrator.run_diagnostics()            │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: device_lookup                                           │
│  ├─ 输入: device_id                                              │
│  ├─ 操作: DB查询 → Device + Sensors + 基本信息                     │
│  └─ 输出: device_info                                            │
│           │                                                      │
│  Step 2: anomaly_analysis                                        │
│  ├─ 输入: device_id, 168h窗口                                    │
│  ├─ 操作: 遍历所有传感器 → analyze_sensor() × N                    │
│  │        ├─ Z-Score检测 (threshold=3.0)                         │
│  │        └─ 移动平均偏差检测 (window=10)                          │
│  └─ 输出: anomaly_results {sensor_id, anomalies[], stats{}}       │
│           │                                                      │
│  Step 3: fault_matching                                          │
│  ├─ 输入: asset_class, anomaly_summary                           │
│  ├─ 操作: 查询 failure_cases WHERE asset_class →                  │
│  │        Jaccard关键词重叠匹配 → 排序                             │
│  └─ 输出: matched_cases [{case + match_score}]                    │
│           │                                                      │
│  Step 4: llm_suggestions (可选 use_llm=True)                      │
│  ├─ 输入: asset_class, anomaly_summary, matched_cases (top5)      │
│  ├─ 操作: LLM API调用 → 生成2-3个不在案例库中的额外故障模式           │
│  │        如果LLM不可用 → 模板回退（返回top3匹配案例的failure_mode）   │
│  └─ 输出: llm_suggested_modes [string]                            │
│           │                                                      │
│  Step 5: diagnosis_summary                                       │
│  ├─ 输入: device_info, anomaly_results, matched_cases             │
│  ├─ 操作: LLM → 生成3-5句中文字的自然语言诊断摘要                    │
│  │        回退: "设备{name}诊断报告：检测到{N}个传感器中有{M}个异常点"  │
│  └─ 输出: diagnosis_summary (string)                              │
│           │                                                      │
│  Step 6: maintenance_plan                                        │
│  ├─ 输入: asset_class, failure_mode (top match)                   │
│  ├─ 操作: FaultMatcher.get_maintenance_plan() →                   │
│  │       返回结构化维修方案（步骤/物料/工时/严重程度）                  │
│  └─ 输出: maintenance_plan {failure_mode, steps[], materials[],    │
│                              estimated_hours, severity}           │
│           │                                                      │
│  Step 7: create_work_order (可选 create_wo=True)                  │
│  ├─ 输入: device_id, maintenance_plan, anomaly_score              │
│  ├─ 操作: 创建WorkOrder记录                                       │
│  │        priority = "high" if severity in (high,critical)        │
│  └─ 输出: work_order_id                                          │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Agent轨迹记录格式**（每条trajectory条目）：

```json
{
  "tool": "anomaly_analysis",
  "input": {"device_id": "DEV-CHI-003", "hours": 168},
  "status": "completed",
  "output": {
    "device_id": "DEV-CHI-003",
    "total_anomalies": 47,
    "total_readings": 840,
    "sensor_results": [...]
  }
}
```

**代码位置**：[`backend/app/services/agent.py:29-90`](backend/app/services/agent.py)

---

#### 3.5.3 机器故障判定算法原理

综合3.4.1节的两种异常检测方法，机器故障的完整判定流程为：

```
传感器读数（168h窗口）
    │
    ├─→ Z-Score检测
    │   └─→ |z| > 3.0  →  警告/严重异常点
    │
    └─→ 移动平均偏差检测
        └─→ |deviation| > 3.0  →  警告/严重异常点
                │
                ▼
        聚合所有传感器异常结果
                │
                ▼
        anomaly_score = total_anomalies / total_readings
                │
        ┌───────┼───────┐
        │       │       │
    ≤ 0.05  0.05~0.10  > 0.10
        │       │       │
        ▼       ▼       ▼
      Normal  Medium   High
              (关注)   (告警)
                │
                ▼
        故障案例库匹配
        (asset_class筛选 + Jaccard关键词重叠)
                │
                ▼
        Top-1匹配故障模式 + match_score
                │
        (可选) LLM补充故障模式建议
                │
                ▼
        生成维修方案 + 创建工单
```

**判断逻辑的三层保障**：
1. **统计层**：Z-Score（全局离群）+ 移动平均（局部趋势突变）—— 确保不遗漏突发和渐进两种故障模式
2. **匹配层**：关键词Jaccard匹配故障案例库 —— 将数值异常映射为语义化的故障类型
3. **增强层**：LLM自然语言推理 —— 补充案例库未覆盖的故障模式，生成可读诊断报告

---

#### 3.5.4 故障类型匹配算法原理

```
输入: 设备资产类别 + 异常摘要文本

Step 1: asset_class 过滤
  failure_cases ──WHERE asset_class = :class──→ 候选集

Step 2: 文本标记化
  anomaly_summary ──→ to_lower() ──→ split() ──→ 关键词集合 A
  symptoms[i]     ──→ to_lower() ──→ split() ──→ 关键词集合 S_i

Step 3: Jaccard相似度
  match_score_i = |A ∩ S_i| / |A|

Step 4: 排序输出
  sort by match_score desc ──→ [{case, match_score}]
```

**设计考量**：
- 选择Jaccard而非余弦相似度的原因：故障案例的症状描述通常较短（5-10个关键词），Jaccard在短文本匹配中效果优于稠密向量相似度
- asset_class前置过滤的原因：不同类型的设备物理原理不同，相同症状在不同设备上可能指示不同故障模式，缩小匹配空间提高了精确率
- 局限性：纯关键词匹配无法理解同义词（如"温度高"和"过热"），这正是LLM增强模式的补充价值

---

#### 3.5.5 对话Agent意图路由算法

Chat模块（`backend/app/routers/chat.py`）实现了**6级优先级关键词意图路由**，将用户自然语言输入映射到具体的后端操作：

```
用户消息 ──→ 提取关键词集合

┌──────────────────────────────────────────────────────┐
│ Priority 1: 诊断意图 (intent_diag)                     │
│ 触发词: 诊断/异常/故障/维修/维护/方案/anomaly/failure/... │
│ ├─ 找到设备 → AgentOrchestrator.run_diagnostics()    │
│ └─ 未找到设备 → 系统概览 (设备/告警/工单统计)             │
├──────────────────────────────────────────────────────┤
│ Priority 2: 列表意图 (intent_list)                     │
│ 触发词: 列表/所有/全部/查询/list/all/show/...          │
│ └─ 设备查询 (site/status/class 过滤)                  │
├──────────────────────────────────────────────────────┤
│ Priority 3: 设备详情 (intent_device + device found)    │
│ └─ 设备信息 + 传感器 + 诊断 + 工单                      │
├──────────────────────────────────────────────────────┤
│ Priority 4: 工单意图 (intent_wo)                       │
│ 触发词: 工单/orders/work orders/...                   │
│ └─ 近期工单列表                                       │
├──────────────────────────────────────────────────────┤
│ Priority 5: 设备模糊匹配 (device found, no intent)      │
│ └─ 设备详情 (作为默认响应)                               │
├──────────────────────────────────────────────────────┤
│ Priority 6: 通用LLM对话                                │
│ └─ 直接LLM调用 (通用助手系统提示词)                       │
└──────────────────────────────────────────────────────┘
```

**设备模糊匹配策略**（`_find_device` 函数）：
1. 精确子串匹配（设备名 或 完整ID）
2. `"{AssetClass} {Number}"` 模式匹配（如 "Fan 18" → "Fan SITE_A Unit 18"）
3. 部分ID匹配（如 "P-007" → "DEV-PUM-007"）
4. 数字后缀 + 资产类别关键词联合匹配

**多轮对话记忆**：
- 内存字典 `conversations` 存储 `{conversation_id: {messages[], last_device_id}}`
- 支持回指引用（"它"、"this device"、"该设备"、"这个设备"）自动续接上次讨论的设备

---

## 4. 测试方案及结果

### 4.1 当前测试状态

当前项目处于**原型验证阶段**，尚未建立正式的自动化测试体系。项目目录中不存在测试文件、测试目录或测试配置。

### 4.2 建议测试方案

#### 4.2.1 单元测试

| 测试模块 | 测试对象 | 测试内容 | 优先级 |
|---------|---------|---------|--------|
| `AnomalyDetector` | `_mean()`, `_std()`, `_zscore()` | 手算验证统计函数正确性 | P0 |
| `AnomalyDetector` | `detect_zscore()` | 注入已知异常值的时间序列，验证检出率和准确率 | P0 |
| `AnomalyDetector` | `detect_moving_average_deviation()` | 注入渐进退化模式，验证趋势突变检出 | P0 |
| `FaultMatcher` | `find_matching_cases()` | 构造特定异常摘要，验证是否匹配到预期故障案例 | P0 |
| `FaultMatcher` | `get_maintenance_plan()` | 验证维修方案各字段完整性 | P1 |
| `LLMService` | 降级回退 | Mock LLM不可用，验证模板化输出正确性 | P0 |
| `KnowledgeService` | `search()` | 入库已知文档，验证检索精度 | P1 |

**推荐框架**：
- 后端：`pytest` + `pytest-asyncio` + `httpx.AsyncClient` (TestClient)
- 前端：`vitest` + `@testing-library/react`

#### 4.2.2 集成测试

| 测试场景 | 验证内容 |
|---------|---------|
| 诊断流水线端到端 | POST `/diagnostics/run` → 验证7步全部完成，轨迹JSON完整 |
| 工单生命周期 | 创建 → 逐状态推进至closed，验证每个状态转换的时间戳自动设置 |
| 仪表盘数据一致性 | 同时查询Dashboard API和原始Device/Diagnostic/WO表，验证聚合数据正确 |
| 导出功能 | 请求PDF和Word格式，验证文件生成且内容完整 |
| 多语言切换 | 切换zh/en后验证所有UI文本正确切换 |
| LLM降级 | 设置无效API Key后运行诊断，验证系统仍返回模板化诊断 |

#### 4.2.3 人工验收结果

以下为系统启动后的核心功能验证结果：

| 功能 | 验证方式 | 状态 |
|------|---------|------|
| 后端启动 | `uvicorn app.main:app --port 8000` → 数据库初始化成功 | ✅ |
| 前端启动 | `npm run dev` → Vite HMR on :5173 | ✅ |
| API代理 | 前端 `/api/*` 请求正确代理到后端 :8000 | ✅ |
| 仪表盘渲染 | Dashboard页面加载，KPI卡片+拓扑图+图表全量渲染 | ✅ |
| 设备列表 | 24台设备展示，多维度筛选+分页正常 | ✅ |
| 设备详情 | 传感器卡片+时间序列图+诊断工单列表完整 | ✅ |
| 一键诊断 | 7步流水线完成，AgentTrace时间线+维修方案展示 | ✅ |
| AI对话 | 多轮对话+意图路由+数据注入正常 | ✅ |

---

## 5. 安装部署指南

### 5.1 环境要求

| 组件 | 最低版本 | 本地开发 | Docker部署 |
|------|---------|---------|------------|
| Python | 3.12+ | ✅ | 容器内置 |
| Node.js | 22+ | ✅ | 容器内置 |
| npm | 10+ | ✅ | 容器内置 |
| Docker | 24+ | ❌ 不需要 | ✅ |
| Docker Compose | v2+ | ❌ 不需要 | ✅ |
| 磁盘空间 | ~5 GB | ✅ | ✅ |
| 内存 | 4 GB | ✅ | 8 GB推荐 |

### 5.2 方式一：Docker Compose 一键部署（推荐）

```bash
# 1. 进入项目目录
cd "RuyiAssetOps (1)"

# 2. 复制并编辑环境变量（可选，默认使用SQLite+DeepSeek）
cp .env.example backend/.env

# 3. 一键启动
docker compose up -d

# 4. 查看日志
docker compose logs -f

# 5. 访问
# 前端: http://localhost:8080
# 后端API: http://localhost:8000
# API文档: http://localhost:8000/docs
```

Docker Compose 包含两个服务：

| 服务 | 基础镜像 | 端口 | 说明 |
|------|---------|------|------|
| `backend` | python:3.12-slim | 8000 | FastAPI + 自动执行数据初始化脚本 |
| `frontend` | nginx:alpine | 8080→80 | Vite生产构建 + Nginx反向代理API |

首次启动需要 1–2 分钟（数据集下载和导入），数据持久化在两个命名卷中：

- `ruyi_assetops_data`：SQLite数据库 + AI4I CSV
- `ruyi_assetops_chroma`：ChromaDB向量库

### 5.3 方式二：本地开发环境

#### 5.3.1 后端

```bash
# 1. 进入后端目录
cd backend

# 2. 创建虚拟环境（推荐使用 uv 或 python -m venv）
uv venv --python 3.12
# 或: python -m venv .venv

# 3. 激活虚拟环境
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

# 4. 安装依赖
uv pip install -r requirements.txt
# 或: pip install -r requirements.txt

# 注意: 如果 litellm 安装失败（Windows Rust构建问题），
# 可安装旧版本: uv pip install 'litellm==1.70.0'

# 5. 初始化数据
python scripts/import_ai4i.py --download
python scripts/factory_setup.py
python scripts/adjust_demo_data.py    # 演示场景调优
python scripts/localize.py            # 中文翻译
python scripts/fix_consistency.py     # 数据一致性修复

# 6. 配置环境变量（编辑 .env 文件）
# 关键配置项:
#   DATABASE_URL=sqlite+aiosqlite:///./ruyi_assetops.db
#   DEEPSEEK_API_KEY=sk-xxx  (可选，不配置则LLM降级)
#   LITELLM_MODEL=deepseek-chat

# 7. 启动后端
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### 5.3.2 前端

```bash
# 1. 进入前端目录
cd frontend

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev
# 访问: http://localhost:5173
# Vite自动代理 /api → http://localhost:8000
```

### 5.4 配置说明

#### 5.4.1 环境变量（`.env`）

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DATABASE_URL` | `sqlite+aiosqlite:///./ruyi_assetops.db` | 数据库连接串（支持PostgreSQL） |
| `LLM_CHANNELS` | (空) | LLM渠道：`siliconflow` 或留空直连 |
| `DEEPSEEK_API_KEY` | (空) | DeepSeek API密钥 |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com/v1` | DeepSeek API地址 |
| `LITELLM_MODEL` | `deepseek-chat` | 默认模型（可切换qwen3-8b等） |
| `OPENAI_API_KEY` | (空) | OpenAI密钥（备选） |
| `CHROMA_PERSIST_DIR` | `./chroma_db` | ChromaDB存储路径 |
| `CORS_ORIGINS` | `http://localhost:5173,...` | 允许的跨域来源（逗号分隔） |
| `AI4I_DATASET_PATH` | `./data/ai4i2020.csv` | 数据集路径 |

#### 5.4.2 LLM降级说明

- **不配置LLM API Key**：系统所有LLM增强功能自动降级为模板化输出
- 降级后的诊断摘要：`"设备{name}诊断报告：检测到{N}个传感器中有{M}个异常点。建议进行详细检查并参考故障案例库匹配维修方案。"`
- 降级后的LLM故障建议：自动返回top-3匹配案例的故障模式名
- **核心诊断流程不受影响**：Z-Score异常检测 + 故障匹配 + 维修方案生成均不依赖LLM

### 5.5 桌面打包（PyInstaller）

项目预留了桌面打包方案（`desktop/` 目录）：

```bash
cd backend
pyinstaller build/RuyiAssetOps.spec
```

打包配置（`build/RuyiAssetOps.spec`）排除了大型依赖（numpy/pandas/torch/matplotlib等），减小安装包体积。桌面版启动后绑定 `127.0.0.1:18632`，自动打开浏览器。

---

## 附录

### A. 项目文件清单

| 目录/文件 | 用途 |
|----------|------|
| `backend/app/main.py` | FastAPI应用入口 |
| `backend/app/config.py` | 配置管理（pydantic-settings） |
| `backend/app/database.py` | 异步数据库引擎 + 会话工厂 |
| `backend/app/models/` | 6个ORM模型 |
| `backend/app/schemas/` | 4个Pydantic Schema模块 |
| `backend/app/routers/` | 7个API路由模块 |
| `backend/app/services/` | 7个业务服务（Agent/Anomaly/FaultMatcher/LLM/Knowledge/Export/MCP） |
| `backend/scripts/import_ai4i.py` | AI4I数据集下载与导入 |
| `backend/scripts/factory_setup.py` | 工厂数据初始化（设备/传感器/故障注入） |
| `backend/data/ai4i2020.csv` | AI4I 2020数据集 |
| `backend/ruyi_assetops.db` | SQLite数据库 |
| `backend/chroma_db/` | ChromaDB向量库 |
| `frontend/src/main.tsx` | React入口 |
| `frontend/src/App.tsx` | 应用Shell + 路由 |
| `frontend/src/pages/` | 5个页面组件 |
| `frontend/src/components/` | 3个通用组件 |
| `frontend/src/stores/` | API客户端 + i18n + Theme |
| `docker-compose.yml` | Docker Compose编排 |
| `backend/Dockerfile` | 后端Docker镜像 |
| `frontend/Dockerfile` | 前端多阶段构建Docker镜像 |

### B. 关键技术参数速查

| 参数 | 值 | 位置 |
|------|-----|------|
| Z-Score异常阈值 | 3.0 | `anomaly.py:31` |
| Z-Score严重阈值 | 4.0 | `anomaly.py:43` |
| 移动平均窗口 | 10 | `anomaly.py:50` |
| 分析时间窗口 | 168h (7天) | `anomaly.py:68` |
| 最小数据点要求 | 5 | `anomaly.py:39` |
| 高异常评分阈值 | >0.10 | `diagnostics.py:134` |
| 中异常评分阈值 | >0.05 | `diagnostics.py:135` |
| LLM诊断温度 | 0.3 | `llm_service.py` |
| LLM诊断max_tokens | 500 | `llm_service.py` |
| RAG检索结果数 | 5 | `knowledge_service.py` |
| 设备分页大小 | 20 | `devices.py` |
| 前端开发端口 | 5173 | `vite.config.ts` |
| 后端端口 | 8000 | `main.py` |
| API前缀 | `/api/v1` | `main.py` |
