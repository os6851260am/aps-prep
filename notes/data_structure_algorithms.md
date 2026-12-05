# 数据结构与算法 (Data Structure and Algorithms) —— APS 核心复习笔记

> **APS 备考指导 (Exam Strategy)**：
> * **课程定位 (Course Context)**：对应成绩单 (`Score-EN.pdf`) 上的《数据结构与算法 (Data Structure and Algorithms)》（Fall 2025，3.5 学分 (Credits)，成绩 **`75(Retake1)`**——**重修核心专业基础课 (Retaken Core CS Course)**，APS 审核官 (Examiner) **极高概率必查**）。
> * **考核重点 (Key Focus Areas)**：审核官不会让你手撕竞赛级复杂动态规划 (DP) 或红黑树双旋转删除代码，而是重点检验你是否真正建立起核心 CS 思维与纸面手推能力：
>   1. 区分**抽象数据类型 (Abstract Data Type, ADT)** 与**数据结构 (Data Structure)**，并用**大 O 表示法 (Big-O Notation)** 分析常见操作的时间与空间复杂度。
>   2. 脱口对比**数组 (Array)** vs. **链表 (Linked List)**、**栈 (Stack, LIFO)** vs. **队列 (Queue, FIFO)**（含 **C 语言环形缓冲区 (Circular Queue / Ring Buffer)** 实现及**边界条件 (Edge Cases)** 处理）。
>   3. 掌握**二叉搜索树 (Binary Search Tree, BST)** 的性质与三大遍历（尤其是**中序遍历 (In-Order Traversal)** 输出**有序序列 (Sorted Sequence)**），以及**左旋/右旋 (Left/Right Rotation)** 平衡思想。
>   4. 讲清**哈希表 (Hash Table)** 工作原理与三大**哈希冲突 (Hash Collision)** 解决方案：**拉链法 (Chaining)**、**线性探测 (Linear Probing)** 与**双重哈希 (Double Hashing)**。
>   5. 熟练对比**邻接矩阵 (Adjacency Matrix)** vs. **邻接表 (Adjacency List)**、**广度优先搜索 (BFS)** vs. **深度优先搜索 (DFS)**、**迪杰斯特拉最短路径 (Dijkstra's Algorithm)**、**克鲁斯卡尔 (Kruskal's)** vs. **普里姆 (Prim's)** 最小生成树，以及经典排序算法（**快排 (Quick Sort)** 与**归并排序 (Merge Sort)**）。
> * **可合理挡回的深水区 (Out-of-Scope Deep Topics)**：手写**红黑树 (Red-Black Tree)** 五条性质的复杂双旋转删除代码、**斐波那契堆 (Fibonacci Heap)** 摊还分析、高难度算法竞赛级**动态规划 (Dynamic Programming)** 状态压缩证明。

---

## 目录 (Quick Navigation)
1. [1. 算法复杂度与抽象数据类型 (Algorithm Complexity and ADTs)](#1-算法复杂度与抽象数据类型-algorithm-complexity-and-adts)
2. [2. 线性结构：数组、链表、栈与队列 (Linear Structures: Array, Linked List, Stack and Queue)](#2-线性结构数组链表栈与队列-linear-structures-array-linked-list-stack-and-queue)
3. [3. 树、二叉搜索树与平衡机制 (Trees, BST and Balancing)](#3-树二叉搜索树与平衡机制-trees-bst-and-balancing)
4. [4. 哈希表与冲突解决 (Hash Tables and Collision Resolution)](#4-哈希表与冲突解决-hash-tables-and-collision-resolution)
5. [5. 图结构、遍历、最短路径与最小生成树 (Graphs, Traversals, Shortest Path and MST)](#5-图结构遍历最短路径与最小生成树-graphs-traversals-shortest-path-and-mst)
6. [6. 经典查找与排序算法 (Searching and Sorting Algorithms)](#6-经典查找与排序算法-searching-and-sorting-algorithms)
7. [7. C 语言核心代码实现与考场纸面手推演练 (C Implementations and Paper Walkthroughs)](#7-c-语言核心代码实现与考场纸面手推演练-c-implementations-and-paper-walkthroughs)
8. [8. 物联网工程与系统底层应用联动 (IoT and Systems Engineering Context)](#8-物联网工程与系统底层应用联动-iot-and-systems-engineering-context)
9. [9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)](#9-aps-考场高频英文问答速查表-oral-qa-cheat-sheet)

---

## 1. 算法复杂度与抽象数据类型 (Algorithm Complexity and ADTs)

### 1.1 抽象数据类型 (ADT) vs. 数据结构 (Data Structure)
这是 APS 开场极爱问的概念辨析（对应你笔记 `ds_a.md` 中的 Q1）：
* **抽象数据类型 (Abstract Data Type, ADT)**：只关注外部**逻辑模型 (Logical Model)** 与**对外接口操作 (External Interface / Operations)**，即“**能做什么 (What it does)**”，而不关心内存里怎么存（例如：**栈 (Stack)** 定义了 `push`、`pop`、`peek` 和 **LIFO** 规则；**队列 (Queue)** 定义了 `enqueue`、`dequeue` 和 **FIFO** 规则；**集合 (Set)** 保证元素**唯一性 (Uniqueness)**）。
* **数据结构 (Data Structure)**：关注底层的**物理存储方式 (Physical Storage)** 与**具体实现 (Internal Implementation)**，即“**如何实现 (How it is implemented)**”（例如：**数组 (Array)** 和**链表 (Linked List)** 是两种具体的物理数据结构，它们都可以用来实现同一个**栈 (Stack)** 或**队列 (Queue)** ADT）。

### 1.2 时间复杂度、空间复杂度与大 O 表示法 (Time/Space Complexity & Big-O Notation)
* **时间复杂度 (Time Complexity)**：衡量算法执行基本操作的次数随**输入规模 (Input Size, $n$)** 增长的**渐近趋势 (Asymptotic Growth Rate)**。
* **空间复杂度 (Space Complexity)**：衡量算法运行过程中额外占用的**辅助内存空间 (Auxiliary Memory Space)** 随 $n$ 增长的趋势（包括递归产生的**调用栈 (Call Stack)**）。
* **大 O 表示法 (Big-O Notation)**：描述算法在**最坏情况 (Worst-Case)** 下的增长**上界 (Upper Bound)**，忽略常数系数与低阶项（如 $3n^2 + 10n + 5 \rightarrow O(n^2)$）。同时需了解**最好情况 (Best-Case)** 与**平均情况 (Average-Case)**。

| 复杂度阶数 (Complexity) | 名称 (Growth Name) | $n=1000$ 约算量 | 典型算法示例 (Representative Algorithms) |
| :--- | :--- | :--- | :--- |
| **$O(1)$** | **常数阶 (Constant)** | $1$ | **数组下标访问 (Array Access)**、**哈希表平均查找 (Hash Lookup)**、**栈压入/弹出 (`push`/`pop`)** |
| **$O(\log n)$** | **对数阶 (Logarithmic)** | $\approx 10$ | **二分查找 (Binary Search)**、**平衡二叉搜索树查找 (Balanced BST Search)** |
| **$O(n)$** | **线性阶 (Linear)** | $1000$ | **单链表遍历 (Linked List Traversal)**、**线性查找 (Linear Search)** |
| **$O(n \log n)$** | **线性对数阶 (Linearithmic)** | $\approx 10000$ | **归并排序 (Merge Sort)**、**快速排序平均 (Quick Sort Avg)**、**堆排序 (Heap Sort)** |
| **$O(n^2)$** | **平方阶 (Quadratic)** | $10^6$ | **冒泡排序 (Bubble Sort)**、**插入排序 (Insertion Sort)**、**选择排序 (Selection Sort)** |
| **$O(2^n)$** | **指数阶 (Exponential)** | 天文数字 | 暴力枚举所有**子集 (Subsets)**、朴素递归斐波那契 |

### 1.3 递归 (Recursion) vs. 迭代 (Iteration)
* **递归 (Recursion)**：函数直接或间接调用自身，必须包含两个要素——**终止条件 (Base Case)**（防止无限调用导致**栈溢出 (Stack Overflow)**）与向终止条件收敛的**递归步骤 (Recursive Step)**。代码简洁（非常适合**树遍历 (Tree Traversal)** 与 **DFS**），但每次调用会在**函数调用栈 (Call Stack)** 压入新的**栈帧 (Stack Frame)**，带来额外的空间与函数调用开销。
* **迭代 (Iteration)**：利用循环结构 (`for` / `while`) 重复推进，仅使用固定局部变量，通常内存更省（在资源受限的嵌入式 **MCU** 上尤为重要）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"An Abstract Data Type (ADT) defines the logical interface and rules—like Stack's LIFO or Queue's FIFO—whereas a Data Structure is the concrete implementation, such as an Array or Linked List. We use Big-O notation to measure worst-case time and space complexity growth as input size `n` increases."*

---

## 2. 线性结构：数组、链表、栈与队列 (Linear Structures: Array, Linked List, Stack and Queue)

### 2.1 数组 (Array) vs. 链表 (Linked List) —— APS 高频对比
* **数组 (Array)**：在内存中占用**连续地址空间 (Contiguous Memory)**，各元素紧挨存放。
* **链表 (Linked List)**：在内存中**离散分布 (Non-Contiguous / Scattered Memory)**，由一个个**节点 (Node)** 组成。单向链表每个节点包含**数据域 (Data Field)** 与**后继指针 (`next` Pointer)**；双向链表额外多一个**前驱指针 (`prev` Pointer)**；循环链表尾节点指向头节点。

| 对比维度 (Dimension) | 数组 (Array) | 链表 (Linked List) |
| :--- | :--- | :--- |
| **内存布局 (Memory Layout)** | **连续内存 (Contiguous)**，可充分利用 **CPU 缓存局部性 (Cache Locality)** | **离散内存 (Non-Contiguous)**，靠指针串联，每个节点需额外存指针空间 |
| **按位置随机访问 (Random Access)** | **$O(1)$**（直接通过 `base + index * size` 算出物理地址） | **$O(n)$**（必须从头指针 `head` 顺着 `next` 逐个遍历） |
| **头部/中间插入与删除 (Insert / Delete)** | **$O(n)$**（需整体向后或向前**搬移元素 (Shift Elements)**） | **$O(1)$**（前提是**已知前驱节点指针**，只需改写指针指向；若需先查找位置则为 $O(n)$） |
| **扩容灵活性 (Resizing)** | 静态数组大小固定；动态数组扩容需重新申请大块内存并拷贝 ($O(n)$) | **动态按需分配 (Dynamic Allocation)**，无需预先知道总长度 |

### 2.2 栈 (Stack) 与 队列 (Queue)

| 对比维度 (Dimension) | 栈 (Stack) | 队列 (Queue) |
| :--- | :--- | :--- |
| **核心存取原则 (Access Rule)** | **后进先出 (Last-In, First-Out, LIFO)**，类似叠盘子 | **先进先出 (First-In, First-Out, FIFO)**，类似排队买票 |
| **核心操作接口 (Core Operations)** | `push()`（**压栈**）、`pop()`（**出栈**）、`peek()`（查看栈顶）、`isEmpty()` | `enqueue()`（**入队**，在队尾 `rear`）、`dequeue()`（**出队**，在队头 `front`）、`peek()` |
| **典型工程应用 (Applications)** | **函数调用栈 (Call Stack)**、**中断现场保护 (ISR Context Saving)**、**括号匹配 (Bracket Matching)**、**深度优先搜索 (DFS)** | **串口环形缓冲区 (UART Ring Buffer)**、**操作系统就绪队列 (OS Ready Queue)**、**广度优先搜索 (BFS)** |

* **循环队列 / 环形缓冲区 (Circular Queue / Ring Buffer) 痛点解决**：
  * 如果用普通数组实现队列，不断 `dequeue` 后队头 `front` 右移，前面空出的槽位无法复用，造成**假溢出 (False Overflow)**。
  * **解决方案**：使用**模运算取余 (`% capacity`)** 让数组首尾相连成环！通常**预留 1 个空槽位**来清晰区分**队空 (Empty)** 与**队满 (Full)**：
    * **队空条件 (Empty Condition)**：`front == rear`
    * **队满条件 (Full Condition)**：`(rear + 1) % capacity == front`
    * **入队/出队指针移动 (Wrap-Around)**：`rear = (rear + 1) % capacity`，`front = (front + 1) % capacity`

> **APS 一句话总结 (Oral Takeaway)**：
> *"Arrays store elements contiguously for `O(1)` random access but `O(n)` middle insertions, whereas Linked Lists scatter nodes connected by pointers for `O(1)` pointer-based insertion and deletion. Stacks follow LIFO for function calls and DFS, while Queues follow FIFO—often implemented as circular ring buffers in embedded systems."*

---

## 3. 树、二叉搜索树与平衡机制 (Trees, BST and Balancing)

### 3.1 树与二叉树基础 (Trees & Binary Trees)
* **基本术语 (Basic Terminology)**：树由**根节点 (Root Node)**、**内部节点 (Internal Nodes)** 与无子节点的**叶节点 (Leaf Nodes)** 组成。从根到某节点的边数叫**深度 (Depth)**，某节点到最远叶子的最长路径边数叫**高度 (Height)**。
* **二叉树 (Binary Tree)**：每个节点最多拥有两个子节点——**左孩子 (Left Child)** 与**右孩子 (Right Child)**。特殊形态包括**满二叉树 (Full Binary Tree)** 与**完全二叉树 (Complete Binary Tree)**（除最后一层外全满，最后一层靠左连续排列——适合用**数组 (Array)** 紧凑存储，用于实现**堆 (Heap)**）。
* **四大遍历方式 (Four Tree Traversals —— 必考能手写输出顺序)**：
  1. **前序遍历 (Pre-Order Traversal)**：`根 -> 左 -> 右`（适合复制树结构或前缀表达式）。
  2. **中序遍历 (In-Order Traversal)**：`左 -> 根 -> 右`（**核心性质：对二叉搜索树做中序遍历，必输出严格升序的有序序列 (Sorted Sequence)**！）。
  3. **后序遍历 (Post-Order Traversal)**：`左 -> 右 -> 根`（适合先释放子节点再删除父节点、生成后缀表达式）。
  4. **层序遍历 (Level-Order Traversal)**：按层从上到下、从左到右访问，本质上是借助**队列 (Queue)** 实现的**广度优先搜索 (BFS)**。

### 3.2 二叉搜索树 (Binary Search Tree, BST)
* **核心约束性质 (BST Invariant)**：对于树中的任意节点 $x$，其**左子树 (Left Subtree)** 中所有节点的值都**小于** $x$，而其**右子树 (Right Subtree)** 中所有节点的值都**大于** $x$。
* **性能与退化危机 (Performance vs. Degeneration)**：
  * **平均情况 (Average Case)**（树近似平衡，高度 $h \approx \log_2 n$）：查找、插入、删除时间复杂度均为 **$O(\log n)$**。
  * **最坏情况 (Worst Case)**：如果按已经排好序的序列（如 `10, 20, 30, 40`）依次插入 BST，所有节点全挂在右侧，BST 会**退化成一条单链表 / 斜树 (Degenerate / Skewed Tree)**，高度变成 $n$，所有操作复杂度骤降为 **$O(n)$**！

### 3.3 自平衡二叉树与平衡操作 (Self-Balancing BST & Rotations)
为了防止 BST 退化成链表，引入了**自平衡二叉搜索树 (Self-Balancing BST)**（如 **AVL 树 (AVL Tree)**：任意节点左右子树的高度差——即**平衡因子 (Balance Factor)**——绝对值不超过 $1$，$\lvert h_L - h_R \rvert \le 1$；以及工程常用的**红黑树 (Red-Black Tree)**）。
* **两大核心平衡原语 (Balancing Operations —— 对应你草稿中的 `Rotation` & `Partition`)**：
  1. **左旋与右旋 (Left Rotation & Right Rotation)**：在不破坏“左 $<$ 根 $<$ 右”大小关系的前提下，通过局部调整 2～3 个指针把过高的子树“提上去”、把过高侧压下来，保持 $O(\log n)$ 树高：

```text
     [LL 型失衡 -> 右旋 (Right Rotation)]           [RR 型失衡 -> 左旋 (Left Rotation)]
          (30)                                            (10)
          /                                                  \
        (20)       ==== 右旋 (Right Rotate at 30) ===>       (20)    ==== 左旋 (Left Rotate at 10) ===>     (20)
        /                                                    /  \                                           /  \
      (10)                                                 (10) (30)                                      (10) (30)
```

  2. **划分调根 (Partition)**：给定第 $i$ 小的索引，找到对应节点并通过一系列**旋转 (Rotations)** 将其一步步旋转提升为新的**根节点 (New Root)**（常用于中位数均衡或维护树的大小平衡）。

### 3.4 堆与优先队列简介 (Heap & Priority Queue)
* **二叉堆 (Binary Heap)**：一种用**数组 (Array)** 存储的**完全二叉树 (Complete Binary Tree)**（若父节点在下标 `i`，左孩子在 `2i+1`，右孩子在 `2i+2`）。
* **最小堆 (Min-Heap)** 保证父节点总 $\le$ 子节点（堆顶永远是全局最小值）。插入和弹出堆顶只需沿树高上浮/下沉，耗时 **$O(\log n)$**，获取最小值只需 **$O(1)$**，是实现**优先队列 (Priority Queue)** 与加速 **Dijkstra** / **Prim** 算法的核心工具。

> **APS 一句话总结 (Oral Takeaway)**：
> *"A Binary Search Tree keeps `left < root < right` so an In-Order traversal always yields a sorted sequence and search averages `O(log n)`. To prevent worst-case `O(n)` degeneration into a linked list on sorted inputs, self-balancing trees like AVL trees use Left and Right Rotations to maintain logarithmic height."*

---

## 4. 哈希表与冲突解决 (Hash Tables and Collision Resolution)

### 4.1 哈希表原理与哈希冲突 (Hash Table & Hash Collision)
* **为什么需要哈希表 (Motivation)**：普通数组只能用无意义的整数下标 `0, 1, 2...` 做 $O(1)$ 查找。**哈希表 (Hash Table)** 存储**键值对 (Key-Value Pairs)**，允许通过任意业务键（如传感器 ID `"Temp_01"`）在**平均 $O(1)$** 时间内直接定位存储**桶 (Bucket)**。
* **核心组件 (Core Components)**：
  * **哈希函数 (Hash Function, $h(k)$)**：将任意大小的**键 (Key)** 映射到固定范围的**数组下标 (Bucket Index)**（如最简单的**除留余数法 (Modulo Hashing)**：$h(k) = k \bmod M$）。
  * **哈希冲突 (Hash Collision)**（**注意精准表述**）：由于可能的键集合几乎是无穷的，而底层数组桶的数量 $M$ 是有限的（依据离散数学中的**鸽巢原理 (Pigeonhole Principle)**），**多个不同的键 (Multiple Distinct Keys)** 不可避免地会被映射到**同一个桶下标 (Same Bucket Index)**，这种现象叫做**哈希冲突 (Hash Collision)**（例如 $M=5$ 时，$12 \bmod 5 = 2$ 与 $22 \bmod 5 = 2$ 冲突）。
  * **装填因子 (Load Factor, $\alpha$)**：$\alpha = \frac{\text{已存元素数 } n}{\text{总桶数 } M}$。当 $\alpha$ 超过阈值（如 `0.75`）时冲突急剧增多，需要分配更大数组并将所有元素重新计算位置插入，称为**扩容重哈希 (Rehashing)**。

### 4.2 三大哈希冲突解决方案对比 (Three Collision Resolution Methods)

| 解决策略 (Strategy) | 核心机制 (Mechanism) | 优点 (Pros) | 缺点 (Cons) |
| :--- | :--- | :--- | :--- |
| **1. 拉链法 (Separate Chaining)** | 数组的每个桶不再直接存单个值，而是挂一条**链表 (Linked List)**（Java `HashMap` 在过长时升级为红黑树）；冲突键全部挂入同一条链表 | 实现简单、可存超出桶数的元素、删除操作安全方便 | 链表节点需要额外指针内存，**缓存局部性 (Cache Locality)** 较差 |
| **2. 开放定址法 —— 线性探测 (Open Addressing: Linear Probing)** | 所有元素都直接存在原数组里；若 `idx` 已被占，则顺次向后探测 `idx+1, idx+2...` 直到找到空位 | 全部存在连续数组里，**缓存命中率 (Cache Hit Rate)** 极高，无需指针 | 容易产生**一次聚集 (Primary Clustering)**（连续占用块越滚越大），且删除不能直接置空需做**墓碑标记 (Tombstone)** |
| **3. 双重哈希 (Double Hashing)** | 开放定址法的改进版：使用**第二个哈希函数 $h_2(k)$** 计算每次冲突后的跳跃步长：`(h1(k) + i * h2(k)) % M` | 彻底消除线性探测的聚集现象，探测分布最均匀 | 需计算两次哈希函数，计算开销略高于线性探测 |

> **APS 一句话总结 (Oral Takeaway)**：
> *"A Hash Table maps keys to bucket indices via a Hash Function for `O(1)` average lookup. Because finite buckets cannot uniquely hold infinite keys, Hash Collisions occur when distinct keys map to the same index; we resolve them using Chaining (linked lists per bucket), Open Addressing like Linear Probing, or Double Hashing."*

---

## 5. 图结构、遍历、最短路径与最小生成树 (Graphs, Traversals, Shortest Path and MST)

### 5.1 图的基本概念与三种存储表示 (Graph Representations)
**图 (Graph)** $G = (V, E)$ 由**顶点集 (Vertices, $V$)** 和**边集 (Edges, $E$)** 组成。按边是否有方向分**有向图 (Directed Graph)** 与**无向图 (Undirected Graph)**，按边是否有数值权重分**加权图 (Weighted Graph)** 与**无权图 (Unweighted Graph)**。

| 存储方式 (Representation) | 底层结构 (Underlying Structure) | 空间复杂度 (Space) | 查两点是否有边 (Edge Check) | 适用场景 (Best For) |
| :--- | :--- | :--- | :--- | :--- |
| **邻接矩阵 (Adjacency Matrix)** | $V \times V$ 二维数组，`matrix[u][v]` 存权重或 `0/1` | **$O(V^2)$** | **$O(1)$** | **稠密图 (Dense Graph)**（边非常多，接近 $V^2$） |
| **邻接表 (Adjacency List)** | 长度为 $V$ 的数组，每个顶点挂一条链表或动态数组存所有邻居（与边权重） | **$O(V + E)$** | $O(\deg(u))$ | **稀疏图 (Sparse Graph)**（真实网络与工程最常用，最省空间！） |
| **边集数组 (Edge List)** | 一维数组直接存储每条边 `(u, v, weight)` | **$O(E)$** | $O(E)$ | **Kruskal 最小生成树**（方便直接对所有边按权重排序） |

### 5.2 图的遍历：BFS vs. DFS (Graph Traversals)

| 对比维度 (Dimension) | 广度优先搜索 (Breadth-First Search, BFS) | 深度优先搜索 (Depth-First Search, DFS) |
| :--- | :--- | :--- |
| **核心数据结构 (Data Structure)** | **队列 (Queue, FIFO)** | **栈 (Stack, LIFO)** 或 **系统递归 (Recursion)** |
| **搜索推进方式 (Exploration Order)** | 从起点出发，像水波纹一样**逐层向外扩散 (Level by Level)** | 沿着一条路径**一头扎到底 (Go Deep First)**，碰壁后再**回溯 (Backtrack)** 探查另一分支 |
| **关键辅助数组 (Visited Array)** | 必须维护 `visited[]` 集合防止图中有**环 (Cycle)** 导致死循环 | 同左，必须标记已访问顶点 |
| **时间复杂度 (Time Complexity)** | 邻接表下 **$O(V + E)$** | 邻接表下 **$O(V + E)$** |
| **最核心应用 (Key Applications)** | **无权图最短路径 (Unweighted Shortest Path)**、网络广播、层序遍历 | **拓扑排序 (Topological Sort)**、**环检测 (Cycle Detection)**、连通分量 |

### 5.3 最短路径算法：迪杰斯特拉算法 (Dijkstra's Algorithm)
* **核心目标 (Goal)**：求**单源最短路径 (Single-Source Shortest Path)**——从指定**源点 (Source Vertex)** 出发到图中其余所有顶点的最小权重总和。
* **核心机制（贪心策略 Greedy + 边松弛 Edge Relaxation）**：
  1. 初始化源点距离 `dist[src] = 0`，其余所有顶点距离设为无穷大 `INF`。
  2. 每次从未最终确定最短路的顶点中，贪心地选出当前 `dist[]` **最小的未访问顶点 $u$** 并标记为“已确定”（用**最小堆 / 优先队列 (Min-Heap / Priority Queue)** 加速挑选）。
  3. 遍历 $u$ 的所有邻接边 $(u, v, w)$，执行**边松弛 (Edge Relaxation)**：如果 `dist[u] + w < dist[v]`，则更新 `dist[v] = dist[u] + w`。
  4. 重复直到所有可达顶点全部确定。
* **复杂度与核心限制 (Complexity & Crucial Constraint)**：
  * 配合**邻接表 (Adjacency List)** 与**优先队列 (Priority Queue)**，时间复杂度为 **$O((V + E)\log V)$**。
  * **硬性前提（APS 必考点）**：**不能存在负权边 (No Negative Edge Weights)**！因为一旦存在负权边，后续绕路反而可能让距离变小，破坏了“当前最小距离点不会再被更新”的贪心假设（若有负权边需用 **Bellman-Ford 算法**）。
  * *(概念澄清注意：普通回溯“碰壁退回”属于 **DFS**，而 **Dijkstra** 靠的是维护全局候选距离表并不断**贪心取最小值 + 松弛**，两者机制完全不同。)*

### 5.4 最小生成树 (Minimum Spanning Tree, MST)
对于一个包含 $V$ 个顶点的**连通无向加权图 (Connected Undirected Weighted Graph)**，**最小生成树 (Minimum Spanning Tree, MST)** 是指选出恰好 **$V - 1$ 条边**将所有顶点连通（无环），且这 $V - 1$ 条边的**总权重最小 (Minimum Total Weight)**（如最低成本铺设校园光纤或传感器网络连线）。

| 对比维度 (Dimension) | 克鲁斯卡尔算法 (Kruskal's Algorithm) | 普里姆算法 (Prim's Algorithm) |
| :--- | :--- | :--- |
| **核心视角 (Perspective)** | **以“边”为中心 (Edge-Based)**：把所有顶点视作独立连通块，先将所有边按权重从小到大排序，每次贪心选**最短的边**，只要加入后**不形成环 (No Cycle)** 就并入 MST | **以“顶点”为中心 (Vertex-Based)**：从任意指定**起点 (Start Vertex)** 开始，每次贪心挑选一条“一端在树内、一端在树外”的**最轻跨接边**，把新顶点拉入树中 |
| **核心辅助结构 (Helper Structure)** | **并查集 (Union-Find / Disjoint Set)**（快速判断是否成环） | **最小堆 / 优先队列 (Min-Heap)**（维护连接树内外的最小边权） |
| **时间复杂度 (Time Complexity)** | **$O(E \log E)$**（瓶颈在于对边排序） | **$O((V + E)\log V)$**（二叉堆 + 邻接表） |
| **适用图密度 (Best Graph Type)** | **稀疏图 (Sparse Graph)**（边少排序极快） | **稠密图 (Dense Graph)** |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Graphs are usually stored via an Adjacency List (`O(V+E)` space) for sparse networks. BFS uses a Queue for unweighted shortest paths while DFS uses a Stack or recursion; for weighted graphs with non-negative edges, Dijkstra greedily relaxes shortest distances, whereas Kruskal (edge-based with Union-Find) and Prim (vertex-based) build Minimum Spanning Trees."*

---

## 6. 经典查找与排序算法 (Searching and Sorting Algorithms)

### 6.1 二分查找 (Binary Search)
* **前提条件 (Prerequisite)**：数据必须存储在**支持随机访问的有序数组 (Sorted Array)** 中（链表无法在 $O(1)$ 取中间元素，故不适合二分查找）。
* **原理与复杂度**：每次取区间中点 `mid` 与目标 `target` 比较，相等即返回；否则丢弃不可能的一半区间，每次搜索范围减半，时间复杂度 **$O(\log n)$**，迭代实现空间复杂度 **$O(1)$**。

### 6.2 六大经典排序算法综合对比表 (Sorting Algorithms Comparison —— APS 必背)
*(注：**稳定性 (Stability)** 指排序后相等元素的相对先后顺序保持不变；**原地排序 (In-Place)** 指只需 $O(1)$ 或 $O(\log n)$ 额外辅助空间。)*

| 排序算法 (Algorithm) | 平均时间 (Avg Time) | 最坏时间 (Worst Time) | 额外空间 (Space) | 稳定性 (Stable?) | 核心思想 (Core Idea) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **冒泡排序 (Bubble Sort)** | $O(n^2)$ | $O(n^2)$ | $O(1)$ | **稳定 (Yes)** | 相邻元素两两比较交换，每轮把最大元素“浮”到末尾 |
| **选择排序 (Selection Sort)** | $O(n^2)$ | $O(n^2)$ | $O(1)$ | **不稳定 (No)** | 每轮从未排序区选出最小元素放到已排序区末尾 |
| **插入排序 (Insertion Sort)** | $O(n^2)$ | $O(n^2)$ | $O(1)$ | **稳定 (Yes)** | 像理扑克牌，将新元素插入前面已排好序序列的合适位置（**近乎有序时接近 $O(n)$ 极快**） |
| **归并排序 (Merge Sort)** | **$O(n \log n)$** | **$O(n \log n)$** | **$O(n)$** | **稳定 (Yes)** | **分治法 (Divide & Conquer)**：对半递归拆分到底，再将两个有序子数组合并 |
| **快速排序 (Quick Sort)** | **$O(n \log n)$** | **$O(n^2)$** | $O(\log n)$（栈） | **不稳定 (No)** | **分治法 (Divide & Conquer)**：选**基准值 (Pivot)** 执行**分区 (Partition)**（左小右大）再递归；**选坏基准（如已序数组选首元素）会退化为 $O(n^2)$** |
| **堆排序 (Heap Sort)** | **$O(n \log n)$** | **$O(n \log n)$** | **$O(1)$** | **不稳定 (No)** | 建**最大堆 (Max-Heap)**，每次将堆顶最大值换到末尾并向下调整 |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Binary Search achieves `O(log n)` time on a sorted array. For sorting, simple quadratic algorithms like Insertion Sort run in `O(n^2)` (though fast on nearly sorted data), while `O(n log n)` algorithms include Merge Sort—which guarantees worst-case `O(n log n)` and stability at the cost of `O(n)` extra space—and Quick Sort, which partitions around a pivot in-place with great cache performance."*

---

## 7. C 语言核心代码实现与考场纸面手推演练 (C Implementations and Paper Walkthroughs)

### 7.1 C 语言核心实现与边界条件处理 (C Code & Edge Cases)
直接回应 `notes/ds_a.md` 中的问题 Q3（**如何用 C 语言实现栈与循环队列，以及必须处理哪些边界条件？**）：

```c
#include <stdbool.h>
#include <stdlib.h>

/* 1. 单链表节点定义与头插法 (Singly Linked List Node & Head Insertion) */
typedef struct Node {
    int data;
    struct Node *next;
} Node;

Node* insert_head(Node *head, int val) {
    Node *new_node = (Node *)malloc(sizeof(Node));
    if (new_node == NULL) return head; // 边界检查: 堆内存分配失败 (Malloc failure check)
    new_node->data = val;
    new_node->next = head;
    return new_node;
}

/* 2. 数组实现循环队列 (Array-Based Circular Queue with Edge Case Handling) */
#define CAP 8
typedef struct {
    int buf[CAP];
    int front;
    int rear;
} CircularQueue;

bool is_empty(const CircularQueue *q) { return q->front == q->rear; }
bool is_full(const CircularQueue *q)  { return (q->rear + 1) % CAP == q->front; }

bool enqueue(CircularQueue *q, int val) {
    if (is_full(q)) return false;      // 边界1: 队满上溢保护 (Overflow guard)
    q->buf[q->rear] = val;
    q->rear = (q->rear + 1) % CAP;     // 边界2: 指针环形回绕 (Wrap-around)
    return true;
}

bool dequeue(CircularQueue *q, int *out) {
    if (is_empty(q)) return false;     // 边界3: 队空下溢保护 (Underflow guard)
    *out = q->buf[q->front];
    q->front = (q->front + 1) % CAP;   // 边界2: 指针环形回绕 (Wrap-around)
    return true;
}

/* 3. BST 节点与递归中序遍历 (BST Node & Recursive In-Order Traversal) */
typedef struct TreeNode {
    int val;
    struct TreeNode *left, *right;
} TreeNode;

void inorder(const TreeNode *root) {
    if (root == NULL) return;          // 递归终止条件 (Base case)
    inorder(root->left);
    /* process(root->val); */          // 按升序输出节点值 (Sorted output)
    inorder(root->right);
}
```
* **栈 (`Stack`) 边界条件同理**：需维护栈顶下标 `top = -1`；`push` 前检查 `top == CAP - 1`（**上溢 Stack Overflow**），`pop` 前检查 `top == -1`（**下溢 Stack Underflow**）。

### 7.2 考场纸面手推演练 A：BST 插入、遍历与右旋平衡 (Hand-Tracing BST & Rotation)
1. **依次插入 `[50, 30, 70, 20, 40, 60]` 构建 BST 并写出三种遍历**：
   ```text
           50
          /  \
        30    70
       /  \   /
      20  40 60
   ```
   * **前序遍历 (Pre-Order: 根左右)**：`50, 30, 20, 40, 70, 60`
   * **中序遍历 (In-Order: 左根右)**：`20, 30, 40, 50, 60, 70`（**严格有序！**）
   * **后序遍历 (Post-Order: 左右根)**：`20, 40, 30, 60, 70, 50`
2. **退化与右旋演示**：依次插入 `[30, 20, 10]` 时，根节点 `30` 左侧高度为 2、右侧高度为 0（平衡因子 $+2$ 失衡），以 `30` 为支点执行**右旋 (Right Rotation)**：将 `20` 提升为新根，`30` 成为 `20` 的右孩子，恢复完美平衡 `(20) -> left:(10), right:(30)`。

### 7.3 考场纸面手推演练 B：Dijkstra 最短路径手算表 (Hand-Tracing Dijkstra)
> **模拟考题**：给定有向加权图边集 `A->B(1), A->C(4), B->C(2), B->D(6), C->D(3)`，求从源点 `A` 到各顶点的最短距离。

| 迭代轮次 (Step) | 本轮选出的最小距离顶点 (Chosen Min Vertex) | `dist[A]` | `dist[B]` | `dist[C]` | `dist[D]` | 边松弛过程说明 (Relaxation) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **初始 (Init)** | — | `0` | $\infty$ | $\infty$ | $\infty$ | 源点 `A` 距离为 0 |
| **Step 1** | **`A`** (`dist=0`) | **`0`** | **`1`** | **`4`** | $\infty$ | 松弛 `A->B(1)`、`A->C(4)` |
| **Step 2** | **`B`** (`dist=1`) | `0` | **`1`** | **`3`** (`1+2 < 4`) | **`7`** (`1+6`) | 经 `B` 绕行更新 `C` 为 `3`，`D` 为 `7` |
| **Step 3** | **`C`** (`dist=3`) | `0` | `1` | **`3`** | **`6`** (`3+3 < 7`) | 经 `C` 绕行更新 `D` 为 `6` |
| **Step 4** | **`D`** (`dist=6`) | `0` | `1` | `3` | **`6`** | 全部顶点确定，最终最短路：`A:0, B:1, C:3, D:6` |

### 7.4 考场纸面手推演练 C：哈希冲突手算 ($h(k) = k \bmod 5$)
向容量 $M=5$ 的哈希表依次插入键 `12, 22, 32`（三者模 5 均等于 `2`）：
* **拉链法 (Chaining)**：桶 `2` 下挂载一条链表 `12 -> 22 -> 32`。
* **线性探测 (Linear Probing)**：`12` 放入桶 `2`；`22` 冲突后顺延放入桶 `3`；`32` 冲突 `2` 和 `3` 后放入桶 `4`。

---

## 8. 物联网工程与系统底层应用联动 (IoT and Systems Engineering Context)

在 APS 面试中，将数据结构直接绑定到你的**嵌入式硬件、操作系统与通信课程**，是展现工科融会贯通的绝佳方式：

| 数据结构 / 算法 (DS & Algo) | 对应成绩单关联课程 (Transcript Courses) | 真实物联网 / 系统工程落地场景 (Real-World Engineering Application) |
| :--- | :--- | :--- |
| **环形队列 / 环形缓冲区 (Circular Queue / Ring Buffer)** | 《单片机原理》《ARM 体系结构》 | **STM32 串口 (UART) / DMA 接收缓冲**：ISR 中断快进快出往 `rear` 写字节，后台主循环或任务从 `front` 取字节解析协议，防丢包且无动态内存分配 |
| **栈 (Stack, LIFO)** | 《计算机组成原理》《ARM 体系结构》 | **函数调用栈帧 (Stack Frame)** 与 **Cortex-M 硬件中断压栈 (`R0-R3, R12, LR, PC, xPSR`)**，自动保护现场并在返回时弹出恢复 |
| **双向链表 (Doubly Linked List)** | 《操作系统 (Operating Systems)》 | **进程/任务控制块 (PCB / TCB) 就绪队列与阻塞队列**：支持在已知节点指针时以 $O(1)$ 时间从阻塞队列摘除并插入就绪队列 |
| **图与最短路径 (Graphs & Routing)** | 《计算机网络》《物联网通信技术》 | **计算机网络 `OSPF` 路由协议**（底层直接运行 **Dijkstra** 算法）与 **ZigBee Mesh 拓扑的 `AODVjr` 按需路由** |
| **树与 B+ 树 / AST (Trees, B+ Tree & AST)** | 《数据库系统概论》《编译技术》 | 数据库索引基于**多路平衡搜索树 (B+ Tree)** 把磁盘全表扫描 $O(n)$ 降为 $O(\log n)$；编译器语法分析输出**抽象语法树 (AST)** |

> **APS 一句话总结 (Oral Takeaway)**：
> *"In IoT and systems engineering, data structures are everywhere: Circular Queues act as UART ring buffers in STM32, Stacks save CPU registers during ARM interrupts, Linked Lists manage OS/RTOS task queues in `O(1)`, B+ Trees power database indexes, and Graph shortest-path algorithms drive network routing like OSPF and ZigBee mesh."*

---

## 9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)

| 高频问题 (Examiner's Question) | 考场核心回答思路 (Key Answer in English) |
| :--- | :--- |
| **1. What is an ADT vs. a Data Structure?** | *"An Abstract Data Type defines the logical interface and behavior—such as Stack's LIFO `push`/`pop`—without specifying storage. A Data Structure is the concrete memory implementation, like an Array or Linked List, used to realize that ADT."* |
| **2. Compare Array vs. Linked List.** | *"An Array uses contiguous memory, offering `O(1)` index access and good cache locality, but `O(n)` middle insertion/deletion due to shifting. A Linked List scatters nodes via pointers, taking `O(n)` to search by index, while insertion/deletion is `O(1)` once the preceding node pointer is known."* |
| **3. Stack vs. Queue, and C implementation edge cases?** | *"A Stack is LIFO (used in call stacks and DFS), while a Queue is FIFO (used in BFS and UART ring buffers). In C array implementations, we must guard against Overflow when full, Underflow when empty, and use modulo wrap-around `(rear + 1) % cap` in a circular queue to avoid false overflow."* |
| **4. What is a BST, and what does In-Order traversal do?** | *"In a Binary Search Tree, every node's left subtree holds smaller keys and its right subtree holds larger keys. An In-Order traversal (`Left -> Root -> Right`) visits nodes in strictly ascending sorted order."* |
| **5. Why do we balance a BST (e.g., AVL rotations)?** | *"Inserting sorted data into a plain BST creates a skewed tree that degrades search from `O(log n)` to `O(n)`. Self-balancing trees like AVL trees perform Left and Right Rotations whenever a node's subtree height difference exceeds 1, keeping the height logarithmic."* |
| **6. What is a Hash Collision and how do you resolve it?** | *"A Hash Collision happens when two distinct keys map to the same bucket index. Three standard solutions are Separate Chaining (storing a linked list per bucket), Open Addressing with Linear Probing (checking the next free slot sequentially), and Double Hashing (using a second hash function for step size)."* |
| **7. Adjacency Matrix vs. Adjacency List for Graphs?** | *"An Adjacency Matrix uses a `V x V` 2D array (`O(V^2)` space) with `O(1)` edge lookup, best for dense graphs. An Adjacency List stores a list of neighbors per vertex (`O(V + E)` space), which saves significant memory for sparse real-world graphs."* |
| **8. Compare BFS and DFS.** | *"BFS uses a Queue to explore level by level and finds the shortest path in unweighted graphs. DFS uses a Stack or recursion to explore as deep as possible before backtracking, useful for cycle detection and topological sorting. Both run in `O(V + E)` time with an adjacency list."* |
| **9. How does Dijkstra's algorithm work, and what is its limitation?** | *"Dijkstra finds shortest paths from a single source by greedily picking the unvisited vertex with the smallest tentative distance (via a min-heap) and relaxing its outgoing edges. Crucially, it requires non-negative edge weights; negative weights break its greedy assumption."* |
| **10. Compare Kruskal's and Prim's algorithms (MST).** | *"Both build a Minimum Spanning Tree of `V - 1` edges with minimum total weight. Kruskal sorts all edges and greedily adds the shortest edge that does not form a cycle using Union-Find, best for sparse graphs; Prim grows the tree from a starting vertex by always adding the cheapest edge to an unvisited vertex."* |
| **11. Compare Quick Sort and Merge Sort.** | *"Both use divide-and-conquer with `O(n log n)` average time. Merge Sort guarantees `O(n log n)` worst-case time and stability, but needs `O(n)` extra space. Quick Sort partitions in-place around a pivot and is very cache-friendly in practice, though a poor pivot degrades it to `O(n^2)`."* |
| **12. How do Data Structures relate to IoT / Embedded C?** | *"In embedded STM32 development, we implement fixed-size Circular Queues as UART/DMA ring buffers without `malloc`, rely on the hardware Stack for ISR context saving, and apply Graph routing principles in ZigBee mesh networks."* |

### 重修说明与超纲深水区挡回话术 (Retake Framing & Scope Boundary Deflection)
针对成绩单上 **`75(Retake1)`** 的重修记录，若审核官主动问及，保持坦诚自信（“重修后用 C 语言手推并真正掌握了所有基础结构，拿到了更好的分数”）；若追问竞赛级高难细节（如**红黑树 (Red-Black Tree)** 复杂双旋转删除或高难**动态规划 (Dynamic Programming)**），使用**“先守住核心定义 + 再引向物联网工程应用重点”**话术：

> *"A Red-Black Tree is a self-balancing BST that uses node coloring and rotations to guarantee `O(log n)` worst-case height with fewer rotations than an AVL tree during frequent insertions and deletions. In our `Data Structure and Algorithms` course for IoT Engineering, we focused on mastering foundational ADTs, pointer-based Linked Lists, Circular Buffers in C, BST rotations, Hash collision handling, and core Graph algorithms like BFS, DFS, Dijkstra, and MSTs—which directly support our embedded C, OS, and networking coursework—rather than memorizing Red-Black deletion cases or competitive programming DP proofs."*
