# 多组学联合分析数据格式说明 (Multi-Omics Integration Data Formats)

## 1. 多组学数据结构概述

### 核心概念
多组学联合分析要求**同一样本**具有多个组学层的数据，核心数据结构特征为：
- **相同的样本 ID** 跨组学数据矩阵
- 每个组学层有独立的特征 × 样本矩阵
- 样本映射表记录每个样本在各组学层的可用性

### 组学层类型
| 组学层 | 典型特征数 | 数据类型 |
|--------|-----------|---------|
| mRNA | ~20,000 基因 | 连续值 (log2 FPKM/TPM) |
| miRNA | ~2,000 miRNA | 连续值 (log2 RPM) |
| 蛋白质 | ~5,000-10,000 蛋白 | 连续值 (log2 LFQ) |
| DNA 甲基化 | ~450,000-850,000 CpG | Beta 值 [0,1] |
| 体细胞突变 | ~100-10,000 基因 | 二元/分类 (0/1 或 missense/nonsense) |
| 拷贝数变异 | ~20,000 基因 | 连续/离散 (GISTIC scores) |
| 代谢物 | ~100-10,000 化合物 | 连续值 (log2 peak area) |

---

## 2. 多组学样本映射表 (Sample Mapping Table)

### 概述
记录每个样本的临床信息及在各组学平台的数据可用性，是多组学整合的"路由表"。

### 结构规范

```
Sample_ID,Subtype,mRNA_Available,miRNA_Available,Protein_Available,Methylation_Available
TCGA-A1-A0SB,Basal,Yes,Yes,Yes,Yes
TCGA-A2-A0T2,Her2,Yes,Yes,Yes,Yes
```

- 每行一个样本
- 包含临床/表型标注（Subtype, Survival, Stage 等）
- 标记各组学数据可用性（Yes/No）

### 关键作用
- 确定可以整合的最大样本集
- 管理缺失组学层（并非每个样本都有全部组学数据）
- 训练集/测试集划分

---

## 3. 组学数据矩阵格式 (Omics Data Matrices)

### mRNA 表达矩阵
```
Gene,TCGA-A1-A0SB,TCGA-A1-A0SD,TCGA-A1-A0SE,...,TCGA-BH-A0B6
ESR1,3.45,3.12,3.67,...,10.67
ERBB2,9.87,10.12,9.56,...,5.89
GAPDH,13.45,13.67,13.34,...,13.45
```

**注意**: GAPDH、ACTB 等看家基因在所有样本中表达相对恒定，可作为内参验证。

### miRNA 表达矩阵
```
miRNA,TCGA-A1-A0SB,TCGA-A1-A0SD,...,TCGA-BH-A0B6
hsa-miR-21-5p,12.34,12.56,...,9.56
hsa-miR-200c-3p,5.67,5.45,...,8.78
```

### 蛋白质表达矩阵
```
Protein,TCGA-A1-A0SB,TCGA-A1-A0SD,...,TCGA-BH-A0B6
ESR1,2.34,2.01,...,9.56
ERBB2,8.67,8.89,...,5.12
```

**重要**: 各矩阵的列名（样本 ID）必须一致，这是多组学整合的前提。

---

## 4. 多组学整合分析方法

### 无监督方法（探索性分析）
| 方法 | 包/工具 | 核心思想 |
|------|---------|---------|
| **MOFA** | MOFA2 (R/Python) | 多组学因子分析，提取跨组学的潜在因子 |
| **iClusterPlus** | iClusterPlus (R) | 联合隐变量模型 + 聚类 |
| **JIVE** | r.jive (R) | 联合+个体变异分解 |
| **SGCCA** | RGCCA (R) | 稀疏广义典型相关分析 |

### 有监督方法（分类/生物标志物发现）
| 方法 | 包/工具 | 核心思想 |
|------|---------|---------|
| **DIABLO** | mixOmics (R) | 稀疏判别分析 + 多组学特征选择 |
| **sPLS-DA** | mixOmics (R) | 稀疏偏最小二乘判别分析 |
| **block.splsda** | mixOmics (R) | 组分块 sPLS-DA |
| **NEMO** | NEMO (R) | 基于相似性网络的整合聚类 |

### 网络方法
| 方法 | 包/工具 | 核心思想 |
|------|---------|---------|
| **WGCNA** | WGCNA (R) | 共表达网络 |
| **SNF** | SNFtool (R) | 相似性网络融合 |
| **NetICS** | NetICS (R) | 网络介导的组学层间功能关系 |

### 常用工具
- **R/Bioconductor**: mixOmics, MOFA2, iClusterPlus, RGCCA, TCGAbiolinks
- **Python**: mofapy2, MultiAssayExperiment, muon
- **在线平台**: cBioPortal, LinkedOmics, UCSC Xena

---

## 5. 典型分析流程

### DIABLO 多组学生物标志物发现流程

1. **数据准备**: 对齐各矩阵的样本 ID，确保统一排序
2. **预处理**: 各层分别进行缺失值填充、标准化（按需）
3. **设计矩阵**: 指定组学层之间的关联关系（全关联 vs 部分关联）
4. **特征选择**: 每种组学层选择最具判别力的特征（keepX 参数）
5. **模型训练**: block.splsda 训练 DIABLO 模型
6. **性能评估**: 交叉验证、混淆矩阵、AUC
7. **结果可视化**: circosPlot（跨层相关性）, loadingPlot, cimDiablo

### MOFA 多组学因子分析流程

1. **数据准备**: 创建 MOFA 对象，列出各组学矩阵
2. **训练**: runMOFA() 推断潜在因子
3. **方差分解**: 每个因子解释各组学层的方差比例
4. **因子解读**: 关联因子与临床变量、基因集富集
5. **下游分析**: 聚类、拟时序分析、多组学特征排序

---

## 6. 本项目数据文件说明

### 数据来源
本目录包含来自 **TCGA BRCA** 项目的真实多组学数据，来源于：
- **Recherche Data Gouv** (DOI: [10.15454/YNMQUY](https://doi.org/10.15454/YNMQUY)): ASTERICS 项目导出的 TCGA 乳腺癌多组学 CSV 数据
- **mixOmics GitHub** (`github.com/mixOmicsTeam/mixOmics`): 经典的 breast.TCGA 150 样本训练/测试集

### 文件清单

| 文件 | 大小 | 维度 | 内容 |
|------|------|------|------|
| `mrna.csv` | 31.9 MB | 988 样本 × 2000 基因 | log2 标准化 mRNA 表达 (基因符号) |
| `mirna_raw.csv` | 789.6 KB | 988 样本 × 184 miRNA | miRNA 原始计数 (hsa-miR-xxx) |
| `protein.csv` | 979.7 KB | 379 样本 × 142 蛋白 | RPPA 蛋白质表达 (z-score 标准化, 空格分隔) |
| `clinical.csv` | 2.6 MB | 989 患者 × ~150 列 | 完整 TCGA 临床注释 (分期/生存/组织学) |
| `subtype.txt` | 8.7 KB | 989 样本 | PAM50 分子亚型 (Basal/Her2/LumA/LumB/Normal-like) |
| `breast.TCGA.rda` | 717.5 KB | 150 + 70 样本 | mixOmics 经典训练/测试集, 带过滤特征 (200 mRNA + 184 miRNA + 142 蛋白) |

### 样本覆盖
- mRNA 和 miRNA: 988 样本完全对齐（相同顺序）
- 蛋白质 (RPPA): 379 样本, 全部为 mRNA/miRNA 样本的子集
- 三组学共存: 379 样本具有 mRNA + miRNA + Protein

### 快速加载

**R 用户:**
```r
# CSV 格式
mrna <- read.csv("data/06_multiomics/mrna.csv", row.names=1, check.names=FALSE)
mirna <- read.csv("data/06_multiomics/mirna_raw.csv", row.names=1, check.names=FALSE)
clinical <- read.csv("data/06_multiomics/clinical.csv", check.names=FALSE)
subtype <- read.table("data/06_multiomics/subtype.txt", row.names=1)

# RDA 格式 (mixOmics 训练/测试集)
load("data/06_multiomics/breast.TCGA.rda")
# 对象: data.train, data.test (各包含 mRNA, miRNA, protein, Y 亚型标签)
```

**Python 用户:**
```python
import pandas as pd
mrna = pd.read_csv("data/06_multiomics/mrna.csv", index_col=0)
mirna = pd.read_csv("data/06_multiomics/mirna_raw.csv", index_col=0)
protein = pd.read_csv("data/06_multiomics/protein.csv", index_col=0, sep=" ")
clinical = pd.read_csv("data/06_multiomics/clinical.csv")
subtype = pd.read_csv("data/06_multiomics/subtype.txt", sep=" ", header=None, index_col=0)
```

---

## 7. Python Pickle 格式 (.pkl)

### 概述
Python 的 pickle 模块用于序列化和反序列化 Python 对象。在多组学数据中，pickle 文件常用于存储已预处理的模型、特征矩阵或分割好的训练/测试集。

### 文件扩展名
- `.pkl`, `.pickle`

### 特点
- 存储任意 Python 对象 (DataFrame, dict, model 等)
- 二进制格式，不可直接文本编辑
- **版本敏感**: 不同 pickle protocol 版本间不完全兼容 (protocol 0-5)
- **安全警告**: 仅从可信来源加载 pickle 文件（可能包含任意代码执行）

### 常用读写

**写入**:
```python
import pickle
with open('data.pkl', 'wb') as f:
    pickle.dump(obj, f, protocol=4)
```

**读取**:
```python
import pickle
with open('data.pkl', 'rb') as f:
    obj = pickle.load(f)
```

**pandas DataFrame 读写**:
```python
import pandas as pd
df.to_pickle('data.pkl')
df = pd.read_pickle('data.pkl')
```

### 下游分析应用
- 预训练模型分发
- 预处理后特征矩阵缓存
- 训练/测试集分割存储
- 大规模中间结果持久化

### 常见替代格式
| 替代 | 优势 | 劣势 |
|------|------|------|
| **Parquet (.parquet)** | 跨语言, 列存压缩 | 不支持自定义 Python 对象 |
| **Feather (.feather)** | R/Python 互操作 | 仅支持 DataFrame |
| **HDF5 (.h5)** | 大规模, 分块读写 | 依赖较复杂 |
| **JSON (.json)** | 人类可读 | 体积大, 不支持二进制 |

---

## 8. R 数据格式 (.rda / .rds / .RData)

### 概述
R 语言的二进制数据存储格式，用于保存 R 对象（向量、矩阵、数据框、列表、模型对象等）。在多组学分析中广泛使用（如 mixOmics breast.TCGA 训练/测试集）。

### 文件扩展名
- `.rda` — 可保存多个命名对象
- `.rds` — 保存单个对象
- `.RData` — 同 `.rda`，R 会话工作区

### 特点
- 保留完整 R 对象结构（S3/S4 类、属性、因子水平等）
- 二进制压缩格式
- **版本敏感**: R 3.5+ 使用 serialization format 3 (默认)
- 跨平台兼容（Windows/Mac/Linux 均可读取）

### 常用读写

**R**:
```r
# 保存多个对象到 .rda
save(obj1, obj2, obj3, file = "data.rda")
# 读取全部对象
load("data.rda")  # obj1, obj2, obj3 出现在环境中

# 保存/读取单个对象 (.rds)
saveRDS(my_data, file = "data.rds")
my_data <- readRDS("data.rds")
```

**Python 读取** (通过 pyreadr):
```python
import pyreadr
result = pyreadr.read_r("data.rda")
df = result["data.train"]  # 按名称访问
```

### 下游分析应用
- mixOmics/MOFA 等 R 包的标准数据存储
- 多组学基准数据集分发
- 预处理后表达矩阵分发
- 模型对象存档与复现

---

## 外部数据库参考

- **TCGA**: `portal.gdc.cancer.gov` — 33 种癌症类型的多组学数据
- **cBioPortal**: `cbioportal.org` — 整合多组学肿瘤数据门户
- **UCSC Xena**: `xena.ucsc.edu` — 泛癌多组学数据浏览器
- **mixOmics**: Bioconductor 包, 内置 breast.TCGA 示例数据集
- **MOFA2**: `github.com/bioFAM/MOFA2` — 含 CLL 多组学示例数据
