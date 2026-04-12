### - 7.1 Modeling Dependence 建模依赖关系

##### 1. 从单变量到多变量

- 回归模型中，我们关注 $Y$ 对 $x$ 的依赖关系
- 关键问题：哪些协变量应该进入模型？→ **模型选择**

### - 7.2 Training and Test Data 训练数据与测试数据

##### 1. 数据分割的核心思想

- **训练集**：用于拟合模型参数
- **测试集**：用于评估模型在**未见数据**上的表现
- **验证集**：用于超参数调优

---

##### 2. 泛化误差 (Generalization Error)

模型在**新数据**上的预期表现，而非在训练数据上的表现。

- 训练误差 $\downarrow$ 不一定意味着泛化误差 $\downarrow$
- **过拟合 (Overfitting)**：模型在训练集上表现很好，但泛化能力差

---

##### 3. 交叉验证 (Cross-Validation)

- K 折交叉验证：数据分为 K 份，轮流作为验证集
- 估计泛化误差的无偏方法

### - 7.3 AIC and BIC 赤池信息量准则与贝叶斯信息量准则

##### 1. AIC (Akaike Information Criterion)

$$AIC = -2\ell(\hat{\theta}) + 2p$$

- $p$：模型参数数量
- 基于KL散度的信息论推导
- **目标**：选择使 AIC 最小的模型
- 倾向于选择较复杂的模型

---

##### 2. BIC (Bayesian Information Criterion)

$$BIC = -2\ell(\hat{\theta}) + p \log(n)$$

- 与 AIC 类似，但对参数数量的惩罚更重（当 $n > 7$ 时 $\log(n) > 2$）
- 基于贝叶斯后验概率推导
- 倾向于选择更简洁的模型

---

##### 3. AIC vs BIC

| 准则 | 理论基础 | 惩罚项 | 目标 | 一致性 |
|------|----------|--------|------|--------|
| **AIC** | KL散度最小化 | $2p$ | 预测最优 | ❌ 不保证 |
| **BIC** | 贝叶斯后验 | $p\log n$ | 真实模型 | ✅ 一致的 |

### - 7.4 AIC, BIC and Hypothesis Testing AIC/BIC 与假设检验

- AIC/BIC 与似然比检验有内在联系
- AIC 等价于在特定惩罚下的模型选择
- BIC 渐近等价于 Bayes Factor

### - 7.5 Forward Selection and Small Data Adjustment 前向选择与小数据调整

##### 1. 逐步选择方法

- **前向选择**：从空模型开始，逐步加入变量
- **后向消除**：从全模型开始，逐步删除变量
- **双向逐步**：结合前向和后向

---

##### 2. 小数据调整

- 样本量小时，AIC 修正版 $AIC_c$ 更可靠：

$$AIC_c = AIC + \frac{2p(p+1)}{n-p-1}$$

### - 7.6 Model Selection and Dimension 模型选择与维度

- **维度灾难 (Curse of Dimensionality)**：高维数据中模型选择变得更加困难
- 正则化方法作为模型选择的替代（如 Lasso）

---

**💡 总结：**

模型选择是在模型复杂度与拟合优度之间寻找平衡。AIC 侧重预测能力，BIC 侧重识别真实模型。交叉验证提供了数据驱动的模型评估方法，而信息准则提供了理论更优雅的选择框架。
