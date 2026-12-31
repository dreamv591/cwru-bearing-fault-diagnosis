# CWRU 轴承故障智能诊断

基于凯斯西储大学（CWRU）轴承振动数据集的端到端故障诊断项目，覆盖探索性数据分析、时频域特征工程、无监督聚类、有监督分类与关联规则挖掘。项目以 10 类运行状态、1000 段 1024 点振动信号为对象，形成从原始信号到特征、模型与规则解释的完整分析链路。

## 项目亮点

- **统一数据口径**：驱动端加速度信号，12 kHz 采样，0 HP、约 1797 rpm；10 类状态各取 100 段无重叠 1024 点窗口。
- **17 维时频域特征**：11 个时域/无量纲指标 + 6 个频域指标，并提供未标准化与 Z-score 标准化两个版本。
- **无监督聚类**：K-means（K=2~12）、Agglomerative Ward、DBSCAN；结合肘部法、轮廓系数、ARI/NMI/Purity 与 t-SNE 分析。
- **有监督分类**：SVM（RBF）、Random Forest、KNN、MLP 四模型对比，5 折分层交叉验证 + 300 条独立测试集 + 网格搜索调优。
- **关联规则**：FP-Growth 挖掘“特征等级 → 故障状态”的强关联规则，并进行冗余剪枝与物理机理解读。
- **可复现**：随机过程固定 `random_state=42`；Notebook 使用相对路径读取 `data_results/`。

## 目录结构

```
.
├── code/
│   ├── 01_eda_preprocess.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_clustering.ipynb
│   ├── 04_classification.ipynb
│   └── 05_association_rules.ipynb
├── data_results/
│   ├── features_raw.csv
│   ├── features_scaled.csv
│   └── data_readme.txt
├── results/
│   ├── 01_eda_features/
│   │   ├── figures/                 # 6 张 300 dpi 图
│   │   ├── tables/                  # 11 张统计/分析表
│   │   └── feature_meaning.md
│   ├── 02_models/
│   │   ├── figures_B/               # 9 张 300 dpi 图
│   │   ├── tables_B/                # 15 张模型结果表
│   │   └── 模型分析与结论.md
│   └── 03_association/
│       ├── figures_C/               # 3 张 300 dpi 图
│       ├── tables_C/                # 10 张关联规则表
│       └── 规则解读与物理意义.md
├── README.md
└── requirements.txt
```

## 数据说明

- **数据来源**：Case Western Reserve University Bearing Data Center（CWRU）公开轴承振动数据集。
- **原始文件**：`97.mat`、`105.mat`、`118.mat`、`130.mat`、`169.mat`、`185.mat`、`197.mat`、`209.mat`、`222.mat`、`234.mat`（驱动端 DE 通道）。
- **样本构建**：每类取前 100 段、每段 1024 点（约 0.085 s）、无重叠；共 10 × 100 = 1000 个样本，矩阵形状 1000 × 1024。
- **标签映射与特征说明**：见 [`data_results/data_readme.txt`](data_results/data_readme.txt) 与 [`results/01_eda_features/feature_meaning.md`](results/01_eda_features/feature_meaning.md)。
- 原始 `.mat` 文件未随仓库提供（体积原因）；运行时请将 10 个 `.mat` 文件放在 `code/` 的当前目录、上一级或上两级目录，`01_eda_preprocess.ipynb` 会自动搜索 `97.mat`。

## 方法概览

1. **EDA 与预处理**（`01`）：读取 `.mat` → 无重叠切段 → 基本统计量 → 缺失值/异常值检查（3σ / IQR 仅统计，不剔除冲击样本）→ 时域波形与 FFT 频谱对比 → Z-score 标准化演示。
2. **特征工程**（`02`）：时域特征（均值、标准差、RMS、峰值、峰峰值、峭度、偏度、峰值因子、波形因子、脉冲因子、裕度因子）+ 频域特征（重心频率、均方频率、均方根频率、频率标准差、频谱均值、最大功率谱密度）；输出 `features_raw.csv` / `features_scaled.csv`；完成相关性热力图与 PCA。
3. **无监督聚类**（`03`）：K-means、Agglomerative、DBSCAN 对比；K=5 为内部指标最优，K=10 与真实工况高度一致；t-SNE 可视化验证 10 类可分性。
4. **有监督分类**（`04`）：先划分 7:3 分层训练/测试集，标准化仅在训练集/训练折拟合；比较 SVM、RF、KNN、MLP，并进行网格搜索调优。
5. **关联规则**（`05`）：选取 6 个特征做等频三箱离散化，FP-Growth 挖掘强规则，输出支持度/置信度/提升度、剪枝结果与可视化。

## 主要结果

### 特征与降维

- 共 17 维特征；高相关特征对（|r| ≥ 0.9）21 对，例如 `std–rms`（1.000）、`peak–p2p`（0.998）、`fc–rmsf`（0.994）。
- PCA：PC1 贡献率 54.16%，PC2 16.75%，前 3 个主成分累计 85.53%；累计 90% 需 4 个主成分，95% 需 5 个。

### 聚类

| 算法 | 簇数 | 噪声点 | Silhouette | ARI | NMI | Purity |
|---|---:|---:|---:|---:|---:|---:|
| KMeans (K=5) | 5 | 0 | 0.5610 | 0.3801 | 0.7193 | 0.500 |
| KMeans (K=10) | 10 | 0 | 0.4831 | 0.7656 | 0.8687 | 0.860 |
| Agglomerative Ward (K=10) | 10 | 0 | 0.4724 | 0.7771 | 0.8826 | 0.855 |
| DBSCAN (eps=1.0, min_samples=10) | 7 | 181 | 0.4984 | 0.6663 | 0.8523 | 0.763 |

> 内部指标（轮廓系数/肘部法）指向 K=5，但 K=5 将 5 个故障类合并为一大簇；按真实类别数 K=10 时聚类与工况高度一致。DBSCAN 对 `eps` 敏感且产生大量噪声，更适合发现局部离群点。

### 分类

| 模型 | 5 折 CV 准确率 | 测试 Accuracy | 宏 Precision | 宏 Recall | 宏 F1 |
|---|---|---:|---:|---:|---:|
| SVM (RBF) | 0.9871 ± 0.0095 | 0.9933 | 0.9938 | 0.9933 | 0.9933 |
| Random Forest | 0.9929 ± 0.0078 | 0.9933 | 0.9933 | 0.9933 | 0.9933 |
| KNN | 0.9929 ± 0.0090 | 0.9900 | 0.9909 | 0.9900 | 0.9900 |
| **MLP** | **0.9971 ± 0.0035** | **0.9967** | **0.9968** | **0.9967** | **0.9967** |

- 4 个模型测试集共 8 个误判样本，全部涉及 `B_021`（滚动体 0.021"），主要混淆为 `B_021 ↔ B_007`。
- 网格搜索后 SVM 取 `C=10, gamma='scale'`，CV 99.86%、测试 99.67%；Random Forest 调参后测试仍为 99.33%。

### 关联规则

- 6 个特征（`rms`、`kurtosis`、`crest_factor`、`impulse_factor`、`fc`、`freq_std`），等频三箱 → 1000 × 28 事务矩阵。
- `min_support=0.03`：1409 个频繁项集 → 8891 条规则（confidence≥0.6）→ **396 条强规则**（单状态后件、lift>1.5，覆盖 10 类）；超集剪枝后 169 条。
- 阈值敏感性：min_support 0.02/0.03/0.04/0.05 → 490/396/293/215 条，覆盖 10/10/9/9 类；0.04/0.05 时 `B_021` 无强规则。
- 类别严格均衡（每类 10%）时，单状态后件满足 `Lift = 10 × Confidence`；规则 0.03–0.10 的支持度对应 30–100 个样本，是子群签名而非整类覆盖。
- 滚动体故障规则最稀疏：`B_014` 4 条、`B_021` 2 条，与分类阶段误判集中在 `B_021` 的结论一致。

## 快速开始

```bash
pip install -r requirements.txt
cd code
jupyter notebook
```

按 `01 → 02 → 03 → 04 → 05` 顺序运行：

- `01_eda_preprocess.ipynb`：需要 10 个原始 `.mat` 文件位于 `code/` 的当前、上一级或上两级目录；在 `code/intermediate/` 生成切片与元数据；
- `02_feature_engineering.ipynb`：依赖 `01` 生成的 `intermediate/segments.npz`，并将 `features_raw.csv` / `features_scaled.csv` / `data_readme.txt` 写回 `../data_results/`、将 `feature_meaning.md` 写入 `../results/01_eda_features/`；
- `03_clustering.ipynb`、`04_classification.ipynb`、`05_association_rules.ipynb`：从 `../data_results/` 读取特征表，可在 `code/` 下独立运行。

> Notebook 运行时会按需生成中间文件：`01/02` 的图表和表格写入 `code/figures`、`code/tables`、`code/intermediate`；`03/04/05` 的图表和表格写入 `code/figures_*`、`code/tables_*`。仓库 `results/` 中保存了整理后的结果文件，便于直接查阅；重新运行后如需要可将其同步回 `results/` 对应目录。

## 结果文件

- 特征物理意义：[`results/01_eda_features/feature_meaning.md`](results/01_eda_features/feature_meaning.md)
- 模型分析与结论：[`results/02_models/模型分析与结论.md`](results/02_models/模型分析与结论.md)
- 关联规则解读：[`results/03_association/规则解读与物理意义.md`](results/03_association/规则解读与物理意义.md)

![时域波形对比](results/01_eda_features/figures/fig01_time_waveforms.png)

![PCA 前两主成分散点图](results/01_eda_features/figures/fig06_pca_scatter.png)

## 可复现性与局限

- K-means、t-SNE、分层划分、交叉验证与分类器均固定 `random_state=42`。
- 测试集 300 条，模型间仅差 1~3 个样本，指标差异的统计意义有限；结论宜关注“均达到很高水平、误判集中在 `B_021`”。
- 分类实验未做多随机种子重复；聚类外部指标仅用于评价，不参与聚类。
- 关联规则是描述性分析，不划分训练/测试集；等频分箱边界依赖本数据集分布，换数据或采样率需重新分箱。

## 数据与引用

数据集来自 Case Western Reserve University Bearing Data Center。使用或再分发数据时请遵循该数据中心的说明；本项目代码与文档用于学习、研究与技术展示。
