---
title: C++ 理论知识系统梳理
layout: study-note
permalink: /blog/study-notes/programming-ad7d979848/
course: C++
topic: 编程
---

## 一、编译工具链

---

### 1. gcc 与 g++ 的区别

|维度|gcc|g++|
|---|---|---|
|定位|GNU C 编译器，也是编译器驱动程序|GNU C++ 编译器|
|默认语言|`.c` → C，`.cpp` → C++（但不链接 C++ 标准库）|始终按 C++ 处理，自动链接 `libstdc++`|
|链接 C++ 标准库|❌ 需手动 `-lstdc++`|✅ 自动|
|编译 C++ 文件|可以，但需显式指定 `-x c++` 或依赖扩展名|直接编译，无需额外参数|

**结论**：写 C++ 项目，统一用 `g++`；gcc 更多用于纯 C 项目。

---

### 2. Makefile 与 CMake 的区别

**Makefile**：直接描述"如何编译"的规则文件，由 `make` 工具执行。

```makefile
main: main.o utils.o
    g++ -o main main.o utils.o

main.o: main.cpp
    g++ -c main.cpp
```

**CMake**：更高层的**构建系统生成器**，读取 `CMakeLists.txt`，生成 Makefile（Linux）、Ninja 文件、VS 工程等。

```
CMakeLists.txt
     ↓ cmake
  Makefile / build.ninja / .sln
     ↓ make / ninja / msbuild
  可执行文件 / 库
```

|维度|Makefile|CMake|
|---|---|---|
|抽象层级|低，直接写规则|高，跨平台描述意图|
|跨平台|❌ 平台强相关|✅ 一份配置多平台|
|依赖管理|手动|自动（`find_package` 等）|
|适用场景|小型/单平台项目|中大型/跨平台项目|

---

### 3. `.cpp` 如何变成可执行文件 & Python 是否需要编译

**C++ 编译四阶段**：

```
.cpp 源文件
  │
  ▼ 预处理（Preprocessor）
  展开 #include、#define、条件编译
  │
  ▼ 编译（Compiler）
  生成汇编代码 .s
  │
  ▼ 汇编（Assembler）
  生成机器码目标文件 .o
  │
  ▼ 链接（Linker）
  合并 .o 文件 + 标准库 → 可执行文件
```

**Python 是否需要编译？**

Python 属于**解释型语言**，源码 `.py` 被解释器逐行解释执行，但实际上 CPython 会先将 `.py` 编译为**字节码** `.pyc`（一种中间形式），再由 Python 虚拟机执行。

> 关键区别：C++ 编译产物是**原生机器码**，直接由 CPU 执行；Python 字节码需要**虚拟机运行时**解释，不能脱离 Python 环境运行。

---

### 4. CMake 相比其他工具的优势

- **跨平台**：同一份 `CMakeLists.txt` 在 Linux/Windows/macOS 均可使用
- **自动依赖发现**：`find_package(OpenCV REQUIRED)` 自动处理头文件路径和链接
- **现代目标模型**：`target_include_directories`、`target_link_libraries` 的传播机制（PUBLIC/PRIVATE/INTERFACE）让依赖关系清晰
- **IDE 集成**：可生成 VS、Xcode、CLion 工程，生态成熟
- **out-of-source 构建**：构建产物与源码分离，保持目录干净

---

### 5. 多文件项目的 CMake 构建

**项目结构示例**：

```
project/
├── CMakeLists.txt
├── include/
│   └── utils.hpp
└── src/
    ├── main.cpp
    └── utils.cpp
```

**CMakeLists.txt**：

```cmake
cmake_minimum_required(VERSION 3.15)
project(MyProject)

set(CMAKE_CXX_STANDARD 17)

# 收集源文件（也可以手动列出，更安全）
add_executable(myapp
    src/main.cpp
    src/utils.cpp
)

# 指定头文件搜索路径
target_include_directories(myapp PRIVATE include)
```

**构建流程**：

```bash
mkdir build && cd build
cmake ..        # 生成 Makefile
make            # 编译
./myapp         # 运行
```

---

### 6. 静态库 / 动态库 vs 可执行文件

|类型|后缀（Linux/Win）|特点|
|---|---|---|
|可执行文件|无 / `.exe`|包含 `main()`，可直接运行|
|静态库|`.a` / `.lib`|编译时**打包进**可执行文件，无运行时依赖|
|动态库|`.so` / `.dll`|运行时**动态加载**，多程序共享，可热更新|

```cmake
# 静态库
add_library(mylib STATIC src/utils.cpp)

# 动态库
add_library(mylib SHARED src/utils.cpp)

# 可执行文件链接库
target_link_libraries(myapp PRIVATE mylib)
```

**选择建议**：

- 静态库：部署简单，无版本问题，但可执行文件体积大
- 动态库：节省内存（共享），支持插件机制，但需管理版本和路径

---

### 7. 头文件 `.h` / `.hpp` 的作用

头文件的本质是**声明的共享机制**：

```
utils.hpp        →  声明：函数签名、类定义、常量
utils.cpp        →  实现：函数体
main.cpp         →  #include "utils.hpp" 获知接口，编译器据此检查调用合法性
                     链接器将 utils.o 中的实现与 main.o 合并
```

- `.h`：C 风格头文件，C/C++ 通用
- `.hpp`：C++ 专用头文件，语义上表示"这里有 C++ 特有内容"

---

### 8. 防止头文件重复包含的两种方式

**方式一：Include Guard（传统方式）**

```cpp
#ifndef SUM_HPP
#define SUM_HPP
// 头文件内容
#endif // SUM_HPP
```

原理：第一次包含时 `SUM_HPP` 未定义，进入并定义之；再次包含时宏已存在，整体跳过。

**方式二：`#pragma once`（现代方式）**

```cpp
#pragma once
// 头文件内容
```

原理：编译器记录此文件路径，后续包含直接跳过。

|维度|`#ifndef` Guard|`#pragma once`|
|---|---|---|
|标准化|✅ C/C++ 标准|❌ 编译器扩展（但几乎通用）|
|书写量|多，易漏写或宏名冲突|少，简洁|
|处理符号链接/硬链接|✅ 正确|⚠️ 极少数情况下可能误判|
|**现代项目推荐**|需兼容古老编译器时|**优先使用**|

---

## 二、面向对象与 C++ 特性

---

### 9. 面向对象 vs 面向过程

|维度|面向过程 (POP)|面向对象 (OOP)|
|---|---|---|
|核心单元|函数|类与对象|
|数据与行为|分离|封装在一起|
|代码复用|函数复用|继承、组合|
|典型语言|C|C++、Java、Python|
|适用场景|流程清晰的小型程序|复杂系统、需长期维护的大型项目|

---

### 10. 如何定义一个类

```cpp
class Robot {
public:                          // 公有接口
    Robot(std::string name, int id);   // 构造函数
    ~Robot();                          // 析构函数

    void move(double x, double y);     // 成员函数
    std::string getName() const;       // const 成员函数（不修改对象状态）

private:                         // 私有数据（封装）
    std::string name_;
    int id_;
    double pos_x_ = 0.0;
    double pos_y_ = 0.0;
};

// 实现（通常在 .cpp 中）
Robot::Robot(std::string name, int id)
    : name_(std::move(name)), id_(id) {}   // 初始化列表，比赋值更高效

Robot::~Robot() {
    // 清理资源（如有）
}

void Robot::move(double x, double y) {
    pos_x_ = x;
    pos_y_ = y;
}
```

---

### 11. RAII 与构造/析构函数

**RAII（Resource Acquisition Is Initialization，资源获取即初始化）**是 C++ 最重要的资源管理惯用法：

> **核心思想**：将资源的生命周期绑定到对象的生命周期。构造函数获取资源，析构函数释放资源。对象离开作用域时，析构函数**自动调用**，资源**自动释放**。

```cpp
// 不使用 RAII（危险）
void bad() {
    FILE* f = fopen("data.txt", "r");
    // 如果这里抛出异常，fclose 永远不会执行！
    process(f);
    fclose(f);
}

// 使用 RAII（安全）
class FileGuard {
public:
    FileGuard(const char* path) : f_(fopen(path, "r")) {}
    ~FileGuard() { if (f_) fclose(f_); }  // 无论如何都会执行
    FILE* get() { return f_; }
private:
    FILE* f_;
};

void good() {
    FileGuard fg("data.txt");     // 构造时获取
    process(fg.get());
}   // 离开作用域 → 析构 → fclose 自动调用，异常安全
```

智能指针、`std::lock_guard`、`std::vector` 等都是 RAII 的体现。

---

### 12. 智能指针：`unique_ptr` vs `shared_ptr`

智能指针通过 RAII 自动管理堆内存，避免手动 `delete`。

```cpp
#include <memory>
```

|维度|`std::unique_ptr`|`std::shared_ptr`|
|---|---|---|
|所有权|**独占**，同一时刻只有一个拥有者|**共享**，多个指针共同拥有|
|引用计数|无，开销极小|有，维护计数器|
|拷贝|❌ 不可拷贝，只能移动|✅ 可拷贝，计数 +1|
|释放时机|唯一拥有者析构时|最后一个 `shared_ptr` 析构时|
|适用场景|**默认首选**，工厂函数返回值|真正需要共享所有权时|

```cpp
// unique_ptr
auto sensor = std::make_unique<LidarSensor>("lidar_01");
// auto sensor2 = sensor;  // ❌ 编译错误
auto sensor2 = std::move(sensor);  // ✅ 转移所有权，sensor 变为空

// shared_ptr
auto cam = std::make_shared<Camera>("front_cam");
auto cam2 = cam;  // ✅ 引用计数变为 2
// cam 和 cam2 都析构后，Camera 才被销毁
```

> ⚠️ `shared_ptr` 循环引用会导致内存泄漏，需配合 `std::weak_ptr` 打破循环。

---

### 13. 引用 (&) 与指针 (*) 的根本区别

|维度|引用 (`&`)|指针 (`*`)|
|---|---|---|
|必须初始化|✅ 声明时必须绑定|❌ 可以为空或未初始化|
|可否为空|❌ 不存在空引用|✅ 可以是 `nullptr`|
|可否重新绑定|❌ 绑定后不可更改指向|✅ 可以重新指向|
|内存地址|编译器可能不分配独立空间|本身占用内存（8字节/64位）|
|语法|直接使用，无需解引用|需要 `*` 解引用或 `->`|
|算术运算|❌ 不支持|✅ 支持指针算术|

```cpp
int x = 10;
int& ref = x;    // ref 就是 x 的别名
ref = 20;        // x 变为 20

int* ptr = &x;   // ptr 存储 x 的地址
*ptr = 30;       // x 变为 30
ptr = nullptr;   // 可以置空
```

**经验法则**：能用引用就用引用；需要可选（nullable）语义或需要重新指向时用指针。

---

### 14. C++ 内存分区

```
高地址
┌──────────────────┐
│   内核空间        │  操作系统使用，用户程序不可直接访问
├──────────────────┤
│   栈 (Stack)     │  局部变量、函数参数、返回地址
│   ↓ 向下增长     │  自动管理，速度快，容量有限（通常几 MB）
├──────────────────┤
│   ↑              │
│   堆 (Heap)      │  new/delete，程序员手动管理（或智能指针）
│                  │  容量大，但碎片化，速度慢于栈
├──────────────────┤
│   BSS 段         │  未初始化的全局/静态变量（程序启动时清零）
├──────────────────┤
│   数据段 (Data)  │  已初始化的全局/静态变量
├──────────────────┤
│   代码段 (Text)  │  程序指令（只读）、字符串常量
└──────────────────┘
低地址
```

---

### 15. 深拷贝与浅拷贝

**浅拷贝（Shallow Copy）**：只复制成员变量的值，若含指针，两个对象共享同一块堆内存 → **双重释放 (double free)**，危险！

**深拷贝（Deep Copy）**：同时复制指针所指向的内容，两个对象拥有各自独立的内存。

```cpp
class Buffer {
public:
    Buffer(int size) : size_(size), data_(new int[size]) {}

    // 浅拷贝（编译器默认）：data_ 指针被复制，两个对象指向同一内存！

    // 深拷贝（自定义拷贝构造函数）
    Buffer(const Buffer& other) : size_(other.size_), data_(new int[other.size_]) {
        std::copy(other.data_, other.data_ + size_, data_);
    }

    ~Buffer() { delete[] data_; }

private:
    int size_;
    int* data_;
};
```

> **现代 C++ 建议**：用 `std::vector`、`std::string`、智能指针替代裸指针，编译器生成的默认拷贝即为深拷贝，无需手动处理。

---

### 16. C++11 常用新特性

**① `auto` 关键字 — 类型推导**

```cpp
auto x = 3.14;                          // double
auto it = vec.begin();                  // 避免写 std::vector<int>::iterator
auto& ref = some_map["key"];            // 引用也可以 auto
```

**② 范围 for 循环**

```cpp
std::vector<std::string> names = {"Alice", "Bob", "Charlie"};
for (const auto& name : names) {        // const& 避免拷贝
    std::cout << name << "\n";
}
```

**③ Lambda 表达式**

```cpp
// [捕获列表](参数列表) -> 返回类型 { 函数体 }
auto add = [](int a, int b) { return a + b; };

int threshold = 10;
auto filter = [threshold](int x) { return x > threshold; };  // 按值捕获
auto modifier = [&threshold](int x) { threshold += x; };     // 按引用捕获

// 与 STL 算法结合
std::sort(vec.begin(), vec.end(), [](int a, int b) { return a > b; });
```

**④ `nullptr`**

```cpp
// 替代 NULL（NULL 本质是 0，有二义性）
int* ptr = nullptr;
void foo(int) {}
void foo(int*) {}
foo(nullptr);  // ✅ 明确调用 foo(int*)
```

**⑤ 统一初始化语法 `{}`**

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};
std::map<std::string, int> m = {% raw %}{{"a", 1}, {"b", 2}}{% endraw %};
```

**⑥ `override` 和 `final`**

```cpp
class Base { virtual void draw() const; };
class Derived : public Base {
    void draw() const override;  // 明确表示覆盖，拼错会编译报错
    void draw() const final;     // 子类不可再覆盖
};
```

---

### 17. 为什么建议使用命名空间 `namespace`

命名空间解决**名称冲突**问题，是大型项目和库开发的必备工具：

```cpp
// 没有命名空间：两个库都有 Logger，冲突！
// class Logger { ... };  // 来自 LibA
// class Logger { ... };  // 来自 LibB

// 使用命名空间
namespace liba { class Logger { ... }; }
namespace libb { class Logger { ... }; }

liba::Logger logA;
libb::Logger logB;

// 自定义命名空间（自动驾驶项目示例）
namespace autonomous_driving {
namespace perception {
    class LidarProcessor { ... };
}
namespace planning {
    class PathPlanner { ... };
}
}
```

> ⚠️ **永远不要在头文件中写 `using namespace std;`**，这会将 std 中所有名称暴露给包含该头文件的所有翻译单元，极易造成冲突。

---

### 18. `target_link_libraries` 中的 PUBLIC / PRIVATE / INTERFACE

这三个关键字控制**依赖的传播范围**：

```
libA 依赖 libB
myapp 依赖 libA
```

|关键字|libA 自己能用 libB？|myapp 自动获得 libB？|典型场景|
|---|---|---|---|
|`PRIVATE`|✅|❌|libB 是 libA 的**实现细节**，外部不需知道|
|`PUBLIC`|✅|✅|libB 出现在 libA 的**公开头文件**中，使用者也需要|
|`INTERFACE`|❌|✅|libA 本身不用，但要求使用者必须链接（header-only 库）|

```cmake
# libA 内部用 libB，外部用户不需要知道
target_link_libraries(libA PRIVATE libB)

# libA 的头文件中用到了 libB 的类型，外部用户也需要 libB
target_link_libraries(libA PUBLIC libB)

# header-only 库，自身没有 .cpp，但用户需要链接
target_link_libraries(libA INTERFACE libB)
```

---

### 19. `std::move` 的作用与性能提升

**背景**：C++11 引入了**移动语义**（Move Semantics）。

`std::move` 本身不移动任何东西，它只是将左值**强制转换为右值引用**，触发移动构造/移动赋值，从而"窃取"资源而非复制。

```cpp
std::vector<int> a = {1, 2, 3, 4, 5};

// 拷贝：堆上重新分配内存，复制所有元素，O(n)
std::vector<int> b = a;

// 移动：只转移内部指针，O(1)，a 之后为空
std::vector<int> c = std::move(a);
// a 现在是"有效但未指定状态"，通常为空
```

**性能提升场景**：

```cpp
// 函数返回大对象：现代编译器会自动 RVO（返回值优化），
// 但显式 move 可作为保险
std::vector<int> createData() {
    std::vector<int> result(1000000);
    return result;  // 编译器大概率 RVO，无需 std::move
}

// 转移所有权到容器（最典型用法）
auto sensor = std::make_unique<LidarSensor>();
sensors_.push_back(std::move(sensor));  // sensor 所有权转移
```

---

### 20. CMake 标准控制变量

```cmake
set(CMAKE_CXX_STANDARD 17)           # 指定 C++ 标准版本（11/14/17/20/23）
set(CMAKE_CXX_STANDARD_REQUIRED ON)  # 若编译器不支持该标准，报错而非降级
set(CMAKE_CXX_EXTENSIONS OFF)        # 禁用编译器扩展（如 gcc 的 GNU 扩展），保证纯标准
```

**为什么三者都要设置？**

```cmake
# 只设 STANDARD 不设 REQUIRED：
# 编译器不支持 C++17 时，可能静默降级到 C++14，产生难以排查的错误

# 不设 EXTENSIONS OFF：
# gcc 默认启用 -std=gnu++17（含 GNU 扩展），代码在 MSVC 等编译器上可能无法编译
# 设为 OFF 则强制 -std=c++17，保证跨编译器兼容
```

---

## 三、补充：现代 C++ 重要特性

---

### 结构化绑定（C++17）

```cpp
std::map<std::string, int> scores = {% raw %}{{"Alice", 95}, {"Bob", 87}}{% endraw %};
for (const auto& [name, score] : scores) {  // 解包 pair
    std::cout << name << ": " << score << "\n";
}
```

### `if constexpr`（C++17）

```cpp
template<typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        // 编译期分支，整型走这里
    } else {
        // 浮点或其他类型走这里
    }
}
```

### `std::optional`（C++17）

```cpp
// 替代"返回 -1 表示失败"这种约定俗成的做法
std::optional<int> findIndex(const std::vector<int>& v, int target) {
    for (int i = 0; i < v.size(); ++i)
        if (v[i] == target) return i;
    return std::nullopt;  // 明确表达"无结果"
}

auto idx = findIndex(vec, 42);
if (idx.has_value()) {
    std::cout << "Found at: " << *idx << "\n";
}
```

### `std::variant` + `std::visit`（C++17）

```cpp
// 类型安全的 union，替代 C 风格 union
using Sensor = std::variant<LidarData, CameraData, RadarData>;

void processSensor(const Sensor& s) {
    std::visit([](const auto& data) {
        data.process();  // 根据实际类型分发
    }, s);
}
```

---

> 🔖 **对应你的目标（自动驾驶/机器人系统工程）**：上述所有知识点在 ROS2、Autoware、Apollo 等框架中均有大量实际应用。建议按"CMake 构建 → 类与RAII → 智能指针 → 移动语义 → C++17特性"的顺序逐步深入实践。
