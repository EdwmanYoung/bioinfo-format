# Genomics Test Dataset — README

## 目录概览

本目录包含基因组学测试数据集，涵盖 VCF、FASTA、BED、PLINK binary、narrowPeak 五种格式，来源于 1000 Genomes、Ensembl、GENCODE、ENCODE、NCBI、UniProt 六个公共数据库。

**文件总数**: 9 | **总大小**: ~33 MB | **项目数**: 5

### 目录结构

```
01_genomics/
├── README.md
├── 1000genomes_chr22/                  (4 files — 1000 Genomes chr22 PLINK + VCF)
├── gencode_genes/                      (1 file — GENCODE v44 gene annotations)
├── ensembl_regulatory/                 (1 file — Ensembl regulatory features)
├── encode_dnase/                       (1 file — ENCODE DNase I peaks)
└── ncbi_refseq_sequences/              (2 files — cDNA + protein FASTA)
```

---

## 一、按项目归类

### 项目 1: 1000 Genomes chr22 遗传变异
**文件夹**: `1000genomes_chr22/`  
**来源**: 1000 Genomes Phase 3 + Ensembl v116 | **根路径**: `http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/`

| 文件 | 大小 | 格式 | 说明 |
|------|------|------|------|
| `1000genomes_chr22/chr22_274samples.bed` | 3.2 MB | PLINK binary | 49,008 SNP 基因型矩阵 |
| `1000genomes_chr22/chr22_274samples.bim` | 1.3 MB | PLINK bim | 49,008 SNP 标记信息 (chr, rsID, cM, bp, A1, A2) |
| `1000genomes_chr22/chr22_274samples.fam` | 0.01 MB | PLINK fam | 274 个体 (家族ID, 性别, 表型) |
| `1000genomes_chr22/human_chr22_variants.vcf.gz` | 0.03 MB | VCF v4.1 gzip | 2,463 变异 (2,289 SNP + 116 indel), 10 基因区域 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), hg38/GRCh38 |
| **样本** | 274 个体 (AFR, AMR, EAS, EUR, SAS 超族群) |
| **PLINK 覆盖** | chr22 全染色体, 49,008 SNP |
| **VCF 覆盖** | chr22 10 基因区域 (TP53, BRCA1, EGFR, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS), ~4.3 Kbp |
| **VCF 注释** | Ensembl v116 + dbSNP 156 + COSMIC 98 |

---

### 项目 2: GENCODE 基因注释
**文件夹**: `gencode_genes/`  
**来源**: GENCODE v44 | **根路径**: `https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/`

| 文件 | 大小 | 条目数 | 说明 |
|------|------|--------|------|
| `gencode_genes/gencode_v44_genes.bed` | 4.4 MB | 62,700 | 蛋白编码 20,046 / lncRNA 18,866 / 假基因 12,755 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), GRCh38 |
| **格式** | BED6 (chr, start, end, name, score, strand) |
| **基因类型** | protein_coding, lncRNA, pseudogene, snRNA, miRNA 等 |

---

### 项目 3: Ensembl 调控特征
**文件夹**: `ensembl_regulatory/`  
**来源**: Ensembl Regulation v114 | **根路径**: `https://ftp.ensembl.org/pub/release-114/regulation/homo_sapiens/`

| 文件 | 大小 | 条目数 | 说明 |
|------|------|--------|------|
| `ensembl_regulatory/ensembl_regulatory_features_GRCh38.bed` | 19.7 MB | 370,183 | 增强子 60.7% / CTCF 24.6% / 启动子 9.6% |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), GRCh38 |
| **格式** | BED (含调控特征类型、细胞类型注释) |
| **染色体命名** | `1,2,X` 格式 (无 `chr` 前缀) — 与 GENCODE `chr1` 前缀不一致 |

---

### 项目 4: ENCODE DNase I 开放染色质
**文件夹**: `encode_dnase/`  
**来源**: ENCODE | **实验**: ENCSR000EPH

| 文件 | 大小 | 峰数 | 说明 |
|------|------|------|------|
| `encode_dnase/encode_dnase_gm12878_narrowpeak.bed` | 4.5 MB | 79,982 | GM12878 DNase I 超敏位点 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), GRCh38 |
| **细胞系** | GM12878 (淋巴母细胞) |
| **格式** | narrowPeak (10 列: chr, start, end, name, score, strand, signalValue, pValue, qValue, peak) |

---

### 项目 5: NCBI/UniProt 参考序列
**文件夹**: `ncbi_refseq_sequences/`  
**来源**: NCBI GenBank RefSeq + UniProt

| 文件 | 大小 | 内容 |
|------|------|------|
| `ncbi_refseq_sequences/human_genes_cdna.fa` | 0.04 MB | 10 基因 cDNA (TP53, BRCA1, EGFR, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS) |
| `ncbi_refseq_sequences/human_proteins.fa` | 0.01 MB | 15 蛋白序列 (上述 10 基因 + PTEN, HDAC1, BRAF, EP300, ERBB2) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **格式** | FASTA (`>header` + 序列行) |
| **cDNA 来源** | NCBI GenBank RefSeq |
| **蛋白来源** | UniProt |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| 1000 Genomes + Ensembl | 1000genomes_chr22 | 4 | ~4.5 MB |
| GENCODE | gencode_genes | 1 | ~4.4 MB |
| Ensembl | ensembl_regulatory | 1 | ~19.7 MB |
| ENCODE | encode_dnase | 1 | ~4.5 MB |
| NCBI / UniProt | ncbi_refseq_sequences | 2 | ~0.05 MB |

## 三、格式分布

| 格式 | 文件数 | 所在项目 |
|------|--------|---------|
| PLINK binary (.bed/.bim/.fam) | 3 | 1000genomes_chr22 |
| VCF v4.1 (gzip) | 1 | 1000genomes_chr22 |
| BED6 (gene annotation) | 1 | gencode_genes |
| BED (regulatory features) | 1 | ensembl_regulatory |
| narrowPeak (10-col BED) | 1 | encode_dnase |
| FASTA | 2 | ncbi_refseq_sequences |

## 四、研究设计类型

| 设计类型 | 数据集 |
|---------|--------|
| **群体遗传学** | chr22_274samples (PLINK) — 274 人, 5 超族群, 49,008 SNP |
| **基因区域变异** | human_chr22_variants (VCF) — 10 基因, 2,463 变异 |
| **基因注释** | gencode_v44_genes — 62,700 转录本 |
| **调控注释** | ensembl_regulatory_features — 370,183 调控元件 |
| **开放染色质** | encode_dnase_gm12878 — 79,982 DNase I 峰 |
| **参考序列** | human_genes_cdna.fa + human_proteins.fa |

## 五、格式说明

| 格式 | 文件示例 | 说明 |
|------|---------|------|
| VCF v4.1 | `1000genomes_chr22/human_chr22_variants.vcf.gz` | #CHROM, POS, ID, REF, ALT, QUAL, FILTER, INFO, FORMAT |
| PLINK binary | `1000genomes_chr22/chr22_274samples.bed/.bim/.fam` | 全基因组关联分析标准格式 |
| BED6 | `gencode_genes/gencode_v44_genes.bed` | chr, start, end, name, score, strand |
| narrowPeak | `encode_dnase/encode_dnase_gm12878_narrowpeak.bed` | BED6 + signalValue, pValue, qValue, peak |
| FASTA | `ncbi_refseq_sequences/human_genes_cdna.fa` | `>header` + 序列行 |

## 六、用于下游分析

### 群体遗传学/关联分析
- `1000genomes_chr22/chr22_274samples.*` — PLINK GWAS: PCA, 关联检验, LD 计算
- `1000genomes_chr22/human_chr22_variants.vcf.gz` — 变异注释, COSMIC 体细胞突变分析

### 基因组注释分析
- `gencode_genes/gencode_v44_genes.bed` — 基因集富集分析, 启动子区域提取
- `ensembl_regulatory/ensembl_regulatory_features_GRCh38.bed` — 调控元件注释, 增强子/启动子重叠分析

### 表观基因组/开放染色质
- `encode_dnase/encode_dnase_gm12878_narrowpeak.bed` — DNase I 超敏位点, 调控元件与开放染色质重叠

### 序列比对/翻译
- `ncbi_refseq_sequences/human_genes_cdna.fa` — 参考转录本, 引物设计, BLAST 搜索
- `ncbi_refseq_sequences/human_proteins.fa` — 蛋白序列比对, 结构域预测

## 七、已知限制

- **染色体命名不一致**: ensembl_regulatory 使用 `1,2,X` (无 `chr` 前缀), gencode_genes 使用 `chr1,chr2` 前缀, 合并分析时需统一
- **VCF 覆盖极窄**: `human_chr22_variants.vcf.gz` 仅覆盖 ~4.3 Kbp (<0.01% chr22), 为 10 个基因区域截取, 非全染色体
- **PLINK 样本量**: 274 个体对于 GWAS 效力有限

## 八、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [1000 Genomes](https://www.internationalgenome.org) | `http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/` | 1000genomes_chr22 |
| [Ensembl](https://www.ensembl.org) | `https://ftp.ensembl.org/pub/release-116/` | 1000genomes_chr22, ensembl_regulatory |
| [GENCODE](https://www.gencodegenes.org) | `https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/` | gencode_genes |
| [ENCODE](https://www.encodeproject.org) | `https://www.encodeproject.org/` | encode_dnase |
| [NCBI GenBank](https://www.ncbi.nlm.nih.gov/genbank/) | `https://www.ncbi.nlm.nih.gov/nuccore/` | ncbi_refseq_sequences |
| [UniProt](https://www.uniprot.org) | `https://www.uniprot.org/` | ncbi_refseq_sequences |

### 各项目完整下载链接

```
# 1000 Genomes Phase 3
http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/

# Ensembl v116 VCF
https://ftp.ensembl.org/pub/release-116/variation/vcf/homo_sapiens/

# GENCODE v44
https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/

# Ensembl Regulation
https://ftp.ensembl.org/pub/release-114/regulation/homo_sapiens/

# ENCODE ENCSR000EPH
https://www.encodeproject.org/experiments/ENCSR000EPH/

# NCBI RefSeq
https://www.ncbi.nlm.nih.gov/nuccore/
```

## 九、下载代码 (Download Commands)

以下命令可从原始来源下载数据文件。部分文件需额外处理（PLINK 转换、区域提取），已在注释中标注。

### 1000 Genomes chr22

```bash
mkdir -p 1000genomes_chr22

# PLINK binary files (需从 1000 Genomes VCF 用 PLINK 转换)
# 原始 VCF (~4 GB chr22):
curl -L -o "1000genomes_chr22/ALL.chr22.phase3.vcf.gz" \
  "http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.chr22.phase3_shapeit2_mvncall_integrated_v5b.20130502.genotypes.vcf.gz"

# PLINK 转换 (需安装 PLINK 1.9+):
# plink --vcf ALL.chr22.phase3.vcf.gz --make-bed --out chr22_274samples

# 带注释 VCF (10 基因区域, Ensembl v116):
# 原始 Ensembl VCF 较大，以下区域已预提取: TP53, BRCA1, EGFR, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS
curl -L -o "1000genomes_chr22/human_chr22_variants.vcf.gz" \
  "https://ftp.ensembl.org/pub/release-116/variation/vcf/homo_sapiens/homo_sapiens-chr22.vcf.gz"
# 注意: 完整 chr22 VCF 约 200 MB，需用 bcftools 提取基因区域
```

### GENCODE 基因注释

```bash
mkdir -p gencode_genes

# GENCODE v44 综合基因注释 (GTF 格式, 需转换为 BED)
curl -L -o "gencode_genes/gencode.v44.annotation.gtf.gz" \
  "https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/gencode.v44.annotation.gtf.gz"

# GTF → BED 转换 (仅保留基因行):
# zcat gencode.v44.annotation.gtf.gz | grep -w gene | awk '{print $1,$4-1,$5,$10,$6,$7}' > gencode_v44_genes.bed
```

### Ensembl 调控特征

```bash
mkdir -p ensembl_regulatory

# Ensembl Regulation v114 (GRCh38)
curl -L -o "ensembl_regulatory/ensembl_regulatory_features_GRCh38.bed" \
  "https://ftp.ensembl.org/pub/release-114/regulation/homo_sapiens/homo_sapiens.GRCh38.RegulatoryFeatures.bed.gz"
# 注意: 文件为 gzip 压缩，需 gunzip 解压
```

### ENCODE DNase I 峰

```bash
mkdir -p encode_dnase

# ENCODE ENCSR000EPH (GM12878 DNase-seq narrowPeak)
curl -L -o "encode_dnase/encode_dnase_gm12878_narrowpeak.bed.gz" \
  "https://www.encodeproject.org/files/ENCFF001UTS/@@download/ENCFF001UTS.bed.gz"
# 注意: 文件为 gzip 压缩 narrowPeak
```

### NCBI/UniProt 参考序列

```bash
mkdir -p ncbi_refseq_sequences

# cDNA 序列 (10 基因, 手动从 NCBI 提取)
# 来源: https://www.ncbi.nlm.nih.gov/nuccore/
# 基因: TP53(NM_000546), BRCA1(NM_007294), EGFR(NM_005228), CFTR(NM_000492),
#        GAPDH(NM_002046), ACTB(NM_001101), IL6(NM_000600), TNF(NM_000594),
#        VEGFA(NM_003376), KRAS(NM_033360)

# 蛋白序列 (15 蛋白, 手动从 UniProt 提取)
# 来源: https://www.uniprot.org/
# 上述 10 基因 + PTEN(P60484), HDAC1(Q13547), BRAF(P15056), EP300(Q09472), ERBB2(P04626)
```

**注意**: 标记为"手动提取"的文件来自 Web 界面逐个下载，无法用单条 curl 命令获取。cDNA 可用 NCBI E-utilities API 批量获取:
```bash
# NCBI E-utilities 示例 (获取 TP53 RefSeq)
curl -o "ncbi_refseq_sequences/TP53.fa" \
  "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NM_000546&rettype=fasta"
```

## 十、更新日志

- **2025-06-25**: 数据文件按来源归入 5 个项目文件夹 (1000genomes_chr22, gencode_genes, ensembl_regulatory, encode_dnase, ncbi_refseq_sequences)
- **2025-06-25**: 重命名 chr22_20samples → chr22_274samples (修复命名不匹配)
- **首次创建**: 下载 9 个基因组学测试文件
