---
title: 扩散模型（Diffusion Model）｜李宏毅 2023 精读笔记
layout: study-note
permalink: /blog/study-notes/deep-learning-cb79ce7262/
course: 扩散模型
topic: 机器学习与深度学习
source_url: https://www.bilibili.com/video/BV14c411J7f2/
---

本讲是扩散模型的**概念入门**（约 14 分钟），以最经典的 **DDPM**（Denoising Diffusion Probabilistic Model）为主线：先讲清楚"生成一张图"的 reverse process 长什么样，再拆开 denoise 模组发现里面其实是个 **noise predictor**，最后说明训练它的成对资料从哪来、文字条件怎么接进去。

> **校对说明**
> 本讲无同目录 clean.txt，笔记以原转写稿为准逐段校对；专名与术语的错误以「（转录作 xxx）」行内留痕。数字与算式均来自讲师口述或由口述直接推得。

## 一、本讲的坐标：DDPM

**0:01** · 今天简略介绍 diffusion model 的基本概念。diffusion model 有很多变体，以下说明主要来自最知名的 **DDPM**（Denoising Diffusion Probabilistic Model，转录作 `DNOISING Diffusion Probablistic model`）。今天较成功的那些用 diffusion model 做影像生成的系统，比如 DALL·E（转录作 搭理）、Google 的 Imagen（转录作 image）、Stable Diffusion，基本上都是用差不多的方法作为它们的 diffusion model。

**0:29** · 它怎么运作？看它怎么生成一张图片：生成图片的第一步，是先去 sample 一张都是杂讯（noise）的图片。

## 二、Reverse Process：从噪声到图片

**0:55** · 具体说，从高斯分布里 sample 出一个 vector，这个 vector 里有的数字，它的 dimension 跟你要生成的图片大小一模一样。假设要生成一张 $$256\times256$$ 的图片，从 normal distribution sample 出来的 vector 的 dimension 就是 $$256\times256=65536$$ 那么多；再把这个 65536 维的 vector 排成一张图片的样子。

**1:25** · 接下来有一个 **denoise 的 module**（the noise network，转录作 DNOISE的module）。等下会讲这个 network 内部长什么样。从名字就知道：输入一张都是杂讯的图，输出会把杂讯滤掉一点，可能开始看到猫的形状；再做 denoise，猫的形状逐渐出来；denoise 越做越多，越做越多。

**1:53** · 期待最终看到一张清晰的图片。denoise 的次数是事先定好的，通常会给每个 denoise 步骤一个编号：产生最终图片的那个编号比较小；一开始从完全都是杂讯的输入开始做 denoise，编号比较大。所以这边从 1000、999 一直排到 2、排到 1。

**2:22** · 从杂讯到图片的步骤叫做 **reverse process**。概念上这件事就像米开朗基罗说的：雕像本来就已经在大理石里面，他只是把不要的部分拿掉。diffusion model 做的事情一样——本来图片就已经在杂讯里面，它只是把视作杂讯（转录作 试做杂讯）的部分滤掉，就产生一张图片。

**2:50** · 讲师原本想用 Midjourney（转录作 me journey）把这句话的意境呈现出来，后来发现有点困难：直接把这句话丢进 Midjourney，它只画了一些半成品雕像出来。这（转录作 trap）PPT 有一个专门把 PPT 改成 Midjourney 可以吃的 prompt 的咒语（转录作 pump），生一下看起来是这个样子——看起来不太行。

**3:18** · 后来决定自己手动输入，输入的句子类似"有一个大卫像在石头里面"，但 Midjourney 还是没很懂这个意境，没办法画出"大卫像在石头里"的感觉。想让它画一个有点透明的石头、里面有一个大卫像（转录作 打问下），看起来 prompt 的功力（转录作 胖头）非常弱。看 Midjourney 的 Discord（转录作 disco）里面的人都画得让人叹为观止，每个人都是咏唱大师（转录作 永唱大师）；自己的技巧还不成熟，没办法把心中想表达的意境画出来。

**3:44** · 接下来讲 denoise 的 model。从图上看来可能会问：denoise 的 model 是不是同一个、反复用很多次？是的，这边是把同一个 denoise model 反复使用。

## 三、一个模型反复用，为什么还要吃 step 编号

**4:14** · 但每个状况下输入的图片差异非常大：这个状况输入的是纯杂讯，那个状况输入的东西已经非常接近完整的图。如果是同一个模型，它可能不一定能做得很好。所以 denoise model 除了要吃被 denoise 的那张图片以外，还要多吃一个输入：代表现在 noise 严重的程度。

**4:42** · 1000 代表刚开始 denoise、noise 严重程度很大；1 代表 denoise 快结束了、是最后一步，显然杂讯很小。denoise module 希望它可以根据"现在输入在第几个 step"的资讯做出不同的反应（转录作 回忆）。所以确实只有一个 denoise module，但会多给一个额外的数字，告诉它现在在 denoise 的第几个 step。

> **一句话记住**
> 全流程只有**一个** denoise 模组在循环调用；它靠**额外的 step 编号**知道当前噪声有多重，从而在不同阶段做不同强度的去噪。

## 四、Denoise 模组内部：真正干活的是 Noise Predictor

**5:07** · denoise 模组内部实际做的事：它有一个 **noise predictor**，负责预测这张图片里的杂讯长什么样。noise predictor 吃"要被 denoise 的图片"和"现在 noise 严重的程度"（转录作 跟11个noise现在严重的程度，实为"一个"）（也就是现在进行到 denoise 第几个步骤的代号），然后输出一张杂讯的图——预测这张图片里杂讯应该长什么样子。

**5:37** · 再把它输出的杂讯从要被 denoise 的图片里剪掉（减去），产生 denoise 后的结果。所以 denoise 的 model **不是**输入一张有 noise 的图片、输出就直接是 denoise 后的图片；它是先产生"输入图片的杂讯"，再把杂讯扣掉，达到 denoise 的效果。

**6:04** · 那为什么这么麻烦？为什么不直接 train 一个 model，输入要被 denoise 的图片、输出就直接是 denoise 的结果？可以这么做，讲师在文献上也看过有人这么做。

**6:34** · 不过现在多数论文还是选择 noise predictor。可以想想看：产生一张图片跟产生 noise，难度不一样。如果 denoise 的 model 可以产生一张带杂讯的猫，那它几乎可以说已经会画一只猫了；所以产生"带杂讯的猫"跟产生"一张图片里的杂讯"，难度是不一样的。

**7:02** · 所以直接 train 一个（转录作 任一个）noise predictor 可能是比较简单的；train（转录作 认）一个 denoise 的 model 去直接产生 denoise 结果是比较困难的。

| 方案 | 网络输出 | 得到干净图的方式 | 难度 / 现状 |
| --- | --- | --- | --- |
| 直接预测干净图 | $$\hat x_0$$ | 直接用网络输出 | 相当于一步就要"会画图"，较难；有人试过 |
| **预测噪声（noise predictor）** | $$\hat\epsilon$$ | 用输入图减去预测噪声 | 只需"认出噪声"，较简单；**多数论文采用** |

> **别把方向记反**
> denoise model 的**最终输出**是干净图，但网络**内部预测量**是噪声。所谓"去噪"= 输入图减去预测噪声，不是网络直接吐出干净图。

## 五、训练资料从哪来：Forward / Diffusion Process

**7:28** · 接下来的问题是怎么训练 noise predictor。我们已经知道 denoise 模组是吃 noisy image + 现在 denoise 的 step 数目（the step id），然后产生 denoise 的结果；但没告诉你模组里面其实是 noise predictor，它吃图片和一个 id、产生预测出来的杂讯。要产生预测出来的杂讯，你得要有 **ground truth**（转录作 光触发）：训练 network 要有成对（pair）资料，要告诉 noise predictor 这张图片里的杂讯长什么样子，它才能学习怎么把杂讯输出出来。

**7:57** · 那怎么制造这样的资料？noise predictor 的训练资料是我们人去创造出来的：从 database 里抽一张图片出来，自己加噪音进去——就是 random 从高斯 distribution（转录作 高选 distribution）里 sample 一组杂讯加上去，产生有点 noisy 的 image。

**8:25** · 你可能再 sample 一次，得到更 noisy 的 image，以此类推，最后整张图片就看不出来原来是什么东西。把手上的所有照片都做这样的事。这个加噪音的过程叫做 **forward process**，又叫 **diffusion process**。做完这个 diffusion process 以后，就有 noise predictor 的训练资料了。

**8:55** · 怎么说？对 noise predictor 来说，训练资料就是"这张加完杂讯的图片"跟"现在是第几次加杂讯的 step id"；而加入的这个杂讯，就是 network 应该要 predict 的输出，也就是 ground truth（转录作 光束）。

**9:24** · 所以做完 diffusion process 以后，手上就有训练资料了：告诉 noise predictor 看到这张图、看到第二个 step 输入 2 这个数字，你要输出的 ground truth 就是一个长成这样子的 noise。接下来就跟训练一般的 network 一样，训下去（转录作 劝下去）就结束了。

| 环节 | 输入 | 输出 / 目标 | 说明 |
| --- | --- | --- | --- |
| **Forward process**（造数据） | 干净图 $$x_0$$ | 逐次加噪的 $$x_1,\dots,x_T$$ | 人工加高斯噪声，同时记下每次加入的噪声 $$\epsilon$$ 与步号 $$t$$ |
| **Noise predictor 训练** | 加噪图 $$x_t$$、步号 $$t$$、（条件时加文字） | 预测该步加入的噪声 $$\hat\epsilon$$ | 拿"加入的噪声"当 ground truth，回归即可 |

> **两个 process 是一对**
> - **Forward / diffusion process**：图 → 噪声，**人工**加噪，只为**制造监督信号**。
> - **Reverse process**：噪声 → 图，**模型**一步步去噪，是真正的**生成**过程。
> 训练时走 forward 造数据，推理时走 reverse 生成图。

> **整理者补充：下一讲的"玄机"预览**
> 本讲末尾说 DDPM 原始算法里还暗藏玄机，留到下次。提前给一个记号钩子：forward 加噪通常写成 $$x_t=\sqrt{\bar\alpha_t}\,x_0+\sqrt{1-\bar\alpha_t}\,\epsilon$$，$$\epsilon\sim\mathcal N(0,I)$$；noise predictor 学的就是这里的 $$\epsilon$$。系数 $$\bar\alpha_t$$ 怎么定、为什么可以"一步跳到第 $$t$$ 步"，是下一讲的内容（下一讲的核心数字）。

## 六、把文字接进来：数据、条件与 DDPM 全貌

**9:52** · 刚才讲的好像只是从杂讯生出图，还没把文字考虑进来。下一页/后续影片会讲怎么把文字考虑进来；但讲之前要先让大家知道：如果要训练一个吃文字产生图片的影像生成模型，你还是需要成对资料——图片跟文字成对的资料。需要多少？在课程作业六里，其实没有叫大家从文字生图片，只直接生图片；资料是 7 万张图。

**10:22** · 7 万张图当然非常少。ImageNet（转录作 image内）是每张图片有一个类别的标记，那些不是图片的描述，不是像 cat in the snow 这样的图片描述，只是每张图有一个标记；它有 100 万张图片。先用圆圈的大小来代表图片数量：你在网络上看到的非常厉害的 Midjourney、Stable Diffusion、DALL·E，它们的资料往往来自 LAION（转录作 lion）。

**10:50** · LAION 有多少 image？5.85B——58.5 亿（转录作 58.51）张图片。把图片数量换算成有颜色的圈圈，ImageNet 你可能以为已经很大了、有这么多图片，所以难怪今天这些模型可以产生这么好的结果。

**11:17** · LAION 其实有一个搜索 demo 的平台，可以去里面看看它有什么样的图片，真的是啥都有。比如猫的图片，不只是跟英文文字对应，还有跟中文、日文的对应。所以就知道为什么今天那些影像生成模型都只看得懂英文——给它中文它八成都也看得懂，因为训练资料里也有中文跟其他语言。

**11:46** · 你事实上可以去找找看自己的照片——讲师试过，找不到自己的照片；蛮多名人的照片，比如说川普那个（转录作 那二一，语义不清）随便一找就一大堆。所以你也不用意外为什么 Midjourney 都画得出川普，因为它就是知道川普长什么样子。这是你需要准备的训练资料。

**12:15** · 有了文字和影像成对的资料以后，再看 denoise 的时候怎么做：做法非常简单——把文字加到 denoise 的模组就结束了。现在 denoise 的模组不是只看输入的图片做 denoise，而是根据输入的图片加上一段文字的叙述去把噪声拿掉。所以在每一个 step 的 denoise 模组都会有一个额外的输入，就是你要它根据这段文字的叙述生成什么样的图片。

**12:43** · denoise module 里的 noise predictor 要怎么改？直接把这段文字给 noise predictor 就结束了，让它多一个额外的输入——这段文字，就结束了。训练的部分怎么改？现在每张图片都有一段文字，先把这张图片做完 diffusion process 以后，训练时不止要给 noise predictor 加噪后的图片、现在 step 的 id，多给一个就是文字的输入；noise predictor 会根据这三样东西产生适当的 noise，产生这个 ground truth，就这样产生要去消掉的 loss。

**13:12** · 这就是 DDPM 完整演算法的 algorithm，从原始论文里直接截出来的。

**13:40** · 就这样，没有更多东西了。但是这两个 algorithm 里面其实还是暗藏一些玄机（转录作 拳击），这个留着下次再讲。

| 场景 | 网络看到的输入 | 预测目标 |
| --- | --- | --- |
| 无条件（作业六） | 加噪图 $$x_t$$ + step id $$t$$ | 该步加入的噪声 $$\epsilon$$ |
| 文生图（DDPM 扩展） | 加噪图 $$x_t$$ + step id $$t$$ + **文字叙述** | 该步加入的噪声 $$\epsilon$$ |

> **本讲只讲了"加条件"这一层**
> 文字怎么编码、怎么注入网络（如交叉注意力）、CFG 怎么放大条件，本讲都没展开——只讲了"多一个文字输入"这个最朴素的做法。详见后续影片。

## 七、速查表

| 概念 | 英文 | 方向 | 谁在做 | 输入 → 输出 |
| --- | --- | --- | --- | --- |
| 加噪 / 扩散 | Forward / Diffusion process | 数据 → 噪声 | 人工规则 | $$x_0 \to x_1 \to \dots \to x_T$$ |
| 去噪 / 反向 | Reverse process | 噪声 → 数据 | 学习到的模型 | $$x_T \to \dots \to x_1 \to x_0$$ |
| 去噪模组 | Denoise module / Noise network | — | 同一个模型复用 $$T$$ 次 | $$(x_t,\,t)\to$$ 去噪一步 |
| 噪声预测器 | Noise predictor | — | 模组内部真正干活的子网络 | $$(x_t,\,t)\to \hat\epsilon_t$$ |

关键数字：图片 $$256\times256$$ → 向量 65536 维；step 编号 $$T=1000$$ 递减到 1；作业六 7 万张图；ImageNet 100 万张（仅类别标签）；LAION 5.85B 图文对。

## 八、易错点清单

1. **denoise model 的输出不是"网络直接预测的干净图"**，而是"输入图 − noise predictor 预测的噪声"。只有无条件/带条件下噪声预测这一步的输出才是网络的直接输出。
2. **训练时用的是 forward process 人工加的噪声**当 ground truth，不是模型自己猜的。
3. **一个模型反复用 T 次**，不是 T 个模型；靠额外输入的 step id 区分当前噪声程度（1000 噪声最大、1 噪声最小）。
4. **生成过程编号是倒着走的**：1000 → 1；forward 加噪是 1 → 1000。两个方向别记反。
5. **文字在这里只是第三个输入**，不是重写整个算法；DDPM 算法结构不变，只多喂一段文字。
6. 提示："产生带杂讯的猫"与"产生图片里的杂讯"难度不同——后者更容易，这是选用 noise predictor 的直觉理由。

## 九、自测

> **试着不看笔记回答**
> 1. 为什么要用同一个 denoise model 反复调用 T 次，而不直接一次生成？
> 2. step id 这个额外输入解决了什么问题？
> 3. 为什么多数论文不直接预测干净图，而要预测噪声再相减？
> 4. noise predictor 的训练资料从哪来？ground truth 是什么？
> 5. 把文字条件加进 DDPM，训练和推理分别多了什么输入？

**答案要点**

1. 一次生成太难；拆成"每次只去一点噪"的小步，网络只需学"这一步的噪声长什么样"，且同一个模型可复用，靠 step id 区分阶段。
2. 不同 step 的输入差异极大（纯噪声 vs 接近成品），没有 step id 一个模型很难兼顾；编号给了"现在噪声多重"的条件信息。
3. 预测噪声比直接生成干净图简单（认出噪声 ≈ 只需知道噪声分布；生成图还要会画图），实测多数论文选 noise predictor。
4. 来自 forward/diffusion process：拿干净图人工逐次加高斯噪声；ground truth 就是该步加入的那份噪声 $$\epsilon$$（配合 step id 定位）。
5. 训练：在 $$(x_t, t)$$ 基础上多喂文字描述，仍回归噪声；推理：每个 denoise step 的 noise predictor 都额外吃这段文字条件。

## 十、下一步

- **下一讲**：DDPM 原始算法里"暗藏玄机"的两个 algorithm——前向加噪的闭式写法、损失如何化简（本讲留的钩子）。
- 对照阅读：本库 [CS231n L14 生成模型（二）](/pxc/blog/study-notes/deep-learning-25f39080af/)（CS231n L14）里 Rectified Flow / 潜在扩散的视角，可与本讲的 DDPM 框架互补。
- 若想动手：先跑通"无条件 DDPM 在 7 万张图上生成"的最小实现（对应作业六），再扩展文字条件。

## 来源

- [B 站：扩散模型 - Diffusion Model【李宏毅 2023】](https://www.bilibili.com/video/BV14c411J7f2/) · 原视频：https://www.youtube.com/watch?v=ifCDXFdeaaM&t=210s
- [课程课件（台大 ML 2023 Spring）](https://speech.ee.ntu.edu.tw/~hylee/ml/2023-spring.php)
- 原始剪藏：扩散模型 - Diffusion Model【李宏毅2023】
- 原始论文：Ho et al., *Denoising Diffusion Probabilistic Models* (2020)
