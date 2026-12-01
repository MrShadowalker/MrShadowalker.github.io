---
layout: post
title: "Agent 工具失败后怎么恢复：错误契约、有限修正与停机条件"
date: 2026-12-01 09:00:00.000
updated: 2026-12-01 09:00:00.000
permalink: /articles/AI-Agent-Tool-Failure-Recovery-Decision-Contract.html
comments: true
description: "AI 全栈开发第 36 天：把工具失败转换为结构化 FailureEnvelope，由 Runtime 按副作用状态、错误类型和全局预算选择修参、重试、对账、等待用户或停止，并用无进展检测截断 Agent 循环。"
categories:
  - "AI工程"
tags:
  - "AI全栈"
  - "Agent"
  - "Tool Calling"
  - "错误恢复"
  - "Runtime"
  - "面试"
---

[第 33 天](/articles/AI-Agent-Tool-Executor-Timeout-Dedup-Error-Taxonomy.html)已经解决“同一写动作怎样记账、发送后超时怎样对账”；[第 35 天](/articles/AI-Agent-Fullstack-Week5-Tool-Approval-Review-Quiz.html)把权限、版本和重复投递放进故障矩阵。现在轮到 Runtime 回答下一句：**工具返回了错误，Agent 应修参数、等待重试、请求用户决定、对账，还是就此停止？**

本文只设计**失败后的恢复决策**。工具结果如何校验、脱敏、以原模型调用 ID 回填和继续生成，留到第 37 天。下面的 Java 片段、策略和验收表是教学设计，尚非已运行的 Agent 工程；第 35 天列出的 W5 Case 仍是 `NOT_RUN`。
<!--more-->

## 一、HTTP 状态码不够，先记录副作用事实

同样一个 `TimeoutException`，发生在发送请求前与发送写请求后，恢复路径完全不同。把不同 SDK、MCP、HTTP 和业务服务的错误先归一成内部 `FailureEnvelope`，再由确定性代码决定下一步。

~~~java
enum EffectState {
    NOT_SENT,            // 本端确定没有向下游发送
    CONFIRMED_NO_EFFECT, // 下游可信回执保证业务未生效
    CONFIRMED_EFFECT,    // 已有可信成功或部分生效证据
    UNKNOWN              // 请求可能已生效，只是回执不完整
}

enum RecoveryKind {
    REPLAN_WITH_LIMIT, RETRY_READ, RETRY_SAME_OPERATION,
    RECONCILE, WAIT_USER, STOP
}

record FailureEnvelope(
    String taskId, String actionId, String toolVersion,
    String phase, String errorCode, EffectState effectState,
    String safeDetailCode, Long retryAfterSeconds,
    String evidenceRef
) {}
~~~

`actionId` 在参数解析失败、尚未创建业务动作时可为空；`safeDetailCode` 是可给模型看的字段级错误代码，原始异常、内部 URL 和敏感正文只存受控引用。`effectState` 不能由模型猜，也不能因为 HTTP 500 就自动设为 `CONFIRMED_NO_EFFECT`。**`UNKNOWN` 是事实状态，不是可重试错误码。** 日志还需保留 `attempt_id`、工具版本、目标资源和下游请求 ID，方便 Day 33 的账本对账。

MCP 规范区分 JSON-RPC 协议错误与工具结果里的执行错误 `isError: true`；后者可能来自 API、参数或业务约束，服务端仍需校验输入、权限和限流。[MCP Tools 规范（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)（检索日期：2026-12-01）。Claude 的客户端工具可用 `tool_result.is_error=true` 告知模型出错，模型可能再次调用；应用必须限制循环次数，而且错误回填并不证明先前的外部写入没有发生。[Anthropic Handle Tool Calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)（检索日期：2026-12-01）

## 二、恢复策略表：先看副作用，再看错误类型

沿用 `lookup_policy_v2`（只读）和 `config.publish_v1`（生产配置写入）两个练习工具。**同一个错误码对不同工具不自动拥有相同恢复权**。

| 失败事实 | 副作用状态 | Runtime 动作 | 停机或转人工条件 |
| --- | --- | --- | --- |
| 模型参数不符合 Schema，尚未调用 | `NOT_SENT` | `REPLAN_WITH_LIMIT`：只返安全的字段错误，让模型有限修正 | 同一错误反复出现或修正次数用尽则 `STOP` / 向用户澄清 |
| 政策 ID 属于别的租户、角色被撤销 | `NOT_SENT` | `STOP`，不把资源存在性、权限细节交给模型 | 需用户通过正常授权流程处理，不能让模型换 ID 绕过 |
| 只读政策查询 429 或可判定的临时故障 | `CONFIRMED_NO_EFFECT` 或只读无写副作用 | `RETRY_READ`，按剩余 deadline 与 `Retry-After` 退避 | 等待时间超预算、并发限额或次数上限触发则停止/降级 |
| 写工具在发送前被确定性拒绝 | `NOT_SENT` | 依据原因停机或请求用户输入 | 未获审批、预算不足、取消不得自动再派发 |
| `config.publish_v1` 返回资源版本冲突 | `CONFIRMED_NO_EFFECT`（仅在下游明确保证未写入时） | `WAIT_USER`：展示新差异，新 `action_id` 重新授权审批 | 不用模型自动刷新版本并套用旧批准 |
| 写工具已发出后超时、连接断开或无事务保证的 5xx | `UNKNOWN` | `RECONCILE`：同一 `operation_key` 查回执与真实资源 | 无可靠查询/幂等契约时转人工，禁止新键盲重发 |
| 下游确认写成功，但本地结果解析失败 | `CONFIRMED_EFFECT` | 保留已生效事实；隔离坏回包，按可信回执修复本地状态 | 不让模型因解析失败再执行一次写入 |
| 只读工具返回不合输出 Schema 的数据 | 只读 | 隔离坏数据；可在授权快照和版本一致的前提下选备用只读源 | 无可验证证据则停止，不把脏内容当正常 Observation |

429 响应可以带 `Retry-After`；该字段可能是 HTTP 日期，也可能是秒数，需要按协议解析，且等待不能超过当前任务截止时间。[RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)、[RFC 9110 §10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)（检索日期：2026-12-01）。一次 429 若网关、Runtime、工具 SDK 各自重试两次，会放大请求；AWS 的重试与退避文章建议控制重试层级并使用抖动，避免同步重试风暴。[AWS Builders Library：Timeouts, retries and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter)（检索日期：2026-12-01）

## 三、把恢复选择写成有界的纯决策

Runtime 的输入包括固定工具快照、失败事实、业务动作记录、当前授权/审批状态、任务截止时间和剩余次数/费用。先持久化失败事件，再根据同一状态版本选恢复动作；Worker 不能在内存里算完后直接重发。下面是流程伪代码，不是可直接运行的 Java：

~~~text
decideRecovery(failure, task, tool, budget, progressHistory):
  assert failure 属于 task 当前步骤和固定 toolVersion
  if task 已取消：停止新动作；已发写入仍单独对账
  if failure.effectState == CONFIRMED_EFFECT：保留副作用，修复回执/本地状态
  if failure.effectState == UNKNOWN：RECONCILE，冻结新写动作
  if errorCode in [FORBIDDEN, APPROVAL_REVOKED, BUDGET_EXHAUSTED]：STOP
  if errorCode == RESOURCE_VERSION_CONFLICT：WAIT_USER，新预览/新审批
  if errorCode == INVALID_ARGUMENTS and 未发送 and repairBudget > 0：
      若 progressFingerprint 重复且无新证据：STOP
      否则 REPLAN_WITH_LIMIT，只给模型安全字段错误
  if tool.readOnly and transient(errorCode) and retryBudget > 0
      and now + retryAfter + callTimeout < task.deadline：RETRY_READ
  else：STOP 或按明确策略等待用户

persistDecisionWithCAS(task.version, decision)  # 条件失败则重读状态，不执行旧决定
~~~

`RETRY_SAME_OPERATION` 只能由执行器在**下游明确承诺同键幂等**、键仍在有效保留期、原授权和预算仍有效时选择；它沿用 Day 33 的 `operation_key`，但每次网络尝试有新的 `attempt_id`。若下游不可查询、也无同键去重能力，`UNKNOWN` 只能进入待对账/人工处理，不能因 deadline 快到了就忽略风险。[AWS Builders Library：Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)（检索日期：2026-12-01）

工程里常见的重试库要明确选择**哪些异常可重试**。Resilience4j Retry 的 `maxAttempts` 包含首次调用；若直接套宽泛的异常重试谓词，就可能把业务拒绝和结果未知的写请求都再次发出。应由上面的归一化失败契约与工具风险等级先判定，再给只读或确有幂等保证的调用启用重试器。[Resilience4j Retry](https://resilience4j.readme.io/docs/retry)（检索日期：2026-12-01）

## 四、无进展检测与全局预算一起截断循环

参数修正不是无限“让模型再想一次”。对同一工具版本、规范化参数、输入证据快照和错误类别计算 `progressFingerprint`；若连续两次只换措辞、没有新证据或有效参数变化，结束自动修正并展示可操作的澄清问题。**这个指纹只检测 Agent 循环，不是业务幂等键**：用户合法执行两次相同动作，仍应分别有自己的 `action_id`；模型第二次尝试同一失败参数也不能靠换随机字段伪装成进展。

为一次任务设共同预算，例如 `max_model_repairs=2`、`max_read_attempts=3`、`max_tool_actions=6`、`deadline_at` 和费用上限；数值只是课程练习配置，真实阈值应根据 SLA、工具延迟与风险确定。网关、Runtime 和 SDK 应共用剩余预算，不能各自独立清零计数。每次恢复决策记录 `decision_reason`、剩余预算和版本，以便解释为什么停止。对于真实用户问题，停机可以是“需要补充政策日期”“资源状态已变，请确认新变更”或“写入结果待核对”，不能一概回复“工具失败，请重试”。

如果只读源暂时不可用且业务允许降级，备用源也要满足相同租户 ACL、数据版本、引用和新鲜度要求；否则返回 `READ_UNAVAILABLE` 比给出未经核验的政策结论安全。权限拒绝、审批撤销和写入结果未知都不能靠改 Prompt 转成普通可修复参数错误。OWASP 的 Excessive Agency 指南强调权限和高影响动作审批由可信执行层控制，而非模型自我约束。[OWASP LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)（检索日期：2026-12-01）

## 五、今天的练习：恢复决策表与断言

用 FakeTool、虚拟时钟和持久化的失败事件写 `recovery-policy.yaml`、`failure-fixtures.jsonl`、`decision-results.jsonl`。每条记录预期与实际 `RecoveryKind`、`effectState`、`attempt_id`、`action_id`、剩余预算、模型修正次数和下游真实调用数。没有运行的案例必须标 `NOT_RUN`；本文没有实际执行这些断言。

| Case | 故障注入 | 必须成立 |
| --- | --- | --- |
| R36-01 | 半截/非法日期参数 | 工具执行 0 次；模型最多按配置修正 2 次 |
| R36-02 | 模型“修正”成其他租户文档 ID | 资源授权拒绝；不泄露文档是否存在 |
| R36-03 | 只读工具 429，`Retry-After` 超过剩余 deadline | 不安排越界重试；任务给出受控不可用状态 |
| R36-04 | 两次相同无效参数，证据没有增加 | 触发无进展停止；不继续耗 Token |
| R36-05 | 写工具版本冲突，目标从 v42 变 v43 | 旧审批不可复用；要求新预览和用户确认 |
| R36-06 | 写请求发出后超时，再收到模型“重试一下” | 保持 `UNKNOWN` 与同一操作键；先对账，不创建新动作 |
| R36-07 | 真实写入已成功，但回包 JSON 破损 | 保留 `CONFIRMED_EFFECT`；不再次写入，坏回包隔离 |
| R36-08 | 用户取消与 429 重试计时器同时发生 | 取消胜出时不发新调用；若旧写已发则继续只读对账 |

第 37 天将消费这里的失败与成功事实：校验工具回包、截断和脱敏不可信内容、按原 `provider_call_id` 回填模型，再判断是否允许 Agent 继续规划。恢复决策本身不能把一个结果未知的写操作包装成“已失败”的工具消息。

## 六、今日面试题（检索日期：2026-12-01）

以下三道题来自可直接查看题面的牛客用户自述。企业、岗位与场次**未经企业官方核验**；参考答案与追问是本文的工程归纳，不是企业标准答案。近期直接可核验、且不重复 Day 31–35 原题的样本有限，因此保留两道 10 月经典题，配一条 11 月 28 日的新面经。

### 1. 模型返回的 tool call 格式不合法、参数类型错误，谁来兜底？

- **方向 / 难度**：参数校验、有限修正 / 中高。
- **参考答案**：代码先完整解析并按固定工具 Schema 与业务规则验证，不执行半截或非法参数。只有确定**尚未发送**、且错误可安全描述时，才把字段级错误交给模型做有限修正；每次修正仍从头做 Schema、资源授权与预算检查。不可无依据地强制类型转换，也不能让模型通过改目标 ID 绕过权限。重复无进展或修正上限用尽，停止并请用户澄清。
- **追问**：模型连续两次只改变空格和随机时间戳，仍未填合法日期，怎么办？规范化参数与证据快照后判无进展，终止自动循环，不继续消耗调用预算。
- **来源**：[牛客“视源股份 CVTE 面经”用户自述](https://www.nowcoder.com/discuss/940354903409504256?sourceSSR=post)，页面显示 10-15，正文列出格式与参数类型追问；公司与场次未获官方核验。

### 2. Agent 某个节点异常后怎样及时回复用户？只靠 Redis 足够吗？

- **方向 / 难度**：Runtime 检查点、持久化恢复 / 难。
- **参考答案**：先用任务状态和总截止时间决定给用户的受控响应：正在恢复、需要补充信息、明确失败或写结果待对账，不能一直挂住 HTTP，也不能把未知结果说成成功。后台区分异常发生在调用前、已发送后还是结果落库前，保存节点版本、attempt、租约和副作用状态，从最后安全检查点继续。Redis 可以承载部分状态，但“用了 Redis”本身不保证持久化、正确状态迁移、重复消费去重或跨系统副作用可对账；要说明持久化配置、原子更新、扫描器与工具契约。
- **追问**：Worker 在写工具成功后、保存节点结果前宕机，接管者能直接再执行吗？不能；先按原业务操作键对账，确认成功则补本地事实，否则按下游契约决定下一步。
- **来源**：[牛客“CVTE 应用开发工程师一面”用户自述](https://www.nowcoder.com/feed/main/detail/56b7d880e1f74f70bb0a254564c4bec1?sourceSSR=post)，页面显示 10-25；公司与场次未获官方核验。

### 3. Watchdog 怎么判断 Agent 跑偏，怎样识别同一工具反复调用？

- **方向 / 难度**：Agent 循环检测、运行时预算 / 中高。
- **参考答案**：`tool_call_id` 标识一次调用实例，不能拿它是否相同来判断业务动作是否重复。按工具版本、规范化参数、任务阶段、资源/输入快照和错误类构造**进展指纹**，结合连续空结果、同类错误、状态未前进、总步数和剩余 deadline 判断。命中后先停止自动调用，再选择向用户澄清或受控替代路径；进展指纹不能替代写动作的幂等键。
- **追问**：同一个只读工具在不同任务阶段合法地查了相同 ID，会不会被误拦？把阶段与输入版本纳入判断，结合新证据或状态是否推进；不要只设一个全会话调用次数上限。
- **来源**：[牛客“快手客户端二面”用户自述](https://www.nowcoder.com/feed/main/detail/65f2e3b7e6d04eb89b570d255c60f7b9?sourceSSR=enterprise)，页面显示 11-28 编辑；作者说明是凭记忆记录项目追问，岗位与面试归属未获官方核验。

## 资料

- [Anthropic Handle Tool Calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)：工具错误回填与模型再次调用。
- [MCP Tools 规范（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)：协议错误、执行错误和服务端控制。
- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)、[RFC 9110 §10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)：429 与 `Retry-After`。
- [AWS Builders Library：Timeouts, retries and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter)、[Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)：重试层级、退避与幂等边界。
- [Resilience4j Retry](https://resilience4j.readme.io/docs/retry)、[OWASP LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)：重试器配置与权限约束。

以上技术资料检索日期均为 2026-12-01；表中错误码、状态和预算是课程的项目级设计，不是这些协议强制的统一字段。
