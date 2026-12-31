数据口径说明
========================================

一、数据来源与口径
- 数据集：凯斯西储大学（CWRU）轴承数据中心公开振动加速度数据
- 传感器：驱动端（DE）加速度传感器
- 采样频率：12000 Hz
- 负载/转速：0 HP，约 1797 rpm
- 原始文件：97.mat / 105.mat / 118.mat / 130.mat / 169.mat / 185.mat / 197.mat / 209.mat / 222.mat / 234.mat
- 读取方式：scipy.io.loadmat()，取键名以 "_DE_time" 结尾的通道，忽略 _FE_time、_BA_time 及 RPM 字段（RPM 仅用于说明）

二、切片与样本定义
- 切片长度：1024 采样点（约 0.085 s）
- 切片方式：无重叠滑动窗口（stride = 1024）
- 每类样本数：前 100 段
- 样本总数：10 类 × 100 = 1000 段，矩阵形状 1000 × 1024

三、标签映射（label 列，0~9）
0  Normal  正常基准状态        97.mat
1  IR_007  内圈故障 0.007"      105.mat
2  B_007   滚动体故障 0.007"    118.mat
3  OR_007  外圈故障(6点) 0.007" 130.mat
4  IR_014  内圈故障 0.014"      169.mat
5  B_014   滚动体故障 0.014"    185.mat
6  OR_014  外圈故障(6点) 0.014" 197.mat
7  IR_021  内圈故障 0.021"      209.mat
8  B_021   滚动体故障 0.021"    222.mat
9  OR_021  外圈故障(6点) 0.021" 234.mat

四、特征列名中英文对照（features_raw.csv / features_scaled.csv 共 19 列）
- label          数字标签 0~9
- mean           均值
- std            标准差
- rms            均方根
- peak           峰值（最大绝对值）
- p2p            峰峰值
- kurtosis       峭度（非超额）
- skewness       偏度
- crest_factor   峰值因子
- shape_factor   波形因子
- impulse_factor 脉冲因子
- clearance_factor 裕度因子
- fc             重心频率
- msf            均方频率
- rmsf           均方根频率
- freq_std       频率标准差
- spectral_mean  频谱均值
- max_psd        最大功率谱密度
- fault_name     状态代码（Normal / IR_007 / B_007 / OR_007 / IR_014 / B_014 / OR_014 / IR_021 / B_021 / OR_021）

五、两个特征版本的使用约定
- features_raw.csv（未标准化）：供有监督分类阶段做 7:3 划分后仅在训练集拟合 StandardScaler，避免数据泄露；供关联规则分析阶段做离散化/分箱与关联规则挖掘。
- features_scaled.csv（全量 Z-score 标准化）：供无监督聚类分析直接做 K-means / DBSCAN / t-SNE。

六、文件清单
- code/：01_eda_preprocess.ipynb / 02_feature_engineering.ipynb
- data_results/：features_raw.csv / features_scaled.csv / data_readme.txt
- results/01_eda_features/feature_meaning.md
- results/01_eda_features/figures/：fig01_time_waveforms.png、fig02_fft_spectra.png、fig03_standardization_demo.png、fig04_correlation_heatmap.png、fig05_pca_variance.png、fig06_pca_scatter.png
- results/01_eda_features/tables/：class_sample_count.csv、class_signal_stats.csv、window_basic_stats.csv、outlier_report.csv、window_outlier_counts.csv、standardization_demo.csv、feature_mean_by_class.csv、feature_correlation_matrix.csv、high_corr_pairs.csv、pca_explained_variance.csv、pca_scores_pc12.csv
