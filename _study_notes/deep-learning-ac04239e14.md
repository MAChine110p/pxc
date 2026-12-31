---
title: 扩散模型数学原理（一）：DDPM 算法里的玄机｜李宏毅 2023 精读笔记
layout: study-note
permalink: /blog/study-notes/deep-learning-ac04239e14/
course: 扩散模型
topic: 机器学习与深度学习
source_url: https://www.bilibili.com/video/BV14c411J7f2/?p=3
---

这一讲正式进入 diffusion model 的**数学原理**。开场先把 diffusion 与 VAE 做类比，随后逐行拆开 DDPM 原始论文里的两张算法图（训练 Algorithm 1 / 采样 Algorithm 2），并在两处停下来指出"暗藏玄机"：**训练时噪声是一次性加进去的**（不是逐步加噪），**采样时减掉预测噪声后还要再加回一个随机噪声** $$\sigma_t z$$。讲完这两个疑点，讲师准备进入推导——剪藏到这里断了。

> **剪藏不完整**
> 原始剪藏文件在 **13:51** 处被截断，最后一句停在「但是我们现在就是来告诉大家为什么是这个样」。本笔记覆盖 **0:00–13:51（共 30 个时间戳）**，包含 concept 回顾、DDPM 训练/采样算法逐行拆解、两处"玄机"的提出；**不含**后续的数学推导部分。若要续写后半段，需要重新剪藏 p=3 的剩余内容。

> **校对说明**
> 本讲无同目录 clean.txt，以原转写稿为准逐段校对；30 个时间戳全部保留。英文专名/术语的 ASR 误识以「（转录作 xxx）」行内留痕；讲师口误或语义不清处保留原意并加注，不擅自改数。

## 一、开场：从概念回顾到"跟 VAE 很像"

**0:00** · 两周前讲了 diffusion model 的概念，今天继续讲背后的数学原理。概念再放一次：有一个 **forward process**，把 noise 加到 image 里面去，直到你看不出来原来的图长什么样子；有一个 **reverse process**，做 denoise——先给它一张全部都是 noise 的 image，每次 denoise 的过程中图像都会浮现一点点出来，直到最后完整的图像被产生出来。Diffusion 的概念就是这个样子。

**0:28** · 这页讲 diffusion model 跟 VAE 非常类似（转录作 v一跟usion model）——等一下讲数学原理之前，会先稍微讲一下 VAE。VAE 是先有一个 encoder，把 image 变成 latent representation，然后再有一个 decoder，把 latent representation 还原回 image。而 diffusion model 呢，你可以想成：加 noise 的过程其实就是在做 encoder。

**0:56** · VAE 的 encoder 把图压成 latent，decoder 再还原成图；diffusion model 与 VAE 其实非常像。

**1:25** · 只是 diffusion 的这个 encoder 不是一个 neural network——不是学出来的（转录作 不是认出来的）；这个加 noise 进去的 process 是已经固定好的，它不需要学习，是人设计的。你通过加 noise 的过程加 n 次 noise，把一张 image 变成一个只有杂讯的东西、完全看不出来它是什么；这个只有杂讯的 image 就相当于 VAE 里面的 latent representation。然后 denoise 的过程就相当于 VAE 里面的 decoder（转录作 v一里面的decoder）。

**1:54** · 把只有杂讯的图还原成原来的图——这就是 diffusion model 跟 VAE 的关联。上周留了一个伏笔：其实 diffusion model 的演算法非常简单，在 DDPM（转录作 dd p n）这篇 paper 的原始论文里，就是这样两张图，就是 diffusion model 演算法的全部。但两周前留了一个伏笔：这个演算法里其实**暗藏玄机**，仔细读会发现，似乎跟我们两周前讲的概念有一些不一样的地方。

| 角色 | VAE | Diffusion model |
| --- | --- | --- |
| 编码器 encoder | 学出来的 neural network：图 → latent representation | **固定、人为设计**的加噪过程：干净图 → 纯噪声图 $$x_T$$ |
| 潜变量 latent | latent representation | 只有杂讯、看不出内容的 $$x_T$$ |
| 解码器 decoder | 学出来的 neural network：latent → 原图 | 学出来的 denoise 过程：$$x_T$$ → 原图 |

> **一句话对照**
> Diffusion model =「**固定的编码器（加噪规则）+ 学出来的解码器（去噪网络）**」。它跟 VAE 像，但"encoder 不用训"。

## 二、训练算法：逐行拆开看

**2:22** · 先来看训练的演算法。第一行是 repeat：一直做第二行到第五行的事情，直到 converge 为止。

**2:50** · 第二行：sample 一张 image，叫做 $$x_0$$。在 diffusion model 的文献（转录作 这个文件）里，通常把 $$x_0$$ 当作**干净的图**——也就是你从收集到的影像资料库里抽一张图出来。第三行：sample 一个 $$t$$，从 1 到大 $$T$$ 之间 sample 一个整数出来。大 $$T$$ 会设一个比较大的数字，比如说 1000；所以就是从 1~1000 里面 sample 一个数值，比如 968。

**3:19** · 接下来是 $$\epsilon$$（转录作 epsong）：从一个 normal distribution 里 sample 出来的。这个 normal distribution 均值是 0，每一个 dimension 的 variance 都固定是 1（即 $$\mathcal N(0,I)$$）。从这个 distribution 里 sample 出一个 $$\epsilon$$，它的大小跟 image 一样大，不过里面全部都是杂讯，看不到任何有意义的图。

**3:47** · 也就是说，$$\epsilon$$ 是一张跟图片同尺寸、逐维独立标准正态的噪声张量。

**4:15** · 第五行比较复杂。红框里做的事是：把 $$x_0$$ 跟 $$\epsilon$$ 按某个比例混合。这个权重是**事先定好的**，是一组从 $$\bar\alpha_1$$ 到 $$\bar\alpha_T$$ 的数（转录作 阿尔法万八到阿尔法t坝）。把 $$x_0$$ 跟 $$\epsilon$$ 用某种比例混合以后，就得到一张有杂讯的图。这组 $$\bar\alpha$$ 通常的设计是由大到小。

**4:44** · 式子写出来是：$$x_0$$ 乘以 $$\sqrt{\bar\alpha_t}$$，加上 $$\epsilon$$ 乘以 $$\sqrt{1-\bar\alpha_t}$$：

$$x_t=\sqrt{\bar\alpha_t}\,x_0+\sqrt{1-\bar\alpha_t}\,\epsilon$$

所以今天如果 sample 到的 $$t$$ 越大，就代表 $$\bar\alpha_t$$ 越小；$$\bar\alpha_t$$ 越小意味着原来的图 $$x_0$$ 占的比例越少、noise $$\epsilon$$ 占的比例越多。换句话说，$$t$$ sample 得越大，代表噪声加得越凶狠、加得越多——然后我们就得到了一张 noisy 的 image。

**5:12** · 接下来是一个看起来有点复杂的式子 $$\epsilon_\theta(\cdot)$$（转录作 absolo赛打括号）：把 noisy image 跟 $$t$$ 当作输入喂给那个 function。$$\epsilon_\theta$$ 就是 **noise predictor**，也就是 predict noise 的那个 network（转录作 absence setup）。这个 noise predictor 吃一张 noisy 的 image 和一个 sample 到的整数 $$t$$，然后产生一个 noise。我们现在学习的目标——noise predictor 要 output 的目标、它的 ground truth、它的正确答案——就是你当初 sample 出来、跟 clean image 混在一起的那个 noise $$\epsilon$$。

**5:41** · 如果看这个演算法没看懂，下面画个图说明：先准备好一排数值 $$\bar\alpha_1$$ 到 $$\bar\alpha_T$$；从资料库抽一张图 $$x_0$$ 出来；sample 一个 noise；再 sample 一个整数 $$t$$；把 $$x_0$$ 乘一个比例、噪声乘一个比例，混合成一张 noisy image；接下来训练 noise predictor。

**6:10** · 讲师插播了一个幻灯片的 bug（转录作 泡泡的bug / 抛光很奇怪的bug，疑为 PowerPoint 的 bug）：图里原本要放干净的图和 noisy image，但保存文件后不知为何都变成了一串数字。不影响理解——那些数字就想象成 image、噪声即可。做法还是：sample noise、sample 整数 $$t$$，干净的图乘一个比例，加上噪声乘一个比例，得到 noisy image。

**6:39** · 接着进入训练：把 noisy image 和整数 $$t$$ 喂给 noise predictor，目标是让它预测出混进去的噪声长什么样。

**7:09** · Noise predictor 吃「有噪音的图 + 一个整数」，输出预测的「混入的噪音长什么样」。这个就是实际上 DDPM（转录作 d d p m）diffusion model 演算法真正在做的事情。如果你回忆上次课讲的东西，会发现其实是有点不太一样的。

**7:38** · 上次讲的是概念中的讲法，在想象中 diffusion model 的运作应该是这样：每次有一个最干净的 image，加点 noise 变得有点杂，再加多一点 noise 变得有点杂……每次训练 noise predictor 时，把有杂讯的 image 当作输入，再给它一个数值，它预测的是混入的 noise；但它还原的结果是要把有杂讯的图还原成「有一点没那么多杂讯」的图——还是有杂讯。

**8:06** · 但是实际上 DDPM 演算法做的事情是：干净的图**直接混入一个噪声**，这个噪声透过 $$\bar\alpha_t$$ 决定它的大小，直接混入一个噪声就得到有噪音的图；然后训练时，把有噪音的图跟 $$t$$ 当作输入，直接预测混入的 noise。你会发现，实际上做的事情跟我们想象中做的事情有点不一样：想象中杂讯是一点一点加进去的，denoise 时也是把杂讯一点一点抹去；但实际上噪声并没有一步一步加进去，也并没有加多次。

**8:35** · 实际上是一次就把 noise 直接加进去；denoise 的时候，也是一次就要把 noise 预测出来（转录作 exo d noise）。DDPM 的演算法就是这个样子。讲师上次其实很犹豫：到底应该告诉大家为什么是这样，还是就蒙混过去说「反正就是这样子，不要想太多」——现在决定来讲一下为什么。等一下的数学推导非常的杂（转录作 非常的差），听完这堂课你就知道为什么之前会如此犹豫。

**9:04** · 如果听不懂也无所谓，你就记住：DDPM 其实就是这样子，跟你想的有一点不一样。好，那我们再来看看产生图的过程。

**9:30** · 产生图的过程是这样：一开始先 sample 一个全部都是 noise 的图，叫做 $$x_T$$（转录作 x大题）。

| 训练 Algorithm 1 的行 | 动作 | 记号 / 备注 |
| --- | --- | --- |
| 1 | `repeat` | 循环，直到 converge |
| 2 | 从资料库 sample 一张干净图 | $$x_0$$ |
| 3 | 从 $$1,\dots,T$$ 均匀 sample 一个整数 | $$t$$（$$T$$ 常取 1000） |
| 4 | sample 噪声 $$\epsilon\sim\mathcal N(0,I)$$ | 与图片同尺寸，逐维 variance = 1 |
| 5 | 混合成噪声图 $$x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$$（+ 梯度下降步骤） | **没有内层循环逐次加噪**；$$\bar\alpha_t$$ 事先定好、由大到小 |
| 目标 | $$\epsilon_\theta(x_t,t)$$ 回归 $$\epsilon$$ | ground truth 就是第 4 行 sample 出来的那份噪声 |

> **和"概念讲法"的关键差异**
> 概念版：加一次噪声 → 再 sample 一次加噪 → ……（T 步链式加噪）。
> DDPM 训练版：用 $$\bar\alpha_t$$ **一步**把 $$x_0$$ 与 $$\epsilon$$ 混成 $$x_t$$，网络要预测的就是这一步混入的 $$\epsilon$$。**没有「逐步加噪」的循环**。

## 三、采样（生成）算法：逐行拆开看

**10:00** · 在 diffusion model 的文献里，通常用 $$x_T$$ 代表一张纯粹都是杂讯的图；sample 一张纯杂讯图之后，接下来就开始跑 reverse process，开始把图产生出来。

**10:30** · 总共要跑大 $$T$$ 次（转录作 大批次），$$t$$ 从 $$T$$ 到 1。你会发现每次生图时，首先它都要先 sample 一个 noise 出来——这里又再 sample 了一次 noise。

**10:59** · 刚已经 sample 过一次 noise 得到了 $$x_T$$，这里不知道为什么居然又要再 sample 一次得到 $$z$$。下面这个式子做的事情是：我们有 $$x_t$$——它是上一个步骤已经产生出来的图（一开始 $$t=T$$ 时，$$x_t$$ 就是纯粹杂讯；因为是迭代循环，$$x_t$$ 是上一步产生出来的）。

**11:28** · 把 $$x_t$$ 减掉 $$\epsilon_\theta(x_t,t)$$（转录作 sc的xt t）——这是 denoise 的 noise predictor（转录作 dnoise的那个）output 出来的 noise——乘上 $$(1-\alpha_t)/\sqrt{1-\bar\alpha_t}$$，再乘上 $$1/\sqrt{\alpha_t}$$，然后还要再加 $$\sigma_t$$ 的 noise（转录作 三个note）。

**11:56** · 这个 noise 前面乘一个常数，叫做 $$\sigma_t$$，然后得到 denoise 的结果，叫做 $$x_{t-1}$$。式子看起来有点模糊，下面用图的方式呈现：上一个 iteration 产生出来的图叫 $$x_t$$；然后要准备两组数值序列，$$\bar\alpha_1$$ 到 $$\bar\alpha_T$$，还有 $$\alpha_1$$ 到 $$\alpha_T$$。

**12:25** · Noise predictor $$\epsilon_\theta(x_t,t)$$（转录作 noise predictor 7 xt）把 $$x_t$$ 这张图当作输入，产生一个 noise prediction 的结果，它 predict 出一个 noise 出来；然后把这个 noise 从 $$x_t$$ 里减掉。减去之前，这个 noise 要乘上一个常数，就是 $$(1-\alpha_t)/\sqrt{1-\bar\alpha_t}$$ 这部分。

**12:55** · （续）……除以根号 $$1-\bar\alpha_t$$。这一项的大小取决于现在是第几个 step（转录作 depuration）。相减完之后，要乘上 $$1/\sqrt{\alpha_t}$$。但这居然不是最终的结果——本来在我们的想象里，我们就是把 noise 预测出来，然后把有杂讯的图减掉杂讯，就应该得到更干净的图，照理说就结束了。但这里有个奇怪的玄机。

**13:23** · 不知道为什么还要再 sample 一个杂讯（$$z$$），把这个杂讯再加到影像里面去，得到最终的输出——这是一个令人匪夷所思的操作。所以讲师说，DDPM 的演算法里面是暗藏玄机的；当然也可以不深究，直接按照这个演算法来做作业。

**13:51** · 但是现在就来告诉大家为什么是这个样子（剪藏到此截断）。

**采样一整步（Algorithm 2 第 4 行）写成一条式子：**

$$x_{t-1}=\frac{1}{\sqrt{\alpha_t}}\left(x_t-\frac{1-\alpha_t}{\sqrt{1-\bar\alpha_t}}\,\epsilon_\theta(x_t,t)\right)+\sigma_t z,\qquad z\sim\mathcal N(0,I)$$

| 采样 Algorithm 2 的行 | 动作 | 记号 / 备注 |
| --- | --- | --- |
| 1 | sample 初始纯杂讯图 | $$x_T\sim\mathcal N(0,I)$$ |
| 2 | `for` $$t=T,\dots,1$$ | 共 $$T$$ 轮，倒着走 |
| 3 | 每轮再 sample 一份噪声 | $$z$$（转录作 自；$$t=1$$ 时原论文不再加，$$z=0$$，见整理者补充） |
| 4 | 减去按系数缩放的预测噪声 → 乘 $$1/\sqrt{\alpha_t}$$ → 加 $$\sigma_t z$$ | 得到 $$x_{t-1}$$；玄机就在最后的 $$+\sigma_t z$$ |
| 5 | 循环结束返回 $$x_0$$ | 最终生成图 |

> **整理者补充（讲师口述中直接用、未定义）**
> - $$\alpha_t = 1-\beta_t$$，$$\bar\alpha_t=\prod_{s=1}^{t}\alpha_s$$；$$\beta_t$$ 是事先设定的加噪强度（noise schedule），所以 $$\bar\alpha_t$$ 随 $$t$$ 增大而由大到小。
> - 原论文 Algorithm 2 中，$$t=1$$ 时 $$z=0$$（不再加噪）；$$t>1$$ 时 $$z\sim\mathcal N(0,I)$$。
> - 训练时用到的是 $$x_t$$ 的一步闭式写法；采样时每一步都要"先去掉预测噪声、再补一部分随机噪声"。

## 四、两处「玄机」汇总

| # | 原先的想象（概念版） | DDPM 算法实际写法 | 直觉冲突点 |
| --- | --- | --- | --- |
| **1** | 噪声一点一点加：$$x_0\to x_1\to\dots\to x_T$$；去噪也一步一步抹 | 训练时用 $$\bar\alpha_t$$ **一步**把 $$x_0$$ 与 $$\epsilon$$ 混成 $$x_t$$，回归这一步混入的 $$\epsilon$$ | 没有"逐次加噪"的内层循环；为什么可以直接一步到第 $$t$$ 步 |
| **2** | 预测出噪声、从 $$x_t$$ 减掉，就该得到更干净的 $$x_{t-1}$$ | 减完并乘 $$1/\sqrt{\alpha_t}$$ 后，**还要再加 $$\sigma_t z$$** | 明明是要去噪，为什么还要主动加回随机噪声 |

> **本讲的结论位置**
> 讲师在 **13:51** 处正要开始解释「为什么是这样」；这两处"玄机"的答案（一步加噪的闭式推导、加回 $$\sigma_t z$$ 的来由）属于剪藏之后的内容。本笔记只记录问题，不替讲师补答案。

## 五、速查表

| 符号 | 含义 | 备注 |
| --- | --- | --- |
| $$x_0$$ | 干净图 | 训练时从资料库 sample |
| $$x_t$$ | 第 $$t$$ 步的加噪图 | 训练：$$x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$$；采样：上一步的产出 |
| $$x_T$$ | 纯噪声图 | 采样起点，$$x_T\sim\mathcal N(0,I)$$ |
| $$\epsilon$$ | 混入的真噪声 | 训练时的 ground truth |
| $$\epsilon_\theta(x_t,t)$$ | noise predictor | 吃 noisy image + 步号 $$t$$，预测噪声 |
| $$\bar\alpha_t$$ | 累积系数 | 事先定好，由大到小；$$t$$ 越大 → $$\bar\alpha_t$$ 越小 → 噪声占比越高 |
| $$\alpha_t$$ | 单步系数 | 采样式子中用于缩放与 $$1/\sqrt{\alpha_t}$$ |
| $$z$$ | 采样时额外 sample 的噪声 | $$\mathcal N(0,I)$$，加上 $$\sigma_t$$ 后加回 |
| $$\sigma_t$$ | 加回噪声的系数 | 取决于 $$t$$（讲师口述"常数"） |
| $$T$$ | 总步数 | 例：1000 |

## 六、易错点清单

1. **$$t$$ 与 $$\bar\alpha_t$$ 的方向别记反**：$$t$$ 越大 → $$\bar\alpha_t$$ 越小 → $$x_0$$ 权重越小、噪声权重越大（加噪越凶狠）。
2. **训练不是逐次加噪**：DDPM 训练用 $$\bar\alpha_t$$ 一步混出 $$x_t$$；预测目标是那次 sample 出的 $$\epsilon$$。
3. **两个方向对照**：训练从 $$x_0$$ 一步到 $$x_t$$（$$t$$ 随机取 1~T）；采样从 $$x_T$$ 逐步倒推到 $$x_0$$（$$t=T\to 1$$）。
4. **VAE 的 encoder 是学出来的，diffusion 的"encoder"是固定的**（人为设计的加噪过程）。
5. **采样里有两种 noise**：$$\epsilon_\theta$$ 预测的噪声（要减掉），和循环中额外 sample 的 $$z$$（减完之后要加回）——不是同一个东西。
6. **减完噪声不是终点**：还要乘 $$1/\sqrt{\alpha_t}$$ 并加 $$\sigma_t z$$；它是"更干净的图 + 一点随机扰动"。
7. 本讲剪藏到 13:51 截断——"为什么"还没讲；不要把"加回噪声"当成错误，也不要把自己的猜测当成讲师结论。

## 七、自测

> **试着不看笔记回答**
> 1. Diffusion model 跟 VAE 的对应关系是什么？哪一个部分不用学习？
> 2. 写出 DDPM 训练第 5 行的闭式公式，并说明 $$t$$ 越大时各项比例怎么变。
> 3. DDPM 训练时 Noise predictor 的输入和预测目标各是什么？
> 4. "概念版一步一步加噪"和"DDPM 训练实际写法"差在哪里？
> 5. 写出采样一步的公式，指出里面出现几种噪声、各自的作用。

**答案要点**

1. 加噪过程 ↔ VAE 的 encoder（固定、人设计、不学习）；纯噪声图 $$x_T$$ ↔ latent representation；denoise 过程 ↔ decoder（学习）。
2. $$x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$$；$$t\uparrow\Rightarrow\bar\alpha_t\downarrow\Rightarrow x_0$$ 占比↓、噪声占比↑。
3. 输入：noisy image $$x_t$$ 与步号 $$t$$；目标：该步混入的噪声 $$\epsilon$$。
4. 概念版是 $$T$$ 次逐步小噪声叠加；DDPM 训练直接用 $$\bar\alpha_t$$ 一步混成 $$x_t$$（无内层加噪循环），并以该次 $$\epsilon$$ 为回归目标。
5. $$x_{t-1}=\frac{1}{\sqrt{\alpha_t}}\big(x_t-\frac{1-\alpha_t}{\sqrt{1-\bar\alpha_t}}\epsilon_\theta(x_t,t)\big)+\sigma_t z$$。两种噪声：$$\epsilon_\theta$$ 预测的"要减掉的噪声"，以及额外 sample 的 $$z$$（乘 $$\sigma_t$$ 加回，玄机所在）。

## 八、下一步

- **同系列已整理**：[扩散模型（Diffusion Model）｜李宏毅 2023 精读笔记](/pxc/blog/study-notes/deep-learning-cb79ce7262/)（概念篇：forward/reverse、noise predictor、文字条件）· [Stable Diffusion 三元件｜李宏毅 2023 精读笔记](/pxc/blog/study-notes/deep-learning-885b1e6508/)（三元件框架、FID/CLIP score、latent diffusion）
- **接下来的内容（本剪藏缺失）**：讲师要回答的两个为什么——① 为什么可以从 $$x_0$$ 一步回到第 $$t$$ 步的 $$x_t$$；② 为什么采样要在去噪后加回 $$\sigma_t z$$。需要重新剪藏 p=3 的 13:51 之后部分再续写。
- **对照原文**：Ho, Jain & Abbeel, *Denoising Diffusion Probabilistic Models* (NeurIPS 2020)，Algorithm 1（Training）与 Algorithm 2（Sampling）。

## 来源

- [B 站：扩散模型 - Diffusion Model【李宏毅 2023】（p=3）](https://www.bilibili.com/video/BV14c411J7f2/?p=3) · 原视频：https://www.youtube.com/watch?v=ifCDXFdeaaM&t=210s
- [课程课件（台大 ML 2023 Spring）](https://speech.ee.ntu.edu.tw/~hylee/ml/2023-spring.php)
- 原始剪藏：扩散模型 - Diffusion Model【李宏毅2023】
- 原始论文：Ho et al., *Denoising Diffusion Probabilistic Models* (2020)
