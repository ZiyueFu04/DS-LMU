
### - 附录 · 特殊分布 Spezielle Verteilungen

##### 1. 罐模型 (Urnenmodelle)

罐模型将基本抽样场景抽象为"从装球的罐子中抽取球"：

**有放回抽样 (Ziehen mit Zurücklegen)**：
- 总体 $G = \{1, \ldots, N\}$，抽取 $n$ 次，每次抽后放回
- $\Omega = \{(\omega_1, \ldots, \omega_n) \mid \omega_j \in \{1, \ldots, N\}\}$，同一元素可重复
- $|\Omega| = N^n$

**无放回抽样 (Ziehen ohne Zurücklegen)**：
- 抽取 $n$ 次但不放回
- $\Omega = \{(\omega_1, \ldots, \omega_n) : \omega_j \in \{1, \ldots, N\}, \omega_j \neq \omega_i \text{ für } i \neq j\}$
- $|\Omega| = \frac{N!}{(N-n)!}$

**无放回、不考虑顺序**：
- $|\Omega| = \binom{N}{n} = \frac{N!}{(N-n)! \cdot n!}$

---

##### 2. 二项式系数 (Binomialkoeffizient)

$$\binom{N}{n} = \frac{N!}{(N-n)! \cdot n!}$$

**性质**：
- $\binom{N}{0} = 1$，$\binom{N}{1} = N$，$\binom{N}{N} = 1$
- $\binom{N}{n} = 0$ 当 $N < n$

**示例（Lotto 6 aus 49）**：
- $|\Omega| = \binom{49}{6} = 13\,983\,816$
- $P(\text{6 Richtige}) \approx 0.000000072$
- $P(\text{5 Richtige}) = \frac{\binom{6}{5}\binom{43}{1}}{\binom{49}{6}} \approx 0.0000184$

---

##### 3. 离散均匀分布 (Diskrete Gleichverteilung)

$$X \sim U(T), \quad f(x) = \frac{1}{|T|} \mathbb{I}_T(x)$$

对 $X \sim U(\{1, 2, \ldots, n\})$：

| 统计量 | 公式 |
|--------|------|
| $F(x)$ | $\begin{cases} 0 & x < 1 \\ \lfloor x \rfloor / n & 1 \leq x \leq n \\ 1 & x > n \end{cases}$ |
| $E(X)$ | $\frac{n+1}{2}$ |
| $\text{Var}(X)$ | $\frac{n^2 - 1}{12}$ |

推广：$Y \sim U(\{a, a+1, \ldots, b\})$，$n = b - a + 1$：

$$E(Y) = \frac{a+b}{2}, \quad \text{Var}(Y) = \frac{(b-a+1)^2 - 1}{12}$$

---

##### 4. 几何分布 (Geometrische Verteilung)

$$X \sim G(p)$$

事件 $A$ 以概率 $p$ 发生，$X$ 是直到 $A$ 首次发生的**试验次数**（离散等待时间）。

$$f(x) = (1-p)^{x-1} p \cdot \mathbb{I}_{\mathbb{N}}(x), \quad T = \mathbb{N}$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\frac{1}{p}$ |
| $\text{Var}(X)$ | $\frac{1-p}{p^2}$ |

**无记忆性**：$P(X = x + x_0 \mid X > x_0) = P(X = x)$

---

##### 5. 负二项分布 (Negative Binomialverteilung)

$$X \sim NB(n, p)$$

事件 $A$ 以概率 $p$ 发生，$X$ 是直到 $A$ 第 $n$ 次发生的试验次数。

$$f(x) = \binom{x-1}{n-1} p^n (1-p)^{x-n} \cdot \mathbb{I}_T(x), \quad T = \{n, n+1, \ldots\}$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\frac{n}{p}$ |
| $\text{Var}(X)$ | $\frac{n(1-p)}{p^2}$ |

---

##### 6. 超几何分布 (Hypergeometrische Verteilung)

$$X \sim H(n, M, N)$$

从 $N$ 个总体（其中 $M$ 个具有某种属性）中无放回抽取 $n$ 个，$X$ 为具有该属性的个数。

$$f(x) = \frac{\binom{M}{x}\binom{N-M}{n-x}}{\binom{N}{n}} \cdot \mathbb{I}_T(x), \quad T = \{0, 1, \ldots, n\}$$

---

##### 7. Bernoulli 分布与二项分布 (Bernoulli- und Binomialverteilung)

**Bernoulli 分布**：$X \sim B(1, p)$

$$f(x) = p^x(1-p)^{1-x}, \quad x \in \{0, 1\}$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $p$ |
| $\text{Var}(X)$ | $p(1-p)$ |

**二项分布**：$X \sim B(n, p)$ — $n$ 次独立 Bernoulli 试验中成功的次数。

$$f(x) = \binom{n}{x} p^x (1-p)^{n-x} \cdot \mathbb{I}_T(x), \quad T = \{0, 1, \ldots, n\}$$

**定理 18.2**：若 $X_1, \ldots, X_n$ 独立同分布 $X_i \sim B(1, p)$，则 $\sum_{i=1}^{n} X_i \sim B(n, p)$。

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $np$ |
| $\text{Var}(X)$ | $np(1-p)$ |

---

##### 8. Poisson 分布 (Poisson-Verteilung)

$$X \sim Po(\lambda)$$

用于计数变量，参数 $\lambda \in \mathbb{R}^+$（速率）。

$$f(x) = \frac{\lambda^x e^{-\lambda}}{x!} \cdot \mathbb{I}_T(x), \quad T = \mathbb{N}_0$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\lambda$ |
| $\text{Var}(X)$ | $\lambda$ |
| 矩母函数 $M(s)$ | $\exp(\lambda(e^s - 1))$ |
| 特征函数 $\varphi_X(t)$ | $\exp(-\lambda(1 - e^{it}))$ |

**Poisson 逼近定理 18.3**：设 $p_n \in [0,1]$，$\lambda_n = n \cdot p_n \to \lambda > 0$（$n \to \infty$），则：

$$\binom{n}{k} p_n^k (1-p_n)^{n-k} \xrightarrow{n \to \infty} \frac{e^{-\lambda} \lambda^k}{k!} \quad \forall k \in \mathbb{N}_0$$

> 二项分布在 $n \to \infty$、$np_n \to \lambda$ 时收敛于 Poisson 分布。

---

##### 9. 连续均匀分布 (Stetige Gleichverteilung)

$$X \sim U(a, b)$$

$$f(x) = \frac{1}{b-a} \mathbb{I}_{(a,b)}(x), \quad F(x) = \begin{cases} 0 & x \leq a \\ \frac{x-a}{b-a} & a < x \leq b \\ 1 & x > b \end{cases}$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\frac{a+b}{2}$ |
| $\text{Var}(X)$ | $\frac{(b-a)^2}{12}$ |

---

##### 10. 指数分布 (Exponentialverteilung)

$$X \sim Exp(\lambda), \quad \lambda \in \mathbb{R}^+$$

$$f(x) = \lambda \exp(-\lambda x) \mathbb{I}_{\mathbb{R}^+}(x), \quad F(x) = \begin{cases} 1 - e^{-\lambda x} & x > 0 \\ 0 & \text{sonst} \end{cases}$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\frac{1}{\lambda}$ |
| $\text{Var}(X)$ | $\frac{1}{\lambda^2}$ |

**最小值性质**：若 $X_1 \sim Exp(\lambda_1), \ldots, X_n \sim Exp(\lambda_n)$ 独立，则 $Y = \min(X_1, \ldots, X_n) \sim Exp\left(\sum_{i=1}^{n} \lambda_i\right)$。

---

##### 11. 生存函数与危险率 (Survivorfunktion & Hazardrate)

设 $T$ 为非负连续随机变量（事件等待时间）：

- **生存函数**：$S(t) := P(T \geq t) = 1 - F_T(t)$
- **危险率**：$h(t) = \lim_{\Delta t \to 0} \frac{P(t \leq T \leq t + \Delta t \mid t \leq T)}{\Delta t} = \frac{f(t)}{S(t)}$

当 $T \sim Exp(\lambda)$ 时，$h(t) = \lambda$（常数危险率）。

---

##### 12. Weibull 分布

$$f(x) = \lambda k (\lambda x)^{k-1} \exp\left(-(\lambda x)^k\right) \mathbb{I}_{\mathbb{R}^+}(x)$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\lambda^{-1}\Gamma(1 + 1/k)$ |
| $\text{Var}(X)$ | $\lambda^{-2}[\Gamma(1+2/k) - \Gamma^2(1+1/k)]$ |
| 危险率 | $h(t) = \lambda k(\lambda t)^{k-1}$ |

> 特例：Weibull$(\lambda, k=1) \sim Exp(\lambda)$

**Gamma 函数**：$\Gamma(z) = \int_0^{\infty} t^{z-1} e^{-t}\,dt$，对 $n \in \mathbb{N}$：$\Gamma(n) = (n-1)!$

---

##### 13. Gamma 分布

$$X \sim Ga(a, b), \quad a, b > 0$$

$$f_X(x) = \frac{b^a}{\Gamma(a)} x^{a-1} \exp(-bx) \cdot \mathbb{I}_{(0,\infty)}(x)$$

| 统计量 | 公式 |
|--------|------|
| $E(X)$ | $\frac{a}{b}$ |
| $\text{Var}(X)$ | $\frac{a}{b^2}$ |
| 偏度 | $\frac{2}{\sqrt{a}}$ |
| 峰度 | $3 + \frac{6}{a}$ |

> 特例：$Ga(1, b) = Exp(b)$

应用：等待时间、保险索赔金额、降雨量等。

---

💡 **本附录总结：**

1. **罐模型**：有放回/无放回抽样的计数基础
2. **离散分布**：均匀、几何、负二项、超几何、Bernoulli/二项、Poisson
3. **连续分布**：均匀、指数、Weibull、Gamma
4. **Poisson 逼近**：二项分布在 $n$ 大、$p$ 小时可用 Poisson 近似
5. **指数分布的特殊地位**：常数危险率、无记忆性、最小值性质
6. **Weibull/Gamma**：指数分布的推广，允许非常数危险率
