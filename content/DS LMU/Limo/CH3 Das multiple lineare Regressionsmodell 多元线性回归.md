### - 3.1 模型定义

##### 1. 矩阵表示

> $$Y_i = \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \ldots + \beta_p x_{ip} + \varepsilon_i$$
> $$Y = X\beta + \varepsilon$$

其中：
- $Y \in \mathbb{R}^n$：响应向量
- $X \in \mathbb{R}^{n \times (p+1)}$：设计矩阵（含截距列）
- $\beta \in \mathbb{R}^{p+1}$：参数向量
- $\varepsilon \in \mathbb{R}^n$：误差向量

---

##### 2. 模型假设

| 假设 | 内容 |
|------|------|
| (2.2) $E(\varepsilon) = 0$ | 零均值 |
| (2.3) $V(\varepsilon_i) = \sigma^2$ | 同方差 |
| (2.4) $\{\varepsilon_i\}$ 独立 | 独立误差 |
| (2.5) $\varepsilon \sim N(0, \sigma^2 I)$ | 正态性（含以上全部） |

---

##### 3. 参数解释

- $x_k$ 增加 1 单位 → $Y$ 平均增加 $\beta_k$ 单位（**控制其他变量不变**）
- $\beta_k$：在考虑其他变量（"混杂因子校正"）后的**偏效应**

### - 3.2 KQ 估计量

##### 1. 定义与解析解

> $$\hat{\beta} = \arg\min_{\beta}(Y - X\beta)'(Y - X\beta) = (X'X)^{-1}X'Y$$

- 存在条件：$X'X$ 可逆（$\text{rg}(X) = p+1$）
- 残差：$\hat{\varepsilon} = Y - X\hat{\beta}$
- 正规方程：$X'\hat{\varepsilon} = 0$

---

##### 2. 乘积和矩阵

> $$X'X = \begin{pmatrix} n & \sum x_{i1} & \cdots & \sum x_{ip} \\ \sum x_{i1} & \sum x_{i1}^2 & \cdots & \sum x_{i1}x_{ip} \\ \vdots & & \ddots & \vdots \\ \sum x_{ip} & \cdots & & \sum x_{ip}^2 \end{pmatrix}$$

### - 3.3 KQ 估计量的性质

##### 1. 无偏性

> $$E(\hat{\beta}) = \beta$$

---

##### 2. 协方差矩阵

> $$V(\hat{\beta}) = \sigma^2(X'X)^{-1}$$

---

##### 3. 正态性

> $$\hat{\beta} \sim N(\beta, \sigma^2(X'X)^{-1})$$

### - 3.4 Hat 矩阵与残差矩阵

##### 1. 定义

> $$P := X(X'X)^{-1}X' \quad \text{（Hat 矩阵）}$$
> $$Q := I - P \quad \text{（残差矩阵）}$$

- $\hat{Y} = PY$，$\hat{\varepsilon} = QY = Q\varepsilon$

---

##### 2. 性质

| 性质 | 含义 |
|------|------|
| $P' = P,\; P^2 = P$ | 对称幂等（投影矩阵） |
| $Q' = Q,\; Q^2 = Q$ | 对称幂等 |
| $PQ = QP = 0$ | 相互正交 |
| $P^2 = P$ | 重复回归得相同结果 |
| $PQ = 0$ | 对残差做回归得零 |

---

##### 3. 几何解释

- KQ 估计是将 $Y$ **正交投影**到 $X$ 列向量张成的子空间
- $\hat{Y}$ 在子空间内，$\hat{\varepsilon}$ 与子空间正交

### - 3.5 $\sigma^2$ 的估计

##### 1. 无偏估计

> $$\hat{\sigma}^2 = \frac{1}{n-(p+1)}\hat{\varepsilon}'\hat{\varepsilon} = \frac{1}{n-p'}\sum\hat{\varepsilon}_i^2$$

- $p' = p + 1$（含截距的参数总数）

---

##### 2. 证明思路

$$E(\hat{\varepsilon}'\hat{\varepsilon}) = E(\varepsilon' Q' Q \varepsilon) = \sigma^2 \cdot \text{tr}(Q) = \sigma^2(n - p')$$

### - 3.6 Gauss-Markov 定理

> 在假设 $E(\varepsilon) = 0$，$V(\varepsilon) = \sigma^2 I$ 下，KQ 估计量 $\hat{\beta}$ 是 **BLUE**（最佳线性无偏估计量）—— 在所有线性无偏估计中**方差最小**。

### - 3.7 一致性与渐近正态性

##### 1. 弱一致性

> $$\hat{\beta}^{(n)} \xrightarrow{P} \beta$$

- 条件：$\lim_{n\to\infty}(X_n'X_n)^{-1} = 0$

---

##### 2. 渐近正态性

> $$\sigma^{-1}(X_n'X_n)^{1/2}(\hat{\beta}^{(n)} - \beta) \xrightarrow{d} N(0, I)$$

- 大样本下可用正态近似代替 t 分布
- F 检验渐近等价于 $\chi^2$ 检验

---

**💡 总结：**

多元线性回归将简单线性回归推广到多变量情形。矩阵表示 $Y = X\beta + \varepsilon$ 统一了计算框架。KQ 估计量 $\hat{\beta} = (X'X)^{-1}X'Y$ 在 Gauss-Markov 意义下是最优线性无偏估计。Hat 矩阵 $P$ 提供了投影视角，残差矩阵 $Q$ 用于诊断。参数 $\beta_k$ 的解释需注意"控制其他变量"这一关键前提。
