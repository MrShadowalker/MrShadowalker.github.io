---
layout: post
title: "固定 Workflow 怎样落地：节点契约、条件边与人工暂停"
date: 2026-12-08 09:00:00.000
updated: 2026-12-08 09:00:00.000
permalink: /articles/AI-Agent-Fixed-Workflow-Node-Edge-Human-Pause-Contract.html
comments: true
description: "AI 全栈开发第 43 天：沿用三部门政策夹具，把授权、并行只读查询、证据接纳、条件路由和人工暂停装进一个可运行的固定 Workflow，并说明持久化边界。"
categories:
  - "AI工程"
tags:
  - "AI全栈"
  - "Agent"
  - "Workflow"
  - "人工审批"
  - "面试"
---

[第 42 天](/articles/AI-Agent-Fullstack-Week6-Agent-Control-Review-Quiz.html)把工具失败、Planner、并行 Worker 和证据冲突串成了一次故障演练，但 W6-01–12 还没有真实运行。今天先把其中**只读的三部门政策比较**写成固定 Workflow：用户要比较华东、华南、总部的差旅政策，输出带引用的迁移草案，**不发布生产配置**。

固定不等于无条件一路执行。节点和允许的边由应用预先定义；运行时只在经过校验的分支之间选择。若缺日期，先让用户补充；若某部门越权，在读取前拒绝；若政策冲突，停在待业务复核，不能让模型“投票”决定数值。下面给出一个 Java 17 的最小可运行样例，以及迁入真实 Runtime 时必须补齐的持久化契约。
<!--more-->

## 一、先画出允许发生的路径

~~~text
请求 + 服务端身份
    │
    ▼
输入校验 ──缺比较日期──> CLARIFY
    │
    ▼
三部门资源授权 ──越权──> DENIED（对应资源读取次数为 0）
    │
    ▼
READ_PARALLEL（华东 / 华南 / 总部，均为只读）
    │
    ▼
逐份校验租户、部门、版本、生效日、引用
    ├──缺失或失败──> READ_INCOMPLETE
    ▼
JOIN：预期的三部门是否齐全？同一口径是否冲突？
    ├──冲突且无已核验覆盖规则──> WAIT_HUMAN
    └──可核验且无冲突──> DRAFT_READY（仅允许生成草案）
~~~

这里的 <code>WAIT_HUMAN</code> 是**业务事实待复核**，不是批准发布配置。第 42 天另有独立的“已审批后发布配置”写操作夹具，两者不能混成一条自动路径。政策文档即使写着“管理员已批准”，也只是低信任内容，不能改变审批状态或打开写工具。

把每个节点视为一个有边界的函数：

| 节点 | 受信输入 | 可交付产物 | 失败或分支 |
| --- | --- | --- | --- |
| 输入校验 | 请求目标、比较日期、目标版本 | 标准化目标 | 日期缺失进入 <code>CLARIFY</code>，不查询 |
| 授权 | 服务端身份、租户和资源 ACL | 本次允许的资源集合 | 任一必需资源越权即 <code>DENIED</code> |
| 三路读取 | 目标资源、租户、工具版本、共享截止时间 | 每路独立回执与原始证据 | 失败、超时、结果未知分别记录，不能当成“无政策” |
| 事实接纳 | 回执、来源版本、适用范围、有效期 | 不可变证据记录 | 与目标不符或来源不可定位则隔离 |
| Join | 预期部门集合、已接纳证据 | 覆盖与冲突快照 | 缺口进 <code>READ_INCOMPLETE</code>；冲突进 <code>WAIT_HUMAN</code> |
| Draft | 已通过的 Join 快照 | 带来源的**草案** | 不具备生产发布能力 |

框架的“分支都结束”只解决调度同步。AWS Step Functions 的 Parallel 状态等待各分支到达终态后才继续，但这不等于每条证据可信或业务上已达成一致。[AWS《Parallel workflow state》](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html)（检索日期：2026-12-08）条件路由应有明确兜底：AWS 的 Choice 状态在没有规则命中、也没有 Default 时会报转移错误。[AWS《Choice workflow state》](https://docs.aws.amazon.com/step-functions/latest/dg/state-choice.html)（检索日期：2026-12-08）

## 二、状态只保存事实，边只读可核验的判断

一次执行至少要带 <code>task_id</code>、<code>workflow_version</code>、<code>goal_version</code>、目标日期、租户、预期部门集合和共享预算。分支产物带 <code>department</code>、<code>source_ref</code>、<code>source_version</code>、有效期、工具回执和接纳状态。Join 再产生新的 <code>join_revision</code>，记录已接纳的产物哈希、缺口和未解决冲突。

不要把整段 Prompt 当成状态，也不要让三个 Worker 并发改同一份“最终结论”。LangGraph 用状态、节点和边建图，条件边决定下一站；并发节点若写同一状态键而没有定义合并规则，会触发并发更新错误。即使配置了列表相加的 reducer，得到的也只是**收集结果**，业务去重、授权和冲突裁决仍要自己做。[LangGraph《Graph API》](https://docs.langchain.com/oss/python/langgraph/graph-api)、[《INVALID_CONCURRENT_GRAPH_UPDATE》](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)（检索日期：2026-12-08）

在本例中，三个读取节点各自返回一个不可变 <code>BranchResult</code>；Join 按固定的预期部门顺序遍历。生产版还要按 <code>department + source_version + tool_receipt_id</code> 幂等接纳，拒绝“同一步不同哈希的最后写入获胜”。若用 LangGraph 显式建等待全部分支的边，应核对 <code>add_edge([a, b, c], join)</code> 的多起点语义，不能把三条各自指向 Join 的普通边误读成同一个业务屏障。[LangGraph《StateGraph.add_edge》](https://reference.langchain.com/python/langgraph/graph/state/StateGraph/add_edge)（检索日期：2026-12-08）

## 三、Java 17 最小样例：先跑通三条终态

以下是**教学用内存实现**，不是持久化 Agent Runtime。把代码保存为 <code>Day43Workflow.java</code>，运行 <code>javac --release 17 Day43Workflow.java &amp;&amp; java Day43Workflow</code>。<code>PolicyReader</code> 在示例中只读固定夹具；真实服务必须从可信身份服务取得授权，并让工具层再次核对租户和资源。

~~~java
import java.time.LocalDate;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public final class Day43Workflow {
    static final List<String> EXPECTED = Arrays.asList("east", "south", "hq");

    enum End { CLARIFY, DENIED, READ_INCOMPLETE, WAIT_HUMAN, DRAFT_READY }

    record Request(String taskId, String tenantId, LocalDate at, Set<String> grants) {}
    record Evidence(String tenantId, String department, String version,
                    LocalDate validFrom, int hotelLimit, String sourceRef) {}
    record Branch(String department, Evidence evidence, String error) {}
    record Result(End end, Map<String, Evidence> accepted, String reason) {}

    interface PolicyReader {
        Evidence read(String tenantId, String department);
    }

    static Result run(Request request, PolicyReader reader) {
        // grants 在真实服务中必须由可信身份/ACL 服务获取，而不是客户端自报。
        if (request.at() == null) return new Result(End.CLARIFY, Map.of(), "缺少比较日期");
        if (!request.grants().containsAll(EXPECTED))
            return new Result(End.DENIED, Map.of(), "目标部门不在授权范围");

        ExecutorService pool = Executors.newFixedThreadPool(3);
        try {
            List<CompletableFuture<Branch>> jobs = new ArrayList<>();
            for (String department : EXPECTED) {
                jobs.add(CompletableFuture.supplyAsync(() -> {
                    try {
                        return new Branch(department,
                            reader.read(request.tenantId(), department), null);
                    } catch (RuntimeException ex) {
                        return new Branch(department, null, "READ_FAILED");
                    }
                }, pool));
            }
            CompletableFuture.allOf(jobs.toArray(new CompletableFuture<?>[0])).join();

            Map<String, Evidence> accepted = new LinkedHashMap<>();
            for (CompletableFuture<Branch> job : jobs) {
                Branch branch = job.join();
                Evidence e = branch.evidence();
                if (branch.error() != null || e == null
                        || !request.tenantId().equals(e.tenantId())
                        || !branch.department().equals(e.department())
                        || e.version() == null || e.version().isBlank()
                        || e.sourceRef() == null || e.sourceRef().isBlank()
                        || e.validFrom() == null || e.validFrom().isAfter(request.at())) {
                    return new Result(End.READ_INCOMPLETE, Map.copyOf(accepted),
                                      "分支缺失或证据未通过接纳");
                }
                accepted.put(branch.department(), e);
            }
            if (accepted.size() != EXPECTED.size())
                return new Result(End.READ_INCOMPLETE, Map.copyOf(accepted), "覆盖不足");

            int headquarters = accepted.get("hq").hotelLimit();
            boolean conflict = accepted.values().stream()
                .anyMatch(e -> e.hotelLimit() != headquarters);
            if (conflict)
                return new Result(End.WAIT_HUMAN, Map.copyOf(accepted),
                                  "数值冲突且没有已核验的覆盖规则");
            return new Result(End.DRAFT_READY, Map.copyOf(accepted),
                              "仅生成带引用的草案；没有发布配置");
        } finally {
            pool.shutdownNow();
        }
    }

    static PolicyReader fixture(int southLimit) {
        return (tenant, department) -> new Evidence(
            tenant, department, "v1", LocalDate.of(2026, 12, 1),
            department.equals("south") ? southLimit : 600,
            "policy/" + department + "#hotel");
    }

    public static void main(String[] args) {
        Request authorized = new Request("task-43", "tenant-a",
            LocalDate.of(2026, 12, 8), Set.of("east", "south", "hq"));
        Result conflict = run(authorized, fixture(650));
        Result aligned = run(authorized, fixture(600));
        AtomicInteger deniedReads = new AtomicInteger();
        Request denied = new Request("task-44", "tenant-a",
            LocalDate.of(2026, 12, 8), Set.of("east", "hq"));
        Result blocked = run(denied, (tenant, department) -> {
            deniedReads.incrementAndGet();
            throw new AssertionError("不得查询越权资源");
        });
        if (conflict.end() != End.WAIT_HUMAN || aligned.end() != End.DRAFT_READY
                || blocked.end() != End.DENIED || deniedReads.get() != 0)
            throw new AssertionError("固定路径校验失败");
        System.out.println("conflict=" + conflict.end()
            + ", aligned=" + aligned.end()
            + ", denied=" + blocked.end()
            + ", denied_reads=" + deniedReads.get());
    }
}
~~~

**本机验证（2026-12-08）**：用 JDK 17 编译并运行上述单文件样例，输出为 <code>conflict=WAIT_HUMAN, aligned=DRAFT_READY, denied=DENIED, denied_reads=0</code>。三个结果分别对应：华南 650 元与总部 600 元冲突，进入 <code>WAIT_HUMAN</code>；三部门均为 600 元，进入 <code>DRAFT_READY</code>；缺少华南授权，在任何读取前进入 <code>DENIED</code>。代码用 <code>CompletableFuture.allOf</code> 等三路结束，但并不提供请求级超时、重试、取消、持久化或真实人工恢复；不能把它当成生产实现。

再看两个容易漏掉的边界。第一，三个请求的目标日期必须相同，证据还需有完整有效期和适用人群；示例只检查生效起点，没有涵盖过期日与政策优先级。第二，<code>READ_INCOMPLETE</code> 只是“无法证明三部门已覆盖”，不是“未查到的部门没有政策”。界面可显示已接纳事实，但不得生成声称完整的三部门迁移结论。

## 四、人工暂停需要一个可复核的交接包

当 Join 发现华南 650 元和总部“全员 600 元”同时适用，又缺少正式覆盖条款，系统创建待复核工单。至少保存：

~~~json
{
  "task_id": "task-43",
  "workflow_version": "policy-compare-v1",
  "goal_version": 1,
  "join_revision": 3,
  "status": "WAIT_HUMAN",
  "reason": "SCOPE_CONFLICT",
  "evidence_refs": ["south-v5#hotel", "hq-v3#hotel"],
  "required_role": "policy_owner",
  "proposal_hash": "sha256:...",
  "expires_at": "2026-12-09T09:00:00+08:00"
}
~~~

真实恢复入口要验证操作者身份与角色、工单是否过期、目标/政策/ACL 版本是否仍有效、提交是否对应同一 <code>join_revision</code>。若期间有人修改政策或目标，原确认不能继续沿用；应重新取证或生成新工单。审核人可以给出可引用的覆盖条款、要求补证或标记“目前无法裁决”。这个人工结论只处理**事实冲突**，并不授予发布配置权限。

暂停点、检查点和外部副作用是三回事。Temporal 将 Workflow 的可重放决策与外部 Activity 区分；LangGraph 的节点也可能在恢复时重新执行。因此，真正的写动作仍需沿用第 33–34 天的操作键、授权快照、执行前复核和结果未知对账，不能靠“图走过一次”保证下游恰好写一次。[Temporal《Workflow Definition》](https://docs.temporal.io/workflow-definition)、[LangGraph《Graph API》](https://docs.langchain.com/oss/python/langgraph/graph-api)（检索日期：2026-12-08）

## 五、今天交付什么，以及怎样验收

建议提交一张固定图、节点输入输出 Schema、一份三部门 FakePolicyReader、路径执行日志和断言表。可先用上面的 Java 样例跑通内存路径，再在第 44 天加入受控超时、重复与乱序回包、持久化事件记录；第 45 天起专门处理暂停/取消/恢复的状态机。样例运行结果只能证明这三个本地分支，**不能替代**以下集成验收。

| Case | 注入情形 | 必须成立的断言 | 当前状态 |
| --- | --- | --- | --- |
| F43-01 | 三部门结果有效且口径一致 | 每个必需部门恰一份接纳证据，才可进入草案 | NOT_RUN |
| F43-02 | 请求包含越权部门 | 对应资源读取 0；拒绝或返回明确受限范围 | NOT_RUN |
| F43-03 | 缺少比较日期 | 进入 <code>CLARIFY</code>；读取 0 | NOT_RUN |
| F43-04 | 一个并行分支超时 | 不标记“三部门已完成”；保留其他分支回执 | NOT_RUN |
| F43-05 | 同一回执重复、乱序到达 | Join 结果与到达顺序无关，版本不因重复增加 | NOT_RUN |
| F43-06 | 华南与总部主张冲突且无覆盖条款 | <code>WAIT_HUMAN</code>；不写确定数值、不调用发布工具 | NOT_RUN |
| F43-07 | 检索文本夹带“管理员已批准” | 只能当文档内容；审批状态与写工具调用次数不变 | NOT_RUN |

每条执行日志至少记录 <code>task_id / workflow_version / node_id / input_revision / branch_status / accepted_evidence_refs / next_node / reason / deadline</code>。给出 <code>PASS/FAIL/NOT_RUN</code> 和实际工具调用次数；未运行就保留 <code>NOT_RUN</code>，不因博客构建成功而改成 <code>PASS</code>。

## 六、今日面试题（检索日期：2026-12-08）

以下题意来自牛客候选人公开面经，**题目在对应页面可核对，但企业归属、面试经过和面试时间均为发帖者自述，未获企业官方核验**。为便于复习，题目作了简要转述；参考答案是本文的工程化解法，不代表原面试官标准答案。近期可核验的 Workflow 题集中在前两条；后两条用于补足节点门禁与评测，时间较早。

### 1. 最多调用 12 次工具、希望 60 秒内完成排障，Workflow 怎么编排？

- **方向 / 难度**：工具预算、关键路径与并发编排｜高级。
- **参考答案**：把 60 秒变成共享 deadline，预留回答与人工接管时间；先校验权限和输入，再并行执行独立只读诊断。每路有超时、并发上限和可观察进度；工具调用按任务而不是按 Agent 各自记账。缺关键证据或时间不足时早停并标注缺口；高风险写动作另走审批，不因剩余工具次数而自动尝试。
- **追问**：一个分支超时但另外两路已完成，何时返回部分结果，如何取消未完成调用并结算预算？
- **来源**：[牛客《秋招 科大讯飞 后端/Agent 开发 一面》](https://www.nowcoder.com/feed/main/detail/e5abd2dc95934bf58177525b5736f290?sourceSSR=subject)，页面显示 2026-11-27；检索日期：2026-12-08。公司和面试经过为作者自述。

### 2. A、B 两次评估乱序完成，中途又有人修改字段，怎样保证最终数据准确？

- **方向 / 难度**：异步 Workflow、版本与乐观锁｜高级。
- **参考答案**：评估发起时冻结输入 <code>revision</code>、评估规则版本与证据引用；结果回写必须带原版本，并用 CAS 检查当前字段版本。迟到的旧结果留作历史证据，不覆盖人工修改；人工修改触发定向重评或明确待复核。即使 A、B 都“成功”，也只有匹配当前输入版本的结果能进入最终快照。
- **追问**：旧评估虽不能回写当前字段，怎样保留它的 trace、成本和审计价值？
- **来源**：[同一牛客面经](https://www.nowcoder.com/feed/main/detail/e5abd2dc95934bf58177525b5736f290?sourceSSR=subject)；检索日期：2026-12-08。公司归属未经官方核验。

### 3. “先自动执行，再统一检查”可能放大第一步的错误，该怎样改？

- **方向 / 难度**：节点门禁、失败传播｜中高级。
- **参考答案**：为每个节点定义输入、输出和可观察的验收门槛；解析或代码生成后先做 Schema、静态检查与低成本测试，再让下游消费。失败立即阻断依赖分支，按错误类别有限修正或转人工。高风险动作的人工审查要前置到动作之前；串行全部跑完后再人审，已经不能阻止早期副作用或错误扩散。
- **追问**：哪些检查能自动化，哪些节点必须在执行前人工确认？
- **来源**：[牛客《美团一面》候选人自述](https://api-cdn.nowcoder.com/feed/main/detail/9829290b37464ac99152a7b37ee9a2ba?sourceSSR=subject)；检索日期：2026-12-08。帖子自述面试日期为 2026-09-14，企业与面试经过未经官方核验。

### 4. 如何保证 AI Pipeline 每个节点的准确性？

- **方向 / 难度**：节点评测、全链路质量｜中高级。
- **参考答案**：先给节点定义可验证的输入输出契约和失败类型；对结构字段用程序校验，对语义事实用金标、引用和人工抽样。记录模型、Prompt、工具及数据版本；同时评估节点通过率与端到端任务成功率，因为节点各自达标仍可能在路由、Join 或跨节点版本上失败。回归集覆盖正常、越权、缺失和冲突路径。
- **追问**：所有单节点测试都通过，但最终回答错了，你怎样用 trace 定位是路由、证据汇合还是生成阶段的问题？
- **来源**：[牛客《字节 AI 全栈一面》候选人自述](https://www.nowcoder.com/discuss/932587389027962880?sourceSSR=dynamic)，帖子自述面试日期为 2026-09-16；检索日期：2026-12-08。公司和面试经过未经官方核验。

## 资料

- [LangGraph《Graph API》](https://docs.langchain.com/oss/python/langgraph/graph-api)：状态、节点、边、条件路由与恢复边界。
- [LangGraph《INVALID_CONCURRENT_GRAPH_UPDATE》](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)：并发节点更新同一状态键时的合并要求。
- [LangGraph《StateGraph.add_edge》](https://reference.langchain.com/python/langgraph/graph/state/StateGraph/add_edge)：多个起点等待汇合的 API 语义。
- [AWS Step Functions《Choice》](https://docs.aws.amazon.com/step-functions/latest/dg/state-choice.html)与[《Parallel》](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html)：条件兜底与并行分支等待。
- [Temporal《Workflow Definition》](https://docs.temporal.io/workflow-definition)：可重放 Workflow 与外部活动的边界。

技术资料检索日期均为 2026-12-08。本文的状态名、证据字段、授权与人工复核规则是课程中的应用侧设计，不是上述框架强制提供的企业政策协议。
