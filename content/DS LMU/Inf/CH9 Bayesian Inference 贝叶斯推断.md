### - 9.1 The Bayesian Principle 贝叶斯原理

##### 1. 贝叶斯推断的核心思想

**频率学派**：参数 $\theta$ 是固定的未知量，通过数据估计
**贝叶斯学派**：参数 $\theta$ 是随机变量，有概率分布

> 贝叶斯公式（后验 ∝ 似然 × 先验）：
> $$p(\theta | y) = \frac{f(y | \theta) \cdot p(\theta)}{f(y)} = \frac{f(y | \theta) \cdot p(\theta)}{\int f(y | \theta) p(\theta) d\theta}$$

### - 9.2 Prior and Posterior 先验与后验

##### 1. 先验分布 $p(\theta)$

- 反映在看到数据之前对参数的信念
- **无信息先验 (Non-informative Prior)**：尽量少地影响后验
- **共轭先验 (Conjugate Prior)**：先验与后验属于同一分布族

| 似然 | 共轭先验 | 后验 |
|------|----------|------|
| 二项 | Beta | Beta |
| 正态（均值） | 正态 | 正态 |
| Poisson | Gamma | Gamma |

---

##### 2. 后验分布 $p(\theta|y)$

- 结合了先验知识与数据信息
- 后验均值 = 先验信息与数据的加权平均
- 后验方差 < 先验方差（数据减少了不确定性）

### - 9.3 Hyperparameters and Empirical Bayes 超参数与经验贝叶斯

- **超参数**：控制先验分布的参数
- **经验贝叶斯 (Empirical Bayes)**：从数据中估计超参数
- 是一种"实用主义"的贝叶斯方法

### - 9.4 Inference based on MCMC 基于 MCMC 的推断

##### 1. 为什么需要 MCMC

- 后验分布的归一化常数 $f(y) = \int f(y|\theta)p(\theta)d\theta$ 通常**不可解析计算**
- MCMC 可以**绕过**归一化常数直接从后验中采样

---

##### 2. 贝叶斯 MCMC 推断流程

1. 设定先验 $p(\theta)$ 和似然 $f(y|\theta)$
2. 使用 Metropolis-Hastings 或 Gibbs 采样从 $p(\theta|y)$ 中采样
3. 基于 MCMC 样本计算后验均值、中位数、置信区间等

---

##### 3. 收敛诊断

- **Burn-in**：丢弃初始的采样值（链还未收敛）
- **Trace plot**：观察链的混合情况
- **Gelman-Rubin $\hat{R}$**：比较多条链的方差

### - 9.5 Approximate Bayes Computation (ABC) 近似贝叶斯计算

- 当似然函数难以计算但可以**模拟数据**时使用
- 核心思想：模拟参数 → 生成数据 → 与观测数据比较 → 接受/拒绝
- 适用于复杂模型（如种群遗传学）

### - 9.6 Variational Bayes Reasoning 变分贝叶斯推理

- MCMC 的**确定性替代方案**
- 用简单的分布族 $q(\theta)$ 近似后验 $p(\theta|y)$
- 最小化 KL 散度：$q^* = \arg\min_q KL(q(\theta) \| p(\theta|y))$
- **优势**：速度快，可扩展到大数据
- **劣势**：近似可能不准确（倾向于低估方差）

### - 9.7 Bayes and Regularization 贝叶斯与正则化

##### 1. 贝叶斯先验 ⟺ 正则化

| 正则化方法 | 对应的贝叶斯先验 |
|-----------|----------------|
| **Ridge (L2)** | 正态先验 $\theta \sim N(0, \tau^2)$ |
| **Lasso (L1)** | 拉普拉斯先验 $\theta \sim Laplace(0, b)$ |
| **Elastic Net** | 正态+拉普拉斯组合 |

> **MAP 估计** = 带正则化的 MLE：
> $$\hat{\theta}_{MAP} = \arg\max_\theta \{\ell(\theta) + \log p(\theta)\}$$

---

**💡 总结：**

贝叶斯推断提供了将先验知识与数据结合的完整框架。MCMC 使复杂后验的采样成为可能，而变分推断提供了可扩展的近似方案。贝叶斯视角揭示了正则化（Ridge/Lasso）的先验概率本质，桥接了统计学与机器学习。
