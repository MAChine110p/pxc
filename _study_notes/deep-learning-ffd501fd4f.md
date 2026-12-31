---
title: CS231n L04 · 反向传播
layout: study-note
permalink: /blog/study-notes/deep-learning-ffd501fd4f/
course: Stanford CS231n · 计算机视觉与深度学习
topic: 机器学习与深度学习
source_url: https://cs231n.github.io/optimization-2/
---

目录：

### 引言

动机。在本节中，我们将培养对反向传播的直观理解的专业能力，反向传播是一种通过递归应用链式法则来计算表达式梯度的方法。理解这一过程及其细微之处，对于你理解、有效开发、设计和调试神经网络至关重要。

问题陈述。本节研究的核心问题如下：给定某个函数 $$f \left(x\right)$$ ，其中 $$x$$ 是输入向量，我们感兴趣的是计算 $$f$$ 在 $$x$$ 处的梯度（即 $$\nabla f \left(x\right)$$ ）。

动机。回想一下，我们关注这个问题的主要原因是：在神经网络这一特定情形下， $$f$$ 将对应于损失函数（ $$L$$ ），而输入 $$x$$ 将由训练数据和神经网络权重组成。例如，损失可以是 SVM 损失函数，输入则同时包括训练数据 $$\left(x_{i} , y_{i}\right) , i = 1 \ldots N$$ 以及权重和偏置 $$W , b$$ 。请注意（正如机器学习中通常的情况），我们把训练数据视为给定且固定的，而把权重视为我们可以控制的变量。因此，尽管我们可以轻松地使用反向传播来计算输入样本 $$x_{i}$$ 上的梯度，但在实践中我们通常只计算参数的梯度（例如 $$W , b$$ ），以便用它来执行参数更新。然而，正如我们将在课程后续看到的那样， $$x_{i}$$ 上的梯度有时仍然有用，例如用于可视化以及解释神经网络可能在做什么。

如果你来上这门课，并且已经能够熟练地用链式法则推导梯度，我们仍然鼓励你至少浏览一下本节，因为它呈现了一种很少被展开的视角：把反向传播视为实值电路中的反向流动；你从中获得的任何洞见都可能在这门课中对你有所帮助。

### 简单表达式与梯度的解释

让我们从简单的例子开始，以便为更复杂的表达式建立记号与约定。考虑两个数 $$f \left(x , y\right) = x y$$ 的简单乘法函数。推导任一输入的偏导数只需简单的微积分：

$$
f(x,y) = x y \hspace{0.5in} \rightarrow \hspace{0.5in} \frac{\partial f}{\partial x} = y \hspace{0.5in} \frac{\partial f}{\partial y} = x
$$

解释。请记住导数告诉你的内容：它们表示函数在某个特定点附近无穷小区域内关于该变量的变化率：

$$
\frac{d f \left(x\right)}{d x} = \underset{h \rightarrow 0}{lim} \frac{f \left(x + h\right) - f \left(x\right)}{h}
$$

一个技术性说明是，左侧的除号与右侧的除号不同，并不是除法。相反，这种记号表示运算符 $$\frac{d}{d x}$$ 正作用于函数 $$f$$ ，并返回另一个函数（导数）。理解上述表达式的一个好方法是：当 $$h$$ 非常小时，函数可以被一条直线很好地近似，而导数就是这条直线的斜率。换句话说，每个变量上的导数告诉你整个表达式对其值的敏感程度。例如，如果 $$x = 4 , y = - 3$$ ，那么 $$f \left(x , y\right) = - 12$$ ，并且对 $$x$$

> 每个变量的导数告诉你整个表达式对其值的敏感度。

如前所述，梯度 $$\nabla f$$ 是偏导数构成的向量，因此我们有 $$\nabla f = \left[\frac{\partial f}{\partial x} , \frac{\partial f}{\partial y}\right] = \left[y , x\right]$$ 。尽管从技术上讲梯度是一个向量，但为简单起见，我们经常会使用“关于 x 的梯度”这样的说法，而不是技术上更准确的“关于 x 的偏导数”。

我们也可以推导加法运算的导数：

$$
f \left(x , y\right) = x + y \rightarrow \frac{\partial f}{\partial x} = 1 \frac{\partial f}{\partial y} = 1
$$

也就是说，无论 $$x , y$$ 的值是什么，两个 $$x,y$$ 上的导数都是 1。这是合理的，因为增大任一 $$x,y$$ 都会增大 ff 的输出，而该增大的速率与 x,yx,y 的实际值无关（不同于上面的乘法情形）。我们在这门课中会经常使用的最后一个函数是 max 运算：

$$
f \left(x , y\right) = max \left(x , y\right) \rightarrow \frac{\partial f}{\partial x} = 1 \left(x >= y\right) \frac{\partial f}{\partial y} = 1 \left(y >= x\right)
$$

也就是说，（次）梯度在较大的输入上为 1，在另一个输入上为 0。直观地说，如果输入是 $$x = 4 , y = 2$$ ，那么 max 为 4，并且该函数对 $$y$$ 的取值不敏感。也就是说，如果我们把它增加一个很小的量 $$h$$ ，函数仍会输出 4，因此梯度为零：没有影响。当然，如果我们对 $$y$$ 做很大的改变（例如大于 2），那么 $$f$$ 的值会改变，但导数并不能告诉我们这种大幅改变对函数输入的影响；它们只对输入上微小的、无穷小的改变提供信息，正如其定义中的 $$\underset{h \rightarrow 0}{lim}$$ 所表明的那样。

### 使用链式法则的复合表达式

现在让我们考虑涉及多个复合函数的更复杂表达式，例如 $$f \left(x , y , z\right) = \left(x + y\right) z$$ 。这个表达式仍然足够简单，可以直接求导，但我们将采用一种特定的方法来处理它，这有助于理解反向传播背后的直觉。特别要注意，这个表达式可以分解为两个表达式： $$q = x + y$$ 和 $$f = q z$$ 。此外，如上一节所示，我们知道如何分别计算这两个表达式的导数。 $$f$$ 只是 $$q$$ 和 $$z$$ 的乘法，所以 $$\frac{\partial f}{\partial q} = z , \frac{\partial f}{\partial z} = q$$ ，而 $$q$$ 是 $$x$$ 和 $$y$$ 的加法，所以 $$\frac{\partial q}{\partial x} = 1 , \frac{\partial q}{\partial y} = 1$$ 。然而，我们不一定关心中间值 $$q$$ 上的梯度—— $$\frac{\partial f}{\partial q}$$ 的值没有用。相反，我们最终感兴趣的是 $$f$$ 相对于其输入 $$x , y , z$$ 的梯度。链式法则告诉我们，将这些梯度表达式“链接”在一起的正确方式是通过乘法。例如， $$\frac{\partial f}{\partial x} = \frac{\partial f}{\partial q} \frac{\partial q}{\partial x}$$ 。在实践中，这只是两个分别持有这两个梯度的数字相乘。让我们用一个例子来看看：

```python
# set some inputs
x = -2; y = 5; z = -4

# perform the forward pass
q = x + y # q becomes 3
f = q * z # f becomes -12

# perform the backward pass (backpropagation) in reverse order:
# first backprop through f = q * z
dfdz = q # df/dz = q, so gradient on z becomes 3
dfdq = z # df/dq = z, so gradient on q becomes -4
dqdx = 1.0
dqdy = 1.0
# now backprop through q = x + y
dfdx = dfdq * dqdx  # The multiplication here is the chain rule!
dfdy = dfdq * dqdy
```

剩下的是变量 `[dfdx,dfdy,dfdz]` 的梯度，它告诉我们变量 `x,y,z` 对 `f` 的敏感度！这是反向传播最简单的例子。接下来，我们将使用更简洁的记号，省略 `df` 前缀。例如，我们将直接写 `dq` 而不是 `dfdq` ，并始终假设梯度是在最终输出上计算的。

这个计算也可以用电路图很好地可视化：
![](/pxc/assets/study-notes/e15ba4ec5d2868cb.webp)
其实还是要计算出来，在这里

<svg style="max-width: 420px" viewBox="0 0 420 220"><defs><marker id="arrowhead" refX="6" refY="2" markerWidth="6" markerHeight="4" orient="auto"><path d="M 0,0 V 4 L6,2 Z"></path></marker></defs><line x1="40" y1="30" x2="110" y2="30" stroke="black" stroke-width="1"></line><text x="45" y="24" font-size="16" fill="green">-2</text> <text x="45" y="47" font-size="16" fill="red">-4</text> <text x="35" y="24" font-size="16" text-anchor="end" fill="black">x</text> <line x1="40" y1="100" x2="110" y2="100" stroke="black" stroke-width="1"></line><text x="45" y="94" font-size="16" fill="green">5</text> <text x="45" y="117" font-size="16" fill="red">-4</text> <text x="35" y="94" font-size="16" text-anchor="end" fill="black">y</text> <line x1="40" y1="170" x2="110" y2="170" stroke="black" stroke-width="1"></line><text x="45" y="164" font-size="16" fill="green">-4</text> <text x="45" y="187" font-size="16" fill="red">3</text> <text x="35" y="164" font-size="16" text-anchor="end" fill="black">z</text> <line x1="210" y1="65" x2="280" y2="65" stroke="black" stroke-width="1"></line><text x="215" y="59" font-size="16" fill="green">3</text> <text x="215" y="82" font-size="16" fill="red">-4</text> <text x="205" y="59" font-size="16" text-anchor="end" fill="black">q</text> <circle cx="170" cy="65" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="170" y="70" font-size="20" fill="black" text-anchor="middle">+</text> <line x1="110" y1="30" x2="150" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="110" y1="100" x2="150" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="190" y1="65" x2="210" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="380" y1="117" x2="450" y2="117" stroke="black" stroke-width="1"></line><text x="385" y="111" font-size="16" fill="green">-12</text> <text x="385" y="134" font-size="16" fill="red">1</text> <text x="375" y="111" font-size="16" text-anchor="end" fill="black">f</text> <circle cx="340" cy="117" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="340" y="127" font-size="20" fill="black" text-anchor="middle">*</text><line x1="280" y1="65" x2="320" y2="117" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="110" y1="170" x2="320" y2="117" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="360" y1="117" x2="380" y2="117" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line></svg>

左侧的实值“电路”展示了该计算的视觉表示。前向传播从输入到输出计算值（以绿色显示）。然后反向传播从末端开始，递归地应用链式法则来计算梯度（以红色显示），一直传到电路的输入端。梯度可以被认为是在电路中向后流动。


### 反向传播的直观理解

注意，反向传播是一个优美的局部过程。电路图中的每个门都会接收一些输入，并能立即计算两件事：1. 它的输出值；2. 它的输出相对于其输入的局部梯度。注意，这些门可以完全独立地做到这一点，而无需了解它们所嵌入的完整电路的任何细节。然而，一旦前向传播结束，在反向传播期间，门最终会得知其输出值对整个电路最终输出的梯度。链式法则表明，门应该取该梯度，并将其乘入它通常为其所有输入计算的每个梯度中。

> 由于链式法则而产生的这种额外乘法（针对每个输入）可以将一个单一且相对无用的门变成复杂电路（例如整个神经网络）中的一个齿轮。

让我们通过再次参考该示例来直观理解其工作原理。加法门接收输入 \[-2, 5\] 并计算出输出 3。由于该门执行的是加法运算，因此其两个输入的局部梯度均为 +1。电路的其余部分计算出了最终值 -12。在反向传播过程中，链式法则会沿电路递归地向后应用，加法门（它是乘法门的一个输入）得知其输出的梯度为 -4。如果我们把电路拟人化，认为它希望输出更高的值（这有助于直观理解），那么我们可以认为电路“希望”加法门的输出更低（由于负号），并且以大小为 4 的力作用。为了继续递归并链接梯度，加法门取得该梯度，并将其乘到其所有输入的局部梯度上（使 x 和 y 上的梯度都变为 1 \* -4 = -4）。注意，这产生了预期效果：如果 x、y 减小（响应它们的负梯度），那么加法门的输出将减小，进而使乘法门的输出增大。

因此，反向传播可以看作是各个门之间相互通信（通过梯度信号），告知彼此它们希望自己的输出增大还是减小（以及强度如何），从而使最终输出值更高。

训练神经网络时，通常是要让损失 \(L\) 减小，因此更新参数时使用负梯度方向：

\[ \theta_{\text{new}} = \theta_{\text{old}} -\eta\frac{\partial L}{\partial\theta} \]

其中 \(\eta\) 是学习率。

记住一句话：局部梯度告诉你这个门自身如何影响输入和输出，链式法则则把局部梯度串起来，得到整个网络的梯度。

### 模块化：Sigmoid 示例

我们上面介绍的门相对来说是任意选择的。任何类型的可微函数都可以充当门，我们可以将多个门组合成一个门，或者在方便的时候将一个函数分解成多个门。让我们看另一个说明这一点的表达式：

$$
f \left(w , x\right) = \frac{1}{1 + e^{- \left(w_{0} x_{0} + w_{1} x_{1} + w_{2}\right)}}
$$

正如我们将在课程后面看到的那样，这个表达式描述了一个使用 sigmoid 激活函数的二维神经元（输入为 x，权重为 w）。但现在，我们只需非常简单地把它看作一个从输入 w、x 到单个数字的函数。该函数由多个门组成。除了上面已经描述的门（add、mul、max）之外，还有另外四个：

$$
f \left(x\right) = \frac{1}{x} \rightarrow \frac{d f}{d x} = - 1 / x^{2} f_{c} \left(x\right) = c + x \rightarrow \frac{d f}{d x} = 1 f \left(x\right) = e^{x} \rightarrow \frac{d f}{d x} = e^{x} f_{a} \left(x\right) = a x \rightarrow \frac{d f}{d x} = a
$$

其中函数 $$f_{c} , f_{a}$$ 分别将输入平移常数 $$c$$ 并将输入缩放常数 $$a$$ 。从技术上讲，这些是加法和乘法的特例，但我们在这里将它们作为（新的）一元门引入，因为我们不需要常数 $$c , a$$ 的梯度。完整的电路如下所示：

<svg style="max-width: 799px" viewBox="0 0 799 306"><g transform="scale(0.8)"><defs><marker id="arrowhead" refX="6" refY="2" markerWidth="6" markerHeight="4" orient="auto"><path d="M 0,0 V 4 L6,2 Z"></path></marker></defs><line x1="50" y1="30" x2="90" y2="30" stroke="black" stroke-width="1"></line><text x="55" y="24" font-size="16" fill="green">2.00</text> <text x="55" y="47" font-size="16" fill="red">-0.20</text> <text x="45" y="24" font-size="16" text-anchor="end" fill="black">w0</text> <line x1="50" y1="100" x2="90" y2="100" stroke="black" stroke-width="1"></line><text x="55" y="94" font-size="16" fill="green">-1.00</text> <text x="55" y="117" font-size="16" fill="red">0.39</text> <text x="45" y="94" font-size="16" text-anchor="end" fill="black">x0</text> <line x1="50" y1="170" x2="90" y2="170" stroke="black" stroke-width="1"></line><text x="55" y="164" font-size="16" fill="green">-3.00</text> <text x="55" y="187" font-size="16" fill="red">-0.39</text> <text x="45" y="164" font-size="16" text-anchor="end" fill="black">w1</text> <line x1="50" y1="240" x2="90" y2="240" stroke="black" stroke-width="1"></line><text x="55" y="234" font-size="16" fill="green">-2.00</text> <text x="55" y="257" font-size="16" fill="red">-0.59</text> <text x="45" y="234" font-size="16" text-anchor="end" fill="black">x1</text> <line x1="50" y1="310" x2="90" y2="310" stroke="black" stroke-width="1"></line><text x="55" y="304" font-size="16" fill="green">-3.00</text> <text x="55" y="327" font-size="16" fill="red">0.20</text> <text x="45" y="304" font-size="16" text-anchor="end" fill="black">w2</text> <line x1="170" y1="65" x2="210" y2="65" stroke="black" stroke-width="1"></line><text x="175" y="59" font-size="16" fill="green">-2.00</text> <text x="175" y="82" font-size="16" fill="red">0.20</text> <circle cx="130" cy="65" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="130" y="75" font-size="20" fill="black" text-anchor="middle">*</text> <line x1="90" y1="30" x2="110" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="90" y1="100" x2="110" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="150" y1="65" x2="170" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="170" y1="205" x2="210" y2="205" stroke="black" stroke-width="1"></line><text x="175" y="199" font-size="16" fill="green">6.00</text> <text x="175" y="222" font-size="16" fill="red">0.20</text> <circle cx="130" cy="205" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="130" y="215" font-size="20" fill="black" text-anchor="middle">*</text> <line x1="90" y1="170" x2="110" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="90" y1="240" x2="110" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="150" y1="205" x2="170" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="290" y1="135" x2="330" y2="135" stroke="black" stroke-width="1"></line><text x="295" y="129" font-size="16" fill="green">4.00</text> <text x="295" y="152" font-size="16" fill="red">0.20</text> <circle cx="250" cy="135" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="250" y="140" font-size="20" fill="black" text-anchor="middle">+</text> <line x1="210" y1="65" x2="230" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="210" y1="205" x2="230" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="270" y1="135" x2="290" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="410" y1="222" x2="450" y2="222" stroke="black" stroke-width="1"></line><text x="415" y="216" font-size="16" fill="green">1.00</text> <text x="415" y="239" font-size="16" fill="red">0.20</text> <circle cx="370" cy="222" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="370" y="227" font-size="20" fill="black" text-anchor="middle">+</text> <line x1="330" y1="135" x2="350" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="90" y1="310" x2="350" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="390" y1="222" x2="410" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="530" y1="222" x2="570" y2="222" stroke="black" stroke-width="1"></line><text x="535" y="216" font-size="16" fill="green">-1.00</text> <text x="535" y="239" font-size="16" fill="red">-0.20</text> <circle cx="490" cy="222" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="490" y="227" font-size="20" fill="black" text-anchor="middle">*-1</text> <line x1="450" y1="222" x2="470" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="510" y1="222" x2="530" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="650" y1="222" x2="690" y2="222" stroke="black" stroke-width="1"></line><text x="655" y="216" font-size="16" fill="green">0.37</text> <text x="655" y="239" font-size="16" fill="red">-0.53</text> <circle cx="610" cy="222" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="610" y="227" font-size="20" fill="black" text-anchor="middle">exp</text> <line x1="570" y1="222" x2="590" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="630" y1="222" x2="650" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="770" y1="222" x2="810" y2="222" stroke="black" stroke-width="1"></line><text x="775" y="216" font-size="16" fill="green">1.37</text> <text x="775" y="239" font-size="16" fill="red">-0.53</text> <circle cx="730" cy="222" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="730" y="227" font-size="20" fill="black" text-anchor="middle">+1</text> <line x1="690" y1="222" x2="710" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="750" y1="222" x2="770" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="890" y1="222" x2="930" y2="222" stroke="black" stroke-width="1"></line><text x="895" y="216" font-size="16" fill="green">0.73</text> <text x="895" y="239" font-size="16" fill="red">1.00</text> <circle cx="850" cy="222" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="850" y="227" font-size="20" fill="black" text-anchor="middle">1/x</text><line x1="810" y1="222" x2="830" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="870" y1="222" x2="890" y2="222" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line></g></svg>

具有 sigmoid 激活函数的二维神经元的示例电路。输入为 \[x0,x1\]，神经元的（可学习）权重为 \[w0,w1,w2\]。正如我们稍后将看到的，神经元计算与输入的点积，然后其激活值被 sigmoid 函数柔和地压缩到 0 到 1 的范围内。

在上面的例子中，我们看到一长串函数应用，它们作用于 w、x 点积的结果。这些操作所实现的函数称为 sigmoid 函数 $$\sigma \left(x\right)$$ 。事实证明，如果进行推导（在一个有趣的技巧部分中，我们在分子中加 1 再减 1），sigmoid 函数关于其输入的导数会简化。

$$
\sigma \left(x\right) = \frac{1}{1 + e^{- x}} \rightarrow \frac{d \sigma \left(x\right)}{d x} = \frac{e^{- x}}{\left(\right. 1 + e^{- x} \left.\right)^{2}} = \left(\frac{1 + e^{- x} - 1}{1 + e^{- x}}\right) \left(\frac{1}{1 + e^{- x}}\right) = \left(1 - \sigma \left(x\right)\right) \sigma \left(x\right)
$$

正如我们所看到的，梯度最终被简化，变得出奇地简单。例如，sigmoid 表达式在前向传播中接收输入 1.0 并计算出输出 0.73。上述推导表明，局部梯度将简单地是 (1 - 0.73) \* 0.73 ~= 0.2，正如电路之前所计算的那样（见上图），只不过这种方式会用单个、简单且高效的表达式来完成（并且数值问题更少）。因此，在任何真实的实际应用中，将这些操作组合成单个门将非常有用。让我们看看代码中这个神经元的反向传播：

```python
w = [2, -3, -3]  # 假设一些随机的权重和数据
x = [-1, -2]

# 前向传播
dot = w[0]*x[0] + w[1]*x[1] + w[2]
f = 1.0 / (1 + math.exp(-dot))  # sigmoid（Sigmoid）函数

# 反向传播（通过神经元进行反向传播）
ddot = (1 - f) * f  # dot 变量的梯度，使用 Sigmoid 函数的导数公式推导得到
dx = [w[0] * ddot, w[1] * ddot]  # 将梯度反向传播到输入 x
dw = [x[0] * ddot, x[1] * ddot, 1.0 * ddot]  # 将梯度反向传播到权重 w

# 完成！我们已经得到了计算图中各个输入的梯度
```

实现专业提示：分阶段反向传播。如上面的代码所示，在实践中，将前向传播分解为易于反向传播的阶段总是很有帮助的。例如，这里我们创建了一个中间变量 `dot` ，它保存 `w` 和 `x` 之间点积的输出。在反向传播期间，我们然后依次（按相反顺序）计算相应的变量（例如 `ddot` ，最终是 `dw, dx` ），这些变量保存这些变量的梯度。

本节的要点是，反向传播如何执行的细节，以及我们将前向函数的哪些部分视为门，都只是便利性问题。意识到表达式中哪些部分具有容易计算的局部梯度是有帮助的，这样它们就可以用最少的代码和工作量串联起来。

### 实践中的反向传播：分阶段计算

让我们用另一个例子来看看。假设我们有一个如下形式的函数：

$$
f \left(x , y\right) = \frac{x + \sigma \left(y\right)}{\sigma \left(x\right) + \left(\right. x + y \left.\right)^{2}}
$$

需要说明的是，这个函数完全没有实际用途，也不清楚为什么你会想要计算它的梯度，除了它是实践中反向传播的一个很好的例子这一事实之外。必须强调，如果你着手对 $$x$$ 或 $$y$$ 进行求导，最终会得到非常庞大且复杂的表达式。然而，事实证明这样做完全没有必要，因为我们不需要写出一个显式的函数来计算梯度。我们只需要知道如何计算它。下面是我们如何组织这样一个表达式的前向传播：

```python
x = 3  # 示例输入值
y = -4

# 前向传播
sigy = 1.0 / (1 + math.exp(-y))  # 分子中的 sigmoid 函数  #(1)
num = x + sigy                  # 分子                        #(2)
sigx = 1.0 / (1 + math.exp(-x)) # 分母中的 sigmoid 函数  #(3)
xpy = x + y                     # x 与 y 的和                 #(4)
xpysqr = xpy**2                 # x 与 y 的和的平方           #(5)
den = sigx + xpysqr             # 分母                        #(6)
invden = 1.0 / den              # 分母的倒数                  #(7)
f = num * invden                # 计算最终结果                         #(8)
```

呼，到表达式结束时我们已经完成了前向传播的计算。请注意，我们组织代码的方式使其包含多个中间变量，每个中间变量都只是我们已经知道其局部梯度的简单表达式。因此，计算反向传播过程很容易：我们将反向遍历，对于前向传播沿途的每个变量（ `sigy, num, sigx, xpy, xpysqr, den, invden` ），我们都会有同一个变量，但以 `d` 开头，它将保存电路输出相对于该变量的梯度。此外，请注意我们反向传播中的每一部分都会涉及计算该表达式的局部梯度，并将其与该表达式上的梯度通过乘法进行链式组合。对于每一行，我们还标出了它对应前向传播的哪一部分：

```python
# 反向传播：f = num * invden
dnum = invden       # 分子 num 的梯度                         #(8)
dinvden = num       # invden 的梯度                            #(8)

# 反向传播：invden = 1.0 / den
dden = (-1.0 / (den**2)) * dinvden  # den 的梯度               #(7)

# 反向传播：den = sigx + xpysqr
dsigx = (1) * dden       # sigx 的梯度                         #(6)
dxpysqr = (1) * dden     # xpysqr 的梯度                       #(6)

# 反向传播：xpysqr = xpy**2
dxpy = (2 * xpy) * dxpysqr  # xpy 的梯度                       #(5)

# 反向传播：xpy = x + y
dx = (1) * dxpy  # x 的梯度                                    #(4)
dy = (1) * dxpy  # y 的梯度                                    #(4)

# 反向传播：sigx = 1.0 / (1 + math.exp(-x))
dx += ((1 - sigx) * sigx) * dsigx  # 注意这里使用 +=！           #(3)

# 反向传播：num = x + sigy
dx += (1) * dnum       # 累加来自 num 的 x 的梯度                #(2)
dsigy = (1) * dnum     # sigy 的梯度                           #(2)

# 反向传播：sigy = 1.0 / (1 + math.exp(-y))
dy += ((1 - sigy) * sigy) * dsigy  # 累加来自 sigy 的 y 的梯度   #(1)

# 完成！终于算完了
```

注意以下几点：

缓存前向传播变量。为了计算反向传播，拥有一些在前向传播中使用过的变量非常有帮助。在实践中，你应该这样组织代码：缓存这些变量，并使它们在反向传播期间可用。如果这太困难，也可以（但很浪费）重新计算它们。

梯度在分叉处相加。前向表达式多次涉及变量 x、y，因此当我们执行反向传播时，必须注意使用 `+=` 而不是 `=` 来累加这些变量上的梯度（否则我们会将其覆盖）。这遵循微积分中的多变量链式法则，该法则指出，如果一个变量分支到电路的不同部分，那么回流到它的梯度将相加。

### 反向流中的模式

有趣的是，在许多情况下，反向流动的梯度可以在直观层面上进行解释。例如，神经网络中最常用的三个门（add、mul、max）在反向传播期间的作用都有非常简单的解释。考虑这个示例电路：

<svg style="max-width: 460px" viewBox="0 0 460 290"><g transform="scale(1)"><defs><marker id="arrowhead" refX="6" refY="2" markerWidth="6" markerHeight="4" orient="auto"><path d="M 0,0 V 4 L6,2 Z"></path></marker></defs><line x1="50" y1="30" x2="90" y2="30" stroke="black" stroke-width="1"></line><text x="55" y="24" font-size="16" fill="green">3.00</text> <text x="55" y="47" font-size="16" fill="red">-8.00</text> <text x="45" y="24" font-size="16" text-anchor="end" fill="black">x</text> <line x1="50" y1="100" x2="90" y2="100" stroke="black" stroke-width="1"></line><text x="55" y="94" font-size="16" fill="green">-4.00</text> <text x="55" y="117" font-size="16" fill="red">6.00</text> <text x="45" y="94" font-size="16" text-anchor="end" fill="black">y</text> <line x1="50" y1="170" x2="90" y2="170" stroke="black" stroke-width="1"></line><text x="55" y="164" font-size="16" fill="green">2.00</text> <text x="55" y="187" font-size="16" fill="red">2.00</text> <text x="45" y="164" font-size="16" text-anchor="end" fill="black">z</text> <line x1="50" y1="240" x2="90" y2="240" stroke="black" stroke-width="1"></line><text x="55" y="234" font-size="16" fill="green">-1.00</text> <text x="55" y="257" font-size="16" fill="red">0.00</text> <text x="45" y="234" font-size="16" text-anchor="end" fill="black">w</text> <line x1="170" y1="65" x2="210" y2="65" stroke="black" stroke-width="1"></line><text x="175" y="59" font-size="16" fill="green">-12.00</text> <text x="175" y="82" font-size="16" fill="red">2.00</text> <circle cx="130" cy="65" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="130" y="75" font-size="20" fill="black" text-anchor="middle">*</text> <line x1="90" y1="30" x2="110" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="90" y1="100" x2="110" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="150" y1="65" x2="170" y2="65" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="170" y1="205" x2="210" y2="205" stroke="black" stroke-width="1"></line><text x="175" y="199" font-size="16" fill="green">2.00</text> <text x="175" y="222" font-size="16" fill="red">2.00</text> <circle cx="130" cy="205" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="130" y="210" font-size="20" fill="black" text-anchor="middle">max</text> <line x1="90" y1="170" x2="110" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="90" y1="240" x2="110" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="150" y1="205" x2="170" y2="205" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="290" y1="135" x2="330" y2="135" stroke="black" stroke-width="1"></line><text x="295" y="129" font-size="16" fill="green">-10.00</text> <text x="295" y="152" font-size="16" fill="red">2.00</text> <circle cx="250" cy="135" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="250" y="140" font-size="20" fill="black" text-anchor="middle">+</text> <line x1="210" y1="65" x2="230" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="210" y1="205" x2="230" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="270" y1="135" x2="290" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="410" y1="135" x2="450" y2="135" stroke="black" stroke-width="1"></line><text x="415" y="129" font-size="16" fill="green">-20.00</text> <text x="415" y="152" font-size="16" fill="red">1.00</text> <circle cx="370" cy="135" fill="white" stroke="black" stroke-width="1" r="20"></circle><text x="370" y="140" font-size="20" fill="black" text-anchor="middle">*2</text><line x1="330" y1="135" x2="350" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line><line x1="390" y1="135" x2="410" y2="135" stroke="black" stroke-width="1" marker-end="url(#arrowhead)"></line></g></svg>

一个示例电路，展示了反向传播在反向传递期间为计算输入上的梯度所执行操作的直观含义。Sum 操作将其梯度均等地分配给所有输入。Max 操作将梯度路由到较大的输入。Multiply 门接收输入激活值，交换它们并乘以其梯度。

以上图为例，我们可以看到：

加法门总是取其输出上的梯度，并将其等量分配给所有输入，无论这些输入在前向传播时的值是多少。这是因为加法运算的局部梯度就是 +1.0，因此所有输入上的梯度将完全等于输出上的梯度，因为它会乘以 x1.0（并保持不变）。在上面的示例电路中，请注意 + 门将 2.00 的梯度等量且不变地路由到它的两个输入。

最大值门会路由梯度。与加法门将梯度不变地分配给所有输入不同，最大值门将梯度（不变地）只分配给其中一个输入（在前向传播期间具有最高值的输入）。这是因为最大值门的局部梯度对于最高值为 1.0，对于所有其他值为 0.0。在上面的示例电路中，最大值运算将 2.00 的梯度路由到变量 z，它的值高于 w，而 w 上的梯度保持为零。

乘法门解释起来稍微不那么容易。它的局部梯度是输入值（只是交换了位置），并且在链式法则中会乘以它输出上的梯度。在上面的示例中，x 上的梯度是 -8.00，即 -4.00 x 2.00。

反直觉效应及其后果。请注意，如果乘法门的一个输入非常小，而另一个非常大，那么乘法门会做出某种略微反直觉的事情：它会给较小的输入分配相对巨大的梯度，而给较大的输入分配极小的梯度。请注意，在权重与输入进行点积 $$w^{T} x_{i}$$ （相乘）的线性分类器中，这意味着数据的尺度会影响权重梯度的幅值。例如，如果你在预处理期间将所有输入数据示例 $$x_{i}$$ 乘以 1000，那么权重的梯度将大 1000 倍，你就必须将学习率降低相应倍数来补偿。这就是为什么预处理非常重要，有时其影响还很微妙！而对梯度如何流动建立直观理解，可以帮助你调试其中一些情况。

### 向量化操作的梯度

以上各节讨论的是单个变量，但所有概念都可以直接推广到矩阵和向量运算。不过，必须更加注意维度和转置操作。

矩阵-矩阵乘法的梯度。最棘手的操作可能是矩阵-矩阵乘法（它推广了所有矩阵-向量和向量-向量乘法操作）：

```python
# forward pass
W = np.random.randn(5, 10)
X = np.random.randn(10, 3)
D = W.dot(X)

# now suppose we had the gradient on D from above in the circuit
dD = np.random.randn(*D.shape) # same shape as D
dW = dD.dot(X.T) #.T gives the transpose of the matrix
dX = W.T.dot(dD)
```

提示：使用维度分析！注意，你不需要记住 `dW` 和 `dX` 的表达式，因为根据维度很容易重新推导它们。例如，我们知道权重 `dW` 上的梯度在计算后必须与 `W` 的大小相同，并且它必须依赖于 `X` 和 `dD` 的矩阵乘法（当两个 `X,W` 都是单个数字而不是矩阵时也是如此）。要使维度匹配，总是恰好有一种方式可以实现这一点。例如， `X` 的大小为 \[10 x 3\]， `dD` 的大小为 \[5 x 3\]，因此如果我们想要 `dW` ，并且 `W` 的形状为 \[5 x 10\]，那么实现这一点的唯一方式就是使用 `dD.dot(X.T)` ，如上所示。

使用小型、明确的例子。有些人起初可能会觉得为某些向量化表达式推导梯度更新很困难。我们的建议是显式地写出一个最小的向量化示例，在纸上推导梯度，然后将该模式推广到其高效的向量化形式。

Erik Learned-Miller 还撰写了一篇更长的相关文档，介绍如何对矩阵/向量求导，你可能会觉得有帮助。可在此处找到。

### 总结

- 我们建立了关于梯度含义的直觉：它们在计算电路中如何反向流动，以及它们如何传达电路的哪一部分应该增大或减小、以多大的力度变化，才能使最终输出更高。
- 我们讨论了分阶段计算对于反向传播实际实现的重要性。你总是希望将函数分解为可以轻松推导局部梯度的模块，然后用链式法则将它们串联起来。关键在于，你几乎永远不想把这些表达式写在纸上并完整地进行符号求导，因为你从不需要输入变量梯度的显式数学方程。因此，将表达式分解为多个阶段，使你可以独立地对每个阶段求导（这些阶段将是矩阵向量乘法、max 操作或 sum 操作等），然后逐步通过变量进行反向传播。

在下一节中，我们将开始定义神经网络，而反向传播将使我们能够高效地计算损失函数相对于其参数的梯度。换句话说，我们现在已经准备好训练神经网络了，而这门课程中概念上最困难的部分已经过去了！ConvNet 届时将只是小小的一步。
