# CH8 随机向量与多元分布

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 8.1 随机向量

### 定义

**随机向量** $\mathbf{X} = (X_1, X_2, \ldots, X_d)^T$ 是多个随机变量的组合

### 联合分布

- **离散**：联合概率质量函数 $f(x_1, \ldots, x_d) = P(X_1=x_1, \ldots, X_d=x_d)$
- **连续**：联合概率密度函数 $f(x_1, \ldots, x_d)$，满足 $\int \cdots \int f = 1$

### 边缘分布

$$f_{X}(x) = \int_{-\infty}^{\infty} f_{X,Y}(x,y) \, dy$$

从联合分布中"积分掉"其他变量得到单个变量的分布。

---

## 8.2 随机变量的独立性

$X$ 和 $Y$ **独立** ⟺

$$f_{X,Y}(x,y) = f_X(x) \cdot f_Y(y) \quad \forall x, y$$

等价于：$F_{X,Y}(x,y) = F_X(x) \cdot F_Y(y)$

### 独立性的推论

- $E(XY) = E(X) \cdot E(Y)$
- $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)$

---

## 8.3 卷积 (Faltung)

### 和的分布

若 $Z = X + Y$，则 $Z$ 的分布为 $X$ 和 $Y$ 分布的**卷积**：

$$f_Z(z) = \int_{-\infty}^{\infty} f_X(x) \cdot f_Y(z-x) \, dx$$

### 重要结果

| 分布之和 | 结果 |
|----------|------|
| $X \sim \mathcal{B}(n_1, \pi) + Y \sim \mathcal{B}(n_2, \pi)$ | $\mathcal{B}(n_1+n_2, \pi)$ |
| $X \sim \mathcal{P}(\lambda_1) + Y \sim \mathcal{P}(\lambda_2)$ | $\mathcal{P}(\lambda_1+\lambda_2)$ |
| $X \sim \mathcal{N}(\mu_1, \sigma_1^2) + Y \sim \mathcal{N}(\mu_2, \sigma_2^2)$ | $\mathcal{N}(\mu_1+\mu_2, \sigma_1^2+\sigma_2^2)$ |

---

## 8.4 条件分布与条件密度

### 条件密度

$$f_{X|Y}(x|Y=y) = \frac{f_{X,Y}(x,y)}{f_Y(y)}$$

### 条件矩 ⭐

$$E(X|Z=z) = \begin{cases} \sum_{x} x \cdot P(X=x|Z=z) & \text{离散} \\ \int x \cdot f_{X|Z}(x|Z=z) \, dx & \text{连续} \end{cases}$$

$$\text{Var}(X|Z=z) = E[(X - E(X|Z=z))^2 | Z=z]$$

> 注意区分：$E(X|Z=z)$ 是具体数值，$E(X|Z)$ 是随机变量

---

## 8.5 迭代期望定律 ⭐

$$E[E(g(X)|Z)] = E(g(X))$$

特例：$E[E(X|Z)] = E(X)$

> 内层条件期望的结果再对 $Z$ 取期望，等于直接对 $X$ 取期望

---

## 8.6 全方差定律

$$\text{Var}(X) = E[\text{Var}(X|Z)] + \text{Var}[E(X|Z)]$$

> **总方差 = 组内方差的期望 + 组间方差的方差**
>
> 类似于分层抽样中的方差分解

---

## 8.7 多元正态分布 ⭐

### 二元正态

$(X, Y) \sim \mathcal{N}_2(\boldsymbol{\mu}, \boldsymbol{\Sigma})$

五个参数：$\mu_X, \mu_Y, \sigma_X^2, \sigma_Y^2, \rho$

$$\boldsymbol{\mu} = \begin{pmatrix} \mu_X \\ \mu_Y \end{pmatrix}, \quad \boldsymbol{\Sigma} = \begin{pmatrix} \sigma_X^2 & \rho\sigma_X\sigma_Y \\ \rho\sigma_X\sigma_Y & \sigma_Y^2 \end{pmatrix}$$

### d 维正态

$$\mathbf{X} \sim \mathcal{N}_d(\boldsymbol{\mu}, \boldsymbol{\Sigma})$$

$$f(\mathbf{x}) = \frac{1}{\sqrt{(2\pi)^d |\boldsymbol{\Sigma}|}} \exp\left(-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^T \boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right)$$

**特殊性质**：对于多元正态分布，不相关 ⟺ 独立

---

💡 **总结**：随机向量将单变量分析扩展到多变量情形。联合分布完整描述变量间的关系，边缘分布和条件分布从不同角度提取信息。迭代期望定律和全方差定律是条件期望的核心工具。多元正态分布是最重要的联合分布，在正态假设下不相关即独立。
