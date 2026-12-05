# 离散数学 (Discrete Mathematics) —— APS 核心复习笔记

> **APS 备考指导 (Exam Strategy)**：
> * **课程定位 (Course Context)**：对应成绩单 (`Score-EN.pdf`) 上的《离散数学 (Discrete Mathematics)》（Spring 2024，3.0 学分 (Credits)，成绩 **60 分**——**大一底线数学基础课 (Freshman Baseline Math Course)**）。虽然成绩刚刚及格，但德国审核官 (Examiner) 极可能会随口抽查 **1～2 个开机即学的基础核心概念**，用来确认你是否真正理解计算机科学 (Computer Science) 的数学根基。
> * **考核重点 (Key Focus Areas)**：审核官不会让你在黑板上做抽象代数群环域同构证明，而是重点考察以下 **5 件事**：
>   1. 理解**离散数学 (Discrete Mathematics)** 与**连续数学 (Continuous Mathematics)** 的本质区别。
>   2. 熟背**命题逻辑五大联结词 (Logical Connectives)** 的**真值表 (Truth Table)**（尤其是**蕴含 (Implication)** $P \rightarrow Q$ 何时为假）、**德摩根定律 (De Morgan's Laws)** 与**逆否命题 (Contrapositive)**，以及**全称/存在量词 (Universal/Existential Quantifiers)** 否定规律。
>   3. 掌握**集合运算 (Set Operations)**（并/交/差/补）、**幂集 (Power Set)**（大小 $2^n$）、**笛卡尔积 (Cartesian Product)** 与**容斥原理 (Inclusion-Exclusion Principle)**。
>   4. 区分**二元关系 (Binary Relations)** 的四大性质与**等价关系 (Equivalence Relation)** vs. **偏序关系 (Partial Order)**，以及函数的**单射 (Injective)**、**满射 (Surjective)** 与**双射 (Bijective)**。
>   5. 脱口而出**握手定理 (Handshaking Lemma)**、**欧拉路径/回路 (Euler Path/Circuit)**（哥尼斯堡七桥问题）、**树 (Tree)** 的严格数学定义（**连通且无环的无向图 (Connected Acyclic Undirected Graph)**）以及**鸽巢原理 (Pigeonhole Principle)**，并与电路、数据结构、数据库、编译和物联网组网自然联动。
> * **可合理挡回的深水区 (Out-of-Scope Deep Topics)**：**抽象代数 (Abstract Algebra)** 中**群、环、域 (Groups, Rings, Fields)** 同构态射的复杂证明、平面图**库拉托夫斯基定理 (Kuratowski's Theorem)** 拓扑证明、**NP 完全问题 (NP-Completeness)** 图着色归约证明。

---

## 目录 (Quick Navigation)
1. [1. 离散数学基础概述：离散 vs. 连续 (Introduction: Discrete vs. Continuous Math)](#1-离散数学基础概述离散-vs-连续-introduction-discrete-vs-continuous-math)
2. [2. 数理逻辑（一）：命题逻辑与真值表 (Propositional Logic and Truth Tables)](#2-数理逻辑一命题逻辑与真值表-propositional-logic-and-truth-tables)
3. [3. 数理逻辑（二）：谓词逻辑与证明方法 (Predicate Logic and Proof Techniques)](#3-数理逻辑二谓词逻辑与证明方法-predicate-logic-and-proof-techniques)
4. [4. 集合论与容斥原理 (Set Theory and Inclusion-Exclusion Principle)](#4-集合论与容斥原理-set-theory-and-inclusion-exclusion-principle)
5. [5. 二元关系与函数 (Binary Relations and Functions)](#5-二元关系与函数-binary-relations-and-functions)
6. [6. 图论基础与树 (Graph Theory and Trees)](#6-图论基础与树-graph-theory-and-trees)
7. [7. 组合计数基础与考场纸面手推演练 (Combinatorics and Paper Walkthroughs)](#7-组合计数基础与考场纸面手推演练-combinatorics-and-paper-walkthroughs)
8. [8. 物联网与计算机专业课程联动地图 (CS & IoT Engineering Cross-Course Links)](#8-物联网与计算机专业课程联动地图-cs--iot-engineering-cross-course-links)
9. [9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)](#9-aps-考场高频英文问答速查表-oral-qa-cheat-sheet)

---

## 1. 离散数学基础概述：离散 vs. 连续 (Introduction: Discrete vs. Continuous Math)

### 1.1 为什么计算机与物联网必须学离散数学？
数字计算机的底层硬件本质上只有 `0` 和 `1` 两种**离散状态 (Discrete States)**，因此描述计算机软硬件逻辑的数学语言必须是**离散数学 (Discrete Mathematics)**，而不是微积分。

| 对比维度 (Dimension) | 离散数学 (Discrete Mathematics) | 连续数学 / 微积分 (Continuous Mathematics / Calculus) |
| :--- | :--- | :--- |
| **研究对象 (Objects Studied)** | 彼此分离、可数的**离散结构 (Discrete Structures)**：整数、布尔真值、集合、图、状态机 | 光滑连续变化的**实数函数 (Real-Valued Functions)**：极限、导数、积分、连续信号 |
| **数学工具 (Core Tools)** | **数理逻辑 (Logic)**、**集合论 (Set Theory)**、**图论 (Graph Theory)**、**组合计数 (Combinatorics)** | **极限 (Limits)**、**微分 (Differentiation)**、**积分 (Integration)** |
| **计算机与物联网应用 (CS & IoT Role)** | 数字逻辑电路、**数据结构与算法 (DS & A)**、**数据库 (Database)**、**编译原理 (Compilers)**、**网络拓扑 (Network Topology)** | 传感器连续模拟信号处理、控制理论、**机器学习梯度下降 (Gradient Descent)** |

### 1.2 离散数学五大模块与专业课程映射图 (5-Module Roadmap)

```text
  [1. 数理逻辑 (Mathematical Logic)]     ---> 数字逻辑门 (Logic Gates)、程序分支条件、形式化验证
  [2. 集合论 (Set Theory)]               ---> 数据库关系代数 (Relational Algebra) 与 SQL 查询
  [3. 关系与函数 (Relations & Functions)]---> 哈希映射 (Hash Mapping)、偏序与任务调度优先级
  [4. 图论与树 (Graph Theory & Trees)]   ---> ZigBee Mesh 拓扑、BST/AST 树结构、Dijkstra 最短路径
  [5. 组合计数 (Combinatorics)]          ---> 算法时间复杂度分析、哈希冲突 (Pigeonhole Principle)
```

> **APS 一句话总结 (Oral Takeaway)**：
> *"Unlike calculus, which studies continuous functions, Discrete Mathematics studies separate, countable structures—such as logic propositions, sets, relations, graphs, and combinatorics—serving as the mathematical backbone of computer science and digital systems."*

---

## 2. 数理逻辑（一）：命题逻辑与真值表 (Propositional Logic and Truth Tables)

### 2.1 命题与五大逻辑联结词 (Propositions & Logical Connectives)
* **命题 (Proposition)**：具有**唯一确定真值 (Definite Truth Value)**——要么为**真 (`True`, $T$ / $1$)**，要么为**假 (`False`, $F$ / $0$)**——的**陈述句 (Declarative Sentence)**（例如“$2 + 3 = 5$”是真命题，而疑问句或悖论不是命题）。
* **五大基本逻辑联结词与真值表 (Truth Table for Five Connectives —— 必背！)**：

| $P$ | $Q$ | 否定 (NOT)<br>$\neg P$ | 合取 (AND)<br>$P \wedge Q$ | 析取 (OR)<br>$P \vee Q$ | **蕴含 (Implication)**<br>$P \rightarrow Q$ | 双条件 (Biconditional)<br>$P \leftrightarrow Q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$T$** | **$T$** | $F$ | **$T$** | **$T$** | **$T$** | **$T$** |
| **$T$** | **$F$** | $F$ | $F$ | **$T$** | **$F$（唯一假！）** | $F$ |
| **$F$** | **$T$** | $T$ | $F$ | **$T$** | **$T$** | $F$ |
| **$F$** | **$F$** | $T$ | $F$ | $F$ | **$T$** | **$T$** |

* **APS 头号必考陷阱 —— 蕴含 ($P \rightarrow Q$, Implication)**：
  * 读作“如果 $P$，那么 $Q$ (If $P$, then $Q$)”，$P$ 叫**前件 / 假设 (Hypothesis)**，$Q$ 叫**后件 / 结论 (Conclusion)**。
  * **核心记忆法**：“承诺只有在你**兑现条件 $P$ 为真、却没履行结果 $Q$ 为假**时才算违约”——因此 **$P \rightarrow Q$ 仅在“前真后假 ($T \rightarrow F$)”时为假，其余情况（包括前件 $P$ 为假时）全为真！**
  * **重要等价转换**：$P \rightarrow Q \equiv \neg P \vee Q$。

### 2.2 命题公式分类与四种命题变换 (Formula Types & Variants of Implication)
* **按真值表结果分类**：
  * **重言式 / 永真式 (Tautology)**：无论变量取何值，结果**恒为真**（如排中律 $P \vee \neg P$）。
  * **矛盾式 / 永假式 (Contradiction)**：无论变量取何值，结果**恒为假**（如 $P \wedge \neg P$）。
  * **可满足式 / 偶然式 (Contingency)**：真值随赋值变化，既有真也有假。
* **条件命题的三种衍生形式 (Converse, Inverse, Contrapositive)**（设原命题为 $P \rightarrow Q$）：
  * **逆命题 (Converse)**：$Q \rightarrow P$（与原命题**不等价**！）。
  * **否命题 (Inverse)**：$\neg P \rightarrow \neg Q$（与原命题**不等价**，但与逆命题等价）。
  * **逆否命题 (Contrapositive)**：$\neg Q \rightarrow \neg P$（**与原命题 $P \rightarrow Q$ 完全逻辑等价！** 是反证与逆否证明的基石）。

### 2.3 核心逻辑等价律与范式 (Logical Equivalences & Normal Forms)
* **德摩根定律 (De Morgan's Laws —— APS 必背公式)**：否定进括号，与变或、或变与！
  $$\neg (P \wedge Q) \equiv \neg P \vee \neg Q, \qquad \neg (P \vee Q) \equiv \neg P \wedge \neg Q$$
* **分配律 (Distributive Laws)**：
  $$P \wedge (Q \vee R) \equiv (P \wedge Q) \vee (P \wedge R), \qquad P \vee (Q \wedge R) \equiv (P \vee Q) \wedge (P \vee R)$$
* **范式简介 (Normal Forms)**：为方便计算机统一化简与自动求解，任何命题公式都能化为标准结构——**析取范式 (Disjunctive Normal Form, DNF)**（“或”连接的多个“与”短语，即**积之和 Sum of Products**）与**合取范式 (Conjunctive Normal Form, CNF)**（“与”连接的多个“或”子句，即**和之积 Product of Sums**）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"Propositional logic combines statements with connectives like AND, OR, NOT, and Implication. Crucially, `P -> Q` is only false when `P` is true and `Q` is false, is logically equivalent to its contrapositive `~Q -> ~P`, and De Morgan's Laws state that negating an AND becomes an OR of negations."*

---

## 3. 数理逻辑（二）：谓词逻辑与证明方法 (Predicate Logic and Proof Techniques)

### 3.1 谓词与量词 (Predicates and Quantifiers)
命题逻辑无法深入剖析句子内部的“所有”或“存在某一个”，因此引入**谓词逻辑 / 一阶逻辑 (Predicate Logic / First-Order Logic)**：
* **谓词 (Predicate, $P(x)$)**：带有**个体变量 (Variable)** 的性质或关系函数（如 $P(x)$ 表示“$x > 3$”），一旦代入具体值就变成一个命题。所有允许代入的取值范围称为**论域 (Domain of Discourse)**。
* **两大核心量词 (Two Quantifiers)**：
  1. **全称量词 (Universal Quantifier, $\forall$)**：$\forall x\, P(x)$ 表示“对论域中**所有** $x$，$P(x)$ 都为真”（等价于对所有元素做广义 **AND**）。只要找到 **1 个反例 (Counterexample)** 即为假。
  2. **存在量词 (Existential Quantifier, $\exists$)**：$\exists x\, P(x)$ 表示“论域中**至少存在一个** $x$，使 $P(x)$ 为真”（等价于对所有元素做广义 **OR**）。只要找到 **1 个正例**即为真。
* **量词否定规律 (Negation of Quantifiers —— 广义德摩根定律)**：
  $$\neg (\forall x\, P(x)) \equiv \exists x\, (\neg P(x)), \qquad \neg (\exists x\, P(x)) \equiv \forall x\, (\neg P(x))$$
  *口诀*：“并非所有传感器都正常” $\equiv$ “至少存在一个传感器不正常”。

### 3.2 四大核心数学证明方法 (Four Mathematical Proof Techniques)

| 证明方法 (Proof Technique) | 核心逻辑结构 (Logical Mechanism) | 适用场景 (When to Use) |
| :--- | :--- | :--- |
| **直接证明法 (Direct Proof)** | 假设 $P$ 为真，利用公理与代数推理一步步推出 $Q$ 为真 | 结论直接由条件代数运算得出（如“偶数加偶数仍是偶数”） |
| **逆否证明法 (Proof by Contrapositive)** | 利用 $P \rightarrow Q \equiv \neg Q \rightarrow \neg P$，改为假设 $\neg Q$ 为真，直接推出 $\neg P$ 为真 | 当原命题条件复杂而否定结论更好下手时（如“若 $n^2$ 为偶数，则 $n$ 为偶数”） |
| **反证法 (Proof by Contradiction)** | 假设原命题不成立（即 $P \wedge \neg Q$ 为真），从中推导出明显的**逻辑矛盾 (Contradiction)**（如 $R \wedge \neg R$），从而证明原假设必错 | 证明“不存在性”或“无理数”（经典例子：证明 $\sqrt{2}$ 是无理数） |
| **数学归纳法 (Mathematical Induction)** | 证明对所有自然数 $n \ge n_0$ 成立分两步：<br>1. **奠基步 (Base Case)**：验证 $n = n_0$ 成立；<br>2. **归纳步 (Inductive Step)**：假设 $n = k$ 成立（**归纳假设 Inductive Hypothesis**），证明 $n = k + 1$ 也成立 | 证明与自然数 $n$ 相关的求和公式、递归算法正确性、树的边数公式 $\lvert E \rvert = \lvert V \rvert - 1$ |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Predicate logic adds the Universal (`∀`) and Existential (`∃`) quantifiers over a domain, where negating 'for all' turns into 'there exists not'. To prove theorems across discrete math and algorithms, we rely on direct proof, contrapositive, contradiction, and Mathematical Induction with a base case and inductive step."*

---

## 4. 集合论与容斥原理 (Set Theory and Inclusion-Exclusion Principle)

### 4.1 集合的基本概念 (Basic Concepts of Sets)
* **集合 (Set)**：由互不相同的元素组成的**无序集合体 (Unordered Collection of Distinct Objects)**（元素具有**确定性 (Well-Defined)**、**互异性 (Distinctness)** 与**无序性 (Unordered)**）。
* **基数 (Cardinality, $\lvert A \rvert$)**：有限集合 $A$ 中包含的**元素个数 (Number of Elements)**。不含任何元素的集合叫**空集 (Empty Set, $\emptyset$)**，$\lvert \emptyset \rvert = 0$。
* **子集 (Subset, $A \subseteq B$)**：如果 $A$ 中的每个元素都属于 $B$，则 $A$ 是 $B$ 的子集（任何集合都有空集 $\emptyset$ 和自身作为子集）。
* **幂集 (Power Set, $\mathcal{P}(A)$ —— 必考公式)**：由集合 $A$ 的**所有子集**作为元素构成的集合。若 $\lvert A \rvert = n$，则幂集大小固定为：
  $$\lvert \mathcal{P}(A) \rvert = 2^n$$
  * *例子*：若 $A = \{1, 2\}$，则 $\mathcal{P}(A) = \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$，共有 $2^2 = 4$ 个元素。
* **笛卡尔积 (Cartesian Product, $A \times B$)**：由所有**有序对 (Ordered Pairs)** $(a, b)$（其中 $a \in A, b \in B$）组成的集合，大小 $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$（正是数据库**关系模型 (Relational Model)** 与 `CROSS JOIN` 的数学起源）。

### 4.2 四大基本集合运算与维恩图 (Set Operations & Venn Diagram)

```text
  全集 (Universal Set U)
  +-----------------------------------------+
  |        (   A   ( A∩B )   B   )          |
  |  A - B = 左半月   交集   B - A = 右半月  |
  +-----------------------------------------+
```

| 运算名称 (Operation) | 符号 (Notation) | 集合定义 (Set-Builder Definition) | 含义 (Meaning) |
| :--- | :---: | :--- | :--- |
| **并集 (Union)** | $A \cup B$ | $\{x \mid x \in A \text{ or } x \in B\}$ | 属于 $A$ **或**属于 $B$ 的所有元素 |
| **交集 (Intersection)** | $A \cap B$ | $\{x \mid x \in A \text{ and } x \in B\}$ | **同时**属于 $A$ 和 $B$ 的公共元素 |
| **差集 (Difference)** | $A - B$ | $\{x \mid x \in A \text{ and } x \notin B\}$ | 属于 $A$ 但**不属于** $B$ 的元素 |
| **补集 (Complement)** | $\bar{A}$ 或 $A^c$ | $\{x \in U \mid x \notin A\}$ | **全集 (Universal Set, $U$)** 中不属于 $A$ 的所有元素 |

### 4.3 容斥原理 (Inclusion-Exclusion Principle —— `离散数学.docx` 重点)
当把多个有重叠的集合人数直接相加时，交叉部分会被**重复计数 (Double-Counted)**；**容斥原理 (Inclusion-Exclusion Principle)** 通过“先加后减、多减再补”确保不重不漏：
* **两集合公式 (2 Sets)**：
  $$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$$
* **三集合公式 (3 Sets)**：
  $$\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$$

> **APS 一句话总结 (Oral Takeaway)**：
> *"A Set is an unordered collection of distinct elements. Key concepts include the Power Set of `n` elements having `2^n` subsets, the Cartesian Product of ordered pairs, basic operations like Union and Intersection, and the Inclusion-Exclusion Principle to count overlapping sets accurately without double counting."*

---

## 5. 二元关系与函数 (Binary Relations and Functions)

### 5.1 二元关系及其四大性质 (Binary Relations & Four Properties)
集合 $A$ 上的一个**二元关系 (Binary Relation, $R$)** 定义为**笛卡尔积 (Cartesian Product)** 的一个子集：$R \subseteq A \times A$。若 $(a, b) \in R$，记作 $aRb$。

| 性质名称 (Property) | 数学定义 (Formal Definition, $\forall a,b,c \in A$) | 直观含义 (Intuition) |
| :--- | :--- | :--- |
| **自反性 (Reflexive)** | $(a, a) \in R$ | 每个元素都和**自己**有关系（如 `=`、`≤`） |
| **对称性 (Symmetric)** | 若 $(a, b) \in R$，必有 $(b, a) \in R$ | 关系是**双向互惠**的（如“同班同学”、“无向边”） |
| **反对称性 (Antisymmetric)** | 若 $(a, b) \in R$ 且 $(b, a) \in R$，必有 $a = b$ | 只要两个元素**不相等**，就不可能双向互指（如 `≤`、“子集 `⊆`”） |
| **传递性 (Transitive)** | 若 $(a, b) \in R$ 且 $(b, c) \in R$，必有 $(a, c) \in R$ | 关系可以**顺藤摸瓜传递**（如 `a ≤ b` 且 `b ≤ c` $\Rightarrow$ `a ≤ c`） |

### 5.2 两大特殊关系对比：等价关系 vs. 偏序关系 (Equivalence vs. Partial Order)

| 对比维度 (Dimension) | 等价关系 (Equivalence Relation) | 偏序关系 (Partial Order) |
| :--- | :--- | :--- |
| **满足性质 (Required Properties)** | **自反 (Reflexive)** + **对称 (Symmetric)** + **传递 (Transitive)** | **自反 (Reflexive)** + **反对称 (Antisymmetric)** + **传递 (Transitive)** |
| **核心作用与产物 (Result)** | 将集合干净地划分为互不相交的**等价类 (Equivalence Classes / Partition)** | 定义元素之间的**先后次序 / 层级结构 (Ordering / Hierarchy)**（可用**哈斯图 (Hasse Diagram)** 表示） |
| **经典例子 (Examples)** | 整数模 $m$ 同余 (`a ≡ b (mod m)`)、相等关系 (`=`) | 实数大小关系 (`≤`)、集合包含 (`⊆`)、任务依赖先后次序 |

### 5.3 函数与三大映射类型 (Functions: Injective, Surjective, Bijective)
**函数 (Function, $f: A \rightarrow B$)** 是一种特殊的二元关系，要求**定义域 (Domain, $A$)** 中的**每一个输入元素**在**陪域 (Codomain, $B$)** 中**有且仅有唯一的输出元素**与之对应。

```text
  [1. 单射 (Injective / One-to-One)]  [2. 满射 (Surjective / Onto)]    [3. 双射 (Bijective / 1-to-1 Corresp.)]
     A         B                          A         B                       A         B
    (1) ----> (a)                        (1) ----> (a)                     (1) ----> (a)
    (2) ----> (b)                        (2) ----> (b)                     (2) ----> (b)
              (c)  <-- B可有剩余         (3) ---/                          (3) ----> (c)
  (不同输入不撞车，唯一对应)             (B 中每个元素都被射中，无剩余)     (单射 + 满射 = 一一对应，存在反函数!)
```

* **单射 (Injective / One-to-One)**：不同的输入绝不会映射到相同的输出（$a_1 \neq a_2 \Rightarrow f(a_1) \neq f(a_2)$，即“无碰撞”）。
* **满射 (Surjective / Onto)**：**陪域 (Codomain)** $B$ 中的每一个元素都至少被 $A$ 中的某个元素射中（值域等于陪域）。
* **双射 (Bijective / One-to-One Correspondence)**：同时满足**单射**和**满射**（元素数量必相等 $\lvert A \rvert = \lvert B \rvert$）。**一个函数存在反函数 (Inverse Function, $f^{-1}$) 的充要条件是它为双射！**

> **APS 一句话总结 (Oral Takeaway)**：
> *"An Equivalence Relation is reflexive, symmetric, and transitive, partitioning a set into equivalence classes, whereas a Partial Order is reflexive, antisymmetric, and transitive, defining hierarchies like `≤`. For functions, Injective means no two inputs collide, Surjective means every output is covered, and Bijective means both—making the function invertible."*

---

## 6. 图论基础与树 (Graph Theory and Trees)

### 6.1 图的基本定义与握手定理 (Graph Basics & Handshaking Lemma)
* **图 (Graph)**：$G = (V, E)$ 由非空有限**顶点集 (Vertex Set, $V$)** 和**边集 (Edge Set, $E$)** 组成。
* **度数 (Degree, $\deg(v)$)**：在**无向图 (Undirected Graph)** 中，连接顶点 $v$ 的边数（**自环 (Self-Loop)** 算 2 度）；在**有向图 (Directed Graph)** 中分为**入度 (In-Degree)**（指向该点的边数）与**出度 (Out-Degree)**（从该点出发的边数）。
* **握手定理 (Handshaking Lemma —— 必考定理)**：在任何无向图中，由于每条边恰好贡献 2 个端点度数，所有顶点的度数之和恒等于边数的两倍：
  $$\sum_{v \in V} \deg(v) = 2\lvert E \rvert$$
  * **重要推论**：任何无向图中，**奇度顶点 (Odd-Degree Vertices)** 的数量**必然是偶数**！
* **常见特殊图 (Special Graphs)**：**简单图 (Simple Graph)**（无自环、无重边）、**连通图 (Connected Graph)**（任意两点间存在路径）、**完全图 ($K_n$, Complete Graph)**（每对不同顶点间都有一条边，边数为 $\frac{n(n-1)}{2}$）、**二分图 (Bipartite Graph)**（顶点可分入左右两组，所有边只跨越两组之间）。

### 6.2 欧拉路径 / 回路 vs. 哈密顿路径 / 回路 (`离散数学.docx` 核心)
源于著名的**哥尼斯堡七桥问题 (Seven Bridges of Königsberg)**：能否不重复地走遍每座桥（边）一次？

| 概念对比 (Comparison) | 欧拉路径 / 欧拉回路 (Euler Path / Circuit) | 哈密顿路径 / 哈密顿回路 (Hamiltonian Path / Circuit) |
| :--- | :--- | :--- |
| **遍历约束目标 (Constraint)** | 经过图中的**每一条边 (Every Edge)** 恰好一次 | 经过图中的**每一个顶点 (Every Vertex)** 恰好一次 |
| **充要判定条件 (Necessary & Sufficient Criterion)** | （假设图连通）<br>• **欧拉回路 (Euler Circuit，回到起点)** $\iff$ **所有顶点度数均为偶数**（0 个奇度顶点）<br>• **欧拉路径 (Euler Path，起终点不同)** $\iff$ 图中**恰好有 0 个或 2 个奇度顶点** | **目前尚无已知的多项式时间充要判定条件**（判定是否存在哈密顿回路是著名的 **NP 完全问题 (NP-Complete Problem)**） |

*(七桥问题图中 4 个陆地顶点的度数分别为 `3, 3, 3, 5`——有 **4 个奇度顶点**，既不是 0 也不是 2，因此欧拉证明**无解**！)*

### 6.3 树 (Tree) 的数学定义与核心性质 (**APS 绝对底线题**)
* **严格定义 (Formal Definition)**：**树 (Tree)** 是一个**连通且无环的无向图 (Connected Acyclic Undirected Graph)**。若一个无环无向图有多个连通分量，则称为**森林 (Forest)**。
* **四大等价刻画性质（给定 $n = \lvert V \rvert$ 个顶点的图 $T$，满足其一即全部满足）**：
  1. $T$ 连通且无环（**树**的原始定义）。
  2. $T$ 连通且边数恰好等于顶点数减一：**$\lvert E \rvert = \lvert V \rvert - 1$**。
  3. $T$ 无环且恰有 $\lvert V \rvert - 1$ 条边。
  4. $T$ 中任意两个不同顶点之间**存在且仅存在一条唯一简单路径 (Unique Simple Path)**（既连通又极小——删掉任意一条边就断开，加上任意一条边就成环）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"By the Handshaking Lemma, the sum of vertex degrees equals twice the number of edges, so odd-degree vertices always come in pairs. In a connected graph, an Euler circuit exists if and only if all vertices have even degrees, and a Tree is formally defined as a connected acyclic undirected graph—meaning it has `|V| - 1` edges and a unique simple path between any two vertices."*

---

## 7. 组合计数基础与考场纸面手推演练 (Combinatorics and Paper Walkthroughs)

### 7.1 基本计数原理、排列组合与鸽巢原理 (Counting, Permutations/Combinations & Pigeonhole)
* **乘法原理 (Product Rule)**（分步完成，每步方法数相乘） vs. **加法原理 (Sum Rule)**（分类完成，各类方法数相加）。
* **排列 (Permutation, $P(n, r)$)** vs. **组合 (Combination, $C(n, r)$)**：
  * **排列（有序，Order Matters）**：从 $n$ 个不同元素选 $r$ 个排成一列：$P(n, r) = \frac{n!}{(n - r)!}$。
  * **组合（无序，Order Irrelevant）**：从 $n$ 个不同元素选 $r$ 个组成子集：$C(n, r) = \binom{n}{r} = \frac{n!}{r!(n - r)!}$。
* **鸽巢原理 / 抽屉原理 (Pigeonhole Principle)**：如果把 $n + 1$ 只鸽子放入 $n$ 个鸽巢里，那么**至少有一个鸽巢里包含不少于 2 只鸽子**（广义：$N$ 个物品放入 $k$ 个盒中，至少一盒含 $\lceil N / k \rceil$ 个物品）。*直接解释了为什么**哈希冲突 (Hash Collision)** 不可避免，以及为什么无法用无损压缩算法压缩所有文件！*

### 7.2 考场纸面手推演练 A：真值表验证德摩根定律与蕴含等价
用 4 行**真值表 (Truth Table)** 证明 $\neg(P \wedge Q) \equiv \neg P \vee \neg Q$ 与 $P \rightarrow Q \equiv \neg P \vee Q$：

| $P$ | $Q$ | $P \wedge Q$ | $\neg(P \wedge Q)$ | $\neg P$ | $\neg Q$ | $\neg P \vee \neg Q$ | $P \rightarrow Q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $T$ | **$F$** | $F$ | $F$ | **$F$** | **$T$** |
| $T$ | $F$ | $F$ | **$T$** | $F$ | $T$ | **$T$** | **$F$** |
| $F$ | $T$ | $F$ | **$T$** | $T$ | $F$ | **$T$** | **$T$** |
| $F$ | $F$ | $F$ | **$T$** | $T$ | $T$ | **$T$** | **$T$** |

*(第 4 列与第 7 列完全一致 $\Rightarrow$ 德摩根定律成立；第 5 列 $\neg P$ 或第 2 列 $Q$ 与第 8 列 $P \rightarrow Q$ 完全一致 $\Rightarrow P \rightarrow Q \equiv \neg P \vee Q$。)*

### 7.3 考场纸面手推演练 B：容斥原理计算（`离散数学.docx` 实例）
> **例题**：某班选课统计：喜欢数学 ($A$) 10 人，喜欢语文 ($B$) 15 人，喜欢编程 ($C$) 21 人；同时喜欢数学与语文 4 人，数学与编程 5 人，语文与编程 6 人；三者都喜欢 2 人。至少喜欢一门的学生有多少人？
$$\lvert A \cup B \cup C \rvert = 10 + 15 + 21 - (4 + 5 + 6) + 2 = 46 - 15 + 2 = 33 \text{ (人)}$$

### 7.4 考场纸面手推演练 C：数学归纳法三步证明
> **例题**：用**数学归纳法 (Mathematical Induction)** 证明对所有正整数 $n \ge 1$，都有 $1 + 2 + \dots + n = \frac{n(n+1)}{2}$。
1. **奠基步 (Base Case, $n=1$)**：左边 $= 1$，右边 $= \frac{1(1+1)}{2} = 1$，等式成立。
2. **归纳假设 (Inductive Hypothesis)**：假设当 $n = k$ ($k \ge 1$) 时成立，即 $1 + 2 + \dots + k = \frac{k(k+1)}{2}$。
3. **归纳递推 (Inductive Step, $n=k+1$)**：
   $$(1 + 2 + \dots + k) + (k+1) = \frac{k(k+1)}{2} + (k+1) = (k+1)\left(\frac{k}{2} + 1\right) = \frac{(k+1)(k+2)}{2}$$
   形式与 $n = k+1$ 时完全吻合，证毕！

### 7.5 考场纸面手推演练 D：4 顶点图的欧拉性及树判定
```text
  [图 G1: 正方形 4 顶点环]         [图 G2: 去掉一条底边]
     A --- B                          A --- B
     |     |                          |     |
     D --- C                          D     C
  度数全为 2 (0个奇度点)              deg(A)=2, deg(B)=2, deg(D)=1, deg(C)=1 (2个奇度点)
  -> 存在欧拉回路，有环非树           -> 仅存在欧拉路径 (D->A->B->C)，连通无环且 |E|=3=|V|-1 -> 是树!
```

---

## 8. 物联网与计算机专业课程联动地图 (CS & IoT Engineering Cross-Course Links)

把大一这门《离散数学》与你大二、大三的高分核心课串联起来，会极大打消考官对“60 分”的疑虑：

| 离散数学分支 (Discrete Math Topic) | 关联成绩单课程 (Linked Transcript Course) | 具体技术映射 (Technical Connection) |
| :--- | :--- | :--- |
| **布尔逻辑与德摩根定律 (Boolean Logic & De Morgan's Laws)** | 《电路与电子技术》《嵌入式 C 语言》 | 数字电路中的 **AND / OR / NOT / XOR 逻辑门 (Logic Gates)** 与**卡诺图 (Karnaugh Map)** 化简；C 语言 `!(a && b)` 等价化简为 $\neg a \lor \neg b$ 与**位运算掩码 (Bitwise Mask)** |
| **图论与树 (Graph Theory & Trees)** | 《数据结构与算法》《物联网通信技术》 | **BST / AVL 树**与 **BFS / DFS / Dijkstra / MST** 算法；**ZigBee 通信的星型 (Star)、树型 (Tree) 与网状 (Mesh) 网络拓扑 (Network Topology)** |
| **数学归纳法 (Mathematical Induction)** | 《数据结构与算法》 | **递归算法 (Recursion)** 的正确性证明：**终止条件 (Base Case)** 对应归纳奠基，**递归步骤 (Recursive Step)** 对应归纳递推 |
| **集合论与笛卡尔积 (Sets & Cartesian Product)** | 《数据库系统概论》 | 关系数据库的表本质是集合；`SQL UNION` 是**并集 (Union)**、`INTERSECT` 是**交集 (Intersection)**、`JOIN` 建立在**笛卡尔积 (Cartesian Product) + 选择条件 (Selection)** 之上 |
| **鸽巢原理 (Pigeonhole Principle)** | 《数据结构与算法》 | 严格解释了为什么有限**桶 (Buckets)** 映射无限**键 (Keys)** 时**哈希冲突 (Hash Collision)** 必然存在 |
| **有限状态机与形式语言 (FSM & Formal Languages)** | 《编译技术》《物联网通信》 | **正则表达式 (Regex)** 与 **NFA / DFA 自动机 (Finite Automata)** 驱动编译器**词法分析 (Lexical Analysis)**；通信**协议状态机 (Protocol State Machine)** |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Discrete Mathematics directly underpins all my core CS and IoT courses: Boolean logic and De Morgan's laws map to digital logic gates and C bitwise masks, Set Theory and Cartesian Products form the basis of SQL relational algebra, Pigeonhole Principle explains hash collisions, and Graph Theory models ZigBee Star/Tree/Mesh topologies and routing algorithms."*

---

## 9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)

| 高频问题 (Examiner's Question) | 考场核心回答思路 (Key Answer in English) |
| :--- | :--- |
| **1. Discrete vs. Continuous Mathematics?** | *"Continuous math like calculus studies smooth real-valued functions using limits and derivatives. Discrete math studies separate, countable structures—such as logic, sets, relations, graphs, and integers—which match how digital computers operate."* |
| **2. When is Implication (`P -> Q`) false?** | *"An implication `P -> Q` is only false when the hypothesis `P` is true and the conclusion `Q` is false. Whenever `P` is false, `P -> Q` is vacuously true. It is logically equivalent to `~P OR Q`."* |
| **3. State De Morgan's Laws.** | *"De Morgan's Laws state that the negation of a conjunction is the disjunction of the negations (`~(P AND Q) = ~P OR ~Q`), and the negation of a disjunction is the conjunction of the negations (`~(P OR Q) = ~P AND ~Q`)."* |
| **4. What is the Contrapositive of `P -> Q`?** | *"The contrapositive is `~Q -> ~P`, which is always logically equivalent to `P -> Q`. In contrast, the converse `Q -> P` and inverse `~P -> ~Q` are not necessarily equivalent to the original implication."* |
| **5. How do you negate Quantifiers (`∀` and `∃`)?** | *"Negating a Universal statement `∀x P(x)` becomes an Existential statement `∃x ~P(x)` (finding one counterexample). Negating `∃x P(x)` becomes `∀x ~P(x)`."* |
| **6. What is a Power Set and a Cartesian Product?** | *"The Power Set $\mathcal{P}(A)$ is the set of all subsets of $A$; if $\lvert A \rvert = n$, then $\lvert \mathcal{P}(A) \rvert = 2^n$. The Cartesian Product $A \times B$ is the set of all ordered pairs $(a, b)$ where $a \in A$ and $b \in B$, which forms the foundation of relational database tables."* |
| **7. Explain the Inclusion-Exclusion Principle.** | *"To find the size of the union of overlapping sets without double counting, we add individual sizes and subtract their overlaps—for two sets, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$."* |
| **8. Equivalence Relation vs. Partial Order?** | *"Both are reflexive and transitive. An Equivalence Relation is also symmetric (like `=`), partitioning a set into equivalence classes; a Partial Order is antisymmetric instead (like `≤` or `⊆`), establishing an ordering hierarchy."* |
| **9. Explain Injective, Surjective, and Bijective functions.** | *"Injective (one-to-one) means distinct inputs map to distinct outputs. Surjective (onto) means every element in the codomain is mapped to by at least one input. Bijective means both, establishing a one-to-one correspondence so the function is invertible."* |
| **10. Handshaking Lemma & Euler Circuit condition?** | *"The Handshaking Lemma says the sum of all vertex degrees equals $2\lvert E \rvert$, so there is always an even number of odd-degree vertices. A connected graph has an Euler circuit (visiting every edge once and returning to start) if and only if every vertex has an even degree."* |
| **11. What is the formal definition of a Tree?** | *"A Tree is a connected acyclic undirected graph. Any tree with `n` vertices has exactly `n - 1` edges, and there is a unique simple path between every pair of vertices."* |
| **12. Explain the Pigeonhole Principle and a CS application.** | *"If you put `n + 1` pigeons into `n` holes, at least one hole must contain at least two pigeons. In Computer Science, this proves why Hash Collisions are unavoidable when mapping an infinite key space into a finite array of buckets."* |

### 60 分坦诚应对与超纲挡回话术 (Low-Score Framing & Scope Boundary Deflection)
针对成绩单上 freshman 阶段 **`60 分`** 的记录：**绝不能说** *"I got 60 so I forgot everything"*；而要干脆答出底线概念，证明自己在后续高阶课程（数据结构 75、机器学习 82、编译 76、物联网通信 81）中把离散数学真正用起来了。若遇超纲证明（如**抽象代数群环域 (Groups/Rings/Fields)**、**库拉托夫斯基平面图定理 (Kuratowski's Theorem)** 或 **NP 完全归约**），使用以下话术挡回：

> *"A connected graph is planar if it can be drawn without edge crossings, and groups/rings formalize algebraic structures under binary operations. In my first-year 3-credit `Discrete Mathematics` course, we focused on propositional and predicate logic, set operations, relations, combinatorics, and basic graph/tree properties—and I later reinforced and applied these foundations directly in `Data Structures`, `Compilation Techniques`, and `IoT Communication`—rather than proving abstract algebra isomorphism theorems or Kuratowski's planarity theorem."*
