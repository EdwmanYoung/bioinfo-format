# 多组学数据分析工作流程参考 (Multi-Omics Analysis Workflows)

## 下游分析通用流程

各类型组学数据虽然在实验技术和文件格式上差异很大，但下游统计分析遵循相似的框架：

### 1. 数据预处理 (Preprocessing)
| 步骤 | 基因组学 | 转录组学 | 蛋白组学 | 代谢组学 |
|------|---------|---------|---------|---------|
| 过滤 | MAF, HWE, call rate | 低表达基因 (CPM<1) | 逆库/污染物去除 | RSD>30% 特征去除 |
| 标准化 | - | TMM/RLE/quantile | median/MAD/quantile | PQN/TIC/内标 |
| 转换 | - | log2(CPM+1) / vst/rlog | log2(LFQ) | log2(pareto) / auto-scale |
| 缺失值 | 基因型填补 | 保留或排除 | KNN/MLE/MinProb 插补 | 80%规则 + KNN |
| 批次 | PCA 校正 | ComBat/RUVseq | ComBat | QC-RLSC |

### 2. 差异分析 (Differential Analysis)

| 组学 | 统计方法 | 常用 R 包 | 多重检验校正 |
|------|---------|----------|-------------|
| **基因组学** | Logistic 回归, Fisher 精确检验 | PLINK, SNPTEST, rvtest | Bonferroni (GWAS: 5e-8) |
| **转录组学** | 负二项广义线性模型 | DESeq2, edgeR, limma-voom | Benjamini-Hochberg (FDR < 0.05) |
| **蛋白组学** | 经验贝叶斯调节 t 检验 | limma, DEP, proDA | Benjamini-Hochberg |
| **代谢组学** | t-test, 非参数检验 (Mann-Whitney) | MetaboAnalystR, ropls | Benjamini-Hochberg |

### 3. 富集分析 (Enrichment Analysis)

| 方法 | 原理 | 输入 | 常用工具 |
|------|------|------|---------|
| **ORA** (Over-Representation) | 超几何检验 | 差异基因/蛋白列表 | clusterProfiler, DAVID, Enrichr |
| **GSEA** (Gene Set Enrichment) | 排序富集 | 全基因列表 + 排序统计量 | fgsea, GSEApy, clusterProfiler |
| **MSEA** (Metabolite Set) | 代谢通路富集 | 差异代谢物列表 | MetaboAnalyst, MSEA |
| **方法 agnostic** | 统计过表达 | 适用于所有组学 | Fisher test + 背景集 |

### 4. 聚类与降维 (Clustering & Dimensionality Reduction)

| 方法 | 类型 | 适用场景 |
|------|------|---------|
| **PCA** | 线性降维 | 探索性分析, 样本质量控制 |
| **t-SNE** | 非线性降维 | 高维可视化 |
| **UMAP** | 非线性降维 | 保留全局结构, 比 t-SNE 快 |
| **层次聚类** | 聚类 | 样本/特征分组 |
| **k-means** | 聚类 | 分子亚型发现 |
| **共识聚类** | 聚类 | 稳健亚型鉴定 (ConsensusClusterPlus) |

### 5. 机器学习与预测建模 (Machine Learning)

| 方法 | 任务 | 特点 |
|------|------|------|
| **LASSO / Elastic Net** | 特征选择 + 分类/回归 | 稀疏性, 易于解释 |
| **Random Forest** | 分类/回归 | 特征重要性排序, 鲁棒 |
| **SVM** | 分类 | 高维小样本 |
| **XGBoost / LightGBM** | 分类/回归 | 高性能, 特征重要性 |
| **DIABLO (sPLS-DA)** | 多组学分类 | 同时特征选择 + 判别分析 |
| **MOFA** | 多组学因子分析 | 无监督潜在因子 |

### 6. 统计检验参考

| 场景 | 检验方法 | R 函数 |
|------|---------|--------|
| 两组连续变量比较 | t-test / Wilcoxon | t.test() / wilcox.test() |
| 多组连续变量比较 | ANOVA / Kruskal-Wallis | aov() / kruskal.test() |
| 分类变量关联 | Chi-square / Fisher | chisq.test() / fisher.test() |
| 相关性 | Pearson / Spearman | cor() / cor.test() |
| 生存曲线比较 | Log-rank | survdiff() |
| 生存多变量 | Cox 回归 | coxph() |
| 趋势检验 | Jonckheere-Terpstra | jonckheere.test() |
| 多重比较校正 | p.adjust(method="BH") | p.adjust() |

---

## 组学特定的下游分析路线

### 基因组学
```
VCF → QC (MAF/HWE/call rate) → PCA → GWAS → 注释 (SnpEff/VEP) → 
PRS 计算 → 共定位分析 → 功能验证
```

### 表观遗传学
```
IDAT/methylation → QC (detection P) → BMIQ/SWAN 标准化 → DMP/DMR 分析 → 
基因注释 → 富集分析 → EWAS → 与表达关联
```

### 转录组学
```
FASTQ → 比对 (STAR) → 定量 (featureCounts) → DESeq2/edgeR → 
GSEA → WGCNA → 上游调控子推断 (DoRothEA, PROGENy)
```

### 蛋白组学
```
Raw MS files → MaxQuant/FragPipe → proteinGroups.txt → 
DEP/limma 差异分析 → STRING PPI 网络 → 激酶活性推断 → 通路分析
```

### 代谢组学
```
Raw LC-MS → XCMS/MZmine 峰检测 → 缺失值填充 → 
log2 + Pareto scaling → PLS-DA → 差异代谢物 → MetPA 通路分析
```

### 多组学整合
```
各组学独立预处理 → 样本 ID 对齐 → MOFA/DIABLO → 
潜在因子解读 → 跨组学相关性 → 生物标志物组合 → 外部验证
```
