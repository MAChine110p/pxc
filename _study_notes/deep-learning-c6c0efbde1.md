---
title: CS231n L02 · 图像分类与线性分类器
layout: study-note
permalink: /blog/study-notes/deep-learning-c6c0efbde1/
course: Stanford CS231n · 计算机视觉与深度学习
topic: 机器学习与深度学习
source_url: https://cs231n.github.io/linear-classify/
---

目录：

## Linear Classification

In the last section we introduced the problem of Image Classification, which is the task of assigning a single label to an image from a fixed set of categories. Moreover, we described the k-Nearest Neighbor (kNN) classifier which labels images by comparing them to (annotated) images from the training set. As we saw, kNN has a number of disadvantages:

- The classifier must *remember* all of the training data and store it for future comparisons with the test data. This is space inefficient because datasets may easily be gigabytes in size.
- Classifying a test image is expensive since it requires a comparison to all training images.

**Overview**. We are now going to develop a more powerful approach to image classification that we will eventually naturally extend to entire Neural Networks and Convolutional Neural Networks. The approach will have two major components: a **score function** that maps the raw data to class scores, and a **loss function** that quantifies the agreement between the predicted scores and the ground truth labels. We will then cast this as an optimization problem in which we will minimize the loss function with respect to the parameters of the score function.

### Parameterized mapping from images to label scores

The first component of this approach is to define the score function that maps the pixel values of an image to confidence scores for each class. We will develop the approach with a concrete example. As before, let’s assume a training dataset of images $$x_i \in R^D$$, each associated with a label $$y_{i}$$. Here $$i = 1 \ldots N$$ and $$y_{i} \in 1 \ldots K$$. That is, we have **N** examples (each with a dimensionality **D**) and **K** distinct categories. For example, in CIFAR-10 we have a training set of **N** = 50,000 images, each with **D** = 32 x 32 x 3 = 3072 pixels, and **K** = 10, since there are 10 distinct classes (dog, cat, car, etc). We will now define the score function $$f : R^{D} \mapsto R^{K}$$ that maps the raw image pixels to class scores.

**Linear classifier.** In this module we will start out with arguably the simplest possible function, a linear mapping:

$$
f(x_i, W, b) =  W x_i + b
$$

In the above equation, we are assuming that the image $$x_{i}$$ has all of its pixels flattened out to a single column vector of shape \[D x 1\]. The matrix **W** (of size \[K x D\]), and the vector **b** (of size \[K x 1\]) are the **parameters** of the function. In CIFAR-10, $$x_{i}$$ contains all pixels in the i-th image flattened into a single \[3072 x 1\] column, **W** is \[10 x 3072\] and **b** is \[10 x 1\], so 3072 numbers come into the function (the raw pixel values) and 10 numbers come out (the class scores). The parameters in **W** are often called the **weights**, and **b** is called the **bias vector** because it influences the output scores, but without interacting with the actual data $$x_{i}$$. However, you will often hear people use the terms *weights* and *parameters* interchangeably.

There are a few things to note:

- First, note that the single matrix multiplication $$W x_{i}$$ is effectively evaluating 10 separate classifiers in parallel (one for each class), where each classifier is a row of **W**.
- Notice also that we think of the input data $$\left(x_{i} , y_{i}\right)$$ as given and fixed, but we have control over the setting of the parameters **W,b**. Our goal will be to set these in such way that the computed scores match the ground truth labels across the whole training set. We will go into much more detail about how this is done, but intuitively we wish that the correct class has a score that is higher than the scores of incorrect classes.
- An advantage of this approach is that the training data is used to learn the parameters **W,b**, but once the learning is complete we can discard the entire training set and only keep the learned parameters. That is because a new test image can be simply forwarded through the function and classified based on the computed scores.
- Lastly, note that classifying the test image involves a single matrix multiplication and addition, which is significantly faster than comparing a test image to all training images.

> Foreshadowing: Convolutional Neural Networks will map image pixels to scores exactly as shown above, but the mapping ( f ) will be more complex and will contain more parameters.

### Interpreting a linear classifier

Notice that a linear classifier computes the score of a class as a weighted sum of all of its pixel values across all 3 of its color channels. Depending on precisely what values we set for these weights, the function has the capacity to like or dislike (depending on the sign of each weight) certain colors at certain positions in the image. For instance, you can imagine that the “ship” class might be more likely if there is a lot of blue on the sides of an image (which could likely correspond to water). You might expect that the “ship” classifier would then have a lot of positive weights across its blue channel weights (presence of blue increases score of ship), and negative weights in the red/green channels (presence of red/green decreases the score of ship).

![](https://cs231n.github.io/assets/imagemap.jpg)

An example of mapping an image to class scores. For the sake of visualization, we assume the image only has 4 pixels (4 monochrome pixels, we are not considering color channels in this example for brevity), and that we have 3 classes (red (cat), green (dog), blue (ship) class). (Clarification: in particular, the colors here simply indicate 3 classes and are not related to the RGB channels.) We stretch the image pixels into a column and perform matrix multiplication to get the scores for each class. Note that this particular set of weights W is not good at all: the weights assign our cat image a very low cat score. In particular, this set of weights seems convinced that it's looking at a dog.

**Analogy of images as high-dimensional points.** Since the images are stretched into high-dimensional column vectors, we can interpret each image as a single point in this space (e.g. each image in CIFAR-10 is a point in 3072-dimensional space of 32x32x3 pixels). Analogously, the entire dataset is a (labeled) set of points.

Since we defined the score of each class as a weighted sum of all image pixels, each class score is a linear function over this space. We cannot visualize 3072-dimensional spaces, but if we imagine squashing all those dimensions into only two dimensions, then we can try to visualize what the classifier might be doing:

![](https://cs231n.github.io/assets/pixelspace.jpeg)

Cartoon representation of the image space, where each image is a single point, and three classifiers are visualized. Using the example of the car classifier (in red), the red line shows all points in the space that get a score of zero for the car class. The red arrow shows the direction of increase, so all points to the right of the red line have positive (and linearly increasing) scores, and all points to the left have a negative (and linearly decreasing) scores.

As we saw above, every row of $$W$$ is a classifier for one of the classes. The geometric interpretation of these numbers is that as we change one of the rows of $$W$$, the corresponding line in the pixel space will rotate in different directions. The biases $$b$$, on the other hand, allow our classifiers to translate the lines. In particular, note that without the bias terms, plugging in $$x_{i} = 0$$ would always give score of zero regardless of the weights, so all lines would be forced to cross the origin.

**Interpretation of linear classifiers as template matching.** Another interpretation for the weights $$W$$ is that each row of $$W$$ corresponds to a *template* (or sometimes also called a *prototype*) for one of the classes. The score of each class for an image is then obtained by comparing each template with the image using an *inner product* (or *dot product*) one by one to find the one that “fits” best. With this terminology, the linear classifier is doing template matching, where the templates are learned. Another way to think of it is that we are still effectively doing Nearest Neighbor, but instead of having thousands of training images we are only using a single image per class (although we will learn it, and it does not necessarily have to be one of the images in the training set), and we use the (negative) inner product as the distance instead of the L1 or L2 distance.

![](https://cs231n.github.io/assets/templates.jpg)

Skipping ahead a bit: Example learned weights at the end of learning for CIFAR-10. Note that, for example, the ship template contains a lot of blue pixels as expected. This template will therefore give a high score once it is matched against images of ships on the ocean with an inner product.

Additionally, note that the horse template seems to contain a two-headed horse, which is due to both left and right facing horses in the dataset. The linear classifier *merges* these two modes of horses in the data into a single template. Similarly, the car classifier seems to have merged several modes into a single template which has to identify cars from all sides, and of all colors. In particular, this template ended up being red, which hints that there are more red cars in the CIFAR-10 dataset than of any other color. The linear classifier is too weak to properly account for different-colored cars, but as we will see later neural networks will allow us to perform this task. Looking ahead a bit, a neural network will be able to develop intermediate neurons in its hidden layers that could detect specific car types (e.g. green car facing left, blue car facing front, etc.), and neurons on the next layer could combine these into a more accurate car score through a weighted sum of the individual car detectors.

**Bias trick.** Before moving on we want to mention a common simplifying trick to representing the two parameters $$W , b$$ as one. Recall that we defined the score function as:

$$
f \left(x_{i} , W , b\right) = W x_{i} + b
$$

As we proceed through the material it is a little cumbersome to keep track of two sets of parameters (the biases $$b$$ and weights $$W$$) separately. A commonly used trick is to combine the two sets of parameters into a single matrix that holds both of them by extending the vector $$x_{i}$$ with one additional dimension that always holds the constant $$1$$ - a default *bias dimension*. With the extra dimension, the new score function will simplify to a single matrix multiply:

$$
f \left(x_{i} , W\right) = W x_{i}
$$

With our CIFAR-10 example, $$x_{i}$$ is now \[3073 x 1\] instead of \[3072 x 1\] - (with the extra dimension holding the constant 1), and $$W$$ is now \[10 x 3073\] instead of \[10 x 3072\]. The extra column that $$W$$ now corresponds to the bias $$b$$. An illustration might help clarify:

![](https://cs231n.github.io/assets/wb.jpeg)

偏置技巧的图示。进行矩阵乘法然后加上偏置向量（左侧）等价于向所有输入向量添加一个常数为 1 的偏置维度，并将权重矩阵扩展 1 列——即偏置列（右侧）。因此，如果我们通过向所有向量追加 1 来预处理数据，我们只需学习一个单一的权重矩阵，而不是分别持有权重和偏置的两个矩阵。

图像数据预处理。简单提一下，在上面的示例中，我们使用了原始 像素 值（范围从\[0…255\]）。在 机器学习 中，对输入特征始终进行归一化是一种非常常见的做法（在图像的情况下，每个 像素 都被视为一个特征）。特别重要的是，通过从每个特征中减去均值来使数据居中。在图像的情况下，这相当于计算训练图像的平均图像，并从每张图像中减去它，从而得到 像素 范围大约在\[-127…127\]之间的图像。进一步常见的预处理是缩放每个输入特征，使其值范围在\[-1, 1\]之间。其中，零均值居中可以说更为重要，但我们必须等到理解梯度下降的动态之后才能给出其理由。

### 损失函数

在上一节中，我们定义了一个从 像素 值到 类 别分数的函数，该函数由一组权重 $$W$$ 参数化。此外，我们看到我们无法控制数据 $$\left(x_{i} , y_{i}\right)$$ （它是固定且给定的），但我们可以控制这些权重，并且我们希望设置它们，使得预测的 类 别分数与训练数据中的真实标签一致。

例如，回到猫的示例图像及其在“猫”、“狗”和“船”类别上的分数，我们看到该示例中的特定权重集完全不好：我们输入了描绘猫的像素，但猫的分数与其他类别相比非常低（-96.8）（狗分数 437.9 和船分数 61.95）。我们将用损失函数（有时也称为代价函数或目标函数）来衡量我们对这类结果的不满。直观地说，如果我们对训练数据的分类做得很差，损失就会很高；如果我们做得很好，损失就会很低。

#### 多类支持向量机损失

定义损失函数细节的方法有几种。作为第一个例子，我们将首先介绍一种常用的损失，称为多 类 支持向量机（SVM）损失。SVM 损失的设定方式是，SVM“希望”每张图像的正确 类 别得分比不正确 类 别高出某个固定间隔 $$\Delta$$ 。注意，像我们上面那样将损失函数拟人化有时会很有帮助：SVM“希望”得到某种结果，意思是该结果会带来更低的损失（这是好事）。

现在让我们更精确地说明。回想一下，对于第 i 个样本，我们给定图像 $$x_{i}$$ 的像素和标签 $$y_{i}$$ ，该标签指定了正确 类 别的索引。得分函数接收像素并计算 类 别得分向量 $$f \left(x_{i} , W\right)$$ ，我们将其缩写为 $$s$$ （scores 的简称）。例如，第 j 个 类 别的得分就是第 j 个元素： $$s_{j} = f \left(\right. x_{i} , W \left.\right)_{j}$$ 。那么，第 i 个样本的多 类 SVM 损失形式化如下：

$$
L_{i} = \underset{j \neq y_{i}}{\sum} max \left(0 , s_{j} - s_{y_{i}} + \Delta\right)
$$

示例。让我们通过一个例子来展开说明它是如何工作的。假设我们有三个 类 ，它们接收到的分数为 $$s = \left[13 , - 7 , 11\right]$$ ，并且第一个 类 是真实 类 （即 $$y_{i} = 0$$ ）。同时假设 $$\Delta$$ （一个我们很快会更详细讨论的超参数）为 10。上面的表达式对所有不正确的 类 （ $$j \neq y_{i}$$ ）求和，因此我们得到两项：

$$
L_{i} = max \left(0 , - 7 - 13 + 10\right) + max \left(0 , 11 - 13 + 10\right)
$$

你可以看到，第一项给出零，因为 \[-7 - 13 + 10\] 得到一个负数，随后通过 $$m a x \left(0 , -\right)$$ 函数被阈值截断为零。对于这一对，我们得到零损失，因为正确 类 别的分数（13）比不正确 类 别的分数（-7）至少高出间隔 10。事实上，差值为 20，这远大于 10，但 SVM 只关心差值至少为 10；任何超过间隔的额外差值都会通过 max 操作被截断为零。第二项计算 \[11 - 13 + 10\]，结果为 8。也就是说，即使正确 类 别的分数高于不正确 类 别（13 > 11），它也没有高出所期望的间隔 10。差值只有 2，这就是为什么损失结果为 8（即差值还需要高出多少才能满足间隔）。总之，SVM 损失函数希望正确 类 别 $$y_{i}$$ 的分数至少比不正确 类 别的分数大 $$\Delta$$ （delta）。如果不是这样，我们就会累积损失。

注意，在这个特定 模块 中，我们使用的是线性评分函数（ $$f \left(x_{i} ; W\right) = W x_{i}$$ ），因此我们也可以用这种等价形式重写损失函数：

$$
L_{i} = \underset{j \neq y_{i}}{\sum} max \left(0 , w_{j}^{T} x_{i} - w_{y_{i}}^{T} x_{i} + \Delta\right)
$$

其中 $$w_{j}$$ 是 $$W$$ 的第 j 行被重塑为一列后的结果。然而，一旦我们开始考虑更复杂形式的评分函数 $$f$$ ，情况就不一定如此了。

在本节结束之前，我们最后提到的一个术语是，零处的阈值 $$m a x \left(0 , -\right)$$ 函数通常被称为合页损失。你有时会听说人们改用平方合页损失 SVM（或 L2-SVM），它使用形式 $$m a x \left(\right. 0 , - \left.\right)^{2}$$ ，对违反边距的惩罚更强（二次惩罚而非线性惩罚）。未平方的版本更为标准，但在某些数据集上，平方合页损失可能效果更好。这可以通过交叉验证来确定。

> 损失函数量化了我们对训练集上预测结果的不满程度

![](https://cs231n.github.io/assets/margin.jpg)

多类支持向量机“希望”正确类别的得分比其他所有得分至少高出 delta 的边界。如果任何类别的得分落在红色区域内（或更高），那么就会累积损失。否则损失将为零。我们的目标是找到能够同时满足训练数据中所有样本的这一约束，并使总损失尽可能低的权重。

正则化。我们上面介绍的损失函数存在一个缺陷。假设我们有一个数据集和一组参数 W，它们能正确分 类 每个样本（即所有得分都满足所有边界，并且对所有 i 都有 $$L_{i} = 0$$ ）。问题在于，这组 W 不一定是唯一的：可能存在许多相似的 W 都能正确分 类 这些样本。一个简单的观察方法是，如果某些参数 W 能正确分 类 所有样本（因此每个样本的损失为零），那么这些参数的任意倍数 $$\lambda W$$ ，其中 $$\lambda > 1$$ ，也会给出零损失，因为这种变换会均匀地拉伸所有得分幅度，因此也会拉伸它们的绝对差值。例如，如果正确 类 别与最近的错误 类 别之间的得分差为 15，那么将 W 的所有元素乘以 2 会使新的差值为 30。

换句话说，我们希望 编码 对某一组权重 W 相对于其他权重的某种偏好，以消除这种歧义。我们可以通过在损失函数中扩展一个正则化惩罚项 $$R \left(W\right)$$ 来做到这一点。最常见的正则化惩罚是平方 L2 范数，它通过对所有参数逐元素施加二次惩罚来抑制较大的权重：

$$
R \left(W\right) = \underset{k}{\sum} \underset{l}{\sum} W_{k , l}^{2}
$$

在上面的表达式中，我们对 $$W$$ 的所有平方元素求和。注意，正则化函数不是数据的函数，它仅基于权重。加入正则化惩罚项后，就构成了完整的多类支持向量机损失，它由两个组件组成：数据损失（即所有样本上的平均损失 $$L_{i}$$ ）和正则化损失。也就是说，完整的多类 SVM 损失变为：

$$
L = \underset{\text{data loss}}{\underbrace{\frac{1}{N} \underset{i}{\sum} L_{i}}} + \underset{\text{regularization loss}}{\underbrace{\lambda R \left(W\right)}}
$$

或者将其展开为完整形式：

$$
L = \frac{1}{N} \underset{i}{\sum} \underset{j \neq y_{i}}{\sum} \left[max \left(\right. 0 , f \left(\right. x_{i} ; W \left.\right)_{j} - f \left(x_{i} ; W \left.\right)_{y_{i}} + \Delta\right)\right] + \lambda \underset{k}{\sum} \underset{l}{\sum} W_{k , l}^{2}
$$

其中 $$N$$ 是训练样本的数量。如你所见，我们将正则化惩罚项加到损失目标上，并由超参数 $$\lambda$$ 加权。没有简单的方法来 设置 这个超参数，通常通过交叉验证来确定。

除了我们上面提供的动机之外，加入正则化惩罚项还有许多可取的性质，其中许多我们将在后面的章节中再次讨论。例如，事实证明，加入 L2 惩罚项会带来 SVM 中令人满意的最大间隔性质（如果你感兴趣，请参阅 CS229 讲义以了解完整细节）。

最吸引人的 属性 是，惩罚大权重往往能改善泛化能力，因为这意味着没有任何一个输入维度能够仅凭自身对分数产生非常大的影响。例如，假设我们有某个输入向量 $$x = \left[1 , 1 , 1 , 1\right]$$ 和两个权重向量 $$w_{1} = \left[1 , 0 , 0 , 0\right]$$ 、 $$w_{2} = \left[0.25 , 0.25 , 0.25 , 0.25\right]$$ 。那么 $$w_{1}^{T} x = w_{2}^{T} x = 1$$ ，因此两个权重向量得到相同的点积，但 $$w_{1}$$ 的 L2 惩罚为 1.0，而 $$w_{2}$$ 的 L2 惩罚仅为 0.25。因此，根据 L2 惩罚，权重向量 $$w_{2}$$ 会更受青睐，因为它实现了更低的 regularization loss。直观地说，这是因为 $$w_{2}$$ 中的权重更小且更分散。由于 L2 惩罚偏好更小且更分散的权重向量，最终的分 类 器被鼓励以较小的程度考虑所有输入维度，而不是强烈地考虑少数几个输入维度。正如我们将在课程后面看到的，这种效果可以改善分 类 器在测试图像上的泛化性能，并减少过拟合。

请注意，偏置项没有同样的效果，因为与权重不同，它们并不控制某个输入维度影响力的强度。因此，通常只对权重 $$W$$ 进行正则化，而不对偏置项 $$b$$ 进行正则化。然而，在实践中这通常被证明效果可以忽略不计。最后，请注意，由于正则化惩罚，我们永远无法在所有样本上实现恰好为 0.0 的损失，因为这只有在 $$W = 0$$ 这种病态 设置 下才可能实现。

代码。以下是用 Python 实现的损失函数（不含正则化），分别以非向量化和半向量化形式给出：

```python
def L_i(x, y, W):
    """
    非向量化版本：计算单个样本 (x, y) 的多分类 SVM 损失。

    - x 是一个表示图像的列向量（例如 CIFAR-10 中为 3073 x 1），
      第 3073 个位置附加了偏置维度（即偏置技巧）。
    - y 是一个整数，表示正确类别的索引
      （例如 CIFAR-10 中的 0 到 9）。
    - W 是权重矩阵（例如 CIFAR-10 中为 10 x 3073）。
    """
    delta = 1.0  # 间隔参数，后续章节会进一步介绍

    scores = W.dot(x)  # scores 的形状为 10 x 1，表示每个类别的得分
    correct_class_score = scores[y]  # 获取正确类别的得分

    D = W.shape[0]  # 类别总数，例如 10
    loss_i = 0.0

    for j in range(D):  # 遍历所有类别
        if j == y:
            # 跳过正确类别，只计算错误类别的损失
            continue

        # 累加第 i 个样本的损失
        loss_i += max(0, scores[j] - correct_class_score + delta)

    return loss_i


def L_i_vectorized(x, y, W):
    """
    更快的半向量化实现。

    半向量化是指：对于单个样本，该实现不包含任何 for 循环；
    但在这个函数外部，遍历所有样本时仍然存在一个循环。
    """
    delta = 1.0
    scores = W.dot(x)

    # 使用一次向量运算，计算所有类别的间隔损失
    margins = np.maximum(0, scores - scores[y] + delta)

    # 在第 y 个位置，scores[y] - scores[y] 相互抵消，
    # 因此该位置的间隔值为 delta。
    # 但我们不希望计算正确类别的损失，
    # 只考虑错误类别的间隔损失。

    margins[y] = 0  # 将正确类别对应的损失设为 0
    loss_i = np.sum(margins)  # 将所有类别的损失相加

    return loss_i


def L(X, y, W):
    """
    完全向量化的实现。

    - X 包含所有训练样本，每一列代表一个样本
      （例如 CIFAR-10 中的形状为 3073 x 50000）。
    - y 是一个由整数构成的数组，指定每个样本的正确类别
      （例如长度为 50000 的数组）。
    - W 是权重矩阵（例如形状为 10 x 3073）。

    # 在不使用任何 for 循环的情况下，
    # 计算 X 中所有样本的损失。

    # 具体实现留给读者在作业中完成。
    """
```

本节得出的结论是，SVM 损失采用一种特定的方法来衡量训练数据上的预测与真实标签之间的一致性。此外，在训练集上做出好的预测等价于最小化损失。

> 我们现在要做的，就是找到一种方法来求出使损失最小化的权重。

### 实际考虑

设置 Delta。注意，我们略过了超参数 $$\Delta$$ 及其 设置 。它应该被设为什么值，我们是否必须对它进行交叉验证？事实证明，这个超参数在所有情况下都可以安全地设为 $$\Delta = 1.0$$ 。超参数 $$\Delta$$ 和 $$\lambda$$ 看起来像是两个不同的超参数，但实际上它们都控制同一个权衡：目标函数中数据损失与正则化损失之间的权衡。理解这一点的关键在于，权重 $$W$$ 的大小会直接影响分数（因此也会影响它们的差值）：当我们缩小 $$W$$ 中的所有值时，分数差值会变小；而当我们放大权重时，分数差值都会变大。因此，分数之间间隔的精确值（例如 $$\Delta = 1$$ 或 $$\Delta = 100$$ ）在某种意义上没有意义，因为权重可以任意缩小或拉伸这些差值。所以，唯一真正的权衡是我们允许权重增长到多大（通过正则化强度 $$\lambda$$ ）。

与二分 类 支持向量机的关系。你可能是带着二分 类 支持向量机的经验来上这门课的，其中第 i 个样本的损失可以写成：

$$
L_{i} = C max \left(0 , 1 - y_{i} w^{T} x_{i}\right) + R \left(W\right)
$$

其中 $$C$$ 是一个超参数，且 $$y_{i} \in \left\{- 1 , 1\right\}$$ 。你可以确信，当只有两个类时，本节中提出的公式将二分类 SVM 作为特例包含在内。也就是说，如果我们只有两个类，那么损失就退化为上面所示的二分类 SVM。此外，该公式中的 $$C$$ 与我们公式中的 $$\lambda$$ 控制相同的权衡，并通过倒数关系 $$C \propto \frac{1}{\lambda}$$ 相关联。

附注：原始问题中的优化。如果你在学习本课程之前已经了解过 SVM，你可能也听说过核、对偶、SMO 算法 等。在本课程中（就像一般的神经网络一样），我们将始终以无约束的原始形式处理优化目标。这些目标中有许多在技术上不可微（例如 max(x,y) 函数就不可微，因为它在 x=y 处有一个折点），但在实践中这不是问题，通常使用次梯度。

附注：其他多 类 SVM 形式。值得注意的是，本节介绍的多 类 SVM 是在多个 类 别上构造 SVM 的少数方法之一。另一种常用形式是一对多（One-Vs-All，OVA）SVM，它为每个 类 别与所有其他 类 别训练一个独立的二分 类 SVM。相关但在实践中较少见到的是全对全（All-vs-All，AVA）策略。我们的形式遵循 Weston and Watkins 1999（pdf）版本，它比 OVA 更强大（在这个意义上：你可以构造多 类 数据集，使该版本能够实现零数据损失，而 OVA 不能。如有兴趣，详见论文）。你可能看到的最后一种形式是结构化 SVM，它最大化正确 类 别的分数与得分最高的错误次优 类 别分数之间的间隔。理解这些形式之间的差异超出了本课程的范围。这些笔记中介绍的这个版本在实践中使用是稳妥的选择，但可以说最简单的 OVA 策略很可能也同样有效（Rikin et al. 2004 在 In Defense of One-Vs-All Classification（pdf）中也如此论证）。

### Softmax 分类器

事实证明，SVM 是两种常见分 类 器之一。另一种流行的选择是 Softmax 分 类 器，它使用不同的损失函数。如果你之前听说过二分 类 Logistic Regression 分 类 器，那么 Softmax 分 类 器就是它向多分 类 的推广。与 SVM 将输出 $$f \left(x_{i} , W\right)$$ 视为每个 类 的（未校准且可能难以解释的）分数不同，Softmax 分 类 器给出了稍微更直观的输出（归一化的 类 概率），并且还具有我们稍后将描述的概率解释。在 Softmax 分 类 器中，函数映射 $$f \left(x_{i} ; W\right) = W x_{i}$$ 保持不变，但我们现在将这些分数解释为每个 类 的未归一化对数概率，并将 hinge loss 替换为具有以下形式的 cross-entropy loss：

$$
L_{i} = - log \left(\frac{e^{f_{y_{i}}}}{\underset{j}{\sum} e^{f_{j}}}\right) \text{or equivalently} L_{i} = - f_{y_{i}} + log \underset{j}{\sum} e^{f_{j}}
$$

这里我们使用记号 $$f_{j}$$ 来表示 类 分数向量 $$f$$ 的第 j 个元素。和之前一样，数据集的总损失是所有训练样本上 $$L_{i}$$ 的均值，再加上正则化项 $$R \left(W\right)$$ 。函数 $$f_{j} \left(z\right) = \frac{e^{z_{j}}}{\underset{k}{\sum} e^{z_{k}}}$$ 被称为 softmax 函数：它接受一个任意实数值分数向量（在 $$z$$ 中），并将其压缩为一个取值在零到一之间且总和为一的向量。涉及 softmax 函数的完整 cross-entropy loss 如果你第一次看到，可能会觉得有些吓人，但它其实相对容易理解其动机。

信息论视角。 “真实”分布 $$p$$ 与估计分布 $$q$$ 之间的交叉熵定义为：

$$
H \left(p , q\right) = - \underset{x}{\sum} p \left(x\right) log q \left(x\right)
$$

因此，Softmax 分 类 器最小化估计的 类 概率（如上文所示的 $$q = e^{f_{y_{i}}} / \underset{j}{\sum} e^{f_{j}}$$ ）与“真实”分布之间的交叉熵，在这种解释中，真实分布是所有概率质量都集中在正确 类 上的分布（即 $$p = \left[0 , \ldots 1 , \ldots , 0\right]$$ 在第 $$y_{i}$$ 个位置包含单个 1）。此外，由于交叉熵可以写成熵与 Kullback-Leibler 散度之和的形式 $$H \left(p , q\right) = H \left(p\right) + D_{K L} \left(p \left|\right. \left|\right. q\right)$$ ，而 delta 函数 $$p$$ 的熵为零，这也等价于最小化两个分布之间的 KL 散度（一种距离度量）。换句话说，交叉熵目标希望预测分布将其全部质量都放在正确答案上。

$$
P \left(y_{i} \mid x_{i} ; W\right) = \frac{e^{f_{y_{i}}}}{\underset{j}{\sum} e^{f_{j}}}
$$

可以将其解释为在给定图像 $$x_{i}$$ 并由 $$W$$ 参数化的情况下，分配给正确标签 $$yi$$ 的（归一化）概率。要理解这一点，请记住 Softmax 分 类 器将输出向量 $$f$$ 中的分数解释为未归一化的对数概率。因此，对这些量取指数就得到（未归一化的）概率，而除法执行归一化，使概率之和为一。在概率解释中，我们因此是在最小化正确 类 的负对数似然，这可以解释为执行最大似然估计（MLE）。这种观点的一个很好的特点是，我们现在还可以将完整损失函数中的正则化项 R(W)R(W) 解释为来自权重矩阵 WW 上的高斯先验，其中我们执行的不是 MLE，而是最大后验（MAP）估计。我们提到这些解释是为了帮助你的直觉，但这一推导的完整细节超出了本课程的范围。

实际问题：数值稳定性。当你在实践中编写计算 Softmax 函数的代码时，由于指数运算，中间项 $$e^{f_{y_{i}}}$$ 和 $$\underset{j}{\sum} e^{f_{j}}$$ 可能会非常大。除以大数在数值上可能不稳定，因此使用归一化技巧很重要。请注意，如果我们将分数的分子和分母都乘以一个常数 $$C$$ 并将其推入求和中，我们会得到以下（数学上等价的）表达式：

$$
\frac{e^{f_{y_{i}}}}{\underset{j}{\sum} e^{f_{j}}} = \frac{C e^{f_{y_{i}}}}{C \underset{j}{\sum} e^{f_{j}}} = \frac{e^{f_{y_{i}} + log C}}{\underset{j}{\sum} e^{f_{j} + log C}}
$$

我们可以自由选择 $$C$$ 的值。这不会改变任何结果，但我们可以利用这个值来提高计算的数值稳定性。对于 $$C$$ ，一个常见的选择是设置 $$log C = - \underset{j}{max} f_{j}$$ 。这简单地表明我们应该对向量 $$f$$ 内部的值进行平移，使最大值变为零。在代码中：

```python
f = np.array([123, 456, 789]) # example with 3 classes and each having large scores
p = np.exp(f) / np.sum(np.exp(f)) # Bad: Numeric problem, potential blowup

# instead: first shift the values of f so that the highest number is 0:
f -= np.max(f) # f becomes [-666, -333, 0]
p = np.exp(f) / np.sum(np.exp(f)) # safe to do, gives the correct answer
```

### SVM 与 Softmax

一张图可能有助于阐明 Softmax 分类器和 SVM 分类器之间的区别：

![](https://cs231n.github.io/assets/svmvssoftmax.png)

Softmax 分 类 器为每个 类 别提供“概率”。与 SVM 不同，SVM 为所有 类 别计算的是未校准且不易解释的分数，而 Softmax 分 类 器允许我们为所有标签计算“概率”。例如，给定一张图像，SVM 分 类 器可能会为“猫”、“狗”和“船”这三个 类 别给出分数 \[12.5, 0.6, -23.0\]。Softmax 分 类 器则可以改为计算这三个标签的概率为 \[0.9, 0.09, 0.01\]，这使你能够解释它对每个 类 别的置信度。然而，我们把“概率”一词加上引号的原因是，这些概率有多尖锐或分散，直接取决于正则化强度 $$\lambda$$ ——而这是由你作为系统输入来控制的。例如，假设某三个 类 别的未归一化对数概率为 \[1, -2, 0\]。Softmax 函数则会计算：

$$
\left[1 , - 2 , 0\right] \rightarrow \left[e^{1} , e^{- 2} , e^{0}\right] = \left[2.71 , 0.14 , 1\right] \rightarrow \left[0.7 , 0.04 , 0.26\right]
$$

其中采取的步骤是取指数并归一化使其总和为 1。现在，如果正则化强度 $$\lambda$$ 更高，权重 $$W$$ 会受到更大的惩罚，这会导致权重更小。例如，假设权重变为原来的一半（\[0.5, -1, 0\]）。Softmax 现在会计算：

$$
\left[0.5 , - 1 , 0\right] \rightarrow \left[e^{0.5} , e^{- 1} , e^{0}\right] = \left[1.65 , 0.37 , 1\right] \rightarrow \left[0.55 , 0.12 , 0.33\right]
$$

where the probabilites are now more diffuse. Moreover, in the limit where the weights go towards tiny numbers due to very strong regularization strength $$\lambda$$, the output probabilities would be near uniform. Hence, the probabilities computed by the Softmax classifier are better thought of as confidences where, similar to the SVM, the ordering of the scores is interpretable, but the absolute numbers (or their differences) technically are not.

**In practice, SVM and Softmax are usually comparable.** The performance difference between the SVM and Softmax are usually very small, and different people will have different opinions on which classifier works better. Compared to the Softmax classifier, the SVM is a more *local* objective, which could be thought of either as a bug or a feature. Consider an example that achieves the scores \[10, -2, 3\] and where the first class is correct. An SVM (e.g. with desired margin of $$\Delta = 1$$) will see that the correct class already has a score higher than the margin compared to the other classes and it will compute loss of zero. The SVM does not care about the details of the individual scores: if they were instead \[10, -100, -100\] or \[10, 9, 9\] the SVM would be indifferent since the margin of 1 is satisfied and hence the loss is zero. However, these scenarios are not equivalent to a Softmax classifier, which would accumulate a much higher loss for the scores \[10, 9, 9\] than for \[10, -100, -100\]. In other words, the Softmax classifier is never fully happy with the scores it produces: the correct class could always have a higher probability and the incorrect classes always a lower probability and the loss would always get better. However, the SVM is happy once the margins are satisfied and it does not micromanage the exact scores beyond this constraint. This can intuitively be thought of as a feature: For example, a car classifier which is likely spending most of its “effort” on the difficult problem of separating cars from trucks should not be influenced by the frog examples, which it already assigns very low scores to, and which likely cluster around a completely different side of the data cloud.

### Interactive web demo

[![](https://cs231n.github.io/assets/classifydemo.jpeg)](https://cs231n.github.io/assets/linear-classify-demo/index.html)

We have written an interactive web demo to help your intuitions with linear classifiers. The demo visualizes the loss functions discussed in this section using a toy 3-way classification on 2D data. The demo also jumps ahead a bit and performs the optimization, which we will discuss in full detail in the next section.

### Summary

In summary,

- We defined a **score function** from image pixels to class scores (in this section, a linear function that depends on weights **W** and biases **b**).
- Unlike kNN classifier, the advantage of this **parametric approach** is that once we learn the parameters we can discard the training data. Additionally, the prediction for a new test image is fast since it requires a single matrix multiplication with **W**, not an exhaustive comparison to every single training example.
- We introduced the **bias trick**, which allows us to fold the bias vector into the weight matrix for convenience of only having to keep track of one parameter matrix.
- We defined a **loss function** (we introduced two commonly used losses for linear classifiers: the **SVM** and the **Softmax**) that measures how compatible a given set of parameters is with respect to the ground truth labels in the training dataset. We also saw that the loss function was defined in such way that making good predictions on the training data is equivalent to having a small loss.

We now saw one way to take a dataset of images and map each one to class scores based on a set of parameters, and we saw two examples of loss functions that we can use to measure the quality of the predictions. But how do we efficiently determine the parameters that give the best (lowest) loss? This process is *optimization*, and it is the topic of the next section.
