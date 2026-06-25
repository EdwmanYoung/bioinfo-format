# 多组学测试数据集项目 (Multi-Omics Test Dataset Collection)

## 项目概述

本项目收集和整理了多组学下游分析中常见的公共测试数据集，涵盖 9 个组学/统计学领域（含单细胞与空间转录组学），
每个数据类型包含实际可用的数据文件及详细的格式说明文档（覆盖 51 种生物信息学格式）。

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
├── 08_biostatistics/          # 生物统计学: 流行病学, 重复测量, 病例对照, 公共卫生
└── 09_microbiome/             # 微生物组学: HMP 16S OTU表, MGnify基因组目录

docs/
├── formats/                   # 格式说明文档 (每个组学独立文档)
│   ├── 01_genomics_formats.md
│   ├── 02_epigenetics_formats.md
│   ├── 03_transcriptomics_formats.md
│   ├── 04_proteomics_formats.md
│   ├── 05_metabolomics_formats.md
│   ├── 06_multiomics_formats.md
│   ├── 07_clinical_stats_formats.md
│   ├── 08_biostatistics_formats.md
│   ├── 09_microbiome_formats.md
│   └── 10_single_cell_spatial_formats.md  # 单细胞+空间转录组学
├── bioinformatics_omics_overview.md       # 组学层级总览 (12章)
├── bioinformatics_formats_complete.md     # 51种格式完整参考
├── bioinformatics_databases.md            # 生物信息学数据库参考
├── bioinformatics_database_des.md         # 数据库详细说明
├── format_info.md                         # 格式信息汇总
├── data_audit_report.md                   # 数据审计报告
└── analysis/
    └── analysis_workflows.md              # 下游分析工作流程参考

scripts/                        # 数据下载与分析脚本
```

## 数据格式速查

| 领域 | 核心格式 | 文件示例 | 数据来源 |
|------|---------|---------|---------|
| 基因组学 | VCF, BED, FASTA, PLINK | `basic.vcf`, `chr22_20samples.bed/.bim/.fam`, `human_genes_cdna.fa` | 1000 Genomes, Ensembl, NCBI GenBank, bio-data-zoo |
| 表观遗传学 | narrowPeak, Methylation Matrix, CpG Islands | `CTCF_GM12878.narrowPeak.gz`, `GSE50498_series_matrix.txt.gz` | ENCODE, GEO, UCSC |
| 转录组学 | Count Matrix, GEO Series | `GSE152075_raw_counts.txt.gz` (494样本) | GEO (COVID-19) |
| 单细胞转录组学 | Cell Ranger MEX, h5ad, Seurat/rds, Loom | `matrix.mtx.gz`, `barcodes.tsv.gz`, `adata.h5ad` | 10x Genomics, Human Cell Atlas |
| 空间转录组学 | Visium spatial, Xenium Parquet, SpatialData Zarr | `tissue_positions_list.csv`, `scalefactors_json.json` | 10x Visium, Xenium, CosMx |
| 蛋白组学 | MaxQuant proteinGroups | `PXD022214_proteinGroups.txt` (1,486蛋白) | PRIDE (Crohn's) |
| 代谢组学 | MetaboLights MAF | `MTBLS670_POS_maf.tsv` (867特征) | MetaboLights (Human Plasma) |
| 多组学 | mRNA/miRNA/Protein + Clinical | `mrna.csv`, `mirna_raw.csv`, `protein.csv` | TCGA BRCA (Recherche Data Gouv) |
| 微生物组学 | QIIME OTU表, FASTA, GFF3, TSV元数据 | `hmp_otu_table_v13.txt.gz`, `mgnify_MGYG000000001.fna` | NIH HMP, EBI MGnify |
| 临床统计 | CDISC ADaM, Survival, FAERS | `cdisc_adsl_subject_level.csv`, `gbsg2_breast_cancer_survival.csv` | PHUSE/CDISC, FDA |
| 生物统计 | NHANES, Framingham, Epidemiological | `nhanes_survey_data.csv`, `framingham_heart_study.csv` | CDC, NHANES, 42 数据集 |

## 快速开始

> **注意**: `.gz`, `.zip`, `.pkl`, `.bam`, `.bw`, `.h5`, `.xlsx` 等二进制/压缩文件已被 `.gitignore` 排除。
> 部分大文件 (>100 MB) 也未被 Git 追踪。运行前请先执行各数据目录 README 中的下载命令获取这些文件。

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

# 微生物组学
library(phyloseq)
otu <- read.table("data/09_microbiome/hmp_otu_table_v13.txt.gz", 
                  sep="\t", header=TRUE, comment.char="", skip=1)
metadata <- read.table("data/09_microbiome/hmp_v13_sample_map.txt",
                       sep="\t", header=TRUE)

# MGnify 基因组
library(Biostrings)
genome <- readDNAStringSet("data/09_microbiome/mgnify_MGYG000000001.fna")
proteins <- readAAStringSet("data/09_microbiome/mgnify_MGYG000000001.faa")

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

# 微生物组学
otu = pd.read_table("data/09_microbiome/hmp_otu_table_v13.txt.gz", 
                    skiprows=1, compression="gzip")
sample_map = pd.read_table("data/09_microbiome/hmp_v13_sample_map.txt")

# GFF3 注释
import gffutils
db = gffutils.create_db("data/09_microbiome/mgnify_MGYG000000001.gff",
                         dbfn=":memory:")

# 临床统计
survival = pd.read_csv("data/07_clinical_stats/gbsg2_breast_cancer_survival.csv")
adae = pd.read_csv("data/07_clinical_stats/cdisc_adae_adverse_events.csv")

# 生物统计学
nhanes = pd.read_csv("data/08_biostatistics/nhanes_survey_data.csv")
framingham = pd.read_csv("data/08_biostatistics/framingham_heart_study.csv")

# 单细胞 (scanpy)
import scanpy as sc
adata = sc.read_h5ad("data/your_data.h5ad")
```

## 数据来源

所有数据来自以下公共资源：
- **bio-data-zoo** (github.com/omgenomics/bio-data-zoo) — 基因组学格式测试集
- **1000 Genomes Project / mtSet** (github.com/PMBio/mtSet) — 人类基因组变异参考
- **ENCODE** (encodeproject.org) — ChIP-seq/ATAC-seq 数据
- **ChIP-Atlas** (chip-atlas.org) — ChIP-seq 峰值与实验元数据
- **UCSC Genome Browser** (genome.ucsc.edu) — CpG 岛注释
- **GEO** (ncbi.nlm.nih.gov/geo) — 甲基化芯片 (GSE50498, GSE75248), RNA-seq (GSE152075, GSE147507)
- **GTEx** (gtexportal.org) — 人类组织基因表达 (v10)
- **PRIDE** (ebi.ac.uk/pride) — 蛋白质组学数据 (PXD022214)
- **CPTAC** (proteomics.cancer.gov) — 癌症蛋白组学 (BRCA, GBM)
- **Protein Atlas** (proteinatlas.org) — 人类蛋白表达图谱
- **MetaboLights** (ebi.ac.uk/metabolights) — 代谢组学数据 (MTBLS670, MTBLS3800)
- **MetaboAnalyst** (metaboanalyst.ca) — 代谢组学示例数据集
- **Metabolomics Workbench** (metabolomicsworkbench.org) — 代谢组学 NMR/LC-MS
- **Recherche Data Gouv** (DOI:10.15454/YNMQUY) — TCGA BRCA 多组学数据
- **CancerMOBI** (github.com/SinaTabakhi/CancerMOBI) — 多组学生物标志物基准
- **MLomics Pan-cancer** — 多组学泛癌分类
- **NIH HMP** (hmpdacc.org) — 人类微生物组计划 16S rRNA
- **EBI MGnify** (ebi.ac.uk/metagenomics) — 人类肠道基因组目录 v2.0.2
- **PHUSE/CDISC Pilot** (github.com/phuse-org/phuse-scripts) — 临床试验 ADaM 测试数据
- **FDA openFDA** (open.fda.gov) — 不良事件报告系统 (FAERS)
- **MIMIC-III** (physionet.org) — 重症监护医学信息
- **CDC NHANES** (cdc.gov/nchs/nhanes) — 全国健康与营养调查
- **CDC NCHS** (cdc.gov/nchs) — 死亡率与健康指标
- **Framingham Heart Study** — 经典心血管病队列
- **IHME GBD** (healthdata.org/gbd) — 全球疾病负担研究
- **OWID/JHU** — COVID-19 全球流行病学数据
- **WHO/UN** — 全球公共卫生指标
- **R survival/MASS/Ecdat/COUNT 包** — 经同行评议的医学研究数据集
- **UCI ML Repository / OpenML** — 公开健康数据库
