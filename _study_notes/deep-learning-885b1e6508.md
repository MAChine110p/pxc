---
title: Stable Diffusion 三元件｜李宏毅 2023 精读笔记
layout: study-note
permalink: /blog/study-notes/deep-learning-885b1e6508/
course: 扩散模型
topic: 机器学习与深度学习
source_url: https://www.bilibili.com/video/BV14c411J7f2/?p=2
---

本讲（约 19 分钟）把镜头从单一 DDPM 拉到完整的**文生图系统**：一个能用的影像生成模型由三个元件拼成——**text encoder → generation model → decoder**。讲师用 Stable Diffusion、DALL·E、Imagen 说明这套"三件套"是通用套路，顺带讲清两个评价指标 **FID / CLIP score**、decoder 为什么可以只用图片训练，以及"在 latent 上做 diffusion"与普通 diffusion 的唯一区别。最后解释了一个现象：为什么 Midjourney 生图是从模糊轮廓慢慢变清楚，而不是从白噪音开始。

> **校对说明**
> 本讲无同目录 clean.txt，笔记以原转写稿为准逐段校对；42 个时间戳全部保留。专名/术语误识以「（转录作 xxx）」行内留痕；讲师口误与语义不清处保留原文并加注，不擅自改数。

## 一、整体框架：文生图模型的"三件套"

**0:01** · 今天来讲鼎鼎大名的 Stable Diffusion（转录作 stable diffusion，后文多处又作 style diffusion / style dr）。其实今天比较好的影像生成模型，就算不是 Stable Diffusion，套路也和 Stable Diffusion 差不多；今天就来介绍这个"今天最好的影像生成模型"背后的套路长什么样子。

**0:31** · 基本上它内部有三个元件。第一个元件是 text encoder——一个好的文字 encoder，会把一段文字叙述变成一个一个的向量。接下来你会有一个 generation model：今天大家都用 diffusion model，但用别的也可以。这个 generation model 会吃一个杂讯；我这边用粉红色的……

**1:00** · ……箭头（转录作 举证）代表输入的杂讯（转录作 查询）。输入的杂讯跟文字的 encoder 一起产生一个中间产物。这个中间产物等一下再细讲：它可以是一个人看得懂的、比较小比较模糊的图片，也可以是人根本看不懂的东西；这个中间产物是图片被压缩以后的结果。所以这是第二个模组。

**1:29** · 接下来直接套一个 decoder，decoder 的作用是从压缩后的版本还原回原始图片。我们刚才讲有三个模组：一个文字 encoder、一个生成模型（今天用 diffusion model），还有一个 decoder——从生成模型输出的"图片压缩版本"还原回原来的图片。

**1:58** · 通常这三个 module 是分开训练，然后再组合起来的。今天你看到的比较好的文字生影像（转录作 文字深影像）模型，都是差不多的套路。比如这是 Stable Diffusion 论文里的一张图：先有一个 encoder 可以处理输入的东西，但它输入不是只有文字，还有别的可能输入。

**2:25** · 反正输入文字，你需要一个 encoder 来处理它；然后需要一个生成模型——Stable Diffusion 内部当然用的就是 diffusion model；再来需要一个 decoder，把 diffusion model 生出来的中间产物（图片压缩后的版本）还原回原来的图片。所以就是刚才讲的"三件套"、三个 component。DALL·E 系列（转录作 搭理系列）其实从一开始也是用同样的套路。

**2:54** · 你需要文字的 encoder 先对文字进行理解，接下来要有一个生成模型。在 DALL·E 里面它其实是两个生成模型：你可以用 auto-regressive 的模型——因为先做了一些处理以后，现在要产生的并不是一张完整的图片；如果要生成完整图片，auto-regressive model 并不可行、算量太大了（转录作 并不算量太大了）——但如果生成的只是图片压缩后的版本（转录作 压so的版本），也许用 auto-regressive 的方法还可以。所以可以用 auto-regressive，也可以用 diffusion model 生成图片压缩的版本，再用一个 decoder 还原回原来的图片。这是 DALL·E 系列的做法。

**3:22** · Google 也有一个影像生成模型叫 Imagen（转录作 image，全篇多处同），也是吃一段文字叙述、产生一张图片，套路也一样：先有一个好的文字 encoder，然后要有一个影像生成模型。

**3:51** · 从文字生出图片压缩后的版本。在 Imagen 里面，它生出来的东西就是人看得懂的东西——一张比较小的图片。最终目标是要生 1024×1024 的大图，但 diffusion model 只帮我们先生成 64×64 的小图（转录作 四六十4x64）；接下来再有一个 decoder。不过它的 decoder 也是个 diffusion model（转录作 deusion 的 model），decoder 把小图再生成大图。

**4:21** · 这个是 Imagen。现在我们就来介绍整个 framework 里的三个 component，介绍完就下课。第一个要介绍的是文字的 encoder。文字的 encoder 其实也不用再多做介绍，就是我们之前好几堂课讲的那些东西：比如你可以拿 GPT（转录作 gt）当作你的 encoder……

| 元件 | 在 pipeline 里做什么 | 输入 → 输出 | 训练资料 |
| --- | --- | --- | --- |
| **① Text encoder** | 把文字叙述编码成向量 | 文字 → 一串文字向量 | 预训练语言/图文模型（GPT、BERT、CLIP、T5…） |
| **② Generation model** | 吃杂讯 + 文字向量，生成图片的压缩版 | 杂讯（+ 文字向量）→ 中间产物 | **需要图文成对资料** |
| **③ Decoder** | 把中间产物还原成原图 | 中间产物 → 图片 | **不需要文字**，只要大量图片 |

| 系统 | 文字 encoder | 中间产物 | Decoder |
| --- | --- | --- | --- |
| **DALL·E 系列** | 有 | latent representation | 还原成图；生成模型可用 auto-regressive 或 diffusion |
| **Imagen**（Google） | T5 | 64×64 小图（人看得懂） | 也是 diffusion model，放大到 1024×1024 |
| **Stable Diffusion** | 有 | latent representation（人看不懂的小图） | 还原成图 |

> **一句话记住框架**
> **Text encoder 读懂文字 → generation model 在"压缩空间"里从杂讯造出中间产物 → decoder 把中间产物还原成图。** 三个 module 分开训练、再组装；不同模型只是把中间产物选成"小图"或"latent"。

## 二、Text Encoder：比 Diffusion Model 的规模更重要

**4:50** · 更古早时代你也可以拿 BERT（转录作 bt）当作 encoder。这边 show 这个实验结果，是要告诉你：文字的 encoder 对结果的影响其实非常大。这个结果来自 Google 的 Imagen 那篇 paper；Google 用的 encoder 是一个叫 T5（转录作 t five）的 encoder——总之就是一个文字的 encoder。

**5:17** · 图上有四个不同大小的版本，由小到大。图上用两个不同的 metric（转录作 major）衡量图片好坏：一个是 FID（转录作 fd），下一页投影片会讲 FID 是什么，总之 FID 越小代表你生出来的图片越好；另一个叫 CLIP score（转录作 quick score / cris bore），它是越大越好。下一页、下下页投影片也会告诉你 CLIP score 是什么。总之越往右下角越好；可以很明显看到，随着用的 encoder 越来越大，图片生成的品质越来越高。

**5:46** · 所以文字的 encoder 对结果非常重要。这其实也可以想象：对影像生成模型而言，如果你今天没有用额外的文字 encoder，

**6:16** · 它读过的文字就是那 5B 张图片（转录作 51 张图片，疑为 5B；与上一讲提到的 LAION 5.85B 同一量级）所带有的 caption，文字量还是很有限，可能很多奇奇怪怪的东西它不知道是什么。所以有一个好的文字 encoder，可以帮助它去处理那些在影像-文字成对资料里没见过的内容，比如新的词汇。因此文字 encoder 对结果的影响其实很大。

**6:46** · 相对而言，diffusion model 的大小似乎就没有那么重要。这边的 size 指的是 diffusion model 里那个 noise predictor 的大小——U-Net 的 size（转录作 unit size）。在 Imagen 那篇 paper 里面尝试用了不同大小的 diffusion model，发现增大 diffusion model 对结果的帮助比较有限。所以看起来，今天这些模型能有这么好的表现，文字的 encoder 其实非常重要。

| 把谁变大 | FID（越小越好） | CLIP score（越大越好） | 结论 |
| --- | --- | --- | --- |
| **文字 encoder**（4 个版本由小到大） | 下降 ↓ | 上升 ↑ | 生成品质明显变好：**影响很大** |
| **Diffusion model**（noise predictor / U-Net 的 size） | 改善有限 | 改善有限 | **不是关键因素** |

> **本节的实验结论**
> 在 Imagen 的这组比较里，**把文字 encoder 做大收益明显，把 diffusion model 做大帮助有限**。讲师解释：没有额外文字 encoder 时，模型只读过图文对数据里的 caption，词汇有限；好的 encoder 能处理没见过的词和概念。

## 三、评价指标：FID 与 CLIP Score

**7:13** · 什么是 FID？先要理解：怎么量一张图片的好坏。做影像生成时一个难题就是怎么评估模型做得好不好——已经给一段文字的时候，你根本没有标准答案；或者假设你准备了标准答案，你能说模型产生的结果跟标准答案不一样就是错的吗？也不能这么说吧。

**7:42** · 所以今天需要一些特别的方法来评估影像生成模型的好坏，其中一个很常用的叫 FID。FID 是什么？你得先有一个 pretrained 好的 CNN（转录作 cnm）、一个好的影像分类 model。然后把你手上的图片——不管是机器生成的还是真实的——通通丢进 CNN，得到 CNN 的 representation；这其实就是大家在作业三拿出来的那个 representation，对吧？

**8:11** · 拿出 representation 以后，把真实影像的 representation 和生成影像的 representation 画出来：图上蓝色点代表生成的图片通过影像分类 module 后产生的 representation。

**8:39** · 红色点代表真实影像经过这个图片分类系统得到的 representation。如果这两组 representation 越接近，就代表生出来的影像跟真实影像越接近；如果分得很远，就代表真实的影像跟生成的影像非常不像。那怎么算两组 representation 之间的距离呢？

**9:08** · FID 这边用的是一个其实很粗糙但有用的方法：假设这两组 representation 都是高斯 distribution——我知道这边有一万个可以吐槽的地方——但反正假设它们是高斯 distribution，然后算这两个高斯 distribution 的距离；这边算的是 Fréchet distance（转录作 french distance），就结束了。这方法看起来有点粗糙。

**9:38** · 但它的结果看起来是好的，跟人类的评估蛮一致的，所以 FID 现在仍然是非常常用的做法；甚至今天这么新的 Imagen 模型还是用 FID 作为评估基准之一。因为它算的是两组 distribution 之间的距离，所以这个分数越小越好，距离越小代表模型生成的结果越好。不过 FID 有一个问题……

**10:06** · ……你需要 sample 出很多 image（转录作 simple），不能只 sample 几张 image 就量 FID，要 sample 大量 image 才能量。像前一页投影片不是有一个 10k 吗？10k 就是 sample 了 10k 张 image 来量 FID 的意思。那 CLIP score（转录作 clip cover）是什么呢？现在讲 CLIP：CLIP 是 Contrastive Language-Image Pretraining（转录作 contrasted language image pretraining）的缩写。

**10:34** · CLIP 是用 400 million 的 image-text pair（转录作 taxpayer 的 data）训练出来的模型。它里面有一个 image encoder、一个 text encoder：text encoder（转录作 test encoder）读一段文字作为输入，产生一个向量；image encoder 吃一张图片（转录作 的一张）作为输入，产生一个向量。如果图片跟这段文字是 pair 的——

**11:03** · 就这段文字在描述这张图片——这当然有人标好哪段文字描述哪张图片——如果成对，这两个向量越近越好；如果不成对，这两个向量就要越远越好。CLIP 简单来说就是：把你机器产生出来的图片丢进去，也把你当时让机器生成图片的那段文字叙述丢进去，然后看 CLIP 算出来的两个向量的距离，看它们像不像。如果很像……

| 指标 | 衡量什么 | 需要什么 | 怎么算 | 方向 |
| --- | --- | --- | --- | --- |
| **FID** | 生成图分布 vs 真实图分布的距离 | 预训练 CNN（影像分类模型）+ 大量生成图（如 10k 张） | 两组 representation 各假设为高斯，算 Fréchet distance | **越小越好** |
| **CLIP score** | 生成图与文字 prompt 是否对应 | CLIP：image encoder + text encoder，400M 图文对训练 | 图片向量与文字向量求相似度 | **越大越好** |

> **两个方向别记反**
> FID 是**距离**，越低越好；CLIP score 是**相似度/匹配度**，越高越好。FID 不能只 sample 几张图就量，要大量（投影片示例是 10k 张）。

> **为什么 FID 粗糙却还在用**
> 它假设两组 representation 都是高斯分布，再用 Fréchet distance 量距离——讲师自己吐槽"有一万个可以吐槽的地方"，但结果跟人类评估蛮一致，所以连 Imagen 这么新的模型仍拿它当评估基准之一。

## 四、Decoder：训练时不需要文字

**11:32** · 就代表 CLIP score 高（转录作 psl 高），代表模型生出来的图跟那段文字有对应关系。这个就是 CLIP score。好，刚才讲的是 text encoder，接下来先讲 decoder。decoder 这个东西，它在训练的时候一般不需要影像跟文字成对的资料。

**12:00** · 你要训练中间的 generation model（比如 diffusion model），让它能吃文字的 embedding 再产生中间产物，这需要 paired data、需要影像和文字对应关系。虽然今天可以说收集到很多、5B 那么多（转录作 五个b脸）的影像-文字成对资料，但没有跟文字成对的影像是更多更多的。而这个额外的 decoder……

**12:25** · ……它的好处就是训练时不需要文字资料——单凭大量影像资料就可以自动把 decoder 训练出来。这个 decoder 怎么训练呢？如果 decoder 的输入是一张比较小的图，训练非常简单：把手上找得到的影像都拿出来，做 downsampling 变成小图……

**12:55** · ……这样就有了成对资料，可以训练 decoder 把小图变成大图，就结束了。如果中间产物不是小图，而是某种 latent representation（转录作 later representation），怎么训练一个能把 latent representation 还原成图片的 decoder 呢？那你就要训练一个 auto-encoder：它有 encoder 把一张图片变成 latent representation……

**13:24** · ……然后把 latent representation 通过 decoder 还原回图片（转录作 还原 ui 的图片），让输入跟输出越接近越好。像这样的套路我们前一堂课已经讲过了。总之训练好这个 encoder 和 decoder 以后，把 decoder 拿出来用；这个 decoder 就可以吃一个 latent representation、还原回一张图片。这是中间产物是 latent representation 的 case。

**13:51** · Imagen 用的是前面"把小图当中间产物"的方法；Stable Diffusion 还有 DALL·E 用的是把 latent representation 当作中间产物。那通常这个中间产物长什么样子？具体一点，通常做法是这样：假设输入图片是 \(H\times W\times3\)，\(H\) 是高、\(W\) 是宽，"3"是说每个像素其实由 RGB 三个数字表示。

**14:18** · 通常你的 latent representation 可以写成 \(h\times w\times c\)，所以也可以把它看作一张小图，只是这张小图人类看不懂。这个 \(h\) 跟 \(w\) 就是大 \(H\) 跟大 \(W\) 做 downsampling 的结果（转录作 单cp）；比如小 \(h\) 可能是大 \(H\) 除以十、小 \(w\) 可能是大 \(W\) 除以十（转录作 图主使，语义不清）等等。

**14:47** · 这个 \(c\) 代表 channel，代表在这张小图上每个位置是用多少个数字来表示。如果 \(C=4\)（转录作 c40），就代表每一个位置是用 4 个数字来表示（转录作 十个数字）。

| 中间产物 | 怎么得到 | Decoder 怎么训练 | 代表 |
| --- | --- | --- | --- |
| **小图**（人看得懂） | 原图 downsampling | 直接拿"小图 ↔ 原图"成对训练，学小图→大图 | Imagen（64×64 → 1024×1024） |
| **Latent representation**（人看不懂） | 用 encoder 压缩 | 训练 auto-encoder：encoder 压缩、decoder 重建，输入输出越接近越好；训完只用 decoder | Stable Diffusion、DALL·E |

| 对象 | 形状 | 含义 |
| --- | --- | --- |
| 输入图片 | \(H\times W\times3\) | 高 \(H\)、宽 \(W\)，3 个 RGB 通道 |
| 中间产物（latent） | \(h\times w\times c\) | \(h,w\) 约为 \(H,W\) 的 1/10（讲师举例）；\(c\) 为 channel，讲师举例 \(c=4\)；可看作"人看不懂的小图" |

> **整理者补充：真实 Stable Diffusion 的 VAE**
> 讲师用"除以十、\(c=4\)"做示意。Stable Diffusion 实际的 VAE 是 **8 倍下采样、4 通道**：\(512\times512\times3\) 的图压成 \(64\times64\times4\) 的 latent。原理与本节一致，只是倍率/尺寸属于具体实现参数。

> **Decoder 的关键性质**
> 训练 decoder **不需要文字标注**，所以能用海量无标注图片；需要图文成对资料的是中间的 generation model。

## 五、Generation Model：把 Diffusion 搬到 Latent 上

**15:16** · 最后进入 generation model 的部分。generation model 的作用就是吃文字的 representation，产生一个压缩的结果、一个中间产物。

**15:42** · 图片压缩的结果。怎么做呢？我们已经讲过 diffusion model 的概念，唯一不一样的地方是：之前做 diffusion process 时 noise 是直接加在图片上的；但现在我们要 diffusion model 产生的东西已经不是图片了，那怎么办？

**16:10** · 我们的 noise 要加在中间产物上、加在 latent representation 上。假设今天拿 latent representation 当作中间产物，做法就是：先拿一个 encoder，encoder 吃一张图片、产生 latent representation；接下来你的杂讯加在这个 latent representation 上——你会 sample 一个杂讯，这个杂讯的 dimension 跟 latent representation 的 dimension 一样；sample 一些杂讯加进去，然后稍微变一点（转录作 编一点），再 sample 一些杂讯、再变一点，以此类推，直到最后你加了过多杂讯，latent representation 变成纯粹从杂讯里 sample 出来的样子。然后接下来就是 train the noise predictor，这跟一般的 diffusion model 完全一模一样：

**16:38** · 把加入杂讯以后的 representation 当作输入；也需要"现在是第几个 step"当作输入；还需要文字当作输入，但现在文字是用 latent representation（也是一排向量）来表示。所以把加入 noise 以后的 latent representation，通过文字 encoder（转录作 文字 decoder）得出来的文字理解结果……

**17:06** · ……这段文字以后的结果，跟"现在是第几个 step"一起丢到 noise predictor 里面，希望它就可以把 noise 猜出来（转录作 fc 出来），就这样。然后今天在生图的时候，做法是：你有一个纯粹从 normal distribution sample 出来的 latent representation——它的大小像一张小图的样子。

| 对比项 | 普通 diffusion（上一讲 / 像素空间） | Latent diffusion（本讲 / Stable Diffusion 等） |
| --- | --- | --- |
| 加噪对象 | 图片 \(x\) | 中间产物 / latent representation \(z\) |
| 噪声的 dimension | 与图片相同 | 与 latent representation 相同 |
| Noise predictor 的输入 | 加噪图片 + step id（+ 文字） | 加噪 latent + step id + 文字 encoder 输出 |
| 生成时起点 | 从 normal distribution sample 的"图片大小杂讯" | 从 normal distribution sample 的 latent（形状像小图） |
| 怎么变成图 | 去噪完直接就是图 | denoise 完还要丢给 decoder 才变成图 |

> **唯一的改动**
> 算法和训练目标跟 DDPM 完全一样；**只是把"加噪/去噪"的对象从图片换成中间产物（latent）**。文字还是作为额外输入喂给 noise predictor。

## 六、生成阶段：为什么 Midjourney 是"从模糊到清晰"

**17:36** · 但是它是从这个 normal distribution 里 sample 出来的（转录作 存它是从这个 normal distribution 里面 sample 出来的）。然后你把这个东西加上这段文字，丢给一个 denoise 的 module（转录作 dnoise / deos 的 module），去掉一些 noise；这个步骤反复继续下去，再通过 denoise module 再去掉一些 noise，反复继续，直到通过一定次数的 denoise 之后，产生出来的结果做好了。

**18:03** · 丢给 decoder 就可以生成了（转录作 删除了）。所以你会发现：你在用 Midjourney（转录作 me journey）的时候，它背后是 diffusion model；但你看它生图的时候，有一个生图的过程，从模糊慢慢到清楚。如果是 diffusion model，你应该看到一开始是完全 random 的杂讯（转录作 render）、白噪音，就跟电视机坏掉一样，然后白噪音越来越少、越来越少，你的图才生出来（转录作 土才生出来）。但用 Midjourney 的时候，它生图不是这个样子。

**18:31** · 你会发现它的图是从一张模糊的图、只看得到轮廓，然后越来越清楚，越来越清楚，中间有时候会产生某个物件，画到最后还会不见。为什么这样？就是因为他其实是把这个 process 里面每一次产生出来的 latent representation，通过 decoder 以后拿出来给你看。所以虽然这个东西是一个……

**19:00** · ……从高斯 distribution（转录作 高深 distribution）sample 出来的东西，但你通过 decoder 以后，它看起来就是一张比较模糊的图，不会看起来像是有高斯 distribution、有噪音加在上面。这就是为什么 Midjourney 的中间产物其实也是人看得出来是什么东西的图：他就把这些中间产生出来的 latent representation 丢给 decoder，然后再产生结果给你看。

**19:29** · 那这个就是今天 Stable Diffusion（转录作 style dr）的文字生影像（转录作 文字深影像）framework，就是三个步骤：文字的 encoder、一个 image generation 的 model 生出（转录作 三的）中间产物、decoder 做最后的处理。你会发现最好的影像生成模型基本上都是这样子的。

| 你看到的 | Midjourney 显示的样子 | 实际上发生了什么 |
| --- | --- | --- |
| 起始 | 模糊、只看得到轮廓的图 | latent 是从 normal distribution sample 出来的纯噪声 |
| 过程 | 越来越清楚；物件出现、有时又消失 | 每一步 denoise 得到新的 latent |
| 为什么不是白噪音 | 每一帧都把当前 latent 先通过 decoder 解码再显示 | decoder 把"人看不懂的噪声 latent"变成"模糊但看得懂的图" |

> **别理解错**
> Midjourney 中途显示的"模糊轮廓"不是直接在像素上做 diffusion，而是**每步 latent 经 decoder 解码后的可视化**；在 latent 空间里，起点仍然是纯高斯噪声。

## 七、速查表

| 概念 | 英文 | 一句话 |
| --- | --- | --- |
| 文字编码器 | Text encoder | 把 prompt 变成向量；可用 CLIP / GPT / BERT / T5 |
| 生成模型 | Generation model | 吃杂讯 + 文字向量，产出图片压缩版；通常用 diffusion model |
| 解码器 | Decoder | 把压缩版还原成图；训练不需要文字 |
| 中间产物 | 小图 / latent representation | Imagen 用小图；Stable Diffusion、DALL·E 用 latent |
| 分布距离 | FID | 两组 CNN representation 高斯分布的 Fréchet 距离，越低越好，要 sample 大量图 |
| 图文匹配度 | CLIP score | 生成图与 prompt 在 CLIP 空间里的相似度，越高越好 |
| 潜在扩散 | Latent diffusion | 噪声加在 latent 上而不是像素上；出图前还需 decoder |

关键数字：CLIP 用 400M 图文对训练；FID 评估示例 sample 10k 张；Imagen 先生成 64×64 再放大到 1024×1024；图文成对数据量约 5B；latent 形状 \(h\times w\times c\)，讲师举例 \(h\approx H/10\)、\(c=4\)。

## 八、易错点清单

1. **文字 encoder 的作用容易被低估**：Imagen 实验里，encoder 变大、FID 下降、CLIP score 上升；diffusion model（noise predictor / U-Net）变大则帮助有限。
2. **FID 与 CLIP score 方向相反**：FID 是距离，越小越好；CLIP score 是相似度，越大越好。
3. **FID 不是精确的分布距离**：它把两组 CNN representation 假设成高斯再算 Fréchet distance，属于粗糙但有效的近似；用的是预训练 CNN 的 representation，不是生成模型的 latent。
4. **FID 要大量样本**：不能只 sample 几张图就量，投影片示例是 10k 张。
5. **需要图文对的是 generation model，不是 decoder**：decoder 只需要大量图片（小图→大图，或 auto-encoder 重建）就能训练。
6. **Imagen 与 Stable Diffusion 的中间产物不同**：Imagen 是 64×64 小图（人看得懂），Stable Diffusion / DALL·E 是 latent（人看不懂）；Imagen 的 decoder 本身也是 diffusion model。
7. **Latent diffusion 的噪声加在 latent 上**，不是图片上；生成时从高斯 latent 开始，去噪完还要 decoder 才能得到图。
8. **Midjourney 的"模糊轮廓"是 decoder 解码后的可视化**，不是像素空间里把白噪音一步步去掉。

## 九、自测

> **试着不看笔记回答**
> 1. 文生图模型的三个元件分别是什么？哪个训练时需要图文成对资料？
> 2. 为什么讲师说文字 encoder 比 diffusion model 的规模更重要？依据是什么实验？
> 3. FID 和 CLIP score 各自衡量什么、越大还是越小越好？
> 4. Imagen 与 Stable Diffusion 的中间产物有什么不同？各自的 decoder 怎么训练？
> 5. Latent diffusion 跟普通 DDPM 唯一的区别是什么？
> 6. 为什么 Midjourney 生图时看到的是"模糊→清晰"，而不是"白噪音→清晰"？

**答案要点**

1. Text encoder / generation model / decoder。text encoder 通常用预训练模型；generation model 需要图文成对资料；decoder 只要大量图片。
2. Imagen 实验：T5 encoder 由小到大，FID 下降、CLIP score 上升；把 diffusion model（noise predictor / U-Net）加大改善有限。原因：额外 encoder 提供更广的语言理解，能处理 caption 里没见过的词。
3. FID：两组 CNN representation 假设为高斯的 Fréchet 距离，衡量生成分布与真实分布的差距，越小越好，且要 sample 大量图（10k）。CLIP score：生成图与 prompt 在 CLIP 空间的相似度，越大越好。
4. Imagen 用 64×64 小图（人看得懂）：用原图 downsampling 得到小图，成对训练"小图→大图"，decoder 本身是 diffusion model，放大到 1024×1024。Stable Diffusion / DALL·E 用 latent（人看不懂）：训练 auto-encoder（encoder 压缩 + decoder 重建），训完只用 decoder。
5. 算法不变，加噪/去噪的对象从图片换成 latent representation；噪声 dimension 对应 latent；出图前再 decoder。
6. Midjourney 每一步都把当前 latent 丢给 decoder 解码显示，所以看到的是模糊轮廓而非噪声；latent 本身仍是高斯噪声起步。

## 十、下一步

- 先回看 [扩散模型（Diffusion Model）｜李宏毅 2023 精读笔记](/pxc/blog/study-notes/deep-learning-cb79ce7262/) 的 DDPM forward / reverse process；本讲就是把同一套算法搬进 latent 空间。
- 原始论文：DDPM（Ho et al., 2020）、CLIP（Radford et al., 2021）、Imagen（Saharia et al., 2022）、Latent Diffusion / Stable Diffusion（Rombach et al., 2022）。
- 动手路线：作业六的无条件 DDPM → 加 text encoder 条件 → 加 VAE 做 latent diffusion；用 FID / CLIP score 做评估。
- 可思考：decoder 既然只用图片训练，能不能先用海量无标注图片把它训好，再单独训 generation model？这正是这套"分开训练再组装"框架的好处。

## 来源

- [B 站：扩散模型 - Diffusion Model【李宏毅 2023】（p=2）](https://www.bilibili.com/video/BV14c411J7f2/?p=2)
- 原视频：https://www.youtube.com/watch?v=ifCDXFdeaaM&t=210s
- [课程课件（台大 ML 2023 Spring）](https://speech.ee.ntu.edu.tw/~hylee/ml/2023-spring.php)
- 原始剪藏：扩散模型 - Diffusion Model【李宏毅2023】 1
- 上一讲笔记：[扩散模型（Diffusion Model）｜李宏毅 2023 精读笔记](/pxc/blog/study-notes/deep-learning-cb79ce7262/)
