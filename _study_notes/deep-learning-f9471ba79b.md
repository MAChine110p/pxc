---
title: 1.1速查手册
layout: study-note
permalink: /blog/study-notes/deep-learning-f9471ba79b/
course: 李沐动手学深度学习
topic: 机器学习与深度学习
---

## 1. 创建 Tensor

```python
import torch
```

最常见的几种：

```python
torch.tensor([1, 2, 3])
```

把 Python 数据转换成 Tensor。

```python
torch.arange(0, 10)
```

生成：

```text
[0, 1, 2, ..., 9]
```

```python
torch.zeros(2, 3)
torch.ones(2, 3)
```

创建全 0 / 全 1 张量。

```python
torch.randn(2, 3)
```

生成形状为 `(2, 3)` 的随机张量。

你可以简单记：

```text
tensor()   已经有数据 → 转成 Tensor
arange()   想按数字规律生成
zeros()    全 0
ones()     全 1
randn()    随机数
```

---

## 2. 查看 Tensor

```python
x.shape
```

查看形状。

例如：

```python
x = torch.arange(40).reshape(2, 5, 4)
print(x.shape)
```

结果：

```text
torch.Size([2, 5, 4])
```

对应：

```text
轴0 → 2
轴1 → 5
轴2 → 4
```

也可以：

```python
x.numel()
```

查看元素总数。

```python
x.dtype
```

查看数据类型。

```python
x.device
```

查看 Tensor 在 CPU 还是 GPU。

---

# 3. reshape：改变形状

```python
x.reshape(2, 5, 4)
```

把原来的 Tensor 改成 `2 × 5 × 4`。

前提：

```text
元素总数必须相同
```

例如：

```python
torch.arange(40).reshape(2, 20)
torch.arange(40).reshape(4, 10)
torch.arange(40).reshape(2, 5, 4)
```

都可以，因为：

```text
40 = 2×20 = 4×10 = 2×5×4
```

---

# 4. 基本运算

```python
x + y
x - y
x * y
x / y
x ** 2
```

注意：

```python
x * y
```

是**逐元素乘法**，不是矩阵乘法。

例如：

```python
x = torch.tensor([1, 2, 3])
y = torch.tensor([4, 5, 6])

x * y
```

结果：

```text
[4, 10, 18]
```

---

# 5. 矩阵乘法

PyTorch 中常见：

```python
torch.matmul(A, B)
```

或者：

```python
A @ B
```

例如：

```python
A @ B
```

表示矩阵乘法。

所以一定区分：

```text
*      → 逐元素乘
@      → 矩阵乘
matmul → 矩阵乘
```

---

# 6. 向量乘矩阵

```python
torch.mv(A, x)
```

其中：

```text
A → matrix
x → vector
```

例如：

```python
A = torch.tensor([[1., 2.],
                  [3., 4.]])

x = torch.tensor([5., 6.])

torch.mv(A, x)
```

就是：

```text
A × x
```

---

# 7. sum / mean

```python
x.sum()
```

所有元素求和。

```python
x.mean()
```

所有元素求平均。

例如：

```python
x = torch.tensor([1., 2., 3.])

x.sum()      # 6
x.mean()     # 2
```

也可以指定轴：

```python
x.sum(dim=0)
```

这里的核心概念是：

> `dim` 表示“沿哪个轴进行计算”。

例如：

```python
x = torch.tensor([[1, 2],
                  [3, 4]])
```

```python
x.sum(dim=0)
```

结果：

```text
[4, 6]
```

因为是在轴 0 上压缩：

```text
1 + 3 = 4
2 + 4 = 6
```

而：

```python
x.sum(dim=1)
```

得到：

```text
[3, 7]
```

---

# 8. norm：求范数

```python
torch.linalg.norm(x)
```

计算范数。

最常见的是 L2 范数：

```python
torch.linalg.norm(x, ord=2)
```

例如：

```python
x = torch.tensor([3., 4.])

torch.linalg.norm(x, ord=2)
```

得到：

```text
5
```

因为：

32+42=5\sqrt{3^2+4^2}=5

---

# 9. 广播 Broadcasting

例如：

```python
x = torch.tensor([[1, 2],
                  [3, 4]])

y = torch.tensor([10, 20])

x + y
```

PyTorch 会自动把：

```text
[10, 20]
```

看成每一行都加一次：

```text
[11, 22]
[13, 24]
```

所以你看到两个形状不同的 Tensor 还能运算，不一定是错误，可能是在发生 broadcasting。

---

# 10. requires_grad：要求梯度

如果希望 PyTorch 追踪一个变量：

```python
x = torch.tensor([1., 2., 3.], requires_grad=True)
```

那么 PyTorch 会记录与 `x` 有关的计算。

例如：

```python
x = torch.tensor([1., 2., 3.], requires_grad=True)

y = x * x
z = y.sum()
```

此时计算关系可以理解成：

```text
x → y → z
```

PyTorch 会建立计算图。

---

# 11. backward()

```python
z.backward()
```

意思是：

> 从 `z` 开始进行反向传播，计算梯度。

例如：

```python
x = torch.tensor([1., 2., 3.], requires_grad=True)

y = x * x
z = y.sum()

z.backward()
```

然后：

```python
x.grad
```

结果：

```text
tensor([2., 4., 6.])
```

因为：

z=x12+x22+x32z=x_1^2+x_2^2+x_3^2

所以：

∂z∂x=[2x1,2x2,2x3]=[2,4,6]\frac{\partial z}{\partial x} = [2x_1,2x_2,2x_3] = [2,4,6]

---

# 12. x.grad

```python
x.grad
```

表示：

> 当前保存的、关于 `x` 的梯度。

例如：

```python
x.grad
```

可能得到：

```text
tensor([2., 4., 6.])
```

注意：

```python
x
```

和：

```python
x.grad
```

不是一个东西。

```text
x      → 原来的变量
x.grad → x 的梯度
```

---

# 13. 梯度会累积

这是你最近特别容易碰到的一个点。

例如：

```python
x = torch.tensor([1., 2.], requires_grad=True)

y = x.sum()
y.backward()

print(x.grad)
```

得到：

```text
tensor([1., 1.])
```

如果再次：

```python
y = x.sum()
y.backward()
```

梯度会继续加：

```text
tensor([2., 2.])
```

所以通常在新的反向传播前：

```python
x.grad.zero_()
```

把旧梯度清零。

完整模式经常是：

```python
x.grad.zero_()

y = ...
y.backward()

print(x.grad)
```

---

# 14. 为什么是 zero_()

```python
x.grad.zero_()
```

最后的 `_` 是 PyTorch 一个非常常见的约定。

一般表示：

> **原地修改（in-place）**

例如：

```python
x.zero_()
```

直接把 `x` 改成全 0。

而：

```python
x.zero()
```

通常不是这样使用的。

你现在可以先把：

```text
xxx_()
```

理解成：

> “直接修改原来的 Tensor”。

---

# 15. 非标量 Tensor 调用 backward()

如果：

```python
y = x * x
```

那么 `y` 往往不是一个标量，而是一个向量。

这时候不能简单：

```python
y.backward()
```

而需要提供 gradient：

```python
y.backward(torch.ones(len(x)))
```

或者更常见：

```python
y.sum().backward()
```

两者本质是在计算：

∑iyi\sum_i y_i

然后对它求梯度。

所以你可以先记住：

```text
标量 y：
y.backward()

向量 y：
y.sum().backward()
```

---

# 16. detach()

这是你最近正在学的重点。

```python
u = y.detach()
```

作用：

> 得到一个和 `y` 共享数据、但是与原计算图断开的 Tensor。

例如：

```python
x = torch.tensor(1., requires_grad=True)

y = x * 2
u = y.detach()
z = u * x

z.backward()
```

计算图可以理解成：

```text
x ──→ y
      ↓
      u    ← 这里被 detach
      ↓
      z ←── x
```

所以反向传播时：

```text
z → u
```

这条路不会继续通过 `u` 回到 `y`。

但：

```text
z → x
```

仍然存在。

你可以把：

```python
detach()
```

先记成：

> **切断梯度传播，但不复制数据。**

---

# 17. shape 和 dim 的区别

这个很容易混。

```python
x.shape
```

是在问：

> Tensor 有多大？

例如：

```text
(2, 3, 4)
```

而：

```python
dim=0
```

是在问：

> 沿哪个轴进行计算？

所以：

```python
x.shape
```

和：

```python
x.sum(dim=0)
```

是两个完全不同的概念。

---

# 18. squeeze / unsqueeze

这两个以后也经常遇到。

```python
x.unsqueeze(0)
```

增加一个维度。

例如：

```text
(3,)
```

变成：

```text
(1, 3)
```

而：

```python
x.squeeze()
```

去掉大小为 `1` 的维度。

例如：

```text
(1, 3)
```

变成：

```text
(3,)
```

可以先记：

```text
unsqueeze → 加维度
squeeze   → 去掉 1 维
```

---

# 19. dtype

查看：

```python
x.dtype
```

例如：

```text
torch.float32
torch.float64
torch.int64
```

手动指定：

```python
x = torch.tensor([1, 2, 3], dtype=torch.float32)
```

机器学习中最常见的通常是：

```python
torch.float32
```

注意整数 Tensor 和浮点 Tensor 在某些运算、神经网络计算中不能随便混。

---

# 20. CPU / GPU

检查 GPU：

```python
torch.cuda.is_available()
```

把 Tensor 放到 GPU：

```python
x = x.to("cuda")
```

或者：

```python
x = x.cuda()
```

CPU：

```python
x = x.to("cpu")
```

比较推荐统一写：

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

x = x.to(device)
```

---

# 21. Python 控制流里照样可以求梯度

你刚刚学的这个例子：

```python
def f(a):
    b = a * 2

    while b.norm() < 1000:
        b = b * 2

    if b.sum() > 0:
        c = b
    else:
        c = 100 * b

    return c
```

只要这些运算是在 PyTorch Tensor 上进行：

```python
a = torch.randn(size=(), requires_grad=True)

d = f(a)
d.backward()

print(a.grad)
```

PyTorch 依然能够沿实际执行过的计算路径进行反向传播。

所以：

```text
PyTorch 自动微分
≠ 只能处理简单公式
```

Python 的：

```text
if
while
for
函数调用
```

也可以参与构建计算图。

---

# 22. 你现在最应该记住的“核心模板”

你目前学 D2L，可以把大量代码归纳成下面这个模式：

```python
import torch

x = torch.tensor([1., 2., 3.], requires_grad=True)

# 前向计算
y = x * x
z = y.sum()

# 反向传播
z.backward()

# 查看梯度
print(x.grad)
```

如果要重新计算：

```python
x.grad.zero_()

y = ...
z = ...

z.backward()

print(x.grad)
```

如果某一步不想让梯度继续传播：

```python
u = y.detach()
```

如果 `y` 不是标量：

```python
y.sum().backward()
```

---

# 最后给你一张“脑内速记表”

|写法|含义|
|---|---|
|`torch.tensor()`|根据已有数据创建 Tensor|
|`torch.arange()`|按规律生成 Tensor|
|`torch.zeros()`|全 0|
|`torch.ones()`|全 1|
|`torch.randn()`|随机 Tensor|
|`.shape`|看形状|
|`.numel()`|看元素总数|
|`.dtype`|看数据类型|
|`.reshape()`|改变形状|
|`*`|逐元素乘|
|`@`|矩阵乘|
|`torch.matmul()`|矩阵乘|
|`torch.mv()`|矩阵 × 向量|
|`.sum()`|求和|
|`.mean()`|平均值|
|`torch.linalg.norm()`|范数|
|`dim=0`|沿轴 0 计算|
|`requires_grad=True`|记录梯度|
|`.backward()`|反向传播|
|`.grad`|查看梯度|
|`.grad.zero_()`|梯度清零|
|`.detach()`|切断梯度路径|
|`.unsqueeze()`|增加维度|
|`.squeeze()`|删除大小为 1 的维度|
|`.to(device)`|移动到 CPU/GPU|

对你目前这个阶段来说，真正需要熟练到“看到就知道”的其实就是这几个：

```python
torch.tensor()
torch.arange()
.reshape()
.sum()
.mean()
.norm()
@ / matmul
.requires_grad
.backward()
.grad
.grad.zero_()
.detach()
```

这套基本就覆盖了你现在 D2L 预备知识、自动微分这一阶段的大部分 PyTorch 语法。
