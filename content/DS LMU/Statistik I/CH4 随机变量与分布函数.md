# CH4 随机变量与分布函数

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 4.1 随机变量的概念

### 定义

**随机变量 (Zufallsvariable)**：从样本空间 $\Omega$ 到实数 $\mathbb{R}$ 的映射

$$X: \Omega \to \mathbb{R}$$

### 分类

| 类型 | 支撑集 | 示例 |
|------|--------|------|
| **离散随机变量** | 有限或可数集 | 骰子点数、患病人数 |
| **连续随机变量** | 不可数集（区间） | 身高、温度 |

---

## 4.2 离散随机变量

### 概率质量函数 (PMF)

$$f(x) = P(X = x), \quad x \in T_X$$

性质：
- $f(x) \geq 0 \quad \forall x$
- $\sum_{x \in T_X} f(x) = 1$

### 累积分布函数 (CDF)

$$F(x) = P(X \leq x) = \sum_{y \leq x} f(y)$$

---

## 4.3 连续随机变量

### 概率密度函数 (PDF)

$$P(X \in [a,b]) = \int_a^b f(x) \, dx$$

性质：
- $f(x) \geq 0$
- $\int_{-\infty}^{\infty} f(x) \, dx = 1$
- $P(X = x) = 0$（单点概率为零）

### 累积分布函数

$$F(x) = P(X \leq x) = \int_{-\infty}^{x} f(t) \, dt$$

$$f(x) = F'(x)$$

---

## 4.4 分布函数的性质 ⭐

不论离散还是连续，CDF $F(x)$ 满足：

1. **单调不减**：$x_1 < x_2 \Rightarrow F(x_1) \leq F(x_2)$
2. **右连续**：$\lim_{x \to x_0^+} F(x) = F(x_0)$
3. **边界**：$\lim_{x \to -\infty} F(x) = 0$，$\lim_{x \to +\infty} F(x) = 1$

### 分位数

$$\tilde{x}_p = F^{-1}(p) = \inf\{x : F(x) \geq p\}$$

- 中位数：$\tilde{x}_{0.5}$
- 四分位数：$\tilde{x}_{0.25}$（Q1），$\tilde{x}_{0.75}$（Q3）

---

## 4.5 期望值与方差 ⭐

### 期望值 (Erwartungswert)

| 类型 | 公式 |
|------|------|
| 离散 | $E(X) = \sum_{x \in T_X} x \cdot f(x)$ |
| 连续 | $E(X) = \int_{-\infty}^{\infty} x \cdot f(x) \, dx$ |

### 方差 (Varianz)

$$\text{Var}(X) = E[(X - E(X))^2] = E(X^2) - [E(X)]^2$$

### 标准差 (Standardabweichung)

$$\sigma_X = \sqrt{\text{Var}(X)}$$

### 线性变换

$$E(aX + b) = a \cdot E(X) + b$$

$$\text{Var}(aX + b) = a^2 \cdot \text{Var}(X)$$

---

## 4.6 经验分布函数 (ECDF)

$$F_n(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbb{1}(X_i \leq x)$$

- 每个观测值处的**阶跃函数**
- 阶跃高度 = $1/n$
- 随样本量增大，ECDF 收敛到真实分布函数

---

## 4.7 常用不等式

### Markov 不等式

$$P(|X| \geq a) \leq \frac{E(|X|)}{a}$$

### Chebyshev 不等式

$$P(|X - \mu| \geq k\sigma) \leq \frac{1}{k^2}$$

> 不依赖具体分布，给出了偏离均值的概率上界

---

💡 **总结**：随机变量将随机现象数量化。离散变量用概率质量函数描述，连续变量用概率密度函数描述，两者统一于累积分布函数。期望值衡量中心位置，方差衡量离散程度。ECDF 是样本对总体分布的估计，是统计推断的基础工具。
