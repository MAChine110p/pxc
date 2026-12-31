---
title: L01
layout: study-note
permalink: /blog/study-notes/programming-ef253fb0e4/
course: 生成式软件工程
topic: 编程
---

![](/pxc/assets/study-notes/aa0d804ba4253a55.webp)
![](/pxc/assets/study-notes/56b9b1e249a43b14.webp)
1.意图空间
2.规格空间
3.


### 1. Intent Space（意图空间）

描述的是用户真正想实现什么，但需求还不明确。

例如：

> 给我开发一个国民级的应用。

这里存在大量不确定性：

- 面向什么用户？
    
- 解决什么问题？
    
- 核心功能是什么？
    
- 使用什么技术？
    
- 如何盈利？
    

用户甚至可能自己都没有完全想清楚。

### 2. Spec Space（规格空间）

将模糊需求转化为明确的产品和技术规格。

例如，将上面的需求进一步细化：

- 产品定位：面向大学生的社交应用。
    
- 核心功能：即时聊天、动态发布、好友系统。
    
- 技术架构：前端 React，后端 FastAPI。
    
- 数据库：PostgreSQL。
    
- 性能要求：支持一定规模的并发访问。
    

此时，开发者已经基本知道要做什么，但具体如何实现仍有一定自由度。

### 3. Impl Space（实现空间）

将规格进一步转化为计算机可以直接执行的指令。

例如：

```
@app.post("/users")def create_user(user: UserCreate):    return db.create_user(user)
```

这个层次的要求是明确、无歧义、可执行的。

### 三个空间之间的关系

Intent Space

我想要什么？

人的模糊意图

需求分析、澄清、产品设计

Spec Space

具体要做成什么样？

明确的产品与技术规格

架构设计、任务分解、代码生成

Impl Space

具体如何实现？

机器可以执行的代码和指令

### 为什么这对 AI Agent 很重要？

传统软件开发中，程序员通常负责从 Intent 到 Spec，再到 Impl 的整个过程。

而在 AI Agent 时代，这三个空间可以成为不同的工作环节：

- Intent → Spec：Agent 理解用户意图、主动提问、拆解需求。
    
- Spec → Impl：Agent 根据规格设计架构、编写代码、运行测试。
    
- Impl → Spec：通过测试和验证，检查实现是否符合规格。
    
- Spec → Intent：最终确认交付物是否真正解决了用户的问题。
    

这里有一个值得注意的区别：

AI 写代码的能力，不等于 AI 理解需求的能力。

AI 可以很擅长在 Impl Space 中生成代码，但如果没有正确理解 Intent，或者 Spec 本身就有问题，那么它可能非常高效地做出一个错误的产品。

这也是为什么 Agent 时代的软件工程，可能越来越重视需求澄清、规格定义、架构设计和验证，而不只是代码生成。
