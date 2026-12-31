---
title: 习题集1：复利
layout: study-note
permalink: /blog/study-notes/programming-c9fe60eaca/
course: MIT 6.10L · 计算机导论与 Python
topic: 编程
---

习题搭档 本次习题集尚未为你分配搭档。

**请勿删除模板中的任何注释，并且必须使用下文指定的变量名，否则无法拿到满分！**

## 1 引言

### 1.1 学习目标

- 学习 Python 中的控制流
- 针对问题设计计算求解方案
- 探索二分查找

### 1.2 任务概述

在对应的 Python 文件中完成三道题目：`ps1a.py`、`ps1b.py`、`ps1c.py`。

添加注释帮助理解你的代码，更多格式细节请查阅风格指南。

`ps1_tester.py` 是测试文件，可以用来测试你的代码。请保证 `ps1_tester.py` 与 `ps1a.py`、`ps1b.py`、`ps1c.py`、`put_in_function.py` 放在同一个文件夹下。

### 1.3 协作说明

同学们可以互相讨论，但每个人必须独立编写并提交自己的作业，不允许提交完全相同的代码。 分配为搭档的同学可以协作，并提交相同代码。 不允许查看或复制他人的代码、代码结构。

在每个文件开头的注释里写上你的合作者姓名。 更多细节请参考课程说明里的协作政策。

### 1.4 重要注意事项

阅读风格指南的第1、2、3、4章节。

如果你遇到报错：`ModuleNotFoundError: No module named 'ps1b_in_function'`，请重启 Spyder 内核。

读取用户输入、定义变量必须放在 `ps1a.py`、`ps1b.py`、`ps1c.py` 文件中对应注释标题的下方。如果不遵守（例如使用题目以外的变量名，或者变量定义位置错误），评阅会直接给0分。

**不要删除、不要修改原文件自带的注释。** 习题包下载的文件头部注释写的是 6.100A，这是因为 6.100A 和 6.100L 使用同一套模板文件。

---

## 2 A部分：为买房存钱

你刚从麻省理工毕业，找到了一份工作！搬到湾区，打算开始存钱，为梦想之家攒首付。房价很贵，你的目标是计算攒够首付需要多少个月。 首付金额 = 梦想房屋总价 × 首付比例。

### 用户输入

要求用户依次输入下面变量，并转为浮点数。**必须在程序最开头按下面顺序初始化，在定义其他变量之前完成。**

1. 起始年薪 `yearly_salary`
2. 工资储蓄比例 `portion_saved`，用小数形式输入（例如 0.1 代表10%）
3. 梦想房屋总价 `cost_of_dream_home`

### 编写程序

已知条件：

1. `yearly_salary`：起始年薪
2. `portion_saved`：工资储蓄比例
3. `cost_of_dream_home`：房屋总价
4. `portion_down_payment`：买房需要的首付比例，固定为 0.25（25%）
5. 已储蓄总金额 `amount_saved`，初始值为0美元
6. 投资年化收益率 r。每个月末，你的存款会产生收益：`amount_saved * (r/12)`。除以12是因为 r 是年利率，设定 r = 0.05（5%）。
7. **每个月末，你的存款增加两部分：①每月工资存下的钱；②投资带来的月度收益。注意：计算当月投资收益，使用的是**本月月初**的存款总额。**

### 输出

1. 将需要的总月数存入变量 `months`。

> 注意 区分年度数值和月度数值。 如果算出来月数总是差1个月，请重读上面加粗高亮文字。 假设用户输入都是合法数据（不会出现输入字符串却要求浮点数的情况）。 输出格式要和测试样例完全一致。Spyder运行看到中间多出空行可以忽略，不影响结果。

### 2.1 测试

#### 2.1.1 手动测试样例

测试样例1

```
Enter your yearly salary: 112000
Enter the percent of your salary to save,
 as a decimal: .17
Enter the cost of your dream home: 750000
Number of months: 97
```

测试样例2

```
Enter your yearly salary: 65000
Enter the percent of your salary to save, as a decimal: .20
Enter the cost of your dream home: 400000
Number of months: 79
```

测试样例3

```
Enter your yearly salary: 350000
Enter the percent of your salary to save, as a decimal: .3
Enter the cost of your dream home: 10000000
Number of months: 189
```

#### 2.1.2 学生测试脚本

运行同目录下的 `ps1_tester.py`，你应当可以通过前3个测试用例。

---

## 3 B部分：工资会上涨的存钱模型

A部分假设工资永远不变。但作为MIT毕业生，你的价值会越来越高！本部分基于A部分代码，增加每半年涨薪的逻辑。把A部分代码复制到 `ps1b.py` 的对应位置。

### 用户输入

相比A部分多一个输入。全部输入转为浮点数，**在定义其他变量前按顺序读取**：

1. 起始年薪 `yearly_salary`
2. 工资储蓄比例 `portion_saved`
3. 梦想房屋总价 `cost_of_dream_home`
4. 半年涨薪比例 `semi_annual_raise`，小数形式（0.1代表涨薪10%）

### 编写程序

计算攒够首付需要多少个月，可以大量复用A部分代码。 依旧设定年化收益率 r = 0.05，首付比例 `portion_down_payment = 0.25`。 规则：**每6个月结束的时候，年薪按 semi_annual_raise 比例上涨**。

### 输出

1. 和A部分一样，把总月数存入变量 `months`。

> 注意 计算月度投资收益依旧使用<font color="#ff0000">当月月初</font>**的存款。 分清年度、月度数值。 涨薪发生在第6、12、18……个月的末尾。 如果月数结果总是差1，请重读高亮文字。 用户输入保证合法。输出格式严格匹配样例。Spyder多余空行不用管。

### 3.1 测试

#### 3.1.1 手动测试样例

测试样例1

```
Enter your starting yearly salary: 110000
Enter the percent of your salary to save, as a decimal: .15
Enter the cost of your dream home: 750000
Enter the semi‑annual raise, as a decimal: .03
Number of months: 92
```

测试样例2

```
Enter your starting yearly salary: 350000
Enter the percent of your salary to save, as a decimal: .3
Enter the cost of your dream home: 10000000
Enter the semi‑annual raise, as a decimal: .05
Number of months: 131
```

#### 3.1.2 学生测试脚本

运行 `ps1_tester.py`，你应当通过前5个测试用例。

---

## 4 C部分：选择合适的投资收益率

A、B部分固定投资收益率 r，研究储蓄比例、半年涨薪对攒首付时间的影响。 C部分：初始存款固定，你来求解需要多大的年化收益率 r。给定一笔初始存款，求**最低年化收益率**，使得3年内可以攒够首付。

### 用户输入

程序开头读取输入转为浮点数：

1. 账户初始存款 `initial_deposit`

### 编写程序

计算最低年化收益率 r，保证3年内存够首付。已知条件：

1. 房屋价格固定：800 000美元
2. 首付是房价的25%

复利计算公式： $$amount_saved = initial_deposit × (1+\frac{r}{12})^{months}$$

使用**二分查找**，找出满足条件的最小年化收益率 r，要求36个月达成目标。 不需要严格等于首付金额，只要最终存款与目标首付差额在 100 美元以内即可。 举例：目标首付1000美元，则存款要落在 (900, 1100) 区间。

r 的搜索范围：0% ~ 100%（0.0 ~1.0）。

### 输出

1. 变量 `steps`：二分查找迭代切割区间的次数。
2. 变量 `r`：满足条件的最低年化收益率，浮点数，例如0.0704代表7.04%。

> 注意 满足差额小于100美元的r可能有多个，评阅接受任意一个合法结果。 如果初始存款已经 ≥（目标首付 − 100），则最优收益率直接取 `0.0`。 如果 r 在0~1之间无论取何值，36个月都达不到（差额大于100美元），把 r 设置为 Python 的 `None`（不是字符串"None"）。 根据你的循环终止条件不同，steps数值可以和样例略有出入。运行测试脚本可以判断是否合理。 如果程序长时间跑不完，大概率是死循环，请检查循环终止条件。 输出格式严格匹配样例。Spyder多余空行忽略。

### 4.1 测试

#### 4.1.1 手动测试样例

测试样例1

```
Enter the initial deposit: 65000
Best savings rate: 0.380615234375 [或接近该数值]
Steps in bisection search: 12 [或接近该数值]
```

测试样例2

```
Enter the initial deposit: 150000
Best savings rate: 0.09619140625 [或接近该数值]
Steps in bisection search: 11 [根据实现可以略有不同]
```

测试样例3

```
Enter the initial deposit: 1000
Best savings rate: None
Steps in bisection search: 0 [根据实现可以略有不同]
```

#### 4.1.2 学生测试脚本

运行 `ps1_tester.py`，应当全部通过8个测试用例。

---

## 5 提交流程

### 5.1 时间与合作者信息

每个文件的开头注释写上合作者姓名，示例：

```
# Problem Set 1A
# Name: Jane Lee
# Collaborators: John Doe
```

在网页的输入框填写你完成这份习题集大概花费的小时数。

### 5.2 中期提交

所有人需要在中期截止日前提交当前进度（比最终截止提前一周）。中期提交占1分，**不评判代码对错**。目的是督促稳步推进，不要堆到最后。 上传截止：9月21日 21:00。**中期提交不能申请延期，不能使用延期天数。** 你可以无限次上传更新文件。

### 5.3 最终提交

提交前：删除所有调试用打印语句。在 Spyder 新开控制台完整重新运行一遍你的程序。 务必运行学生测试脚本保证全部用例通过。但是测试脚本只覆盖部分场景，全部通过不代表拿满分。

文件上传截止：10月5日 21:00。超过时间提交会消耗延期天数；没有剩余延期天数则作业得0分。系统会取你**最后一次上传版本**作为评分版本。

习题集包含多个文件，可以逐个上传提交。确认全部就绪后按下提交按钮。

#### 5.3.1 A部分

上传文件提交

#### 5.3.2 B部分

上传文件提交

#### 5.3.3 C部分

上传文件提交

恭喜完成 6.100L 的第一份习题！

> MIT 公开课程网站：[https://ocw.mit.edu](https://ocw.mit.edu/) 《使用Python进行计算机科学与编程导论》6.100L，2022秋季

---

如果你需要，我可以顺便把 ps1a / ps1b / ps1c 的完整 Python 参考代码一并写出来。
