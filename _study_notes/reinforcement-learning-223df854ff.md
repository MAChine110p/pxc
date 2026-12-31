---
title: 强化学习（Reinforcement Learning）｜李宏毅 精读笔记
layout: study-note
permalink: /blog/study-notes/reinforcement-learning-223df854ff/
course: 李宏毅 · 强化学习
topic: 强化学习
source_url: https://www.bilibili.com/video/BV1XP4y1d7Bk/
---

这一讲是李宏毅机器学习课里讲 **Reinforcement Learning（强化学习）** 的一堂总览课（约 66 分钟，含一次 10 分钟休息）。它不先讲 MDP、也不讲 DQN，而是**直接沿「policy-based → policy gradient → actor-critic → A3C」这条线**走：先用下围棋、聊天机器人、Space Invaders 说明 RL 在干什么、难在哪；再把 actor 定义为「吃 observation、吐 action 的神经网络」；然后用三步法把「学 actor」写成优化问题；接着完整推导 policy gradient 的最终公式；最后讨论为什么要乘整条 trajectory 的 reward、为什么要除 $$p_\theta$$、为什么需要 baseline，并顺势引出 critic。

> **校对说明**
> 本讲无同目录 clean.txt，笔记以原始转写稿为准逐段校对；可确认的 ASR 误识（agent→ASIAN、state→stay、reward→女巫/滤波、policy→拍、critic→quick、gradient ascent→规定 design 等）按上下文改正并在行内以「转录作 xxx」留痕。讲师本人的口语重复、举例、题外话尽量保留原意；语义拿不准的句子保留并加注。

## 一、开场：为什么今天要讲 RL

**0:00** · 好，reinforcement learning 其实是一个很大的题目，所以我下面加了一个星号（转录作「散」）：**开头就是学习一些皮毛，剩下时间我们讲的都是皮毛**。这年头讲 deep reinforcement learning（转录作「dev force learning」）大家就会觉得很兴奋。为什么呢？因为 2015 年 2 月，Google 在 *Nature* 上面发了一篇 paper，

**0:26** · 用 reinforcement learning 的方法来玩 AI 的小游戏，然后都可以通电人类（台语「电」= 打败）。后来 2016 年春天，又有大家都耳熟能详的 AlphaGo，也是可以通电人类下棋。那 David Silver 就觉得：AI 就是 deep reinforcement learning（转录作「reforcement learning 加 d learning」），而 reinforcement learning + deep learning 就是 deep reinforcement learning 这个东西。

**0:54** · 现在讲起来大家都觉得很兴奋的样子。那 reinforcement learning 是什么呢？里面会有一个 **agent**（转录作 ASIAN）跟一个 **environment**。这样讲可能有点抽象，等下会举具体例子告诉大家 agent 跟 environment 分别可以吃什么。我找个喉糖出来吃一下。

> **本节坐标**
> 两条引爆线：2015 年 2 月 **DQN/Atari（Nature）** 与 2016 年春天 **AlphaGo**；一句话：**RL + DL = Deep RL**。

## 二、Agent 与 Environment：四个核心词

**1:24** · 那为什么我一直咳嗽都不会好？这其实是没有什么关系，我记得我是高三的时候不知道怎么回事一直咳嗽，咳久了就好了。好，那这个 agent 呢它会有 **action**（转录作 ACIATION），它要去看这个世界，

**1:53** · 看到世界的种种变化。它这个 action 呢又叫做 step……你在看 reinforcement learning 的时候，常常看到那个词叫做 **state**（转录作 stay）。这个 state 很容易误导人：你听到 state，总会觉得它应该翻译成「状况」，但「状况」感觉是系统的状态，而不是环境的状况。

**2:22** · 大家了解我的意思吗？所以我就用 **observation** 这个词，或许更贴切——就是你的 machine 所看到的东西。所以这个 state 其实指的是**环境的状况**，也就是你的 machine 所看到的东西。在 reinforcement learning 领域才会有这种 **POMDP**（转录作「胖DP」）的做法：POMDP 就是 partially observable MDP（转录作 pass your observe the day），就是我们 state 只能观察到一部分的情况。如果今天这个 state 是 machine 本身的 state，

**2:51** · 那怎么会有那种「某个 state 我会不知道」的情况？就是因为这个 state 其实是**环境的 state**。如果你把 state 当作 machine state，会搞不清楚那个 partially observable state 那一套想法到底在干嘛——因为 state 其实是 environment 的 state，机器有可能没有办法看到整个环境的 state，所以才会有 partially observable state 这个想法。总之我今天没有讲那个，但这个 state 其实就是 observation，你以后有机会看文献，

**3:20** · 再看看我说得对不对。好，machine 呢会做一些事情，它做的事情就叫做 **action**。它做的这些事情会影响环境，跟环境产生一些互动、对环境造成一些影响。因为它对环境造成了影响，它会得到 **reward**：这个 reward 就告诉它说，它的影响是好的还是不好的。

**3:50** · 我今天举个抽象的例子：一个机器人看到一杯水，它 take 一个 action，这个 action 就是把水打翻了。Environment 就给它一个 negative reward（转录作「negative 的滤波」），因为人告诉它不要这么做。接下来，因为水被打翻了——在 reinforcement learning 里面这些事情都是连续的——所以接下来它看到的 observation

**4:20** · 就是水被打翻的状况。而水杯打翻的时候，它决定采取另外一个 action（转录作「配合另外一个 ash」），决定要把这个水擦干净（转录作「马擦干净」）；人觉得它做得很对，它就得到一个 positive reward。那 machine 要做的事情、它生来的目标，就是去学习采取那些 action：根据过去得到的 positive reward 跟 negative reward，去学习采取可以让 reward 被 maximize 的那些 action。

> **四个词一次对齐**
> - **agent**：做决定的主体（machine）。
> - **observation / state**：agent 看到的**环境**状况（不是 machine 自己的状态）。
> - **action**：agent 对环境做的动作。
> - **reward**：环境反馈的分数，告诉它这样做是好还是不好。
> 循环：observation → action → reward + 新 observation → …… 目标：**maximize reward**。

## 三、AlphaGo：把四个词对到棋盘上

**4:49** · 这个就是它存在的目标。如果用 AlphaGo 做例子：一开始 machine 的 observation 是什么？就是棋盘。棋盘可以用一个 $$19\times19$$ 的 matrix 来描述它，所以 AlphaGo 的 observation 就是棋盘。接下来它 take action，action 是什么？就是落子的位置。

**5:17** · 它的 action 就是放一个棋子到棋盘上，落子、一直这样下。下在这里、下在 $$3\text{-}3$$、下在 $$3\text{-}3$$（转录作「下载33」）。再接下来，在围棋这个游戏里面 environment 是什么？其实就是**你的对手**。你落子在什么位置，就会影响你对手的反应。

**5:46** · 总之你落子以后，你的对手会有反应，所以你看到的 observation 就变了：对手下一个白子在这个地方，你的 observation 就变；机器看到另外一个 observation 以后，它又要决定它的 action，再采取某个行动——比如落在另外一个位置。所以让机器下围棋就是这么一回事。那今天在学习这个 case 里面，它是个还蛮困难的

| 要素 | 打翻水杯 | 下围棋（AlphaGo） |
| --- | --- | --- |
| observation | 水被打翻的状况 | 棋盘 $$19\times19$$ matrix |
| action | 把水擦干净 | 落子的位置（如 3-3） |
| environment | 物理世界 | **对手**（对手会回应） |
| reward | 人给的 ± 反馈 | 赢为正、输为负 |

## 四、RL 难在哪：稀疏奖励 + 没有标准答案

**6:16** · reinforcement learning 的 task（转录作 test）。因为多数时候你得到的 reward 都是 0——落子下去通常什么事也没发生，只有在你赢了或输了的时候才会得到 reward：赢了 reward 是正，输了 reward 是负。所以做 RL 最困难的地方就是：**有时候你的 reward 是很 sparse 的**。

**6:46** · 只有少数的 action、在少数情况你才能得到 reward。它的难点就是：机器怎么在只有少数 action 会得到 reward 的情况下，发现正确的 action？这是个很困难的问题。那怎么训练呢？怎么学习下围棋呢？它就是不断找某个对手一直下一直下，有时候输有时候赢，然后接下来它就去调整。

**7:14** · 它看到 observation 跟 action 之间的关系，里面有个 model 会调整：看到 observation 要采取什么 action，还要调整那个 model，让得到的 reward 可以被 maximize。那我们可以比较一下：今天下围棋，如果用 supervised learning 跟 reinforcement learning（转录作「SUPERVISUNNY 和 UNSUPERVISUNY」，按上下文应为两者对比），得到的结果会有什么差别？如果是 supervised learning，你就是告诉机器：

**7:44** · 看到这样子的盘式，你就落子在这个位置；看到另外一个盘式，你就落子在另外一个位置。Supervised learning 会不足的地方是：当我们用 reinforcement learning 的时候，往往是你不知道、连人都不知道正确答案是什么，所以在这个 task 也不太容易做 supervise。因为围棋里看到这个棋盘，到底下一个位置

**8:13** · 最好的点是哪里？其实有时候人也不知道。机器可以看着棋谱学，但棋谱上面的应对不见得是最 optimal 的。所以用 supervised learning 可以学出一个会下围棋的 AI，但它可能不是真正最厉害的。用 supervised learning，就是 machine 找一个老师（转录作「筹一个老师」）；老师告诉它：每次看到这样子的盘式，你要下什么样的位置；看到那样的盘子，

**8:42** · 你要下什么样的位置——这个是 supervised learning。如果是 reinforcement learning 呢，就是让机器不管它，找一个人跟它下围棋，下一下以后如果赢了就得到 positive reward，输了就得到 negative reward。赢了它就知道：之前的某些下法可能是好的；但没有人告诉它，什么样的下法、在这几百步里面的哪几步是好的、哪几步是不好的。

**9:12** · 没有人告诉它这件事，它要自己想办法去知道。在 reinforcement learning 里，你是从过去的经验去学习，但没有老师告诉你什么是好的、什么是不好的。其实在做 reinforcement learning 下围棋这个 task 里，machine 需要大量的 training example，它可能要下过 3000 万盘棋以后，才能变得很厉害。

**9:40** · 但因为没有人可以真的陪它下 3000 万盘棋，所以大家都知道 AlphaGo 的解法就是：让两个 machine 互相下（转录作「论两个M训练」），自己互相训练。AlphaGo 其实先做 supervised learning，先认得不错以后，再让去做 reinforcement learning。Reinforcement learning 也可以被用在 chatbot（转录作 CHR）上面，怎么用呢？我们之前有讲过 chatbot 怎么做：

**10:09** · 就是训练一个 **sequence-to-sequence model**（转录作 sequent model），input 是一句话，output 就是机器人的回答。如果用 supervised learning，欠缺的就是告诉你的训练说：有人跟你说 hello 你要讲 hi，有人跟你说 bye bye 你要说 bye。如果是 reinforcement learning 的做法，就是那 machine（转录作鲁迅）胡乱去跟人讲话，讲一讲以后人最后就生气了。

**10:38** · Machine 就知道：它讲的某一句话可能讲得不太好；但没有人告诉它到底哪一句话讲得不好，它要自己想办法发掘这件事。这个想法听起来很 crazy，但真的有 machine 这样做（转录作「有缺乏是这样认」）：让 machine 一直跟人讲话，然后学习看人多生气、或者没有生气，去学怎么跟人对话。

**11:07** · 这个学习太慢了：可能要讲好几百万次、跟好几百万人对话才能学会。但一个 AI 跟好几百万人对话，大家都会很反感，没有人要跟它对话。所以怎么办？就用 AlphaGo style 的讲法：让两个 agent 互相讲、两个 machine 互相对话。它们可能都乱讲：一个说 see you，另外一个就说 see you，然后再说 see you，陷入无穷的 loop（转录作「路过」）。

**11:37** · 然后这两个 machine 就一直乱讲、对话；对话完以后还是需要有人告诉它说它们讲得好还是不好。在围棋里面比较简单，因为输赢很明确：赢了 positive、输了 negative，写个程序判读就好。但如果是对话就很麻烦：可以让两个 machine 互相对话，

**12:06** · 它们可以对话好几百、好几百万次，但问题是你不知道怎么评断——没有人告诉那两个 machine 说你们现在聊天到底聊得好还是不好。这算是一个「善待客服」的问题（转录作「善待客服」，语义不明，疑为「很麻烦的问题」）。文献上的方法——可能不见得是最好的——就是说：人去写一些规则（转录作「定个弱」，实为 define reward），paper 里写的规则也蛮简单的，就几条规则，这些规则会去检查

**12:36** · 那个 agent 的对话记录：如果讲得好就给它 positive reward，讲得不好就给它 negative reward。讲得好或不好都是人自己主观定的，所以也不知道人定的好不好。然后我们训练 machine 就从这个 reward 里面去学：怎么样讲才是好。其实我可以在这边做一个预言：我觉得接下来就会有人用 **GAN**（转录作「get 呢」）来做这个 reward（转录作「确罢」）。

**13:05** · 虽然现在还没看到，但很快会有人干这么一件事。怎么做呢？你就 train 一个 **discriminator**，这个 discriminator 会看真正人的对话跟那两个模型的对话，判断说你们现在这两个 agent 的对话像不像人。如果像的话，它就去抓「像人还是不像人」，接下来那两个 agent 的对话，它们就会想要骗过那个 discriminator，

**13:34** · 让它讲得越来越像人。Discriminator 判断「像人还是不像人」的这个结果，就是 reward（转录作「比wok」）。等于是用 discriminator 自动生成 reward 的方式，我相信很快就会有人做这件事。其实 reinforcement learning 有很多应用，特别适合的就是：**人也不知道怎么做、没有 label data**。

> **本讲的三个例子分工**
> - **AlphaGo / 下围棋**：reward 稀疏（只有输赢）；demonstrate「没人给标准答案」→ 两个 machine 互下。
> - **Chatbot**：连「哪句话讲坏了」都没人知道 → 人写规则 / 用 GAN 的 discriminator 当 reward。
> - **Space Invaders**：reward 延迟 + 需要探索，下一节展开。

## 五、RL 适合什么：四个应用

**14:02** · 这个时候用 reinforcement learning 是最适合的。比如说在我们的语音实验室，我们有做 **interactive retrieval**：有一个搜寻系统，使用者说「我想找跟 US president 有关的事」。

**14:31** · Machine 可能觉得「US president」太泛了：很多人都当过美国总统，到底要知道跟美国总统什么有关的事？那它就会反问你问题。它就问：「你是不是要找跟选举有关的事？」等等（转录作「跟窗户有关」）。它要反问什么问题，这个人也不知道，我们人也不知道要问什么样的问题才是好；但是你可以用 reinforcement learning 的方式让 machine 学习：问

**15:01** · 什么样的问题可以得到最高的 reward——reward 可能就是最后搜寻结果使用者觉得有多好。但每一次、每问一个问题，它得到的就是 negative reward，因为每问一个问题对人来说就是 extra effort，所以应该要有一个 negative 的 reward。Reinforcement learning 还有很多 application，比如开直升机、开无人车，或者据说 DeepMind 用 reinforcement learning 来帮 Google 的 server 节点省电。

**15:30** · Reinforcement learning 还可以让 machine 产生句子（转录作「产生质疑」）：很多 task 里 machine 都需要产生句子，比如 summarization 或者是 translation。这种产生句子的 task 有时候还蛮麻烦的：有时候你训练产生出来的句子它是好的，可是却跟答案不一样——正确答案类型有很多种（转录作「全职类型」），虽然有一个标准的答案资料，

**15:58** · 但你现在产生出来的跟标准答案不一样，并不代表它是坏的。这个时候如果能引入 reinforcement learning，其实是会有帮助的。Reinforcement learning 最常用的 application 就是现在最强的 application——打电玩。打电玩的 application 现在已经满坑满谷，如果你想玩的话，现在都有现成的 environment。

## 六、打电玩：像人一样只看 pixel

**16:28** · 是让你在现成的环境（转录作「vim」）上面去玩，有一个叫做 **Gym**（转录作「G啊」），是 OpenAI 开发的；Gym 比较旧，最近他们又开了 **Universe**，里面有很多 3D 游戏。每次讲「训练 machine 玩游戏」就会有一个问题：machine 不是本来就已经会玩游戏了吗？

**16:56** · 那些游戏里面不是本来就已经有一个 AI 了吗？但你要让 machine 用 reinforcement learning 的方法学玩游戏，跟那些已经内建的 AI 其实是不一样的。因为 machine 学习怎么玩这个游戏，其实是跟人一样——它就是坐在荧幕前；

**17:24** · 也就是说它看到的东西并不是从城市（程式）里面截取出来的，它看到的就是荧幕画面，跟人一样，就是 **pixel**。训练 machine 用 reinforcement learning 玩这些电玩的时候，它看到的就是 pixel；接下来要 take 哪个 action、看到这个画面要做什么事情，是它自己决定的，并不是人写程式告诉它「if 你看到这个东西，你就做什么」。

**17:52** · 它是自己学出来的。举例来说，我们训练 Space Invaders——Space Invaders 就是那个「小蜜蜂」（还是大黄蜂？翻译不太重要），我们等一下举例都用 Space Invaders 做例子，所以我可以稍微解释一下这个游戏：在这个游戏里，你可以 take 一个 action，

## 七、Space Invaders：一局游戏长什么样

**18:19** · 三个：左右移动和开火。那它怎么玩这个 video game 呢？整个 scenario 是这样：首先你会看到一个 **observation**，这个 observation 就是荧幕的画面，也就是荧幕画面里面的 pixel。

**18:46** · 开始的 observation 我们就叫它 $$s_1$$。一开始 machine 看到 $$s_1$$，这个 $$s_1$$ 其实就是一个 matrix（转录作 metric）——每个 pixel 用一个 vector 来描述它，所以应该是三维的 tensor，因为它有颜色。看到画面以后，它要决定 pick 哪个 action，现在只有三个 action 可以选择。

**19:16** · 比如说它决定往右移。每次 machine take 一个 action 以后会得到一个 reward。只是往右移，这个 reward 是什么？就是左上角的分数。往右移不会得到任何 reward，所以得到的 $$r_1$$ 是 0（转录作「四比」）。Machine take 完 action 以后，action 影响环境，

**19:46** · 所以看到的 observation 就不一样了。新看到的 observation 叫做 $$s_2$$，但有点不一样，因为它自己往右移了；当然这些外星人也会稍微移动一点。外星人移动跟 machine take 的 action 没有关系——有时候环境的变化本来就跟 action 没有关系，有时候环境的变化是纯粹随机的，根本跟 take action 没有关系。

**20:15** · 看到 $$s_2$$，接下来我这边主要讲：通常这个环境会有一些 **random**（转录作 render）的变化，而这个 random 变化根本跟 take 的 action 没什么关系。比如说这边突然多出一个子弹——外星人什么时候要放子弹，我觉得应该就是随机的。看到 $$s_2$$ 以后它要决定采取哪个 action，这是 $$a_2$$。假设它决定：好，它要射击。

**20:45** · 然后它决定射击，假设它成功杀了一只外星人，就会得到一个 reward。杀不同的外星人得到的分数不一样，假设它杀了一个 5 分的外星人，那它看到的 observation 就变了——少了一只外星人，这是第三个 observation。这个过程就一直进行下去。

**21:12** · 直到某一天，在第 $$T$$ 步的时候，machine take action $$a_T$$，得到 reward $$r_T$$，进入另外一个 state，这个 state 是 **terminal state**，它会让游戏结束。在 Space Invaders 里，terminal state

**21:41** · 就是你被杀死、游戏就结束了。所以 machine 可能 take action 往左、得到 reward，然后不小心撞到外星人的子弹就死了，游戏就结束。从这个游戏开始到结束，对 machine 来说，它要做的事情就是不断去玩这个游戏，它要学习怎么在一个 **episode** 里面 maximize

**22:11** · 它可以得到的 **total reward**——它必须要在死之前杀掉最多的外星人，而且要闪避外星人的子弹，让自己不要那么容易死。Reinforcement learning 的难点在哪里？还有两个难点。

**22:39** · 第一个难点是：**reward 的出现往往是会延迟的**（转录作「有点累」）。在 Space Invaders 里，其实只有开火这件事情、而且要隔一段距离（转录作「隔着绕一窝」）才可能得到 reward，都是开火以后才得到 reward。如果 machine 只知道「开火以后就得到 reward」，

**23:08** · 那它最后认出来的结果就是：它只会疯狂开火。对它来说，往左移、往右移没有任何 reward，它不想做；但实际上往左移、往右移这些移动，对开火能不能得到 reward 这件事有很关键的影响。虽然这些移动本身没有办法让你得到任何 reward，但它可以帮助你在未来得到 reward。

**23:37** · 这件事情其实就像是在规划未来一样，所以训练需要有这种远见（vision），它才能把电玩学好。下围棋有时也是一样：短期的牺牲可以换来最后比较好的结果，就像虚竹把自己的子都送死一块，结果最后反而赢了。另一个难点就是：你的 agent 所采取的行为会影响它之后看到的东西。

**24:02** · 所以你的 agent 要学会去探索这个世界。如果在 Space Invaders 里，你的 agent 总是只会往左移、往右移，从来不开火，它就永远不知道开火可以得到 reward；或者它从来没有试着击杀最上面那台紫色母舰，

**24:30** · 就永远不知道击杀那个东西可以得到很高的分数（转录作「很高的如果」）。所以要让 machine 知道要去 **explore** 这件事：它要去探索它没有做过的行为——虽然这个行为可能有好的结果、可能有坏的结果，但探索没有做过的行为，在 reinforcement learning 里也是很重要的一件事情。

> **RL 的两大难点**
> 1. **延迟奖励（delayed reward）**：真正得分的动作（开火）看不到「移动」的价值；只看得见即时 reward 的 agent 会退化成「原地疯狂开火」。
> 2. **探索（exploration）**：agent 只试自己会的动作，就永远不知道没试过的动作（开火、打紫色母舰）有多好。

## 八、课程的讲法：跳过 MDP 和 DQN，直接讲 A3C

**24:58** · 等一下要讲什么？Reinforcement learning 有一个 typical 的讲法：你要先讲 **Markov Decision Process（MDP）**（转录作 michael decision process）。但如果我们今天先讲 MDP 的话，讲完 MDP 就下课了——只会听到 MDP。而且太多课程有讲 MDP，所以我觉得我们不要从 MDP 开始讲起。我知道在 reinforcement learning 里面，过去很红的一个方法叫做 **DQN**（Deep Q-Network），

**25:26** · 那我们今天也不讲 DQN，因为那些东西现在都已经被打趴了。现在最强的方法叫做 **A3C**（转录作「A3 一定」），不过说出来已经有点退流行了；你会发现现在最强的那些 agent 都是用 A3C 的，像刚才看到自己玩游戏的例子就是用 A3C 的。所以我想不如直接来讲 A3C。

**25:53** · 这就是「迎头赶上」的概念，直接讲最新的东西。要讲 A3C 之前，我们需要知道：reinforcement learning 的方法分成两大块，一个是 **policy-based**，一个是 **value-based**。Policy-based 的方法其实是

**26:23** · 比较后来才有，应该先用 value-based 的方法，所以一般教科书讲 value-based 比较多、讲 policy-based 比较少。比如你看那个 Sutton 的书（转录作「session 这里有一本 reinforcement learning 的 bible 叫做支持的 certain certain 写」）：在 1998 年（转录作「九七九七版」）的教科书里面，其他学习方法讲得很少，几乎可以忽略。

**26:51** · 但他今年能够再版，他还在撰写中，所以我暑假时看到教科书的内容跟最近讲的内容完全不一样，差很多，他最近在改教科书。Policy gradient 就有整个章节在讲。那在 policy-based 的方法里面呢，

**27:18** · 你会让一个负责做事的 **actor**；在 value-based 的方法里面，你会认一个不做事的 **critic**（转录作 quick），专门批评。我们要把 actor 跟 critic 加起来，叫做 **actor-critic** 的方法。现在最强的方法就是 Asynchronous Advantage Actor-Critic（转录作 a synchronous Advantage ACTIQUITY），缩写叫 **A3C**，所以我们就讲 A3C 这个方法。

**27:47** · 那你可能会说：最潮的 AlphaGo 是用什么方法？如果你仔细读一下 AlphaGo 的 paper，它是各种方法大杂烩：里面有 policy-based 的方法、有 value-based 的方法，也有 model-based 的方法（转录作「还有 ml 被设方法……那个 mtactor true 测序那一段算是 model-based」）。不过像 model-based 这种方法，就是你要预测未来会发生什么。

**28:15** · 你要对未来世界有一个理解，去预测未来会发生什么事。这种方法应该是在只有棋类游戏比较有用；如果是打电玩，我就没有看到什么 model-based 方法很成功的结果。在打电玩里面，未来会发生的状况是难以穷举的；不像围棋，虽然未来会发生的状况很多，但你还是可以取出来。

**28:45** · 但电玩的话，我就很少看到 model-based 的方法站起来，在电脑上是比较困难。以下是一些 reference：如果你想学更多，Sutton 的教程在这里；台大「AI 十堂课」（转录作「AI super 有十堂课」）内容基本上就是照着 Sutton 的教科书讲的，十堂课每堂一个半小时，没讲太多 deep learning 的东西，

**29:14** · 但在网站上有 video lecture 可以找到。另外你可以找到 OpenAI 的 **John Schulman**（转录作 jones roman）的 lecture，讲的是 policy-based 的方法。我们在这边休息 10 分钟，等下 11:30 回来。

> **讲法选择**
> 跳过 MDP（讲完就下课）、跳过 DQN（已过时）→ **直接讲 A3C**。因为 RL 只有两大块：**policy-based（actor）** 与 **value-based（critic）**；合起来是 **actor-critic**，A3C = Asynchronous Advantage Actor-Critic。

## 九、第一步：actor 就是一个 function

**29:51** · 好，那我们来讲怎么学一个 **actor**。我们在开学（开课）的时候说过，machine learning 在做的事情其实就是找一个 function；reinforcement learning 也是 machine learning 的一种，做的事情也是找一个 function，这个 function 就是所谓的 actor。

**30:20** · 而且我发现我没有写错，我未来讲的时候会写 actor：actor 就是一个 function。这个 actor 通常写成 policy，用 $$\pi_\theta$$（转录作「POR 拍」）来代表这个 function。这个 function 的 input 是什么？就是 machine 看到的 observation；它的 output 是什么？就是 machine 要采取的 action。

**30:46** · 所以 observation 就是现在要找的 function 的 input，action 就是现在要找的 function 的 output。我们要透过 reward 来帮助找出这个方式，也就是帮助找出 actor。在有些文献上，这个 actor 叫做 **policy**，所以说 policy 的时候，指的就是那个 actor。我们说找这个 function 有三个步骤。

**31:14** · 跟 deep learning 很简单的三个步骤一样。**第一个步骤：决定你的 function 长什么样，决定你的 function space。** 用 neural network 就决定了一个 function space，所以今天的 actor 可以就是一个 neural network；如果你的 actor 就是一个 neural network，那你就是在做 deep reinforcement learning。

**31:41** · 这个 neural network 的 input 就是 machine 看到的 observation——observation 就是一个 pixel，你可以用一个 vector 或 matrix 来描述；output 就是你现在可以采取的 action。直接看下面这个例子可能比较清楚：input 是 pixel，把 neural network 当作 actor。

**32:09** · 它可能不只是一个简单的 fully connected network，因为现在 input 是一张 image，里面应该会有 convolution layer，所以应该是 CNN（转录作 convolutional neural network）。Output 的地方，现在有几个可以采取的 action，output 就有几个 dimension。在 Space Invaders 里，可以采取的 action 是左移、右移、开火，所以 output 只需要 3 个 dimension（转录作「只需要 opppo layer / 三个 neural」），分别代表左、右、开火。

**32:39** · 这个 neural network 怎么决定 actor 要采取哪一个 action 呢？通常的做法是这样：把 image 丢到 network 里面，它就会告诉你每一个 output dimension——也就是每一个 action——所对应的分数。

**33:07** · 你可以采取分数最高的 action；比如 left 的分数最高，machine 看到这个画面可能就采取 left。但是在做 policy gradient 的时候，我们通常会假设你的 actor 是 **stochastic** 的（转录作 SOCAI），你的 policy 是 stochastic 的。Stochastic 的意思是：

**33:34** · 你的 policy 的 output 其实是一个几率。也就是说，如果你的分数是 0.7、0.2、0.1，那你有 70% 的几率会 left、20% 的几率会 right、10% 的几率会 fire。看到同样的画面，根据几率它其实会采取不同的 action。这种 stochastic 的做法很多时候是有好处的，比如想象你要玩猜拳。

**34:03** · 玩猜拳的时候，如果你的 actor 是 deterministic，你可能都只会出石头，那就会一直输，就跟小叮当一样。所以有时候我们需要 stochastic。底下 lecture 我们都假设 actor 是 stochastic 的。那用 neural network 来当作 actor 有什么好处呢？

**34:33** · 传统的做法是直接存一个 **table**：这个 table 告诉我，看到这个 observation 我就采取这个 action，看到另外一个 observation 我就采取另外一个 action。但这个做法用来玩电玩是不行的，因为电玩的 input 是 pixel，要穷举所有可能的 pixel 是没办法做到的，所以你一定要用 neural network 才有办法把电玩打好。用 neural network 的好处就是

**35:02** · neural network 还是可以举一反三的：就算有些画面你完全没有看过、machine 从来没有看过，因为 neural network 的特性，你给它 input 一个东西它总是会有 output，所以就算是没看过的东西，它也有可能得到一个合理的结果。Network 的好处就是比较 **generalize**。

> **第一步小结**
> actor = policy $$\pi_\theta$$：input = observation（pixel 用三维 tensor），经 CNN，output = 每个 action 的分数 → 转成概率分布（**stochastic policy**）。用 NN 而不是 table，是因为 pixel 空间无法穷举，且 NN 能 generalize 到没见过的画面。

## 十、第二步：怎么衡量一个 actor 的好坏

**35:30** · 第二个步骤，就是我们要决定一个 function 的好坏，也就是决定一个 actor 的好坏。在 supervised learning 里面我们怎么决定 function 的好坏？我们会说给你一个 neural network，它的参数假设已经知道了；我有一堆 training example，把 image 丢进去，然后看它的 output 跟 target 像不像，越像代表这个 function 越好。

**35:59** · 我们会定一个东西叫做 **loss**，然后算每一个 example 的 loss，合起来就是 total loss（转录作「X头疼 Loss」）。我们需要找一个参数去 minimize 这个 total loss。在 reinforcement learning 里面，一个 actor 的好坏的定义是非常类似的。假设我们现在有一个 actor，我们知道 actor 就是一个 neural network，这个 neural network 的参数就是 $$\theta$$。

**36:27** · 一个 actor 我们用 $$\pi_\theta$$ 来表示，它的 input 就是 $$s$$（observation）。那怎么知道一个 actor 表现得好还是不好呢？我们就让这个 actor 实际去玩一下这个游戏。拿 $$\pi_\theta$$ 这个 actor 实际上去玩一个游戏，它看到了 $$s_1$$、采取 $$a_1$$、得到 $$r_1$$；看到 $$s_2$$、采取 $$a_2$$、得到 $$r_2$$……

**36:56** · 最后就结束了。这个时候它玩完游戏以后得到的 **total reward**，我们可以写成 $$R(\tau)$$，就是 $$R(\tau) = r_1 + r_2 + \dots + r_T$$。也就是在每一个 step 得到的 reward 合起来。

**37:24** · 也就是在这个 episode 里面你得到的总 reward；而 episode 里的 total reward 才是我们要去 maximize 的对象。我们不是要去 maximize 每一个 step 的 reward，而是 maximize 整个游戏玩下来会得到的 total reward。但就算是拿同一个 actor 来玩这个游戏，每次玩的时候 $$R(\tau)$$ 其实都会不一样。

**37:53** · 为什么？首先你的 actor 本身如果是 stochastic，看到同样的场景它也会采取不同的 action，所以就算同一个 actor、同一组参数，每次玩得到 $$R(\tau)$$ 也会不一样。再来游戏本身也有随机性，就算你采取同样的 action，你看到的 observation 每次也可能不一样。

**38:20** · 所以 $$R(\tau)$$ 其实是一个 **random variable**。我们希望做的事情不是去 maximize 某一次玩游戏得到的 $$R(\tau)$$，我们真正希望 maximize 的是 $$R(\tau)$$ 的**期望值**：拿这个 actor 玩了千百万次的游戏以后，每次的 $$R(\tau)$$ 不一样，但这个 $$R(\tau)$$ 的期望值是多少。

**38:49** · 我们用 $$\bar R(\theta)$$ 来表示它的期望（转录作「RC」）。我们希望这个期望值越大越好；这个期望值就衡量了某一个 actor 的好坏：好的 actor，期望值应该比较大。那这个期望值实际上要怎么计算出来呢？

**39:17** · 你可以这么做：假设一场游戏就是一个 **trajectory** $$\tau$$。一场游戏我们用 $$\tau$$ 来表示，它是一个 sequence，里面有 $$s_1$$、看到这个 state、采取 $$a_1$$、得到 $$r_1$$，再看到 $$s_2$$、采取 $$a_2$$、得到 $$r_2$$……一直到 $$s_T$$、$$a_T$$、$$r_T$$。

**39:46** · 如果把这个 trajectory 里面所有小小的 $$r$$ 加起来，就是 total reward。那当我们用某一个 actor 去玩这个游戏的时候，每一个 $$\tau$$ 都会有一个出现的几率。

**40:11** · 它代表某一种可能的、从游戏开始到结束的过程。这个过程有千千百百种，但当你选择某一个 actor 去玩这个游戏，你可能只会看到某些过程特别容易出现、某些过程比较不容易出现。比如你这个 actor 是个很智障的 AI：

**40:41** · 它看到敌人的子弹就凑上去自杀，那你看到的每一个 $$\tau$$ 都是你自己控制的太空船挪一下就自杀了。所以当你选择 actor 的时候，只会有些 $$\tau$$ 特别容易出现。每个游戏出现的过程可以用一个概率来描述它，我们写 $$p(\tau\mid\theta)$$，

**41:09** · 就是说当我的 actor 的参数是 $$\theta$$ 的时候，$$\tau$$ 这个过程出现的几率。如果你可以接受这样子，那 $$\bar R(\theta)$$ 的期望值就写成 sum over 所有可能的 $$\tau$$——所有可能的游戏进行过程。当然这非常非常多，尤其是玩电玩，它是连续的，

**41:38** · 有非常多可能 $$\tau$$，是难以穷举的。假设我们可以穷举它：每个 $$\tau$$ 的几率是 $$p_\theta(\tau)$$，乘上这个 $$\tau$$ 的 total reward $$R(\tau)$$，把这两个乘起来，再 summation over 所有可能的 $$\tau$$，就得到了这个 actor 的期望 reward。

**42:07** · 但实际上要穷举所有的 $$\tau$$ 是不可能的。那怎么做？让你的 actor 去玩这个游戏玩 $$N$$ 场，得到 $$\tau^1$$、$$\tau^2$$……$$\tau^N$$。这 $$N$$ 场就好像是 training data 里从 $$p_\theta(\tau)$$ 这个分布 sample 出 $$N$$ 个 $$\tau$$。

**42:37** · 假设某一个 $$\tau$$ 的几率特别大，那它就特别容易被 sample 出来。你 sample 出来的 $$\tau$$ 应该跟这个几率成正比，所以当我们用这个 actor 去玩 $$N$$ 场游戏的时候，就好像是从 $$p_\theta(\tau)$$ given $$\theta$$ 这个几率分布里做 $$N$$ 次 sample。

**43:05** · 最后把这 $$N$$ 个 $$\tau$$ 的 total reward 都算出来，然后平均起来，就可以拿这一项去近似原来的期望值——这应该没有什么问题。所以最后你要记得：summation over 你的 $$N$$ 次 sample 做平均。

**43:34** · 对 $$N$$ 次 sample 做平均，其实就可以近似「从 $$p_\theta(\tau)$$ 里 sample 出 $$\tau$$、再 summation over 所有 $$\tau$$」；基于「summation over 所有 $$\tau$$」跟「sample $$N$$ 次」这两件事情是可以近似的。接下来就进入最后第三步：我们知道怎么衡量一个 actor 了，接下来要选一个最好的 actor。

> **第二步：目标函数**
> $$R(\tau)=\sum_{t=1}^{T} r_t,\qquad \bar R(\theta)=\mathbb E_{\tau\sim p_\theta(\tau)}\left[R(\tau)\right]=\sum_{\tau}p_\theta(\tau)R(\tau)$$
> **一整局的总分才是优化对象**；因为 actor 随机、环境也随机，$$R(\tau)$$ 是随机变量，所以要最大化的是它的期望 $$\bar R(\theta)$$。穷举所有 $$\tau$$ 不可能 → 用 $$N$$ 个采样 $$\tau^n$$ 平均近似：
> $$\bar R(\theta)\approx \frac1N\sum_{n=1}^{N}R(\tau^n)$$

## 十一、第三步：policy gradient 推导

**44:01** · 接下来就是要选一个最好的 actor。怎么学一个最好的 actor 呢？其实我们就是用 **gradient ascent**（梯度上升）。因为我们现在已经找到目标了：我们的目标就是要 maximize 这个 $$\bar R(\theta)$$，式子也写在这边，所以接下来就可以用 gradient ascent 的方法去找一个 $$\theta$$，让 $$\bar R(\theta)$$ 的值最大。

**44:31** · 这边不是 gradient descent——gradient descent 是要去 minimize 一个东西；我们要 maximize，所以用 gradient ascent。那怎么做呢？很简单：先随机找一个初始的 $$\theta^0$$，随机找一个初始的 actor，然后计算出在使用初始 actor 的情况下，你的参数对 $$\bar R(\theta)$$ 的微分。

**44:58** · 算出参数对 $$\bar R(\theta)$$ 的微分以后，再去 update 你的参数得到 $$\theta^1$$；接下来再算 $$\theta^1$$ 对 $$\bar R$$ 的微分，再 update 得到 $$\theta^2$$。用这个 process，最后你就可以得到一个可以让 $$\bar R$$ 最大的 actor。当然会有什么 local optimum 的问题，就跟做 deep learning 的时候一样。

**45:29** · 所谓「对 $$\theta$$ 做微分」是什么呢？假设 $$\theta$$ 里面就是一堆参数，有一个 bias；你就是把所有的 weight 跟所有的 bias 对 $$\theta$$ 做偏微分，再串起来变成一个 vector，就是这个 $$\theta$$。接下来实际来运算一下：如果我们要计算 $$\bar R(\theta)$$ 的 gradient，

**45:58** · $$\bar R(\theta)$$ 等于 summation over 所有 $$\tau$$：$$p_\theta(\tau)R(\tau)$$。这个 $$R(\tau)$$ 跟 $$\theta$$ 没有任何关系，只有 $$p_\theta(\tau)$$ 跟 $$\theta$$ 有关系。所以你做 gradient 的时候，只需要对 $$p_\theta(\tau)$$ 的 $$\theta$$ 做微分，$$R(\tau)$$ 不需要对 $$\theta$$ 做微分。

**46:23** · 所以 $$R(\tau)$$ 就算是不可微的也没差，因为我们本来就没有要对它微分。就算它是一个黑盒（转录作 hersh），我们不知道它是什么，只知道把 $$\tau$$ 带进去会出现什么 output，也无所谓——因为我们在这边完全不需要知道。

**46:53** · 我们换一下：就算 $$R(\tau)$$ 不可微、或者不知道它长什么样也没差，因为我们不需要对它做微分，根本不需要知道它长什么样，只需要知道把它放进去的时候 output 的值会是多少就好了。所以它可以彻头彻尾就是个黑盒子。

**47:23** · 但实际上对我们来说，$$R(\tau)$$ 也确实彻头彻尾就是个黑盒子。因为 $$R(\tau)$$ 其实取决于我们会得到多少 reward，而 reward 是环境给的。我们通常对环境没有理解：比如在玩 Atari 游戏的时候，那个 Atari 游戏的程式（转录作「卧室那个阿卡丽的那个城市」）里面有什么，如果程式里面有一些随机的东西，你根本搞不清楚那个程式的内容是什么，所以我其实根本不知道 $$R(\tau)$$ 长什么样子。

**47:53** · 反正你不需要知道它长什么样。那接下来怎么做呢？接下来要做一件事情，是为了要让 $$p_\theta(\tau)$$ 出现：$$p_\theta(\tau)$$ 放在分子的地方、也放在分母的地方，所以等于什么事都没有做。

**48:17** · 然后接下来这一项会等于这一项——为什么？你知道 $$\frac{d\log f(x)}{dx}=\frac{1}{f(x)}\frac{df(x)}{dx}$$；所以对 $$\log p_\theta(\tau)$$ 的 gradient 等于对 $$p_\theta(\tau)$$ 的微分再除以 $$p_\theta(\tau)$$。

**48:45** · 所以这一项就是这一项。然后我们之前看到，如果你看到 summation over 所有的 $$\tau$$ 再乘上 $$p_\theta(\tau)$$，当我们看到这个红色的框框的时候，可以把它换成 sample——就是拿 $$\theta$$ 去玩 $$N$$ 次游戏得到 $$\tau^1,\dots,\tau^N$$，对每个 $$\tau$$ 都算出它的 $$R(\tau)$$。

**49:12** · 都算出它的 total reward，在 summation over 所有 sample 出来的结果再去平均。接下来这个问题就是怎么计算这一项：$$\nabla\log p_\theta(\tau)$$。这一项也不难算，我们可以很快带过去。要算这一项，你要知道 $$p_\theta(\tau)$$ 怎么算。

**49:41** · 首先你要知道 $$p_\theta(\tau)=p(s_1)$$，也就是游戏开始的画面出现的几率。像 Space Invaders，我记得它每次出现的开始画面应该都是一样的，所以 $$p(s_1)$$ 就是某一个画面的几率是 1、其他都是 0；但有些游戏每次起始画面不一样，那这边就需要有一个几率。接下来根据你的 $$\theta$$，

**50:11** · 你在 $$s_1$$ 会有某一个几率采取 $$a_1$$；然后根据你在 $$s_1$$ 采取 $$a_1$$ 这件事情，你会得到 $$r_1$$ 然后跳到 $$s_2$$，这中间是有一个几率的，这取决于那个游戏。接下来你在 $$s_2$$ 采取 $$a_2$$，这个几率取决于你的 model、取决于 $$\theta$$。接下来看到 $$s_2,a_2$$，你得到 $$r_2$$ 跟 $$s_3$$，这是取决于那个游戏的。

**50:39** · 所以整个写起来就是这个样子：
$$p_\theta(\tau)=p(s_1)\prod_{t=1}^{T} p_\theta(a_t\mid s_t)\,p(s_{t+1}\mid s_t,a_t)$$
其中某些项跟你的 actor、跟你的 $$\theta$$ 没有关系，只有画红色底线这一项跟你的 actor $$\theta$$ 有关系。那 $$p(s_1)$$ 这项我们可以略过。接下来你就取 log，取 log 只是相乘变相加。

**51:08** · 接下来你可以对 $$\theta$$ 做微分；跟 $$\theta$$ 无关的项——只取决于游戏本身的部分——那一项就可以直接删掉。这两项都跟 $$\theta$$ 无关，所以可以删掉。

**51:34** · 就只剩下这个部分。最后我们算出来的结果：$$\bar R(\theta)$$ 的 gradient 可以被 approximate 成——sample 出 $$N$$ 个 $$\tau$$，每个 $$\tau$$ 都算出它的 reward

**51:59** · 再乘上每一个 $$\tau$$ 出现的几率的 log 的 gradient。而出现的几率的 log 的 gradient，又可以算成 summation over 在这个 $$\tau$$ 里面所有采取过的 action，它的概率取 log 的 gradient。这一项就等于这一项，我把它置换下来，把 summation 移出去、把 $$R$$ 乘进来，

**52:27** · 就可以写成这样的第二个式子。这个式子告诉我们什么？它说我们现在要做的事情就是：假设在我们的 sample data 里面，在 $$s_t^n$$ 这个 state 我们曾经采取过 $$a_t^n$$ 这个 action，我们就计算根据我们的 model 现在发生这个 action 的几率，然后取 log。

**52:57** · 然后计算它的 gradient，这一项前面会乘上一项：这一项是这一个 trajectory、这一局游戏总共得到的 total reward。整个式子其实是非常直觉的。

**53:23** · 你用这一项去 update 你的 model 非常直觉：假设在某一次玩游戏过程中，我们在 $$s_t^n$$ 采取了 $$a_t^n$$，而最后导致的结果是整个游戏的 $$R(\tau)$$ 是正的，得到一个正的 reward。

**53:50** · 那我们就会希望这个几率越大越好：我在某一次玩游戏时、看到某一个 observation 时采取某一个 action，而最后整个游戏得到了好的结果，那我们就要调整参数，让看到那个 observation 采取那个 action 的几率变大。反之，

**54:18** · 如果我们在玩游戏的过程中发现，在某个 state 采取某个 action，结果得到的 reward 虽然是负的，那之后在看到同样的 state、同样的 observation 的时候，我们就希望采取会让我们得到 negative reward 的那个 action，它的几率变小。所以整个式子非常直觉。那这边要注意的事情：

**54:46** · 这一项是在某一个时间点 $$t$$、看到某个 observation 采取的某一个 action，但我们必须要把它乘上**整个 trajectory 的 reward**，而不是采取那个 action 以后所产生的 reward。这件事也是非常直觉，你直觉想就应该这么做。假设我们现在不是考虑整个 trajectory 的 reward，

> **Policy Gradient 最终公式**
> $$\nabla \bar R(\theta)\approx \frac1N\sum_{n=1}^N \nabla\log p_\theta(\tau^n)\,R(\tau^n)=\frac1N\sum_{n=1}^N \sum_{t=1}^{T_n}\nabla\log p_\theta(a_t^n\mid s_t^n)\, R(\tau^n)$$
> 直觉：**如果某个 (state, action) 出现后，整局游戏的总分高，就提高它出现的概率；总分低，就降低。** 乘的是**整局** $$R(\tau^n)$$，不是即时 $$r_t$$——否则就只会学「原地开火」。

## 十二、三个「为什么」：取 log、除概率、baseline

**55:16** · 而是考虑采取 action $$a_t$$ 以后得到的 reward $$r_t$$ 的话，那会变成：只有 fire 会得到 reward，其他的 action——left、right——只要移动，得到的 reward 都是 0。所以你的 machine 就永远不会想要让 left 跟 right 产生的几率增加，只要 fire 的几率增加，最后认出来的 AI

**55:43** · 就只会一直在原地开火而已。所以这个式子其实是很直觉的。那这边其实还有一个问题：**为什么要取 log 呢？** 这件事也是有办法解释的。你看这一项，

**56:13** · 它其实就是对 $$p$$ 的微分再除以 $$p$$ 的几率。可是你会想：把这一项直接换成分子那一项 $$p$$ 不是感觉很好吗？为什么下面还要除一个 $$p(a\mid s)$$ 的几率呢？但你想，这件事情是很有道理的。

**56:42** · 假设我们现在让 machine 去玩很多 $$N$$ 次游戏，某一个 state 在第 13 次、第 15 次、第 17 次、第 33 次的游戏里面，我们看到了同一个 observation。因为现在的 actor 其实是 stochastic 的，所以看到同样的 state，它不见得采取同样的 action。

**57:09** · 假设在第 13 个 trajectory 它采取 action $$a$$；在第 17 个采取 $$b$$、第 15 个采取 $$b$$、第 33 个也采取 $$b$$。最后第 13 个 trajectory 得到的 reward 比较大，另外三次得到的 reward 比较小。但今天实际上你在做 update 的时候，它会偏好那些出现次数比较多的 action——

**57:38** · 就算那些 action 并没有真的比较好。因为你是 summation over 所有 sample 到的结果：如果 take action $$b$$ 出现的次数比较多，就算它得到的 reward 没有比较大，machine 把 $$b$$ 的几率调高也可以增加最后这一项的结果；而虽然 action $$a$$ 感觉比较好，

**58:07** · 但现在它很罕见，所以你把这个 action 出现的几率调高，对最后要 maximize 的对象（objective）影响也是比较小的。所以 machine 就会变成不想 maximize action $$a$$ 出现的几率，而是 maximize action $$b$$ 出现的几率。这就是为什么我们这边需要除掉一个几率；除掉几率的好处就是做一个 **normalization**。如果某一个 action 本来出现的几率就比较高，

**58:35** · 那它除掉的值就比较大——你让它除掉一个比较大的值，machine 最后在 optimize 的时候就不会偏好那些出现几率比较高的 action。然后另外一件事：这个听起来都很 OK，但是这边有一个问题——什么问题呢？

**59:04** · 有没有想过：**假设 $$R(\tau)$$ 永远是正的发生什么事？** 因为像 Space Invaders，你得到的 reward 都是正的：你杀了外星人就得到正的分数，最少杀不到外星人分数是 0，所以 $$R(\tau)$$ 永远都是正的。在理想的状况下，这件事不会构成问题。为什么？假设在某一个 state

**59:32** · 我们可以采取三个 action $$a,b,c$$，这三个 action 采取的结果得到的 $$R(\tau)$$ 都是正的，但是有大有小。假设 $$a$$ 和 $$c$$ 的 $$R(\tau)$$ 比较大、$$b$$ 的 $$R(\tau)$$ 比较小，那经过 update 以后，你还是会让 $$b$$ 出现的几率变小、$$a$$ 出现的几率变大，因为这边是一个几率。

**1:00:01** · 所以他其实会做 normalization：或者是为了让它是几率，最后 network output 是 softmax layer，所以就算是算 gradient 的时候，你想让这三个 action 的几率都增加，但增加量比较少的那个最后它的几率其实是会减小。所以听起来不太构成问题。但实做的时候我们会做的事情是 **sample**。

**1:00:30** · 今天某个 state 可以采取 $$a,b,c$$ 三个 action，但有可能你只 sample 到 $$b$$ 这个 action 跟 $$c$$ 这个 action，而 $$a$$ 这个 action 你就没 sample 到。这很有可能，你 sample 就几次而已。所以可能 machine 从来就没玩过 $$a$$、没试过，它不知道它的 $$R(\tau)$$ 到底有多大。这个时候你就遇到问题了：因为 $$b$$ 跟 $$c$$ 它们的几率都会增加，而 $$a$$ 没 sample 到。

**1:01:00** · 没 sample 到的几率就自动减少，被 sample 到的人在做完 update 后几率自动就会增加，这样就变成问题了。所以怎么办？这边有一个很简单的想法：我们希望 $$R(\tau)$$ 有正有负，不要都是正的。那怎么避免它都是正的呢？你要把 $$R(\tau)$$ 减掉一个 bias，这个 bias 你其实要自己设计。

**1:01:28** · 要自己设计一下 baseline 到底应该放什么值，让你这个 $$R(\tau)$$ 减掉一个正的 bias 之后有正有负。如果你今天的 trajectory 特别好、大过这个 $$b$$（叫做 baseline），你才把那个 action 的几率增加；小于 baseline 的，你把那个 action 的几率减少。这样子就不会造成某个 action 只要被 sample 到，它的几率就变大。快下课了，

> **三个「为什么」的答案**
> 1. **为什么乘整局 $$R(\tau)$$**：只乘即时 $$r_t$$，则只有「开火」有 reward，移动永远没分 → 学出只会原地开火的 agent。必须让「先移动、后开火」的功劳也能分到移动头上。
> 2. **为什么要除 $$p_\theta$$（取 log）**：做 normalization。采样次数多的 action 天然占便宜，除掉自己的概率后，update 不再偏向「常出现的 action」，而偏向「真正好的 action」。
> 3. **为什么减 baseline**：reward 全为正时，没被 sample 到的 action 概率会白白下降。减去一个 $$b$$（使 $$R-b$$ 有正有负），高于 baseline 才加、低于才减。
> $$R(\tau)\;\longrightarrow\; R(\tau)-b$$

## 十三、从 critic 到 A3C：demo 与结语

**1:01:58** · 所以我们不见得需要讲完 critic。Critic 是什么呢？Critic 就是我们另一个 network，它不做事；其实也可以从 critic 里面得到一个 actor，这就是 Q-learning，但我今天就不要讲 Q-learning。Critic 就是这样子：你 train 一个 function，这个 function 可以告诉你说，我们现在看到某一个 observation 的时候，

**1:02:26** · 这个 observation 有多好。比如说看到这样子的 observation，把它丢到 critic 里面去，它可能会 output 一个很大的正值，因为我们还有很多点可以杀，所以你会得到很高的分数；看到这个状况，你可能就会得到相对比较少的值，因为敌人变得比较少，而且你的屏障（防护罩）已经消失了，所以可能很快就会死。

**1:02:55** · 所以就比较少。总之 actor 跟 critic 可以合在一起 train，合在一起 train 的好处就是比较强。这个我们不一定需要在这堂课解释完，我们永远可以留到下学期 **MLDS**（转录作 NLDS）再讲。最后我这边还有很多，

**1:03:23** · 我最后只是想要 demo 一下：到底如果用 actor-critic 这种方法可以做到什么样的地步。现在用 actor-critic 这些东西，大家都在玩 3D 游戏了：machine 自己认、自己走，走它没有看过的迷宫，知道要去吃绿色的苹果。虽然这是个 3D 游戏，它看到的就是 pixel，跟我们人一样。

**1:03:55** · 所以用 **A3C** 可以硬玩这种游戏。这个是硬玩赛车游戏，machine 每秒看到的画面跟人一样。我记得它的 reward 好像是速度——速度越快 reward 越高，所以它会拼命想要加速；撞到东西就会减速，所以它会避免撞到东西，比如前面有些车它会避开。

**1:04:24** · 所以结果还蛮惊人的。那我们这堂课就上到这边，本来想讲一个「感性的结论」，但我其实没有什么感性的结论，而且已经快下课了，所以不太好讲什么感性的结论。我想要讲的是：这学习有一个东西很重要没有教——是什么呢？machine learning 里面比较偏统计理论的部分，比如说 VC dimension。

**1:04:52** · 但电机系未来会有其他课教 machine learning 里比较统计的部分。就我所知，王奕翔老师（转录作「王立强」）要开统计机器学习，他会讲比较偏统计理论的东西；我们这堂课的内容是没有统计理论的部分。有人可能说：如果你觉得我讲得太简单，那你可以去听王奕翔老师的课；如果你觉得我教得太难、有时候听不懂，那没有关系。

**1:05:21** · 于天立老师（转录作「于天利」）要开机器学习导论，是给大学生的，所以你以后可以先修机器学习导论。以后电机系会有很多机器学习的课。我上课的内容跟林轩田老师的机器学习基石跟技法（转录作「宣传的机器学习基石号技法」）其实尽量错开了；就算你修过基石跟技法，我相信你在这门课里面应该也会听到不一样的东西。

**1:05:49** · 或者你之后再去听基石跟技法，就会发现我讲的东西跟轩田老师讲的东西其实尽量没有太多重复。好，那我们就可以上课了，就要上万视频。谢谢大家，谢谢大家。

**1:06:20** · （课程结束；转录作「拿走」，语义不明。）

> **本讲留下的钩子**
> - Critic 的定义只开了个头（「看 observation、输出一个分数，告诉你好不好」），**Q-learning 没讲**，留到下学期 MLDS（机器学习与深度学习）课程。
> - Baseline 怎么设计、Advantage = $$Q$$ 或 $$R-b$$ 与 A3C 的完整算法，本讲都只停在「A3C 是 actor + critic、很强」这一层。

## 十四、速查表

| 概念 | 符号 / 英文 | 一句话含义 |
| --- | --- | --- |
| agent | — | 做决定的机器 |
| observation / state | $$s$$ | **环境**的状况；不是 machine 内部状态 → 才有 POMDP |
| action | $$a$$ | 对环境做的动作 |
| reward | $$r$$ | 环境给的反馈分数 |
| episode / trajectory | $$\tau$$ | 从开始到 terminal state 的一局；$$\tau=(s_1,a_1,r_1,\dots,s_T,a_T,r_T)$$ |
| total reward | $$R(\tau)=\sum_t r_t$$ | 一整局的总分；是随机变量 |
| actor / policy | $$\pi_\theta$$ | observation → action 的分布，通常是 neural network |
| stochastic policy | $$\pi_\theta(a\mid s)$$ | 输出概率，不是 argmax；猜拳不能 deterministic |
| 优化目标 | $$\bar R(\theta)=\mathbb E_{\tau\sim p_\theta(\tau)}[R(\tau)]$$ | 期望总分，用 $$N$$ 次采样均值近似 |
| trajectory 概率 | $$p_\theta(\tau)=p(s_1)\prod_t p_\theta(a_t\mid s_t)p(s_{t+1}\mid s_t,a_t)$$ | 只有 $$p_\theta(a\mid s)$$ 与 $$\theta$$ 有关 |
| policy gradient | $$\nabla\bar R\approx\frac1N\sum_n\sum_t\nabla\log p_\theta(a_t^n\mid s_t^n)R(\tau^n)$$ | 乘整局总分；好则升、差则降 |
| baseline | $$b$$ | 让 $$R(\tau)-b$$ 有正有负，避免未采样 action 概率白白下降 |
| critic | value-based 网络 | 看 observation 输出「有多好」的分数 |
| A3C | Asynchronous Advantage Actor-Critic | actor（做事）+ critic（打分）合训；本讲最强方法 |

关键数字：Atari 论文 2015-02 *Nature*；AlphaGo 2016 春；棋盘 $$19\times19$$；AlphaGo 下 3000 万盘棋；Space Invaders 3 个 action、杀外星人 5 分；讲说 A3C 时「已经有点退流行」；总时长约 66 分钟。

## 十五、易错点清单

1. **state 不是「machine 的状态」**，而是环境的状况（machine 看到的 observation）。POMDP 的存在正是因为 agent 看不到完整的环境 state。
2. **RL 最大化的不是每一步的 reward，而是整个 episode 的 total reward 的期望** $$\bar R(\theta)$$。$$R(\tau)$$ 每次不同（policy 随机 + 环境随机），所以是随机变量。
3. **不是直接对 $$R(\tau)$$ 求导**——$$R(\tau)$$ 是环境给的黑盒、可以不可微；求导只落在 $$p_\theta(\tau)$$ 上。
4. **取 log 后相乘变相加**；$$p(s_1)$$ 与转移概率 $$p(s_{t+1}\mid s_t,a_t)$$ 与 $$\theta$$ 无关，微分后直接消失，只剩 $$\sum_t\nabla\log p_\theta(a_t\mid s_t)$$。
5. **公式里乘的是整局 $$R(\tau^n)$$，不是即时 $$r_t^n$$**。若乘即时 $$r_t$$，则「移动」永远得 0，agent 只会原地开火。
6. **为什么要除 $$p_\theta$$**：若不除，采样次数多的 action 会被系统性抬高（normalization 的作用）。
7. **reward 全为正时会出问题**：没被 sample 到的 action 概率会白白下降 → 必须减 baseline（本讲只到 $$R(\tau)-b$$，b 怎么设计留待后续）。
8. **用 NN 而不是 lookup table**：pixel 空间无法穷举；NN 还能 generalize 到没见过的画面。
9. **policy 是 stochastic 的**：输出是概率分布，不是直接取分数最大的 action（否则像猜拳一直出石头）。
10. **actor-critic 不是两个独立任务**：actor 做事、critic 不做事只打分；A3C = Asynchronous Advantage Actor-Critic。
11. **AlphaGo 不是纯 RL**：是 policy-based + value-based + model-based 的大杂烩，且先做 supervised learning 再做 RL。
12. **打电玩的 agent 只看 pixel**：和写死规则的内建 AI 不同；demo 里的 A3C 也没有用 MDP 表格或 DQN。

## 十六、自测

> **试着不看笔记回答**
> 1. observation 与 state 的区别是什么？为什么这个区分会引出 POMDP？
> 2. 打翻水杯的例子中，observation、action、reward 分别是什么？「连续」体现在哪里？
> 3. 为什么说 RL 的 reward 是 sparse 的？AlphaGo 怎么解决「没人陪它下 3000 万盘」？
> 4. RL 相比 supervised learning 最适合什么样的任务？举两个本讲的例子。
> 5. Space Invaders 的两个难点分别是什么？为什么「只乘即时 reward」会学出原地开火的 agent？
> 6. 为什么本讲跳过 MDP 和 DQN 直接讲 A3C？actor 和 critic 的分工是什么？
> 7. 写出 $$\bar R(\theta)$$ 的采样近似式，并解释为什么 $$R(\tau)$$ 不可微也没关系。
> 8. 推导 $$\nabla\log p_\theta(\tau)$$ 时，哪些项消失了？为什么？
> 9. 式子中 $$\frac{1}{p_\theta(\tau)}$$ 起什么作用？
> 10. 为什么 reward 永远为正时会出问题？baseline 怎么解决？
> 11. 本讲说的「三个步骤」分别是什么？

**答案要点**

1. state 强调是**环境**的状况，observation 是 machine 实际看到的东西（常常只是环境的一部分）；agent 只能看到部分环境，所以是 partially observable MDP（POMDP）。
2. observation：水杯被打翻后的画面；action：把水擦干净；reward：人给的 ± 反馈。连续性体现在「打翻」后的下一个 observation 就是水被打翻的状态，下一步 action 在这个新 observation 上继续。
3. 多数 step reward 为 0，只有赢/输才有分。AlphaGo 让两个 machine 互下（先 supervised 预训练再 RL），解决了「没人给它当对手/监督」的数据来源问题。
4. 人也不知道正确答案、没有 label 的任务：interactive retrieval（反向提问）、对话机器人（没有人告诉哪句话讲坏了）、文本生成（标准答案不唯一）、打电玩。
5. 难点一：延迟 reward（只有开火有分，移动没有分，但移动影响能否得高分）；难点二：探索（agent 不试就不知道没做过的动作好不好）。只乘即时 $$r_t$$ 则 left/right 永远得 0，只有 fire 的几率被抬高 → 只会在原地开火。
6. MDP 讲完就下课、DQN 已被打趴，所以直接讲最新的 A3C。actor 负责做事（policy），critic 不做事、只批评/打分（value）；合起来 train 是 actor-critic，A3C 是其异步版本。
7. $$\bar R(\theta)\approx\frac1N\sum_{n=1}^N R(\tau^n)$$；取梯度时只对 $$p_\theta(\tau)$$ 求导，$$R(\tau)$$ 只是被乘上的权重，可以是黑盒、不必可微。
8. $$p_\theta(\tau)=p(s_1)\prod_t p_\theta(a_t\mid s_t)p(s_{t+1}\mid s_t,a_t)$$；取 log 后 $$p(s_1)$$ 和转移概率与 $$\theta$$ 无关，微分后为 0；只剩 $$\sum_t\log p_\theta(a_t\mid s_t)$$。
9. 做 normalization：除掉「出现次数本来较多的 action」自带的大概率，使 update 不偏向高频 action，而偏向真正带来高 $$R$$ 的 action。
10. reward 非负时，被 sample 到的 action 概率都上升，没 sample 到的自动被压下去。减去 baseline $$b$$：$$R(\tau)-b$$ 有正有负，高于 $$b$$ 才提高概率、低于 $$b$$ 则降低。
11. ① 决定 function space（actor = neural network，可加 CNN）；② 决定 actor 好坏（定义 $$\bar R(\theta)$$，用采样近似）；③ 用 gradient ascent 更新 $$\theta$$ 最大化 $$\bar R(\theta)$$。

## 十七、下一步

- **继续本课**：critic / Q-learning / actor-critic 的完整推导，讲师明说留到下学期 **MLDS**（机器学习与深度学习）课程。
- **对照本库**：`8-强化学习/` 下的 MDP → 策略梯度 → PPO 讲义可补齐本讲跳过的 MDP 定义与 Advantage 的严格形式；CS285 系列可与本讲的 policy gradient 直接衔接。
- **动手**：用 OpenAI Gym 的 Space Invaders（或 CartPole）先复现「只乘即时 reward vs 乘整局 reward」的差别，再加 baseline 观察方差变化。
- **推荐外部材料**：Sutton & Barto《Reinforcement Learning: An Introduction》（1998 版 / 新版 policy gradient 章节）；John Schulman 的 policy gradient lecture；台大「AI 十堂课」的 RL 部分。

## 来源

- [B 站：不愧是李宏毅老师讲的【强化学习】](https://www.bilibili.com/video/BV1XP4y1d7Bk/) · UP：有情的码农 · 发布于 2022-09-13
- 原始剪藏：`不愧是李宏毅老师讲的【强化学习】简直太详细！！！...md`（共 140 段时间戳，全数保留）
- 内容归属：李宏毅（Hung-yi Lee）机器学习课程 · 强化学习单元
