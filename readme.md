# 数据结构课程实验

本仓库包含《数据结构》课程的实验代码与课后作业，使用 C / C++ 编写，基于 CMake 构建。

## 目录结构

```
data_structure_course/
├── readme.md
├── license
├── .gitignore
├── homework/               # 课后作业
│   ├── exercise00.md
│   ├── exercise01.md
│   └── exercise02.md
└── labs/
    ├── build_all.sh        # 批量构建脚本（Linux / macOS）
    ├── build_all.ps1       # 批量构建脚本（Windows PowerShell）
    ├── clean_all.sh        # 批量清理脚本（Linux / macOS）
    ├── clean_all.ps1       # 批量清理脚本（Windows PowerShell）
    ├── lab01/              # 实验1：单链表实现的学生信息管理系统（C）
    │   ├── CMakeLists.txt
    │   └── src/main.c
    ├── lab02/              # 实验2：链式栈的构建与操作（C++）
    │   ├── CMakeLists.txt
    │   └── src/main.cpp
    ├── lab03/              # 实验3：链式队列（链队）的基本操作（C）
    │   ├── CMakeLists.txt
    │   └── src/main.c
    ├── lab04/              # 实验4：二叉树的创建与遍历（C）
    │   ├── CMakeLists.txt
    │   └── src/main.c
    ├── lab05/              # 实验5：排序算法对比与二分查找（C）
    │   ├── CMakeLists.txt
    │   └── src/main.c
    └── lab_report/         # 实验报告
        ├── finished_report/  # 已完成的实验报告
        └── src_report/       # 实验报告模板
```

## 实验简介

### 实验1：学生信息管理系统（单链表）

使用单链表实现一个学生信息管理系统，支持以下功能：

- 显示所有学生信息
- 按位置插入学生
- 删除指定位置的学生
- 修改指定位置的学生信息
- 按姓名查找学生
- 按位置查找学生
- 统计学生人数

**涉及知识点**：单链表的初始化、插入、删除、查找、遍历、销毁等基础操作。

### 实验2：链式栈

使用链式结构（链表）实现栈，演示栈的创建与基本操作：

- 初始化栈
- 入栈（push）
- 出栈（pop）
- 求栈长度（length）
- 打印栈内容（bottom → top）
- 释放栈（destroy）

**涉及知识点**：栈的链式存储、后进先出（LIFO）特性、指针操作与内存管理。

### 实验3：链式队列

使用链式结构实现队列，演示队列的创建与基本操作：

- 初始化队列（init_queue）
- 入队（en_queue）
- 出队（de_queue）
- 销毁队列（destroy_queue）

**涉及知识点**：队列的链式存储（头指针 front、尾指针 rear）、先进先出（FIFO）特性、指针操作与内存管理。

### 实验4：二叉树

使用二叉链表实现二叉树，演示二叉树的创建与遍历：

- 按先序序列创建二叉树（`#` 表示空结点）
- 先序遍历（pre_order）
- 中序遍历（in_order）
- 后序遍历（post_order）
- 统计结点个数（node_count）
- 销毁二叉树（destroy_tree）

**涉及知识点**：二叉树的链式存储结构、二叉树的三种递归遍历、递归计数与内存回收。

### 实验5：排序算法对比与二分查找

对比插入排序与归并排序的性能，并演示二分查找：

- 随机生成 20000 个整数（范围 1~1000000）
- 插入排序（insert_sort）计时
- 归并排序（merge_sort）计时
- 验证排序结果是否有序（check_sorted）
- 对有序数组进行二分查找（binary_search）

**涉及知识点**：插入排序、归并排序、二分查找，以及基于 `clock()` 的时间复杂度对比。

## 构建与运行

每个实验目录独立构建。以 `lab01` 为例：

```bash
cd labs/lab01
mkdir build && cd build
cmake ..
make
./lab01
```

其他实验（lab02 ~ lab05）同理，只需替换目录名与可执行文件名。

### 批量构建

仓库提供了批量构建与清理脚本，可一次性处理所有实验：

```bash
# Linux / macOS
cd labs
./build_all.sh      # 批量构建
./clean_all.sh      # 批量清理

# Windows PowerShell
cd labs
.\build_all.ps1     # 批量构建
.\clean_all.ps1     # 批量清理
```

> 批量构建脚本使用 CMake + Ninja，需提前安装 Ninja。

> 推荐 CMake 版本 ≥ 3.12；C 标准：C11，C++ 标准：C++11。

## 实验报告

`labs/lab_report/` 目录下存放实验报告：

- `src_report/`：报告模板（`姓名-班级-学号-数据结构实验X.docx`）
- `finished_report/`：已完成的报告

## 环境要求

| 工具 | 最低版本 |
| --- | --- |
| CMake | 3.12 |
| Ninja（可选，批量构建脚本使用） | 任意版本 |
| GCC / Clang / MSVC | 任一支持 C11 / C++11 的编译器 |

## License

详见 [license](./license) 文件。
