### - 6.1 Simple Linear Model 简单线性模型

##### 1. 模型设定

简单线性回归模型：

$$Y_i = \beta_0 + \beta_1 x_i + \varepsilon_i, \quad i = 1, \ldots, n$$

- $Y_i$：响应变量（因变量）
- $x_i$：预测变量（自变量/协变量）
- $\beta_0$：截距，$\beta_1$：斜率
- $\varepsilon_i$：误差项，通常假设 $\varepsilon_i \sim N(0, \sigma^2)$ i.i.d.

---

##### 2. 最小二乘估计 (OLS)

最小化残差平方和：

$$\hat{\beta} = \arg\min_\beta \sum_{i=1}^n (y_i - \beta_0 - \beta_1 x_i)^2$$

- 等价于假设正态分布后的**最大似然估计**
- 解析解存在（矩阵形式 $\hat{\beta} = (X^\top X)^{-1} X^\top y$）

---

##### 3. 模型评估

- **$R^2$ 决定系数**：模型解释的方差比例
- **残差分析**：检查模型假设是否成立
- **置信区间**：对 $\beta_0, \beta_1$ 构建置信区间

### - 6.2 Multiple Linear Regression 多元线性回归

##### 1. 矩阵表示

$$Y = X\beta + \varepsilon$$

- $Y \in \mathbb{R}^n$：响应向量
- $X \in \mathbb{R}^{n \times p}$：设计矩阵
- $\beta \in \mathbb{R}^p$：参数向量
- OLS 估计：$\hat{\beta} = (X^\top X)^{-1} X^\top y$

---

##### 2. 推断

- $\hat{\beta} \sim N(\beta, \sigma^2(X^\top X)^{-1})$
- 单个系数的 t 检验：$t_j = \hat{\beta}_j / SE(\hat{\beta}_j)$
- 整体模型的 F 检验：$H_0: \beta_1 = \beta_2 = \cdots = \beta_p = 0$

### - 6.3 Logistic Regression 逻辑回归

##### 1. 分类问题的回归方法

当响应变量为二元 $Y \in \{0, 1\}$ 时：

$$P(Y=1|x) = \frac{\exp(\beta_0 + \beta_1 x)}{1 + \exp(\beta_0 + \beta_1 x)}$$

等价于 logit 链接函数：

$$\text{logit}(P(Y=1|x)) = \log\frac{P(Y=1|x)}{1-P(Y=1|x)} = \beta_0 + \beta_1 x$$

---

##### 2. 估计

- 使用最大似然估计（非线性优化）
- 对数似然：$\ell(\beta) = \sum [y_i \log \hat{p}_i + (1-y_i)\log(1-\hat{p}_i)]$
- 渐近正态性适用：$\hat{\beta} \stackrel{a}{\sim} N(\beta, I^{-1}(\beta))$

### - 6.4 Generalized Linear Models 广义线性模型 (GLM)

##### 1. GLM 的三大组成

| 组件 | 说明 |
|------|------|
| **随机成分** | $Y$ 的分布（正态/二项/Poisson 等，属于指数族） |
| **系统成分** | 线性预测器 $\eta = X\beta$ |
| **链接函数** | $g(\mu) = \eta$，连接均值与线性预测器 |

---

##### 2. 常见 GLM 实例

| 模型 | 分布 | 链接函数 | 应用场景 |
|------|------|----------|----------|
| 线性回归 | 正态 | 恒等 $g(\mu)=\mu$ | 连续响应 |
| 逻辑回归 | 二项 | Logit $g(\mu)=\log(\mu/(1-\mu))$ | 二分类 |
| Poisson 回归 | Poisson | Log $g(\mu)=\log(\mu)$ | 计数数据 |

---

**💡 总结：**

回归是统计建模的核心工具。从简单线性回归到 GLM 的框架统一了不同类型响应变量的建模方法。关键是理解链接函数如何将线性预测器与响应变量的分布联系起来。OLS = 正态分布下的 MLE，这一等价性贯穿统计学习与机器学习。
