---
title: 第二课-流
layout: study-note
permalink: /blog/study-notes/programming-32777f18bc/
course: Stanford CS106L · 现代 C++
topic: 编程
---

![](/pxc/assets/study-notes/71f4b4f24765c495.webp)
![](/pxc/assets/study-notes/5312731333437043.webp)
流为各种对象提供了统一的接口
![](/pxc/assets/study-notes/6fa964140f6921df.webp)
![](/pxc/assets/study-notes/124703d8c77d0eb9.webp)
![](/pxc/assets/study-notes/b3838a5583d67b78.webp)
![](/pxc/assets/study-notes/989d63e0afaf3a32.webp)
![](/pxc/assets/study-notes/2546db9f5bb80051.webp)
![](/pxc/assets/study-notes/63f1bd71ca0f67f2.png)
![](/pxc/assets/study-notes/33854f6bac535c89.webp)
![](/pxc/assets/study-notes/d70247f555049af2.webp)
![](/pxc/assets/study-notes/808298ec91b6363c.webp)
![](/pxc/assets/study-notes/1572b11c2f3efc28.webp)

```c++
#include <iostream>
#include <sstream>
#include <string>
using namespace std;

int main() {

    //std::ostringstream oss("Ito-En Green Tea", ostringstream::ate);
    //cout << oss.str() << endl; // Ito-En Green Tea
    //oss << "16.9 Ounces";
    //cout << oss.str() << endl;
    //return 0;

    istringstream iss("16.9 Ounces");

    int amount;
    string unit;

    iss >> amount;
    iss >> unit;

    cout << amount/2<< " " << unit << endl;
}

```
### 操作符





![](/pxc/assets/study-notes/9a7f156838203428.webp)
![](/pxc/assets/study-notes/0fc9e878a64fc2a0.webp)
![](/pxc/assets/study-notes/dd9604b1dbd5a7f6.webp)
![](/pxc/assets/study-notes/fe34f1fce30da817.webp)
编写：第一个斯坦福库函数，接受一个字符串然后把它转为整数，异常会报错


![](/pxc/assets/study-notes/631f91c2d9c0e722.png)
![](/pxc/assets/study-notes/18f36ef106ddc1e5.webp)
![](/pxc/assets/study-notes/84497ce3da8ae9cc.webp)
![](/pxc/assets/study-notes/4d2c3a6c0fb65793.webp)
![](/pxc/assets/study-notes/e61278d7764930cb.webp)

![](/pxc/assets/study-notes/85128689ca01bce3.webp)
![](/pxc/assets/study-notes/0296e805bf4f60f5.webp)

[Stanford CS106L · Streams 讲义](https://web.stanford.edu/class/archive/cs/cs106l/cs106l.1204/lectures/streams/streams.pdf)
![](/pxc/assets/study-notes/854acd906de015c3.webp)
![](/pxc/assets/study-notes/9298f7283f817549.webp)
