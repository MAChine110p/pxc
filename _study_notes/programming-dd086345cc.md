---
title: L07 使用抽象：单词接龙与广度优先搜索
layout: study-note
permalink: /blog/study-notes/programming-dd086345cc/
course: Stanford CS106B · C++ 抽象编程
topic: 编程
source_url: https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1208/lectures/using-abstractions/Lecture7_Slides.pdf
---

> **本讲四件事**：① 用 `Map<char, int>` 给 `banana` 的字母排序，把频次还原成字符串；② 从 `map` 走到 `way`，看 BFS 如何按步数一层一层找；③ 把三个需求分别交给 **`Stack`、`Queue`、`Set`**，实现最短单词接龙；④ 用动物园喂食表练习 **嵌套容器与引用**，看清改到的是原值还是副本。

## 零、开场：从认识容器到组合容器

前两讲分别练过 [Grid、Queue 和 Stack](/pxc/blog/study-notes/programming-d7546bb38c/) 与 [Set 和 Map](/pxc/blog/study-notes/programming-38e4da8e39/)。本讲要回答的问题是：**怎样利用不同抽象提供的操作，拼出完整的算法？**

| 手上需要做的事 | 对应的抽象 |
|---|---|
| 按位置取元素 | `Vector` 或 `Grid` |
| 按到达顺序处理待办项 | `Queue`，先进先出 |
| 只看最近加入的元素 | `Stack`，栈顶用 `peek()` |
| 查询一个值是否出现过 | `Set`，用 `contains()` |
| 按键查关联的数据 | `Map`，键唯一，值可以重复 |

---

## 一、热身：计数排序把 `banana` 变成 `aaabnn`

**先计数，再还原。** 第一步扫输入，把每个字符的次数存成 `字符 → 次数`。第二步按 `a` 到 `z` 的顺序，把每个字符重复输出相应次数。对 `banana` 来说，`a` 有 3 个、`b` 有 1 个、`n` 有 2 个，拼起来是 `aaa` + `b` + `nn`。

```cpp
#include <string>
#include "map.h"

std::string countingSort(const std::string& text) {
    Map<char, int> frequency;
    for (char letter : text) {
        frequency[letter]++;
    }

    std::string result;
    for (char letter = 'a'; letter <= 'z'; ++letter) {
        if (frequency.containsKey(letter)) {
            result.append(frequency[letter], letter);
        }
    }
    return result;
}
```

> **同一个**`[]`，用在两个阶段有不同目的
> 计数时故意利用 **auto-insert**，新字符的 `int` 默认值为 `0`，再加一。还原时先 `containsKey`，避免读取缺失字母时顺手新增零值键。输出顺序由 `a` 到 `z` 的循环决定。这段练习假定输入只有小写英文字母。

---

## 二、单词接龙：把问题看成最短路径

给定起点和终点，**每一步恰好替换一个字母**，每一步得到的词都必须在词典里。单词长度始终保持不变。把词看成节点、一次合法替换看成一条边，最短接龙就是**改字母次数最少**的路径。

例如 `map → may → way` 有 **3 个词、2 次替换**。`map` 和 `way` 有两处字母不同，至少需要两步，所以这条接龙已经最短。课件先用 `rug → bug → bag → bat → rat → hat` 说明接龙规则，再用 `map → way` 演示如何系统搜索。

### 2.1 `map → way` 的分层追踪

| 距起点的步数 | 课件中的部分单词 | 这层在做什么 |
|---:|---|---|
| 0 | `map` | 起点本身 |
| 1 | `rap`、`man`、`mop`、`nap`、`may` | 从 `map` 改一个字母 |
| 2 | `lop`、`mow`、`ray`、`way` | 扩展第 1 层的路径，跳过已经发现的词 |

`map → man` 已经一步找到 `man`。处理 `map → may` 时即使又生成 `man`，也跳过这条两步路径。**两个路径如果都以 `man` 结束，后面能接的词一样，保留先发现的最短前缀就够了。**

### 2.2 为什么 FIFO 能找到最短接龙

从 $$d$$ 步路径扩展出来的新路径一律是 $$d+1$$ 步，并且加到队尾。队里原有的 $$d$$ 步路径会先出队，因此出队的步数单调不减。**第一次发现一个词时，已经找到了到它的最短路径；第一次取出以目标词结尾的路径时，可以直接返回。** 这个保证依赖每次替换的代价都相同。

> **在入队时标记**`visited`
> `visited` 表示「已经发现并加入过队列」。发现新词时马上标记，可以防止同层的两条路径在它首次出队前重复把它塞进队列。起点也要在初始化时标记，避免沿着反向边走回起点。

---

## 三、正式实现：队列里放的是一条条路径

| 要保存什么 | 类型 | 关键操作 |
|---|---|---|
| 一条接龙，从起点依次走到当前词 | `Stack<std::string>` | `peek()` 读当前词，`push()` 延长路径 |
| 待扩展的全部接龙 | `Queue<Stack<std::string>>` | `dequeue()` 取最早入队的路径，`enqueue()` 排到队尾 |
| 搜索中已发现的词 | `Set<std::string>` | `contains()` 查重，`add()` 标记 |
| 合法单词 | `const Set<std::string>&` | `contains()` 检查候选词是否在词典里 |

外层 `Queue` 决定 **先扩展哪一条路径**，内层 `Stack` 记住 **这条路径经过哪些词**。若只排队单词，也能判断最短步数或可达性。要恢复实际接龙，还可以额外用 `Map` 记录每个词首次被发现时的前驱。

### 3.1 枚举邻居与扩展路径

根据课件伪代码整理的 C++ 示例，使用 Stanford C++ 库。假定词典与输入都用小写英文字母，空栈表示没有接龙或输入不合法。

```cpp
#include <cstddef>
#include <string>
#include "queue.h"
#include "set.h"
#include "stack.h"

Stack<std::string> findWordLadder(const std::string& start,
                                  const std::string& target,
                                  const Set<std::string>& dictionary) {
    if (start.size() != target.size() ||
        !dictionary.contains(start) || !dictionary.contains(target)) {
        return {};
    }

    Stack<std::string> initialPath;
    initialPath.push(start);
    Queue<Stack<std::string>> pending;
    Set<std::string> visited;
    visited.add(start);
    pending.enqueue(initialPath);

    while (!pending.isEmpty()) {
        Stack<std::string> path = pending.dequeue();
        const std::string current = path.peek();
        if (current == target) {
            return path;
        }

        std::string candidate = current;
        for (std::size_t i = 0; i < current.size(); ++i) {
            for (char letter = 'a'; letter <= 'z'; ++letter) {
                if (letter == current[i]) {
                    continue;
                }
                candidate[i] = letter;
                if (dictionary.contains(candidate) && !visited.contains(candidate)) {
                    Stack<std::string> nextPath = path;
                    nextPath.push(candidate);
                    visited.add(candidate);
                    pending.enqueue(nextPath);
                }
            }
            candidate[i] = current[i];
        }
    }
    return {};
}
```

### 3.2 三处值得停下来追踪的代码

1. **`candidate[i] = current[i]`**：一轮结束后还原旧字母，下一轮才能只改一个位置。对长度为 $$L$$ 的单词，共枚举 $$25L$$ 个候选，再用词典筛选。
2. **`Stack<std::string> nextPath = path`**：每个邻居都从同一条旧路径分叉。比如从 `[map]` 分别得到 `[map, man]` 和 `[map, may]`。在原栈上连续 `push()` 会把两个分支错误地拼到一起。
3. **`return {}`**：队列清空表示可达范围已经搜索完。若起点就是终点且词典里有这个词，首次出队就返回只含起点的栈，代表零步。逐个 `pop()` 打印得到的是**终点到起点**。

---

## 四、嵌套容器：动物园喂食表

把需求拆成两层：**按动物名字查记录**用 `Map`，**保存一只动物的多次喂食并保留安排顺序**用 `Vector`。于是类型是 `Map<std::string, Vector<std::string>>`。

假设 `lumpy` 已经有 `11:00` 这一项。给它追加 `4:00`，下面三种写法分别会发生什么？

| 写法 | `feedingTimes` 中的 `lumpy` 会更新吗？ | 原因 |
|---|---|---|
| `feedingTimes["lumpy"].add("4:00")` | 会 | `[]` 取得映射里的向量，可以直接修改 |
| `auto times = feedingTimes["lumpy"]`，再 `times.add("4:00")` | 不会 | `times` 是副本 |
| 改完副本，再 `feedingTimes["lumpy"] = times` | 会 | 把新向量写回了原来的键 |

如果后续要对向量修改好几次，可以用 `auto& times = feedingTimes["lumpy"];` 保留引用。名字可能不存在时，要留意非 `const` 的 `[]` 会插入一个空向量。需要先确认名字存在时，用 `containsKey()` 检查。

---

## 五、易错点清单

1. **用栈存放待扩展路径**：最新找到的分支会先处理，失去按步数分层的保证。路径本身仍然可以用栈保存。
2. **把字典和 `visited` 混成一个判断**：`dictionary.contains(word)` 判断词是否合法，`visited.contains(word)` 判断这个合法词是否已经入队。
3. **出队才做去重**：多个前驱可能在同一个词出队前就把它重复入队。每个新词入队时标记一次。
4. **用词数当步数**：一条含 $$k$$ 个词的接龙共做了 $$k-1$$ 次替换。
5. **把 `auto` 当引用**：`auto times = ...` 会复制内层向量，需要 `auto&` 才能通过局部变量就地更新。

## 六、自测

1. 给 `banana` 排序时，为什么用 `Set<char>` 存字母会丢信息？
2. 手画 `map → way` 的前两层。从 `may` 又碰到 `man` 时为什么跳过？
3. 两条待处理路径都只有一步。扩展第一条后，新产生的两步路径会排在第二条路径的前面还是后面？
4. 如果判断 `visited` 时漏掉起点，会多做什么？如果忘了还原 `candidate[i]`，又会破坏哪条接龙规则？
5. 栈里从底到顶是 `map`、`may`、`way`。反复 `pop()` 会以什么顺序输出？
6. 把 `auto times` 改成 `auto& times`，对 `lumpy` 的修改何时生效？

> **参考答案要点**：1) 集合只保留出现过的字母，丢失频次。2) `man` 已由 `map` 一步发现，绕经 `may` 不会更短。3) 后面，FIFO 保证先处理完更浅的层。4) 可能绕回起点并多入队一次；相邻词可能有多处字母不同。5) `way → may → map`。6) 调 `times.add(...)` 时就改到了映射里的原向量。

## 七、下一步

- 用小词典重跑三个边界例子：`map → way` 找得到、`map → cat` 找不到（让 `cat` 单独存在）、`map → map` 返回零步。
- 试着把「队列存整条路径」改为「队列存单词，`Map` 存前驱」。想想为什么前驱只在第一次发现单词时登记。
- **L08** 进入大 O 与算法分析。回看本讲时，可以分别数候选词生成次数、集合查询次数和路径复制的成本。

---

## 附：资料与转写说明

- [斯坦福 2020 夏季 L07 课程页](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1208/lectures/using-abstractions/)
- [官方课件 Lecture7_Slides.pdf](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1208/lectures/using-abstractions/Lecture7_Slides.pdf)
- [中配视频第 7 集](https://www.bilibili.com/video/BV16BKh6uEct/?p=7)
- 原始剪藏中的转写属于贵阳美食视频。本笔记按斯坦福官方课件组织，没有使用该转写的时间轴。
