---
layout: page
title: "AI 全栈开发 180 天成长系列"
permalink: ai-agent-series/index.html
comments: true
---

# AI 全栈开发 180 天成长系列

这是一条面向有 Java/后端基础、希望转向 AI 全栈开发的学习与实践路线。每天一篇文章，配套面试题、资料和一个可提交的项目任务；每七天复盘一次，每三十天交付一个阶段项目。

总目标是完成一个企业级 Agent 平台最小实现：它能处理有状态任务，按权限检索知识，调用受控工具，等待人工审批，返回带证据的结果，并能通过评测、trace、成本和审计数据持续运营。

## 每日交付格式

1. 主文章：概念、架构、代码或伪代码、常见坑和实践任务。
2. 面试题：3-5 道，标注方向、难度、参考答案和追问。
3. 资料：优先官方文档、论文、公司技术博客和可核验的公开题目，记录检索日期。
4. 项目提交：代码、测试、架构图、评测样本或复盘记录。

## 六个月路线

| 阶段 | 天数 | 主线 | 阶段产物 |
| --- | ---: | --- | --- |
| 第 1 月 | 1-30 | 模型工程、上下文、Token、Prompt、结构化输出、模型 API、流式与重试 | 统一 `ModelClient` 与最小对话服务 |
| 第 2 月 | 31-60 | Tool Calling、ReAct、Planner、Workflow、Agent Runtime、状态机、记忆、MCP、Pi、Claude Code、ChatGPT Agent | 可恢复的任务型 Agent |
| 第 3 月 | 61-90 | 文档解析、切分、混合检索、重排、权限过滤、引用、知识版本、SQL 与多模态 RAG | 带引用的企业知识助手 |
| 第 4 月 | 91-120 | 模型注册与路由、限流、成本、工具注册中心、租户身份、Prompt 版本、队列、异步、微服务与 K8s | 企业 AI 平台骨架与架构文档 |
| 第 5 月 | 121-150 | 评测集、LLM-as-judge、回归、提示词注入、越权、审批、审计、Trace、灰度、降级、SLA | 评测流水线、安全测试集与监控面板 |
| 第 6 月 | 151-180 | React/Next.js、SSE/WebSocket、后端工程、数据库、缓存、部署、系统设计、项目复盘与模拟面试 | 一个可演示的企业级 Agent 项目 |

## 已完成文章

### 总览

- **Day 1｜[企业级 Agent 全栈开发路线图：从模型调用到可运营平台的 180 天](/articles/AI-Agent-Fullstack-180-Day-Roadmap.html)**
- **Day 2｜[Agent Runtime 怎么设计：状态机、可恢复执行与幂等](/articles/AI-Agent-Runtime-State-Machine.html)**
- **Day 3｜[统一 ModelClient 怎么设计：消息、结构化输出、流式与重试的边界](/articles/AI-ModelClient-Structured-Output-Streaming.html)**
- **Day 4｜[Token 与上下文预算怎么做：从 Prompt 版本、压缩到成本可控](/articles/AI-Token-Context-Budget-Prompt-Version.html)**
- **Day 5｜[Prompt 改一行如何安全上线：Golden Set、回归门槛与灰度](/articles/AI-Prompt-Regression-Golden-Set.html)**
- **Day 6｜[上下文压缩到底省了什么：Token 计量、事实保留与任务成本实验](/articles/AI-Context-Compression-Token-Experiment.html)**
- **Day 7｜[AI 全栈开发首周验收：把 Runtime、ModelClient、预算和评测接成闭环](/articles/AI-Agent-Fullstack-Week1-Review-Quiz.html)**
- **Day 8｜[Embedding 不只是相似度：向量检索的输入、召回与评测基础](/articles/AI-Embedding-Vector-Retrieval-Basics.html)**
- **Day 9｜[模型路由怎么落地：能力门槛、缓存命中与每成功任务成本](/articles/AI-Model-Routing-Cache-Cost-Ledger.html)**
- **Day 10｜[Prompt 缓存与语义缓存怎么分：命中、失效和租户隔离](/articles/AI-Prompt-Semantic-Cache-Isolation.html)**
- **Day 11｜[AI 成本账本怎么做：请求、任务、租户三级计量与预算硬上限](/articles/AI-Task-Tenant-Usage-Cost-Budget.html)**
- **Day 12｜[模型网关怎么控流：供应商限流、租户配额与安全降级](/articles/AI-Model-Gateway-Rate-Limit-Quota-Fallback.html)**
- **Day 13｜[模型注册表怎么治理：能力契约、健康检查与路由配置发布](/articles/AI-Model-Registry-Capability-Routing-Release.html)**
- **Day 14｜[AI 全栈开发第二周验收：从检索到模型网关的一次故障演练](/articles/AI-Agent-Fullstack-Week2-Gateway-Review-Quiz.html)**
- **Day 15｜[AI 服务第一层怎么写：用 FastAPI 跑通租户、检索、路由与 Trace](/articles/AI-Fullstack-FastAPI-Service-Contract.html)**
- **Day 16｜[任务 API 怎么定：幂等键、错误契约与取消语义](/articles/AI-Task-API-Idempotency-Cancellation.html)**
- **Day 17｜[Agent 任务表怎么建：PostgreSQL 租户隔离、事件与用量账本](/articles/AI-Task-Postgres-Tenant-Data-Model.html)**
- **Day 18｜[异步 Worker 怎么可靠执行：租约、Outbox 与有界重试](/articles/AI-Durable-Worker-Outbox-Lease-Retry.html)**
- **Day 19｜[Agent 流式输出怎样可恢复：SSE 事件、断点续传与取消边界](/articles/AI-Agent-SSE-Event-Stream-Replay-Cancel.html)**
- **Day 20｜[AI 全栈前端怎样接任务：TypeScript 状态机、SSE 去重与权限边界](/articles/AI-Fullstack-TypeScript-Task-Client-UI-State.html)**
- **Day 21｜[AI 全栈开发第三周验收：从 API 到 Worker、SSE 的故障演练](/articles/AI-Agent-Fullstack-Week3-Service-Review-Quiz.html)**
- **Day 22｜[最小对话服务怎样贯通：会话、消息、任务与 ModelClient](/articles/AI-Conversation-Service-Vertical-Slice.html)**
- **Day 23｜[最小对话服务接入多模型：适配器、事件流与用量归一化](/articles/AI-Chat-Service-Provider-Adapter-Event-Normalization.html)**
- **Day 24｜[让对话服务可回归：Golden Set、Trace 与发布门槛](/articles/AI-Chat-Service-Golden-Set-Trace-Regression.html)**
- **Day 25｜[做一个能恢复的 AI 对话页面：React、SSE、引用与取消](/articles/AI-Chat-UI-React-SSE-Citations-Cancel.html)**
- **Day 26｜[模型网关阶段项目预检：用故障演练证明可交付](/articles/AI-Model-Gateway-Stage1-Preflight-Fault-Drill.html)**
- **Day 27｜[模型网关上线前怎么验收：容器就绪、流式压测与密钥隔离](/articles/AI-Model-Gateway-Deployment-Load-Test-Security-Gates.html)**
- **Day 28｜[AI 全栈开发第四周验收：最小对话服务与模型网关发布演练](/articles/AI-Agent-Fullstack-Week4-Chat-Gateway-Review-Quiz.html)**
- **Day 29｜[模型网关阶段项目怎么准备验收：证据包、发布判定与十分钟演示](/articles/AI-Model-Gateway-Stage1-Acceptance-Evidence-Release-Decision.html)**
- **Day 30｜[阶段项目一验收：多租户模型网关的最小交付与真实进度](/articles/AI-Model-Gateway-Stage1-Delivery-Acceptance.html)**
- **Day 31｜[Tool Calling 第一课：模型提议如何变成受控工具调用](/articles/AI-Agent-Tool-Calling-Proposal-Execution-Contract.html)**
- **Day 32｜[工具 Schema 怎么升级：注册、发现、版本快照与兼容性](/articles/AI-Agent-Tool-Schema-Registry-Version-Compatibility.html)**
- **Day 33｜[Agent 工具执行器怎样处理超时、重复调用与错误分类](/articles/AI-Agent-Tool-Executor-Timeout-Dedup-Error-Taxonomy.html)**
- **Day 34｜[Agent 工具权限与审批怎样落地：资源授权、动作快照与执行前复核](/articles/AI-Agent-Tool-Authorization-Approval-Action-Snapshot.html)**
- **Day 35｜[AI 全栈开发第五周验收：从工具提议到审批执行的故障演练](/articles/AI-Agent-Fullstack-Week5-Tool-Approval-Review-Quiz.html)**
- **Day 36｜[Agent 工具失败后怎么恢复：错误契约、有限修正与停机条件](/articles/AI-Agent-Tool-Failure-Recovery-Decision-Contract.html)**
- **Day 37｜[Agent 工具结果怎样安全回填：校验、脱敏与继续生成](/articles/AI-Agent-Tool-Result-Validation-Provider-Reply-Continuation.html)**
- **Day 38｜[Workflow、ReAct、Planner 怎么选：把控制权放在可验证的地方](/articles/AI-Agent-Workflow-ReAct-Planner-Control-Boundary.html)**
- **Day 39｜[ReAct 循环怎样知道该继续还是结束：证据槽位与进展门槛](/articles/AI-Agent-ReAct-Observation-Progress-Stop-Contract.html)**
- **Day 40｜[Planner 的计划怎样真正可执行：DAG 校验、证据绑定与有界重规划](/articles/AI-Agent-Planner-Executor-Plan-DAG-Replanning-Contract.html)**
- **Day 41｜[多个 Worker 查到不同答案怎么办：证据归并、冲突分级与 Critic 验收](/articles/AI-Agent-Worker-Join-Evidence-Conflict-Critic-Gate.html)**
- **Day 42｜[AI 全栈开发第六周验收：从工具失败到多 Worker 裁决的一次故障演练](/articles/AI-Agent-Fullstack-Week6-Agent-Control-Review-Quiz.html)**
- **Day 43｜[固定 Workflow 怎样落地：节点契约、条件边与人工暂停](/articles/AI-Agent-Fixed-Workflow-Node-Edge-Human-Pause-Contract.html)**

补刊记录：Day 15–25 对应 2026 年 11 月 10–20 日的学习安排，于 11 月 21 日集中补刊；各文资料与面试题均标注实际检索日期。Day 26 对应 11 月 21 日。

### 已有相关文章

这些文章作为系列的预备材料，分别覆盖架构、平台、工具安全和运营评测：

- [企业级 Agent 不是聊天机器人：从任务闭环设计架构](/articles/Enterprise-Agent-Architecture.html)
- [企业 AI 平台怎么搭：从模型接入到业务闭环的分层设计](/articles/Enterprise-AI-Platform-Layers.html)
- [Agent 工具调用怎么做才安全：权限、审批与审计](/articles/Agent-Tool-Calling-Security.html)
- [Agent 上线前评测什么：从离线样本到线上运维](/articles/Agent-Evaluation-and-Operations.html)
- [知识库能搜到，为什么还是答不准？](/articles/AI-Knowledge-Evidence.html)
- [给 AI 问答做测试：先把错误分清楚](/articles/AI-QA-Evaluation.html)

### 课程目录

文章按下面的阶段推进；每天发布后把当天链接补到对应阶段。

#### 第 1 月：模型工程和服务基础

- Day 2：[Agent Runtime 的状态机、可恢复执行与幂等](/articles/AI-Agent-Runtime-State-Machine.html)（提前建立后续 Agent 文章的共同状态模型）
- Day 3：[统一 ModelClient、消息、结构化输出、流式与重试的边界](/articles/AI-ModelClient-Structured-Output-Streaming.html)
- Day 4：[Token 与上下文预算、Prompt 版本、压缩、缓存与成本控制](/articles/AI-Token-Context-Budget-Prompt-Version.html)
- Day 5：[Prompt 回归测试、Golden Set、评测门槛与灰度](/articles/AI-Prompt-Regression-Golden-Set.html)
- Day 6：[Token 计量、事实保留与任务成本实验](/articles/AI-Context-Compression-Token-Experiment.html)
- Day 7：[首周复盘、集成演练与八道小测](/articles/AI-Agent-Fullstack-Week1-Review-Quiz.html)
- Day 8：[Embedding、向量召回、混合检索与分层评测](/articles/AI-Embedding-Vector-Retrieval-Basics.html)
- Day 9：[模型路由、能力门槛、缓存命中与任务成本](/articles/AI-Model-Routing-Cache-Cost-Ledger.html)
- Day 10：[Prompt 缓存、语义缓存、失效与租户隔离](/articles/AI-Prompt-Semantic-Cache-Isolation.html)
- Day 11：[请求、任务、租户三级成本账本与预算硬上限](/articles/AI-Task-Tenant-Usage-Cost-Budget.html)
- Day 12：[供应商限流、租户配额、有界重试与安全降级](/articles/AI-Model-Gateway-Rate-Limit-Quota-Fallback.html)
- Day 13：[模型注册表、能力契约、健康检查与路由配置发布](/articles/AI-Model-Registry-Capability-Routing-Release.html)
- Day 14：[第二周复盘、多租户知识助手故障演练与八道小测](/articles/AI-Agent-Fullstack-Week2-Gateway-Review-Quiz.html)
- Day 15：[FastAPI 服务骨架、租户上下文、检索、路由与 Trace](/articles/AI-Fullstack-FastAPI-Service-Contract.html)
- Day 16：[任务 API、幂等键、错误契约与取消语义](/articles/AI-Task-API-Idempotency-Cancellation.html)
- Day 17：[PostgreSQL 任务、事件、用量表与租户隔离](/articles/AI-Task-Postgres-Tenant-Data-Model.html)
- Day 18：[异步 Worker、租约、Outbox 与有界重试](/articles/AI-Durable-Worker-Outbox-Lease-Retry.html)
- Day 19：[SSE 事件、断点续传与取消边界](/articles/AI-Agent-SSE-Event-Stream-Replay-Cancel.html)
- Day 20：[TypeScript 任务客户端、UI 状态机与 SSE 去重](/articles/AI-Fullstack-TypeScript-Task-Client-UI-State.html)
- Day 21：[第三周复盘、服务故障演练与八道小测](/articles/AI-Agent-Fullstack-Week3-Service-Review-Quiz.html)
- Day 22：[最小对话服务：会话、消息、任务与 ModelClient](/articles/AI-Conversation-Service-Vertical-Slice.html)
- Day 23：[多模型适配器、流事件与用量归一化](/articles/AI-Chat-Service-Provider-Adapter-Event-Normalization.html)
- Day 24：[Golden Set、Trace 与发布回归门槛](/articles/AI-Chat-Service-Golden-Set-Trace-Regression.html)
- Day 25：[React 对话页面、SSE、引用与取消](/articles/AI-Chat-UI-React-SSE-Citations-Cancel.html)
- Day 26：[阶段项目一预检与模型网关故障演练](/articles/AI-Model-Gateway-Stage1-Preflight-Fault-Drill.html)
- Day 27：[模型网关容器就绪、流式压测、密钥隔离与发布门槛](/articles/AI-Model-Gateway-Deployment-Load-Test-Security-Gates.html)
- Day 28：[第四周复盘、对话服务与模型网关发布演练、八道小测](/articles/AI-Agent-Fullstack-Week4-Chat-Gateway-Review-Quiz.html)
- Day 29：[阶段项目一验收证据包、发布判定与项目演示](/articles/AI-Model-Gateway-Stage1-Acceptance-Evidence-Release-Decision.html)
- Day 30：[阶段项目一：多租户模型网关的交付契约与首次验收复盘](/articles/AI-Model-Gateway-Stage1-Delivery-Acceptance.html)

#### 第 2 月：Agent 核心与运行时

- Day 31：[Tool Calling 完整往返、工具提议与受控执行](/articles/AI-Agent-Tool-Calling-Proposal-Execution-Contract.html)
- Day 32：[工具 Schema 注册、发现、版本快照与兼容性](/articles/AI-Agent-Tool-Schema-Registry-Version-Compatibility.html)
- Day 33：[工具执行账本、超时后结果未知、重复调用与错误分类](/articles/AI-Agent-Tool-Executor-Timeout-Dedup-Error-Taxonomy.html)
- Day 34：[工具权限、动作快照、人工审批与执行前复核](/articles/AI-Agent-Tool-Authorization-Approval-Action-Snapshot.html)
- Day 35：[第五周复盘、工具链故障演练与八道小测](/articles/AI-Agent-Fullstack-Week5-Tool-Approval-Review-Quiz.html)
- Day 36：[工具失败恢复、错误契约、有限修正与停机条件](/articles/AI-Agent-Tool-Failure-Recovery-Decision-Contract.html)
- Day 37：[工具结果校验、脱敏、回填与继续生成](/articles/AI-Agent-Tool-Result-Validation-Provider-Reply-Continuation.html)
- Day 38：[Workflow、ReAct、Planner 的控制权边界与选型](/articles/AI-Agent-Workflow-ReAct-Planner-Control-Boundary.html)
- Day 39：[ReAct 观察驱动的步进、证据槽位与退出门槛](/articles/AI-Agent-ReAct-Observation-Progress-Stop-Contract.html)
- Day 40：[Planner 计划快照、DAG 校验、依赖执行与有界重规划](/articles/AI-Agent-Planner-Executor-Plan-DAG-Replanning-Contract.html)
- Day 41：[多 Worker 证据归并、冲突分级与 Critic 验收](/articles/AI-Agent-Worker-Join-Evidence-Conflict-Critic-Gate.html)
- Day 42：[第六周复盘、跨模式故障演练与八道小测](/articles/AI-Agent-Fullstack-Week6-Agent-Control-Review-Quiz.html)
- Day 43：[固定 Workflow 的节点契约、条件边与人工暂停](/articles/AI-Agent-Fixed-Workflow-Node-Edge-Human-Pause-Contract.html)
- Day 44：Workflow 编排实践：并行汇合、路径测试与失败处理
- Day 45-51：任务状态机、暂停、取消、重试和可恢复执行
- Day 52-56：短期记忆、长期记忆和上下文压缩
- Day 57-60：MCP、Pi、Claude Code、ChatGPT Agent 对照实践与阶段项目二

#### 第 3 月：RAG 与企业数据

- Day 61-67：文档解析、切分、元数据和知识版本
- Day 68-74：向量检索、关键词检索、混合检索与重排
- Day 75-81：租户隔离、权限过滤、引用和证据链
- Day 82-88：SQL、结构化数据和多模态 RAG
- Day 89-90：知识助手发布、回归集和阶段项目三复盘

#### 第 4 月：企业 AI 平台

- Day 91-97：模型注册、路由、限流、配额和成本
- Day 98-104：Agent Runtime、工具注册中心和配置管理
- Day 105-111：租户、身份、权限、Prompt 与策略版本
- Day 112-118：队列、异步执行、微服务与 Kubernetes
- Day 119-120：平台骨架演示和阶段项目四复盘

#### 第 5 月：质量、安全与运营

- Day 121-127：评测集、指标分层和人工标尺
- Day 128-134：LLM-as-judge、回归和线上失败样本
- Day 135-141：提示词注入、越权、敏感数据与工具安全
- Day 142-147：审批、幂等、审计、Trace 和可观测性
- Day 148-150：灰度、降级、SLA、成本面板和阶段项目五复盘

#### 第 6 月：全栈交付与面试

- Day 151-157：React/Next.js、任务列表、流式输出和引用交互
- Day 158-164：SSE/WebSocket、数据库、缓存和前后端错误处理
- Day 165-171：容器、CI/CD、部署、压测和故障演练
- Day 172-176：系统设计、项目讲解、简历要点和行为面试
- Day 177-179：国内大厂专题题库与模拟面试
- Day 180：最终演示、项目复盘和下一阶段计划

## 复习标签

后续面试题统一使用这些标签，便于按主题回顾：`模型基础`、`Prompt`、`结构化输出`、`RAG`、`Agent`、`Tool Calling`、`MCP`、`AI 平台`、`安全`、`评测`、`可观测性`、`系统设计`、`前端与部署`。

## 项目验收标准

- 任务有明确状态，支持暂停、取消、重试和恢复。
- 模型、检索、工具和策略版本可追踪。
- 工具调用经过身份、权限、schema、审批和幂等校验。
- 答案中的关键事实能关联到证据和知识版本。
- 线上运行能看到成功率、延迟、token、工具成本、拒绝和人工接管。
- 每次重要改动都有回归样本和失败案例记录。
