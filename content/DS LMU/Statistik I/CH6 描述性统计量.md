# CH6 描述性统计量

> 来源：main-embed.pdf (Statistik I, LMU München, Fabian Scheipl, SoSe 2025)

---

## 6.1 位置度量 (Lagemaße) ⭐

### 众数 (Modus)

$$x_{\text{mod}} = \arg\max_x f(x)$$

- 唯一适用于**所有尺度**的中心度量
- 多峰分布可有多个众数

### 中位数 (Median)

$$x_{\text{med}} = \begin{cases} x_{(\frac{n+1}{2})} & n \text{ 为奇数} \\ \frac{1}{2}(x_{(\frac{n}{2})} + x_{(\frac{n}{2}+1)}) & n \text{ 为偶数} \end{cases}$$

- 适用于**有序及以上**尺度
- 对离群值**稳健**（不受极端值影响）

### 分位数 (Quantil)

$$\tilde{x}_p = x_{(\lceil np \rceil)} \text{（简化版本）}$$

- 常用：四分位数 Q1 ($p=0.25$)，Q3 ($p=0.75$)

### 算术平均 (Arithmetisches Mittel)

$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$

- 适用于**区间及以上**尺度
- **不稳健**：受离群值影响大
- 数学性质优良：$\sum_{i=1}^{n}(x_i - \bar{x}) = 0$

### 几何平均 (Geometrisches Mittel)

$$\bar{x}_{\text{geom}} = \left(\prod_{i=1}^{n} x_i\right)^{1/n} = \exp\left(\frac{1}{n}\sum_{i=1}^{n} \ln(x_i)\right)$$

- 适用于**比率尺度**（正值数据）
- 应用：增长率、收益率平均

### 调和平均 (Harmonisches Mittel)

$$\bar{x}_{\text{harm}} = \frac{n}{\sum_{i=1}^{n} \frac{1}{x_i}}$$

- 应用：平均速度、平均比率

### 截尾均值 (Getrimmtes Mittel)

$$\bar{x}_{\alpha} = \frac{1}{n - 2\lfloor n\alpha \rfloor} \sum_{i=\lfloor n\alpha \rfloor + 1}^{n - \lfloor n\alpha \rfloor} x_{(i)}$$

- 去掉最大和最小各 $\alpha \times 100\%$ 后求均值
- 折中：比均值稳健，比中位数利用更多信息

---

## 6.2 离散度量 (Streuungsmaße) ⭐

### 极差 (Range)

$$R = x_{(n)} - x_{(1)}$$

- 简单但信息量少，受离群值影响大

### 四分位距 (IQR)

$$\text{IQR} = \tilde{x}_{0.75} - \tilde{x}_{0.25} = Q3 - Q1$$

- **稳健**的离散度量
- 箱线图中"箱体"的长度

### 方差 (Varianz)

$$s_x^2 = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2 = \frac{1}{n-1}\left(\sum x_i^2 - n\bar{x}^2\right)$$

- 除以 $n-1$（Bessel 校正）→ 无偏估计
- 单位：原单位的平方

### 标准差 (Standardabweichung)

$$s_x = \sqrt{s_x^2}$$

- 与原数据同单位，更直观

### 变异系数 (Variationskoeffizient)

$$v = \frac{s_x}{\bar{x}}$$

- 无量纲，可比较不同量级的数据集
- 要求 $\bar{x} > 0$

### 平均绝对偏差 (MAD)

$$\text{MAD} = \frac{1}{n} \sum_{i=1}^{n} |x_i - \bar{x}|$$

- 比 $s_x$ 更稳健

---

## 6.3 分布形态

### 位置规则 (Lageregeln)

对于对称、单峰分布：$\bar{x} \approx x_{\text{med}} \approx x_{\text{mod}}$

| 偏斜方向 | 关系 |
|----------|------|
| **对称** | $\bar{x} \approx x_{\text{med}} \approx x_{\text{mod}}$ |
| **左偏（右尾长）** | $\bar{x} > x_{\text{med}} > x_{\text{mod}}$ |
| **右偏（左尾长）** | $\bar{x} < x_{\text{med}} < x_{\text{mod}}$ |

### 偏度 (Schiefe)

**分位数偏度系数**：

$$g_p = \frac{(\tilde{x}_{1-p} - \tilde{x}_{\text{med}}) - (\tilde{x}_{\text{med}} - \tilde{x}_p)}{\tilde{x}_{1-p} - \tilde{x}_p}$$

**矩偏度系数**：

$$g_m = \frac{m_3}{s_x^3} \text{，其中 } m_3 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^3$$

- $g = 0$：对称
- $g > 0$：左偏
- $g < 0$：右偏

### 峰度 (Kurtosis/Wölbung)

$$k = \frac{m_4}{s_x^4} \text{，其中 } m_4 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^4$$

- 衡量**极端值**出现的频率
- **超额峰度**：$k - 3$（正态分布的峰度为 3）
- $k > 3$：**尖峰（重尾）**，极端值比正态分布多
- $k < 3$：**平峰（轻尾）**，极端值比正态分布少

---

💡 **总结**：描述性统计量从位置、离散和形态三个维度概括数据特征。均值和中位数是最常用的中心度量，中位数更稳健。标准差和 IQR 是核心离散度量。偏度和峰度描述分布的对称性和尾部特征。选择统计量时需考虑数据的测量尺度和是否存在离群值。
