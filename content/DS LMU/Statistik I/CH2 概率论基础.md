# CH2 概率论基础

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 2.1 概率的基本概念

### 拉普拉斯概率 (Laplace-Wahrscheinlichkeit)

$$P(A) = \frac{|A|}{|\Omega|} = \frac{\text{有利结果数}}{\text{所有等可能结果数}}$$

- 前提：所有基本结果**等可能**
- 仅适用于有限样本空间

### 概率的频率解释

- 重复实验 $n$ 次，事件 $A$ 发生 $n_A$ 次
- **相对频率**：$h_n(A) = n_A / n$
- 当 $n \to \infty$ 时，$h_n(A)$ 收敛于 $P(A)$

---

## 2.2 Kolmogorov 公理体系 ⭐

设 $(\Omega, \mathcal{A}, P)$ 为概率空间：

| 公理 | 内容 |
|------|------|
| **非负性** | $P(A) \geq 0 \quad \forall A \in \mathcal{A}$ |
| **规范性** | $P(\Omega) = 1$ |
| **可加性** | 若 $A_1, A_2, \ldots$ 两两互斥，则 $P(\bigcup_i A_i) = \sum_i P(A_i)$ |

### 由公理导出的性质

- $P(\emptyset) = 0$
- $P(\bar{A}) = 1 - P(A)$
- $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
- 若 $A \subseteq B$，则 $P(A) \leq P(B)$

---

## 2.3 组合计数

### 排列与组合

| 情况 | 公式 | 说明 |
|------|------|------|
| **排列** (有顺序) | $\frac{n!}{(n-k)!}$ | 从 $n$ 中取 $k$ 个排列 |
| **组合** (无顺序) | $\binom{n}{k} = \frac{n!}{k!(n-k)!}$ | 从 $n$ 中选 $k$ 个 |
| **有放回组合** | $\binom{n+k-1}{k}$ | 允许重复选取 |

### 常用公式

- $n! = n \times (n-1) \times \cdots \times 1$
- $\binom{n}{0} = \binom{n}{n} = 1$
- 二项式定理：$(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k}$

---

## 2.4 条件概率 ⭐

$$P(A|B) = \frac{P(A \cap B)}{P(B)}, \quad P(B) > 0$$

> "在 $B$ 已发生的条件下，$A$ 发生的概率"

### 乘法法则

$$P(A \cap B) = P(A|B) \cdot P(B) = P(B|A) \cdot P(A)$$

### 全概率公式

若 $B_1, B_2, \ldots, B_k$ 是样本空间的一个**划分**：

$$P(A) = \sum_{i=1}^{k} P(A|B_i) \cdot P(B_i)$$

---

## 2.5 贝叶斯定理 ⭐⭐

$$P(B_j|A) = \frac{P(A|B_j) \cdot P(B_j)}{\sum_{i=1}^{k} P(A|B_i) \cdot P(B_i)}$$

### 赔率表示 (Odds-Form)

$$\underbrace{\frac{P(B_j|A)}{P(\bar{B}_j|A)}}_{\text{后验赔率}} = \underbrace{\frac{P(A|B_j)}{P(A|\bar{B}_j)}}_{\text{似然比}} \times \underbrace{\frac{P(B_j)}{P(\bar{B}_j)}}_{\text{先验赔率}}$$

### 术语

| 术语 | 含义 |
|------|------|
| **先验概率** $P(B_j)$ | 观察数据前对假设的信念 |
| **似然** $P(A|B_j)$ | 假设下数据的概率 |
| **后验概率** $P(B_j|A)$ | 观察数据后对假设的信念 |
| **似然比 (LR)** | $P(A|B) / P(A|\bar{B})$，证据的强度 |

---

## 2.6 随机独立性

两个事件 $A$ 和 $B$ **独立**，当且仅当：

$$P(A \cap B) = P(A) \cdot P(B)$$

等价于：$P(A|B) = P(A)$

> 注意：独立 ≠ 互斥！互斥（$P(A \cap B) = 0$）通常意味着不独立

### 多个事件的独立性

$A_1, A_2, \ldots, A_n$ 相互独立 ⟺ 对任意子集 $I \subseteq \{1, \ldots, n\}$：

$$P\left(\bigcap_{i \in I} A_i\right) = \prod_{i \in I} P(A_i)$$

---

💡 **总结**：概率论建立在 Kolmogorov 三条公理之上。条件概率是理解事件间关系的关键工具。贝叶斯定理将先验知识与观测数据结合更新信念，是统计推断的核心。独立性假设简化了概率计算，但在实际中需要谨慎验证。
