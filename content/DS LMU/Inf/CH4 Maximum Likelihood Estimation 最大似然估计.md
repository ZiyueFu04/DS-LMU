### - 4.1 Score Equation 得分方程

##### 1. 对数似然函数与得分函数

对数似然函数：$\ell(\theta) = \sum_{i=1}^n \log f(y_i; \theta)$

> **定义 4.1** 得分函数是对数似然函数的一阶导数：
> $$s(\theta; y_1, \ldots, y_n) = \frac{\partial \ell(\theta)}{\partial \theta}$$

---

##### 2. Bartlett 恒等式

**第一 Bartlett 恒等式**（得分函数期望为零）：

$$E[s(\theta; Y)] = 0$$

**第二 Bartlett 恒等式**（得分函数方差 = Fisher 信息）：

$$\text{Var}(s(\theta; Y)) = E\left[-\frac{\partial^2 \log f(Y; \theta)}{\partial \theta \partial \theta^\top}\right] := I(\theta)$$

> $I(\theta)$ 称为 **Fisher 信息矩阵**，反映了似然函数在峰值处的曲率。

---

##### 3. MLE 的定义

> **定义 4.2** 最大似然估计量：
> $$\hat{\theta} = \arg\max \ell(\theta)$$
> 对 Fisher 正则分布，等价于解得分方程 $s(\hat{\theta}) = 0$

- Fisher 信息随样本量 $n$ 增长 → 似然函数峰值更尖锐 → 估计更精确
- 非正则分布（如均匀分布 $U[0, \theta]$）的 MLE 不能通过求导得到，$\hat{\theta} = \max(y_1, \ldots, y_n)$

### - 4.2 Asymptotic Normality 渐近正态性

##### 1. MLE 的核心渐近性质

> **性质 4.1** 假设 $\mathcal{F}$ 为 Fisher 正则分布族，$Y_i \sim G(\cdot)$ i.i.d.，若 $G(\cdot) \in \mathcal{F}$，则 MLE 渐近正态：
> $$\hat{\theta} \stackrel{a}{\sim} N\left(\theta_0, I^{-1}(\theta_0)\right)$$

**证明思路**：Taylor 展开 $\hat{\theta} - \theta_0 \approx I^{-1}(\theta_0) \cdot s(\theta_0)$，由中心极限定理得正态性。

**推论**：
- MLE 是**一致的**：$\hat{\theta} \xrightarrow{n \to \infty} \theta_0$
- MLE 的方差为 $I^{-1}(\theta_0)/n$ → 随 $n$ 增大而减小

---

##### 2. Wald 统计量

$$W = (\hat{\theta} - \theta_0)^\top I(\hat{\theta})(\hat{\theta} - \theta_0) \stackrel{a}{\sim} \chi^2_p$$

### - 4.3 Cramér-Rao Bound： Cramér-Rao 下界

##### 1. 任何无偏估计量的方差下界

> **性质 4.2（Cramér-Rao 不等式）** 对任何无偏估计量 $t(Y)$：
> $$\text{Var}_\theta(t(Y)) \geq I^{-1}(\theta)$$

**含义**：MLE 的渐近方差恰好达到这个下界 → **MLE 是渐近有效的**！

### - 4.4 Likelihood Ratio 似然比

> **定义 4.3** 对数似然比：
> $$lr(\hat{\theta}; \theta) = 2\{\ell(\hat{\theta}) - \ell(\theta)\}$$

> **性质 4.3** 似然比的渐近分布：
> $$2\{\ell(\hat{\theta}) - \ell(\theta_0)\} \stackrel{a}{\sim} \chi^2_p$$

- $p$ 是参数 $\theta$ 的维度
- 这为假设检验提供了基础（将在第 5 章深入使用）

### - 4.5 Parameter Transformation 参数变换

- 常用变换：logit 变换 $\gamma = \log(\pi/(1-\pi))$ 将 $[0,1]$ 映射到 $\mathbb{R}$
- **不变性**：$\hat{\gamma} = h(\hat{\theta})$ 是变换参数的 MLE
- Fisher 信息通过链式法则转换：$I_\gamma(\gamma) = \frac{\partial \theta}{\partial \gamma} I_\theta(\theta) \frac{\partial \theta}{\partial \gamma}$

### - 4.6 Misspecified Models 模型误设

当 $G(\cdot) \notin \mathcal{F}$ 时（模型错误）：

> **性质 4.4** MLE 仍然渐近正态，但方差变为：
> $$\hat{\theta} \stackrel{a}{\sim} N\left(\theta_0, I^{-1}(\theta_0) V(\theta_0) I^{-1}(\theta_0)\right)$$
> 其中 $I(\theta_0) \neq V(\theta_0)$（三明治方差 / sandwich variance）

- 经验估计：$\hat{I} = \frac{1}{n}\sum -\frac{\partial^2 \log f(y_i; \hat{\theta})}{\partial\theta\partial\theta^\top}$，$\hat{V} = \frac{1}{n}\sum s(\hat{\theta}) s(\hat{\theta})^\top$
- 与 **Huber-White 稳健标准误** 等价（用于异方差回归）

### - 4.7 Numerical Calculation 数值计算

- **Newton-Raphson 法**：迭代更新 $\theta^{(k+1)} = \theta^{(k)} + J^{-1}(\theta^{(k)}) \cdot s(\theta^{(k)})$
- **Fisher Scoring 法**：用 Fisher 信息 $I(\theta)$ 替代观测信息 $J(\theta)$

### - 4.8 The Likelihood Principle 似然原则

> 似然原则：关于参数的所有信息都包含在**观测到的数据**中（而非未观测到的数据）。

---

**💡 总结：**

MLE 的理论支柱：(1) 得分方程 + Fisher 信息 → (2) 渐近正态性与一致性 → (3) Cramér-Rao 下界保证有效性。似然比统计量 → $\chi^2$ 分布 → 假设检验基础。即使在模型误设的情况下，MLE 仍然提供有效的推断（使用三明治方差）。
