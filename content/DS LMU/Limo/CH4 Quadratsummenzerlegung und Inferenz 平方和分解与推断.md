### - 4.1 平方和分解

##### 1. 基本分解

> $$\underbrace{(Y-\bar{Y})'(Y-\bar{Y})}_{\text{SST}} = \underbrace{(Y-\hat{Y})'(Y-\hat{Y})}_{\text{SSE}} + \underbrace{(\hat{Y}-\bar{Y})'(\hat{Y}-\bar{Y})}_{\text{SSM}}$$

| 符号 | 名称 | 自由度 |
|------|------|--------|
| SST | 总平方和 | $n-1$ |
| SSE | 误差平方和 | $n-p'$ |
| SSM | 模型平方和 | $p$ |

---

##### 2. 无截距分解

> $$Y'Y = \hat{\varepsilon}'\hat{\varepsilon} + \hat{Y}'\hat{Y}$$

- 不需要模型含截距项

---

##### 3. 期望值

> $$E(\text{SSE}) = \sigma^2(n - p')$$

> $$E(\text{SSM}) = \sigma^2 p + \beta'(Q_e X)'(Q_e X)\beta$$

### - 4.2 相关分布理论

##### 1. 多元正态分布

> $$Z \sim N_n(\mu, \Sigma) \Rightarrow AZ \sim N_m(A\mu, A\Sigma A')$$

---

##### 2. $\chi^2$ 分布

> $$Z \sim N_n(\mu, I) \Rightarrow Z'Z \sim \chi^2(n, \mu'\mu)$$

- $\delta = \mu'\mu$：非中心性参数

---

##### 3. t 分布

> $$T = \frac{Z}{\sqrt{W/n}}, \quad Z \sim N(\delta, 1),\; W \sim \chi^2(n) \Rightarrow T \sim t(n, \delta)$$

---

##### 4. F 分布

> $$F = \frac{W_1/n_1}{W_2/n_2} \sim F(n_1, n_2, \delta)$$

### - 4.3 Cochran 定理

> 若 $Z \sim N(\mu, I)$，$A$ 为对称幂等矩阵（秩 $r$），则：
> - $Z'AZ \sim \chi^2(r, \mu'A\mu)$
> - 若 $AB = 0$，则 $Z'AZ$ 与 $Z'BZ$ 独立

### - 4.4 Overall-F 检验

##### 1. 检验假设

> $H_0^O: \beta_1 = \beta_2 = \cdots = \beta_p = 0$

---

##### 2. 检验统计量

> $$F_O = \frac{\text{MSM}}{\text{MSE}} \sim F(p, n-p') \quad \text{（在 } H_0 \text{ 下）}$$

- 拒绝域：$F_O > F_{1-\alpha}(p, n-p')$

### - 4.5 线性假设检验

##### 1. 线性假设的一般形式

> $$H_0: A\beta = c, \quad A \in \mathbb{R}^{a \times p'}, \; \text{rg}(A) = a$$

**示例：**

| 假设 | $A$ 矩阵 | $c$ |
|------|---------|-----|
| $\beta_1 = \beta_2$ | $(0, 1, -1)$ | $0$ |
| $\beta_3 = \beta_4 = 0$ | $\begin{pmatrix}0&0&0&1&0\\0&0&0&0&1\end{pmatrix}$ | $(0, 0)'$ |

---

##### 2. Wald 检验

> $$T_F = \frac{\text{MSH}}{\text{MSE}} > F_{1-\alpha}(a, n-p')$$

其中 $\text{SSH} = (A\hat{\beta}-c)'[A(X'X)^{-1}A']^{-1}(A\hat{\beta}-c)$

---

##### 3. 等价的 RSS 比较法

> $$\text{SSH} = \text{SSE}(H_0) - \text{SSE}$$

- 分别拟合有/无约束模型，比较残差平方和之差

---

##### 4. 似然比检验 (LRT)

> $$\tau_{LQ} = \left(\frac{\hat{\hat{\sigma}}}{\hat{\sigma}}\right)^{-n} = \left(\frac{\hat{\hat{\varepsilon}}'\hat{\hat{\varepsilon}}}{\hat{\varepsilon}'\hat{\varepsilon}}\right)^{-n/2}$$

- **Wald 检验与 LRT 等价**（单调变换关系）

### - 4.6 顺序与偏平方和

##### 1. 偏平方和（Type III）

> $$R(\beta_k | \beta_0, \ldots, \beta_{k-1}, \beta_{k+1}, \ldots, \beta_p) = \text{SSE}(M_{-k}) - \text{SSE}$$

- 控制**所有其他变量**后 $\beta_k$ 的额外贡献
- 一般**不能**将 SST 分解为偏平方和之和

---

##### 2. 顺序平方和（Type I）

> $$R(\beta_k | \beta_0, \ldots, \beta_{k-1}) = \text{SSE}(M_{k-1}) - \text{SSE}(M_k)$$

- 按**变量进入顺序**计算
- **可以**分解 SST：$\text{SST} = \sum R(\beta_k|\beta_0,\ldots) + \text{SSE}$

### - 4.7 调整（Bereinigung）

##### 1. Frisch-Waugh 定理

> $$\hat{\beta}_1 = (X_1^{*'}X_1^*)^{-1}X_1^{*'}Y^*$$

- $Y^* = Q_2 Y$：$Y$ 对 $X_2$ 回归的残差
- $X_1^* = Q_2 X_1$：$X_1$ 对 $X_2$ 回归的残差
- **含义**：$\beta_1$ 的估计等价于先去除 $X_2$ 的影响，再做简单回归

---

##### 2. 应用

- 性别效应调整、趋势去除
- Partial Leverage Plot：可视化单个变量在多元回归中的贡献

### - 4.8 预测

##### 1. 点预测

> $$\hat{Y}_{n+1} = x_{n+1}'\hat{\beta}$$

---

##### 2. 预测区间

> $$[\hat{Y}_{n+1} \pm \hat{\sigma}_{\hat{Y}_{n+1}} \cdot t_{1-\alpha/2}(n-p')]$$

- 预测方差：$\sigma^2(1 + x_{n+1}'(X'X)^{-1}x_{n+1})$

---

##### 3. 置信区间（均值）

- 仅含参数不确定性：$\sigma^2 x_{n+1}'(X'X)^{-1}x_{n+1}$
- 用于绘制**效应图 (Effect Plots)**

---

**💡 总结：**

平方和分解 SST = SSE + SSM 是回归推断的基础。Cochran 定理保证了各平方和的独立性与分布。Overall-F 检验判断模型整体显著性，Wald 检验处理一般线性假设。顺序平方和（Type I）依赖变量进入顺序，偏平方和（Type III）控制所有其他变量。Frisch-Waugh 定理揭示了"调整"的几何本质。
