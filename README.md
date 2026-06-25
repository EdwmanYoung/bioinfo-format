# 多组学测试数据集项目 (Multi-Omics Test Dataset Collection)

## 项目概述

本项目收集和整理了多组学下游分析中常见的公共测试数据集，涵盖 8 个组学/统计学领域，
每个数据类型包含实际可用的数据文件及详细的格式说明文档。

## 目录结构

```
data/                          # 数据文件
├── 01_genomics/               # 基因组学: VCF, BED, FASTA, PLINK
├── 02_epigenetics/            # 表观遗传学: 甲基化矩阵, narrowPeak, bedGraph, CpG岛
├── 03_transcriptomics/        # 转录组学: 计数矩阵, FPKM, GEO格式, 样本元数据
├── 04_proteomics/             # 蛋白组学: 表达矩阵, MaxQuant proteinGroups, 样本元数据
├── 05_metabolomics/           # 代谢组学: 峰矩阵, LC-MS特征表, 样本元数据
├── 06_multiomics/             # 多组学整合: mRNA/miRNA/蛋白矩阵, 样本映射表
├── 07_clinical_stats/         # 临床医学统计: 生存数据, CDISC ADaM, 纵向实验数据, AE
└── 08_biostatistics/          # 生物统计学: 流行病学, 重复测量, 病例对照, 公共卫生

docs/
├── formats/                   # 格式说明文档 (每个组学独立文档)
│   ├── 01_genomics_formats.md
│   ├── 02_epigenetics_formats.md
│   ├── 03_transcriptomics_formats.md
│   ├── 04_proteomics_formats.md
│   ├── 05_metabolomics_formats.md
│   ├── 06_multiomics_formats.md
│   ├── 07_clinical_stats_formats.md
│   └── 08_biostatistics_formats.md
└── analysis/
    └── analysis_workflows.md   # 下游分析工作流程参考

scripts/                        # 数据下载与分析脚本
```

## 数据格式速查

| 领域 | 核心格式 | 文件示例 | 数据来源 |
|------|---------|---------|---------|
| 基因组学 | VCF, BED, FASTA, PLINK | `basic.vcf`, `chr22_20samples.bed/.bim/.fam`, `human_genes_cdna.fa` | 1000 Genomes, Ensembl, NCBI GenBank, bio-data-zoo |
| 表观遗传学 | narrowPeak, Methylation Matrix, CpG Islands | `CTCF_GM12878.narrowPeak.gz`, `GSE50498_series_matrix.txt.gz` | ENCODE, GEO, UCSC |
| 转录组学 | Count Matrix, GEO Series | `GSE152075_raw_counts.txt.gz` (494样本) | GEO (COVID-19) |
| 蛋白组学 | MaxQuant proteinGroups | `PXD022214_proteinGroups.txt` (1,486蛋白) | PRIDE (Crohn's) |
| 代谢组学 | MetaboLights MAF | `MTBLS670_POS_maf.tsv` (867特征) | MetaboLights (Human Plasma) |
| 多组学 | mRNA/miRNA/Protein + Clinical | `mrna.csv`, `mirna_raw.csv`, `protein.csv` | TCGA BRCA (Recherche Data Gouv) |
| 临床统计 | CDISC ADaM, Survival, FAERS | `cdisc_adsl_subject_level.csv`, `gbsg2_breast_cancer_survival.csv` | PHUSE/CDISC, FDA |
| 生物统计 | NHANES, Framingham, Epidemiological | `nhanes_survey_data.csv`, `framingham_heart_study.csv` | CDC, NHANES, 42 数据集 |

## 快速开始

### R 用户
```r
# 基因组学
library(vcfR)
vcf <- read.vcfR("data/01_genomics/basic.vcf")

# 人类参考 cDNA
library(Biostrings)
cdna <- readDNAStringSet("data/01_genomics/human_genes_cdna.fa")

# PLINK (命令行)
# plink --bfile data/01_genomics/chr22_20samples --freq

# 表观遗传学 (GEO 甲基化矩阵)
library(GEOquery)
gse <- getGEO(filename="data/02_epigenetics/GSE50498_series_matrix.txt.gz")

# 转录组学
counts <- read.csv("data/03_transcriptomics/GSE152075_raw_counts.txt.gz", sep="\t")
metadata <- read.csv("data/03_transcriptomics/sample_metadata.csv")

# 蛋白组学 (MaxQuant)
proteinGroups <- read.table("data/04_proteomics/PXD022214_proteinGroups.txt", 
                            sep="\t", header=TRUE, quote="")

# 代谢组学 (MetaboLights MAF)
metab <- read.table("data/05_metabolomics/MTBLS670_POS_maf.tsv", 
                    sep="\t", header=TRUE)

# 多组学整合 (TCGA BRCA)
mrna <- read.csv("data/06_multiomics/mrna.csv", row.names=1)
protein <- read.csv("data/06_multiomics/protein.csv", row.names=1, sep=" ")
clinical <- read.csv("data/06_multiomics/clinical.csv")

# 临床统计 - CDISC ADaM
library(haven)
adae <- read_xpt("data/07_clinical_stats/adae.xpt")
adsl <- read_xpt("data/07_clinical_stats/adsl.xpt")

# 生存分析
library(survival)
gbcg <- read.csv("data/07_clinical_stats/gbsg2_breast_cancer_survival.csv")
fit <- survfit(Surv(survival_time_days, censored) ~ treatment, data=gbcg)

# 生物统计学 - NHANES
nhanes <- read.csv("data/08_biostatistics/nhanes_survey_data.csv")
framingham <- read.csv("data/08_biostatistics/framingham_heart_study.csv")
```

### Python 用户
```python
import pandas as pd

# 转录组学
counts = pd.read_csv("data/03_transcriptomics/GSE152075_raw_counts.txt.gz", sep="\t")

# 蛋白组学
protein = pd.read_table("data/04_proteomics/PXD022214_proteinGroups.txt")

# 代谢组学
metab = pd.read_table("data/05_metabolomics/MTBLS670_POS_maf.tsv")

# 多组学整合
mrna = pd.read_csv("data/06_multiomics/mrna.csv", index_col=0)
mirna = pd.read_csv("data/06_multiomics/mirna_raw.csv", index_col=0)
protein = pd.read_csv("data/06_multiomics/protein.csv", index_col=0, sep=" ")
clinical = pd.read_csv("data/06_multiomics/clinical.csv")

# 临床统计
survival = pd.read_csv("data/07_clinical_stats/gbsg2_breast_cancer_survival.csv")
adae = pd.read_csv("data/07_clinical_stats/cdisc_adae_adverse_events.csv")

# 生物统计学
nhanes = pd.read_csv("data/08_biostatistics/nhanes_survey_data.csv")
framingham = pd.read_csv("data/08_biostatistics/framingham_heart_study.csv")
```

## 数据来源

所有数据来自以下公共资源：
- **bio-data-zoo** (github.com/omgenomics/bio-data-zoo) — 基因组学格式测试集
- **1000 Genomes Project / mtSet** (github.com/PMBio/mtSet) — 人类基因组变异参考
- **ENCODE** (encodeproject.org) — ChIP-seq/ATAC-seq 数据
- **UCSC Genome Browser** (genome.ucsc.edu) — CpG 岛注释
- **GEO** (ncbi.nlm.nih.gov/geo) — 甲基化芯片 (GSE50498, GSE75248), RNA-seq (GSE152075, GSE147507)
- **PRIDE** (ebi.ac.uk/pride) — 蛋白质组学数据 (PXD022214)
- **MetaboLights** (ebi.ac.uk/metabolights) — 代谢组学数据 (MTBLS670)
- **Recherche Data Gouv** (DOI:10.15454/YNMQUY) — TCGA BRCA 多组学数据
- **mixOmics** (github.com/mixOmicsTeam/mixOmics) — 多组学整合示例
- **PHUSE/CDISC Pilot** (github.com/phuse-org/phuse-scripts) — 临床试验 ADaM 测试数据
- **FDA openFDA** (open.fda.gov) — 不良事件报告系统 (FAERS)
- **CDC NHANES** (cdc.gov/nchs/nhanes) — 全国健康与营养调查
- **Framingham Heart Study** — 经典心血管病队列
- **R survival/MASS/Ecdat/COUNT 包** — 经同行评议的医学研究数据集
- **UCI ML Repository / OpenML** — 公开健康数据库
