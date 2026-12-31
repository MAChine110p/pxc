---
title: CS106B 第7讲｜带时间轴讲稿
layout: study-note
permalink: /blog/study-notes/programming-1e398c58b6/
course: Stanford CS106B · C++ 抽象编程
topic: 编程
---

Stanford CS106B · 2020 夏季 · 视频约 39 分钟

来源：[B 站第 7 集](https://www.bilibili.com/video/BV16BKh6uEct/?p=7) · [Stanford 原课件](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1208/lectures/using-abstractions/Lecture7_Slides.pdf)

下文根据视频配音转写，并结合画面字幕和原课件校对。采用分段意译，省略了口头停顿、分组等待和课程行政闲聊。时间点可点击回看。

## [00:00](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=0) · 复习 Set 和 Map

这节课会把前几天学过的数据结构组合起来，解决一个完整的问题。先回顾访问方式。向量和网格里的数据可以通过位置访问。栈和队列也按顺序处理数据，但各自规定从哪一端取。集合关心一个元素有没有出现，每个元素只存在一份。映射通过唯一的键找到值。要查一个人对应的电话号码时，名字比数字下标更适合做入口。

[00:27 · Set 的定义与特点](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=27)

![Set 的定义与特点](/pxc/assets/study-notes/54daa628d5833cb3.webp)

## [01:30](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=90) · 热身 · 给单词的字母排序

给定一个小写单词，希望返回一个新字符串，字母按字母表顺序排列。可以先建一个频率映射，让字母作键、出现次数作值。扫描 `banana` 时，第一次见到一个字母就记一次，以后每遇到一次便把计数加一。扫描结束后，`a` 有 3 个，`b` 有 1 个，`n` 有 2 个。

第二遍的遍历对象换成字母表。从 `a` 开始，把频率表里记下的副本数追加到结果。遇到没有出现过的字母就跳过。这样会先写入 `aaa`，接着写入 `b`，最后写入 `nn`，得到 `aaabnn`。频数保留了每个字母的信息，遍历字母表决定输出顺序。

[03:10 · banana 的字母频率表](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=190)

![banana 的字母频率表](/pxc/assets/study-notes/9c9281d16c297ced.webp)

## [04:05](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=245) · 在 Ed 工作区先写伪代码

练习已经提供第一遍的计数代码。任务是和组员讨论第二遍如何生成字符串，并先把方案写进注释。具体步骤是先判断当前字母是不是频率表中的键，再取出次数，按这个次数循环，每轮追加一个当前字母。伪代码写到这个粒度以后，条件判断和循环可以直接对应到实现。老师也借这个练习提醒大家，第二次作业更复杂，先把处理步骤想清楚会减少写代码时的反复修改。

演示用 `containsKey` 检查字符是否存在，然后取出频次。在计数阶段，非 const 的 `Map::operator[]` 会为缺失键创建默认值，所以整数频次可以从 0 开始累加。在构造输出的阶段，预先判断存在性可以避免为没出现过的字母插入一批零频键。

[10:15 · 计数排序实现与自动插入说明](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=615)

![计数排序实现与自动插入说明](/pxc/assets/study-notes/63b3907ce2b245ac.webp)

## [10:27](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=627) · 从数据结构转向单词阶梯

抽象数据类型可以用来处理洪水模拟、拼写检查、评论分析等问题。课堂选了一个规则容易理解的例子。从一个英文单词变到另一个英文单词，每步只替换一个字母，每个中间结果都必须是有效单词。题图里的起点是 `rug`，终点是 `hat`。可以经过 `bug`、`bag`、`bat` 和 `rat` 到达终点。程序在没有图画提示的情况下，需要自行确定搜索顺序。

人可以根据直觉挑一个位置修改，碰到死路再回头换个起步方式。这种尝试缺少统一的探索顺序，也很难判断哪些可能性已经看过。要把这个过程写成算法，就要说清楚从当前词能转到哪些词、按什么顺序转过去。

[11:40 · 单词阶梯的题目规则](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=700)

![单词阶梯的题目规则](/pxc/assets/study-notes/4276a45ebce440a5.webp)

## [13:40](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=820) · 用步数定义搜索顺序

把相差一个字母的两个合法单词当作邻居。最简单的阶梯只需要一步，例如 `pig → fig`。如果要走两步，可以先列出一步可达的词，再从那些词各走一步。按这个办法往下推，先处理较近的一整层，再处理更远的一层。这就是广度优先搜索。

## [15:00](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=900) · 手推 `map → way`

第 0 层只有起点 `map`。示意图从它画出五个一步可达的词，分别是 `rap`、`man`、`mop`、`nap`、`may`。图里只展示部分邻居，以便看清层与层之间的关系。程序则用词典文件判断候选词是否有效。图中的箭头还保留了每个词是从哪里到达的，最后可以用来还原整条阶梯。

[15:43 · 从 map 找到一步可达的示例邻居](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=943)

![从 map 找到一步可达的示例邻居](/pxc/assets/study-notes/d352d5fed9a9d412.webp)

目标 `way` 和 `map` 有两个位置不同，因此它不在第一层。进入第二层后，从 `mop` 出发可以得到 `lop` 或 `mow`，也可能改回 `map`。后者已经出现过，直接跳过。扩展 `may` 时，已经在第一层的 `man` 也应跳过。把 `may` 的首字母改成 `w` 则得到目标，于是找到 `map → may → way`。因为一步不可能到达，两步就是最短距离。

[18:40 · 第二层找到 map → may → way](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1120)

![第二层找到 map → may → way](/pxc/assets/study-notes/3b8b32e313c4f339.webp)

## [18:45](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1125) · 讨论怎样避免重复探索

生成候选词时可能再次得到起点，也可能遇到从另一条路径看到过的词。要维护一份全局记录，把已发现的词留在原来的层里，避免重复排队。这里的去重以完整的词为单位，某一步换过哪个位置本身无需记录。听众也提出利用目标词的字母引导搜索。课堂继续采用逐层的通用策略，并把如何快速查询历史交给数据结构处理。

## [22:15](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1335) · 从操作需求选容器

先把需求分成三项，再为每项选一个能直接支持所需操作的容器。

| 要保存的内容 | 需要的操作 | 课堂选择 |
| --- | --- | --- |
| 已经走过的一条部分阶梯 | 方便取得最后加入的单词 | `Stack<string>` |
| 已生成、还没有扩展的所有阶梯 | 先生成的阶梯先取出 | `Queue<Stack<string>>` |
| 已发现的单词 | 快速判断某个词是否出现过 | `Set<string>` |

第二轮分组练习就围绕这三种需求展开。顺序与表示方式可以有多种选法，只要实现能维持按层搜索、保存路径、跳过重复等性质。

[27:14 · BFS 的栈、队列与去重集合](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1634)

![BFS 的栈、队列与去重集合](/pxc/assets/study-notes/ecfde31fed8df8e3.webp)

## [27:20](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1640) · 写出 BFS 伪代码

用一个只有起点的栈表示初始阶梯，并把它放入队列。只要队列还有内容，就取出最早入队的阶梯，看它的栈顶。如果栈顶就是终点，整条阶梯就是答案。

否则，取得当前词的合法邻居，逐个查询是否已经发现。对每个新词，复制当前阶梯，将该词压到复制品的栈顶，把该词加入访问集合，再把新阶梯放到队尾。当前阶梯的其他分支继续从未经修改的原路径出发。队尾的新路径会等排在前面的路径处理完毕，再轮到它们。

[29:10 · BFS 伪代码](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1750)

![BFS 伪代码](/pxc/assets/study-notes/717139ea264fee48.webp)

## [29:25](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=1765) · 在 Qt Creator 里实现

起始工程已经提供控制台输入输出、词典和邻居生成函数，现场集中实现 BFS。队列的 `dequeue()` 取出下一条部分阶梯；栈的 `peek()` 查看末尾词，保留已有路径；`generateNeighboringWords(currentWord, dictionary)` 将有效邻居交给搜索循环。检查访问集合后，复制栈、`push` 邻居、登记访问并 `enqueue`。若没有找到终点，返回空阶梯。

[33:45 · Qt Creator 中扩展路径和标记访问](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=2025)

![Qt Creator 中扩展路径和标记访问](/pxc/assets/study-notes/7f1c386e80e81085.webp)

控制台用 `map` 和 `way` 验证了示例，按弹栈的顺序从目标打印回起点。另一组演示得到 `cat → cot → cog → dog`，老师还用 `whale` 和 `hello` 展示更长的例子。随后老师把方法联系到作业中的迷宫搜索，建议为迷宫重新写出相邻位置、有效移动、终止条件的伪代码，再动手实现。

[34:18 · 控制台输出 map 到 way 与 cat 到 dog 的结果](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=2058)

![控制台输出 map 到 way 与 cat 到 dog 的结果](/pxc/assets/study-notes/c58d50056b607c96.webp)

## [34:50](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=2090) · 下节预告

更深入的嵌套数据结构示例留到下一节。课程用输入规模与运行时间的增长曲线预告大 O 和算法分析。此处先了解输入变大时，不同增长率会拉开差距。

[34:58 · 输入规模与运行时间的增长曲线](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=2098)

![输入规模与运行时间的增长曲线](/pxc/assets/study-notes/724f4204048f77c2.webp)

## [36:10](https://www.bilibili.com/video/BV16BKh6uEct/?p=7&t=2170) · 课后问答 · 用 Map 记录前驱

有同学提出用 `Map` 保存每个当前词和它的来源词。键是新发现的词，值是上一步的词。这样在找到终点后，从终点逐个查前驱就能还原路径，前驱表也可用来判断一个词是否已经发现。老师认为这个思路可行，并指出课上的三容器写法将职责单独展示，便于跟着伪代码理解。前驱表可以减少复制整条阶梯所需的时间和空间，仍需要以 FIFO 顺序管理待扩展的词。
