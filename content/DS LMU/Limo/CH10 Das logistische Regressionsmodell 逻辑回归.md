### - 10.1 二分类问题

##### 1. 从连续到二值

- 之前：$Y$ 为连续变量（条件正态）
- 现在：$Y \in \{0, 1\}$（二元结果）

**示例：**

| 场景 | $Y=1$ | $X$ |
|------|-------|-----|
| 流行病学 | 发病 | 暴露、性别、年龄 |
| 金融 | 违约 | 个人特征 |
| 政治 | 支持某党 | 性格特征 |
| 教育 | 通过考试 | 教学方法 |
| 工程 | 零件失效 | 载荷 |

---

##### 2. 线性模型的问题

- $E(Y_i|x_i) = \beta_0 + \beta_1 x_i$ 可能 **< 0 或 > 1**
- 在边界处近似很差

### - 10.2 逻辑回归模型

##### 1. 模型定义

> $$Y_i \sim \text{Ber}(\pi_i)$$
> $$\pi_i = P(Y_i = 1|x_i) = G(x_i'\beta) = \frac{1}{1 + \exp(-x_i'\beta)}$$
> $$\ln\frac{\pi_i}{1-\pi_i} = x_i'\beta$$

| 术语 | 含义 |
|------|------|
| $\ln\frac{\pi_i}{1-\pi_i}$ | Log-odds（对数几率） |
| $\eta_i = x_i'\beta$ | 线性预测子 |
| $G(\eta) = (1+e^{-\eta})^{-1}$ | 响应函数（Sigmoid） |

---

##### 2. 参数解释

> $x_k$ 增加 1 单位：
> - Log-odds 增加 $\beta_k$
> - Odds 乘以 $e^{\beta_k}$
> - **Odds Ratio = $e^{\beta_k}$**

| 概率 | Odds | Log-odds |
|------|------|----------|
| 0.01 | 1/99 | -4.6 |
| 0.1 | 1/9 | -2.2 |
| 0.5 | 1 | 0 |
| 0.9 | 9 | 2.2 |
| 0.99 | 99 | 4.6 |

---

##### 3. 注意

- 线性模型的所有变体都可迁移：虚拟编码、交互、多项式、样条
- **无方差参数** $\sigma$（$\text{Var}(Y) = \pi(1-\pi)$）
- 无需正态性假设（$Y$ 总是 Bernoulli 分布）

### - 10.3 ML 估计

##### 1. 似然函数

> $$L(\beta) = \prod_{i=1}^{n} G(x_i'\beta)^{Y_i}(1 - G(x_i'\beta))^{1-Y_i}$$

> $$\ln L(\beta) = \sum Y_i \ln G(x_i'\beta) + (1-Y_i)\ln(1 - G(x_i'\beta))$$

---

##### 2. Score 方程

> $$s(\hat{\beta}_{\text{ML}}) = \sum_{i=1}^{n}(Y_i - G(x_i'\hat{\beta}_{\text{ML}}))x_i = 0$$

- 非线性方程，需迭代求解（IWLS：迭代加权最小二乘）

---

##### 3. 渐近性质

> $$\hat{\beta}_{\text{ML}} \xrightarrow{a} N(\beta, F^{-1}(\beta))$$

- Fisher 信息矩阵：$F(\beta) = X'D(\beta)X$
- $D(\beta) = \text{diag}\{G(x_i'\beta)(1 - G(x_i'\beta))\}$

---

##### 4. 存在性与唯一性

- **唯一性**：似然函数凹 → 解唯一
- **存在性**：需 0/1 不能被线性分离
- 若完全分离 → $\hat{\beta} \to \infty$

### - 10.4 推断

##### 1. Wald 置信区间

> $$\hat{\beta}_k \pm \hat{\sigma}_{\hat{\beta}_k} z_{1-\alpha/2}$$

- Odds Ratio 的 CI：$\exp[\hat{\beta}_k \pm \hat{\sigma}_{\hat{\beta}_k} z_{1-\alpha/2}]$
- 无 t 分布（没有 $\sigma$ 参数需要估计）

---

##### 2. Wald 检验（线性假设）

> $$W = (A\hat{\beta}-c)'(AF^{-1}(\hat{\beta})A')^{-1}(A\hat{\beta}-c) \xrightarrow{a} \chi^2(a)$$

---

##### 3. 似然比检验

> $$\text{LQ} = -2\{\ln L(\hat{\hat{\beta}}) - \ln L(\hat{\beta})\} \xrightarrow{a} \chi^2(a)$$

- Wald 与 LRT **有限样本下不等价**，仅渐近等价

### - 10.5 模型评估

##### 1. ROC 曲线

- 灵敏度：$P(\hat{Y}=1|Y=1) = S_1(c)$
- 1-特异度：$P(\hat{Y}=1|Y=0) = S_0(c)$
- ROC 曲线 = $(S_0(c), S_1(c))$ 的轨迹
- **对单调变换不变**

---

##### 2. AUC

> $$\text{AUC} = \int_0^1 \text{ROC}(t)\, dt = P(m_1 > m_0)$$

- 经验 AUC = 一致对数 / 总对数

### - 10.6 病例对照研究

##### 1. 关键结果

> 总体中 $P_0(Y=1|X=x) = G(\alpha + \beta x)$

> 样本中 $P_S(Y=1|X=x) = G\left(\alpha + \ln\frac{d_1}{d_2} + \beta x\right)$

- $\beta$ 的估计在病例对照研究中**仍然有效**
- 仅截距 $\alpha$ 不可估计

---

**💡 总结：**

逻辑回归是建模二元结果的标准方法。Sigmoid 链接函数确保预测概率在 $[0,1]$ 内。参数在 Log-odds 尺度上线性，指数化后得到 Odds Ratio。ML 估计通过 IWLS 迭代求解，渐近正态。Wald 检验和 LRT 用于假设检验。ROC/AUC 评估分类性能。一个重要性质：逻辑回归在病例对照研究中仍可正确估计 $\beta$。
