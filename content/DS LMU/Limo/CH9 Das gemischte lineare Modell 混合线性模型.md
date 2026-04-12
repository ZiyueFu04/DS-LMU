### - 9.1 动机：分组数据

##### 1. 问题

- 阅读促进研究：实验按**班级**进行
- 同一班级的学生具有**相关的误差项**（聚类数据）
- 违反了独立性假设

---

##### 2. 解决方案

- 引入**班级效应**
- 若将班级效应作为**固定效应**：参数太多
- → 将班级效应作为**随机效应**（混合线性模型）

### - 9.2 随机截距模型

##### 1. 模型定义

> $$Y_{ij} = x_{ij}'\beta + \gamma_i + \varepsilon_{ij}, \quad i = 1, \ldots, g;\; j = 1, \ldots, n_i$$

- $\varepsilon_{ij} \sim N(0, \sigma^2)$（个体误差）
- $\gamma_i \sim N(0, \sigma^2_\gamma)$（随机截距）
- $\gamma_i$ 与 $\varepsilon$ 独立

---

##### 2. 边际模型

> $$Y_{ij} = x_{ij}'\beta + \delta_{ij}, \quad \delta_{ij} = \varepsilon_{ij} + \gamma_i$$

| 性质 | 公式 |
|------|------|
| 组内方差 | $\text{Var}(\delta_{ij}) = \sigma^2 + \sigma^2_\gamma$ |
| 组内协方差 | $\text{Cov}(\delta_{ij_1}, \delta_{ij_2}) = \sigma^2_\gamma$ |
| 组间协方差 | $\text{Cov}(\delta_{i_1 j_1}, \delta_{i_2 j_2}) = 0$ |

- → 同一组内观测**正相关**
- 这是一般的广义线性模型（GLS 框架）

### - 9.3 纵向数据（重复测量）

##### 1. 模型

> $$Y_{ij} = x_{ij}'\beta + \gamma_i + \varepsilon_{ij}, \quad \varepsilon_i \sim N(0, \sigma^2 \Sigma_i)$$

- $Y_{ij}$：个体 $i$ 在时间 $j$ 的观测
- $\Sigma_i$：个体内相关结构
- $\gamma_i$：随机效应

---

##### 2. 边际模型

> $$Y = X\beta + \delta, \quad \delta \sim N(0, \text{diag}(\sigma^2\Sigma_i) + \text{diag}[\sigma^2_\gamma e_i e_i'])$$

### - 9.4 推断

##### 1. 估计方法

- 使用边际模型（GLS 框架）
- ML 或 REML 估计 $\vartheta$（方差参数）和 $\beta$

> $$l(\beta, \vartheta) = -\frac{1}{2}(\ln|V(\vartheta)| + (Y-X\beta)'V^{-1}(\vartheta)(Y-X\beta))$$

---

##### 2. 结果解释

| 参数 | 含义 |
|------|------|
| $\beta_k$（固定效应） | 与线性模型相同 |
| $\hat{\sigma}^2_\varepsilon$ | 残差方差 |
| $\hat{\sigma}^2_\gamma$ | 随机效应方差（方差分量） |
| $\frac{\sigma^2_\gamma}{\sigma^2_\gamma + \sigma^2_\varepsilon}$ | **组内相关系数 (ICC)** |

- ICC：随机效应占总方差的比例

### - 9.5 模型比较：固定效应 vs. 混合模型

| 论点 | 随机效应 | 固定效应 |
|------|---------|---------|
| 参数量 | 少 | 多（每组一个） |
| 时变变量 | 可纳入 | 可估计 |
| 模型假设 | $\gamma_i \perp x$ | 无此假设 |
| 解释 | 更有意义 | 仅组内 |

### - 9.6 扩展

- 多个随机效应（如"人"和"词"）
- **随机斜率**模型
- 随机效应的预测（BLUP）
- 不同类型的 $R^2$

---

**💡 总结：**

混合线性模型通过引入随机效应来处理分组/纵向数据中的组内相关性。随机截距模型是最基本的变体，假设每组有一个来自正态分布的随机偏移。边际模型揭示了组内正相关结构（ICC 衡量其强度）。参数通过 ML/REML 估计。相比固定效应模型，混合模型参数更少、可纳入时变变量，但需要随机效应与协变量独立的假设。
