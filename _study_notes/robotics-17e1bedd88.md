---
title: 1.2操作综述
layout: study-note
permalink: /blog/study-notes/robotics-17e1bedd88/
course: 具身科研
topic: 机器人学习
---

### 1. 先理解：什么叫“操作”

机器人操作（Manipulation）就是：

> **机器人通过机械臂、灵巧手等，对环境中的物体进行有目的的物理交互。**

例如：

**看到杯子 → 理解杯子在哪里 → 决定怎么抓 → 生成手臂运动 → 控制关节 → 抓住杯子**

所以它和自动驾驶有点类似：

- 自动驾驶：**看路 → 理解 → 决策 → 控制汽车**
- 机器人操作：**看物体 → 理解 → 决策 → 控制机械臂**

区别是机器人操作和物体发生的是非常直接的物理接触，所以对**精度、碰撞、力控制、安全性**要求更高。文章也特别强调了物理可行性、实时性和安全性。
# 2. 文章最重要的“四层架构”

这是你最应该记住的部分。

文章把整个系统分成：

> **① 感知与编码 → ② 潜在学习 → ③ 策略学习 → ④ 执行与安全** [GitHub](https://github.com/Xbotics-Embodied-AI-club/Xbotics-Embodied-Guide/blob/main/docs/1-embodied-overview/1.2-%E6%93%8D%E4%BD%9C%E7%BB%BC%E8%BF%B0.md)

可以把它理解成：

```
摄像头/触觉/IMU
      ↓
   我看到了什么？
      ↓
  表征 / Latent
      ↓
   我应该怎么做？
      ↓
     Policy
      ↓
   具体动作轨迹
      ↓
    Controller
      ↓
机械臂真正运动
```

这是整篇文章的主线。
# 3. 第一层：感知 Perception

机器人首先要“看懂”环境。

输入可能有：

- RGB 摄像头
- RGB-D
- 点云
- 触觉
- 力传感器
- IMU
- 关节角度
- 关节速度
- 音频

例如机器人要完成：

> “把桌上的红色杯子拿起来。”

摄像头可能得到：

```
RGB图像
↓
红色杯子
↓
杯子的空间位置
↓
杯子的姿态
```

但是问题来了：

**原始图片不能直接拿来控制机械臂。**

所以需要下一层——**表征（Representation）**。
# 4. 第二层：Representation / Latent

这是这篇文章里面比较容易让初学者困惑的地方。

简单理解：

> **把复杂的现实世界压缩成 AI 容易处理的“内部表示”。**

例如：

原始图片：

```
一张 640×480 的 RGB 图片
```

经过视觉编码器：

```
Image
 ↓
Vision Encoder
 ↓
一个几百维/上千维的向量
```

这个向量里面包含：

```
物体是什么
在哪里
形状
姿态
环境状态
与任务相关的信息
```

文章提到的 R3M、VIP、VC-1 等，本质上都在研究：

> **怎样从视觉/视频/机器人轨迹中学习一个对机器人有用的 representation。** [GitHub](https://github.com/Xbotics-Embodied-AI-club/Xbotics-Embodied-Guide/blob/main/docs/1-embodied-overview/1.2-%E6%93%8D%E4%BD%9C%E7%BB%BC%E8%BF%B0.md)

你可以把它理解成：

**视觉模型负责把“世界”翻译成机器人策略能够理解的语言。**

# 5. 为什么需要 Latent？

举个例子。

假设机器人每天面对：

```
红杯子
蓝杯子
玻璃杯
马克杯
塑料杯
```

如果策略直接死记每张图片：

```
看到这张图 → 手移动到 x=...
```

换一个杯子就可能崩。

更好的方式是学习：

```
这个东西 = 杯子
抓取点 = 杯子上方
目标 = 把杯子移动到水槽
```

这就是从：

**像素 → 语义/几何表征**

也就是文章说的“可迁移表示”。
# 6. 第三层：Policy——真正的“大脑”

到了这里才真正进入：

> **机器人到底应该怎么行动？**

Policy 可以理解成：

也就是：

> 给我当前状态 \(s\)，我告诉你应该采取什么动作 \(a\)。

例如：

```
看到杯子
 ↓
Policy
 ↓
机械臂向右移动 5cm
 ↓
向下移动 10cm
 ↓
夹爪闭合
```

所以：

**Representation = “我现在看到了什么”**

**Policy = “我接下来应该做什么”**

这是非常重要的区别。
# 7. 为什么文章突然讲 Transformer、Diffusion、Flow、Mamba？

因为这些都是：

> **学习 Policy 的不同方法。**

文章列出了几条主要路线：

### ① Transformer / 自回归 Policy

例如：

**RT-1 → RT-2 → OpenVLA**

核心思想类似：

```
观察
 ↓
Transformer
 ↓
动作
```

RT-2 更进一步，把互联网中的视觉—语言知识迁移到机器人控制中；OpenVLA 则是开放的 VLA 基线。[GitHub](https://github.com/Xbotics-Embodied-AI-club/Xbotics-Embodied-Guide/blob/main/docs/1-embodied-overview/1.2-%E6%93%8D%E4%BD%9C%E7%BB%BC%E8%BF%B0.md)

---

### ② Diffusion Policy

这是你现在应该重点理解的。

传统 Policy 可能：

```
输入图片
 ↓
网络
 ↓
输出一个动作
```

但机器人动作往往不是唯一答案。

例如：

> “拿起杯子。”

可以：

```
从左边抓
从右边抓
从前面抓
```

都是合理的。

所以动作本身具有：

> **多模态（multi-modal）**

Diffusion Policy 的思想就是：

> **学习“合理动作分布”，然后从这个分布中生成动作轨迹。**

简单理解：

```
随机噪声
 ↓
逐步去噪
 ↓
合理的机器人动作轨迹
```

例如：

```
t0: 手在这里
t1: 手往右
t2: 手往右下
t3: 接近杯子
t4: 抓取
```

因此 Diffusion Policy 不只是输出：

![](/pxc/assets/study-notes/82c4ad520ca90e99.png)

而往往是在生成一段：
![](/pxc/assets/study-notes/1776278462435c95.png)

也就是**动作序列 / trajectory**。
# 8. Flow Matching 是什么？

可以先把它和 Diffusion 放在一起理解。

两者都在做：

> **从一个简单分布逐渐生成复杂的动作分布。**

粗略理解：

```
Diffusion
随机噪声
   ↓
一步一步去噪
   ↓
动作

Flow Matching
随机噪声
   ↓
学习一条连续流
   ↓
动作
```

文章认为 Flow Matching 是 Diffusion Policy 的重要发展方向之一，并列举了 FLOWER、FlowPolicy、Streaming Flow Policy 等工作。
