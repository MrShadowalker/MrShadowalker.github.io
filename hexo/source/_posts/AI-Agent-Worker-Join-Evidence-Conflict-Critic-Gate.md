---
layout: post
title: "多个 Worker 查到不同答案怎么办：证据归并、冲突分级与 Critic 验收"
date: 2026-12-06 09:00:00.000
updated: 2026-12-06 09:00:00.000
permalink: /articles/AI-Agent-Worker-Join-Evidence-Conflict-Critic-Gate.html
comments: true
description: "AI 全栈开发第 41 天：让并行 Worker 交付不可变证据，由 Join 节点检查范围、版本和冲突，再用确定性门槛与 Critic 决定补证、停机或发布结论。"
categories:
  - "AI工程"
tags:
  - "AI全栈"
  - "Agent"
  - "Workflow"
  - "Worker"
  - "Critic"
  - "面试"
---

[第 40 天](/articles/AI-Agent-Planner-Executor-Plan-DAG-Replanning-Contract.html)把 Planner 草稿校验成可执行 DAG，并让 Executor 只派发依赖已完成的步骤。今天接着处理另一半：华东、华南、总部三个只读 Worker 都返回了结果，能否立刻让模型写“差旅政策迁移草案”？

假设华南 Worker 找到“华南住宿上限 650 元”，总部 Worker 找到“全员住宿上限 600 元”，两份材料都在有效期内。**并行返回两条记录，不等于我们已经知道哪条适用于华南员工。**如果没有可核验的例外或优先级规则，就应保留冲突，不能让“裁决 Agent”凭语气选一个。本文设计一个 Join → 校验 → 补证/停机的应用侧契约；字段、伪代码与练习断言是课程设计，尚未在本仓库实现。
<!--more-->

## 一、Worker 交付不可变产物，Join 不接收自由文本覆盖

三个 Worker 可以并行读取，但每个 Worker 只能交付一个带来源的结构化 `WorkerArtifact`，不能直接改同一份最终报告。它至少包含任务与计划版本、步骤 ID、工具回执、资源版本、适用范围、有效期、抽取出的主张和原文定位。回执成功也不等于证据可用；还要经过第 37 天的工具结果接纳、脱敏和权限校验。

~~~java
record EvidenceClaim(String field, String value, String scope,
                     String validFrom, String validUntil,
                     String sourceRef, String sourceVersion) {}
record WorkerArtifact(String taskId, long planVersion, String stepId,
                      String toolReceiptId, String artifactHash,
                      List<EvidenceClaim> claims) {}
record JoinSnapshot(String taskId, long planVersion, long joinRevision,
                    List<String> acceptedArtifactHashes,
                    List<String> unresolvedConflictIds) {}
~~~

`sourceRef` 应能定位到文档段落或结构化记录；`artifactHash` 用于判断产物是否被悄悄改写，**不能代替**来源可信度、资源授权或文档版本校验。服务端追加 `artifact.accepted` 事件，再按固定顺序归并；旧计划的迟到结果先通过活动版本和证据时效复核，不能直接进入新快照。所有版本和 ACL 都由服务端核验，不能由 Worker 在文本里自报。

LangGraph 的 orchestrator-worker 示例会用 `Send` 动态派发 Worker，并以 reducer 把完成的章节汇入共享状态，最后交给 synthesizer；示例中的列表合并只是收集结果，**没有自动判定企业政策冲突**。[LangGraph《Workflows and agents》](https://docs.langchain.com/oss/python/langgraph/workflows-agents)（检索日期：2026-12-06）OpenAI Agents SDK 也展示 manager 把专家 Agent 当工具使用，保留最终回答控制权；这给了汇总位置，但业务验收规则仍由应用定义。[OpenAI Agents SDK《Agent orchestration》](https://openai.github.io/openai-agents-python/multi_agent/)（检索日期：2026-12-06）

## 二、先按范围和时间归一，再判断是否真冲突

Join 不能把“不同 Worker 的字符串不一样”直接等同于事实矛盾。先把每条主张映射到用户真正询问的主体、字段和日期，再保留来源元数据：

| 华南员工 2026-12-06 的住宿上限 | Worker 证据 | 归并结果 |
| --- | --- | --- |
| 华南政策 v5：650 元，适用于华南员工，自 12 月 1 日生效 | `south-v5#hotel` | 候选主张 A |
| 总部政策 v3：600 元，声称适用于全员，自 7 月 1 日生效 | `hq-v3#hotel` | 候选主张 B |
| 是否有“地区政策优先”或“总部统一上限”条款？ | 尚未取得 | **冲突未决**，不输出 650 或 600 作为确定结论 |

归并时至少区分四种情形：

1. **等价**：同范围、同时间、同值且来源一致或相互独立，可去重并保留全部引用。
2. **互补**：一份说明住宿上限，另一份说明报销流程；合并字段，但不能把缺失的适用范围脑补出来。
3. **口径不同**：日期、地区、员工类型、币种、含税口径或文档版本不同；先展开适用条件，不把旧版与新版混成同一结论。
4. **真冲突或无法判定**：同一目标范围内有不同值，且没有已登记、可引用的优先级规则；标记 `CONFLICT`，补查正式政策条款或请求业务负责人裁决。

如果总部 v3 明文写了“各地区已发布的专门政策优先”，且该条款已验收，那么规则可以把华南 v5 解释为例外；否则不能默认“更具体的文件一定优先”或“更新日期晚的一定优先”。企业的权威来源与覆盖规则应放在版本化配置里，并能回指具体条款。

Anthropic 介绍其多 Agent Research 系统时，描述了主 Agent 汇总子 Agent 的发现、必要时补充研究，并通过引用 Agent 定位引文；其评测也关注事实、引用、完整性与来源质量。这是研究场景的实践参考，**不是**差旅政策的裁决规范。[Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/research/multi-agent-research-system)（检索日期：2026-12-06）

## 三、Join 需要决定“齐了没有”和“能说多少”

`joinRevision` 是一次归并快照。每个预期 Worker 的终态应明确为 `ACCEPTED`、`FAILED`、`WAIT_USER` 或 `UNKNOWN`；不能因为某条结果尚未返回，就把缺口解释为“没有政策”。到截止时间时，Join 可以输出**带范围声明的部分结果**，例如只描述华东与总部的已验收差异，同时明确“华南未核验”，但不能把它包装成三部门完整比较。

~~~text
acceptAndJoin(task, plan, artifact):
  校验 taskId / planVersion / stepId / 工具回执 / ACL / 来源版本
  若 step 已接纳相同 artifactHash：返回原接纳事件（幂等）
  若 step 已接纳不同 hash：登记冲突，拒绝静默覆盖
  追加 artifact.accepted 事件；CAS 增加 joinRevision
  从不可变产物重建按目标范围归一的主张集合
  为每个必需字段输出 ACCEPTED / MISSING / CONFLICT / STALE
  生成 JoinSnapshot，不直接生成最终业务结论
~~~

关键不是让 reducer “最后写入获胜”，而是让重复投递、迟到回填和不同 Worker 的覆盖都可解释。跨计划版本的写入仍沿用第 33–34 天的业务动作账本与审批契约；本例三个政策查询都是只读。若 Worker 在代码任务中会改文件，应给独立工作区和基线提交哈希，由单一合并者检查补丁、解决冲突并重跑测试；这与只读证据的归并是不同的副作用边界。

## 四、Critic 先过硬规则，再评估语义质量

“Critic 给通过”不能作为真实性证明。先用确定性门槛检查：

| 门槛 | 失败时动作 |
| --- | --- |
| 必需主体、字段和日期覆盖 | `NEED_EVIDENCE`，列出缺失槽位 |
| 每条结论都有可访问的来源引用和资源版本 | 拒绝无引用结论；越权来源直接隔离 |
| 数值、单位、时间和适用范围可复核 | 口径不明则补查，明确矛盾则 `CONFLICT` |
| 来源版本未过期、目标未被用户修改 | 重新验收或进入第 40 天的有界重规划 |
| 预算与 deadline 未越界 | `STOP_PARTIAL` 或 `WAIT_USER`，保留已核验事实 |

只有这些门槛过了，才让可选的 LLM Critic 检查“迁移草案是否遗漏关键影响、解释是否清楚、引用与句子是否对应”等语义质量。Critic 输出 `PASS`、`NEED_EVIDENCE`、`REVISE_TEXT` 或 `ESCALATE`，同时给出具体字段、证据 ID 与理由；`REVISE_TEXT` 只改表达，不能改事实值。若缺口可定位，Planner 可以生成最小的补证步骤，再过 Day40 的 DAG、工具、权限和预算校验。若证据真冲突且无法通过权威条款解决，交业务负责人或向用户说明不确定，不让模型自己投票。

Anthropic 的 evaluator-optimizer 模式以明确评价标准和可衡量的改进为前提，复杂循环会增加成本；这里的确定性校验、最多补证次数、共享 deadline 与费用上限是应用侧设计。[Anthropic《Building effective agents》](https://www.anthropic.com/research/building-effective-agents)（检索日期：2026-12-06）该文发布于 2024 年，官网提示工具生态已有变化，因此只引用其架构原则。

## 五、今天的练习：让汇总端拒绝“看起来都对”

用 FakeWorker 生成三份固定政策产物，FakeJoin 按上述规则输出快照；无需付费模型。练习目标是提交 `worker_artifacts`、`join_events`、`conflicts` 三类最小记录及一页决策日志。下列断言是**待实现的验收条件，当前均为 `NOT_RUN`**：

| Case | 注入情形 | 必须成立 |
| --- | --- | --- |
| J41-01 | 三个 Worker 乱序返回，内容一致 | 归并结果与返回顺序无关；每条结论保留来源 |
| J41-02 | 同一步相同产物重复投递 | 只接纳一次；`joinRevision` 不因重复增加 |
| J41-03 | 同一步出现不同 `artifactHash` | 登记异常；不以最后写入覆盖前一产物 |
| J41-04 | 华南 v5 与总部 v3 对同一日期给出不同上限 | 无明确优先级条款时为 `CONFLICT`，最终稿不写确定数值 |
| J41-05 | 总部返回超时，华东与华南有效 | 返回标注范围的 `STOP_PARTIAL`，不声称三部门比较完成 |
| J41-06 | 旧计划 Worker 结果晚于新计划完成 | 复核活动版本、目标和新鲜度；不能污染新快照 |
| J41-07 | Critic 连续建议重查同一材料且无新证据 | 共享补证预算耗尽后停机，不无限循环 |
| J41-08 | 文件修改型 Worker 的两个补丁基线不同 | 合并前拒绝静默覆盖，重新验收接口与集成测试 |

第 42 天是第六周复盘与小测。届时把 Day 36–41 的失败恢复、结果回填、ReAct、Planner 和 Join 串成一条可解释的任务轨迹。

## 六、今日面试题（检索日期：2026-12-06）

题目取自牛客用户公开面经，**题目文字可在所列页面核对，但公司归属与面试经过均为发帖者自述，未经企业官方确认**。参考答案是本课程的工程化解法，不代表面试官标准答案；页面上的“已编辑”也不等于初次发布时间。

### 1. Multi-Agent 架构下，多 Worker 怎么协调工作？

- **方向 / 难度**：并发编排、数据一致性｜高级。
- **参考答案**：先明确每个任务包的 owner、输入基线、输出 Schema、权限与预算。只读 Worker 各自交付不可变证据；有写入的 Worker 用隔离工作区或资源锁，提交前做版本/CAS 检查。Join 只接纳符合当前计划版本的产物，检测缺失、重复、迟到与冲突；不能靠共享文档的“最后写入获胜”完成协调。
- **追问**：两个 Worker 修改同一配置字段且各自局部测试通过，合并者怎么防止语义冲突？
- **来源**：[牛客《上海某中厂 Agent 开发一面凉经》第 3 题](https://www.nowcoder.com/feed/main/detail/0fabdc17ea3e43e881d516745c148327?sourceSSR=post)；检索日期：2026-12-06。页面显示 11 月 10 日已编辑；公司未具名，面试经过为作者自述。

### 2. 两个分析 Agent 的结论和证据链各有道理且相互冲突，裁决 Agent 如何判定？

- **方向 / 难度**：证据归并、冲突裁决｜高级。
- **参考答案**：先核对是否真在比较同一主体、字段、有效期与口径；分别保留原始来源、版本、引用和假设。若权威来源及优先级规则能明确覆盖关系，用规则裁决并记录依据；若仍相互矛盾，安排最小的定向补证或人工裁决。不能因为某个模型说得更自信、两个 Agent 票数更多，就写成确定事实。
- **追问**：新政策只覆盖一部分人员，旧快照内容更全；哪条结论可复用，哪条必须重新取证？
- **来源**：[牛客《9.20 汇川技术数字化全栈工程师一面》第 5 题追问](https://api-cdn.nowcoder.com/feed/main/detail/28032c48a90c4f69827704deb3fae34c?sourceSSR=users)；检索日期：2026-12-06。面试日期为作者自述，页面只显示相对编辑时间，初次发帖日期未核验。

### 3. 交接摘要与实际代码状态冲突，系统如何处理？

- **方向 / 难度**：Agent Handoff、状态真实性｜中高级。
- **参考答案**：摘要只是索引，真实仓库提交、文件哈希、diff 和测试回执才是可核验基线。下一个 Agent 应先比对 checkpoint 与当前代码，发现冲突就暂停写入，记录差异、重读受影响文件并更新交接事件。不能基于过期摘要继续修改，也不能让迟到补丁直接覆盖当前工作区。
- **追问**：上游 Worker 在交接后才送来补丁，怎样判断它能否进入当前版本？
- **来源**：[牛客《快手二面》第 4 题](https://www.nowcoder.com/feed/main/detail/2e044b336930429a9667909a27026382?sourceSSR=dynamic)；检索日期：2026-12-06。页面显示 10 月 12 日，企业与面试经过为作者自述。

### 4. 两条 Agent 轨迹最终测试都通过，怎样比较质量并避免主观评分？

- **方向 / 难度**：Agent 评测、Critic Rubric｜中高级。
- **参考答案**：先固定任务成功、事实证据、权限合规、无重复写入等硬门槛，再比较调用次数、延迟、成本、可复现性与失败恢复质量。Rubric 明确每档可观察条件；对 LLM 评分做盲评、样本顺序扰动与人工校准，不能只用“看起来合理”打分。两条轨迹都通过测试，也可能有一条引用不完整或调用预算超标。
- **追问**：一条轨迹多调用十次工具，但修复了真实的证据缺口；如何避免单纯按调用少判优？
- **来源**：[牛客《快手二面》第 6 题](https://www.nowcoder.com/feed/main/detail/2e044b336930429a9667909a27026382?sourceSSR=dynamic)；检索日期：2026-12-06。页面显示 10 月 12 日，企业与面试经过为作者自述。

## 资料

- [LangGraph《Workflows and agents》](https://docs.langchain.com/oss/python/langgraph/workflows-agents)：动态派发、reducer 汇集与 evaluator-optimizer 示例。
- [OpenAI Agents SDK《Agent orchestration》](https://openai.github.io/openai-agents-python/multi_agent/)：manager 与专家 Agent 的编排方式。
- [Anthropic《How we built our multi-agent research system》](https://www.anthropic.com/research/multi-agent-research-system)：多 Agent 汇总、补研、引用与评测的工程经验。
- [Anthropic《Building effective agents》](https://www.anthropic.com/research/building-effective-agents)：orchestrator-workers 与 evaluator-optimizer 的适用边界。

以上技术资料检索日期均为 2026-12-06；本文的 Join 字段、冲突分级、状态和 Critic 门槛是应用侧课程设计，不是这些框架的统一协议。
