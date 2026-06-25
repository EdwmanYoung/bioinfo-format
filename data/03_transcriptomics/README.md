# Transcriptomics Test Dataset — README

## 目录概览

本目录包含转录组学测试数据集，涵盖 RNA-seq raw counts、TPM 表达矩阵、GCT v1.2 格式，来源于 GEO 和 GTEx v10 两个公共数据库。

**文件总数**: 17 | **总大小**: ~81 MB | **项目数**: 3

### 目录结构

```
03_transcriptomics/
├── README.md
├── gse147507_sarscov2_human_airway_rnaseq/   (9 files — GSE147507)
├── gse152075_sarscov2_human_rnaseq/          (2 files — GSE152075)
└── gtex_v10_human_tissue_expression/         (6 files — GTEx v10)
```

---

## 一、按项目归类

### 项目 1: GSE147507 — SARS-CoV-2 人气道细胞系 RNA-seq
**文件夹**: `gse147507_sarscov2_human_airway_rnaseq/`  
**来源**: GEO | **引用**: Blanco-Melo D et al. PMID:32416070  
**GEO**: [GSE147507](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507)

#### 完整表达矩阵 (2 files)

| 文件 | 大小 | 说明 |
|------|------|------|
| `gse147507_.../GSE147507_RawReadCounts_Human.tsv` | 5.0 MB | 完整 raw counts 矩阵, 21,797 基因 × 78 样本 |
| `gse147507_.../GSE147507_RawReadCounts_Human.tsv.gz` | 1.9 MB | 压缩版 (gzip) |

#### 细胞系子集 (6 files)

| 文件 | 大小 | 样本数 | 细胞系 | 说明 |
|------|------|--------|--------|------|
| `gse147507_.../counts_a549.tsv` | 1.4 MB | 19 | A549 | A549 子集 (Series2,3,4,5,8 的 Mock+SARS-CoV-2) |
| `gse147507_.../counts_nhbe.tsv` | 0.8 MB | 10 | NHBE | NHBE 子集 (Series1 Mock+SARS-CoV-2, Series9 Mock) |
| `gse147507_.../counts_combined.tsv` | 0.9 MB | 11 | A549+NHBE | Mock+SARS-CoV-2 合并子集 |
| `gse147507_.../metadata_a549.tsv` | 0.8 KB | — | — | A549 子集元数据 |
| `gse147507_.../metadata_nhbe.tsv` | 0.4 KB | — | — | NHBE 子集元数据 |
| `gse147507_.../metadata_nhbe_a549.tsv` | 0.7 KB | — | — | 合并子集元数据 |

#### 完整元数据 (1 file)

| 文件 | 大小 | 说明 |
|------|------|------|
| `gse147507_.../metadata.tsv` | 3.5 KB | 全部 78 样本元数据 (sample_id, series, cell_type, condition) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | RNA-seq (Illumina) |
| **样本** | 78 人气道细胞系/组织 |
| **基因数** | 21,797 |
| **细胞系/组织** | NHBE (Series1,9), A549 (Series2,3,4,5,8), A549-ACE2 (Series6,7,16), Calu3 (Series10,11,12,15), LungBiopsy (Series14) |
| **条件** | Mock, SARS-CoV-2, RSV, IAV, HPIV3, IFNB, IAVdNS1, SARS-CoV-2+Ruxolitinib |
| **元数据列** | sample_id, series, cell_type, condition |
| **基因列名** | `gene_id` (基因符号) |
| **下载** | `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507` |

**子集说明**: `counts_a549.tsv`, `counts_nhbe.tsv`, `counts_combined.tsv` 均为 GSE147507 完整矩阵的子集，各含对应元数据文件。所有子集文件已修复（2025-06-25 移除重复/偏移表头行），基因数与完整矩阵一致（21,797）。

**已知注意**: 完整元数据 (`metadata.tsv`) 中 condition 列使用 `SARS_CoV_2`（下划线），而子集元数据 (`metadata_nhbe_a549.tsv`) 使用 `SARS-CoV-2`（连字符）。两者含义相同，合并分析时需统一。

---

### 项目 2: GSE152075 — COVID-19 患者 RNA-seq
**文件夹**: `gse152075_sarscov2_human_rnaseq/`  
**来源**: GEO | **GEO**: [GSE152075](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152075)

| 文件 | 大小 | 说明 |
|------|------|------|
| `gse152075_.../GSE152075_raw_counts.tsv.gz` | 6.8 MB | Raw counts 矩阵 (gzip 压缩 TSV, 35,784 基因 × 484 样本) |
| `gse152075_.../GSE152075_metadata.tsv` | ~20 KB | 484 样本元数据 (sample_id, group, condition, description) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | RNA-seq |
| **样本** | 484 (430 POS COVID-19 阳性 + 54 NEG COVID-19 阴性) |
| **基因数** | 35,784 |
| **数据值** | 整数 raw counts |
| **基因列名** | `gene_id` (基因符号) |
| **格式** | Tab 分隔 TSV, gzip 压缩 |
| **下载** | `https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE152075&format=file&file=GSE152075%5Fraw%5Fcounts%5FGEO%2Etxt%2Egz` |

**数据修复历史**:
- 原始 GEO 文件为空格分隔 `.txt.gz`, 采用 R `write.table(row.names=TRUE)` 格式: header 无基因列标头, `POS_001` 为第 1 个样本名（非基因列标头）
- 2025-06-25: 重新下载、空格→tab 转换、header 添加 `gene_id` 列标头（保留 `POS_001` 为样本名）、.NET GZipStream 压缩为 `.tsv.gz`
- 2025-06-25 (二次修复): 发现初次转换误将 `POS_001`（样本名）改为 `gene_id`，导致 header 缺 1 样本名与数据 484 列不匹配。重新处理: header 前置 `gene_id` + 保留全部 484 样本名 → 485 列 (1 基因 + 484 样本)
- POS 样本: 430 列 (POS_001~POS_438, 有间断), NEG 样本: 54 列 (NEG_001~NEG_065, 有间断)

---

### 项目 3: GTEx v10 — 人类多组织表达 TPM
**文件夹**: `gtex_v10_human_tissue_expression/`  
**来源**: GTEx Portal v10 | **引用**: GTEx Consortium, Nature Genetics 2023

| 文件 | 大小 | 说明 |
|------|------|------|
| `gtex_v10_.../gtex_v10_data_description.tsv` | 1.4 KB | 原始 GTEx v10 文件列表与描述 |
| `gtex_v10_.../gtex_v10_gene_median_tpm.gct.gz` | 8.4 MB | 59,033 基因 × 68 组织中位数 TPM |
| `gtex_v10_.../gtex_v10_tissue_bladder_tpm.gct.gz` | 10.1 MB | 59,033 基因 × 77 膀胱样本 per-sample TPM |
| `gtex_v10_.../gtex_v10_tissue_kidney_cortex_tpm.gct.gz` | 13.2 MB | 59,033 基因 × 104 肾皮质样本 per-sample TPM |
| `gtex_v10_.../gtex_v10_tissue_liver_tpm.gct.gz` | 29.4 MB | 59,033 基因 × 262 肝脏样本 per-sample TPM |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | RNA-seq (TPM 定量, RNASeQCv2.4.2) |
| **基因数** | 59,033 (Ensembl gene ID, 含版本号如 ENSG00000223972.5) |
| **格式** | GCT v1.2 (`#1.2` 版本行 + 维度行 + 表头行 + 数据矩阵) |
| **中位数文件** | 68 组织 (全范围跨组织比较) |
| **个体组织文件** | 3 个示例 (膀胱 77, 肾皮质 104, 肝脏 262) |
| **下载** | `https://gtexportal.org/home/downloads/adult-gtex/bulk_tissue_expression` |

---

## 二、按来源汇总

| 来源 | 项目 | 文件数 | 大小 |
|------|------|--------|------|
| GEO | gse147507, gse152075 | 11 | ~19 MB |
| GTEx Portal v10 | gtex_v10 | 6 | ~62 MB |

## 三、格式分布

| 格式 | 项目 | 说明 |
|------|------|------|
| Raw count TSV | gse147507 (完整+子集), gse152075 | Tab 分隔, 行=基因, 列=样本, 值=整数 raw counts |
| Raw count TSV.gz | gse147507, gse152075 | gzip 压缩版 |
| GCT v1.2 (.gct.gz) | gtex_v10 | `#1.2` 版本行 + 维度行 + 列头 + 表达矩阵 |
| 元数据 TSV | gse147507 | sample_id, series, cell_type, condition |
| 数据描述 TSV | gtex_v10 | 原始 GTEx 文件列表 |

## 四、研究设计类型

| 设计类型 | 项目 |
|---------|------|
| **体外病毒感染 (细胞系)** | gse147507 (78 样本, 16 条件 × 5 细胞系/组织) |
| **临床病毒感染 (患者)** | gse152075 (483 样本, COVID-19 阳性/阴性) |
| **跨组织表达参考** | gtex_v10 (68 组织中位数 + 3 组织 per-sample TPM) |

## 五、格式说明

| 格式 | 文件示例 | 说明 |
|------|---------|------|
| Raw counts TSV | `gse147507_.../GSE147507_RawReadCounts_Human.tsv` | 行=基因符号, 列=样本ID, 值=整数 raw counts |
| GCT v1.2 | `gtex_v10_.../gtex_v10_gene_median_tpm.gct.gz` | `#1.2` + 维度 (N基因 N组织) + `Name\tDescription\t<TissueIDs>` + 数据 |
| 元数据 TSV | `gse147507_.../metadata.tsv` | TSV, 4 列: sample_id, series, cell_type, condition |

## 六、用于下游分析

### 差异表达分析
- **gse147507** — DESeq2: Mock vs SARS-CoV-2 (人气道细胞系); 多条件设计 (16 条件)
- **gse152075** — 大规模二分类比较: COVID-19 阳性 vs 阴性 (483 样本, 高统计效能)
- **gse147507/counts_a549.tsv** — 单细胞系快速分析 (19 A549 样本)
- **gse147507/counts_nhbe.tsv** — 单细胞系快速分析 (10 NHBE 样本)

### 跨组织表达
- **gtex_v10** (中位数) — 基因组织特异性分析, 看家基因筛选
- **gtex_v10** (per-sample) — 组织内样本变异分析, eQTL 准备

### 多组学整合
- GTEx 表达 + Roadmap 染色质状态 (02_epigenetics) + CPTAC 蛋白 (04_proteomics)
- gse147507 + gse152075 独立队列交叉验证

## 七、已知限制

- **GSE152075 GEO 格式**: 原始 GEO 下载为空格分隔 `.txt.gz`（R write.table 格式, header 无基因列标头），本目录已转换为 tab 分隔 `.tsv.gz`，header 前置 `gene_id` + 保留全部 484 样本名
- **GSE152075 样本组成**: 430 POS (COVID-19 阳性) + 54 NEG (COVID-19 阴性) = 484 样本; POS/NEG 编号有间断（非连续）
- **GTEx 不是 raw counts**: 提供 TPM (Transcripts Per Million), 不适用于 DESeq2 负二项模型
- **GTEx 组织数**: 中位数文件覆盖 68 组织, 个体组织文件仅 3 个示例
- **GTEx 基因 ID**: 使用 Ensembl gene ID 含版本号 (如 `ENSG00000223972.5`), 与其他项目基因符号不直接兼容
- **GSE147507 元数据命名不一致**: `metadata.tsv` condition 列用 `SARS_CoV_2`（下划线），`metadata_nhbe_a549.tsv` 用 `SARS-CoV-2`（连字符）
- **GSE147507 样本命名**: 子集命名可能引起混淆（看似与 GSE152075 有关），实际全部隶属于 GSE147507

## 八、数据来源参考

| 数据库 | 根 URL | 项目文件夹 |
|--------|------|----------|
| [GEO (NCBI)](https://www.ncbi.nlm.nih.gov/geo/) | `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSEXXXXX` | gse147507, gse152075 |
| [GTEx Portal](https://gtexportal.org) | `https://gtexportal.org/home/downloads/adult-gtex/bulk_tissue_expression` | gtex_v10 |

### 各项目完整下载链接

```
# GEO
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE147507
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152075

# GSE152075 直接下载 (raw counts)
https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE152075&format=file&file=GSE152075%5Fraw%5Fcounts%5FGEO%2Etxt%2Egz

# GTEx v10
https://gtexportal.org/home/downloads/adult-gtex/bulk_tissue_expression
```

## 九、下载代码 (Download Commands)

以下命令可从原始来源下载数据文件。**注意**: GSE152075 原始文件为空格分隔 `.txt.gz` (R write.table 格式, header 无基因列标头)，本目录已转换为 Tab 分隔 `.tsv.gz` 并添加 `gene_id` 列标头。下载原始文件后可参考"数据修复历史"进行格式转换。

### GSE147507 — SARS-CoV-2 人气道 RNA-seq

```bash
mkdir -p gse147507_sarscov2_human_airway_rnaseq

# 完整 raw counts 矩阵 (GEO supplementary file)
curl -L -o "gse147507_sarscov2_human_airway_rnaseq/GSE147507_RawReadCounts_Human.tsv.gz" \
  "https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE147507&format=file&file=GSE147507%5FRawReadCounts%5FHuman%2Etsv%2Egz"

# 完整样本元数据 (GEO Series Matrix)
curl -L -o "gse147507_sarscov2_human_airway_rnaseq/GSE147507_series_matrix.txt.gz" \
  "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE147nnn/GSE147507/matrix/GSE147507_series_matrix.txt.gz"

# 注意: 子集文件 (counts_a549.tsv, counts_nhbe.tsv, counts_combined.tsv 及对应 metadata)
# 均由完整矩阵提取生成，非原始 GEO 文件。生成代码见数据修复历史。
```

### GSE152075 — COVID-19 患者 RNA-seq

```bash
mkdir -p gse152075_sarscov2_human_rnaseq

# 原始 raw counts (空格分隔 .txt.gz, R write.table 格式)
curl -L -o "gse152075_sarscov2_human_rnaseq/GSE152075_raw_counts_GEO.txt.gz" \
  "https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE152075&format=file&file=GSE152075%5Fraw%5Fcounts%5FGEO%2Etxt%2Egz"

# 元数据 (来自 GEO Series Matrix)
curl -L -o "gse152075_sarscov2_human_rnaseq/GSE152075_series_matrix.txt.gz" \
  "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE152nnn/GSE152075/matrix/GSE152075_series_matrix.txt.gz"

# 格式转换 (空格 → Tab, 添加 gene_id 列标头):
# gunzip -c GSE152075_raw_counts_GEO.txt.gz | tr ' ' '\t' | \
#   awk 'NR==1{print "gene_id\t" $0} NR>1{print}' | \
#   gzip > GSE152075_raw_counts.tsv.gz
```

### GTEx v10 — 人类多组织表达 TPM

```bash
mkdir -p gtex_v10_human_tissue_expression

# GTEx v10 基因中位数 TPM (所有 68 组织)
curl -L -o "gtex_v10_human_tissue_expression/GTEx_Analysis_2022-06-06_v10_RNASeQCv2.4.2_gene_median_tpm.gct.gz" \
  "https://storage.googleapis.com/gtex_analysis_v10/rna_seq_data/GTEx_Analysis_2022-06-06_v10_RNASeQCv2.4.2_gene_median_tpm.gct.gz"

# 个体组织 TPM (示例: 膀胱、肾皮质、肝脏)
for tissue in Bladder Kidney_Cortex Liver; do
  curl -L -o "gtex_v10_human_tissue_expression/GTEx_Analysis_2022-06-06_v10_RNASeQCv2.4.2_gene_tpm_${tissue}.gct.gz" \
    "https://storage.googleapis.com/gtex_analysis_v10/rna_seq_data/GTEx_Analysis_2022-06-06_v10_RNASeQCv2.4.2_gene_tpm_${tissue}.gct.gz"
done

# GTEx v10 数据描述与样本注释
curl -L -o "gtex_v10_human_tissue_expression/GTEx_v10_Data_Description.tsv" \
  "https://storage.googleapis.com/gtex_analysis_v10/annotations/GTEx_v10_Data_Description.tsv"

# 注意: 完整 GTEx v10 数据集约 50 GB, 以上为子集下载。完整下载见:
# https://gtexportal.org/home/downloads/adult-gtex/bulk_tissue_expression
```

## 十、更新日志

- **2025-06-25**: 全面数据完整性审计与修复:
  - counts_a549.tsv: 移除重复/偏移表头行（第2行含 `Series1_NHBE_Mock_1` 错误数据），从完整矩阵重建
  - counts_nhbe.tsv: 移除重复/偏移表头行，从完整矩阵重建
  - GSE147507_RawReadCounts_Human.tsv: 修复空基因列名为 `gene_id`
  - GSE147507_RawReadCounts_Human.tsv.gz: 同步修复并重新压缩
  - GSE152075_raw_counts.tsv.gz: 从 GEO 重新下载、空格→tab 转换、发现 R write.table 格式（header 无基因列标头, `POS_001` 为样本名非占位符）、.NET GZipStream 压缩
  - 确认 counts_combined.tsv 无问题（仅有正确的 1 行表头 + 21,797 行基因数据）
  - 记录元数据 condition 列命名不一致问题 (SARS_CoV_2 vs SARS-CoV-2)
  - 修正样本计数: 初次误判为 483 (429+54), 后修正为 484 (430 POS + 54 NEG)
- **2025-06-25**: GSE152075 二次修复 — 初次转换误将 `POS_001`（样本名）改为 `gene_id`，致 header 缺 1 列 (484 vs 485 数据列)。修复: header 前置 `gene_id` + 保留全部 484 样本名 → header/data 均为 485 列
- **2025-06-25**: 新建 GSE152075_metadata.tsv (484 样本, POS/NEG 分组), gtex_v10_tissue_annotation.tsv (68 组织分类)
- **2025-06-25**: 数据文件按项目归入 3 个文件夹
- **首次创建**: 下载转录组学测试文件
