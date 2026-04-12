# CH9 估计与极限定理

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 9.1 参数估计概述

### 基本设定

- 数据 $x_1, \ldots, x_n$ 是随机变量 $X$ 的**实现值**
- $X$ 的分布参数 $\boldsymbol{\theta} = (\theta_1, \ldots, \theta_p)$ **未知**
- 目标：从数据推断 $\boldsymbol{\theta}$

### 三类统计问题

| 类型 | 问题 | 方法 |
|------|------|------|
| **点估计** | 哪个参数值最匹配数据？ | 估计量 |
| **区间估计** | 哪些参数值与数据兼容？ | 置信区间 |
| **假设检验** | 某个参数值是否兼容数据？ | 检验统计量 |

### 估计量 vs 估计值

| 概念 | 含义 |
|------|------|
| **估计量 (Estimator)** | 从随机样本计算参数的**函数/规则**，是随机变量 |
| **估计值 (Estimate)** | 代入具体数据后的**数值** |

> 例：$\bar{X}_n = \frac{1}{n}\sum X_i$（估计量），$\bar{x} = 3.2$（估计值）

---

## 9.2 大数定律 (GGZ) ⭐

### 弱大数定律

设 $X_1, \ldots, X_n$ 为 iid 随机变量，$E(X_i) = \mu_X$，$\text{Var}(X_i) = \sigma_X^2 < \infty$

$$E(\bar{X}_n) = \mu_X, \quad \text{Var}(\bar{X}_n) = \frac{\sigma_X^2}{n} \xrightarrow{n \to \infty} 0$$

$$\Rightarrow P(|\bar{X}_n - \mu_X| \geq \epsilon) \xrightarrow{n \to \infty} 0 \quad \forall \epsilon > 0$$

> **含义**：样本均值依概率收敛于总体均值
>
> 记号：$\bar{X}_n \xrightarrow{P} \mu_X$

### ECDF 的收敛

由大数定律直接推得：

$$F_n(x) \xrightarrow{P} F_X(x) \quad \forall x$$

经验分布函数**逐点收敛**于真实分布函数

---

## 9.3 统计学基本定理 (Glivenko-Cantelli) ⭐

$$P\left(\sup_{x \in \mathbb{R}} |F_n(x) - F_X(x)| < \epsilon\right) \xrightarrow{n \to \infty} 1 \quad \forall \epsilon > 0$$

> ECDF 与真实分布函数的**最大偏差**以概率 1 趋于 0
>
> 比逐点收敛**更强**：整个函数一致收敛

---

## 9.4 中心极限定理 (ZGWS/CLT) ⭐⭐

### 标准化随机变量

$$\tilde{X} = \frac{X - \mu_X}{\sigma_X} \Rightarrow E(\tilde{X}) = 0, \, \text{Var}(\tilde{X}) = 1$$

### 标准化和

$$Z_n = \frac{Y_n - n\mu_X}{\sqrt{n}\sigma_X} = \frac{1}{\sqrt{n}}\sum_{i=1}^{n}\frac{X_i - \mu_X}{\sigma_X}$$

其中 $Y_n = X_1 + \cdots + X_n$

### 中心极限定理

$$F_{Z_n}(z) \xrightarrow{n \to \infty} F_{\mathcal{N}(0,1)}(z) \quad \forall z \in \mathbb{R}$$

即 $Z_n \overset{a}{\sim} \mathcal{N}(0, 1)$

### 等价表述

$$\bar{X}_n \overset{a}{\sim} \mathcal{N}\left(\mu_X, \frac{\sigma_X^2}{n}\right)$$

$$Y_n \overset{a}{\sim} \mathcal{N}(n\mu_X, n\sigma_X^2)$$

### 重要应用

| 原始分布 | 求和后近似 |
|----------|-----------|
| $\mathcal{B}(\pi)$ | $Y_n = \sum X_i \sim \mathcal{B}(n,\pi) \overset{a}{\sim} \mathcal{N}(n\pi, n\pi(1-\pi))$ |
| $\mathcal{P}(\tau)$ | $Y_n = \sum X_i \sim \mathcal{P}(n\tau) \overset{a}{\sim} \mathcal{N}(n\tau, n\tau)$ |
| $\mathcal{N}(0,1)^2$ | $Y_n = \sum X_i^2 \sim \chi^2(n) \overset{a}{\sim} \mathcal{N}(n, 2n)$ |

### CLT vs LLN

| 定理 | 结论 |
|------|------|
| **大数定律** | $\bar{X}_n \to \mu$（均值收敛） |
| **中心极限定理** | $\bar{X}_n$ 的**完整分布**趋近正态 |

---

## 9.5 标准化与 Z 分数

$$z_i = \frac{x_i - \bar{x}}{s_x}$$

- 标准化后：均值 = 0，标准差 = 1
- 不同量纲的数据可以**直接比较**

---

💡 **总结**：大数定律保证了样本均值收敛于总体均值，Glivenko-Cantelli 定理保证了 ECDF 一致收敛于真实分布函数。中心极限定理是统计学的基石：无论原始分布如何，样本均值的分布在大样本下趋近正态分布。这三大定理为统计推断提供了理论保障。
