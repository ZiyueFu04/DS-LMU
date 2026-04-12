### - 8.1 广义线性模型

##### 1. 异方差模型

> $$Y = X\beta + \varepsilon, \quad \varepsilon \sim N(0, \sigma^2 V)$$

- $V = \text{diag}(v_1, v_2, \ldots, v_n)$：已知方差结构矩阵
- 权重矩阵：$W = V^{-1}$

---

##### 2. 模型变换

> $$Y^* = W^{1/2}Y, \quad X^* = W^{1/2}X, \quad \varepsilon^* = W^{1/2}\varepsilon$$

- 变换后模型：$Y^* = X^*\beta + \varepsilon^*$，$\varepsilon^* \sim N(0, \sigma^2 I)$
- 将异方差问题**化为标准线性模型**

### - 8.2 加权最小二乘 (WLS)

##### 1. WLS 估计量

> $$\hat{\beta}_W = (X'V^{-1}X)^{-1}X'V^{-1}Y$$

- 等价于最小化**加权残差平方和**：
> $$\sum_{i=1}^{n}\frac{1}{v_i}(Y_i - x_i'\beta)^2$$

---

##### 2. 方差估计

> $$\hat{\sigma}^2 = \frac{\hat{\varepsilon}'V^{-1}\hat{\varepsilon}}{n - p'}$$

---

##### 3. 性质

> $$E(\hat{\beta}_W) = \beta, \quad V(\hat{\beta}_W) = \sigma^2(X'V^{-1}X)^{-1}$$

### - 8.3 广义最小二乘 (GLS)

##### 1. 一般方差结构

> $$\varepsilon \sim N(0, \sigma^2 V), \quad V \in \mathbb{R}^{n \times n} \text{（任意正定矩阵）}$$

- GLS 估计量形式与 WLS 相同：$\hat{\beta}_W = (X'V^{-1}X)^{-1}X'V^{-1}Y$

---

##### 2. 广义 Gauss-Markov 定理

> 在 $V$ 已知时，$\hat{\beta}_W$ 是 **BLUE**

### - 8.4 常见方差结构

| 结构 | 形式 | 适用场景 |
|------|------|---------|
| **分组异方差** | $V = \text{diag}(v_1, \ldots, v_g)$ | 各组方差不同 |
| **AR(1)** | $V_{ij} = \rho^{|i-j|}$ | 时间序列 |
| **块对角** | $V = \text{blockdiag}(V_1, \ldots, V_g)$ | 纵向数据 |
| **对称** | 交换相关结构 | 混合模型 |

### - 8.5 AR(1) 结构

##### 1. 自回归误差

> $$\varepsilon_i = \rho\varepsilon_{i-1} + \eta_i$$

- $\text{Var}(\varepsilon_1) = \sigma^2/(1-\rho^2)$，$\eta_i$ 独立方差 $\sigma^2$

> $$V = \frac{\sigma^2}{1-\rho^2}\begin{pmatrix} 1 & \rho & \rho^2 & \cdots \\ \rho & 1 & \rho & \cdots \\ \rho^2 & \rho & 1 & \cdots \\ \vdots & & & \ddots \end{pmatrix}$$

### - 8.6 ML 与 REML 估计

##### 1. 对数似然

> $$l(\beta, \vartheta) = -\frac{1}{2}(\ln|V(\vartheta)| + (Y - X\beta)'V^{-1}(\vartheta)(Y - X\beta))$$

- $\vartheta$：方差结构参数

---

##### 2. ML 估计

- 对 $\beta$：$\hat{\beta}(\vartheta) = (X'V^{-1}(\vartheta)X)^{-1}X'V^{-1}(\vartheta)Y$
- Profile 似然 → 对 $\vartheta$ 最大化

---

##### 3. REML（约束最大似然）

> $$l_R(\vartheta) = l(\vartheta) - \frac{1}{2}\ln|X'V^{-1}(\vartheta)X|$$

- REML 对 $\sigma^2$ 的估计是**无偏的**
- 在简单线性模型中，REML = 无偏估计

---

##### 4. 推断

- $\hat{\beta}(\hat{\vartheta})$ 渐近正态
- 实践中用**近似 t 检验和 F 检验**
- 自由度需要估计

---

**💡 总结：**

当误差项存在异方差或相关性时，普通 KQ 不再是最优的。加权最小二乘 (WLS) 处理异方差，广义最小二乘 (GLS) 处理一般方差结构。关键步骤是：设定方差结构 $V(\vartheta)$ → 用 ML/REML 估计 $\vartheta$ → 计算 GLS 估计 $\hat{\beta}$。AR(1) 结构常用于时间序列，块对角结构常用于纵向数据。REML 优于 ML，因为它对方差参数提供无偏估计。
