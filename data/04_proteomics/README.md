# Proteomics Test Dataset — README

## 目录概览

本目录包含蛋白组学测试数据集，涵盖 CPTAC TMT 定量蛋白表达矩阵、MaxQuant proteinGroups LFQ 输出、Human Protein Atlas 基因注释，来源于 CPTAC、PRIDE 和 Human Protein Atlas 三个公共数据库。

**文件总数**: 5 | **总大小**: ~98 MB | **项目数**: 4

### 目录结构

```
04_proteomics/
├── README.md
├── cptac_brca/                         (1 file — CPTAC BRCA TMT proteomics)
├── cptac_gbm/                          (1 file — CPTAC GBM TMT proteomics)
├── pride_pxd022214/                    (1 file — PRIDE LFQ proteinGroups)
└── protein_atlas/                      (2 files — Human Protein Atlas annotation)
```

---

## 一、按项目归类

### 项目 1: CPTAC 乳腺癌蛋白组
**文件夹**: `cptac_brca/`  
**来源**: CPTAC | **研究**: BRCA Discovery Study (PMID:27372737)

| 文件 | 大小 | 说明 |
|------|------|------|
| `cptac_brca/cptac_BRCA_proteomics.csv` | 26.7 MB | 153 乳腺肿瘤 × 10,113 蛋白, log2 TMT 强度 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | TMT LC-MS/MS |
| **样本** | 153 乳腺肿瘤 (TCGA BRCA 队列) |
| **蛋白数** | 10,113 |
| **定量方式** | log2 TMT, 0% 缺失值 |
| **格式** | CSV, 行=基因符号, 列=样本 |
| **下载** | `https://cptac-data-portal.georgetown.edu/study-summary/S060` |

---

### 项目 2: CPTAC 胶质母细胞瘤蛋白组
**文件夹**: `cptac_gbm/`  
**来源**: CPTAC | **研究**: GBM Discovery Study (PMID:27372737)

| 文件 | 大小 | 说明 |
|------|------|------|
| `cptac_gbm/cptac_GBM_proteomics.csv` | 20.6 MB | 110 脑肿瘤 × 10,842 蛋白, log2 TMT 强度 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | TMT LC-MS/MS |
| **样本** | 110 胶质母细胞瘤 (TCGA GBM 队列) |
| **蛋白数** | 10,842 |
| **定量方式** | log2 TMT, 0% 缺失值 |
| **格式** | CSV, 行=基因符号, 列=样本 |
| **下载** | `https://cptac-data-portal.georgetown.edu/study-summary/S061` |

---

### 项目 3: PRIDE PXD022214 LFQ 蛋白组
**文件夹**: `pride_pxd022214/`  
**来源**: PRIDE | **Accession**: PXD022214

| 文件 | 大小 | 说明 |
|------|------|------|
| `pride_pxd022214/PXD022214_proteinGroups.txt` | 3.0 MB | 13 样本 × 1,485 蛋白, MaxQuant proteinGroups 输出 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | LFQ LC-MS/MS |
| **样本** | 13 |
| **蛋白组** | 1,485 |
| **定量方式** | LFQ / iBAQ, 27.4% 缺失值 |
| **格式** | TSV (MaxQuant proteinGroups.txt) |
| **下载** | `https://www.ebi.ac.uk/pride/archive/projects/PXD022214` |

---

### 项目 4: Human Protein Atlas 注释
**文件夹**: `protein_atlas/`  
**来源**: Human Protein Atlas

| 文件 | 大小 | 说明 |
|------|------|------|
| `protein_atlas/proteinatlas.tsv` | 41.1 MB | 20,162 基因 × 119 注释列 (组织分布, 亚细胞定位, 抗体可靠性) |
| `protein_atlas/proteinatlas.tsv.zip` | 7.1 MB | 压缩版 (同上) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **基因数** | 20,162 |
| **注释列** | 119 (组织 RNA/蛋白表达, 亚细胞定位, 抗体可靠性, 蛋白分类, 病理预后) |
| **格式** | TSV (tab 分隔), 基因中心 |
| **下载** | `https://www.proteinatlas.org/about/download` |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| CPTAC | cptac_brca, cptac_gbm | 2 | ~47 MB |
| PRIDE | pride_pxd022214 | 1 | ~3 MB |
| Human Protein Atlas | protein_atlas | 2 | ~48 MB |

## 三、格式分布

| 格式 | 文件数 | 所在项目 |
|------|--------|---------|
| CSV (CPTAC 表达矩阵) | 2 | cptac_brca, cptac_gbm |
| TSV (MaxQuant proteinGroups) | 1 | pride_pxd022214 |
| TSV (Protein Atlas 注释) | 1 | protein_atlas |
| ZIP (压缩) | 1 | protein_atlas |

## 四、研究设计类型

| 设计类型 | 数据集 |
|---------|--------|
| **肿瘤蛋白组谱 (TMT)** | CPTAC BRCA (153 乳腺肿瘤), CPTAC GBM (110 脑肿瘤) |
| **无标记定量 (LFQ)** | PXD022214 (13 样本) |
| **蛋白组注释库** | proteinatlas.tsv (20,162 基因 × 119 注释) |

## 五、格式说明

| 格式 | 文件示例 | 说明 |
|------|---------|------|
| CPTAC CSV | `cptac_brca/cptac_BRCA_proteomics.csv` | 行=基因符号, 列=样本, 值=log2 TMT 强度, 0% 缺失 |
| MaxQuant proteinGroups | `pride_pxd022214/PXD022214_proteinGroups.txt` | Protein IDs, iBAQ, LFQ intensity, PEP, 27.4% 缺失 |
| Protein Atlas TSV | `protein_atlas/proteinatlas.tsv` | Ensembl gene ID + 119 列注释 |

## 六、用于下游分析

### 差异蛋白分析
- `cptac_brca/cptac_BRCA_proteomics.csv` — log2 fold-change, PAM50 亚型比较
- `cptac_gbm/cptac_GBM_proteomics.csv` — 胶质母细胞瘤蛋白标志物
- `pride_pxd022214/PXD022214_proteinGroups.txt` — LFQ 差异分析 (缺失值处理)

### 蛋白组注释
- `protein_atlas/proteinatlas.tsv` — 组织特异性基因筛选, 亚细胞定位分类, IHC 抗体可靠性

### 多组学整合
- CPTAC 蛋白 + TCGA mRNA (06_multiomics) + 临床数据 — 中心法则整合
- Protein Atlas 组织分布 + GTEx mRNA 表达 (03_transcriptomics) — RNA-蛋白相关性

## 七、已知限制

- **缺失值差异**: CPTAC TMT 0% 缺失 (标记定量), PXD022214 LFQ 27.4% 缺失 (无标记定量典型特征)
- **样本量**: PXD022214 仅 13 样本 (偏小), CPTAC BRCA 153 / GBM 110 (中等)
- **基因 ID 不一致**: CPTAC 使用基因符号 (Gene Symbol), Protein Atlas 使用 Ensembl Gene ID — 整合需 ID 映射
- **Protein Atlas**: 非定量表达矩阵, 为基因中心多维注释表, 蛋白组织分布以 IHC 定性为主

## 八、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [CPTAC](https://cptac-data-portal.georgetown.edu/) | `https://cptac-data-portal.georgetown.edu/` | cptac_brca, cptac_gbm |
| [PRIDE](https://www.ebi.ac.uk/pride/) | `https://www.ebi.ac.uk/pride/archive/projects/` | pride_pxd022214 |
| [Human Protein Atlas](https://www.proteinatlas.org) | `https://www.proteinatlas.org/about/download` | protein_atlas |

### 各项目完整下载链接

```
# CPTAC (需注册)
https://cptac-data-portal.georgetown.edu/study-summary/S060  # BRCA
https://cptac-data-portal.georgetown.edu/study-summary/S061  # GBM

# PRIDE
https://www.ebi.ac.uk/pride/archive/projects/PXD022214

# Human Protein Atlas
https://www.proteinatlas.org/download/proteinatlas.tsv.zip
```

## 九、下载代码 (Download Commands)

以下命令可从原始来源下载数据文件。**注意**: CPTAC 数据需注册账号。

### CPTAC 乳腺癌 (BRCA)

```bash
mkdir -p cptac_brca

# CPTAC BRCA 蛋白表达矩阵 (需注册 CPTAC 账号)
# 访问: https://cptac-data-portal.georgetown.edu/study-summary/S060
# 下载: "Proteomics Data (Gene Level)" → Log2 TMT ratio matrix
# 备选: 从 LinkedOmics 获取预处理版本
curl -L -o "cptac_brca/cptac_BRCA_proteomics.csv" \
  "http://linkedomics.org/data_download/CPTAC-BRCA/Human__CPTAC_BRCA__PNNL__Proteome__TMT__03_01_2017__BCM__Gene__PNNL_BCM_TMT_log2_gene_median_polish.cct.gz"
```

### CPTAC 胶质母细胞瘤 (GBM)

```bash
mkdir -p cptac_gbm

# CPTAC GBM 蛋白表达矩阵 (需注册 CPTAC 账号)
# 访问: https://cptac-data-portal.georgetown.edu/study-summary/S061
curl -L -o "cptac_gbm/cptac_GBM_proteomics.csv" \
  "http://linkedomics.org/data_download/CPTAC-GBM/Human__CPTAC_GBM__PNNL__Proteome__TMT__03_01_2017__BCM__Gene__PNNL_BCM_TMT_log2_gene_median_polish.cct.gz"
```

### PRIDE PXD022214 (MaxQuant proteinGroups)

```bash
mkdir -p pride_pxd022214

# PRIDE 项目页: https://www.ebi.ac.uk/pride/archive/projects/PXD022214
# 直接下载 proteinGroups.txt (需从 PRIDE FTP 获取)
curl -L -o "pride_pxd022214/PXD022214_proteinGroups.txt" \
  "ftp://ftp.pride.ebi.ac.uk/pride/data/archive/2020/12/PXD022214/proteinGroups.txt"
```

### Human Protein Atlas 注释

```bash
mkdir -p protein_atlas

# Protein Atlas 完整注释表 (TSV, 20,162 基因 × 119 列)
curl -L -o "protein_atlas/proteinatlas.tsv.zip" \
  "https://www.proteinatlas.org/download/proteinatlas.tsv.zip"

# 解压
# unzip protein_atlas/proteinatlas.tsv.zip -d protein_atlas/
```

## 十、更新日志

- **2025-06-25**: 数据文件按来源归入 4 个项目文件夹 (cptac_brca, cptac_gbm, pride_pxd022214, protein_atlas)
- **首次创建**: 下载 5 个蛋白组学测试文件
