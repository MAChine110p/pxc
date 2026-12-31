---
title: CMU 10-414/714 深度学习系统 · 课程索引
layout: study-note
permalink: /blog/study-notes/systems-8451db4710/
course: CMU 10-414/714 · 深度学习系统
topic: 机器学习系统
---

讲师：Zico Kolter、Tianqi Chen（陈天奇）｜2022 年秋｜公开课（免费，无 CMU 学分）
主线：从零手写类 PyTorch 框架 **needle**，纯原生 Python + C/C++。

## 课程骨架

| 讲次 | 主题 | 笔记 | 官方讲义 |
|---|---|---|---|
| L1 | 课程导论：为什么要学深度学习系统 | [CMU 10-414 L1](/pxc/blog/study-notes/systems-f978711098/) | `L1/intro (1).pdf` |
| L2 | 机器学习基础与 softmax 回归 | [CMU 10-414 L2](/pxc/blog/study-notes/systems-60c6d4ecca/) | `L2/2-softmax_regression (1).pdf` |
| L3 | Manual Neural Networks / 反向传播：非线性假设类 → 两层网络 → $$G_i$$ 递推 | [CMU 10-414 L3](/pxc/blog/study-notes/systems-d56002c2e2/)（**讲义体**，概念与勘误以它为准）<br>[CMU 10-414 L3（P4 字幕实录版）](/pxc/blog/study-notes/systems-78b5618987/)（**字幕体**，带 `m:ss` 时间戳） | `L3/manual_neural_nets.pdf` |
| L4 | Automatic Differentiation：数值微分 → 符号微分 → 前向模式 → **反向模式（伴随、偏伴随、逆拓扑序）** → 扩展计算图 | [CMU 10-414 L4](/pxc/blog/study-notes/systems-5bd117f8ff/) | `L4/automatic_differentiation.pdf`（25 页） |
| L5 | Automatic Differentiation **Implementation**（把 L4 算法装进 `needle`） | 待整理（算法侧 L4 已覆盖） | — |
| L6+ | 优化（Optimization）/ NN 库抽象 / 归一化与 Dropout / CNN / GPU 与硬件加速 | 待整理 | `slides/fc_init_opt.pdf` 等 |

## 作业链路（环环相扣，必须按序）

| 作业 | 内容 | 对应笔记 |
|---|---|---|
| HW0 | softmax 回归 + 两层 NN + 手写反向传播（自查） | L2—L3 |
| HW1 | needle 自动微分框架（`Value`/`Tensor` + 逆拓扑序 `backward()`） | **L4 全讲 + L3 §8** |
| HW2 | 神经网络库（module / 优化器 / 数据加载） | L7 |
| HW3 | CPU 与 GPU（CUDA）线性代数后端 | L10—L13 |
| HW4 | CNN / RNN / Transformer 模型实现 | L11、L15—L17 |
| Final | 必须**扩展 needle**（新硬件后端、算子融合等），3 人组队 | — |

## 关键不变量（贯穿全课）

1. 所有监督学习算法 = **假设类 + 损失函数 + 优化过程**
2. $$\Theta \leftarrow \Theta - \alpha \nabla_\Theta f(\Theta)$$ —— 99% 的深度学习就是这一行
3. 框架核心 = 自动微分 + 梯度优化 + 高效矩阵乘法；2000 行可实现全栈
4. 不要把 softmax 放在网络输出层，输出保留 **logits**，softmax 属于损失
5. 矩阵化批量处理不是"数学好看"，而是系统效率的来源（小算子受内存带宽限制）
6. 反向传播 = **链式法则 + 智能缓存**；实现上只写 VJP（向量-雅可比积），永不构造完整雅可比
7. 层数按**权重矩阵个数**数：$$L$$ 个 $$W_i$$ ⟹ $$L+1$$ 个激活 $$Z_1,\dots,Z_{L+1}$$
8. 求梯度只有两条可用路线：**前向模式**（对每个输入各跑一遍）与**反向模式**（一遍拿到全部梯度）；深度学习几乎总是 $$K=1$$、$$N$$ 巨大 ⟹ 反向模式
9. 反向模式的正确性依赖**逆拓扑序 + 伴随求和**；一个节点被多条路径使用时，梯度必须**相加**而不是覆盖
10. 把反向过程也记成**计算图**（扩展计算图）⟹ 梯度的梯度免费、梯度图可被优化 —— 这是 HW1 后半段与可微编程的入口

## 素材状态（补稿/补讲义时看这里）

| 讲次 | 视频字幕稿 | 官方讲义 | 备注 |
|---|---|---|---|
| L1 | ✅ | ✅ `intro (1).pdf` | 时间戳版笔记 |
| L2 | ✅ | ✅ `2-softmax_regression (1).pdf` | 时间戳版笔记 |
| L3 | ✅ 已补（P4 字幕实录版） | ✅ `manual_neural_nets.pdf`（22 页，正文多为图片，已逐页 OCR 校对） | 讲义体 + 字幕体双版本并存 |
| L4 | ✅（P5 实录，含时间戳） | ✅ `automatic_differentiation.pdf`（25 页，可抽文本；p8—p14 已与笔记核对） | [CMU 10-414 L4](/pxc/blog/study-notes/systems-5bd117f8ff/) |
| L5+ | — | 官网 `dlsyscourse.org/slides/` 可下 | 讲义文件名见索引表 |

## 同步机制与避坑（2026-11-08 记）

本库由 **obsidian-git 插件**在后台定时 `auto-sync`（提交名形如 `auto-sync: YYYY-MM-DD HH:MM:SS` 或 `vault backup:`），并可能在**另一台设备**同时产生内容。命令行手工操作时注意：

1. **动手前先 `git fetch` + 比对分叉**：本地常有精修稿、远端有另一设备的 auto-sync 稿，直接 push 会被拒。
2. **别长时间留未提交改动**：obsidian-git 会抢工作区，出现过「刚写的文件被覆盖」的现象（归档目录被清空过一次，内容仍在 HEAD，`git checkout -- <路径>` 可恢复）。
3. **重复稿是常态**：同一讲可能被两台设备各写一遍（如 L3 讲义体 vs 字幕体、L4 vs 旧 L5 稿）。原则是**质量更高的一版进正式目录，另一版改名标注来源后并存或归档到 `.workbuddy-backup/`**，不直接删。
4. 冲突文件（`CMU 10-414 课程索引.md` 曾被远端删除过）一律**保留本地维护版**，再手动补回远端新增内容。

---

配套：短期目标 · 阶段复盘见 2026-11-08
