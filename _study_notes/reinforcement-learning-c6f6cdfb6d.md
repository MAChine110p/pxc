---
title: 【零基础友好】【代码实战】从强化学习的基本概念到Q-learning算法 含代码讲解 含贝尔曼公式、贝尔曼最优公式的推导
layout: study-note
permalink: /blog/study-notes/reinforcement-learning-c6f6cdfb6d/
course: 代码实战
topic: 强化学习
source_url: https://www.bilibili.com/video/BV1Cmx9zgEDy/
---

> **本讲主线**
> 先用网格世界理解状态、动作、奖励与策略，再从回报的递推式推导贝尔曼期望方程。允许智能体在下一步选择最优动作，就得到贝尔曼最优方程。Q-Learning 用每次交互的样本来逼近最优动作价值。

## 一、网格世界与强化学习的基本对象

**00:28–03:44** · 机器人从 $$S_1$$ 出发，目标是到达 $$S_4$$，途中尽量避开禁区 $$S_3$$。课程以进入禁区扣 $$10$$ 分、到达目标加 $$100$$ 分为例。

| | 左 | 右 |
|---|---|---|
| 上 | $$S_1$$ 起点 | $$S_2$$ 普通格 |
| 下 | $$S_3$$ 禁区 | $$S_4$$ 目标 |
![](/pxc/assets/study-notes/b979215f18008663.webp)

| 对象 | 符号 | 网格中的含义 |
|---|---|---|
| 智能体（Agent） | — | 选择移动方向的机器人 |
| 环境（Environment） | — | 按移动规则返回新位置与奖励的网格 |
| 状态（State） | $$s\in\mathcal S$$ | 当前所在格子，$$\mathcal S$$ 是状态空间 |
| 动作（Action） | $$a\in\mathcal A(s)$$ | 上、下、左、右或原地停留。撞到边界时可以保持原位 |
| 状态转移（Transition） | $$S_t\to S_{t+1}$$ | 例如从 $$S_1$$ 向右走到 $$S_2$$ |
| 即时奖励（Reward） | $$R_{t+1}$$ | 执行 $$A_t$$ 后收到的反馈，例如踏入 $$S_3$$ 得到 $$-10$$ |
| 策略（Policy） | $$\pi(a\mid s)$$ | 在状态 $$s$$ 选择动作 $$a$$ 的概率 |

一步交互产生 $$(S_t,A_t,R_{t+1},S_{t+1})$$。智能体根据状态选动作，环境反馈奖励和后继状态。强化学习的目标是通过这些交互学到能最大化**期望累计回报**的策略。

## 二、状态转移、奖励与策略
![](/pxc/assets/study-notes/0b5417269881927f.webp)
**03:44–06:39** · 笛卡尔积 $$\mathcal S\times\mathcal A$$ 由有序对 $$(s,a)$$ 组成。若可选动作随状态变化，动作求和只遍历 $$\mathcal A(s)$$。$$\Delta(\mathcal S)$$ 表示定义在状态集合上的所有概率分布。

本讲将任务建模为马尔可夫决策过程（MDP）。给定当前状态与动作，下一状态与奖励的分布由这两项确定。对有限离散模型，可用联合分布 $$p(s',r\mid s,a)$$ 表示。单次采到的奖励记为 $$r$$，条件平均奖励记为 $$\bar r(s,a)$$。
![](/pxc/assets/study-notes/be30239362c35b14.webp)

| 量 | 定义 | 示例 |
|---|---|---|
| 状态转移 $$P(s'\mid s,a)$$ | $$\Pr(S_{t+1}=s'\mid S_t=s,A_t=a)=\sum_r p(s',r\mid s,a)$$ | 向右后以 $$0.8$$ 的概率前进，以 $$0.2$$ 的概率原地停留 |
| 平均奖励 $$\bar r(s,a)$$ | $$\mathbb E[R_{t+1}\mid S_t=s,A_t=a]=\sum_{s',r}p(s',r\mid s,a)r$$ | 若以 $$0.8$$ 的概率到目标得 $$100$$，其余留在原地得 $$0$$，平均奖励为 $$80$$ |
| 策略 $$\pi(a\mid s)$$ | $$\Pr(A_t=a\mid S_t=s)$$，同一状态下动作概率和为 $$1$$ | 在 $$S_1$$ 以 $$0.7$$ 的概率向右，$$0.3$$ 的概率向下 |

转移模型把 $$(s,a)$$ 映射到 $$\Delta(\mathcal S)$$，策略把 $$s$$ 映射到可选动作的概率分布。确定性策略把全部概率给一个动作。即使机器人每次都选向右，地面打滑也能让结果随机，因此策略和环境可以各自具有随机性。

## 三、轨迹、折扣回报与价值函数
**06:39–09:28** · 交互形成轨迹 $$S_0,A_0,R_1,S_1,A_1,R_2,S_2,\ldots$$。若回合在时刻 $$T$$ 进入终止状态，约定 $$G_T=0$$。从时刻 $$t$$ 起的折扣回报为![](/pxc/assets/study-notes/143e1612985c3556.webp)

$$
G_t=\sum_{k=0}^{T-t-1}\gamma^k R_{t+k+1}
=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots .
$$

$$\gamma$$ 为折扣因子。$$\gamma=0$$ 时只看下一笔奖励，$$0<\gamma<1$$ 时越晚的奖励权重越低。有限回合可以取 $$\gamma=1$$，此时回报是奖励总和。无限时域下，有界奖励配合 $$\gamma<1$$ 可保证该和收敛。沿课程的奖励序列 $$0,1,0$$，若 $$\gamma=0.9$$，起点回报就是 $$0+0.9\times1+0.9^2\times0=0.9$$。

**09:28–10:56** · 单条轨迹给出一个 $$G_t$$。策略与环境可能带来多条轨迹，价值函数对回报取条件期望。

| 函数 | 定义 | 从哪一步开始按 $$\pi$$ 行动 |
|---|---|---|
| 状态价值 $$V^\pi(s)$$ | $$\mathbb E_\pi[G_t\mid S_t=s]$$ | 当前这一步就按 $$\pi$$ 选动作 |
| 动作价值 $$Q^\pi(s,a)$$ | $$\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$$ | 当前动作固定为 $$a$$，从下一步起按 $$\pi$$ 行动 |
![](/pxc/assets/study-notes/8f498914d54cc3af.webp)
按第一步动作对期望分组，得到

$$
V^\pi(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)Q^\pi(s,a).
$$

**10:56–13:19** · $$V^{\pi_2}(s)>V^{\pi_1}(s)$$ 说明 $$\pi_2$$ 在起点 $$s$$ 更好。若一个策略在所有状态都达到可取得的最大价值，就称它为最优策略 $$\pi^*$$。在有限折扣 MDP 中，可以取一个确定性的最优策略。记 $$V^*(s)=\max_\pi V^\pi(s)$$，$$Q^*(s,a)=\max_\pi Q^\pi(s,a)$$。$$Q^*$$ 的第一步仍固定为 $$a$$，最优化发生在后续决策。
![](/pxc/assets/study-notes/de3a9f4385a5e522.webp)
## 四、贝尔曼期望方程 · 固定策略，求价值
![](/pxc/assets/study-notes/8b61bc0c238203b7.webp)
**13:19–14:45** · 把回报中从第二笔起的奖励提出一个 $$\gamma$$。
$$
\begin{aligned}
G_t
&=R_{t+1}+\gamma\bigl(R_{t+2}+\gamma R_{t+3}+\cdots\bigr)\\
&=R_{t+1}+\gamma G_{t+1}.
\end{aligned}
$$

**14:45–16:42** · 固定首个动作 $$a$$，将递推式代入 $$Q^\pi$$，再按下一状态 $$s'$$ 与当前奖励 $$r$$ 对条件期望分组。给定 $$S_{t+1}=s'$$，后续按同一策略 $$\pi$$ 行动，因此后续回报的条件期望是 $$V^\pi(s')$$。

$$
\begin{aligned}
Q^\pi(s,a)
&=\mathbb E_\pi[R_{t+1}+\gamma G_{t+1}\mid S_t=s,A_t=a]\\
&=\sum_{s',r}p(s',r\mid s,a)\left[r+\gamma V^\pi(s')\right]\\
&=\bar r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^\pi(s').
\end{aligned}
$$

再按 $$\pi$$ 在当前状态选动作的概率加权，得到状态价值的贝尔曼期望方程。

$$
V^\pi(s)=
\sum_{a\in\mathcal A(s)}\pi(a\mid s)
\left[\bar r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^\pi(s')\right].
$$

要只用 $$Q^\pi$$ 表达递推，可把 $$V^\pi(s')$$ 展开为 $$\sum_{a'}\pi(a'\mid s')Q^\pi(s',a')$$。到达终止状态时，后续价值取 $$0$$。

> **两层加权**
> $$\pi(a\mid s)$$ 决定选哪个动作，$$P(s'\mid s,a)$$ 决定执行后去了哪里。动作价值式来自对首个动作的条件化。仅凭两个加权和相等，无法推出对应项逐个相等。
![](/pxc/assets/study-notes/bb9c55fe329c399e.webp)
## 五、贝尔曼最优方程 · 在实际到达的状态上决策

**16:42–18:09** · 在有限动作空间里，动作价值的概率加权平均至多等于最大项。选定一个达到最大值的动作即可取到上界。在首个动作之后继续按最优策略行事，得到

$$
V^*(s)=\max_{a\in\mathcal A(s)}Q^*(s,a),
\qquad
\pi^*(s)\in\arg\max_{a\in\mathcal A(s)}Q^*(s,a).
$$

有多个并列动作时，可以任选一个，或只在并列动作间随机选择。

**18:09–19:36** · 从 $$(s,a)$$ 出发，第一步的结果由环境决定。到达 $$s'$$ 后，后续回报取最优值。用 $$V^*(s')$$ 替换期望方程中的 $$V^\pi(s')$$，再展开 $$V^*(s')$$，得到

$$
\begin{aligned}
Q^*(s,a)
&=\sum_{s',r}p(s',r\mid s,a)
\left[r+\gamma\max_{a'\in\mathcal A(s')}Q^*(s',a')\right]\\
&=\bar r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)
              \max_{a'\in\mathcal A(s')}Q^*(s',a').
\end{aligned}
$$

终止后继的续程价值按 $$0$$ 处理。把上式对当前动作再取最大值，得到 $$V^*$$ 的贝尔曼最优方程。

$$
V^*(s)=
\max_{a\in\mathcal A(s)}
\left[\bar r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^*(s')\right].
$$

> **先观察下一状态，再选下一动作**
> 当前动作 $$a$$ 先选，后继状态 $$s'$$ 再由环境采样。智能体看到 $$s'$$ 后才选择 $$a'$$，所以 $$Q^*$$ 方程中的下一步最大值在对 $$s'$$ 求和的里面。

若状态转移确定，$$P$$ 只在唯一后继 $$s'$$ 上为 $$1$$，于是 $$Q^*(s,a)=\bar r(s,a)+\gamma\max_{a'}Q^*(s',a')$$。若奖励也确定，$$\bar r(s,a)$$ 就是这笔确定的奖励。

**四格手算。** 补充设定普通移动奖励为 $$0$$，禁区和目标在进入时结束回合。取 $$\gamma=0.9$$。从 $$S_2$$ 向下进入目标，$$Q^*(S_2,\text{下})=100$$。从 $$S_1$$ 向右先到 $$S_2$$，$$Q^*(S_1,\text{右})=0+0.9\times100=90$$。从 $$S_1$$ 向下进入禁区，$$Q^*(S_1,\text{下})=-10$$。最优首步向右，因为下一格还有通往目标的高价值动作。

## 六、Q-Learning · 用一次交互更新 Q 表

**19:36–21:30** · Q 表每一行对应一个离散状态，每一列对应一个离散动作。表项 $$Q(s,a)$$ 是对 $$Q^*(s,a)$$ 的当前估计。采到转移 $$(s,a,r,s')$$ 后，计算一步时序差分（TD）目标与误差。

$$
\begin{aligned}
y &=
\begin{cases}
r,&\text{本步到达任务终止状态},\\
r+\gamma\max_{a'}Q(s',a'),&\text{任务仍可继续},
\end{cases}\\
\delta &= y-Q(s,a),\\
Q(s,a)&\leftarrow Q(s,a)+\alpha\delta .
\end{aligned}
$$

$$\alpha$$ 是学习率。设旧值为 $$2$$、奖励为 $$1$$、非终止后继的最大 Q 值为 $$4$$，取 $$\gamma=0.9$$、$$\alpha=0.1$$。目标 $$y=1+0.9\times4=4.6$$，TD 误差为 $$2.6$$，新值为 $$2.26$$。若同一步是任务终止，目标改为 $$1$$，新值为 $$1.9$$。

**21:30–22:57** · 训练循环如下。

1. 初始化 Q 表，教学示例从全零开始。
2. 每个回合重置环境。以 $$\varepsilon$$ 的概率随机探索，以 $$1-\varepsilon$$ 的概率从当前 Q 值最大的动作中选择。
3. 执行动作，取回奖励、下一状态和回合结束信号，更新刚刚访问的一个表项。
4. 移到下一状态。回合结束时重置环境，进入下个回合。示例用固定回合数控制训练量。

**22:57–25:26** · 例如 $$\varepsilon=0.2$$，均匀随机数为 $$0.1$$ 时探索，抽到 $$0.8$$ 时利用。探索可从所有合法动作中抽样，其中也包括贪心动作。利用时可在最大 Q 值并列的动作之间随机选择，避免 Q 表初始化时偏向某个方向。

> **离策略（off-policy）更新**
> 采样时用 $$\varepsilon$$-greedy 探路，TD 目标仍用当前估计下的贪心续程 $$\max_{a'}Q(s',a')$$。如果目标使用实际采样的下一动作 $$a'$$ 对应的 $$Q(s',a')$$，就是 SARSA 的更新形式。Q-Learning 直接利用交互样本，无需预先知道转移概率表。

有限折扣 MDP 的经典表格型收敛结论要求反复访问各状态动作对，并对每对使用满足 $$\sum_n\alpha_n=\infty$$、$$\sum_n\alpha_n^2<\infty$$ 的步长等条件。下面的固定学习率、探索率和回合数用于演示训练与评估。

## 七、代码实战 · FrozenLake

**22:57–25:56** · 逐字稿口述了 Q 表初始化、探索与利用、环境交互和更新。下面用 Gymnasium 补全为可独立运行的示例。4×4 固定地图配合确定性转移，便于检查策略。到达目标奖励为 $$1$$，其余转移为 $$0$$，掉入冰洞会结束回合。动作编号依次为左 $$0$$、下 $$1$$、右 $$2$$、上 $$3$$。 [FrozenLake 环境说明](https://gymnasium.farama.org/environments/toy_text/frozen_lake/)

| Gymnasium 信号 | 示例 | 结束回合 | TD 目标 |
|---|---|---|---|
| `terminated` | 到达目标或掉进冰洞 | 是 | $$r$$ |
| `truncated` 且未终止 | 外部时间上限截断 | 是 | $$r+\gamma\max_{a'}Q(s',a')$$ |
| 两者皆为假 | 普通移动 | 否 | $$r+\gamma\max_{a'}Q(s',a')$$ |

回合结束后重置环境。计算 TD 目标时，只在任务自身终止时把后续价值归零。 [Gymnasium 时间上限说明](https://gymnasium.farama.org/v0.26.3/tutorials/handling_time_limits/)

把下面的 Python 代码保存为 `frozenlake_q_learning.py`，使用 Python 3.12 安装依赖并运行。

```bash
python -m pip install gymnasium==1.2.3 numpy==2.2.6
python frozenlake_q_learning.py
```

```python
import gymnasium as gym
import numpy as np


def greedy_action(values, rng):
    """在 Q 值最大的动作中均匀选择。"""
    candidates = np.flatnonzero(values == values.max())
    return int(rng.choice(candidates))


def train(env, rng, episodes=2000, alpha=0.2, gamma=0.95, epsilon=0.2):
    q = np.zeros((env.observation_space.n, env.action_space.n))

    for _ in range(episodes):
        state, _ = env.reset()
        while True:
            if rng.random() < epsilon:
                action = int(rng.integers(env.action_space.n))
            else:
                action = greedy_action(q[state], rng)

            next_state, reward, terminated, truncated, _ = env.step(action)
            target = reward if terminated else reward + gamma * q[next_state].max()
            q[state, action] += alpha * (target - q[state, action])

            if terminated or truncated:
                break
            state = next_state

    return q


def evaluate(env, q, rng, episodes=100):
    """关闭探索，统计到达目标的比例与成功回合的平均步数。"""
    successful_steps = []

    for _ in range(episodes):
        state, _ = env.reset()
        steps = 0
        while True:
            action = greedy_action(q[state], rng)
            state, reward, terminated, truncated, _ = env.step(action)
            steps += 1
            if terminated or truncated:
                if reward == 1.0:
                    successful_steps.append(steps)
                break

    print(f"成功率：{len(successful_steps) / episodes:.0%}")
    if successful_steps:
        print(f"成功回合平均步数：{np.mean(successful_steps):.1f}")


def main():
    env = gym.make("FrozenLake-v1", map_name="4x4", is_slippery=False)
    try:
        q = train(env, np.random.default_rng(42))
        print(f"Q 表形状：{q.shape}")
        evaluate(env, q, np.random.default_rng(43))
    finally:
        env.close()


if __name__ == "__main__":
    main()
```

示例输出如下。

```text
Q 表形状：(16, 4)
成功率：100%
成功回合平均步数：6.0
```

这里的成功率来自固定地图、确定性移动和这次评估的设置。$$6$$ 步对应 4×4 地图从左上角到右下角的最短距离。

## 八、本讲速查表

| 已知或观察到什么 | 用什么计算 | 得到什么 |
|---|---|---|
| 一条轨迹的奖励 | $$G_t=R_{t+1}+\gamma G_{t+1}$$ | 该轨迹的折扣回报 |
| 策略 $$\pi$$ 与动作价值 | $$\sum_a\pi(a\mid s)Q^\pi(s,a)$$ | 状态价值 $$V^\pi(s)$$ |
| 策略 $$\pi$$ 与环境模型 | 贝尔曼期望方程 | 固定策略下的价值递推关系 |
| 环境模型与最优目标 | 贝尔曼最优方程 | $$V^*$$、$$Q^*$$ 的最优性条件 |
| 一次实际转移 | $$Q(s,a)\leftarrow Q(s,a)+\alpha(y-Q(s,a))$$ | 更新一个 Q 表项 |
| 学到的 Q 表 | $$\arg\max_a Q(s,a)$$ | 用于评估的贪心动作 |

## 九、易错点

- **即时奖励、回报和价值有三个层次。** 一步反馈是 $$R_{t+1}$$，沿一条轨迹折扣求和得到 $$G_t$$，对回报取条件期望得到 $$V^\pi$$ 或 $$Q^\pi$$。
- **$$Q^\pi(s,a)$$ 的首个动作已指定。** 策略概率在计算 $$V^\pi(s)$$ 时才对当前动作加权。
- **TD 目标来自当前 Q 表。** $$r+\gamma\max_{a'}Q(s',a')$$ 是基于单次样本的估计，训练途中会随 Q 表改变。
- **$$\gamma$$、$$\alpha$$、$$\varepsilon$$ 调节不同环节。** 三者分别控制未来奖励的权重、单次更新幅度与探索分支的概率。

## 十、自测

1. 若连续三笔奖励为 $$2,0,4$$，$$\gamma=0.5$$，$$G_t$$ 是多少？
2. 某状态两个动作的 $$Q^\pi$$ 值分别为 $$2$$ 和 $$6$$，$$\pi$$ 以 $$0.75$$ 和 $$0.25$$ 的概率选它们，$$V^\pi$$ 是多少？
3. 不同后继状态的最优动作可能不同。为什么动作价值最优方程要在各后继状态先取最大值，再按转移概率求和？
4. 旧 Q 值为 $$0.4$$，$$\alpha=0.5$$，即时奖励为 $$1$$。若本步到达任务终止状态，新值是多少？若是外部时间上限截断，且 $$\gamma=0.9$$、下一状态的最大 Q 值为 $$0.5$$，新值又是多少？

> **参考答案**
> 1. $$2+0.5\times0+0.5^2\times4=3$$。
> 2. $$0.75\times2+0.25\times6=3$$。
> 3. 智能体到达后继状态后才选下一动作，可以按实际到达的状态选择最优动作。
> 4. 任务终止时为 $$0.4+0.5(1-0.4)=0.7$$。外部截断时的目标为 $$1+0.9\times0.5=1.45$$，新值为 $$0.925$$。

## 十一、下一步

把示例中的 `is_slippery` 改为 `True`，保持训练与评估使用相同环境设置。用多个随机种子比较成功率，观察动作结果随机后，算法怎样用同一个 $$(s,a)$$ 的不同样本逐步更新价值估计。

## 附一、转写校订

| 逐字稿中的表达 | 校订 |
|---|---|
| grade world、卡式机 | Grid World、笛卡尔积 |
| discount rate $$G_t$$ | 折扣回报 $$G_t$$。折扣因子用 $$\gamma$$ |
| 两式共有 $$\sum_a\pi(a\mid s)$$，因此对应项相等 | 固定首动作，直接从条件期望推导 $$Q^\pi(s,a)$$ |
| 「目标是最优的 $$Q^*$$」或「新的梯度等于旧的梯度」 | 更新的对象是 $$Q(s,a)$$，用当前估计构造样本 TD 目标 |
| NP 点 zero、Reset cutable、transaction | `np.zeros`、初始化 Q 表、$$\varepsilon$$-greedy 选动作 |
| 「直到 Q 表收敛就停止」 | 代码采用固定训练预算。理论收敛依赖探索覆盖、步长等条件 |

## 附二、课程来源与原文参考

- 东川路第一可爱猫猫虫，本讲视频。 [B 站原视频](https://www.bilibili.com/video/BV1Cmx9zgEDy/)
- 《强化学习的数学原理》课程。 [B 站课程](https://www.bilibili.com/video/BV1sd4y167NS/)
- 王琦、杨毅远、江季，《Easy RL：强化学习教程》，人民邮电出版社，2022。 [Easy RL 项目](https://github.com/datawhalechina/easy-rl)
- Gymnasium 的 FrozenLake 环境、表格型 Q-Learning 教程与时间上限说明。 [环境](https://gymnasium.farama.org/environments/toy_text/frozen_lake/) · [教程](https://gymnasium.farama.org/tutorials/training_agents/frozenlake_q_learning/) · [时间上限](https://gymnasium.farama.org/v0.26.3/tutorials/handling_time_limits/)
- 白苏苏、MIRA Lab、张斯俊的文章。 [经典 Q-Learning 理论推导到实践](https://zhuanlan.zhihu.com/p/496774565) · [Q-Learning 从理论到实践](https://zhuanlan.zhihu.com/p/365814943) · [怎样直观理解 Q-Learning 算法](https://zhuanlan.zhihu.com/p/110338833)
- 原文件列出的其他参考题名包括《基于 OpenAI Gym 的 Q-Learning 算法演示》（Xiaoquan Kong's Blog）、《REINFORCEjs: Gridworld with Dynamic Programming》、《Q-Learning Explained: Learn Reinforcement Learning Basics》、Hugging Face 深度强化学习课程《Q-Learning 简介》、《Q-Learning 精解：从数学原理到代码实现的深度探索》（ApFramework）和《贝尔曼最优方程》（CSDN）。

<!-- lecture-source: Bilibili BV1Cmx9zgEDy，逐字稿时间戳 00:00–25:56 -->
