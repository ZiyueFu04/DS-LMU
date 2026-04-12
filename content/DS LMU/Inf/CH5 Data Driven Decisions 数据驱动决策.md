### - 5.1 Significance Tests and p-value 显著性检验与 p 值

##### 1. 假设检验的基本框架

- **零假设 $H_0$**：待检验的假设（如 $\theta = \theta_0$）
- **备择假设 $H_1$**：与零假设对立的假设
- **检验统计量**：从数据计算的量，用于决定是否拒绝 $H_0$

---

##### 2. p 值的定义

> p 值是在 $H_0$ 为真的假设下，观察到与当前数据**同等极端或更极端**结果的概率。

- p 值越小，反对 $H_0$ 的证据越强
- 常用阈值：$\alpha = 0.05$（显著）或 $\alpha = 0.01$（高度显著）
- **注意**：p 值不是 $H_0$ 为真的概率！

### - 5.2 Statistical Hypothesis Tests 统计假设检验

##### 1. 第一类错误与第二类错误

| | $H_0$ 为真 | $H_1$ 为真 |
|---|---|---|
| **拒绝 $H_0$** | ❌ 第一类错误 (Type I, $\alpha$) | ✅ 正确 |
| **不拒绝 $H_0$** | ✅ 正确 | ❌ 第二类错误 (Type II, $\beta$) |

- **显著性水平 $\alpha$**：$P(\text{拒绝 } H_0 | H_0 \text{ 为真})$
- **检验功效 (Power) = $1 - \beta$**：$P(\text{拒绝 } H_0 | H_1 \text{ 为真})$

### - 5.3 Classical Statistical Parameter Tests 经典参数检验

##### 5.3.1 基于似然的检验

**似然比检验 (Likelihood Ratio Test)**：
$$LR = 2\{\ell(\hat{\theta}_{unrestricted}) - \ell(\hat{\theta}_{restricted})\} \stackrel{a}{\sim} \chi^2_q$$

**Wald 检验**：基于参数估计与零假设值的距离
$$W = (\hat{\theta} - \theta_0)^\top I(\hat{\theta})(\hat{\theta} - \theta_0) \stackrel{a}{\sim} \chi^2_p$$

**Score 检验 (Rao 检验)**：基于得分函数在 $H_0$ 下的值，只需计算受限模型的 Fisher 信息

---

##### 5.3.2 卡方检验 (Chi-squared Tests)

- **Pearson 卡方检验**：检验分类数据的拟合优度
$$X^2 = \sum \frac{(O_i - E_i)^2}{E_i} \sim \chi^2_{k-1}$$

---

##### 5.3.3 分布自由检验 (Distribution-Free Tests)

- 不依赖特定分布假设的非参数检验
- 包括符号检验、秩和检验等

---

##### 5.3.4 Kolmogorov-Smirnov 检验

- 比较经验分布函数与理论分布函数
- 统计量：$D_n = \sup_y |F_n(y) - F_0(y)|$
- 用于检验数据是否来自特定分布

### - 5.4 Power of a Test 检验功效

- 检验功效 = $1 - \beta$ = 正确拒绝错误零假设的概率
- 功效随样本量 $n$ 增大而增大
- 功效分析用于确定实验所需的样本量

### - 5.5 Neyman-Pearson Lemma

> **Neyman-Pearson 引理**：在给定显著性水平 $\alpha$ 的所有检验中，似然比检验具有**最大功效**。

- 即似然比检验是最优检验
- 为似然比检验的广泛使用提供了理论支持

### - 5.6 Testing and Confidence Intervals 检验与置信区间

- 置信区间与假设检验**对偶**：
  - 若 $\theta_0 \notin CI$（置信水平 $1-\alpha$），则在显著性水平 $\alpha$ 下拒绝 $H_0: \theta = \theta_0$
  - 反之亦然

### - 5.7 Multiple Testing 多重检验

- 同时进行 $m$ 个检验时，假阳性率膨胀
- **Bonferroni 校正**：$\alpha_{adjusted} = \alpha / m$
- **Benjamini-Hochberg (BH) 程序**：控制错误发现率 (FDR)

### - 5.8 Universal Inference 通用推断

- 基于似然分割 (split likelihood) 的新方法
- 在非正则情况下也能提供有效的假设检验

### - 5.9 Sensitivity, Specificity, Accuracy 灵敏度、特异度、准确率

| 指标 | 定义 | 公式 |
|------|------|------|
| **灵敏度 (Sensitivity/Recall)** | 真正阳性中被正确识别的比例 | $TP/(TP+FN)$ |
| **特异度 (Specificity)** | 真正阴性中被正确识别的比例 | $TN/(TN+FP)$ |
| **准确率 (Accuracy)** | 所有正确分类的比例 | $(TP+TN)/n$ |
| **精确率 (Precision)** | 预测为阳性中真正阳性的比例 | $TP/(TP+FP)$ |

---

**💡 总结：**

假设检验是统计推断的核心工具。似然比检验在理论最优（Neyman-Pearson），三种经典检验（LR、Wald、Score）渐近等价。多重检验校正确保科学发现的可信度。灵敏度和特异度是医学诊断和分类模型评估的关键指标。
