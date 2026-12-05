---
layout: post
title: "Planner 的计划怎样真正可执行：DAG 校验、证据绑定与有界重规划"
date: 2026-12-05 09:00:00.000
updated: 2026-12-05 09:00:00.000
permalink: /articles/AI-Agent-Planner-Executor-Plan-DAG-Replanning-Contract.html
comments: true
description: "AI 全栈开发第 40 天：把模型生成的多步计划转换为可校验的 DAG，按依赖调度只读工具，处理版本变化、失败传播和有界重规划。"
categories:
  - "AI工程"
tags:
  - "AI全栈"
  - "Agent"
  - "Planner"
  - "Executor"
  - "Workflow"
  - "面试"
---

[第 39 天](/articles/AI-Agent-ReAct-Observation-Progress-Stop-Contract.html)让 ReAct 每读到一条新证据再选下一步。今天换一个任务：“比较华东、华南和总部差旅政策，给出配置迁移草案。”三个部门的政策可以分别读取，版本对比必须等读取完成；中间若发现某部门权限不足或政策版本变化，原计划还应能解释哪些步骤有效、哪些需要重做。

这就是 Planner → Executor 的切入点：**模型提出计划，代码验证并调度计划；计划文本本身不代表工具已执行，也不授予权限。**[第 38 天](/articles/AI-Agent-Workflow-ReAct-Planner-Control-Boundary.html)已讲何时选择该模式；本文聚焦计划结构、依赖图与重规划。下文的字段、伪代码和验收表均为课程工程设计，尚未在本仓库运行。
<!--more-->

## 一、分开模型草稿与可执行计划快照

Planner 只看本任务允许的能力摘要，例如 `lookup_policy_v2` 可按部门与日期读取政策，`compare_policy_versions_v1` 可对两个已授权版本做差异。它不接触生产密钥，也不能自己新增工具。模型输出一个**草稿**，每步至少说明本地步骤名、依赖、能力名、参数来源和预期证据；Runtime 验证后才给它分配服务端 `plan_id`、`plan_version`、`goal_version` 与 `tool_snapshot_id`。

~~~json
{
  "steps": [
    {"ref":"east","capability":"lookup_policy_v2","depends_on":[],
     "inputs":{"department":"用户已确认:华东","as_of":"任务日期"},
     "expects":["policy_version","scope","hotel_limit"]},
    {"ref":"south","capability":"lookup_policy_v2","depends_on":[],
     "inputs":{"department":"用户已确认:华南","as_of":"任务日期"},
     "expects":["policy_version","scope","hotel_limit"]},
    {"ref":"hq","capability":"lookup_policy_v2","depends_on":[],
     "inputs":{"department":"用户已确认:总部","as_of":"任务日期"},
     "expects":["policy_version","scope","hotel_limit"]},
    {"ref":"compare","capability":"compare_authorized_policies_v1",
     "depends_on":["east","south","hq"],
     "inputs":{"policy_refs":"依赖步骤已验收的 policy_ref"},
     "expects":["difference_rows","source_refs"]}
  ]
}
~~~

`compare_authorized_policies_v1` 是本文新增的**课程练习工具**，不声称前文项目已实现。上述字符串如“任务日期”“依赖步骤已验收的 policy_ref”是输入绑定示意；生产实现应使用带类型的 `input_binding`，只允许引用受信任务字段或已验收步骤输出，不能把任意模型文本直接当参数。

可定义一个服务端持久化的快照：

~~~java
record PlanStep(String stepId, String capability,
                List<String> dependsOn, Map<String, InputBinding> inputs,
                List<String> expectedEvidenceSlots) {}
record ValidatedPlan(String planId, long planVersion, String goalVersion,
                     String toolSnapshotId, List<PlanStep> steps,
                     String validationHash) {}
~~~

这些是应用字段，不是某个框架的协议。OpenAI Structured Outputs 可约束模型返回支持的 JSON Schema，但应用仍要处理拒绝、不完整输出和 Schema 无法表达的业务规则；即使结构正确，“华南部门”也不能凭模型自述就获得访问权。[OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)（检索日期：2026-12-05）

## 二、DAG 校验比“JSON 合法”多五道门

Runtime 在保存 `ValidatedPlan` 前验证整张依赖图：

1. **图结构**：步骤 ID 唯一，依赖指向存在的步骤，无环；步骤数、深度、并行宽度均有上限。`compare` 必须等三个读取步骤成功并产出所需字段。
2. **能力快照**：每个能力都在当前租户、当前任务的固定工具列表中；服务端绑定真实工具版本与输出 Schema。Planner 不能靠写出 `config.publish_v1` 就让它自动进入执行列表。
3. **参数血缘**：每个输入要能追到用户确认字段、受信任务状态或依赖步骤的已验收输出；不接受“模型猜的部门 ID”。类型、资源 ACL 与业务范围仍由执行器再次校验。
4. **证据覆盖**：计划的产物应覆盖最终目标所需的政策版本、适用范围、上限、变更原因和引用；有缺口就请 Planner 修订或向用户澄清，不让空计划进入执行。
5. **风险与预算**：预计工具调用、费用与截止时间要在任务预算内；读写步骤分级。生产发布动作即使列在计划中，也只能进入固定的预览、审批和执行前复核流程。

LangGraph 的 orchestrator-worker 示例让结构化 Planner 产出动态子任务，再用 `Send` 分发 Worker；这说明子任务数可以由模型提出，实际调度仍由运行时管理。[LangGraph Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)（检索日期：2026-12-05）Anthropic 也把 orchestrator-workers 用于任务拆分难以预先写死的场景，同时提醒复杂模式会增加成本和延迟。[Anthropic《Building effective agents》](https://www.anthropic.com/research/building-effective-agents)（检索日期：2026-12-05）这两个来源都**不自动提供**上述五道业务校验；它们是本文建议的应用侧门槛。

## 三、Executor 只调度 ready 步骤，失败不穿透依赖

计划通过校验后，Executor 从 `PENDING` 步骤中找出依赖均已 `ACCEPTED` 的 ready-set。三个部门的**只读且互不依赖**查询可在统一并发限额下运行；`compare` 必须等它们的结果都通过第 37 天的结果接纳门槛。并行只是降低等待时间，不等于授权检查可以合并。

~~~text
runPlan(plan, task):
  assert plan.version == task.activePlanVersion
  ready = steps where status == PENDING and all dependencies == ACCEPTED
  for step in boundedReadOnlyBatch(ready):
      CAS(step.status, PENDING -> RUNNING, plan.version)
      resolveTypedInputs(step, acceptedDependencyOutputs)
      executeViaSharedToolExecutor(step)  # 第 31–37 天的校验、授权、账本、回填
      acceptResultOrRecordFailure(step)
  if 某依赖 FAILED / WAIT_USER / UNKNOWN：阻止下游步骤启动
  if 无 ready 且所有必需证据已验收：进入最终汇总与引用校验
  if 无 ready 且仍有证据缺口：进入受控重规划或停机
~~~

`CAS` 防多个 Worker 抢同一步；它**不是**外部写入的幂等保证。若计划包含写入，仍用第 33–34 天的业务动作账本、审批快照与执行前复核；执行结果未知时先对账。一个只读步骤失败时，也不要让 `compare` 读取缺失值后“成功”产出空差异。步骤可有 `ACCEPTED`、`FAILED`、`WAIT_USER`、`UNKNOWN` 等状态，但只有按预期证据完成的 `ACCEPTED` 才满足依赖。

LangChain 的 Plan-and-Execute 示例会在执行后再次询问是否完成或继续规划；同页的 LLMCompiler 示例把任务表示成带依赖的 DAG，由调度单元在依赖满足后派发。本文的权限、幂等与版本栅栏仍须由业务 Runtime 实现。[LangChain《Plan-and-Execute Agents》](https://www.langchain.com/blog/planning-agents)（检索日期：2026-12-05）

OpenAI Agents SDK 的编排文档区分模型决定下一步与代码编排；代码编排在速度、成本和行为上更可预测。这里选择“模型给计划、代码控制 ready-set”是二者的组合，不是 SDK 自动替我们完成并发、依赖或权限校验。[OpenAI Agents SDK Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)（检索日期：2026-12-05）

## 四、重规划是新版本，不是涂改正在运行的计划

若华南查询返回 `FORBIDDEN`，不能让 Planner 换一个资源 ID 偷查；进入 `WAIT_USER` 或给出不含华南结论的受限草案。若华南政策从 v4 更新为 v5，原计划里的对比前提可能过期；若返回的适用范围与计划假设冲突，需要重新确定取证步骤。其他触发条件还包括用户修改目标、工具版本变更、依赖步骤失败和预算不足。

~~~text
replan(task, oldPlan, reason, acceptedEvidence):
  冻结旧计划的新步骤；保留已验收事件与原始回执
  若有写动作 UNKNOWN：先对账，禁止重规划后重发
  只复用仍满足目标版本、租户 ACL、资源版本与新鲜度的证据
  生成新草稿 → 重新做 DAG / 参数血缘 / 风险 / 预算校验
  CAS(task.activePlanVersion, oldVersion -> newVersion)
  旧计划标记 SUPERSEDED；迟到结果按新版本规则决定能否接纳
~~~

重规划次数、模型调用次数、工具次数、deadline 和费用应共享任务预算；无新观察却不断改写步骤顺序属于无进展，按第 39 天的门槛结束。**已经验收的只读证据不因版本号变化就一律重查，也不因旧计划成功过就一律沿用。**要看目标、权限、资源版本和有效期。已生效写动作绝不能因新计划得到新 `step_id` 就再次执行；业务 `action_id` 与操作键跨计划版本仍要对账。[第 33 天](/articles/AI-Agent-Tool-Executor-Timeout-Dedup-Error-Taxonomy.html)的账本契约继续生效。

“Plan-and-Solve Prompting”论文研究的是先规划再解题的推理提示方法，不等于企业系统已经拥有工具 DAG、执行账本或重规划协议。不要把论文名字当作这些工程能力的证明。[Plan-and-Solve Prompting 原论文](https://arxiv.org/abs/2305.04091)（检索日期：2026-12-05）

## 五、今天的练习：用故障夹具验证计划版本

用 FakePlanner 输出固定 JSON，FakeTool 返回不同部门政策与版本；不调用付费模型。落地 `plan_snapshots`、`plan_steps` 和 `step_events` 的最小数据结构，保留 `plan_id/version`、`tool_snapshot_id`、`step_id`、依赖、输入绑定、期望证据、实际引用、状态和 CAS 版本。下面的断言**尚未运行，均为 `NOT_RUN`**：

| Case | 注入情形 | 必须成立 |
| --- | --- | --- |
| P40-01 | 计划有不存在的依赖或 A→B→A 环 | 校验拒绝；工具调用 0 次 |
| P40-02 | 模型发明 `publish_without_approval` 工具 | 白名单拒绝；不发生副作用 |
| P40-03 | 三个独立只读步骤乱序返回 | `compare` 仅在三条结果都 `ACCEPTED` 后启动 |
| P40-04 | 华南读取返回 `FORBIDDEN` | 下游对比不启动；不通过换 ID 绕过授权 |
| P40-05 | 华东政策 v4→v5，旧只读结果迟到 | 旧计划标记过期，结果按版本/新鲜度复核，不覆盖 v5 |
| P40-06 | Planner 连续两次只调换步骤名称、没有新证据 | 触发重规划预算/无进展停止 |
| P40-07 | 写入已生效但本地回包丢失，随后重规划 | 保持原业务动作待对账，不以新 step ID 重发 |
| P40-08 | 用户修改目标，华南改为华北 | 新 `goalVersion` 下重新校验范围，旧计划不再派发 |

第 41 天再讨论多个 Worker 汇总结果时的冲突与质量校验；今天先确保**计划自身能被执行器拒绝、解释和安全替换**。

## 六、今日面试题（检索日期：2026-12-05）

下面四题来自牛客用户公开分享的面经，**题目措辞可以在原帖核对，面试发生经过和公司归属属于发帖者自述，未获企业官方证实**。淘天帖显示 11 月 12 日“已编辑”，无法据此确定初次发帖日期；美团题来自较早的秋招复盘，因与今天的取证闭环直接相关而保留。参考答案是本文的工程化解法，不代表原面试官标准答案。

### 1. Planner 规划五步，第三步失败时怎么办？

- **方向 / 难度**：Agent 失败恢复、任务状态｜中高级。
- **参考答案**：先记录第三步的错误类型、外部副作用和证据接纳状态，并阻止所有依赖它的步骤启动。可重试的短暂读取错误按共享预算有限重试；参数或前提失效则以新计划版本重规划未完成的受影响子图。若第三步可能已写入外部系统但回包丢失，先用业务动作键对账，不能换新 `step_id` 再执行。已完成步骤的证据只在目标、权限、资源版本与时效均仍有效时复用。
- **追问**：第三步实际写库成功，但本地超时且第四步已排队，如何避免重放和越过审批？
- **来源**：[牛客：淘天 AI Agent / 大模型应用研发二面，问题清单第 23 题](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50?sourceSSR=enterprise)；检索日期：2026-12-05。公司与面试细节为作者自述。

### 2. Planner 如何表达任务之间的依赖关系？

- **方向 / 难度**：计划 DAG、并发调度｜中高级。
- **参考答案**：每个步骤固定 `step_id`、能力版本、带类型的输入绑定、`depends_on` 和期望证据；Runtime 拒绝缺失依赖、循环、越权能力与无来源参数。调度器只派发所有前置步骤均 `ACCEPTED` 的 ready 步骤，独立只读步骤可并行。计划版本与任务目标版本随每次派发和回填一起校验，避免迟到结果污染新计划。
- **追问**：三个只读步骤并行时，旧计划的一个结果晚于重规划返回，怎样决定接纳、隔离或丢弃？
- **来源**：[牛客：同一篇淘天二面，问题清单第 27 题](https://www.nowcoder.com/feed/main/detail/f2995b761244484db735fd2ccf62db50?sourceSSR=enterprise)；检索日期：2026-12-05。公司与面试细节为作者自述。

### 3. 长任务场景下，动态重规划会带来什么风险？

- **方向 / 难度**：Agent Runtime、长任务一致性｜高级。
- **参考答案**：常见风险是无新信息的反复改计划、旧结果迟到覆盖新结果、跨版本重复写、并发 Worker 竞态、成本与时延失控。把每版计划设为不可变快照，利用活动版本的 CAS 栅栏停止旧计划继续派发；结果回填依据目标、ACL、资源版本和新鲜度重新验收。共享重规划次数、调用、费用和截止时间预算；未知写入先对账，跨版本保留同一业务动作键。
- **追问**：用户改了目标后，一个旧 Worker 已完成只读检索，另一个已发起外部写入，这两种结果分别如何处理？
- **来源**：[牛客：长鑫存储 Agent 开发面经，第 16 题](https://www.nowcoder.com/feed/main/detail/9d70e1b461fc481dba8f7d6875577d95?sourceSSR=enterprise)；检索日期：2026-12-05。原帖页面显示 10 月 31 日；公司与面试细节为作者自述。

### 4. Critic 发现证据不足后，定向补证是如何实现的？

- **方向 / 难度**：Agent 质量闸门、证据闭环｜中高级。
- **参考答案**：Critic 输出结构化缺口，如“华南 v5 适用范围未核验”，附所需证据槽位与现有引用；Planner 只为缺口新增受限只读取证步骤，重新通过能力、权限、依赖和预算校验。Executor 获取新证据后按原目标重新评估；补证次数到上限或仍无授权数据时给出受限结论或请求人工处理，不让 Critic 的一句“通过”替代可核验引用。
- **追问**：补证两次仍无法支持差旅上限结论，应返回什么状态和用户可见说明？
- **来源**：[牛客：美团秋招 AI 后端二面面经，第 35 题](https://www.nowcoder.com/feed/main/detail/0fade3c42efb40e5ae3ca0dcfd3d4dfa?sourceSSR=post)；检索日期：2026-12-05。原帖自述面试在 9 月 3 日，页面显示 10 月 8 日“已编辑”；公司与面试细节为作者自述。

## 资料

- [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)：结构化输出与业务规则校验边界。
- [LangChain《Plan-and-Execute Agents》](https://www.langchain.com/blog/planning-agents)：执行后重规划与 DAG 调度示例。
- [LangGraph Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)：动态子任务与 Worker 派发示例。
- [Anthropic《Building effective agents》](https://www.anthropic.com/research/building-effective-agents)：orchestrator-workers 模式与复杂度取舍。
- [OpenAI Agents SDK Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)：模型与代码编排可混用。
- [Plan-and-Solve Prompting 原论文](https://arxiv.org/abs/2305.04091)：推理提示方法的研究范围。

以上技术资料检索日期均为 2026-12-05；本文的计划字段、DAG 规则、状态和重规划门槛是应用侧课程设计，不是上述框架的统一规范。
