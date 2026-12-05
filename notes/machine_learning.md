# 机器学习 (Machine Learning) —— APS 核心复习笔记

> **APS 备考指导 (Exam Strategy)**：
> * **课程定位 (Course Context)**：对应成绩单 (`Score-EN.pdf`) 上的《基于 Python 的机器学习 (Python-Based Machine Learning)》（Spring 2026，2.0 学分 (Credits)，成绩 82 分——**最新学期高分专业课 (Latest-Semester High-Score Core Course)**，APS 审核官 (Examiner) 高频抽查）。
> * **考核重点 (Key Focus Areas)**：针对**物联网工程 (IoT Engineering)** 专业，审核官通常不要求手推复杂的**对偶优化 (Dual Optimization)** 或**隐马尔可夫模型 (Hidden Markov Model, HMM)** **矩阵证明 (Matrix Proof)**，而是重点考察以下 **5 件事**：
>   1. 清晰区分**监督学习 (Supervised Learning)**（**回归 (Regression)** 与**分类 (Classification)**）与**无监督学习 (Unsupervised Learning)**（**聚类 (Clustering)** 与**降维 (Dimensionality Reduction)**）。
>   2. 讲清**机器学习流水线 (Machine Learning Pipeline)**：为什么要划分**训练集 (Training Set)**、**验证集 (Validation Set)** 与**测试集 (Test Set)**？什么是**过拟合 (Overfitting)**、**欠拟合 (Underfitting)**、**特征缩放 (Feature Scaling)** 与**数据泄露 (Data Leakage)**？如何用**混淆矩阵 (Confusion Matrix)** 计算**精确率 (Precision)**、**召回率 (Recall)** 与 **F1 分数 (F1-Score)**？
>   3. 流畅口述并能在纸上画出核心监督算法原理：**线性回归 (Linear Regression)**（**均方误差 (Mean Squared Error, MSE)** + **梯度下降 (Gradient Descent, GD)**）、**逻辑回归 (Logistic Regression)**、**K 近邻 (K-Nearest Neighbors, KNN)**、**朴素贝叶斯 (Naive Bayes)** 与**支持向量机 (Support Vector Machine, SVM)**（**超平面 (Hyperplane)**、**最大间隔 (Maximum Margin)**、**支持向量 (Support Vectors)**、**核技巧 (Kernel Trick)**）。
>   4. 流畅口述**K-均值聚类 (K-Means Clustering)** 的**四步迭代流程 (4-Step Iterative Process)**，并一针见血区分 **KNN vs. K-Means**。
>   5. 展示如何用 **Python** 与 **`scikit-learn`** 库完成端到端建模，并将**机器学习 (ML)** 与**物联网工程 (IoT Engineering)**（如**传感器异常检测 (Sensor Anomaly Detection)**、**预测性维护 (Predictive Maintenance)** 及**边缘智能 (Edge AI / TinyML)**）自然结合。
> * **可合理挡回的深水区 (Out-of-Scope Deep Topics)**：**支持向量机 (SVM)** **拉格朗日对偶问题 (Lagrangian Dual Problem)** 与 **KKT 条件 (Karush-Kuhn-Tucker Conditions)** 黑板推导、**期望最大化算法 (Expectation-Maximization Algorithm, EM)** 与**隐马尔可夫模型 (HMM)** **前向-后向算法 (Forward-Backward Algorithm)** 复杂推导、**深度神经网络 (Deep Neural Network, DNN)** **反向传播 (Backpropagation)** **矩阵求导 (Matrix Calculus)** 展开。

---

## 目录 (Quick Navigation)
1. [1. 机器学习基础概述与学习范式 (Introduction and Learning Paradigms)](#1-机器学习基础概述与学习范式-introduction-and-learning-paradigms)
2. [2. 标准机器学习流水线与数据预处理 (ML Pipeline and Data Preprocessing)](#2-标准机器学习流水线与数据预处理-ml-pipeline-and-data-preprocessing)
3. [3. 过拟合、欠拟合与模型评估体系 (Overfitting, Regularization and Model Evaluation)](#3-过拟合欠拟合与模型评估体系-overfitting-regularization-and-model-evaluation)
4. [4. 监督学习（一）：回归模型与梯度下降优化 (Regression Models and Gradient Descent)](#4-监督学习一回归模型与梯度下降优化-regression-models-and-gradient-descent)
5. [5. 监督学习（二）：经典分类算法 (Core Classification Algorithms)](#5-监督学习二经典分类算法-core-classification-algorithms)
6. [6. 无监督学习：K-均值聚类与降维 (Unsupervised Learning: K-Means and PCA)](#6-无监督学习k-均值聚类与降维-unsupervised-learning-k-means-and-pca)
7. [7. Python (Scikit-Learn) 实战代码与考场纸面演练 (Python Implementation and Paper Walkthroughs)](#7-python-scikit-learn-实战代码与考场纸面演练-python-implementation-and-paper-walkthroughs)
8. [8. 物联网专业结合与跨学科知识联动 (IoT Engineering Context and Cross-Course Links)](#8-物联网专业结合与跨学科知识联动-iot-engineering-context-and-cross-course-links)
9. [9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)](#9-aps-考场高频英文问答速查表-oral-qa-cheat-sheet)

---

## 1. 机器学习基础概述与学习范式 (Introduction and Learning Paradigms)

### 1.1 什么是机器学习 (Machine Learning)？
**机器学习 (Machine Learning, ML)** 是**人工智能 (Artificial Intelligence, AI)** 的核心分支，研究如何让计算机系统在不被显式编写每条逻辑规则的情况下，从历史**经验数据 (Empirical Data)** 中自动学习**统计规律 (Statistical Patterns)**，并构建可对未知新数据做出**预测 (Prediction)** 或**决策 (Decision-Making)** 的**数学模型 (Mathematical Model)**。

| 对比维度 (Dimension) | 传统编程 (Traditional Programming) | 机器学习 (Machine Learning) |
| :--- | :--- | :--- |
| **输入内容 (Inputs)** | **数据 (Data)** + 人工编写的**显式规则 (Explicit Rules)** | **历史数据 (Historical Data)** + 对应的**预期输出/标签 (Expected Output / Labels)** |
| **输出结果 (Output)** | **运行结果 (Answers / Output)** | 学得的**模型/规则 (Learned Model / Rules)** |
| **核心工作流 (Workflow)** | 程序员人工分析场景并手写 `if-else` 逻辑 | **算法 (Algorithm)** 最小化**损失函数 (Loss Function)** 自动拟合规则 |
| **适用场景 (Use Cases)** | 规则明确且固定的任务（如计算税率、串口协议解析） | 规则复杂难以穷举的任务（如**垃圾邮件检测 (Spam Detection)**、**图像识别 (Image Recognition)**、**传感器故障预测 (Sensor Fault Prediction)**） |

#### 必备基础词汇表 (Essential ML Vocabulary)
* **样本 / 实例 (Sample / Instance)**：**数据集 (Dataset)** 中的一条完整记录（表格中的一行），如一条**传感器采样记录 (Sensor Reading Record)**。
* **特征 (Feature)**：描述**样本属性 (Sample Attribute)** 的**输入变量 (Input Variable)**（表格中的一列），如温度、湿度、振动频率。多维特征组合构成**特征向量 (Feature Vector)** $\mathbf{x} = [x_1, x_2, \dots, x_d]^T$。
* **标签 / 目标值 (Label / Target)**：模型试图预测的**输出变量 (Output Variable)** $y$（仅在**监督学习 (Supervised Learning)** 中存在）。
* **模型 (Model)**：从输入**特征空间 (Feature Space)** 映射到输出**目标空间 (Target Space)** 的**数学函数 (Mathematical Function)** $\hat{y} = f(\mathbf{x})$。
* **参数 (Parameter)** vs. **超参数 (Hyperparameter)**（**APS 高频区分**）：
  * **参数 (Parameter)**：模型在**训练过程 (Training Process)** 中从数据里**自动学出**的**内部变量 (Internal Variable)**（如**线性回归 (Linear Regression)** 的**权重 (Weight)** $w$ 和**偏置 (Bias)** $b$）。
  * **超参数 (Hyperparameter)**：训练开始前由工程师**手动预先设定**的配置参数，用于控制学习过程或**模型结构 (Model Architecture)**（如**学习率 (Learning Rate)** $\alpha$、**K 近邻 (KNN)** 的**近邻数 (Number of Neighbors)** $K$、**K-均值聚类 (K-Means)** 的**簇数 (Number of Clusters)** $K$、**正则化强度 (Regularization Strength)** $\lambda$）。

### 1.2 三大核心学习范式 (Three Main Learning Paradigms)

| 学习范式 (Learning Paradigm) | 数据形态 (Data Format) | 核心目标 (Core Objective) | 典型任务与代表算法 (Tasks & Representative Algorithms) |
| :--- | :--- | :--- | :--- |
| **监督学习 (Supervised Learning)** | **带标签数据 (Labeled Data)** $(x_i, y_i)$ | 学习输入 $X$ 到**输出标签 (Output Label)** $Y$ 的**映射关系 (Mapping)** | • **回归 (Regression)**（预测**连续数值 (Continuous Value)**）：**线性回归 (Linear Regression)**<br>• **分类 (Classification)**（预测**离散类别 (Discrete Category)**）：**逻辑回归 (Logistic Regression)**、**K 近邻 (KNN)**、**朴素贝叶斯 (Naive Bayes)**、**支持向量机 (SVM)**、**决策树 (Decision Tree)** |
| **无监督学习 (Unsupervised Learning)** | **无标签数据 (Unlabeled Data)** $(x_i)$ | 发现数据内部隐藏的**结构 (Structure)** 与**分布模式 (Distribution Pattern)** | • **聚类 (Clustering)**（将相似样本分组）：**K-均值聚类 (K-Means Clustering)**<br>• **降维 (Dimensionality Reduction)**（压缩**高维特征 (High-Dimensional Features)**）：**主成分分析 (Principal Component Analysis, PCA)** |
| **强化学习 (Reinforcement Learning, RL)** | 无静态标签，通过**环境交互 (Environment Interaction)** 获取反馈 | **智能体 (Agent)** 在**环境 (Environment)** 中选择**动作 (Action)**，最大化长期累积**奖励 (Reward)** | 机械臂控制、自动驾驶策略、**路径规划 (Path Planning)**（**Q-学习 (Q-Learning)**） |

### 1.3 生成式模型 (Generative Model) vs. 判别式模型 (Discriminative Model)
课程导论与**概率模型 (Probabilistic Model)** 常区分以下两类**建模思路 (Modeling Paradigms)**：

| 对比维度 (Dimension) | 生成式模型 (Generative Model) | 判别式模型 (Discriminative Model) |
| :--- | :--- | :--- |
| **学习目标 (Learning Target)** | 估计输入与输出的**联合概率分布 (Joint Probability Distribution)** $P(X, Y)$，再通过**贝叶斯定理 (Bayes' Theorem)** 计算**后验概率 (Posterior Probability)** $P(Y \mid X)$ | 直接学习**条件概率分布 (Conditional Probability Distribution)** $P(Y \mid X)$ 或直接学习类别之间的**决策边界 (Decision Boundary)** |
| **典型代表 (Examples)** | **朴素贝叶斯 (Naive Bayes)**、**隐马尔可夫模型 (Hidden Markov Model, HMM)** | **逻辑回归 (Logistic Regression)**、**支持向量机 (SVM)**、**K 近邻 (KNN)**、**决策树 (Decision Tree)** |
| **核心优势 (Advantages)** | 可刻画同类数据内部差异，还能**生成新样本 (Generate New Samples)**，对**小样本 (Small Sample Size)** 或**缺失数据 (Missing Data)** 较友好 | 直接瞄准**分类边界 (Decision Boundary)**，通常**分类准确率 (Classification Accuracy)** 更高，所需样本与计算假设更少 |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Machine learning trains models from historical data rather than hard-coding rules. It mainly divides into supervised learning, which uses labeled data for regression and classification, and unsupervised learning, which finds hidden patterns like clusters in unlabeled data."*

---

## 2. 标准机器学习流水线与数据预处理 (ML Pipeline and Data Preprocessing)

### 2.1 端到端机器学习流水线框图 (End-to-End ML Pipeline Diagram)
在工程实践中，训练模型只占很小一部分，完整的**机器学习流水线 (Machine Learning Pipeline)** 必须遵循严格先后顺序：

```text
  [原始数据采集 (Raw Data Collection)]  <-- 传感器日志 / CSV / 数据库 (Database)
                   |
                   v
  [1. 数据清洗 (Data Cleaning)]          --> 缺失值填充 (Imputation)、去重 (Deduplication)、异常值处理 (Outliers)
                   |
                   v
  [2. 特征工程 (Feature Engineering)]    --> 特征提取 (Extraction)、类别编码 (Encoding)、特征缩放 (Feature Scaling)
                   |
                   v
  [3. 数据集划分 (Dataset Split)]        --> 训练集 (Training Set) / 验证集 (Validation Set) / 测试集 (Test Set)
                   |                         (* 严格隔离测试集，防止数据泄露 (Data Leakage) *)
                   v
  [4. 模型训练 (Model Training)]         --> 用训练集优化模型参数 (Parameters)，如梯度下降 (Gradient Descent)
                   |
                   v
  [5. 评估与调参 (Evaluation & Tuning)]  --> 用验证集/交叉验证 (Cross-Validation) 调超参数 (Hyperparameters)
                   |
                   v
  [6. 最终测试与部署 (Testing & Deployment)] --> 测试集评估泛化能力 (Generalization)，导出推理服务 (Inference)
```

### 2.2 数据清洗与特征工程 (Data Cleaning and Feature Engineering)
垃圾数据进，垃圾结果出（**Garbage In, Garbage Out**）。**数据预处理 (Data Preprocessing)** 常见步骤衔接了《数据可视化与智能分析》中的 `Pandas` 流程：
1. **缺失值处理 (Missing Value Handling)**：当缺失极少时可直接**删除样本 (Drop Rows)**；更常见的是用**训练集 (Training Set)** 的**均值 (Mean)**、**中位数 (Median)**（抗**异常值 (Outlier)** 更好）或**众数 (Mode)** 进行**填充 (Imputation)**。
2. **去重与异常值处理 (Deduplication & Outlier Handling)**：剔除重复采集记录，并利用**箱线图四分位距 (Interquartile Range, IQR)** 或 **Z-分数 (Z-Score)** 识别传感器毛刺等极端**异常点 (Outliers)**。
3. **类别特征编码 (Categorical Feature Encoding)**：绝大多数机器学习算法只能接收**数值型输入 (Numerical Input)**，必须将**文本类别 (Categorical Text)** 转为数字：
   * **标签编码 (Label Encoding)**：把类别映射为整数 `0, 1, 2...`（如 `Low -> 0, Medium -> 1, High -> 2`）。仅适合**有序类别 (Ordinal Categories)**，若用于**无序类别 (Nominal Categories)** 会误导模型以为“类别 2 比类别 0 大”。
   * **独热编码 (One-Hot Encoding)**：为每个无序类别新建一个**二进制虚拟列 (Binary Dummy Column)**（如 `Red -> [1,0,0]`, `Blue -> [0,1,0]`），彻底消除虚假的数值大小顺序关系。

### 2.3 特征缩放 (Feature Scaling)：归一化 vs. 标准化
* **为什么必须做特征缩放 (Why Feature Scaling Matters)?**
  * 假设特征 $x_1$ 是“设备工作电压（$0 \sim 5\text{ V}$）”，特征 $x_2$ 是“设备累计运行小时数（$0 \sim 10000\text{ h}$）”。
  * 对于依赖**距离度量 (Distance Metric)** 的算法（**K 近邻 (KNN)**、**K-均值聚类 (K-Means)**、**支持向量机 (SVM)**），**数值范围 (Scale / Range)** 大的 $x_2$ 会完全主导**欧氏距离 (Euclidean Distance)** 计算，导致电压特征被忽略。
  * 对于依赖**梯度下降 (Gradient Descent)** 的算法（**线性回归 (Linear Regression)**、**逻辑回归 (Logistic Regression)**），尺度悬殊会让**损失曲面 (Loss Surface)** 呈现狭长椭圆，导致梯度曲折**震荡 (Oscillation)**、**收敛 (Convergence)** 极慢。

| 缩放方法 (Scaling Method) | 数学公式 (Formula) | 输出范围与特性 (Range & Properties) | 适用场景与局限 (Use Cases & Limitations) |
| :--- | :--- | :--- | :--- |
| **归一化 / 最小-最大缩放 (Normalization / Min-Max Scaling)** | $$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$ | **线性映射 (Linear Mapping)** 到固定区间 $[0, 1]$ | 需要严格**有界输入 (Bounded Input)** 时（如**图像像素 (Image Pixels)**、传感器固定量程）；缺点是**对极端异常值 (Outliers) 非常敏感** |
| **标准化 / Z-分数缩放 (Standardization / Z-Score Scaling)** | $$x' = \frac{x - \mu}{\sigma}$$ | 变换后**均值 (Mean)** $\mu'=0$，**标准差 (Standard Deviation)** $\sigma'=1$ | **机器学习默认首选**；对异常值容忍度更高，非常适合 **SVM**、**逻辑回归 (Logistic Regression)** 与 **主成分分析 (PCA)** |

### 2.4 数据集划分、交叉验证与数据泄露 (Dataset Split, Cross-Validation and Data Leakage)
1. **三集划分 (Train / Validation / Test Split)**：
   * **训练集 (Training Set)**（约 60%~80%）：用于**拟合 (Fit)** 模型内部**参数 (Parameters)**（如权重 $w$）。
   * **验证集 (Validation Set)**（约 10%~20%）：用于在多个**候选模型 (Candidate Models)** 之间对比选型，并调节**超参数 (Hyperparameters)**（如挑选最优的 $K$ 或 $\lambda$）。
   * **测试集 (Test Set)**（约 10%~20%）：模拟完全未知的真实未来数据，仅在所有训练与调参**全部完成后使用一次**，给出模型**泛化能力 (Generalization Ability)** 的**无偏估计 (Unbiased Estimate)**。
2. **K 折交叉验证 (K-Fold Cross-Validation)**：
   * 当样本总量有限时，将训练集均分为 $K$ 份（常见 $K=5$ 或 $10$）。每次取其中 1 份作**验证折 (Validation Fold)**，其余 $K-1$ 份作**训练折 (Training Folds)**，循环 $K$ 次并取**评估指标 (Evaluation Metric)** 的平均值。这样既让每个样本都参与过训练和验证，又能降低单次随机划分带来的评估**方差 (Variance)**。
3. **数据泄露 (Data Leakage) —— APS 极高频工程避坑题**：
   * **定义**：**测试集 (Test Set)**（或未来标签）中的**统计信息 (Statistics)** 提前“偷跑”进了训练流程，导致**离线评估分数虚高 (Inflated Offline Score)**，但在真实上线后性能大幅滑坡。
   * **经典错误示范**：先对整个**数据集 (Dataset)** 做**标准化 (Standardization)**（用到了全集均值 $\mu$ 和标准差 $\sigma$），然后再划分**训练集 (Training Set)** 和**测试集 (Test Set)**！
   * **正确工程规范**：**必须先划分训练集与测试集**；仅在**训练集 (Training Set)** 上拟合**缩放器 (Scaler)**（`scaler.fit_transform(X_train)`），再用训练集学到的同一套 $\mu_{\text{train}}$ 和 $\sigma_{\text{train}}$ 去变换测试集（`scaler.transform(X_test)`）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"Before training, we clean missing values, encode categories, and apply feature scaling so large-scale features do not dominate distance or gradient calculations. Crucially, we split the data first and fit the scaler only on the training set to prevent data leakage."*

---

## 3. 过拟合、欠拟合与模型评估体系 (Overfitting, Regularization and Model Evaluation)

### 3.1 泛化能力、欠拟合与过拟合 (Generalization, Underfitting and Overfitting)
机器学习的核心追求不是在**训练集 (Training Set)** 上拿 100 分，而是拥有优秀的**泛化能力 (Generalization Ability)**——在从未见过的**测试集 (Test Set)** 上也能做出准确预测。

```text
  y ^                      y ^                      y ^
    |      *                 |      *   . .           |      *   /\
    |    *   *    /          |    *   .*   *          |    *   */  \  *
    |  *       * /  *        |  *  . *       *        |  *  /\ *    \/ *
    | *         / *          | * .              *     | *  /  \         \
    +-----------/----> x     +-------------------> x  +-------------------> x
     欠拟合 (Underfitting)      良好拟合 (Good Fit)      过拟合 (Overfitting)
     高偏差 (High Bias)      偏差与方差平衡 (Balanced)    高方差 (High Variance)
```

| 现象类型 (Phenomenon) | 训练集表现 (Training Error) | 测试集表现 (Test Error) | 统计本质 (Statistical Cause) | 常见原因与解决方向 (Causes & Remedies) |
| :--- | :--- | :--- | :--- | :--- |
| **欠拟合 (Underfitting)** | **高误差 (High Error)** | **高误差 (High Error)** | **高偏差 (High Bias)** | 模型太简单，未能捕捉数据真实规律。解决：增加**模型复杂度 (Model Complexity)**、增加有效**特征 (Features)**、减小**正则化强度 (Regularization)**、增加**训练轮数 (Epochs / Iterations)** |
| **良好拟合 (Good Fit)** | **低误差 (Low Error)** | **低误差 (Low Error)** | **偏差-方差权衡 (Bias-Variance Trade-off)** 达最优 | **模型复杂度 (Model Complexity)** 刚好匹配数据潜在规律，在未知数据上表现最佳 |
| **过拟合 (Overfitting)** | **极低误差 (Very Low Error)** | **高误差 (High Error)** | **高方差 (High Variance)** | **模型容量 (Model Capacity)** 过大，把训练集中的随机**噪声 (Noise)** 也死记硬背了下来，导致**泛化能力 (Generalization)** 极差 |

#### 缓解过拟合的 5 大工程方法 (Five Ways to Prevent Overfitting)
1. **获取更多训练数据 (Collect More Training Data)**：最根本的方法，稀释随机**噪声 (Noise)** 的影响。
2. **降低模型复杂度 (Reduce Model Complexity)**：如限制**决策树最大深度 (Max Depth)**、降低**多项式阶数 (Polynomial Degree)**、增大 **KNN** 的 $K$ 值。
3. **特征选择 (Feature Selection) / 降维 (Dimensionality Reduction)**：剔除冗余或无关特征，避免模型在无意义特征上拟合噪声。
4. **正则化 (Regularization)**：在**损失函数 (Loss Function)** 中加入**惩罚项 (Penalty Term)** 限制**权重 (Weights)** 过大。
5. **交叉验证 (Cross-Validation) 与早停 (Early Stopping)**：利用**验证集 (Validation Set)** 监控**泛化误差 (Generalization Error)**，在测试性能开始恶化前停止训练或优选**超参数 (Hyperparameters)**。

### 3.2 正则化 (Regularization)：L1 vs. L2
**正则化 (Regularization)** 的核心思想是**奥卡姆剃刀原则 (Occam's Razor)**——在尽量拟合好数据的同时，惩罚过大的模型**权重 (Weights)**，强迫模型保持简单平滑。形式上是在原始**经验损失 (Empirical Loss)** 后加上一项**正则化惩罚项 (Regularization Penalty)**：
$$J(\mathbf{w}) = \text{Loss}(y, \hat{y}) + \lambda \cdot \Omega(\mathbf{w})$$
其中 $\lambda \ge 0$ 为**正则化系数 (Regularization Parameter)**，$\lambda$ 越大，对大权重的惩罚越严厉。

| 正则化类型 (Type) | 惩罚项公式 (Penalty Term) | 几何与优化特性 (Properties) | 核心作用与别名 (Effect & Alias) |
| :--- | :--- | :--- | :--- |
| **L1 正则化 (L1 Regularization)** | $\lambda \sum_{j=1}^{d} \lvert w_j \rvert$ | 在**坐标轴 (Coordinate Axis)** 顶点不可导，优化解容易落在坐标轴上 | 倾向于让不重要特征的权重精确变成 **0**，产生**稀疏模型 (Sparse Model)**，自带**特征选择 (Feature Selection)** 功能；在线性回归中称为 **Lasso 回归 (Lasso Regression)** |
| **L2 正则化 (L2 Regularization)** | $\lambda \sum_{j=1}^{d} w_j^2$ | 处处光滑可导，均匀缩小所有权重接近 0（但通常不为精确的 0） | 防止少数特征权重过大主导模型、降低对单特征**噪声 (Noise)** 的敏感度、数值求解稳定；在线性回归中称为 **岭回归 (Ridge Regression)** |

### 3.3 回归任务评估指标 (Regression Evaluation Metrics)

| 指标名称 (Metric) | 公式 (Formula) | 特点与解释 (Characteristics & Interpretation) |
| :--- | :--- | :--- |
| **均方误差 (Mean Squared Error, MSE)** | $$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$ | 处处可导，非常适合做训练的**损失函数 (Loss Function)**；因包含平方项，会**放大较大误差和异常值 (Outliers)** 的惩罚；单位是原目标值的平方 |
| **均方根误差 (Root Mean Squared Error, RMSE)** | $$\text{RMSE} = \sqrt{\text{MSE}}$$ | 将误差拉回与原目标值**相同的物理量纲 (Same Unit)**（如摄氏度 $^\circ\text{C}$），工程汇报最直观 |
| **平均绝对误差 (Mean Absolute Error, MAE)** | $$\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert$$ | 直接取绝对值平均，对**异常值 (Outliers)** 更**鲁棒 (Robust)**，但在零点处不可导 |
| **决定系数 ($R^2$, Coefficient of Determination)** | $$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$$ | 衡量模型比“永远猜平均值 $\bar{y}$”好了多少。$R^2=1$ 表示**完美拟合 (Perfect Fit)**，$R^2=0$ 表示和瞎猜均值一样差 |

### 3.4 分类任务评估指标 (Classification Evaluation Metrics —— APS 高频考点)
在分类任务中，仅看**准确率 (Accuracy)** 往往会掉进陷阱，必须理解基于**混淆矩阵 (Confusion Matrix)** 的精细指标：

```text
                              预测类别 (Predicted Class)
                         正类 (Positive, 1)    负类 (Negative, 0)
                    +------------------------+------------------------+
  真实正类 (Actual 1) | TP (真正例 True Pos)    | FN (假负例 False Neg)   | <-- 漏报 (Missed Alarm)
                    +------------------------+------------------------+
  真实负类 (Actual 0) | FP (假正例 False Pos)   | TN (真负例 True Neg)    | <-- 误报 (False Alarm)
                    +------------------------+------------------------+
```

* **准确率 (Accuracy)**：
  $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
  * **APS 经典陷阱 —— 类别不平衡 (Class Imbalance)**：假设工业传感器监测中有 99 个正常样本和 1 个故障样本，一个只会无脑预测“全部正常”的废模型也能拿到 **99% 的准确率 (Accuracy)**，但它漏掉了全部故障 ($TP=0$)，在工业现场毫无价值！
* **精确率 / 查准率 (Precision)**：在所有**预测为正类**的样本中，真正是正类的比例（“宁缺毋滥”，控制**误报 (False Positive, FP)**）：
  $$\text{Precision} = \frac{TP}{TP + FP}$$
  * *典型场景*：**垃圾邮件检测 (Spam Detection)** —— 不能把重要正常邮件误判进垃圾箱，需要高**精确率 (Precision)**。
* **召回率 / 查全率 (Recall / Sensitivity)**：在所有**真实为正类**的样本中，被模型成功找出来的比例（“宁可错杀，不可放过”，控制**漏报 (False Negative, FN)**）：
  $$\text{Recall} = \frac{TP}{TP + FN}$$
  * *典型场景*：**工业设备故障报警 (Fault Alarm)**、**癌症筛查 (Medical Diagnosis)** —— 漏掉一个真故障或重症后果极其严重，需要高**召回率 (Recall)**。
* **F1 分数 (F1-Score)**：**精确率 (Precision)** 与**召回率 (Recall)** 存在天然权衡（提高**分类阈值 (Threshold)** 通常升高精确率但降低召回率）。**F1 分数 (F1-Score)** 是两者的**调和平均数 (Harmonic Mean)**，只有当两者都高时 F1 才高：
  $$F_1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
* **ROC 曲线与 AUC (ROC Curve & Area Under the Curve)**：
  * **受试者工作特征曲线 (Receiver Operating Characteristic Curve, ROC Curve)**：在不同**概率阈值 (Probability Threshold)** 下，以**假正率 (False Positive Rate, FPR)** $= \frac{FP}{FP + TN}$ 为横轴、**真正率 (True Positive Rate, TPR / Recall)** $= \frac{TP}{TP + FN}$ 为纵轴绘制的曲线。
  * **曲线下面积 (Area Under the Curve, AUC)**：综合衡量模型排序与区分能力，不受单一阈值和类别不平衡影响。$\text{AUC} = 1.0$ 代表完美分类器，$\text{AUC} = 0.5$ 等价于**随机猜测 (Random Guessing)**。

> **APS 一句话总结 (Oral Takeaway)**：
> *"Overfitting happens when a model memorizes training noise, causing low training error but high test error; we fix it with more data, simpler models, cross-validation, or L1/L2 regularization. For imbalanced classification, Accuracy is misleading, so we inspect Precision, Recall, and the F1-Score from the Confusion Matrix."*

---

## 4. 监督学习（一）：回归模型与梯度下降优化 (Regression Models and Gradient Descent)

### 4.1 线性回归 (Linear Regression)
**线性回归 (Linear Regression)** 是最基础的**监督回归算法 (Supervised Regression Algorithm)**，通过拟合一条直线（或高维**超平面 (Hyperplane)**）将输入**特征 (Features)** 映射到连续输出值：
* **一元形式 (Simple Linear Regression)**：$\hat{y} = wx + b$
* **多元向量形式 (Multiple Linear Regression)**：$\hat{y} = w_1 x_1 + w_2 x_2 + \dots + w_d x_d + b = \mathbf{w}^T \mathbf{x} + b$
  其中 $\mathbf{w}$ 为**权重向量 (Weight Vector)**，$b$ 为**偏置 / 截距 (Bias / Intercept)**。
* **损失函数 (Loss Function)**：为了衡量预测值 $\hat{y}_i$ 与真实值 $y_i$ 之间的整体差距，通常采用**均方误差 (Mean Squared Error, MSE)**：
  $$L(w, b) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \frac{1}{n} \sum_{i=1}^{n} (y_i - (w x_i + b))^2$$
  * *为什么选 MSE？* 因为它是关于参数 $(w, b)$ 的光滑**凸函数 (Convex Function)**，只有一个**全局最小值 (Global Minimum)**，不会陷入**局部最优 (Local Optimum)**，且平方放大了大误差并方便求导。
* **两大求解方法对比 (Closed-Form vs. Iterative Optimization)**：
  1. **正规方程 / 闭式解 (Normal Equation / Closed-Form Solution)**：令**梯度 (Gradient)** 直接等于 0，通过**线性代数 (Linear Algebra)** 矩阵公式 $\mathbf{w} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y}$ 一步求出**解析解 (Analytical Solution)**。无需调节**学习率 (Learning Rate)**，但当**特征维度 (Feature Dimension)** $d$ 很大时，矩阵求逆的**时间复杂度 (Time Complexity)** 高达 $O(d^3)$，且若 $\mathbf{X}^T \mathbf{X}$ **不可逆 / 奇异 (Singular / Non-Invertible)** 会失败。
  2. **梯度下降 (Gradient Descent)**：通过**迭代 (Iteration)** 逐步逼近最小值，适合大规模数据与**高维特征 (High-Dimensional Features)**，也是绝大多数机器学习与**深度学习 (Deep Learning)** 的通用**优化引擎 (Optimization Engine)**。

### 4.2 梯度下降算法 (Gradient Descent, GD)
* **数学直觉（衔接《高等数学 A2》）**：多元函数在某一点的**梯度 (Gradient)** $\nabla L$ 由所有**偏导数 (Partial Derivatives)** 组成，指向函数值**上升最快**的方向。因此，为了**最小化损失函数 (Minimize Loss Function)**，我们必须沿着**负梯度 (Negative Gradient)** 的方向迭代更新参数：
  $$w \leftarrow w - \alpha \frac{\partial L}{\partial w}, \qquad b \leftarrow b - \alpha \frac{\partial L}{\partial b}$$
  其中对于一元线性回归（使用 $\frac{1}{2n}$ 或 $\frac{1}{n}$ 常数因子仅影响**步长 (Step Size)** 缩放）：
  $$\frac{\partial L}{\partial w} = \frac{2}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i) x_i, \qquad \frac{\partial L}{\partial b} = \frac{2}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i)$$
* **学习率 (Learning Rate, $\alpha$) 的核心影响（必画图/口述）**：
  * **$\alpha$ 过小 (Too Small)**：每一步迈得太碎，需要极多**迭代次数 (Iterations)** 才能到达谷底，**收敛速度极慢 (Slow Convergence)**。
  * **$\alpha$ 过大 (Too Large)**：跨步太大直接跨过最低点，导致损失值来回剧烈**震荡 (Oscillation)** 甚至**发散 (Divergence)** 冲向无穷大。

```text
  Loss ^                                  Loss ^
       | \    /                                |   \     /
       |  \  /  <- 学习率合适 (Good alpha)     |    \___/  <-- 步长太大跨越谷底
       |   \/      平滑落入全局最小 (Minimum)  |   <--->       震荡/发散 (Oscillate/Diverge)
       +---------> w                           +------------> w
```

* **三种梯度下降变体对比 (Variants of Gradient Descent)**：

| 变体名称 (Variant) | 每次更新使用样本数 (Samples per Update) | 优点与缺点 (Pros & Cons) |
| :--- | :--- | :--- |
| **批量梯度下降 (Batch Gradient Descent, BGD)** | 全部 $N$ 个**训练样本 (Training Samples)** | 更新方向最精准稳定，但数据极大时每步计算太慢 |
| **随机梯度下降 (Stochastic Gradient Descent, SGD)** | 随机 **1 个**训练样本 | 更新极快、能跳出浅**局部极小值 (Local Minimum)**，但单步方向**噪声 (Noise)** 大、损失曲线剧烈抖动 |
| **小批量梯度下降 (Mini-Batch Gradient Descent)** | 一小批样本（如 **批大小 (Batch Size)** = 32 / 64） | **工业界最常用折中方案**：既能利用**并行计算 (Parallel Computing)** 加速，梯度更新又相对平滑稳定 |

### 4.3 逻辑回归 (Logistic Regression) —— 破解“名字带回归实为分类”的 APS 陷阱
* **常见误区**：虽然名字叫“回归”，但**逻辑回归 (Logistic Regression)** 是一种经典的**线性二分类算法 (Linear Binary Classification Algorithm)**！
* **为什么不能直接用线性回归做分类？** 因为线性输出 $z = \mathbf{w}^T \mathbf{x} + b$ 的范围是 $(-\infty, +\infty)$，不能解释为**概率 (Probability)**，且容易被远离边界的极端正确样本拉偏**决策边界 (Decision Boundary)**。
* **核心机制 —— Sigmoid 激活函数 (Sigmoid / Logistic Function)**：
  将**线性得分 (Linear Score / Logit)** $z = \mathbf{w}^T \mathbf{x} + b$ 送入 **Sigmoid 函数 (Sigmoid Function)**，把任意实数平滑压缩到 $(0, 1)$ 区间内，代表属于正类的**预测概率 (Predicted Probability)** $\hat{p} = P(y=1 \mid \mathbf{x})$：
  $$\hat{p} = \sigma(z) = \frac{1}{1 + e^{-z}}$$
  配合**分类阈值 (Decision Threshold)**（通常为 `0.5`，即 $z \ge 0$ 时预测为类别 1，否则预测为类别 0）。
* **损失函数 —— 二元交叉熵 / 对数损失 (Binary Cross-Entropy / Log Loss)**：
  * 逻辑回归**不使用均方误差 (MSE)**，因为 Sigmoid 套进 MSE 后会变成**非凸函数 (Non-Convex Function)**，充满局部极小值。改用基于**最大似然估计 (Maximum Likelihood Estimation, MLE)** 推导出的凸损失函数——**二元交叉熵 (Binary Cross-Entropy)**：
  $$L = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \log(\hat{p}_i) + (1 - y_i) \log(1 - \hat{p}_i) \Big]$$

| 对比维度 (Dimension) | 线性回归 (Linear Regression) | 逻辑回归 (Logistic Regression) |
| :--- | :--- | :--- |
| **所属任务 (Task Type)** | **回归 (Regression)**（预测连续数值） | **分类 (Classification)**（预测离散类别概率） |
| **输出函数 (Output Function)** | 线性函数 $\hat{y} = \mathbf{w}^T \mathbf{x} + b \in (-\infty, +\infty)$ | 线性输出经过 **Sigmoid 函数 (Sigmoid)** $\hat{p} \in (0, 1)$ |
| **损失函数 (Loss Function)** | **均方误差 (MSE)** | **二元交叉熵 / 对数损失 (Binary Cross-Entropy / Log Loss)** |

> **APS 一句话总结 (Oral Takeaway)**：
> *"Linear Regression fits a continuous output using Mean Squared Error and updates weights along the negative gradient via Gradient Descent, where the learning rate controls step size. Logistic Regression is actually for binary classification: it passes the linear output through a Sigmoid function to predict probabilities between 0 and 1 and optimizes Binary Cross-Entropy loss."*

---

## 5. 监督学习（二）：经典分类算法 (Core Classification Algorithms)

### 5.1 K 近邻算法 (K-Nearest Neighbors, KNN)
* **核心思想 (Core Intuition)**：“近朱者赤，近墨者黑”——在**特征空间 (Feature Space)** 中距离相近的样本通常属于同一类别。
* **算法三步流程 (3-Step Prediction Process)**：
  1. **计算距离 (Calculate Distance)**：对于一个新的**测试点 (Test Point)**，计算它到所有**训练样本 (Training Samples)** 的距离，最常用**欧氏距离 (Euclidean Distance)**（也可选**曼哈顿距离 (Manhattan Distance)**）：
     $$d_{\text{Euclidean}}(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{j=1}^{d} (x_j - y_j)^2}, \qquad d_{\text{Manhattan}}(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^{d} |x_j - y_j|$$
  2. **选取近邻 (Pick $K$ Nearest Neighbors)**：按距离从小到大排序，选出距离最近的 $K$ 个训练样本。
  3. **多数投票 (Majority Vote)**：统计这 $K$ 个邻居中出现次数最多的类别作为预测结果（例如当 $K=3$ 时，若最近的 3 个样本中有 2 个圆形 `Circle` 和 1 个正方形 `Square`，则预测新样本为圆形 `Circle`；若用于**回归任务 (Regression Task)** 则取这 $K$ 个邻居目标值的平均数）。
* **关键工程特性与超参数 $K$ 的影响**：
  * **惰性学习 (Lazy Learning)** / **基于实例的学习 (Instance-Based Learning)**：KNN 没有显式的**参数拟合 (Parameter Fitting)** 训练过程（**训练耗时 (Training Time)** $O(1)$，只是记住训练集），但每次预测都要遍历全部训练数据算距离（**预测耗时 (Prediction Time)** $O(N)$），在大数据集上**推理 (Inference)** 很慢。
  * **$K$ 值选择 (Choosing $K$)**：
    * $K$ **太小**（如 $K=1$）：**决策边界 (Decision Boundary)** 极其锯齿化，对个别**噪声点 (Noise Points)** 极度敏感 $\rightarrow$ **过拟合 (Overfitting)**。
    * $K$ **太大**（如 $K=N$）：边界过度平滑，容易忽略局部细节并受**多数类 (Majority Class)** 支配 $\rightarrow$ **欠拟合 (Underfitting)**。
    * **二分类 (Binary Classification)** 时通常取**奇数 (Odd Number)**（如 3, 5, 7）以避免投票平局。
  * **前提要求**：**必须先做特征缩放 (Feature Scaling)**，否则**量纲 (Scale)** 大的特征会扭曲距离计算。

### 5.2 朴素贝叶斯 (Naive Bayes)
* **核心思想 (Core Idea)**：基于**概率论 (Probability Theory)** 的**生成式分类器 (Generative Classifier)**。给定输入特征 $\mathbf{x}$，计算样本属于每一个类别 $y$ 的**后验概率 (Posterior Probability)** $P(y \mid \mathbf{x})$，并选择概率最大的类别作为输出（**最大后验决策 (Maximum A Posteriori, MAP)**）。
* **数学公式 —— 贝叶斯定理 (Bayes' Theorem)**：
  $$P(y \mid \mathbf{x}) = \frac{P(\mathbf{x} \mid y) \, P(y)}{P(\mathbf{x})}$$
  * $P(y \mid \mathbf{x})$：**后验概率 (Posterior Probability)**——看到特征 $\mathbf{x}$ 后，它属于类别 $y$ 的概率。
  * $P(y)$：**先验概率 (Prior Probability)**——不看特征时，类别 $y$ 在训练集中本身的出现比例。
  * $P(\mathbf{x} \mid y)$：**似然 (Likelihood)**——已知属于类别 $y$ 时，观测到特征组合 $\mathbf{x}$ 的概率。
  * $P(\mathbf{x})$：**证据 / 边缘概率 (Evidence / Marginal Probability)**——对所有候选类别而言分母相同，比较大小时可省略。
* **为什么叫“朴素 (Naive)”？**
  * 因为如果直接估计高维**联合似然 (Joint Likelihood)** $P(x_1, x_2, \dots, x_d \mid y)$，需要的样本量会呈指数级爆炸。
  * 朴素贝叶斯大胆做了一个简化假设——**特征条件独立性假设 (Conditional Independence Assumption)**：假设在给定类别 $y$ 的条件下，**所有特征彼此相互独立 (All Features Are Conditionally Independent of Each Other)**：
    $$P(x_1, x_2, \dots, x_d \mid y) = \prod_{j=1}^{d} P(x_j \mid y)$$
  * 在现实生活中特征之间往往存在相关性（比如邮件里的词常成对出现），但这个“天真”的假设让**参数估计 (Parameter Estimation)** 和预测计算变得极度简单快速，而且在实践中表现惊人。
* **工程细节与典型应用**：
  * **零概率问题 (Zero-Frequency Problem)** 与**拉普拉斯平滑 (Laplace Smoothing)**：如果某个测试词在训练集中某类别下从未出现过，会导致对应**条件概率 (Conditional Probability)** $P(x_j \mid y) = 0$，连乘后使整个**后验概率 (Posterior Probability)** 直接归零！工程上在分子计数加 $1$、分母加类别或**词表大小 (Vocabulary Size)**，称为**拉普拉斯平滑 (Laplace Smoothing)**。
  * **常见变体 (Variants)**：**高斯朴素贝叶斯 (Gaussian Naive Bayes)**（假设连续特征服从**正态分布 (Gaussian Distribution)**）与**多项式朴素贝叶斯 (Multinomial Naive Bayes)**（用于**离散词频 (Discrete Word Counts)** 统计）。
  * **典型应用**：**垃圾邮件检测 (Spam Email Detection)**、**文本情感分类 (Sentiment Classification)**（**高维稀疏数据 (High-Dimensional Sparse Data)** 且速度要求极快）。

### 5.3 支持向量机 (Support Vector Machine, SVM)
* **核心思想 (Core Idea)**：寻找一个最优的**分离超平面 (Separating Hyperplane)** $\mathbf{w}^T \mathbf{x} + b = 0$，不仅要把两类样本分开，而且要让两类样本到超平面的最短距离——即**间隔 (Margin)**——达到**最大 (Maximize the Margin)**。

```text
                    正类 (Class +1: o)
                 o      o         /  <- 支持边界 (Margin Boundary): w^T x + b = +1
             o       o       [o] /   <- 支持向量 (Support Vector)
                   o          / /  <-- 最优超平面 (Optimal Hyperplane): w^T x + b = 0
                             / / <-- 间隔 (Margin) = 2 / ||w|| (最大化此宽度!)
                            / [x]  <- 支持向量 (Support Vector)
                           /   x      x
      负类 (Class -1: x)      x    x
```

* **三大核心概念 (Three Core Concepts)**：
  1. **超平面 (Hyperplane)**：在二维平面是一条直线，三维空间是一个平面，在 $d$ 维空间是 $d-1$ 维的**线性决策边界 (Linear Decision Boundary)**。
  2. **间隔 (Margin)** 与**最大间隔分类器 (Maximum Margin Classifier)**：两侧平行边界之间的距离等于 $\frac{2}{\|\mathbf{w}\|}$。间隔越宽，模型对新数据微扰的容错率越高，**泛化能力 (Generalization)** 越强。
  3. **支持向量 (Support Vectors)**：紧贴在两条间隔边界上、距离超平面最近的少数几个关键训练样本点。**只有支持向量真正决定了超平面的位置**，移动或删除其他远离边界的样本完全不会改变**分类边界 (Decision Boundary)**。
* **硬间隔 (Hard Margin) vs. 软间隔 (Soft Margin)**：
  * **硬间隔 (Hard Margin)**：严禁任何样本越过间隔边界，遇到个别**噪声点 (Noise Points)** 会无法求解或剧烈**过拟合 (Overfitting)**。
  * **软间隔 (Soft Margin)**：引入**松弛变量 (Slack Variable)** 允许少数样本落入间隔带内甚至被错分，并用**惩罚参数 $C$ (Regularization Parameter $C$)** 控制容错度：$C$ 越大越不容忍分类错误（间隔更窄，易**过拟合 (Overfitting)**）；$C$ 越小越追求更宽间隔（抗噪更好，**欠拟合 (Underfitting)** 风险上升）。
* **核技巧 (Kernel Trick) —— 解决非线性问题 (Handling Non-Linearity)**：
  * 当数据在原始低维空间**线性不可分 (Non-Linearly Separable)** 时（例如“同心圆”分布的数据，二维平面画不出任何直线分开内外圈），**核技巧 (Kernel Trick)** 通过**核函数 (Kernel Function)** $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^T \phi(\mathbf{x}_j)$ 将数据**隐式映射 (Implicitly Project)** 到更高维的**特征空间 (High-Dimensional Feature Space)**，在高维空间中即可用一个线性**超平面 (Hyperplane)** 轻松分开；同时只需在低维计算核函数**内积 (Inner Product)**，避免了显式展开高维坐标带来的**维度爆炸 (Dimensionality Explosion)**。
  * **常见核函数 (Common Kernels)**：**线性核 (Linear Kernel)**、**多项式核 (Polynomial Kernel)**、**径向基 / 高斯核 (Radial Basis Function, RBF / Gaussian Kernel)**（最常用，可映射到无穷维处理复杂**非线性边界 (Non-Linear Boundary)**）。

### 5.4 决策树与集成学习简明延伸 (Decision Tree and Ensemble Learning —— 防追问加分项)
如果考官在聊完基础分类器后顺带追问“你还学过或用过哪些树模型 / **集成学习 (Ensemble Learning)** 方法？”可用以下极简逻辑应答：
* **决策树 (Decision Tree)**：类似一棵树状 `if-else` 规则流程图，从**根节点 (Root Node)** 开始，每次挑选最能降低节点**不纯度 (Impurity)** 的特征作为**分裂特征 (Splitting Feature)**（常用指标：**信息熵 (Entropy)** 与**信息增益 (Information Gain)**，或 **基尼不纯度 (Gini Impurity)**），直到**叶节点 (Leaf Node)** 输出最终预测。
  * *优缺点*：**可解释性强 (High Interpretability)**，且**不需要特征缩放 (No Feature Scaling Needed)**；但单棵树极易**过拟合 (Overfitting)**，必须通过**剪枝 (Pruning)** 或限制**最大深度 (Max Depth)** 来控制。
* **集成学习 (Ensemble Learning)**（组合多个**弱学习器 (Weak Learners)** 提升整体性能）：
  * **装袋法 (Bagging / Bootstrap Aggregating)** $\rightarrow$ 代表：**随机森林 (Random Forest)**。通过**有放回抽样 (Bootstrap Sampling)** 与**随机特征子集 (Random Feature Subset)** **并行 (In Parallel)** 训练许多棵互不相关的深决策树，最后取**多数投票 (Majority Vote)** 或均值，核心作用是显著**降低方差 (Reduce Variance)**、抑制**过拟合 (Overfitting)**。
  * **提升法 (Boosting)** $\rightarrow$ 代表：**梯度提升决策树 (Gradient Boosted Decision Trees, GBDT)** / **XGBoost**。**串行 (Sequentially)** 训练一连串浅决策树，每一棵新树专门拟合前面所有树留下的**残差 / 错误 (Residuals / Errors)**，核心作用是不断**降低偏差 (Reduce Bias)**，在**表格数据 (Tabular Data)** 上表现极强。

### 5.5 五大监督分类算法横向对比表 (Comparison of Supervised Classifiers)

| 算法 (Algorithm) | 核心思想 (Core Idea) | 是否需要特征缩放 (Feature Scaling?) | 优点 (Pros) | 缺点 (Cons) | 典型场景 (Typical Use Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **逻辑回归 (Logistic Regression)** | 线性组合 + **Sigmoid** 输出概率 | **是 (Yes)** | 简单快速、可输出概率、系数可解释 | 仅擅长**线性边界 (Linear Boundary)**，难处理复杂**非线性 (Non-Linearity)** | **点击率预测 (CTR Prediction)**、基础二分类**基线 (Baseline)** |
| **K 近邻 (KNN)** | 算距离找 $K$ 个邻居**多数投票 (Majority Vote)** | **必须 (Required)** | 零训练开销、直觉清晰、天然支持**多分类 (Multi-Class)** | 预测慢 $O(N)$、怕**高维灾难 (Curse of Dimensionality)**、怕**类别不平衡 (Class Imbalance)** | 小规模数据集**模式匹配 (Pattern Matching)** |
| **朴素贝叶斯 (Naive Bayes)** | **贝叶斯定理 (Bayes' Theorem)** + **条件独立假设** | **高斯版 (Gaussian)** 建议缩放，**词频计数 (Count)** 不需要 | 训练预测极快、擅长**高维稀疏数据 (Sparse Data)**、不怕缺失 | **条件独立假设 (Independence Assumption)** 在特征强相关时有误差 | **垃圾邮件检测 (Spam Detection)**、**文本分类 (Text Classification)** |
| **支持向量机 (SVM)** | 最大化**间隔 (Margin)** + **核技巧 (Kernel Trick)** | **必须 (Required)** | 高维表现强、受非支持向量影响小、**泛化 (Generalization)** 好 | 大样本训练慢、难直接解释概率、对超参数 $C/\gamma$ 敏感 | 中小样本非线性分类、图像与**信号识别 (Signal Recognition)** |
| **决策树 / 随机森林 (Decision Tree / Random Forest)** | 按**纯度指标 (Impurity)** 分裂 / 多树**装袋 (Bagging)** | **否 (No)** | 处理非线性强、免缩放、抗**异常值 (Outliers)**、可解释 | 单棵树易**过拟合 (Overfitting)**；森林体积较大 | **表格数据 (Tabular Data)**、IoT 状态分类 |

> **APS 一句话总结 (Oral Takeaway)**：
> *"KNN classifies by majority voting among the K closest training points, while Naive Bayes applies Bayes' theorem assuming feature independence for fast text tasks like spam detection. SVM finds the hyperplane that maximizes the margin defined by Support Vectors and uses the Kernel Trick to separate non-linear data in higher dimensions."*

---

## 6. 无监督学习：K-均值聚类与降维 (Unsupervised Learning: K-Means and PCA)

### 6.1 K-均值聚类 (K-Means Clustering)
* **核心思想 (Core Idea)**：在没有任何类别**标签 (Labels)** 的前提下，根据样本在特征空间中的距离相似度，自动将数据划分为 $K$ 个互不重叠的**簇 (Clusters)**，目标是让同一个簇内部的数据尽量紧凑——即最小化**簇内误差平方和 / 惯性 (Within-Cluster Sum of Squares / Inertia, SSE)**：
  $$\text{SSE} = \sum_{k=1}^{K} \sum_{\mathbf{x} \in C_k} \|\mathbf{x} - \boldsymbol{\mu}_k\|^2$$
  其中 $\boldsymbol{\mu}_k$ 为第 $k$ 个簇的**质心 (Centroid)**。

* **标准四步迭代流程 (4-Step Iterative Algorithm —— 必背且能手画)**：
  1. **初始化 (Initialization)**：指定簇数 $K$，在数据集中随机选取 $K$ 个点作为初始**质心 (Centroids)**。
  2. **分配步 (Assignment Step)**：计算每个数据点到各个质心的**欧氏距离 (Euclidean Distance)**，将每个点分配给离它最近的质心所属的**簇 (Cluster)**。
  3. **更新步 (Update Step)**：重新计算每个簇内所有数据点的坐标**均值 (Mean Position)**，将对应质心移动到该新均值位置。
  4. **收敛判断 (Convergence Check)**：重复步骤 2 和步骤 3，直到所有质心不再发生明显移动（或达到预设的**最大迭代次数 (Max Iterations)**），算法**收敛 (Converges)**。

```text
  [1. 指定 K，随机选 K 个初始质心 (Initialize K Centroids)]
                         |
                         v
  +-------> [2. 分配步 (Assignment): 计算欧氏距离 (Euclidean Distance)，归入最近质心]
  |                      |
  |                      v
  |         [3. 更新步 (Update): 计算各簇均值 (Cluster Mean)，移动质心到新中心]
  |                      |
  | (未收敛 Not Converged) v
  +------------- < 质心位置稳定 / 收敛 (Converged)? > --- (是 Yes) ---> [输出 K 个簇 (Output K Clusters)]
```

* **如何选择超参数 $K$ 值 (Choosing $K$)?**
  1. **肘部法则 (Elbow Method)**：分别尝试 $K = 1, 2, 3, \dots$ 并绘制 $K$ 与 **簇内误差平方和 (SSE)** 的曲线；随着 $K$ 增大，SSE 单调下降，当下降斜率突然变缓的**手肘拐点 (Elbow Point)** 处即为性价比最高的 $K$。
  2. **轮廓系数 (Silhouette Score)**：同时衡量一个样本与本簇样本的**紧密度 (Cohesion)** 及与最近邻簇的**分离度 (Separation)**，取值范围 $[-1, 1]$，越接近 $1$ 说明**聚类质量 (Clustering Quality)** 越好。
* **局限性与改进 (Limitations & Improvements)**：
  * 对随机初始质心敏感，可能陷入**局部最优 (Local Optimum)** $\rightarrow$ 工程上普遍使用 **K-Means++** 策略让初始质心彼此尽量远离。
  * 对**异常值 (Outliers)** 敏感（因为均值会被极端点拉偏），**必须先做特征缩放 (Feature Scaling)**，且假设簇呈近似**球形 (Spherical)**。

### 6.2 APS 头号经典对比陷阱：KNN vs. K-Means
审核官极喜欢在连续问完监督与无监督后，直接抛出一句：*"Both KNN and K-Means have a 'K' in their names. What is the difference between them?"* 必须不假思索地答出以下全部差异：

| 对比维度 (Dimension) | K 近邻 (KNN, K-Nearest Neighbors) | K-均值聚类 (K-Means Clustering) |
| :--- | :--- | :--- |
| **学习范式 (Learning Paradigm)** | **监督学习 (Supervised Learning)** | **无监督学习 (Unsupervised Learning)** |
| **数据标签 (Labels Required?)** | **需要**已标注好的**标签 (Labels)** | **不需要**任何标签（仅输入特征） |
| **任务类型 (Task Type)** | 主要用于**分类 (Classification)**（也可**回归 (Regression)**） | 专门用于**聚类 (Clustering)** |
| **$K$ 的含义 (Meaning of $K$)** | 用来投票的**最近邻训练样本 (Nearest Training Neighbors)** 个数 | 要把数据划分成的**簇 (Clusters)** 的数量 |
| **训练与质心 (Training & Centroids)** | **惰性学习 (Lazy Learning)**，无迭代、无质心 | 需反复**迭代 (Iterative)** 更新**质心 (Centroids)** 直至**收敛 (Convergence)** |

### 6.3 主成分分析 (Principal Component Analysis, PCA) 简介（衔接《线性代数》）
当传感器特征成百上千维时，不仅计算极其缓慢，还容易引发**维度灾难 (Curse of Dimensionality)**。**主成分分析 (Principal Component Analysis, PCA)** 是最经典的**无监督线性降维 (Unsupervised Linear Dimensionality Reduction)** 算法：
* **核心思想 (Core Idea)**：通过**正交线性变换 (Orthogonal Linear Transformation)**，将高维相关特征投影到少数几个相互正交的新坐标轴——即**主成分 (Principal Components)**——上，且要求数据在这些新轴上的**方差 (Variance)** 尽可能**最大 (Maximized)**（方差越大，保留的原始信息越多）。
* **数学本质（衔接《线性代数 (Linear Algebra)》）**：先对特征做**标准化 (Standardization)**，再计算特征间的**协方差矩阵 (Covariance Matrix)** 并求解其**特征值 (Eigenvalues)** 与**特征向量 (Eigenvectors)**；选出最大的前 $k$ 个特征值对应的特征向量构成**投影矩阵 (Projection Matrix)**，即可将 $d$ 维数据低损压缩到 $k$ 维（常用于**数据压缩 (Data Compression)** 与 **2D/3D 可视化 (Visualization)**）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"K-Means groups unlabeled data into K clusters by iteratively assigning points to the nearest centroid and updating centroids to cluster means until convergence. Unlike KNN, which is supervised and uses K neighbors to vote on a label, K-Means is unsupervised and uses K as the number of clusters."*

---

## 7. Python (Scikit-Learn) 实战代码与考场纸面演练 (Python Implementation and Paper Walkthroughs)

### 7.1 极简 `scikit-learn` 端到端标准代码模板 (Minimal Scikit-Learn Workflow)
本课程名称为《基于 Python 的机器学习 (Python-Based Machine Learning)》，Python 生态中最核心的工具库是 **`scikit-learn`**（搭配 `NumPy` 做**矩阵运算 (Matrix Operations)**、`Pandas` 做**表格清洗 (Tabular Cleaning)**）。`scikit-learn` 拥有高度统一的**估计器接口 (Estimator API)**：`.fit()`（从数据学习统计量或**模型参数 (Model Parameters)**）、`.transform()`（**特征转换 (Feature Transformation)**）和 `.predict()`（**推理预测 (Inference / Prediction)**）。

```python
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report

# 1. 准备特征矩阵 X 与标签向量 y (Prepare feature matrix X and label vector y)
# X, y = load_sensor_data()

# 2. 先划分训练集与测试集，严防数据泄露 (Split first to prevent data leakage; stratify keeps class ratio)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 3. 特征缩放：仅在训练集 fit_transform，测试集只用 transform (Fit scaler on train only!)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# 4. 实例化模型并训练 (Instantiate and train an SVM classifier with RBF kernel)
model = SVC(kernel="rbf", C=1.0)
model.fit(X_train_scaled, y_train)

# 5. 在测试集上推理并全面评估 (Predict and evaluate on unseen test set)
y_pred = model.predict(X_test_scaled)
print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))
```

### 7.2 考场纸面手推演练 A：线性回归梯度下降单步手算 (Hand-Tracing Linear Regression GD)
> **模拟考题**：假设只有 2 个样本点 $(x_1=1, y_1=3)$ 与 $(x_2=2, y_2=5)$，模型为 $\hat{y} = wx + b$，初始参数 $w=0, b=0$，**学习率 (Learning Rate)** $\alpha = 0.1$，损失函数为 $\text{MSE} = \frac{1}{n}\sum (y_i - \hat{y}_i)^2$。请演示 1 轮**梯度下降 (Gradient Descent)** 更新后参数如何变化？

1. **前向预测与初始损失 (Forward Prediction & Initial MSE Loss)**：
   * 当前 $w=0, b=0$，故 $\hat{y}_1 = 0 \cdot 1 + 0 = 0$，$\hat{y}_2 = 0 \cdot 2 + 0 = 0$。
   * $\text{MSE}_{\text{old}} = \frac{1}{2} \big[(3 - 0)^2 + (5 - 0)^2\big] = \frac{9 + 25}{2} = 17$。
2. **计算梯度 / 偏导数 (Compute Partial Derivatives)**：
   $$\frac{\partial L}{\partial w} = \frac{2}{2} \big[(0 - 3)\cdot 1 + (0 - 5)\cdot 2\big] = -3 - 10 = -13$$
   $$\frac{\partial L}{\partial b} = \frac{2}{2} \big[(0 - 3) + (0 - 5)\big] = -3 - 5 = -8$$
3. **沿负梯度更新权重 (Update Parameters along Negative Gradient)**：
   $$w_{\text{new}} = 0 - 0.1 \times (-13) = 1.3, \qquad b_{\text{new}} = 0 - 0.1 \times (-8) = 0.8$$
4. **验证损失下降 (Verify Loss Drops)**：
   * 更新后预测：$\hat{y}_1 = 1.3(1) + 0.8 = 2.1$，$\hat{y}_2 = 1.3(2) + 0.8 = 3.4$。
   * $\text{MSE}_{\text{new}} = \frac{1}{2} \big[(3 - 2.1)^2 + (5 - 3.4)^2\big] = \frac{0.81 + 2.56}{2} = 1.685 \ll 17$，损失值一步便剧降超过 90%！

### 7.3 考场纸面手推演练 B：KNN 分类与混淆矩阵手算 (Hand-Tracing KNN & Confusion Matrix)
1. **KNN 手算例题 ($K=3$)**：
   * 已知训练集 4 个点：圆形 `Circle` 为 $A(1,1)$、$B(1,2)$、$C(2,1)$；正方形 `Square` 为 $D(4,4)$。新来一个测试点 $P(2,2)$。
   * 计算**欧氏距离 (Euclidean Distance)**：
     * $d(P, A) = \sqrt{(2-1)^2 + (2-1)^2} = \sqrt{2} \approx 1.41$ (`Circle`)
     * $d(P, B) = \sqrt{(2-1)^2 + (2-2)^2} = 1.0$ (`Circle`)
     * $d(P, C) = \sqrt{(2-2)^2 + (2-1)^2} = 1.0$ (`Circle`)
     * $d(P, D) = \sqrt{(2-4)^2 + (2-4)^2} = \sqrt{8} \approx 2.83$ (`Square`)
   * 取最近的 $K=3$ 个点为 $B, C, A$（全为 `Circle`），经**多数投票 (Majority Vote)** 预测 $P$ 属于 `Circle`。
2. **混淆矩阵手算例题（物联网传感器故障监测 100 条样本）**：
   * 真实共有 10 次故障（`Actual Positive = 10`）和 90 次正常（`Actual Negative = 90`）。
   * 假设模型抓出了 8 次真故障（$TP = 8$），漏掉了 2 次故障（$FN = 2$），把 2 次正常误报为故障（$FP = 2$），正确放行 88 次正常（$TN = 88$）：
     * **准确率 (Accuracy)** $= \frac{8 + 88}{100} = 96\%$
     * **精确率 (Precision)** $= \frac{8}{8 + 2} = 80\%$（每次报警有 80% 确实是真故障）
     * **召回率 (Recall)** $= \frac{8}{8 + 2} = 80\%$（所有真实故障里成功捕获了 80%）
     * **F1 分数 (F1-Score)** $= 2 \cdot \frac{0.8 \times 0.8}{0.8 + 0.8} = 80\%$

### 7.4 考场画图速记：SVM 最大间隔与 K-Means 质心漂移 (Quick Whiteboard Sketches)
当审核官递来白纸让你“画图解释一下”时，牢记下面两个 15 秒极简草图：

```text
  [图 1: SVM 最大间隔 (Maximum Margin)]       [图 2: K-Means 质心更新 (Centroid Update)]
        o  o     /       /                              (迭代 t=0)             (迭代 t=1)
       o    [o] /  <-- 超平面 (Hyperplane)            *  *                  *  *
              /  /                                    *  [C1]  *            * [C1'] *
             / [x]   <-- 支持向量 (Support Vectors)      *     *               *  *
            /    x  x                                      (空旷处初值)        (移至簇均值中心!)
```

---

## 8. 物联网专业结合与跨学科知识联动 (IoT Engineering Context and Cross-Course Links)

### 8.1 物联网中的典型机器学习场景 (ML Use Cases in IoT Engineering)
1. **工业预测性维护 (Predictive Maintenance)**：利用安装在电机或工业设备上的温度、电流、加速度计**传感器 (Sensors)** 采集连续**时间序列特征 (Time-Series Features)**，用**回归 (Regression)** 预测**剩余使用寿命 (Remaining Useful Life, RUL)**，或用**支持向量机 (SVM)** / **随机森林 (Random Forest)** 在设备彻底停机前预警故障。
2. **传感器异常检测 (Sensor Anomaly Detection)**：在无标注的历史运行波形上，用**无监督学习 (Unsupervised Learning)**（如 **K-均值聚类 (K-Means)** 识别正常工况簇，远离所有**质心 (Centroids)** 的样本视为**异常点 (Outliers / Anomalies)**）及时发现设备过热或**传感器漂移 (Sensor Drift)**。
3. **智能家居与活动识别 (Smart Home & Activity Recognition)**：通过节点采集**三轴加速度 (3-Axis Acceleration)**、光照或温湿度数据，对用户行为状态（静止/行走/跌倒）或房间占用情况做实时**分类 (Classification)**。

### 8.2 云端机器学习 (Cloud ML) vs. 边缘智能 / 微型机器学习 (Edge AI / TinyML)
在物联网架构中，并非所有模型都要上传到云服务器，越来越多轻量化模型直接部署到**微控制器 (Microcontroller Unit, MCU)**（如基于 **ARM Cortex-M** 的 STM32）上运行，称为**边缘智能 / 微型机器学习 (Edge AI / TinyML)**：

| 对比维度 (Dimension) | 云端机器学习 (Cloud ML) | 边缘智能 / 微型机器学习 (Edge AI / TinyML) |
| :--- | :--- | :--- |
| **算力与内存资源 (Compute & Memory)** | 服务器级 **CPU** / **图形处理器 (GPU)**，数十 GB 内存，在 Python (`scikit-learn`) 运行 | 资源极度受限的 **MCU**（几十 KB **静态随机存取存储器 (SRAM)** + 几百 KB **闪存 (Flash)**），常转为 C/C++ 代码部署 |
| **延迟与网络依赖 (Latency & Network)** | 需通过 Wi-Fi / ZigBee / 4G 上传，受**网络丢包 (Packet Loss)** 影响，**延迟 (Latency)** 较高 | **毫秒级本地实时推理 (Real-Time Local Inference)**，断网仍可正常工作 |
| **带宽与功耗 (Bandwidth & Power)** | 持续传输原始高频传感器数据会消耗大量**无线通信功耗 (RF Power)** | 只上传**推理结论 (Inference Result)** 或异常告警，极大节省通信**带宽 (Bandwidth)** 与电池寿命 |
| **隐私安全与模型压缩 (Privacy & Compression)** | 原始数据上传云端存在**隐私风险 (Privacy Risk)**；可直接跑高精度大模型 | 数据不出设备，保护**隐私 (Privacy)**；需通过**量化 (Quantization)**（如 `float32` 转为 `int8` **定点数 (Fixed-Point)**）和**剪枝 (Pruning)** 压缩模型体积 |

### 8.3 成绩单跨课程联动地图 (Cross-Course Integration Map)
向德国教授展示你的课程知识是一个**有机整体 (Cohesive Knowledge System)**，而非孤立背诵：
* **《Python 程序设计 (Python Programming)》 & 《数据可视化与智能分析 (Data Visualization and Intelligent Analysis)》**：提供 `Python` 编程基础，并用 `Pandas` 进行**数据清洗 (Data Cleaning)**、`Matplotlib` 进行**探索性数据分析 (Exploratory Data Analysis, EDA)** 观察**分布 (Distribution)** 与**相关性 (Correlation)**。
* **《高等数学 A1 & A2 (Advanced Mathematics A1 & A2)》**：提供**导数 (Derivative)**、**偏导数 (Partial Derivative)** 与**梯度 (Gradient)** 的**微积分 (Calculus)** 基础，直接驱动**梯度下降 (Gradient Descent)** 算法。
* **《线性代数 (Linear Algebra)》**：提供**向量点积 (Vector Dot Product)**、**矩阵乘法 (Matrix Multiplication)** 与**特征值/特征向量 (Eigenvalues / Eigenvectors)** 基础，支撑**多元回归 (Multiple Regression)** 与 **PCA 降维 (PCA Dimensionality Reduction)**。
* **《概率论与数理统计 (Probability Theory and Mathematical Statistics)》**：提供**均值 (Mean)**、**方差 (Variance)**、**正态分布 (Gaussian Distribution)** 与**贝叶斯定理 (Bayes' Theorem)**，直接构成**特征标准化 (Standardization)** 与**朴素贝叶斯 (Naive Bayes)** 的数学底座。
* **《传感器原理 (Sensors)》 & 《ARM 体系结构 (ARM Architecture)》 & 《物联网通信 (IoT Communication)》**：传感器产生原始物理**采样数据 (Sampled Data)**，经由 **ZigBee / Wi-Fi** 等协议汇集分析，或通过轻量化模型部署在 **ARM Cortex-M** **边缘节点 (Edge Node)** 完成智能控制。

> **APS 一句话总结 (Oral Takeaway)**：
> *"In IoT Engineering, Machine Learning turns raw sensor data from courses like Sensors and Data Visualization into smart decisions such as predictive maintenance and anomaly detection. While we train models in Python using math foundations from Calculus, Linear Algebra, and Probability, for battery-powered ARM MCUs we often prefer Edge AI or TinyML—using quantization to run lightweight inference locally with low latency and privacy."*

---

## 9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)

| 高频问题 (Examiner's Question) | 考场核心回答思路 (Key Answer in English) |
| :--- | :--- |
| **1. Supervised vs. Unsupervised Learning?** | *"Supervised learning trains on labeled data where we know the target output, such as predicting prices or classifying spam. Unsupervised learning uses unlabeled data to discover hidden patterns on its own, such as grouping similar points with K-Means clustering."* |
| **2. Regression vs. Classification?** | *"Both are supervised learning tasks. Regression predicts a continuous numerical value like house price or room temperature using Linear Regression, whereas classification predicts a discrete category like spam or normal email using KNN, Naive Bayes, or SVM."* |
| **3. Overfitting vs. Underfitting, and how to prevent overfitting?** | *"Underfitting means the model is too simple and performs poorly on both training and test data (high bias). Overfitting means the model memorizes training noise, giving very low training error but high test error (high variance). We prevent overfitting by collecting more data, simplifying the model, using cross-validation, or adding L1/L2 regularization."* |
| **4. Why split into Train, Validation, and Test sets? What is Data Leakage?** | *"We train parameters on the training set, tune hyperparameters on the validation set, and use the test set only once at the end to measure unbiased generalization. Data leakage occurs when test statistics leak into training—for example, fitting a scaler on the whole dataset before splitting; we must fit the scaler only on the training set."* |
| **5. Explain Linear Regression, MSE, and Gradient Descent.** | *"Linear Regression fits $\hat{y} = wx + b$ to minimize Mean Squared Error, which is the average squared difference between predictions and true values. Gradient Descent iteratively updates weights in the negative gradient direction; if the learning rate is too small it converges slowly, and if it is too large it oscillates or diverges."* |
| **6. Linear Regression vs. Logistic Regression?** | *"Despite its name, Logistic Regression is used for binary classification, not regression. It passes the linear output through a Sigmoid function to produce probabilities between 0 and 1, and minimizes Binary Cross-Entropy loss instead of MSE."* |
| **7. How does KNN work? Why scale features?** | *"KNN is a lazy supervised classifier: it computes the Euclidean distance from a new point to all training samples, picks the K nearest neighbors, and predicts by majority vote. We must scale features beforehand so large-scale attributes do not dominate the distance calculation."* |
| **8. Why is Naive Bayes called "Naive"? What is Laplace Smoothing?** | *"It applies Bayes' Theorem to pick the class with the highest posterior probability. It is called 'naive' because it assumes all features are conditionally independent given the class. When a word or feature never appeared in a training class, we use Laplace Smoothing—adding 1 to counts—to prevent the whole probability product from becoming zero."* |
| **9. Explain SVM, Support Vectors, Margin, and the Kernel Trick.** | *"SVM finds an optimal hyperplane that maximizes the margin between two classes. Support Vectors are the closest boundary points that solely define this margin. When data is not linearly separable, the Kernel Trick implicitly projects it into a higher dimension where a linear hyperplane can separate the classes."* |
| **10. How does K-Means work? Compare KNN and K-Means.** | *"K-Means randomly places K centroids, assigns each point to its nearest centroid, moves each centroid to the cluster mean, and repeats until convergence. Unlike KNN—which is supervised and uses K neighbors to vote on a label—K-Means is unsupervised and uses K as the number of clusters."* |
| **11. Why is Accuracy not enough? Explain Precision, Recall, and F1.** | *"On imbalanced datasets, like 99% normal and 1% faulty IoT sensors, always predicting normal yields 99% accuracy while missing every fault. Precision measures how many predicted positives are truly positive (low false alarms), Recall measures how many actual positives we caught (low missed faults), and F1-Score is their harmonic mean."* |
| **12. How did you use Python (`scikit-learn`), and how does ML fit IoT?** | *"In Python, we cleaned tabular data with Pandas, split train/test sets, applied `StandardScaler`, and trained models via `scikit-learn`'s unified `.fit()` and `.predict()` API. In IoT, ML powers predictive maintenance and anomaly detection on sensor streams, and lightweight quantized models can even run directly on ARM MCUs as TinyML."* |

### 超纲与深水区问题优雅挡回话术 (Scope Boundary Deflection)
如果审核官追问深度公式推导（如手工推演 **支持向量机 (SVM)** 的**拉格朗日对偶问题 (Lagrangian Dual Problem)** 与 **KKT 条件 (KKT Conditions)**、**期望最大化算法 (EM Algorithm)** 与**隐马尔可夫模型 (HMM)** 数学推导，或**深度学习 (Deep Learning)** 多层**反向传播 (Backpropagation)** 矩阵微积分），严格遵守**“先守住核心直觉定义 + 再优雅引向 2 学分物联网应用导向课程边界”**话术模板：

> *"For SVM, the core geometric intuition is maximizing the margin defined by the Support Vectors and using the Kernel Trick to map non-linear data into a higher dimension; similarly, EM iteratively estimates parameters with latent variables via Expectation and Maximization steps. As an IoT Engineering major, `Python-Based Machine Learning` was a 2-credit introductory course focused on understanding the practical intuition of supervised and unsupervised algorithms, preventing overfitting, and implementing end-to-end workflows in Python with `scikit-learn`, rather than deriving full Lagrangian KKT proofs or matrix-calculus backpropagation by hand."*
