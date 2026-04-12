### - 2.1 模型定义

##### 1. 简单线性回归模型

> $$Y_i = \beta_0 + \beta_1 x_i + \varepsilon_i, \quad i = 1, \ldots, n$$

**模型假设：**

| 编号 | 假设 | 内容 |
|------|------|------|
| (1.2) | 零均值 | $E(\varepsilon_i) = 0$ |
| (1.3) | 同方差 | $V(\varepsilon_i) = \sigma^2$ |
| (1.4) | 独立性 | $\{\varepsilon_i\}$ 随机独立 |
| (1.5) | 正态性 | $\varepsilon_i \sim N(0, \sigma^2)$ |

- $Y_i$：目标变量（因变量）
- $x_i$：已知的影响因子（自变量）
- $\varepsilon_i$：随机误差
- $\beta_0, \beta_1, \sigma^2$：未知参数

---

##### 2. 损失函数的选择

| 损失函数 | 公式 | 特点 |
|---------|------|------|
| **绝对距离** | $\sum \|Y_i - \beta_0 - \beta_1 x_i\|$ | 鲁棒，但不可导 |
| **平方距离 (OLS)** | $\sum (Y_i - \beta_0 - \beta_1 x_i)^2$ | 处处可导，有解析解 |

### - 2.2 最小二乘估计 (KQ-Schätzer)

##### 1. 定义

> $$(\hat{\beta}_0, \hat{\beta}_1) = \arg\min_{\beta_0, \beta_1} \sum_{i=1}^{n}(Y_i - \beta_0 - \beta_1 x_i)^2$$

- 残差：$\hat{\varepsilon}_i := Y_i - \hat{\beta}_0 - \hat{\beta}_1 x_i$

---

##### 2. 解析解

> $$\hat{\beta}_1 = \frac{S_{xY}}{S_x^2} = \frac{\sum(x_i - \bar{x})(Y_i - \bar{Y})}{\sum(x_i - \bar{x})^2}$$
> $$\hat{\beta}_0 = \bar{Y} - \hat{\beta}_1 \bar{x}$$

- 存在条件：$\sum(x_i - \bar{x})^2 \neq 0$

---

##### 3. 正规方程

> $$\sum \hat{\varepsilon}_i = 0 \quad \text{和} \quad \sum \hat{\varepsilon}_i x_i = 0$$

### - 2.3 参数解释

##### 1. 系统成分

- $E(Y_i | x_i) = \beta_0 + \beta_1 x_i$
- **$\beta_1$（斜率）**：$x$ 增加 1 单位 → $Y$ 平均增加 $\beta_1$ 单位
- **$\beta_0$（截距）**：$x = 0$ 时 $Y$ 的期望值（通常无实际意义）

---

##### 2. 随机成分

- $\sigma$：误差项的标准差
- 衡量 $Y$ 值偏离回归线的**平均距离**

### - 2.4 KQ 估计量的性质

##### 1. 无偏性

> $$E(\hat{\beta}_0, \hat{\beta}_1) = (\beta_0, \beta_1)$$

---

##### 2. 方差

> $$V(\hat{\beta}_1) = \frac{\sigma^2}{\sum(x_i - \bar{x})^2} = \frac{\sigma^2}{n S_x^2}$$

> $$V(\hat{\beta}_0) = \sigma^2\left[\frac{1}{n} + \frac{\bar{x}^2}{n S_x^2}\right]$$

---

##### 3. 正态假设下的性质

- KQ 估计量 = **ML 估计量**（正态分布下）
- ML 估计的 $\hat{\sigma}^2 = \frac{1}{n}\sum\hat{\varepsilon}_i^2$ 是**有偏的**

### - 2.5 $\sigma^2$ 的估计与置信区间

##### 1. 无偏方差估计

> $$\hat{\sigma}^2 = \frac{1}{n-2}\sum_{i=1}^{n}\hat{\varepsilon}_i^2$$

---

##### 2. $\hat{\beta}$ 的分布

- $\frac{1}{\sigma^2}\sum\hat{\varepsilon}_i^2 \sim \chi^2_{n-2}$
- $\hat{\beta}$ 与 $\hat{\sigma}^2$ 独立

---

##### 3. t-分布与置信区间

> $$\frac{\hat{\beta}_1 - \beta_1}{\hat{\sigma}_{\hat{\beta}_1}} \sim t_{n-2}$$

$1-\alpha$ 置信区间：
> $$[\hat{\beta}_1 - \hat{\sigma}_{\hat{\beta}_1} t_{1-\alpha/2}(n-2);\; \hat{\beta}_1 + \hat{\sigma}_{\hat{\beta}_1} t_{1-\alpha/2}(n-2)]$$

### - 2.6 平方和分解与 $R^2$

##### 1. 分解公式

> $$\underbrace{\sum(Y_i - \bar{Y})^2}_{\text{SST}} = \underbrace{\sum(Y_i - \hat{Y}_i)^2}_{\text{SSE}} + \underbrace{\sum(\hat{Y}_i - \bar{Y})^2}_{\text{SSM}}$$

| 符号 | 名称 | 含义 |
|------|------|------|
| **SST** | 总平方和 | $Y$ 的总变异 |
| **SSE** | 误差平方和 | 残差的变异 |
| **SSM** | 模型平方和 | 模型解释的变异 |

---

##### 2. 决定系数 $R^2$

> $$R^2 = \frac{\text{SSM}}{\text{SST}} = 1 - \frac{\text{SSE}}{\text{SST}} = r_{xY}^2$$

- $R^2$：模型解释的方差比例
- $R^2$ 也受 $x$ 的散布程度影响

---

##### 3. 自由度

| 平方和 | 自由度 | 原因 |
|--------|--------|------|
| SST | $n-1$ | $\sum(Y_i - \bar{Y}) = 0$ |
| SSE | $n-2$ | 正规方程给出 2 个约束 |
| SSM | $1$ | 仅由 $\hat{\beta}_1$ 决定 |

### - 2.7 预测

##### 1. 点预测

> $$\hat{Y}_{n+1} = \hat{\beta}_0 + \hat{\beta}_1 x_{n+1}$$

---

##### 2. 预测误差

- $E[\hat{Y}_{n+1} - Y_{n+1}] = 0$（无偏预测）
- $V[\hat{Y}_{n+1} - Y_{n+1}] = \sigma^2\left[1 + \frac{1}{n} + \frac{(x_{n+1}-\bar{x})^2}{\sum(x_i-\bar{x})^2}\right]$

---

##### 3. 预测区间

> $$[\hat{Y}_{n+1} \pm \hat{\sigma}_{\hat{Y}_{n+1}} \cdot t_{1-\alpha/2}(n-2)]$$

- 预测区间在 $\bar{x}$ 处最窄，远离 $\bar{x}$ 时变宽

### - 2.8 线性模型作为近似

##### 1. 模型误设

- 真实关系可能不是线性的（如二次关系）
- 线性模型在观测范围内可能是**合理的近似**
- **外推风险**：在观测范围外的预测可能完全错误

---

##### 2. 注意事项

- 所有结论依赖于**线性关系**假设
- 变量变换是可行的，但改变参数解释
- $E[g(Y)] \neq g[E(Y)]$（Jensen 不等式）

---

**💡 总结：**

简单线性回归是最基本的回归模型。KQ（最小二乘）估计量在正态假设下等价于 ML 估计，具有无偏性和最小方差。$R^2$ 衡量模型的解释力。预测区间反映参数不确定性和新观测的随机性。线性模型在观测范围内常是合理近似，但外推需谨慎。
