# 特征物理意义对照表

> 对应 `data_results/features_raw.csv` / `data_results/features_scaled.csv` 中的 17 个特征列。符号：$N=1024$ 为样本长度，$f_i$ 为第 $i$ 个频点频率，$P_i$ 为对应功率谱密度，$\sigma$ 为信号标准差。

| 特征（列名） | 中文名 | 公式 | 物理意义 | 与故障类型的关联 |
|---|---|---|---|---|
| mean | 均值 | $\frac{1}{N}\sum_{i=1}^{N} x_i$ | 信号直流分量，反映加速度零点偏移 | 对周期性冲击不敏感，主要反映传感器基线 |
| std | 标准差 | $\sqrt{\frac{1}{N-1}\sum_{i=1}^{N}(x_i-\bar x)^2}$ | 信号围绕均值的散布程度 | 整体振动强度增大，故障状态下通常偏高 |
| rms | 均方根 | $\sqrt{\frac{1}{N}\sum_{i=1}^{N} x_i^2}$ | 信号能量/有效值，表征振动总能量 | 三类故障的能量均可能升高 |
| peak | 峰值 | $\max_i \|x_i\|$ | 最大瞬时冲击幅值 | 局部剥落产生瞬态冲击时峰值显著增大 |
| p2p | 峰峰值 | $\max x_i - \min x_i$ | 最大与最小幅值之差 | 反映信号动态范围，冲击型故障下增大 |
| kurtosis | 峭度 | $\frac{\frac{1}{N}\sum(x_i-\bar x)^4}{\sigma^4}$ | 四阶统计量，衡量冲击/尖峰程度（正态≈3） | 对轴承表面剥落引起的瞬态冲击高度敏感 |
| skewness | 偏度 | $\frac{\frac{1}{N}\sum(x_i-\bar x)^3}{\sigma^3}$ | 三阶统计量，衡量分布不对称性 | 非对称冲击/调制效应导致偏度偏离 0 |
| crest_factor | 峰值因子 | $\frac{\text{peak}}{\text{rms}}$ | 峰值与有效值之比 | 冲击越尖锐该值越大，早期故障常升高 |
| shape_factor | 波形因子 | $\frac{\text{rms}}{\frac{1}{N}\sum\|x_i\|}$ | RMS 与平均绝对值之比 | 反映波形形状，故障时偏离正弦波形态 |
| impulse_factor | 脉冲因子 | $\frac{\text{peak}}{\frac{1}{N}\sum\|x_i\|}$ | 峰值与平均绝对值之比 | 对尖峰冲击敏感，早期故障诊断常用 |
| clearance_factor | 裕度因子 | $\frac{\text{peak}}{(\frac{1}{N}\sum\sqrt{\|x_i\|})^2}$ | 峰值与 sqrt 均值平方之比 | 对早期局部剥落引起的弱冲击较敏感 |
| fc | 重心频率 | $\frac{\sum f_i P_i}{\sum P_i}$ | 功率谱重心位置 | 反映共振频带能量分布，故障改变频带重心 |
| msf | 均方频率 | $\frac{\sum f_i^2 P_i}{\sum P_i}$ | 功率谱二阶矩 | 表征频谱能量在高频段的分布程度 |
| rmsf | 均方根频率 | $\sqrt{\text{msf}}$ | 频率轴上的能量有效位置 | 表征频谱能量中心到原点的距离 |
| freq_std | 频率标准差 | $\sqrt{\frac{\sum (f_i-\text{fc})^2 P_i}{\sum P_i}}$ | 频率分布的离散程度 | 频带拓宽时增大，反映调制与共振展宽 |
| spectral_mean | 频谱均值 | $\frac{1}{M}\sum A_k$ | 单边幅值谱的算术平均，$A_k$ 为谱线幅值 | 反映整体谱线强度水平 |
| max_psd | 最大功率谱密度 | $\max_k P_k$ | 功率谱密度峰值 | 共振峰强弱，损伤严重时往往增强 |
