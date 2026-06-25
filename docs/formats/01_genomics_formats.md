# 基因组学数据格式说明 (Genomics Data Formats)

## 1. VCF (Variant Call Format)

### 概述
VCF 是存储基因变异（SNP、INDEL、CNV、SV）的标准文本格式，由 1000 Genomes Project 推动成为行业标准。广泛用于全基因组测序（WGS）、全外显子组测序（WES）的下游分析。

### 文件扩展名
- `.vcf` — 未压缩文本
- `.vcf.gz` — bgzip 压缩（支持索引随机访问）
- `.bcf` — 二进制等效格式

### 结构规范

#### 头部 (Header, 以 `##` 开头)
```
##fileformat=VCFv4.1
##FILTER=<ID=PASS,Description="All filters passed">
##contig=<ID=1,assembly=b37,length=249250621>
##ALT=<ID=DEL,Description="Deletion">
##INFO=<ID=AC,Number=A,Type=Integer,Description="Allele count">
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
```

#### 列标题行 (以 `#CHROM` 开头，必须为单 `#`)
```
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    [FORMAT  SAMPLE1  ...]
```

#### 数据行 (Tab 分隔)
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | CHROM | 染色体编号 (1-22, X, Y, MT) |
| 2 | POS | 变异位置 (1-based) |
| 3 | ID | dbSNP rsID 或 `.` |
| 4 | REF | 参考等位基因碱基 |
| 5 | ALT | 替代等位基因（多个用 `,` 分隔） |
| 6 | QUAL | Phred 质量分数 |
| 7 | FILTER | PASS 或过滤原因 |
| 8 | INFO | 附加信息（`key=value` 对，`;` 分隔） |
| 9+ | FORMAT + Samples | 基因型信息（GT, AD, DP, GQ 等） |

#### INFO 字段常用 key
- `AC` — Allele Count
- `AF` — Allele Frequency
- `AN` — Total Allele Number
- `DP` — 测序深度
- `EAS_AF`, `EUR_AF`, `AFR_AF`, `AMR_AF`, `SAS_AF` — 各人群等位基因频率

### 常用工具
- **读取/处理**: bcftools, GATK, VCFtools, PLINK, Hail (Python)
- **R/Bioconductor**: VariantAnnotation, vcfR, SeqArray
- **注释**: SnpEff, ANNOVAR, VEP

### 下游分析应用
- GWAS（全基因组关联分析）
- 群体遗传学（PCA, Fst, 系统发育树）
- 稀有变异关联分析（SKAT, VT）
- PRS（多基因风险评分）计算
- 肿瘤体细胞变异分析

---

## 2. BED (Browser Extensible Data)

### 概述
BED 格式用于描述基因组上的区间/区域位置（基因、外显子、调控元件、ChIP-seq peaks 等）。

### 文件扩展名
- `.bed` — 文本格式
- `.bed.gz` — 压缩格式

### 结构规范

BED 格式有多个版本（3-12列），最常用的 BED6 和 BED12：

#### BED6 (最小格式)
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chrom | 染色体名称 |
| 2 | chromStart | 起始位置 (0-based) |
| 3 | chromEnd | 结束位置 (0-based, half-open) |
| 4 | name | 区域名称 |
| 5 | score | 分数 (0-1000) |
| 6 | strand | 链方向 (`+`, `-`, `.`) |

#### BED12 (带外显子区块)
| 列 | 名称 | 说明 |
|----|------|------|
| 7 | thickStart | CDS 起始 |
| 8 | thickEnd | CDS 结束 |
| 9 | itemRgb | RGB 颜色值 |
| 10 | blockCount | 外显子数量 |
| 11 | blockSizes | 各区块大小 (`,` 分隔) |
| 12 | blockStarts | 各区块相对起始 (`,` 分隔) |

**关键规则**: chromStart 为 0-based，chromEnd 为 half-open（即区间不包含 chromEnd 位置）。

### 常用工具
- **操作**: bedtools (intersect, merge, closest, coverage)
- **可视化**: IGV, UCSC Genome Browser, WashU Epigenome Browser
- **R/Bioconductor**: GenomicRanges, rtracklayer

### 下游分析应用
- 基因组区域注释（启动子、增强子、CpG岛）
- 变异过滤（取编码区/外显子组变异）
- ChIP-seq / ATAC-seq 峰注释
- 调控区域富集分析
- 拷贝数变异（CNV）区间定义

---

## 3. FASTA

### 概述
FASTA 是最基础的生物序列存储格式，用于存储核苷酸序列（DNA/RNA）或氨基酸序列（蛋白质）。

### 文件扩展名
- `.fa`, `.fasta`, `.fna` — 核苷酸
- `.faa`, `.mpfa` — 蛋白质
- `.fa.gz` — 压缩格式

### 结构规范

```
>sequence_id optional_description
AATTCTCATTACTGTATCACAGCAAGTTGTATTTACAACAAAAATCCAAA
>sequence2
GCCTACCAGAAAACGTTGTATTTTGGCAAAGTTCAAAAAGTCAGTCCAGA
```

- 每条序列以 `>` 开头的一行作为标识符
- 紧随其后的行是序列本身
- 序列可以使用单行或多行（推荐每行 ≤ 80 字符）
- 有效字符: IUPAC 编码

### 常用工具
- **索引/查询**: samtools faidx, pyfaidx
- **比对**: BWA, bowtie2, STAR, minimap2
- **R/Bioconductor**: Biostrings, seqinr

### 下游分析应用
- 参考基因组比对
- 序列提取与操作
- 基序（Motif）搜索
- 引物设计
- 进化/保守性分析

---

## 4. PLINK 格式 (PED/MAP 与 BED/BIM/FAM)

### 概述
PLINK 格式是全基因组关联分析（GWAS）中最广泛使用的基因型数据格式。

### 文件扩展名

**文本格式:**
- `.ped` — 系谱+基因型数据
- `.map` — 变异位置信息

**二进制格式 (推荐):**
- `.bed` — 二进制基因型矩阵
- `.bim` — 扩展的变异信息
- `.fam` — 家系/样本信息

### 结构规范

#### MAP 文件 (无表头，Tab/空格分隔)
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chromosome | 染色体 (1-22, X, Y) |
| 2 | snp_id | SNP 标识符 (rsID) |
| 3 | genetic_dist | 遗传距离 (centimorgans) |
| 4 | bp_position | 物理位置 (bp) |

#### BIM 文件 (MAP + 等位基因)
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chromosome | 染色体 |
| 2 | snp_id | SNP 标识符 |
| 3 | genetic_dist | 遗传距离 |
| 4 | bp_position | 物理位置 |
| 5 | allele1 | 等位基因 1 (通常是 minor) |
| 6 | allele2 | 等位基因 2 (通常是 major) |

#### FAM 文件
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | family_id | 家系 ID |
| 2 | individual_id | 个体 ID |
| 3 | paternal_id | 父亲 ID (0 = 未知) |
| 4 | maternal_id | 母亲 ID |
| 5 | sex | 性别 (1=男, 2=女, 0=未知) |
| 6 | phenotype | 表型 (1=对照, 2=病例, -9/0=缺失) |

#### PED 文件 (FAM + 基因型)
前6列同 FAM，之后每两列代表一个 SNP 的两个等位基因（用 A/C/G/T/0 表示）。

### 常用工具
- **核心**: PLINK 1.9, PLINK 2.0
- **转换**: GCTA, KING
- **R**: snpStats, gaston, GENESIS

### 下游分析应用
- GWAS 关联分析（logistic/linear regression）
- 质量控制（MAF, HWE, call rate, IBD）
- 群体分层分析（PCA, MDS）
- 遗传力估计
- PRS 计算
- 基因型填补 (imputation) 前后处理

---

## 本项目数据文件

所有文件均为 **Homo sapiens (人类)** 真实公共数据。

| 文件 | 大小 | 内容 | 数据来源 |
|------|------|------|---------|
| `basic.vcf` | 22.6 KB | 48 个变异, 252 行头部 | 1000 Genomes Phase 3 (hs37d5) via bio-data-zoo |
| `basic_multisample.vcf` | 80.8 KB | 多样本 VCF, ~150 行 | 1000 Genomes Phase 3 via bio-data-zoo |
| `compressed.vcf.gz` | 4.4 KB | basic.vcf 的 gzip 压缩版 | 1000 Genomes Phase 3 via bio-data-zoo |
| `human_chr22_variants.vcf.gz` | 27.5 KB | 2,463 个 chr22 变异 (RS ID, dbSNP/ClinVar/COSMIC/gnomAD 注释) | Ensembl release 116 (GRCh38) |
| `chr22_20samples.bed` | 3.3 MB | PLINK binary, 274 样本 × 49,008 SNP | 1000 Genomes Phase 3 chr22 via mtSet |
| `chr22_20samples.bim` | 1.3 MB | PLINK variant info (dbSNP rs IDs) | 1000 Genomes Phase 3 via mtSet |
| `chr22_20samples.fam` | 6.9 KB | PLINK 样本信息 (HG/NA 编号) | 1000 Genomes Phase 3 via mtSet |
| `basic.bed` / `unsorted.bed` | 17.7 KB | BED12 格式, 10 个人类基因组区域 | bio-data-zoo |
| `human_genes_cdna.fa` | 41.9 KB | 10 个人类关键基因 cDNA (TP53, BRCA1, EGFR, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS) | NCBI GenBank (RefSeq) |
| `human_proteins.fa` | 13.7 KB | 15 个人类蛋白质序列 (TP53, EGFR, BRCA1, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS, PTEN, HDAC1, BRAF, EP300, ERBB2) | UniProt (Swiss-Prot) |

## 外部数据来源

- **bio-data-zoo**: `github.com/omgenomics/bio-data-zoo` — 基因组学格式测试数据集
- **1000 Genomes Project / mtSet**: `github.com/PMBio/mtSet` — 人类基因组变异参考面板
- **Ensembl**: `ensembl.org` — 人类基因组变异注释 (GRCh38, release 116)
- **NCBI GenBank**: `ncbi.nlm.nih.gov/nucleotide` — 人类参考 cDNA 序列 (RefSeq)
- **UniProt**: `uniprot.org` — 人类蛋白质序列 (Swiss-Prot)
