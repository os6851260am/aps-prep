# 数据可视化与智能分析 (Data Visualization and Intelligent Analysis) —— APS 核心复习笔记

> **APS 备考指导 (Exam Strategy)**：
> * **课程定位 (Course Context)**：对应成绩单 (`Score-EN.pdf`) 上的《数据可视化与智能分析 (Data Visualization and Intelligent Analysis)》（Spring 2026，3.0 学分 (Credits)，成绩 **88 分**——**最新学期最高分专业课之一 (One of the Highest-Scoring Latest-Semester Core Courses)**，APS 审核官 (Examiner) 极可能围绕实验流程与代码细节深入提问）。
> * **考核重点 (Key Focus Areas)**：针对**物联网工程 (IoT Engineering)** 专业，审核官不要求背诵 `Matplotlib` 上百个冷门样式参数，而是重点考察以下 **5 件事**：
>   1. 讲清完整**数据分析流水线 (Data Analysis Pipeline)**：从原始 **CSV (Comma-Separated Values)** 读取、**数据清洗 (Data Cleaning)**、**分组聚合 (Grouping & Aggregation)** 到**图表可视化 (Chart Visualization)**。
>   2. 熟练区分 `Pandas` 的核心**数据结构 (Data Structures)**（`Series` vs. `DataFrame`）以及两种**索引方式 (Indexing)**（`.loc` vs. `.iloc`）和**缺失值/异常值处理 (Missing Value & Outlier Handling)**。
>   3. 说清 **`Matplotlib` 面向对象架构 (Object-Oriented Architecture)**（`Figure` vs. `Axes`），并根据分析目的准确选择**折线图 (Line Chart)**、**柱状图 (Bar Chart)**、**散点图 (Scatter Plot)**、**直方图 (Histogram)** 与**箱线图 (Boxplot)**（尤其注意区分**直方图 vs. 柱状图**）。
>   4. 理解**探索性数据分析 (Exploratory Data Analysis, EDA)** 的基础统计概念（**均值 (Mean)** vs. **中位数 (Median)**、**皮尔逊相关系数 (Pearson Correlation Coefficient)** 与“**相关性不等于因果性 (Correlation Does Not Imply Causation)**”）。
>   5. 流畅口述**课程大作业 (Course Project)**（商业 CSV 清洗、按品类聚合与多子图可视化），并关联**物联网传感器时序分析 (IoT Sensor Time-Series Analysis)** 与《基于 Python 的机器学习 (Python-Based Machine Learning)》。
> * **可合理挡回的深水区 (Out-of-Scope Deep Topics)**：商业智能平台（如 Tableau / PowerBI）底层分布式引擎架构、`D3.js` 底层 `WebGL` 渲染管线、高维非线性流形降维算法（如 `t-SNE` / `UMAP`）的数学证明。

---

## 目录 (Quick Navigation)
1. [1. 数据可视化与智能分析基础概述 (Overview and Data Types)](#1-数据可视化与智能分析基础概述-overview-and-data-types)
2. [2. Pandas 核心数据结构与数据选取 (Pandas Core Structures and Indexing)](#2-pandas-核心数据结构与数据选取-pandas-core-structures-and-indexing)
3. [3. 数据清洗与预处理实战 (Data Cleaning and Preprocessing)](#3-数据清洗与预处理实战-data-cleaning-and-preprocessing)
4. [4. 数据聚合、透视与多表合并 (Aggregation, Reshaping and Merging)](#4-数据聚合透视与多表合并-aggregation-reshaping-and-merging)
5. [5. Matplotlib 面向对象架构与图表选型体系 (Matplotlib OO Architecture and Chart Selection)](#5-matplotlib-面向对象架构与图表选型体系-matplotlib-oo-architecture-and-chart-selection)
6. [6. 探索性数据分析、统计洞察与可视化原则 (EDA, Statistics and Visual Design)](#6-探索性数据分析统计洞察与可视化原则-eda-statistics-and-visual-design)
7. [7. 课程项目实战代码与考场纸面演练 (Course Project Code and Paper Walkthroughs)](#7-课程项目实战代码与考场纸面演练-course-project-code-and-paper-walkthroughs)
8. [8. 物联网专业结合与跨学科知识联动 (IoT Engineering Context and Cross-Course Links)](#8-物联网专业结合与跨学科知识联动-iot-engineering-context-and-cross-course-links)
9. [9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)](#9-aps-考场高频英文问答速查表-oral-qa-cheat-sheet)

---

## 1. 数据可视化与智能分析基础概述 (Overview and Data Types)

### 1.1 端到端数据分析流水线 (End-to-End Data Analysis Pipeline)
**数据可视化与智能分析 (Data Visualization and Intelligent Analysis)** 的核心目标，是将杂乱无章的**原始数据 (Raw Data)** 转化为直观的**统计图表 (Statistical Charts)** 与可执行的**业务洞察 (Actionable Insights)**。标准工程流程如下：

```text
  [1. 数据读取 (Data Ingestion)]       --> pd.read_csv() / 读取数据库 (Database) 或传感器日志
                  |
                  v
  [2. 数据探查 (Data Inspection)]      --> df.info() / df.describe() / df.isna().sum()
                  |
                  v
  [3. 数据清洗 (Data Cleaning)]        --> 去重 (Deduplication)、缺失值处理 (Imputation)、类型转换 (Casting)
                  |
                  v
  [4. 聚合与变换 (Aggregation)]        --> groupby() 分组统计、特征衍生 (Feature Derivation)、重采样 (Resampling)
                  |
                  v
  [5. 可视化呈现 (Visualization)]      --> Matplotlib (Figure / Axes) 绘制子图与统计图形
                  |
                  v
  [6. 洞察与决策 (Insights & Action)]  --> 发现趋势 (Trend)、相关性 (Correlation) 与异常点 (Outliers)
```

### 1.2 Python 数据分析生态核心库 (Python Data Ecosystem)
* **`NumPy` (Numerical Python)**：提供高性能的多维**同构数组 (Homogeneous Array, `ndarray`)** 与**矢量化矩阵运算 (Vectorized Matrix Operations)**，是整个 Python 数据科学栈的底层基石。
* **`Pandas` (Panel Data)**：构建在 `NumPy` 之上，专注于**表格型异构数据 (Tabular Heterogeneous Data)** 的读取、清洗、过滤与**分组聚合 (Grouping & Aggregation)**。
* **`Matplotlib`**：Python 最核心的底层**绘图库 (Plotting Library)**，通过**面向对象接口 (Object-Oriented API)** 精确控制画布与子图中的每一个视觉元素。
* **`Seaborn`**：基于 `Matplotlib` 封装的高级**统计可视化库 (Statistical Visualization Library)**，一行代码即可绘制**热力图 (Heatmap)**、**分布图 (Distribution Plot)** 与**联合回归图 (Regression Plot)**。

### 1.3 数据类型分类 (Data Types Classification)
选对统计指标与图表类型的第一步，是识别变量属于哪一类**数据类型 (Data Type)**：

| 大类 (Category) | 子类 (Sub-Type) | 定义与特点 (Definition & Characteristics) | 典型例子 (Examples) |
| :--- | :--- | :--- | :--- |
| **定量数据 / 数值型 (Quantitative / Numerical)** | **离散型 (Discrete)** | 只能取可数的整数值，通常来自**计数 (Counting)** | 传感器节点数、每日订单数 (`1, 2, 15`) |
| **定量数据 / 数值型 (Quantitative / Numerical)** | **连续型 (Continuous)** | 可在区间内取任意实数值，通常来自**测量 (Measuring)** | 温度 (`26.4°C`)、电压 (`3.31V`)、商品价格 |
| **定性数据 / 类别型 (Qualitative / Categorical)** | **无序名义型 (Nominal)** | 仅有分类标签，**没有大小或顺序之分** | 设备型号 (`STM32`, `CC2530`)、商品品类 |
| **定性数据 / 类别型 (Qualitative / Categorical)** | **有序型 (Ordinal)** | 类别之间存在**明确的先后或等级顺序** | 风险等级 (`Low < Medium < High`)、满意度评分 |
| **时间序列 (Time-Series)** | **时间戳索引数据 (Timestamp-Indexed)** | 按**时间顺序 (Chronological Order)** 连续采集的数值 | 每秒温湿度采样流 (Sensor Stream)、股票日线 |

> **APS 一句话总结 (Oral Takeaway)**：
> *"This course covers end-to-end data analysis in Python: using Pandas to ingest, clean, and aggregate tabular datasets, and Matplotlib's object-oriented API to visualize trends, comparisons, correlations, and distributions."*

---

## 2. Pandas 核心数据结构与数据选取 (Pandas Core Structures and Indexing)

### 2.1 `Series` vs. `DataFrame` vs. `NumPy ndarray`

| 对比维度 (Dimension) | `NumPy ndarray` | `Pandas Series` | `Pandas DataFrame` |
| :--- | :--- | :--- | :--- |
| **维度与结构 (Shape & Structure)** | $N$ 维**同构数组 (Homogeneous Array)** | **一维带标签数组 (1D Labeled Array)** | **二维异构表格 (2D Heterogeneous Table)**（由多个共享**行索引 (Row Index)** 的 `Series` 组成） |
| **数据类型约束 (Dtype)** | 所有元素必须为**同一数据类型** | 单个 `Series` 内部通常同类型 | **不同列可以拥有不同类型**（如姓名 `string` + 价格 `float`） |
| **索引能力 (Indexing)** | 仅支持整数位置下标 `[0, 1]` | 支持自定义**标签索引 (Label Index)** 与整数位置 | 同时拥有**行索引 (Index)** 与**列名 (Columns)** |

### 2.2 数据加载与快速体检 (Data Ingestion & Quick Inspection)
拿到原始数据集后，首先执行**数据探索体检 (Initial Inspection)**：
* `df = pd.read_csv("sales.csv")`：从 **CSV 文件**加载为 `DataFrame`。
* `df.head(5)` / `df.shape`：查看前 5 行样本与 `(行数, 列数)` 维度。
* `df.info()`：**极关键体检命令**——一次性查看每列的**非空值计数 (Non-Null Count)** 与**数据类型 (Dtype)**，立刻发现“数字列被误读成字符串 `object`”以及哪一列存在缺失值。
* `df.describe()`：一键输出所有数值列的**描述性统计 (Descriptive Statistics)**（`count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max`）。

### 2.3 数据选取核心：`.loc` vs. `.iloc` 与布尔过滤 (Boolean Filtering)
**APS 高频对比问题**：`Pandas` 中 `.loc` 和 `.iloc` 有什么区别？

| 索引方式 (Indexer) | 全称与依据 (Basis) | 切片边界规则 (Slicing Rule) | 代码示例 (Code Example) |
| :--- | :--- | :--- | :--- |
| **`.loc[row_label, col_label]`** | **基于标签的索引 (Label-Based Indexing)** | **闭区间 `[start:end]`**（**包含**终点标签！） | `df.loc[0:2, ["category", "price"]]`（取索引标签 0, 1, 2 三行） |
| **`.iloc[row_pos, col_pos]`** | **基于整数位置的索引 (Integer-Position Indexing)** | **左闭右开 `[start:end)`**（遵循 Python 常规，**不包含**终点下标） | `df.iloc[0:3, 0:2]`（取第 0, 1, 2 行和第 0, 1 列） |

* **布尔条件过滤 (Boolean Indexing / Filtering)**：构造由 `True/False` 组成的**布尔掩码 (Boolean Mask)** 筛选满足条件的行。注意多条件组合必须用括号包裹并用按位运算符 `&` (**与, AND**)、`|` (**或, OR**)、`~` (**非, NOT**)，不能用 Python 的 `and`/`or`：
  ```python
  high_temp = df[(df["temp"] > 30.0) & (df["status"] == "active")]
  ```

> **APS 一句话总结 (Oral Takeaway)**：
> *"Pandas uses 1D `Series` and 2D `DataFrame` structures. For selection, `.loc` uses label-based indexing and includes the end label, whereas `.iloc` uses zero-based integer positions and excludes the end index, while boolean masks filter rows by conditions."*

---

## 3. 数据清洗与预处理实战 (Data Cleaning and Preprocessing)

真实世界的数据集往往充斥着残缺、重复与格式错误（**Dirty Data**）。在课程实验中，**数据清洗 (Data Cleaning)** 主要解决四大问题：

### 3.1 缺失值检测与处理 (Missing Value Detection & Handling)
* **检测 (Detection)**：在 `Pandas` 中缺失值通常记作 **`NaN` (Not a Number)**，用 `df.isna().sum()` 统计每一列的缺失数量。
* **处理策略对比 (Handling Strategies)**：
  1. **删除法 (`df.dropna()`)**：当缺失行占比极小（如 `< 5%`）且随机缺失时直接丢弃；若某列几乎全空可直接删除该列 (`dropna(axis=1)`)。
  2. **填充法 (`df.fillna()`)**：当数据宝贵不能直接删行时，采用**统计量填充 (Statistical Imputation)**：
     * **数值列 (Numerical)**：分布对称用**均值 (`mean`)**；存在明显偏态或**异常值 (Outliers)** 时优先用**中位数 (`median`)**。
     * **类别列 (Categorical)**：使用**众数 (`mode`)** 或单独填为 `"Unknown"`。
     * **时间序列 (Time-Series)**：传感器偶发丢包常用**前向填充 (`ffill`, Forward Fill)**（用上一时刻有效读数补齐）或**线性插值 (`interpolate()`)**。

### 3.2 重复值清理与数据类型修正 (Deduplication & Type Conversion)
* **去重 (Deduplication)**：使用 `df.duplicated().sum()` 检查完全重复行，用 `df = df.drop_duplicates()` 删除重复记录（可传 `subset=["order_id"]` 按主键去重）。
* **安全类型转换 (Safe Type Conversion)**：当原本应为数字的列混入 `"N/A"` 或 `"--"` 导致整列被导入为字符串 `object` 时，直接调用 `.astype(float)` 会直接报错崩溃；工程标准做法是使用：
  ```python
  df["price"] = pd.to_numeric(df["price"], errors="coerce")  # 无法解析的脏字符串强制转为 NaN，再统一填充或删除
  df["timestamp"] = pd.to_datetime(df["timestamp"])          # 将日期字符串解析为标准 Datetime 对象
  ```

### 3.3 异常值检测 (Outlier Detection)
**异常值 (Outliers)** 是指显著偏离其余样本的极端观测值（可能源自传感器电压毛刺或录入错误）：
1. **四分位距法 (Interquartile Range, IQR —— 非参数通用方法)**：计算下四分位数 $Q_1$（25% 分位）与上四分位数 $Q_3$（75% 分位），记 $\text{IQR} = Q_3 - Q_1$。凡是落在以下正常区间之外的点均视为**异常值 (Outliers)**：
   $$[Q_1 - 1.5 \times \text{IQR}, \quad Q_3 + 1.5 \times \text{IQR}]$$
2. **Z-分数法 (Z-Score Method —— 适用于近似正态分布)**：计算每个点距离均值多少个标准差 $z = \frac{x - \mu}{\sigma}$，通常认为 $\lvert z \rvert > 3$ 的点为极端异常点（依据正态分布 **3$\sigma$ 准则 (Three-Sigma Rule)**，约 99.7% 正常数据落在 $[-3\sigma, +3\sigma]$ 内）。

> **APS 一句话总结 (Oral Takeaway)**：
> *"Raw data is always messy, so we inspect missingness with `df.isna().sum()`, drop duplicates with `drop_duplicates()`, safely parse corrupted string numbers via `pd.to_numeric(..., errors='coerce')`, and handle missing values using `dropna()` or `fillna()`."*

---

## 4. 数据聚合、透视与多表合并 (Aggregation, Reshaping and Merging)

### 4.1 `groupby()` 的拆分-应用-合并机制 (Split-Apply-Combine Mechanism)
`df.groupby()` 是 `Pandas` 智能分析的核心引擎，灵感与 SQL `GROUP BY` 完全一致，执行分为三步：

```text
  [原始 DataFrame]         [1. Split 拆分]            [2. Apply 应用]          [3. Combine 合并]
  +----------+-------+     +----------+-------+       mean(price):             +----------+-----------+
  | Category | Price |     | Electro  |  100  |  -->    150                    | Category | Avg_Price |
  | Electro  |  100  | --> | Electro  |  200  |                                +----------+-----------+
  | Book     |   40  |     +----------+-------+                          -->   | Book     |    50     |
  | Electro  |  200  |     | Book     |   40  |  -->    50                     | Electro  |   150     |
  | Book     |   60  |     | Book     |   60  |                                +----------+-----------+
  +----------+-------+     +----------+-------+
```

* **常用聚合写法 (Common Aggregations)**：
  * 单指标：`df.groupby("category")["price"].mean()`
  * 多指标联合聚合 (`.agg()`)：`df.groupby("category")["price"].agg(["count", "mean", "sum", "max"])`

### 4.2 数据透视表 (Pivot Table) 与多表合并 (`merge` vs. `concat`)
* **数据透视表 (`df.pivot_table()`)**：按行、列两个维度进行**交叉汇总 (Cross-Tabulation)**（如行 = 门店城市，列 = 商品品类，值 = 平均销售额）。
* **多表关系连接 (`pd.merge()`)**（对应《数据库》的 `SQL JOIN`）：根据共同的**键列 (Key Column)**（如 `device_id`）横向合并两张表，支持 `how="inner"`（**内连接**，仅保留匹配行）、`how="left"`（**左连接**，保留左表全部行）、`how="right"`（**右连接**）与 `how="outer"`（**全外连接**）。
* **简单堆叠拼接 (`pd.concat()`)**：不按主键匹配，直接沿行轴 (`axis=0`) 上下追加或沿列轴 (`axis=1`) 左右拼合结构相同的表。

### 4.3 时间序列处理 (Time-Series Processing —— 物联网核心技能)
* **重采样 (`resample()`)**：将高频传感器数据按时间窗口降频汇总，例如把每秒一条的温度流转为每小时平均温度：`df.resample("1h")["temp"].mean()`。
* **滚动窗口均值 (Rolling Window / Moving Average)**：`df["temp"].rolling(window=5).mean()` 计算连续 5 个点的**滑动平均值 (Moving Average)**，能有效滤除传感器高频毛刺**噪声 (Noise)**，平滑趋势曲线。

> **APS 一句话总结 (Oral Takeaway)**：
> *"`groupby()` follows a split-apply-combine workflow to compute statistics like `mean()` or `sum()` per category, similar to `GROUP BY` in SQL. We also use `pd.merge()` for relational joins and `rolling().mean()` or `resample()` to smooth and aggregate time-series data."*

---

## 5. Matplotlib 面向对象架构与图表选型体系 (Matplotlib OO Architecture and Chart Selection)

### 5.1 面向对象架构：`Figure` vs. `Axes` vs. `Axis`
APS 面试中如果提到使用 `Matplotlib`，讲出 **`Figure` 与 `Axes` 的层次关系**会立刻显得非常专业：

```text
  +------------------------------------------------------------------+
  | Figure (整张画布 / 窗口容器: plt.subplots() 返回的 fig 对象)      |
  |                                                                  |
  |   +---------------------------+  +---------------------------+   |
  |   | Axes 1 (子图/坐标系 1)     |  | Axes 2 (子图/坐标系 2)     |   |
  |   |  ^ y-Axis (纵轴)           |  |  ^ y-Axis (纵轴)           |   |
  |   |  |   /\_  ax.bar()        |  |  |  |_|_|  ax.hist()      |   |
  |   |  +----------> x-Axis      |  |  +----------> x-Axis      |   |
  |   +---------------------------+  +---------------------------+   |
  +------------------------------------------------------------------+
```

* **`Figure` (画布)**：最外层的整个图形窗口或图片容器，可包含一个或多个子图，负责统一设置整体标题 (`fig.suptitle()`)、画布尺寸 (`figsize`) 与导出图片 (`fig.savefig()`)。
* **`Axes` (子图 / 坐标系)**：**真正画图的区域**！每个 `Axes` 拥有自己独立的 `Axis`（`x` 轴与 `y` 轴）、标题 (`ax.set_title()`)、轴标签 (`ax.set_xlabel()`)、图例 (`ax.legend()`) 与网格 (`ax.grid()`)。
* **面向对象接口 (`OO API`: `fig, ax = plt.subplots(1, 2)`) vs. 状态机接口 (`Pyplot API`: `plt.plot()`)**：
  * `plt.plot()` 依赖全局隐式“当前活动子图”，画单个草图很快，但画多子图大作业容易混乱。
  * **工程推荐 `OO API`**：显式拿到 `fig` 和 `axes` 引用（如 `ax1.bar(...)`, `ax2.hist(...)`），代码清晰可控，直接契合课程实验做法。

### 5.2 APS 核心图表选型对比表 (Chart Selection Matrix)

| 图表类型 (Chart Type) | `Matplotlib` 方法 | 核心适用目的 (Primary Purpose) | 对应数据类型 (Data Type) |
| :--- | :--- | :--- | :--- |
| **折线图 (Line Chart)** | `ax.plot(x, y)` | 展示连续变量随**时间或有序序列的变化趋势 (Time-Series Trend)** | 时间序列 + 连续数值 |
| **柱状图 (Bar Chart)** | `ax.bar(cats, vals)` | 对比不同**离散类别 (Discrete Categories)** 的数值大小或聚合统计量 | 类别变量 + 汇总数值 |
| **散点图 (Scatter Plot)** | `ax.scatter(x, y)` | 观察两个连续变量之间的**相关性 (Correlation)**、聚类簇或**离群点 (Outliers)** | 两个连续数值变量 |
| **直方图 (Histogram)** | `ax.hist(data, bins=20)` | 查看单个连续变量的**频率分布 (Frequency Distribution)**、偏态与集中区间 | 单个连续数值变量 |
| **箱线图 (Boxplot)** | `ax.boxplot(data)` | 一眼展示**五数概括 (Five-Number Summary)**（最小值、$Q_1$、中位数、$Q_3$、最大值）及**异常值 (Outliers)** | 连续变量（常分组对比） |
| **热力图 (Heatmap)** | `sns.heatmap(corr)` | 用颜色深浅呈现二维矩阵数值，最常用于展示多特征**相关系数矩阵 (Correlation Matrix)** | 二维数值矩阵 |

### 5.3 APS 经典对比陷阱：直方图 (Histogram) vs. 柱状图 (Bar Chart)
考官常指着图问：*"Both charts have vertical bars. What is the difference between a Bar Chart and a Histogram?"*

| 对比维度 (Dimension) | 柱状图 (Bar Chart) | 直方图 (Histogram) |
| :--- | :--- | :--- |
| **横轴数据类型 (X-Axis Type)** | **离散类别 (Discrete Categories)**（如 `"Electronics"`, `"Books"`） | **连续数值分箱区间 (Continuous Bins / Intervals)**（如 `0-10`, `10-20`） |
| **纵轴含义 (Y-Axis Meaning)** | 某类别的**具体指标值或均值 (Value / Mean)** | 落入该数值区间内的样本**频数或频率 (Frequency / Count)** |
| **柱子间距与顺序 (Gap & Order)** | 柱子之间**有明显间隙 (Gaps)**；类别柱子的左右顺序通常**可以任意重排** | 柱子之间**紧密相连无间隙 (Touching Bars)**（体现数值连续性）；区间顺序**不可打乱** |

> **APS 一句话总结 (Oral Takeaway)**：
> *"In Matplotlib's object-oriented API, the `Figure` is the whole canvas and each `Axes` is an individual subplot. We use line charts for trends, scatter plots for correlations, bar charts for comparing discrete categories (with gaps), and histograms for visualizing the continuous frequency distribution of a single variable (with touching bins)."*

---

## 6. 探索性数据分析、统计洞察与可视化原则 (EDA, Statistics and Visual Design)

### 6.1 描述性统计：集中趋势与离散程度 (Central Tendency & Dispersion)
在做图表分析前，需要用数字精确概括数据特征：
* **集中趋势 (Measures of Central Tendency)**：
  * **均值 (Mean, $\bar{x}$)**：所有数据之和除以个数。**缺点**：极易被少数极大或极小的**异常值 (Outliers)** 拉偏。
  * **中位数 (Median)**：排序后位于正中间的数值（50% 分位数）。当数据呈**偏态分布 (Skewed Distribution)**（如交易金额、个人收入）或存在异常值时，**中位数比均值更具代表性与稳健性 (Robustness)**。
  * **众数 (Mode)**：出现频次最高的值（常用于**类别型数据 (Categorical Data)**）。
* **离散程度 (Measures of Dispersion)**：
  * **方差 (Variance, $\sigma^2$)** 与**标准差 (Standard Deviation, $\sigma$)**：衡量数据围绕均值的波动幅度（$\sigma$ 与原数据单位相同）。
  * **四分位距 (IQR = $Q_3 - Q_1$)**：衡量中间 50% 核心数据的分布跨度，同样不受极端异常值干扰。

### 6.2 相关性分析与因果陷阱 (Correlation vs. Causation)
* **皮尔逊相关系数 (Pearson Correlation Coefficient, $r$)**：衡量两个连续变量之间的**线性相关程度 (Linear Correlation)**，取值范围 $[-1, +1]$：
  * $r = +1$：**完全正线性相关 (Perfect Positive Linear Correlation)**；
  * $r = -1$：**完全负线性相关 (Perfect Negative Linear Correlation)**；
  * $r = 0$：**无线性相关 (No Linear Correlation)**（注意：可能仍存在强烈的*非线性关系*，如抛物线 $y = x^2$，所以**一定要画散点图确认**！）。
* **APS 经典思辨 —— 相关性不等于因果性 (Correlation Does Not Imply Causation)**：
  * 两个变量高度相关（如“夏天冰淇淋销量”和“溺水人数”呈强正相关），并不代表一个导致了另一个，它们可能共同受第三个**混杂变量 (Confounding Variable)**（如“气温升高”）驱动。

### 6.3 可视化设计原则与常见误导陷阱 (Visual Design Principles & Pitfalls)
1. **避免截断纵轴 (Avoid Truncated Y-Axis)**：绘制**柱状图 (Bar Chart)** 对比总量时，纵轴必须从 `0` 开始，否则微小差距会在视觉上被夸大数倍造成误导。
2. **拒绝 3D 饼图畸变 (Avoid 3D Pie Distortion)**：人眼对角度/面积的判断远不如对长度精准，3D 透视会让前景扇区显得比实际占比更大；对比多个类别优先用**水平或垂直柱状图 (Bar Chart)**。
3. **最大化数据墨水比 (Maximize Data-Ink Ratio)**：剔除冗余边框、花哨背景纹理，保留清晰的**图表标题 (Title)**、**带单位的坐标轴标签 (Axis Labels with Units)**、**网格线 (Grid)** 与**色盲友好配色 (Colorblind-Safe Palette)**。

> **APS 一句话总结 (Oral Takeaway)**：
> *"During Exploratory Data Analysis, we prefer the Median and IQR over the Mean when data is skewed by outliers, measure linear relationships with Pearson's correlation coefficient—remembering that correlation does not imply causation—and keep charts honest by starting bar-chart y-axes at zero."*

---

## 7. 课程项目实战代码与考场纸面演练 (Course Project Code and Paper Walkthroughs)

### 7.1 课程大作业完整端到端脚本 (Course Project End-to-End Python Code)
严格对应 `drafts/App_Layer/data_visualization.md` 中的**商业数据集清洗与双子图分析项目 (Commercial Dataset Cleaning & Dual-Subplot Analysis Project)**：

```python
import pandas as pd
import matplotlib.pyplot as plt

# 1. 数据读取与探查 (Step 1: Ingestion & Inspection)
df = pd.read_csv("commercial_data.csv")
print(df.info())
print("Missing values:\n", df.isna().sum())

# 2. 数据清洗 (Step 2: Cleaning)
df = df.drop_duplicates()
df["price"] = pd.to_numeric(df["price"], errors="coerce")  # 非法字符串安全转为 NaN
df["price"] = df["price"].fillna(df["price"].median())     # 用中位数填充缺失价格，抗偏态异常值

# 3. 分组聚合 (Step 3: Aggregation)
category_sales = df.groupby("category")["price"].mean().sort_values(ascending=False)

# 4. 面向对象双子图可视化 (Step 4: Object-Oriented Visualization)
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

# 子图 1: 柱状图对比各类别平均销售额 (Bar chart for category comparison)
ax1.bar(category_sales.index, category_sales.values, color="steelblue")
ax1.set_title("Average Sales by Category")
ax1.set_xlabel("Product Category")
ax1.set_ylabel("Average Price ($)")
ax1.grid(axis="y", linestyle="--", alpha=0.6)

# 子图 2: 直方图观察交易金额分布 (Histogram for transaction distribution)
ax2.hist(df["price"], bins=20, color="coral", edgecolor="black")
ax2.set_title("Transaction Amount Distribution")
ax2.set_xlabel("Price ($)")
ax2.set_ylabel("Frequency")
ax2.grid(axis="y", linestyle="--", alpha=0.6)

plt.tight_layout()
plt.show()
```

### 7.2 考场纸面手推演练 A：脏数据清洗与 `groupby` 跟踪 (Hand-Tracing Dirty Data Cleaning)
> **模拟考题**：假设考官在纸上写出如下 5 行原始 CSV 数据 `df`，要求你口述并写出经过清洗与 `df.groupby("category")["price"].mean()` 后的最终结果：

```text
  原始表 df (Raw Table):
  +----+----------+--------+
  | id | category | price  |
  +----+----------+--------+
  |  1 | Sensor   | "20"   |
  |  1 | Sensor   | "20"   |  <-- (1) 完全重复行 (Duplicate Row)
  |  2 | Sensor   | "N/A"  |  <-- (2) 非法字符串 (Invalid String)
  |  3 | MCU      | "40"   |
  |  4 | MCU      | NaN    |  <-- (3) 缺失值 (Missing Value)
  +----+----------+--------+
```

1. **去重 (`drop_duplicates()`)**：删去第 2 行重复的 `id=1`，剩 4 行。
2. **安全转数值 (`pd.to_numeric(..., errors="coerce")`)**：`"20" -> 20.0`，`"N/A" -> NaN`，`"40" -> 40.0`。此时有效数值只有 `[20.0, 40.0]`。
3. **中位数填充 (`fillna(df["price"].median())`)**：有效价格的中位数为 $(20.0 + 40.0) / 2 = 30.0$，故 `id=2` 与 `id=4` 的 `NaN` 均被填补为 `30.0`。
4. **分组求均值 (`groupby("category")["price"].mean()`)**：
   * `Sensor` 组：`[20.0, 30.0]` $\rightarrow$ 均值 = **25.0**
   * `MCU` 组：`[40.0, 30.0]` $\rightarrow$ 均值 = **35.0**

### 7.3 考场纸面画图演练 B：手绘箱线图 (Sketching a Boxplot on Scratch Paper)
如果考官让你画出**箱线图 (Boxplot)** 并标出各条横线的统计学含义，直接画出如下标注图即可：

```text
     *   <-- 异常值 (Outlier: > Q3 + 1.5*IQR)
     |
    ---  <-- 上须末端 (Upper Whisker / Max within fence)
     |
  +-----+ <-- Q3 (75% 上四分位数, Upper Quartile)
  |=====| <-- Median (50% 中位数)          <-- 箱体高度 = IQR (Q3 - Q1)
  +-----+ <-- Q1 (25% 下四分位数, Lower Quartile)
     |
    ---  <-- 下须末端 (Lower Whisker / Min within fence)
```

---

## 8. 物联网专业结合与跨学科知识联动 (IoT Engineering Context and Cross-Course Links)

### 8.1 物联网工程 (IoT Engineering) 中的智能分析应用
1. **传感器时序数据清洗与去噪 (Sensor Time-Series Cleaning & Denoising)**：通过 **ZigBee / Wi-Fi** 传回的原始温湿度或电压流常伴有丢包 (`NaN`) 与瞬间干扰毛刺（**异常值 (Outliers)**），可用 `ffill()` 前向补齐丢包，再用 `rolling(window=5).mean()` 做**滑动平均滤波 (Moving Average Filtering)** 后以 `ax.plot()` 画出平滑变化曲线。
2. **离线分析 vs. Web 前端看板 vs. 嵌入式本地界面（三层联动）**：

| 可视化方案 (Visualization Layer) | 核心工具 (Tools) | 适用定位与优劣 (Role & Trade-offs) |
| :--- | :--- | :--- |
| **离线智能分析 (Offline Analysis)** | **Python (`Pandas` + `Matplotlib`)** | **本课程核心**：适合对历史 CSV/数据库日志做深度**数据清洗 (Cleaning)**、**探索性数据分析 (EDA)** 与统计出图 |
| **实时云端监控 (Real-Time Web Dashboard)** | **前端技术 (HTML/CSS/JS, ECharts)** + **ThingsBoard** | 用于在浏览器中展示设备**在线实时波形 (Live Telemetry)** 与全局告警 |
| **嵌入式本地屏显 (Embedded Local GUI)** | **LVGL 图表控件 (LVGL Chart Widget)** on **ARM MCU** | 直接在无网络环境的工业设备屏幕上实时刷新小规模波形（受限于几十 KB **SRAM**） |

### 8.2 成绩单跨课程联动地图 (Cross-Course Integration Map)
* **《Python 程序设计 (Python Programming)》**：提供列表/字典、文件读写与函数封装语法基础。
* **《数据库系统概论 (Introduction to Database Systems)》**：`Pandas` 的 `groupby()` 对应 SQL `GROUP BY`，`pd.merge()` 对应 SQL `INNER / LEFT JOIN`。
* **《基于 Python 的机器学习 (Python-Based Machine Learning)》**：**数据清洗与可视化 (EDA)** 是训练任何机器学习模型前必不可少的第 1 步——先看清分布、剔除脏数据并做特征相关性分析，再送入 `scikit-learn` 建模。
* **《概率论与数理统计 (Probability Theory and Mathematical Statistics)》**：提供**均值 (Mean)**、**方差 (Variance)**、**分位数 (Quantile)**、**正态分布 (Gaussian Distribution)** 与**相关系数 (Correlation Coefficient)** 的统计理论依据。

> **APS 一句话总结 (Oral Takeaway)**：
> *"In IoT Engineering, Pandas and Matplotlib bridge raw sensor logs and Machine Learning: we clean dropped packets with `ffill()` or `fillna()`, smooth sensor noise with rolling averages, check feature correlations before training models, and complement real-time web dashboards or LVGL embedded charts with deep offline analysis."*

---

## 9. APS 考场高频英文问答速查表 (Oral Q&A Cheat Sheet)

| 高频问题 (Examiner's Question) | 考场核心回答思路 (Key Answer in English) |
| :--- | :--- |
| **1. What did you learn in Data Visualization?** | *"We learned end-to-end data analysis in Python: using Pandas for data ingestion, cleaning, filtering, and aggregation, and using Matplotlib's object-oriented API to build subplots and choose appropriate charts for trends, comparisons, correlations, and distributions."* |
| **2. Difference between `Series` and `DataFrame`?** | *"A `Series` is a 1D labeled array holding a single column of one data type, whereas a `DataFrame` is a 2D table made of multiple `Series` sharing an index, where different columns can have different types."* |
| **3. Difference between `.loc` and `.iloc`?** | *"`.loc` selects data by row and column labels and includes the end label in slices. `.iloc` selects by integer positions (0-based) and excludes the end index, following standard Python slicing."* |
| **4. How do you handle dirty or missing data in Pandas?** | *"First I inspect missing counts with `df.isna().sum()` and remove duplicates via `drop_duplicates()`. For numeric strings like `'N/A'`, I use `pd.to_numeric(..., errors='coerce')` to convert invalid entries to `NaN`, then either drop rows with `dropna()` or impute them using `fillna()` with the mean, median, or forward-fill for time series."* |
| **5. Explain `groupby()` in Pandas.** | *"`groupby()` works like SQL's `GROUP BY` using a split-apply-combine process: it splits the table into groups by a category, applies an aggregation function like `mean()`, `sum()`, or `count()`, and combines the results into a summary table."* |
| **6. Explain `Figure` vs. `Axes` in Matplotlib.** | *"In Matplotlib's object-oriented architecture, the `Figure` is the entire window or canvas, while `Axes` are the individual subplots inside it where data, titles, axis labels, and legends are actually drawn."* |
| **7. How do you choose the right chart type?** | *"I use `ax.plot()` for time-series trends, `ax.bar()` to compare discrete categories, `ax.scatter()` to inspect correlations between two numerical variables, `ax.hist()` to check a variable's distribution, and `ax.boxplot()` to view quartiles and outliers."* |
| **8. Difference between a Bar Chart and a Histogram?** | *"A bar chart compares discrete categories and has gaps between bars that can be reordered. A histogram visualizes the frequency distribution of a continuous variable grouped into numerical bins, so its bars touch each other and cannot be reordered."* |
| **9. Mean vs. Median: when do you prefer Median?** | *"The Mean is sensitive to extreme outliers, whereas the Median is the middle value and stays robust when the data is skewed, such as transaction prices or sensor spikes."* |
| **10. What is Correlation vs. Causation?** | *"Pearson correlation measures the strength and direction of a linear relationship between two variables from -1 to +1. However, correlation does not imply causation—two variables can move together because of a hidden third confounding factor."* |
| **11. Walk through your course project.** | *"We analyzed a raw commercial CSV dataset: I loaded it with `pd.read_csv()`, checked `df.info()`, removed duplicates, parsed string prices via `pd.to_numeric()`, and filled blanks with `fillna()`. Then I grouped by category to compute average sales and used `plt.subplots()` to plot a category bar chart alongside a transaction price histogram."* |
| **12. How does this course connect to IoT and ML?** | *"IoT sensors produce noisy time-series streams; we use Pandas to clean missing readings and smooth spikes with rolling averages, then visualize distributions and correlations as Exploratory Data Analysis before feeding clean features into `scikit-learn` models."* |

### 超纲与深水区问题优雅挡回话术 (Scope Boundary Deflection)
如果审核官追问企业级 BI 引擎底层调度、`D3.js` 底层渲染细节或高维非线性流形降维（如 `t-SNE` / `UMAP`）的数学公式推导，严格使用**“先守住核心工程概念 + 再引向 Python 数据分析与物联网实践边界”**话术：

> *"Dimensionality-reduction visualizations like t-SNE or PCA project high-dimensional features into 2D or 3D space so patterns can be inspected visually, and interactive BI tools automate dashboard rendering. In our 3-credit `Data Visualization and Intelligent Analysis` course, we focused on building clean Python pipelines with Pandas for preprocessing and aggregation, and Matplotlib's object-oriented `Figure`/`Axes` API to perform Exploratory Data Analysis rather than implementing WebGL rendering engines or manifold optimization proofs from scratch."*
