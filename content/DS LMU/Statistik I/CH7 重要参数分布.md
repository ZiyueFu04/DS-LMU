# CH7 重要参数分布

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 7.1 离散分布

### 伯努利分布 $\mathcal{B}(\pi)$

| 参数 | 公式 |
|------|------|
| PMF | $P(X=1) = \pi$，$P(X=0) = 1-\pi$ |
| $E(X)$ | $\pi$ |
| $\text{Var}(X)$ | $\pi(1-\pi)$ |

### 二项分布 $\mathcal{B}(n, \pi)$ ⭐

$$P(X=k) = \binom{n}{k}\pi^k(1-\pi)^{n-k}, \quad k=0,1,\ldots,n$$

| 参数 | 公式 |
|------|------|
| $E(X)$ | $n\pi$ |
| $\text{Var}(X)$ | $n\pi(1-\pi)$ |

- $n$ 次独立伯努利试验中成功的次数
- 当 $n$ 大、$\pi$ 适中时，近似正态分布

### 泊松分布 $\mathcal{P}(\lambda)$ ⭐

$$P(X=k) = \frac{\lambda^k e^{-\lambda}}{k!}, \quad k=0,1,2,\ldots$$

| 参数 | 公式 |
|------|------|
| $E(X)$ | $\lambda$ |
| $\text{Var}(X)$ | $\lambda$ |

- 描述**稀有事件**在固定时间/空间内的发生次数
- 特点：$E(X) = \text{Var}(X) = \lambda$

### 几何分布

$$P(X=k) = (1-\pi)^{k-1}\pi, \quad k=1,2,\ldots$$

- 首次成功所需的试验次数
- $E(X) = 1/\pi$

### 超几何分布

$$P(X=k) = \frac{\binom{K}{k}\binom{N-K}{n-k}}{\binom{N}{n}}$$

- **无放回**抽样中成功次数的分布

---

## 7.2 连续分布

### 均匀分布 $\mathcal{U}(a, b)$

$$f(x) = \frac{1}{b-a}, \quad a \leq x \leq b$$

| 参数 | 公式 |
|------|------|
| $E(X)$ | $(a+b)/2$ |
| $\text{Var}(X)$ | $(b-a)^2/12$ |

### 正态分布 $\mathcal{N}(\mu, \sigma^2)$ ⭐⭐

$$f(x) = \frac{1}{\sqrt{2\pi}\sigma}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$

| 参数 | 说明 |
|------|------|
| $\mu$ | 均值（中心位置） |
| $\sigma^2$ | 方差（离散程度） |

**性质**：
- **对称**钟形曲线
- $\approx 68\%$ 数据在 $\mu \pm \sigma$ 内
- $\approx 95\%$ 数据在 $\mu \pm 2\sigma$ 内
- $\approx 99.7\%$ 数据在 $\mu \pm 3\sigma$ 内

**标准正态分布** $\mathcal{N}(0, 1)$：

$$Z = \frac{X - \mu}{\sigma} \sim \mathcal{N}(0, 1)$$

### 指数分布 $\mathcal{E}(\lambda)$

$$f(x) = \lambda e^{-\lambda x}, \quad x \geq 0$$

| 参数 | 公式 |
|------|------|
| $E(X)$ | $1/\lambda$ |
| $\text{Var}(X)$ | $1/\lambda^2$ |

- **无记忆性**：$P(X > s+t | X > s) = P(X > t)$
- 应用：等待时间、寿命分析

---

## 7.3 抽样分布

### χ² 分布 $\chi^2(d)$

$$X = \sum_{i=1}^{d} Z_i^2, \quad Z_i \overset{iid}{\sim} \mathcal{N}(0,1)$$

| 参数 | 公式 |
|------|------|
| $E(X)$ | $d$（自由度） |
| $\text{Var}(X)$ | $2d$ |

### t 分布 $t(d)$

$$T = \frac{Z}{\sqrt{V/d}}, \quad Z \sim \mathcal{N}(0,1), \, V \sim \chi^2(d)$$

- 小样本下**代替标准正态分布**
- 自由度越大，越接近正态分布

### F 分布 $F(d_1, d_2)$

$$F = \frac{V_1/d_1}{V_2/d_2}, \quad V_i \sim \chi^2(d_i)$$

- 应用：方差分析、回归检验

---

## 7.4 其他分布

### Beta 分布 $\text{Beta}(\alpha, \beta)$

- 定义在 $[0,1]$ 上的连续分布
- 常用作**概率的概率分布**（贝叶斯统计中的先验）
- $\alpha = \beta = 1$ 时退化为均匀分布

### Beta-Binomial 分布 $\mathcal{BB}(n, \alpha, \beta)$

- 成功概率服从 Beta 分布的二项分布
- 比 Binomial 方差更大（**过分散**）

---

💡 **总结**：二项分布描述固定次数试验的成功数，泊松分布描述稀有事件计数，正态分布是统计学的核心分布。χ²、t、F 分布来自正态样本的函数，是假设检验和区间估计的基石。选择正确的分布模型取决于数据的产生机制和测量类型。
