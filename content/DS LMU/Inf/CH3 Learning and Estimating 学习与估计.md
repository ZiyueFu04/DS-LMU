### - 3.1 Kullback-Leibler Divergence KL 散度

##### 1. 问题设定

真实数据生成过程与统计模型的关系：
- 真实 DGP：$Y_i \sim G(y)$, i.i.d.
- 统计模型：$\mathcal{F} = \{F(\cdot; \theta), \theta \in \Theta\}$
- 目标：在 $\mathcal{F}$ 中找到**最接近** $G(\cdot)$ 的分布

---

##### 2. KL 散度的定义

> **定义 3.1** 两个分布函数 $G(\cdot)$ 和 $F(\cdot)$ 之间的 Kullback-Leibler 散度：
> $$KL(G, F) = \int \log \frac{g(y)}{f(y)} \, dG(y)$$

- $g(y)$ 和 $f(y)$ 分别是对应的密度函数/概率函数
- 连续情况：$KL(G, F) = \int \log \frac{g(y)}{f(y)} g(y) dy = \int \log g(y) g(y) dy - \int \log f(y) g(y) dy$

---

##### 3. KL 散度的性质

- **非负性**：$KL(G, F) \geq 0$，且仅当 $G \equiv F$ 时为 0
  - 证明利用 $\log(y) \leq y - 1$
- **非对称性**：$KL(G, F) \neq KL(F, G)$
  - 因此 KL 散度不是度量（metric），但可作为距离的代理

---

##### 4. 最优参数 $\theta_0$ 的确定

在 $\mathcal{F}$ 中寻找与 $G(\cdot)$ KL 散度最小的分布：

$$KL(G(\cdot), \mathcal{F}) := \min_{F(\cdot;\theta) \in \mathcal{F}} KL(G(\cdot), F(\cdot; \theta))$$

通过对 $\theta$ 求导，最优参数 $\theta_0$ 满足：

$$0 = \int \frac{\partial \log f(y; \theta_0)}{\partial \theta} \, dG(y) = E\left[\frac{\partial \log f(Y; \theta_0)}{\partial \theta}\right]$$

---

##### 5. 从理论到实践：对数似然函数

$G(\cdot)$ 未知，无法直接计算 KL 散度 → 利用大数定律：

$$\frac{1}{n}\sum_{i=1}^n \log f(y_i; \theta) \xrightarrow{n \to \infty} \int \log f(y; \theta) g(y) dy$$

> **定义 3.2** 对数似然函数 (Log-Likelihood Function)：
> $$\ell(\theta) = \sum_{i=1}^n \log f(y_i; \theta)$$

最大化对数似然函数 = 最小化 KL 散度 → **最大似然估计 (MLE)** 的理论基础

---

##### 6. 最大似然估计

$\hat{\theta}$ 满足：

$$0 = \sum_{i=1}^n \frac{\partial \log f(y_i; \hat{\theta})}{\partial \theta}$$

称为**得分方程 (Score Equation)**。

### - 3.2 Squared Loss and Likelihood 平方损失与似然

##### 1. 平方损失 = 正态分布假设

最小化平方损失：

$$\min_\mu \sum_{i=1}^n (y_i - \mu)^2$$

等价于假设数据来自**正态分布**后的对数似然最大化：

$$\ell(\mu, \sigma^2) = \sum_{i=1}^n \left(-\log(\sigma) - \frac{1}{2}\frac{(y_i - \mu)^2}{\sigma^2}\right)$$

> **关键联系**：使用平方损失 ⟺ 假设数据服从正态分布

### - 3.3 Likelihood and Bayes 似然与贝叶斯

##### 1. 贝叶斯后验分布

结合先验信息 $p(\theta)$ 与似然函数：

$$p(\theta | y) = \frac{\prod_{i=1}^n f(y_i; \theta) \cdot p(\theta)}{f(y)} = \frac{\exp(\ell(\theta)) \cdot p(\theta)}{f(y)}$$

- **分子**：似然 × 先验
- **分母** $f(y)$：归一化常数（通常数值上难以计算）

---

##### 2. 后验众数与 MLE 的关系

> **定义 3.3** 后验众数 (Posterior Mode)：
> $$\hat{\theta}_{postmode} = \arg\max_{\theta \in \Theta} p(\theta | y)$$

**重要关系**：如果先验 $p(\theta)$ 为常数（平坦先验 / flat prior），则：

$$\arg\max_{\theta} p(\theta|y) = \arg\max_{\theta} \ell(\theta)$$

即后验众数 = 最大似然估计。

### - 3.4 Properties of Estimates 估计量的性质

##### 3.4.1 一致性 (Consistency)

> **定义 3.5** 估计量 $\hat{\theta}$ 是 $\theta_0$ 的 **MSE 一致估计量**，如果当样本量 $n \to \infty$ 时：
> $$MSE(\hat{\theta}, \theta_0) \xrightarrow{n \to \infty} 0$$

**偏差-方差分解 (Bias-Variance Decomposition)**：

$$MSE(\hat{\theta}, \theta_0) = E((\hat{\theta} - \theta_0)^2) = \underbrace{Var(\hat{\theta})}_{\text{方差}} + \underbrace{bias^2(\hat{\theta}, \theta_0)}_{\text{偏差}^2}$$

其中偏差定义为 $bias(\hat{\theta}, \theta_0) = E(\hat{\theta}) - \theta_0$

- **无偏估计**：$bias = 0$
- **渐近无偏**：$bias \xrightarrow{n \to \infty} 0$

> 直觉：射击靶心 — 小偏差 + 小方差 = 精准命中

---

##### 3.4.2 充分性 (Sufficiency)

> **定义 3.6** 统计量 $t(Y_1, \ldots, Y_n)$ 对 $\theta$ 是**充分的**，如果条件分布 $P(Y_1=y_1, \ldots, Y_n=y_n | t = t_0; \theta)$ 不依赖于 $\theta$。

- 含义：知道 $t(\cdot)$ 后，原始数据不再提供关于 $\theta$ 的额外信息
- 例：伯努利变量 $Y_i \sim Binom(1, \pi)$，算术均值 $\bar{Y}$ 对 $\pi$ 充分

**Neyman 因子分解定理**：

> **性质 3.1** $t(Y_1, \ldots, Y_n)$ 对 $\theta$ 充分 ⟺ 联合密度可分解为：
> $$f(y_1, \ldots, y_n; \theta) = h(y_1, \ldots, y_n) \cdot g(t(y_1, \ldots, y_n); \theta)$$
> 其中 $h(\cdot)$ 不依赖于 $\theta$。

---

##### 3.4.3 有效性 (Efficiency)

> **定义 3.8** 统计量 $t(y_1, \ldots, y_n)$ 对 $\theta$ 是**有效的**，如果它在所有可能的统计量中具有最小的 MSE。

- 例：对正态分布的均值，算术均值 $\bar{Y}$ 是有效的（等权重时方差最小）
- 最大似然估计是（渐近）有效的：渐近无偏 + 最小方差

### - 3.5 Estimation and Uncertainty 估计与不确定性

##### 1. 置信区间的定义

> **定义 3.9** 区间 $CI = [t_l(Y_1, \ldots, Y_n), t_r(Y_1, \ldots, Y_n)]$ 是 $\theta$ 的置信水平为 $(1-\alpha)$ 的**置信区间**，如果：
> $$P_\theta(t_l \leq \theta \leq t_r) \geq 1 - \alpha, \quad \forall \theta$$

- 常用 $\alpha = 0.05$（95% 置信区间）或 $\alpha = 0.01$（99%）
- 注意：区间是**随机的**（因为数据随机），参数 $\theta$ 是固定的

---

##### 2. 枢轴统计量 (Pivotal Statistic)

> **定义 3.10** 量 $g(t(Y_1, \ldots, Y_n); \theta)$ 称为枢轴统计量，如果其分布不依赖于 $\theta$。

利用渐近正态性 $\hat{\theta} \stackrel{a}{\sim} N(\theta, Var(\hat{\theta}))$：

$$\frac{\hat{\theta} - \theta}{\sqrt{Var(\hat{\theta})}} \stackrel{a}{\sim} N(0, 1)$$

置信区间为：

$$CI = \left[\hat{\theta} - z_{1-\alpha/2}\sqrt{Var(\hat{\theta})}, \; \hat{\theta} + z_{1-\alpha/2}\sqrt{Var(\hat{\theta})}\right]$$

---

##### 3. t 分布的引入（Gosset/Student）

当方差未知需要估计时：

$$\frac{\bar{Y} - \mu}{\hat{\sigma}/\sqrt{n}} \sim t_{(n-1)}$$

- $t_{(n-1)}$ 是自由度为 $n-1$ 的 t 分布
- t 分布比标准正态分布**尾部更厚** → 置信区间更宽
- 反映了方差估计带来的**额外不确定性**
- 历史故事：William Gosset 在 Guinness 啤酒厂工作时以 "Student" 为笔名发表

$$CI = \left[\bar{y} - t_{(n-1),1-\alpha/2}\frac{S}{\sqrt{n}}, \; \bar{y} + t_{(n-1),1-\alpha/2}\frac{S}{\sqrt{n}}\right]$$

---

**💡 总结：**

本章建立了统计估计的理论基础：KL 散度 → 似然函数 → 最大似然估计。估计量的三大性质：一致性（收敛到真值）、充分性（压缩数据不丢失信息）、有效性（最小 MSE）。置信区间通过枢轴统计量量化估计的不确定性，t 分布处理了方差未知的情况。
