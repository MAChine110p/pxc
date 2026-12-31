---
title: 公式汇总
layout: study-note
permalink: /blog/study-notes/reinforcement-learning-0795826f3c/
course: 代码实战
topic: 强化学习
---

## **强化学习（RL）公式汇总表**

| 序号  | 公式名称            | 数学公式                                                                                                       | 含义                          |
| --- | --------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------- |
| 1   | 折扣累积回报          | \(G_t=\displaystyle\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}\)                                                  | 未来所有奖励的折扣加权之和               |
| 2   | 回报递推公式          | \(G_t=R_{t+1}+\gamma G_{t+1}\)                                                                             | 当前奖励加上折扣后的未来回报              |
| 3   | 状态价值函数          | \(V^\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]\)                                                                  | 从状态 \(s\) 出发的期望回报           |
| 4   | 动作价值函数          | \(Q^\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]\)                                                          | 从状态 \(s\) 执行动作 \(a\) 后的期望回报 |
| 5   | 状态价值与动作价值的关系    | \(V^\pi(s)=\displaystyle\sum_a\pi(a\mid s)Q^\pi(s,a)\)                                                     | 对不同动作的价值进行概率加权              |
| 6   | 策略函数            | \(\pi(a\mid s)=P(A_t=a\mid S_t=s)\)                                                                        | 给定状态下选择动作的概率                |
| 7   | 状态转移概率          | \(P(s'\mid s,a)\)                                                                                          | 执行动作后到达下一状态的概率              |
| 8   | 即时奖励期望          | \(\bar r(s,a)=\displaystyle\sum_r p(r\mid s,a)r\)                                                          | 执行某动作获得的平均即时奖励              |
| 9   | **动作价值贝尔曼期望方程** | \(Q^\pi(s,a)=\bar r(s,a)+\gamma\displaystyle\sum_{s'}P(s'\mid s,a)V^\pi(s')\)                              | 即时奖励期望与未来状态价值之和             |
| 10  | **状态价值贝尔曼期望方程** | \(V^\pi(s)=\displaystyle\sum_a\pi(a\mid s)\left[\bar r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V^\pi(s')\right]\) | 状态价值的递推关系                   |
| 11  | 最优状态价值函数        | \(V^*(s)=\displaystyle\max_\pi V^\pi(s)\)                                                                  | 所有策略中最大的状态价值                |
| 12  | 最优动作价值函数        | \(Q^*(s,a)=\displaystyle\max_\pi Q^\pi(s,a)\)                                                              | 固定首个动作后能够获得的最大期望回报          |
| 13  | 最优价值函数关系        | \(V^*(s)=\displaystyle\max_a Q^*(s,a)\)                                                                    | 最优状态价值等于最大的最优动作价值           |
| 14  | 最优确定性策略         | \(\pi^*(s)\in\displaystyle\arg\max_a Q^*(s,a)\)                                                            | 选择能够获得最大价值的动作               |

## **数学符号表**

|符号|英文|含义|
|---|---|---|
|\(t\)|Time Step|时间步|
|\(s\)|State|当前状态|
|\(s'\)|Next State|下一状态|
|\(a\)|Action|动作|
|\(r\)|Reward|奖励|
|\(R_{t+1}\)|Immediate Reward|执行当前动作后获得的奖励|
|\(\gamma\)|Discount Factor|折扣因子|
|\(G_t\)|Return|折扣累积回报|
|\(\pi\)|Policy|策略|
|\(V^\pi\)|State Value|状态价值|
|\(Q^\pi\)|Action Value|动作价值|
|\(\mathbb E\)|Expectation|数学期望|
|\(P\)|Probability|概率|
|\(*\)|Optimal|最优|
|\(\arg\max\)|Argument of Maximum|使函数取得最大值的自变量|

![](/pxc/assets/study-notes/a56225fc120fecdf.webp)
