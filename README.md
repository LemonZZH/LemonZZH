# 周子涵 · Zihan Zhou（LemonZZH）

**AI 全栈工程师 / AI 应用开发 · 深圳（可立即到岗）**

10 年软件开发经验，7 年深耕建筑与地产数字化 B 端产品（React / TypeScript / Flutter / BI 自定义大屏，主导前后端 API 契约与核心数据结构规划）。现专注将大模型的非确定性能力封装为**可验证、可恢复、带安全边界与评测闭环**的生产级全栈应用。

---

## 核心开源项目

### 1. [RenoFlow Mini](https://github.com/LemonZZH/renoflow) — 家装 AI 协作与 3D 空间工程平台

> `React / Ant Design Pro` · `Three.js 3D` · `微信小程序` · `FastAPI` · `PostgreSQL / pgvector` · `bge-m3` · `MCP` · `Docker`

- **全栈与 3D 空间沙盘**：微信小程序 + 员工/业主双端后台 + FastAPI，内置 Three.js 3D 户型与 X-Ray 隐蔽工程透视、空间几何与燃气安全红线校验及维保手册 PDF 导出；支持 SSE 流式、主备模型降级与全链路 Trace 观测。
- **多租户 RAG 与引用核验**：PostgreSQL 16 + `pgvector`（HNSW + GIN）与 `bge-m3` 混合检索 + 重排；在自建 36 题家装评测集上 **Recall@1 达 97.2%**（口语痛点明显优于纯 BM25），配套原始分拒答门控与页码引用核验机制。
- **多模态、护栏与 MCP**：集成 Whisper 语音转写（家装热词偏置与同音纠偏）、VLM 现场巡检（结构化修复与隐蔽工程单调状态锁）、正则 + 语义二阶段防注入护栏、有界 Function Calling 审批流与标准 MCP 服务（HTTP + stdio）。
- **质量门禁**：后端 **127 / 127** 自动化测试通过（含 LangGraph HITL 审批对照实验），配合 Playwright E2E 回归与并发压测验证。

---

### 2. [Office-Agent v0.5.0](https://github.com/LemonZZH/Office-Agent) — 多格式办公 Agent Studio 与标准 MCP 服务

> `React 19` · `FastAPI` · `SSE` · `DeepSeek / VLM` · `SQLite` · `JSON-RPC 2.0 MCP` · `LibreOffice` · `Docker`

- **可恢复 ReAct 引擎**：独立 Web Studio 承载多工具流式协作，基于后台解耦 `RunManager` 实现 `Last-Event-ID` 断线续流、真后台 Cancel 与超时回收、HITL 大纲先审断点（SQLite 持久化）及产物版本语义 Diff 与一键回滚。
- **上下文与省 Token 工程**：三层消息布局对齐 KV Prefix Cache，配合双水位自动结构化压缩（**12 轮对话实测降 Token 56.4%**）；内置双语 BM25 本地资料检索、工具 JSON 自动修复护栏与 `429/5xx` 退避重试。
- **三格式手术刀改稿**：覆盖 PPTX、DOCX 与 XLSX，支持 `@Slide` / `@Sheet` 定向局部改稿、导入企业 `.pptx` 提色模板及 LibreOffice 公式重算校验与自修复。
- **MCP 与全量验收**：零外部 SDK 实现标准 JSON-RPC 2.0 `stdio` MCP Server，支持多阶段 Docker 一键部署；全量 **141 / 141** 自动化测试通过且前端零错构建。

---

## 界面实拍

| RenoFlow · Three.js 3D 空间施工沙盘 | Office-Agent · 实时 ReAct 聊天室与工作台 |
| :---: | :---: |
| <a href="https://github.com/LemonZZH/renoflow"><img src="https://raw.githubusercontent.com/LemonZZH/renoflow/main/docs/assets/staff-3d-spatial-twin.png" alt="RenoFlow 3D Spatial Twin" width="420" /></a> | <a href="https://github.com/LemonZZH/Office-Agent"><img src="https://raw.githubusercontent.com/LemonZZH/Office-Agent/main/docs/previews/studio/studio-chat-live.jpg" alt="Office-Agent Chatroom Studio" width="420" /></a> |

---

## 技术栈

| 领域 | 常用技术与工程实践 |
| --- | --- |
| **前端与跨端** | React 19、TypeScript、Ant Design Pro、Umi Max、Three.js 3D、Flutter、微信小程序、ECharts、AG Grid |
| **后端与工程** | Python（FastAPI / Pydantic）、PostgreSQL / pgvector / SQLite、Redis 基础、API 与表结构设计、Docker、日志排障（熟悉 Java 后端协作） |
| **AI Agent 工程** | OpenAI / DeepSeek 流式接入、ReAct 状态机、Function Calling、HITL 断点审批、上下文压缩、MCP（HTTP + stdio）、安全护栏、Trace 观测 |
| **RAG 与多模态** | pgvector（HNSW + GIN）+ bge-m3、BM25 + RRF 混合检索、Rerank、引用核验与拒答、Whisper ASR、VLM 视觉审查、离线评测闭环 |

---

## 联系与合作

- **方向**：AI 全栈工程师 / AI 应用与 Agent 开发 / 传统行业 AI 落地交付（FDE）
- **地点**：深圳（开放全职与优质远程机会）
- **邮箱**：`zzh1315414831@163.com`
