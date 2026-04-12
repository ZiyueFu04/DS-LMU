### - A.1 Background: Measurement- and Probability Theory 测度论与概率论背景

- 概率空间的数学基础：$(\Omega, \mathcal{F}, P)$
- $\sigma$-代数、可测函数
- 为严格的概率推理提供数学基础

### - A.2 Notation and Background 记号与背景

| 符号 | 含义 |
|------|------|
| $Y$ | 随机变量（大写） |
| $y$ | 观测值（小写） |
| $F(\cdot)$ | 分布函数 |
| $f(\cdot)$ | 密度函数 |
| $E(Y)$ | 期望 |
| $\text{Var}(Y)$ | 方差 |
| $\xrightarrow{d}$ | 依分布收敛 |
| $\xrightarrow{p}$ | 依概率收敛 |
| i.i.d. | 独立同分布 |

### - A.3-A.4 Common Distributions 常见分布

| 分布 | 记号 | 参数 | 支撑 | 应用场景 |
|------|------|------|------|----------|
| **正态分布** | $N(\mu, \sigma^2)$ | $\mu \in \mathbb{R}, \sigma^2 > 0$ | $\mathbb{R}$ | 连续数据建模 |
| **二项分布** | $Bin(n, \pi)$ | $n \in \mathbb{N}, \pi \in [0,1]$ | $\{0,1,\ldots,n\}$ | 成功次数 |
| **泊松分布** | $Poi(\lambda)$ | $\lambda > 0$ | $\mathbb{N}_0$ | 稀有事件计数 |
| **指数分布** | $Exp(\lambda)$ | $\lambda > 0$ | $\mathbb{R}_+$ | 等待时间 |
| **Gamma 分布** | $Gamma(\alpha, \beta)$ | $\alpha, \beta > 0$ | $\mathbb{R}_+$ | 方差建模 |
| **Beta 分布** | $Beta(\alpha, \beta)$ | $\alpha, \beta > 0$ | $[0,1]$ | 概率的先验 |
| **均匀分布** | $Unif(a, b)$ | $a < b$ | $[a,b]$ | 基础采样 |
| **t 分布** | $t_\nu$ | $\nu > 0$ | $\mathbb{R}$ | 小样本推断 |
| $\chi^2$ 分布 | $\chi^2_k$ | $k \in \mathbb{N}$ | $\mathbb{R}_+$ | 方差检验、似然比 |

### - A.5 The Exponential Family 指数族

##### 1. 定义

分布族 $f(y; \theta)$ 属于**指数族**，如果密度/概率函数可写为：

$$f(y; \theta) = h(y) \exp\{\eta(\theta)^\top T(y) - A(\theta)\}$$

- $h(y)$：基础度量
- $\eta(\theta)$：自然参数
- $T(y)$：充分统计量
- $A(\theta)$：配分函数（归一化常数）

---

##### 2. 常见指数族成员

正态分布、二项分布、泊松分布、Gamma 分布、Beta 分布等都属于指数族。

> **重要性**：指数族分布具有优美的理论性质，MLE 理论在此框架下最为完善。

### - A.6 Limiting Distributions and Inequalities 极限定理与不等式

##### A.6.1 Cauchy-Schwarz 不等式

$$E(|XY|) \leq \sqrt{E(X^2)} \cdot \sqrt{E(Y^2)}$$

##### A.6.2 Markov 不等式

$$P(|X| \geq a) \leq \frac{E(|X|)}{a}, \quad a > 0$$

**推论 — Chebyshev 不等式**：

$$P(|X - \mu| \geq k\sigma) \leq \frac{1}{k^2}$$

### - A.7 Fisher Regular Fisher 正则性

Fisher 正则分布族要求：
1. 参数空间 $\Theta$ 为开集
2. 支撑不依赖于参数
3. 积分与微分可交换
4. Fisher 信息矩阵正定

这些条件保证了 MLE 理论（渐近正态性、Cramér-Rao 下界等）的适用性。

---

**💡 总结：**

附录提供了全书的数学基础：概率论记号、常见分布族、指数族理论、以及大数定律和中心极限定理所需的不等式。Fisher 正则性条件是最大似然理论成立的技术前提。
