### - 8.1 Simulating Uniformly Distributed Random Variables 均匀分布随机变量的模拟

##### 1. 随机数生成的基础

- **伪随机数生成器 (PRNG)**：通过确定性算法生成看似随机的数列
- 从 $Uniform[0, 1]$ 出发，可以变换到任何其他分布
- 常见 PRNG：线性同余生成器、Mersenne Twister

### - 8.2 Simulating from a Distribution Function and a Density 从分布函数和密度函数模拟

##### 1. 逆变换方法 (Inverse Transform Method)

若 $U \sim Uniform[0, 1]$，则 $X = F^{-1}(U) \sim F(\cdot)$

- 步骤：(1) 生成 $U \sim Unif[0,1]$ (2) 计算 $X = F^{-1}(U)$
- 适用于逆函数容易计算的情况

---

##### 2. 拒绝采样 (Rejection Sampling)

- 从一个容易采样的**提议分布** $q(x)$ 中生成候选值
- 以与目标密度 $f(x)$ 成比例的概率接受
- 接受率 = 目标密度 / (提议密度 × 常数 M)
- 效率取决于 M 的大小

### - 8.3 Simulating Proportional to a Density (MCMC) 按密度比例采样 (MCMC)

##### 1. Markov Chain Monte Carlo (MCMC)

- 当直接采样困难时，通过构造**马尔可夫链**来间接采样
- 链的**平稳分布**就是目标分布

---

##### 2. Metropolis-Hastings 算法

1. 从当前状态 $x_t$ 提出新状态 $x'$（通过提议分布 $q(x'|x_t)$）
2. 计算接受概率 $\alpha = \min\left(1, \frac{f(x')q(x_t|x')}{f(x_t)q(x'|x_t)}\right)$
3. 以概率 $\alpha$ 接受 $x_{t+1} = x'$，否则 $x_{t+1} = x_t$

---

##### 3. 随机游走 Metropolis

- 提议分布：$x' = x_t + \varepsilon$，$\varepsilon \sim N(0, \sigma^2)$
- $\sigma$ 太小 → 接受率高但混合慢；$\sigma$ 太大 → 接受率低

### - 8.4 Simulating from a Multivariate Normal Distribution 多元正态分布的模拟

- 利用 Cholesky 分解：若 $Z \sim N(0, I)$，则 $X = \mu + L Z \sim N(\mu, \Sigma)$
- 其中 $LL^\top = \Sigma$ 是 Cholesky 分解

### - 8.5 Gibbs Sampling and Markov Fields Gibbs 采样与马尔可夫随机场

##### 1. Gibbs 采样

- MCMC 的特殊情况，用于**多变量**联合分布采样
- 每次只更新一个分量（从条件分布中采样）：

$$x_1^{(t+1)} \sim p(x_1 | x_2^{(t)}, x_3^{(t)}, \ldots)$$
$$x_2^{(t+1)} \sim p(x_2 | x_1^{(t+1)}, x_3^{(t)}, \ldots)$$

- 接受率始终为 1（不需要拒绝步骤）

### - 8.6 Uncertain Input Parameters 不确定的输入参数

- 当模型输入参数本身具有不确定性时
- 通过模拟传播不确定性 → **不确定性量化 (Uncertainty Quantification)**
- 常用方法：蒙特卡罗模拟

### - 8.7 Bootstrapping 自助法

##### 8.7.1 插入原理 (The Plug-In Principle)

- 用经验分布 $\hat{F}_n$ 替代未知分布 $G(\cdot)$
- 从数据中有放回地抽样 $B$ 次 → 估计统计量的分布

**Bootstrap 流程**：
1. 从原始数据 $y_1, \ldots, y_n$ 中有放回抽取 $n$ 个样本
2. 计算统计量 $\hat{\theta}^*$
3. 重复 $B$ 次（如 $B = 1000$）
4. 用 $\hat{\theta}^*$ 的分布近似 $\hat{\theta}$ 的分布

---

##### 8.7.2 预测模型中的自助法

- 估计预测模型的泛化误差
- Bootstrap .632 估计等方法

### - 8.8 Permutation 置换检验

##### 1. 非参数检验方法

- 通过**打乱标签**来构建零分布
- 不依赖分布假设
- 步骤：(1) 计算原始统计量 (2) 随机置换标签多次 (3) 计算 p 值

---

**💡 总结：**

模拟方法是现代统计推断的重要工具。MCMC（特别是 Metropolis-Hastings 和 Gibbs 采样）使得复杂后验分布的采样成为可能。Bootstrap 通过重采样量化估计的不确定性，无需分布假设。置换检验提供了非参数假设检验的通用框架。
