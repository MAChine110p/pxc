---
title: 如何用 Harbor 在真实任务上测试智能体
layout: study-note
permalink: /blog/study-notes/agents-8ae0be9a05/
course: Harbor
topic: 智能体与软件工程
source_url: https://www.youtube.com/watch?v=kRJjSOYqW0I
---

改了提示词、工具、技能或 Agent 的运行框架（harness），怎么知道体验真的变好了？先把同一批任务、初始数据和验收规则固定下来，再让新旧版本分别在独立沙盒中执行。**验收器给出结果是否达标的证据，轨迹解释它是怎么做到的，以及花了多少步。**

![](/pxc/assets/study-notes/18eafaf6b47d0d13.webp)
## 一、Harbor 一次评估里有什么

**[00:12–07:49](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=12s)** · Harbor 在宿主机运行，负责创建任务环境、调用选定的 Agent、执行验证和收集结果。将一次评估拆开看，有六个基本对象。

| 对象                          | 作用                                     |
| --------------------------- | -------------------------------------- |
| Task（任务）                    | 把用户指令、初始环境和验收规则放在一起。                   |
| Dataset（数据集）                | 一组任务，可覆盖不同能力和使用场景。                     |
| Trial（单次试验）                 | 一套 Agent 配置对一道任务做一次独立尝试。每次从该任务的初始状态启动。 |
| Verifier / Reward（验证器 / 奖励） | Agent 运行结束后检查产物或环境状态，输出作者定义的数值评分。      |
| Oracle（参考解）                 | 用已知可行的脚本代替 Agent，检查数据、环境和验收标准能否跑通。     |
| Job（评估作业）                   | 批量调度任务与试验，汇总分数、日志和可用的轨迹。               |

试验的顺序是 **启动新沙盒 → 注入初始数据并交给 Agent 指令 → 执行任务 → 检查结果 → 收集评分和轨迹**。初始数据可以是 SQLite 文件，也可以是固定提交上的 Git 仓库。ATIF（Agent Trajectory Interchange Format）是 Harbor 用来记录 Agent 步骤的 JSON 格式。奖励是验收结果，ATIF 记录可用于定位失败或分析工具选择。

### 一个常见的 Linux 任务目录

下面的文件名与奖励路径依据 Harbor 官方文档补充。

```text
fix-migration/
├── instruction.md           # 给 Agent 的任务说明
├── task.toml                # 超时、资源等任务配置
├── environment/
│   └── Dockerfile          # 依赖、初始数据与工作目录
├── solution/
│   └── solve.sh             # 可选的参考解
└── tests/
    └── test.sh              # 验证器入口
```

讲座演示把奖励写入 `/logs/verifier/reward.txt`。当前文档也支持用 `/logs/verifier/reward.json` 保存带名称的多项数值评分。典型配置下，Harbor 在 Agent 完成后才放入测试文件。 [Harbor 任务格式](https://github.com/harbor-framework/harbor/blob/main/docs-mintlify/tasks/overview.mdx) · [验证器文档](https://github.com/harbor-framework/harbor/blob/main/docs-mintlify/tasks/verifier.mdx)

## 二、用数据库迁移理解黑盒验收

**[07:49–14:19](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=469s)** · 讲座假设有一条失败的数据库迁移。环境预置源码、迁移脚本和能复现失败的数据。Agent 收到修复要求，修改代码后退出。验证器接手并执行向前迁移，检查退出码、表结构、目标列和索引。

| 情形 | 判定 |
|---|---|
| Agent 声称已修好，迁移仍报错 | 失败。 |
| 迁移返回 0，预期列或索引缺失 | 失败。 |
| Agent 换了一种实现，迁移完成且结构符合要求 | 通过。 |
| Oracle 执行了已知修复却失败 | 优先排查环境、种子数据、参考脚本与验证器。 |

这种验证方式类似集成测试。只要对外效果满足验收条件，团队就可以更换工具或重构技能。**补充检查**：在开发任务时也跑一遍未修复的初始状态，确认验证器能拒绝它。参考解通过与初始状态失败分别检查了两种常见的判分错误。

## 三、独立试验、并行和 pass@k

**[14:19–17:26](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=859s)** · 讲座用四道任务、两套 Agent、每种组合三次尝试来展示结果矩阵，一共是 24 个 trial。每个 trial 拿到单独的环境，同一任务的三次尝试从相同初态出发。独立沙盒可以并行启动。讲师提到团队在 Daytona 上用约 200 个并发 worker，这是他们的运行配置。

`pass@k` 问的是，给一道任务 (k) 次尝试，至少成功一次了吗？设 (r_{ij}in{0,1}) 是第 (i) 道任务第 (j) 次的结果，所有 (N) 道任务均有 (k) 个已完成且可判分的 trial，则讲座中这张结果表对应的统计口径为

$$
mathrm{pass@}k=rac{1}{N}sum_{i=1}^{N}max_{1le jle k}r_{ij}.
$$

整理者举例。三道任务的三次结果分别是 `[1, 0, 0]`、`[1, 1, 1]`、`[0, 0, 0]`，则 **pass@3 = 2/3**，所有 trial 的通过比例是 **4/9**。前者衡量允许重试时能覆盖多少任务，后者反映这九次尝试整体有多稳定。沙盒启动失败、评分文件缺失等异常应单独记录，汇总时注明有效试验数。

## 四、Phoenix 怎么接入，以及团队到底在测什么

**[17:26–20:37](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=1046s)** · Harbor 负责执行和评分。接入 Phoenix 后，可以保存数据集版本，在实验视图里比较试验结果，并点进一条轨迹查看模型与工具调用。Phoenix 插件会把 Harbor job 按解析后的 Agent 配置写成实验，把 trial 写成实验运行记录，把奖励写成评估指标。ATIF 可以转换为遵循 OpenInference 语义约定的 OpenTelemetry trace。Phoenix 是可选的分析界面。 [Arize Phoenix 集成文档](https://github.com/Arize-ai/phoenix/blob/main/.agents/skills/phoenix-harbor/SKILL.md)

**[20:37–33:21](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=1237s)** · Phoenix 同时也是团队要测试的产品。团队把 Phoenix 单节点服务、预填充的 SQLite 数据、API 和 Agent 所需的入口放进可重建环境。每次试验选定一种入口。

| 入口 | Agent 怎样接触产品 |
|---|---|
| 编码 Agent + CLI | 执行 Phoenix 命令，经 REST 或 GraphQL 访问产品。 |
| 编码 Agent + MCP | 调用 Phoenix MCP Server 暴露的工具。 |
| Phoenix 服务端 Agent | 通过自己的 harness 使用 MCP 等能力，同时具备 Bash 模拟器。 |

例如，任务可以要求从最近一周的 trace 找出指定的 LLM 调用并加入数据集。验证器通过 API 或直接查询 SQLite，检查是否写入了预期记录。这种验收可以覆盖多种 Agent 入口。

答疑里，讲师区分了**调度位置**和**服务位置**。Harbor 可从笔记本或 CI runner 发起运行，任务环境可在本地 Docker 或远程沙盒启动。Phoenix 单节点容易打包，分布式产品还要解决多服务启动和数据依赖。讲师讨论了稳定的数据接口和多容器等方向。团队通常使用清理后的真实数据子集，多个任务可以复用同一份初始 SQLite 数据。

## 五、SQL 案例怎么做对照实验

**[33:21–38:31](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=2001s)** · 用户问的是聚合问题，例如「总成本最高的三个模型及其成本」。已有 GraphQL 或 REST 入口无法直接返回部分聚合结果，Agent 有时会分页取回记录再自行计算。团队加了只读 SQL 工具，但 Agent 仍会选原来的路径，于是在提示词里为计数、分组等聚合请求明确了 SQL 优先的规则。

1. **构建题集。** 使用团队开发过程中积累的 SQLite 数据，覆盖 trace、span、dataset 等对象。让 Claude 起草聚合题、非聚合题和参考解，讲师抽查，再用 Oracle 跑通评分。
2. **固定比较条件。** 两组沿用同一模型配置和评估任务，改变工具选择提示。两组都能使用 SQL。
3. **记录因变量。** 用任务对应的答案或系统状态评分衡量正确性，再读工具调用数、SQL 和 GraphQL 调用数、Agent 轮数等指标。对于 Oracle 生成的参考答案，也要核对查询是否准确表达题意。

**[38:31–44:15](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=2311s)** · 例如「成本最高的三个模型」这道题，可以依据固定数据上的 Oracle 查询得到预期结果，再核对输出中的模型和成本。任务作者决定什么输出算正确，也可以按任务分别用 SQL、REST 或 LLM judge 做验证。选择 SQL 的频次能回答工具使用问题，答案评分能回答是否正确。

**[44:15–48:53](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=2655s)** · 演示的汇总结果是 GraphQL 调用减少、SQL 调用增加，平均工具调用和轮数下降，展示的任务评分维持通过。在「成本最高的三个模型」这个单题里，工具数、轮数和 SQL 调用数却都下降了。另一条轨迹则显示旧版本经 Bash 模拟器间接走 GraphQL，新版本直接执行 SQL。演示中的自然语言筛选没有按预期工作，讲师改用已知正确的结构化查询继续定位。

> **这组实验支持什么**
> 在演示用的数据和配置上，提示词调整让 Agent 用更少步骤完成任务，并维持了原有的正确性评分。讲师认为数据量变大后，分页开销的差异可能更明显。演示使用的是较小的数据样本，大数据量下的收益还需要实测。

## 六、技能回归与评估边界

**[48:53–51:43](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=2933s)** · 团队先给关键技能覆盖常见正常流程，再在不同模型和提供商上检查。若两个 skill 的描述相似，Agent 可能选错。可以用两种粒度测试。

| 想确认的事 | 看什么 |
|---|---|
| 用户能否完成任务 | 运行完整流程，检查最终产物或副作用。 |
| 指定 skill 是否在合适的问题下触发 | 给短输入，查轨迹里的触发记录。技能改名或路由重构时，断言也需要维护。 |

**[51:43–56:01](https://www.youtube.com/watch?v=kRJjSOYqW0I&t=3103s)** · Phoenix 的生产链路由用户应用经 OTLP 发送 trace。课程的评估从已有数据的 SQLite 开始，覆盖的是 **Agent + 产品接口 + 已入库数据** 上的工作流。客户应用如何产生 trace、OTLP 接入如何工作，属于这批任务的上游。样本需要保留目标问题依赖的实际数据形态，否则 Agent 在沙盒里遇不到相应问题。

## 七、复习题

1. **Agent 回复「迁移已修好」，验证器至少要做哪两类检查？** 执行迁移，并检查实际留下的目标列、索引等状态。
2. **两个版本的奖励相同，怎么判断提示词修改有没有价值？** 对照工具调用、轮数、耗时或成本，再用同一任务的轨迹解释差异。
3. **同一道题三次只通过一次，pass@3 和 trial 通过比例各是多少？** 该任务的 pass@3 为 1，trial 通过比例为 1/3。

## 来源

- [AI Engineer 英文原版 · Xander Song](https://www.youtube.com/watch?v=kRJjSOYqW0I)
- [AI Engineer 讲座页与官方转写](https://github-main-preview.ai.engineer/talks/kRJjSOYqW0I-test-your-agents-on-real-tasks-harbor)
- [B 站双语原声分 P](https://www.bilibili.com/video/BV1Drxc6WEcj/?p=1) · [原剪藏对应的中文配音分 P](https://www.bilibili.com/video/BV1Drxc6WEcj/?p=2)
- [Harbor 任务格式](https://github.com/harbor-framework/harbor/blob/main/docs-mintlify/tasks/overview.mdx) · [Oracle 参考解](https://github.com/harbor-framework/harbor/blob/main/docs-mintlify/tasks/solution.mdx) · [Arize Phoenix 集成](https://github.com/Arize-ai/phoenix/blob/main/.agents/skills/phoenix-harbor/SKILL.md)
