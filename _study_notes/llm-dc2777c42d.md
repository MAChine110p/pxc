---
title: Stanford CS336 第 16 讲｜后训练：可验证奖励强化学习（RLVR）
layout: study-note
permalink: /blog/study-notes/llm-dc2777c42d/
course: Stanford CS336 · 从零构建大语言模型
topic: 大语言模型
source_url: https://www.bilibili.com/video/BV11LEA6eEuj/?p=16
---

2026 年春季 · Tatsunori Hashimoto。时间戳沿用 B 站中配 P16 的本地剪藏，覆盖 **00:04–58:53**。[^course]

这讲从奖励信号出发。RLHF 可以用人类偏好塑造模型的回答，但不断优化一个学出来的奖励模型，容易把它的误差一并放大。对于数学、代码等任务，可以用答案检查器或测试结果提供奖励。接下来的问题是，如何从这些反馈得到策略梯度，以及如何知道模型学会的是任务本身。

## 一、从 RLHF 到 RLVR

**00:04–02:59** · RLHF 通常先用人类偏好训练奖励模型，然后优化策略。策略逐渐离开原先收集偏好数据时的分布后，奖励模型可能给一些人类并不喜欢的回答打高分。此时训练奖励仍会上升，实际质量却可能下降，这就是奖励过度优化。

| 反馈来源 | 典型任务 | 奖励可能在哪里失真 |
| --- | --- | --- |
| 人类偏好或学到的奖励模型 | 指令遵循、写作风格 | 训练分布之外，奖励模型的评分和人类偏好脱节 |
| 最终答案核验 | 数学题、竞赛编程 | 数学表达等价却被拒绝，或者答案可碰巧猜中 |
| 环境反馈 | 围棋胜负、代码测试 | 围棋胜负规则明确。软件任务的测试覆盖和环境隔离决定了分数能代表多少真实能力 |

AlphaGo 的类比在于，围棋胜负可以根据规则确定，模型可以反复生成对局并拿到明确反馈。RLVR 希望利用这一性质，但数学答案和软件环境的验证往往比围棋胜负复杂。

## 二、REINFORCE、PPO 与 DPO

### 2.1 策略梯度是带权重的对数似然

**02:59–04:55** · 固定一道题 $$x$$，模型按策略 $$\pi_\theta$$ 生成完整回答 $$y=(y_1,\ldots,y_T)$$，检查器给出标量奖励 $$R(x,y)$$。将题目视为上下文、整条回答视为一次动作时，有

$$
\begin{aligned}
J_x(\theta) &= \sum_y \pi_\theta(y\mid x)R(x,y),\\
\nabla_\theta J_x(\theta)
&= \sum_y \pi_\theta(y\mid x)R(x,y)\nabla_\theta\log\pi_\theta(y\mid x)\\
&= \mathbb E_{y\sim\pi_\theta}
\left[R(x,y)\sum_{t=1}^{T}\nabla_\theta\log\pi_\theta(y_t\mid x,y_{<t})\right].
\end{aligned}
$$

第二行用了 $$\nabla\pi=\pi\nabla\log\pi$$。最后一行把整条回答的对数概率拆成各 token 的对数概率。实现时最小化负号版本的损失。若把奖励减去基线得到优势 $$A$$，正优势会推动所采样回答的概率上升，负优势会推动其下降。

### 2.2 PPO 如何复用旧回答

**04:55–09:43** · PPO 用 $$\pi_{\rm old}$$ 采样一批 rollout，然后对这批数据做若干步更新。令 $$s_t=(x,y_{<t})$$，定义概率比 $$\rho_t(\theta)=\pi_\theta(y_t\mid s_t)/\pi_{\rm old}(y_t\mid s_t)$$。用于更新策略的裁剪项是

$$
\min\left(
\rho_t\widehat A_t,\;
\operatorname{clip}(\rho_t,1-\epsilon,1+\epsilon)\widehat A_t
\right).
$$

正优势时，$$\rho_t>1+\epsilon$$ 后该项停止奖励继续提高概率。负优势时，$$\rho_t<1-\epsilon$$ 后该项停止奖励继续压低概率。裁剪约束的是目标项，更新后的概率比仍可能超出这个区间。

PPO 通常学习价值函数 $$V_\phi(s_t)$$，再用它估计各 token 的优势。GAE 用 TD 残差 $$\delta_t=r_t+\gamma V_\phi(s_{t+1})-V_\phi(s_t)$$，将后续残差按 $$(\gamma\lambda)^k$$ 加权。若 $$\gamma=\lambda=1$$ 且终点价值为零，残差求和会消去中间的价值项，得到剩余奖励总和减去 $$V_\phi(s_t)$$。如果只有终点奖励，多个 token 会共享同一个终点回报，价值基线仍可随前缀变化。

实现同时涉及采样缓冲区、价值网络、梯度裁剪和 KL 正则。课程中的例子说明，逐样本对数概率差可以为负，逐项截成零会改变 KL 的估计。策略损失依赖的 $$\pi_{\rm old}$$ 是此次采样的模型，KL 惩罚用的 $$\pi_{\rm ref}$$ 通常是固定参考模型。

**09:43–10:37** · DPO 用成对的偏好数据更新模型，它的推导与 Bradley–Terry 偏好模型相关。一道数学题的验证器原生给出的是每条回答的得分。拥有这种可直接反馈的奖励时，可以采样回答后用策略梯度更新。也可以迭代生成偏好对做 DPO，数据的构造是额外一步。

## 三、GRPO：同一道题的回答互相做参照

### 3.1 组内优势与训练目标

**10:37–15:50** · 对同一个 prompt 从 $$\pi_{\rm old}$$ 采样 $$G$$ 条回答。每条回答得到奖励 $$R_i$$，用组内平均分作为比较基准。结果监督下，同一回答的生成 token 共享该回答的优势。

$$
\bar R=\frac1G\sum_{i=1}^G R_i,\qquad
\sigma=\sqrt{\frac1G\sum_{i=1}^G(R_i-\bar R)^2},\qquad
\widehat A_i=\frac{R_i-\bar R}{\sigma+\varepsilon}.
$$

这里采用总体标准差，并在分母加正数 $$\varepsilon$$ 处理同分组。令 $$T_i$$ 表示第 $$i$$ 条回答的生成 token 数，$$\rho_{i,t}$$ 表示对应的策略概率比。DeepSeekMath 的结果监督目标可写成下式，其中 $$\widehat D_{i,t}$$ 是当前策略相对参考策略的逐 token KL 估计项。[^grpo]

$$
J_{\rm GRPO}
=\mathbb E\left[
\frac1G\sum_{i=1}^G\frac1{T_i}\sum_{t=1}^{T_i}
\left(
\min\left(\rho_{i,t}\widehat A_i,\,
\operatorname{clip}(\rho_{i,t},1-\epsilon,1+\epsilon)\widehat A_i\right)
-\beta\widehat D_{i,t}
\right)
\right].
$$

采样后第一次从同一个模型参数点更新时，$$\rho_{i,t}$$ 的值等于 1，裁剪在该点没有起作用。此时 $$\nabla_\theta\rho_{i,t}=\nabla_\theta\log\pi_\theta(y_{i,t}\mid s_{i,t})$$，梯度仍然存在。自动微分实现要把旧 log-prob 和组内优势当作常量，当前 log-prob 保留梯度。如果这批 rollout 被继续复用，概率比可以偏离 1。实现时只对生成部分计损失，排除 prompt 和 padding。

**手算** · 奖励为 $$[1,0,1,0]$$ 时，均值和总体标准差均为 $$0.5$$。忽略数值稳定项，优势为 $$[1,-1,1,-1]$$。若组内全部正确或全部错误，中心化后的奖励都等于零，该组没有由结果奖励产生的策略更新信号。此时目标中独立的 KL 项仍可能有梯度。

DeepSeekMath 的实验将 GRPO 与拒绝采样微调作了比较。拒绝采样微调只保留通过筛选的回答用于 SFT。GRPO 还利用表现低于组均值的回答来降低相应输出的概率。论文也比较了结果监督和过程监督，后者给中间步骤提供反馈。[^grpo]

### 3.2 组均值、标准差和长度分别改了什么

**16:16–20:34、30:39–31:39** · 对固定 prompt，有 $$\mathbb E[\nabla_\theta\log\pi_\theta(y\mid x)]=\nabla_\theta\sum_y\pi_\theta(y\mid x)=0$$。所以任何只依赖 $$x$$ 的基线 $$b(x)$$ 都能从奖励中减去，期望策略梯度保持不变。它的用途是降低估计方差。

同组均值含当前样本自己的奖励。以独立同分布的 $$G$$ 次采样为前提，记 $$g_i=\nabla_\theta\log\pi_\theta(y_i\mid x)$$。忽略标准差、长度归一化、裁剪和 KL 时，

$$
\mathbb E[(R_i-\bar R)g_i]
=\mathbb E[R_i g_i]-\frac1G\mathbb E[R_i g_i]
=\left(1-\frac1G\right)\mathbb E[R_i g_i].
$$

其他样本奖励与 $$g_i$$ 独立，所以各交叉项的期望为零。改用组内其余 $$G-1$$ 个奖励的平均值作基线，在相同假设下可恢复原来的期望梯度。

| 设计 | 对更新的影响 |
| --- | --- |
| 除以组内标准差 | 二值奖励组内，若正确比例为 $$p$$，则 $$\sigma=\sqrt{p(1-p)}$$。当组内同时有对有错、且正确比例靠近两端时，稀有结果的优势绝对值更大。全对或全错时，分子为零。 |
| 除以回答长度 | 为每个回答的 token 梯度加上 $$1/T_i$$ 权重。同等优势下，越长的负样本，每个 token 受到的惩罚越小，可能推动错误回答变长。正样本也受到该权重影响。 |
| Dr. GRPO 的修改 | 去掉按题目的标准差缩放，并使用与单条回答长度无关的归一化。论文在对照实验中观察到原训练造成的长度增长主要来自错误回答。 |

因此，平均 CoT 变长只能说明输出行为变了。判断训练是否改善推理，要同时看正确率、正确与错误回答各自的长度，以及相同推理预算下的成绩。[^drgrpo]

### 3.3 最小可运行示例

整理者示例。用 Python 3 标准库演示组内优势和单组的 token 级策略损失，和上面的手算对应。示例只计算数值，完整训练还需采样模型、自动微分及 KL 项。

~~~python
from math import isclose, sqrt
from statistics import mean


def group_advantages(rewards: list[float], eps: float = 1e-4) -> list[float]:
    average = mean(rewards)
    std = sqrt(mean((reward - average) ** 2 for reward in rewards))
    return [(reward - average) / (std + eps) for reward in rewards]


def response_loss(ratios: list[float], advantage: float, clip: float = 0.2) -> float:
    objectives = []
    for ratio in ratios:
        clipped_ratio = min(max(ratio, 1 - clip), 1 + clip)
        objectives.append(min(ratio * advantage, clipped_ratio * advantage))
    return -mean(objectives)


advantages = group_advantages([1, 0, 1, 0])
assert group_advantages([1, 1]) == [0.0, 0.0]
assert group_advantages([0]) == [0.0]
assert isclose(response_loss([1.5], 1.0), -1.2)
assert isclose(response_loss([0.5], -1.0), 0.8)
print([round(advantage, 4) for advantage in advantages])
~~~

输出为 $$[0.9998,-0.9998,0.9998,-0.9998]$$。两个概率比断言分别检查正、负优势的裁剪方向。

## 四、DeepSeek-R1：从纯推理 RL 到通用助手

**20:34–30:39** · **R1-Zero** 从 DeepSeek-V3-Base 直接做强化学习，RL 前没有冷启动 SFT。奖励主要来自任务准确性与输出格式。准确性奖励评数学答案或代码执行结果，格式奖励约束思考内容与最终答案的分隔。训练中观察到了更长的推理和自我修正样式。课程也提到，类似的自我修正在基座模型中就能出现，长度增长还可能受 GRPO 归一化影响。[^r1][^drgrpo]

**R1 的四阶段流程**保留了这一推理训练环节，同时改善回答的可读性和通用能力。[^r1]

1. 用少量长 CoT 数据进行冷启动 SFT。
2. 做面向推理的 RL，并引入语言一致性奖励，减少推理文本中的语言混杂。
3. 用拒绝采样收集通过筛选的推理轨迹，混入通用指令数据，再做 SFT。
4. 对推理任务继续使用可验证反馈，对通用任务加入有用性、安全性等偏好信号。

课堂也讨论了两种获取推理样本的方式。RL 可以在缺少人工长解答时让模型探索、生成并筛选轨迹。已有较强教师模型时，可以用它的轨迹对较小的 Qwen、Llama 等基座做蒸馏。R1 报告还记录了过程奖励模型与蒙特卡洛树搜索（MCTS）的尝试，指出逐步标注、过程奖励可信度和搜索开销是当时遇到的难点。[^r1]

## 五、Kimi k1.5：题目难度、长度与训练吞吐

**31:39–34:35** · 题目太容易或太难时，同组奖励往往趋同。Kimi 用当前水平相近的 SFT 模型对每题采样 **10 次**估计难度，再追踪成功率，在训练中提高低成功率题目的采样权重。另有 **8 次无 CoT 猜答案**的筛选，用于剔除容易蒙中答案的题目。这两项分别衡量求解难度和猜中风险。[^kimi]

**34:35–36:30** · Kimi 从带 KL 正则的期望奖励出发。固定 prompt $$x$$、参考策略 $$\pi_{\rm ref}$$ 和系数 $$\beta>0$$，奖励为 $$R(x,y)$$ 时，理想化最优策略满足

$$
\pi^*(y\mid x)=
\frac{\pi_{\rm ref}(y\mid x)\exp(R(x,y)/\beta)}{Z(x)},
\qquad
Z(x)=\sum_y\pi_{\rm ref}(y\mid x)\exp(R(x,y)/\beta).
$$

取对数可把奖励表示为 $$\beta\log(\pi^*/\pi_{\rm ref})+\beta\log Z(x)$$。报告据此构造平方误差形式的替代目标，并用采样近似。更新里也出现组均值基线和策略比约束，与 GRPO 有共同成分。[^kimi]

**36:30–40:20** · 长解答会消耗推理预算。Kimi 的长度奖励关注答对与答错两类轨迹，避免过强的长度惩罚让原本薄弱的题型更难探索出正确解。代码奖励依赖测试用例，数学奖励要处理答案提取和表达等价。比如 $$\frac12$$ 和 $$0.5$$ 在数值题中可以等价，完全依赖字符串相等容易误判。Kimi 报告用专用判别模型辅助数学答案的等价判断。[^kimi]

**40:20–43:35** · 训练系统在生成 rollout、算奖励、反向更新和向推理侧同步权重之间切换。同步批次会被超长回答拖慢。复用旧 rollout 能减少推理成本并提高利用率，但模型更新越多，旧数据的采样策略和当前策略差异就越大。报告中的对照实验比较了 RL 和专家迭代，RL 在其设置下表现更好。专家迭代主要对筛选后的成功轨迹做监督训练。[^kimi]

## 六、Qwen3：在一个模型里控制思考模式

**43:35–47:55** · Qwen3 的技术报告把主模型后训练分成四步。[^qwen]

| 阶段 | 训练内容 |
| --- | --- |
| 长 CoT 冷启动 | 用筛选后的长推理轨迹做 SFT，让模型能生成完整、可用的推理过程。 |
| 推理 RL | 使用可验证题目提升推理。选用冷启动阶段未使用、模型有能力学习、难度较高且覆盖多个子领域的问题。 |
| 思考模式融合 | 在提示模板中用标记区分思考和非思考样本，让同一个模型可以按请求切换。 |
| 通用 RL | 在推理能力之外，改善指令遵循、格式和偏好。小模型可以进一步通过蒸馏获得这些行为。 |

课上提到约 4,000 个 prompt，技术报告给出的准确数字是推理 RL 阶段使用了 3,995 对问题和验证器。思考预算可以在生成时控制。达到预算后引导模型结束思考并给出最终答案，在报告展示的任务上，缩短预算通常带来渐进的性能变化。比较模式时应同时记录 token 成本和正确率。思考模式融合也会改变不同任务的表现，课上提到部分数学和编程指标有所回落。[^qwen]

## 七、Qwen3-Coder-Next：给代码智能体设计验证环境

**47:55–51:41** · 智能体会连续读文件、调用工具、修改代码，再用环境反馈判断任务是否完成。训练数据除了最终的代码和答案，还有多步工具轨迹。模型在中期训练加入仓库级长上下文、围绕 PR 构造的上下文、代码文档、合成问答、智能体轨迹和代码中间填空。后训练把 Web 开发、用户体验、单轮 RL、软件工程等专家的能力蒸馏到同一个 SFT 模型。[^coder]

**51:41–54:31** · 软件工程 RL 需要大量可执行的仓库任务。测试通过只能说明当前检查给了高分，验证环境还得确保任务没有泄漏参考补丁、测试覆盖足够，并核查异常得分对应的行为。课堂举了两类例子，仓库历史泄漏会使软件修复分数虚高，形式化证明也取决于检查器和环境配置是否确实验证了预期命题。验收时应结合轨迹检查和独立评测。[^coder]

报告中 Qwen3-Coder-Next 有 **800 亿总参数、每次前向激活约 30 亿**。在 **SWE-bench Verified + SWE-Agent** 这一配置下，解决率为 **70.6%**。同一模型换用 MiniSWE-Agent 或 OpenHands 时，报告分别给出 71.1% 和 71.3%，因此比较分数时须带上评测框架。[^coder]

## 八、课堂问答

| 中配时间 | 问题与要点 |
| --- | --- |
| **30:39–31:39** | 长度归一化对正样本有什么影响？正样本变长时每 token 的强化权重也会变小。课上引用的对照图显示，平均长度上升主要由错误回答驱动。 |
| **55:01–55:29** | 思考和非思考模式如何切换？以 Qwen3 为例，控制标记进入提示模板，同一模型据此改变生成行为。 |
| **55:29–56:27** | 中期训练会不会决定 RL 能学什么？预训练和 SFT 能让模型先生成一些可验证成功的回答。组内奖励长期没有差异时，当前任务给出的更新信号很弱。中期训练能补足领域和数据分布，是否必要取决于基座覆盖和任务。 |
| **56:56–57:24** | 多个专家如何回到一个模型？可以用面向各领域的 prompt 让专家生成示范，再蒸馏进统一模型。课上还讨论了多任务联合训练作为另一种工程选择。 |
| **57:24–57:53** | 长 CoT SFT 是否属于中期训练？课上按训练目的区分，冷启动 SFT 用来形成推理行为，长上下文扩展用长文本、代码和合成序列训练模型处理更长输入。长 CoT 数据可能在不同阶段被使用。 |
| **58:24–58:53** | 多领域应并行还是顺序训练？课堂给出的典型流程是将数学等可验证推理题混入推理 RL，通用偏好在后面的阶段处理。 |

## 九、自测与作业对应

1. **四条回答的奖励是 $$[0,0,0,1]$$，谁的优势绝对值最大？** 忽略 $$\varepsilon$$ 时，正确回答约为 $$1.73$$，三条错误回答各约为 $$-0.58$$。稀有的正确回答获得较强的正权重。
2. **为什么第一步概率比为 1，仍能更新？** 当前和旧策略在这个参数点取值相同，旧策略固定，所以当前 log-prob 的导数仍在。
3. **为什么不能只看 RL 奖励曲线？** 验证器可能接受猜中的答案，环境也可能泄漏参考解。可以同时看独立集正确率、输出长度、不同题目的组内奖励分布及代表性轨迹。

Assignment 5 中可按这条链路定位实现：先检查格式和答案奖励，再核对组内优势、生成 token 掩码、当前与旧策略的 log-prob，以及带裁剪和不带裁剪的策略梯度。[^assignment]

## 资料来源

[^course]: [Stanford CS336 Spring 2026 课程表](https://cs336.stanford.edu/) · [第 16 讲官方课件](https://github.com/stanford-cs336/lectures/blob/main/lecture_16.pdf) · [Stanford Online 原视频](https://www.youtube.com/watch?v=dIFAi87Ws4E) · [B 站中配 P16](https://www.bilibili.com/video/BV11LEA6eEuj/?p=16)。
[^grpo]: [DeepSeekMath，§4.1–4.2](https://arxiv.org/abs/2402.03300)。
[^drgrpo]: [Understanding R1-Zero-Like Training: A Critical Perspective](https://arxiv.org/abs/2503.20783)。
[^r1]: [DeepSeek-R1 技术报告](https://arxiv.org/abs/2501.12948)。
[^kimi]: [Kimi k1.5 技术报告，§2.1–2.3](https://arxiv.org/html/2501.12599v1)。
[^qwen]: [Qwen3 技术报告，§4](https://arxiv.org/html/2505.09388v1)。
[^coder]: [Qwen3-Coder-Next 技术报告，§3–5](https://arxiv.org/html/2603.00729v1)。
[^assignment]: [CS336 Assignment 5](https://github.com/stanford-cs336/assignment5-alignment)。
