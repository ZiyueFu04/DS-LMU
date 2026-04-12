### - 5.1 虚拟编码与效应编码

##### 1. 虚拟编码 (Dummy-Coding)

> $$Z_k(C) = \begin{cases} 1 & C = k \\ 0 & C \neq k \end{cases}, \quad k = 1, \ldots, K$$

---

##### 2. 效应编码 (Effekt-Kodierung)

> $$Z_k^e(C) = \begin{cases} 1 & C = k \\ 0 & C \neq k, C \neq K \\ -1 & C = K \end{cases}, \quad k = 1, \ldots, K-1$$

---

##### 3. 三种参数化方式

| 编码方式 | 模型 | 截距含义 | $\tau_k$ 含义 |
|---------|------|---------|--------------|
| **均值模型** | $Y_{kl} = \mu_k + \varepsilon$ | 无截距 | 各组均值 |
| **效应编码** | $Y_{kl} = \mu + \tau_k + \varepsilon,\; \sum\tau_k=0$ | 总均值 | 偏离总均值 |
| **参考组编码** | $Y_{kl} = \mu_K + \tau_k + \varepsilon,\; \tau_K=0$ | 参考组均值 | 偏离参考组 |

- 三种编码 → **相同**的模型拟合（相同 $R^2$）
- 参数可直接互相转换

### - 5.2 单因素方差分析 (One-way ANOVA)

##### 1. 检验假设

> $H_0: \mu_1 = \mu_2 = \cdots = \mu_K$

- 等价于 $H_0: \tau_1 = \tau_2 = \cdots = \tau_{K-1} = 0$

---

##### 2. F 检验

$$F = \frac{\text{SSM}/(K-1)}{\text{SSE}/(n-K)} \sim F(K-1, n-K) \quad \text{在 } H_0 \text{ 下}$$

### - 5.3 双因素方差分析 (Two-way ANOVA)

##### 1. 无交互模型

> $$Y_{kl} = \mu + \tau_k + \gamma_l + \varepsilon_{kl}$$

- $\tau_k$：因子 $C$（$K_1$ 水平）的效应
- $\gamma_l$：因子 $D$（$K_2$ 水平）的效应

**检验：**
- $H_0: \tau_1 = \cdots = \tau_{K_1-1} = 0$（因子 $C$ 无效应）
- $H_0: \gamma_1 = \cdots = \gamma_{K_2-1} = 0$（因子 $D$ 无效应）

---

##### 2. 含交互模型

> $$Y_{kl} = \mu + \tau_k + \gamma_l + (\tau\gamma)_{kl} + \varepsilon_{kl}$$

- **交互效应**：一个变量的影响取决于另一个变量的值
- 检验：$H_0: (\tau\gamma)_{11} = \cdots = (\tau\gamma)_{K_1-1,K_2-1} = 0$
- 图形判断：效应曲线**不平行** → 存在交互

---

##### 3. 参数约束

效应编码：$\sum_k \tau_k = 0$，$\sum_l \gamma_l = 0$，$\sum_k(\tau\gamma)_{kl} = 0$，$\sum_l(\tau\gamma)_{kl} = 0$

参考编码：$\tau_{K_1} = 0$，$\gamma_{K_2} = 0$，$(\tau\gamma)_{K_1 l} = 0$，$(\tau\gamma)_{k K_2} = 0$

### - 5.4 协方差分析 (ANCOVA)

##### 1. 模型（分组 + 连续变量）

> $K=3$ 组 + 连续变量 $x$ → 三条**平行线**：
> $$Y_{kl} = \alpha_k + \beta x_{kl} + \varepsilon_{kl}$$

- 各组截距不同，斜率相同

---

##### 2. 含交互（不同斜率）

> $$Y_{kl} = \alpha_k + \beta_k x_{kl} + \varepsilon_{kl}$$

- 检验交互 = 检验斜率是否相同：$H_0: \beta_1 = \beta_2 = \beta_3$

### - 5.5 平方和类型

| 类型 | 名称 | 特点 |
|------|------|------|
| **Type I** | 顺序平方和 | 依赖变量进入顺序 |
| **Type II** | 偏平方和（无高阶交互） | 不含高阶项 |
| **Type III** | 偏平方和 | 控制所有其他效应 |

- 有交互时，简单系数**难以直接解释**
- 推荐使用 Effect Plots 可视化

### - 5.6 多重检验与同时置信区间

##### 1. 问题

- 同时进行多个检验 → 至少一个假阳性概率 > $\alpha$
- 需要控制**多重水平** (multiples Niveau)

---

##### 2. 校正方法

| 方法 | 特点 |
|------|------|
| **Bonferroni** | 简单通用：$\alpha_l = \alpha/k$；检验多时功效低 |
| **Scheffé** | 适用于线性模型中大量假设 |
| **Tukey / Hothorn** | 基于最大统计量；R 包 `multcomp` |
| **闭合检验** | 多组比较时功效更高 |

---

##### 3. Scheffé 置信区间

> $$\hat{\beta}_j \pm \sqrt{p' F_{1-\alpha}(p', n-p')} \cdot \hat{\sigma}_{\hat{\beta}_j}$$

- 对所有线性组合 $a'\beta$ 同时有效

---

**💡 总结：**

离散影响因子通过虚拟/效应编码纳入线性模型。单因素 ANOVA 检验组间均值差异，双因素 ANOVA 分析主效应和交互效应。交互效应意味着一个变量的影响随另一变量而变化。ANCOVA 结合分组和连续变量。Type I/II/III 平方和适用于不同场景。多重比较需使用 Bonferroni、Scheffé 或 Tukey 校正。
