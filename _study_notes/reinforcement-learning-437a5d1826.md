---
title: DR02 人形机器人行走控制｜强化学习精读笔记
layout: study-note
permalink: /blog/study-notes/reinforcement-learning-437a5d1826/
course: DR02 人形机器人运控
topic: 强化学习
source_url: https://www.bilibili.com/video/BV1E7bP6EEHY/
---

> 给机器人一个期望行走速度，Actor 每 20 毫秒输出一次关节位置调整，PD 执行器在这段时间内驱动关节。训练时，PPO 优化行走任务，AMP 给接近参考动作的轨迹加分，CE-Net 从观测历史估计机身速度和隐特征。部署时，Actor 和 CE-Net 编码器一起运行。

时间戳来自原剪藏。代码名和配置按文末所列官方仓库版本校对。文中的公式示意和手算是整理补充。

## 一、先找入口，再读机器人模型

**00:10–02:55** · 本讲用 Isaac Lab 的管理器式环境训练 DR02 平地行走。训练仓库的 Python 包位于 `source/rl_training/rl_training/`。表中路径以该包为起点，训练脚本是仓库根目录下的独立入口。

| 想看什么 | 文件或入口 |
| --- | --- |
| 启动训练、创建环境和 Runner | `scripts/reinforcement_learning/rsl_rl/train.py` |
| 机器人本体、初始状态、URDF 配置 | `assets/deeprobotics.py` |
| 执行器随机化和力矩计算 | `actuator/PDActuator.py` |
| AMP 环境的通用 MDP 配置 | `tasks/manager_based/locomotion/amp/amp_env_cfg.py` |
| DR02 的关节顺序、动作比例和连杆绑定 | 同目录下的 `config/humanoid/dr02/flat_env_cfg.py` |
| 环境步进与历史缓存 | 同目录下的 `envs/amp_locomotion_env.py`、`managers/amp_helper_manager.py` |
| 网络、数据集和训练超参数 | 同目录下的 `config/humanoid/dr02/agents/rsl_rl_amp_cfg.py` |
| PPO、AMP、CE-Net 与导出 | `rsl_rl/algorithms/ppo_amp.py`、`rsl_rl/modules/`、`rsl_rl/runners/amp_on_policy_runner.py` |

**03:22–05:09** · URDF 从机器人模型子模块引入。视频演示了将部分关节改成固定关节的 URDF 预处理。核对版本的 `DR02_CFG` 直接指定已处理的 `DR02-pro_fix_joints.urdf`。读配置时分别定位 URDF 转换器的驱动参数、仿真执行器 PD 参数和 SDK 部署参数，它们作用在不同环节。

随机 PD 执行器基于延迟 PD 执行器，模拟控制延迟、电机强度、PD 增益、位置偏移和关节速度相关限制等差异。结合 `reset()` 和 `compute()` 阅读，前者为环境采样执行器参数，后者将当前状态与目标转换为受限制的力矩。

## 二、把行走写成一个 MDP

**05:09–07:33** · `amp_env_cfg.py` 定义通用场景和 MDP，DR02 的 `flat_env_cfg.py` 再绑定具体机器人。接触传感器的力阈值配置为 1 N。速度指令在基座坐标系中表示，包含前向、横向和偏航速度。航向模式会根据目标航向更新偏航速度指令。小幅速度指令有阈值处理，`cmd_flag` 给策略提供是否移动的信号。代码里平面线速度阈值和偏航角速度阈值都配置为 0.15，单位分别是 m/s 和 rad/s。

**07:33–08:01** · 第 $$i$$ 个关节的动作 $$a_{t,i}$$ 经过缩放并加上默认关节角 $$q^0_i$$，得到位置目标。下式展示缩放和偏移，配置还包含裁剪。$$s_i$$ 是关节动作比例，$$q_i$$、$$\dot q_i$$ 是当前位置和速度。

$$
q^{\mathrm{target}}_{t,i} = q_i^0+s_i a_{t,i}
$$

以目标速度为零、暂略延迟、偏移和饱和的 PD 可以写成下式。

$$
\tau_i = K_{p,i}(q^{\mathrm{target}}_{t,i}-q_i)-K_{d,i}\dot q_i
$$

手算一项。默认角为 0.10 rad，动作比例为 0.20 rad，Actor 输出 0.5，则目标角为 0.20 rad。若当前角为 0.15 rad、当前速度为 0.10 rad/s，取 $$K_p=40$$、$$K_d=2$$，示意力矩为 $$40(0.20-0.15)-2(0.10)=1.8$$ N·m。动作比例即使数学上正确，关节顺序错位也会把目标送给另一关节。

**08:01–10:17** · 观测按使用者分组。`enable_corruption` 控制是否启用所配噪声，`concatenate_terms` 控制是否拼接各观测项。维度来自核对的 DR02 配置。

| 数据 | 维度 | 用途 |
| --- | --- | --- |
| `policy` | 73 | 当前帧，含基座角速度、投影重力、速度指令、移动标志、21 个关节的位置和速度以及上一动作 |
| `obs_history` | 10 帧 × 73 | 最近 10 帧 `policy`，给 CE-Net 编码器，也构成部署模型的输入 |
| `critic` | 121 | 价值估计，可使用仿真中的基座真实线速度、力矩、足端接触力等额外信息 |
| `amp_obs_history` | 5 帧 × 61 | 判别运动风格，配置按步幅 2 取帧，特征含基座、关节及手足信息 |
| `obs_future` | 69 | 将下一步返回的观测作为 CE-Net 的预测目标，包含角速度、投影重力、关节位置和速度以及动作 |
| `vel` | 3 | CE-Net 的基座线速度监督目标，使用仿真真值 |

**10:17–11:45** · 速度跟踪奖励约束机器人完成指令，姿态和高度项约束站姿，足端腾空时间和接触项约束步态，关节限位、动作变化、能耗和触地速度等项约束动作质量。AMP 再提供参考动作风格信号。讲师提醒应结合奖励量级调权重，过重的惩罚容易压过任务信号。示意上，若速度误差为 $$e$$，跟踪奖励可以写成 $$\exp(-\|e\|^2/\sigma^2)$$，误差越大得分越低。具体项和权重见 `amp_env_cfg.py` 与 `mdp/rewards.py`。

**12:12–14:41** · 随机化、扰动和结束条件各有对应管理器。

| 机制 | 何时执行 | DR02 示例 |
| --- | --- | --- |
| `startup` 事件 | 环境初始化 | 随机化摩擦、恢复系数、质量和质心 |
| `reset` 事件 | 某个环境开始新回合 | 随机化起始状态和关节状态 |
| `interval` 事件 | 每个环境的间隔计时触发 | 每 12 秒触发一次推扰事件，通过设置基座速度模拟扰动 |
| `curriculum` | 在环境重置流程中更新难度 | 达到线速度跟踪奖励阈值后启用非零推扰范围 |
| `termination` | 每个环境步判断 | 区分超时和非法接触、基座过低或倾倒等终止 |

课程阈值 `0.93` 作用在归一化的回合跟踪奖励上。源码用参与判定的环境的平均累计跟踪奖励除以配置的最长回合时长，再与 `0.93 × 奖励项权重` 比较。启用推扰后保留该状态。

**14:41–16:29** · 物理步长是 5 ms，每个动作保持 4 个物理步，因此环境步长为 20 ms，策略频率为 50 Hz。配置的最长回合时长为 20 s。DR02 子配置统一关节顺序，设置动作比例，并把足端奖励和接触观测绑定到对应的踝部连杆。

## 三、一帧动作怎样走完训练环境

**16:29–19:46** · `AmpLocomotionEnv` 继承管理器式强化学习环境。初始化时，Isaac Lab 根据配置建立动作、命令、终止、奖励、课程、事件、观测等管理器，DR02 再加入 `AmpHelperManager`。一次 `step(action)` 的主要顺序如下。

1. 动作管理器处理策略输出，在连续 4 个物理子步应用动作并推进仿真。
2. 更新步进状态并计算终止标志和奖励，随后重置已结束的环境。
3. 更新速度指令，触发到期的间隔事件，计算新观测并维护历史。
4. 返回观测、奖励、终止标志、超时标志和附加信息。PPO 的向量环境包装再提供算法使用的接口。

**20:14–21:38** · 辅助管理器缓存历史动作和接触相关状态，用于平滑度、触地等奖励。Actor 历史的组织方式是先拼出当前帧，再沿时间维维护滑动窗口。由于重置发生在返回新观测之前，结束环境返回的观测可能属于下一回合。读训练代码时应追踪 `dones`、`time_outs` 和历史缓存的重置处理。

## 四、PPO、CE-Net 与 AMP 分别解决什么

**21:38–23:30** · 训练入口创建 `AMPOnPolicyRunner`，然后调用 `runner.learn()`。Runner 复用 on-policy 的采样与更新流程，算法 `PPO_AMP` 负责把 CE-Net 特征和 AMP 数据接入 PPO，Runner 还负责导出组合策略。

### CE-Net 从历史估计当前速度与隐特征

**23:30–25:24** · 课程引用 DreamWaQ 的显式、隐式估计思路。设 $$o_t$$ 是单帧策略观测，$$h_t=(o_{t-9},\ldots,o_t)$$ 是观测历史。编码器从 $$h_t$$ 估计基座线速度 $$\hat v_t$$，并产生隐变量的均值 $$\mu_t$$ 和对数方差 $$\ell_t$$。训练时通过重参数化采样。

$$
z_t=\mu_t+\exp(\ell_t/2)\odot\epsilon,
\qquad \epsilon\sim\mathcal N(0,I)
$$

Actor 接收 $$[o_t,\hat v_t,z_t]$$，在 DR02 配置中为 $$73+3+16=92$$ 维。Critic 接收自己的特权观测。解码器用隐特征预测下一步返回的观测目标 $$y_{t+1}$$。整理后的 CE-Net 损失如下。

$$
L_{\mathrm{CE}}=
w_v\,\mathrm{MSE}(\hat v_t,v_t)
+w_o\,\mathrm{MSE}(\hat y_{t+1},y_{t+1})
+\beta\,D_{\mathrm{KL}}\big(q(z\mid h_t)\,\|\,\mathcal N(0,I)\big)
$$

$$v_t$$ 监督显式速度估计，$$y_{t+1}$$ 监督隐特征的预测能力，KL 项约束潜变量分布。时间对齐要看 `act()` 和 `process_env_step()` 两处，模型输入取动作前的历史，预测目标取本步执行后的返回观测。推理时编码器用 $$\mu_t$$ 作为确定性的隐特征。

### AMP 用参考动作定义风格奖励

**25:24–26:46** · 判别器读的是一段运动历史，训练时将专家样本的目标分数设为 $$+1$$，策略样本设为 $$-1$$，并给专家输入加梯度惩罚以约束判别器。策略产生的运动越接近参考动作，越有机会获得较高的风格奖励。速度跟踪等环境奖励继续指定运动任务。

$$
L_{\mathrm{disc}}=
\tfrac12\mathbb E[(D(x_{\mathrm{expert}})-1)^2]
+\tfrac12\mathbb E[(D(x_{\mathrm{policy}})+1)^2]
$$

这是判别误差部分。总判别器损失还包含带权重的梯度惩罚。AMP 历史有独立的回放存储，专家运动由数据集加载器提供。

### PPO 用采样到的回报更新 Actor 与 Critic

**26:46–31:43** · 算法配置指定 Actor、Critic 的观测组、判别器、CE-Net、专家数据和对称设置。构建时要把 CE-Net 输出纳入 Actor 输入及 PPO 的 rollout 结构，AMP 历史使用独立存储。一次迭代分为三个阶段。

1. **收集。** `act()` 编码历史、采样动作并记录旧策略对数概率和价值。环境推进后，`process_env_step()` 保存奖励、结束信息和下一步观测目标，并记录 AMP 样本。
2. **算回报。** 用 Critic 估计价值，把采样片段反向算成优势与回报目标。源码显式处理超时的价值自举。
3. **小批量更新。** 用 PPO 策略与价值损失更新 Actor/Critic，用估计误差和 KL 更新 CE-Net，用判别误差和梯度惩罚更新 AMP 判别器。三组参数各用一套优化器。Rollout 中送给 Actor 的 CE-Net 特征经过 `detach()`。

补充一个 PPO 裁剪的手算。$$\rho_t=\pi_\theta(a_t\mid o_t,h_t)/\pi_{\mathrm{old}}(a_t\mid o_t,h_t)$$ 是同一动作的新旧概率之比，$$\hat A_t$$ 是优势。PPO 最大化下式的期望：

$$
\min\!\left(\rho_t\hat A_t,\;
\operatorname{clip}(\rho_t,1-\varepsilon,1+\varepsilon)\hat A_t\right)
$$

例如 $$\hat A_t=2$$、$$\varepsilon=0.2$$、$$\rho_t=1.3$$，两项分别为 2.6 和 2.4，取 2.4。继续提高这次正优势动作的概率比，目标也保持在 2.4。

## 五、左右镜像贯穿观测、动作与历史

**32:14–35:08** · 对称映射在 `mdp/symmetry/dr02.py`。左右腿互换之外，关节转轴、横向速度等分量还需要按各自坐标约定变号。

| 方法 | 计算方式 |
| --- | --- |
| 对称数据增强 | 将原样本与镜像样本拼成一批，镜像观测和动作，复制相应的回报、优势等标量，参与策略及价值损失 |
| 镜像损失 | 比较「策略在镜像观测上的输出」与「把原策略输出作镜像」得到的两个动作 |

记观测镜像为 $$M_o$$，历史镜像为 $$M_h$$，动作镜像为 $$M_a$$。镜像一致性希望确定性动作输出满足：

$$
\pi(M_o(o_t),M_h(h_t))\approx M_a(\pi(o_t,h_t))
$$

隐变量没有预先指定的左右映射，代码先镜像观测历史，再通过 CE-Net 重新编码。原转写将镜像损失记成 MSE，核对版本的 `ppo_amp.py` 使用 `l1_loss`，且默认配置启用数据增强、关闭镜像损失。增强分支中，均值、标准差及熵等统计在相应计算处取原样本部分。

## 六、从训练产物到 DR02 Pro 部署接口

**35:08–37:22** · `play.py` 使用的推理策略接收含 `policy` 和 `obs_history` 的观测字典。JIT／ONNX 导出包装器接收一段展平的历史，取最后 73 个数作为当前帧，然后用 CE-Net 编码历史、用 Actor 输出确定性动作。对这一版本，单样本 ONNX 输入为 730 个数，张量名为 `observation`，输出名为 `action`。

**37:22–39:17** · SDK 的 DR02 Pro 参考实现位于 `src/dr02_pro/state_machine/`，模型放在 `policy/`，行走策略逻辑可读 `run_policy/amp_policy_runner.hpp`。对应训练与部署时，核对历史长度和排列、观测缩放、关节映射、默认角、动作比例、PD 参数以及推理频率。视频中的状态机基准频率为 500 Hz，策略为 50 Hz，因此每 10 个状态机周期做一次推理。这里的 10 与训练中每策略步的 4 个物理子步分别来自两套时间基准。

官方训练入口如下，需先按仓库说明安装 Isaac Lab 和训练扩展。这里仅核对命令及配置，未运行训练或部署。

```bash
python scripts/reinforcement_learning/rsl_rl/train.py --task=Amp-Flat-Deeprobotics-DR02-v0 --headless
```

## 七、复习题

1. **为什么 Critic 可以使用真实基座线速度？** Critic 在仿真中估计价值。部署端从本体感知历史通过 CE-Net 估计速度，供 Actor 使用。
2. **为什么预测未来观测时要先调用环境一步？** 动作前的历史是输入，执行后返回的观测才构成下一步监督目标。
3. **为什么对称增强要重新编码历史？** 历史可以按已知的关节和坐标规则做镜像，潜向量的各维含义由网络学出。
4. **把训练的 4 直接用于 500 Hz 状态机，会发生什么？** 每 4 个状态机周期推理一次会得到 125 Hz，与训练的 50 Hz 不同。

## 来源

- [原始 B 站视频](https://www.bilibili.com/video/BV1E7bP6EEHY/) · [官方 YouTube 同讲](https://www.youtube.com/watch?v=xmptqd-LDUs)
- [训练仓库核对版本](https://github.com/DeepRoboticsLab/rl_training/tree/704ebfaa9312873f726906ec8b1cd960879a5a6d) · [SDK 的 DR02 Pro 说明](https://github.com/DeepRoboticsLab/deep-robotics-sdk2/blob/49184e07e0c4f9f6aa7a1e42dd3ad7b4c51f9f1e/src/dr02_pro/README.md)
- [DreamWaQ 论文](https://arxiv.org/abs/2301.10602) · [AMP 论文及项目页](https://xbpeng.github.io/projects/AMP/index.html)
- 视频简介中的前置课程：[四足运控](https://b23.tv/UoIqsFn) · [轮足运控](https://b23.tv/wlALirs)
