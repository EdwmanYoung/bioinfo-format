# Bioinformatics & Biostatistics File Formats — Complete Reference

## 目录

1. [格式速查表](#一格式速查表)
2. [序列数据格式](#二序列数据格式)
3. [比对数据格式](#三比对数据格式)
4. [基因组区间与注释格式](#四基因组区间与注释格式)
5. [变异数据格式](#五变异数据格式)
6. [定量信号格式](#六定量信号格式)
7. [基因型数据格式 (PLINK)](#七基因型数据格式-plink)
8. [转录组学专属格式](#八转录组学专属格式)
9. [蛋白组学专属格式](#九蛋白组学专属格式)
10. [代谢组学专属格式](#十代谢组学专属格式)
11. [微生物组学专属格式](#十一微生物组学专属格式)
12. [临床与生物统计格式](#十二临床与生物统计格式)
13. [多组学整合格式](#十三多组学整合格式)
14. [单细胞转录组学格式](#十四单细胞转录组学格式)
15. [空间转录组学格式](#十五空间转录组学格式)
16. [坐标系速查](#十六坐标系速查)

---

## 一、格式速查表

### 通用生物信息学格式

| 格式 | 扩展名 | 类别 | 坐标系 | 说明 |
|------|--------|------|--------|------|
| **FASTA** | `.fa`, `.fasta`, `.fna`, `.faa` | 序列 | N/A | 核苷酸/蛋白质序列 |
| **FASTQ** | `.fq`, `.fastq` | 序列 | N/A | 原始测序 reads + 质量值 |
| **SAM** | `.sam` | 比对 | **1-based** | 序列比对文本格式 |
| **BAM** | `.bam` | 比对 | **1-based** | SAM 的 BGZF 压缩二进制 |
| **CRAM** | `.cram` | 比对 | **1-based** | 参考压缩比对 (比 BAM 小 40-60%) |
| **BED** | `.bed` | 区间 | **0-based** `[)` | 基因组区间/区域 |
| **narrowPeak** | `.narrowPeak` | 峰 | **0-based** `[)` | BED6+4, ChIP-seq/ATAC-seq 峰 |
| **broadPeak** | `.broadPeak` | 峰 | **0-based** `[)` | 组蛋白修饰宽峰 |
| **GFF3** | `.gff3`, `.gff` | 注释 | **1-based** `[]` | 基因组特征注释 v3 |
| **GTF** | `.gtf` | 注释 | **1-based** `[]` | 基因转录注释 (ENSEMBL) |
| **VCF** | `.vcf`, `.vcf.gz` | 变异 | **1-based** | 变异检出 (SNP/Indel/SV) |
| **BCF** | `.bcf` | 变异 | **1-based** | VCF 的二进制等效 |
| **bigWig** | `.bw`, `.bigWig` | 信号 | **1-based** | 二进制索引信号轨道 |
| **bedGraph** | `.bedGraph`, `.bg` | 信号 | **0-based** `[)` | 文本连续信号 |
| **WIG** | `.wig`, `.wiggle` | 信号 | **1-based** | 固定/可变步长信号 |

### 组学专属格式

| 格式 | 扩展名 | 组学 | 说明 |
|------|--------|------|------|
| **PLINK (bed/bim/fam)** | `.bed`, `.bim`, `.fam` | 基因组学 | 二进制基因型 (GWAS) |
| **PLINK (ped/map)** | `.ped`, `.map` | 基因组学 | 文本基因型 (GWAS) |
| **GDS (SeqArray)** | `.gds` | 基因组学 | 基因组数据结构 |
| **IDAT** | `.idat` | 表观遗传学 | Illumina 甲基化芯片 (二色荧光) |
| **GEO Series Matrix** | `_series_matrix.txt.gz` | 转录组学 | GEO 表达数据 |
| **GCT** | `.gct` | 转录组学 | 基因表达矩阵 (GTEx/Broad) |
| **Raw Count TSV** | `.tsv`, `.csv` | 转录组学 | RNA-seq 原始计数矩阵 |
| **MaxQuant proteinGroups** | `proteinGroups.txt` | 蛋白组学 | MaxQuant LFQ/TMT 输出 |
| **mzML** | `.mzML` | 蛋白/代谢 | 质谱原始数据标准 |
| **mzXML** | `.mzXML` | 蛋白/代谢 | 质谱原始数据 (旧版) |
| **Metabolite Peak Matrix** | `.csv`, `.tsv`, `.maf.tsv` | 代谢组学 | 代谢物峰强度矩阵 |
| **mzTab / mzTab-M** | `.mzTab` | 蛋白/代谢 | HUPO-PSI 定量结果交换格式 |
| **QIIME OTU Table** | `.txt`, `.tsv` | 微生物组 | OTU × 样本 丰度表 + taxonomy |
| **BIOM** | `.biom`, `.json`, `.h5` | 微生物组 | 生物观测矩阵 (JSON/HDF5) |
| **Newick** | `.tre`, `.newick`, `.nwk` | 微生物组 | 系统发育树 |
| **Cell Ranger MEX** | `.mtx.gz` + `barcodes.tsv.gz` + `features.tsv.gz` | 单细胞 | 10x scRNA-seq 标准输出三元组 |
| **h5ad (AnnData)** | `.h5ad` | 单细胞/空间 | Python scanpy 核心数据容器 |
| **Seurat Object** | `.rds` | 单细胞/空间 | R Seurat 对象序列化 |
| **SingleCellExperiment** | `.rds` | 单细胞 | Bioconductor 单细胞标准容器 |
| **Loom** | `.loom` | 单细胞 | HDF5 大规模分块格式 |
| **10x HDF5** | `.h5` | 单细胞 | 10x 合并 HDF5 输入格式 |
| **Visium spatial/** | `tissue_positions_list.csv` + 图像 | 空间 | 10x Visium 空间坐标与组织图像 |
| **Xenium Parquet** | `.parquet` | 空间 | 亚细胞分辨率转录本定位 |
| **SpatialExperiment** | `.rds` | 空间 | Bioconductor 空间数据标准类 |
| **SpatialData Zarr** | `.zarr` | 空间 | 多模态空间数据框架 |
| **SAS XPT** | `.xpt`, `.xpt5` | 临床 | SAS 传输格式 |
| **CDISC ADaM CSV** | `.csv` | 临床 | 临床试验分析数据集 |
| **生存数据 CSV** | `.csv` | 临床/生统 | time + status + 协变量 |
| **重复测量 CSV** | `.csv` | 临床/生统 | 纵向数据 (长格式) |

### 元数据/注释格式

| 格式 | 扩展名 | 说明 |
|------|--------|------|
| **样本元数据** | `.csv`, `.tsv` | Sample × Variables |
| **变量字典** | `.csv` | 变量定义与允许值 |
| **多组学样本映射** | `.csv`, `.tsv` | 各组学层可用性路由表 |
| **组织注释** | `.tsv` | 组织→器官系统映射 |
| **药物/不良事件** | `.csv` | FAERS 药物安全数据 |
| **Python Pickle** | `.pkl`, `.pickle` | Python 对象序列化 |
| **R RDS/RDA** | `.rds`, `.rda` | R 对象序列化 |
| **XLSX** | `.xlsx` | Excel 多 Sheet 工作簿 |

---

## 二、序列数据格式

### 1. FASTA

**用途**: 存储核苷酸或蛋白质参考序列

**扩展名**: `.fa`, `.fasta`, `.fna` (核苷酸), `.faa` (蛋白质)

**结构**:
```
>sequence_id optional description
AATTCTCATTACTGTATCACAGCAAGTTGTATTTACAACAAAAATCCAAA
>sequence2
GCCTACCAGAAAACGTTGTATTTTGGCAAAGTTCAAAAAGTCAGTCCAGA
```

**规则**:
- 每条序列以 `>` 开头的一行为标识符
- 随后为序列行（单行或多行，推荐 ≤80 字符/行）
- 核苷酸有效字符: A, C, G, T, N (IUPAC 编码)
- 氨基酸有效字符: A, C, D, E, F, G, H, I, K, L, M, N, P, Q, R, S, T, V, W, Y, *

**索引**: `.fai` (samtools faidx 生成)

**常用工具**: samtools faidx, pyfaidx, BWA, bowtie2, STAR, minimap2

---

### 2. FASTQ

**用途**: 存储原始测序 reads 及其碱基质量值

**扩展名**: `.fq`, `.fastq`

**结构** (每条 read 4 行):
```
@SRR001.1 length=150
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCA
+SRR001.1 length=150
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>
```

**规则**:
- 第 1 行: `@` + read ID + 可选描述
- 第 2 行: 碱基序列
- 第 3 行: `+` + 可选重复 ID
- 第 4 行: Phred 质量值 (ASCII 编码，Phred+33 或 Phred+64)

**质量值编码**:

| 编码 | ASCII 偏移 | 范围 | 标准 |
|------|-----------|------|------|
| **Phred+33** | +33 | ! (0) ~ I (40) | Sanger, Illumina 1.8+ (主流) |
| **Phred+64** | +64 | @ (0) ~ h (40) | Illumina 1.3~1.7 (已淘汰) |

**常用工具**: fastqc (质控), fastp/cutadapt/trimmomatic (修剪), seqkit

---

## 三、比对数据格式

### 3. SAM (Sequence Alignment Map)

**用途**: 人类可读的序列比对文本存储

**扩展名**: `.sam`

**结构**:
- 头部 (以 `@` 开头): `@HD` (版本), `@SQ` (参考序列), `@RG` (读组), `@PG` (程序)
- 数据行: 11 个必填 Tab 分隔字段

**11 个必填字段**:

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | QNAME | 查询 reads 名称 |
| 2 | FLAG | 位标志 (bitwise flag) |
| 3 | RNAME | 参考序列名称 |
| 4 | POS | 1-based 最左端比对位置 |
| 5 | MAPQ | Phred 比对质量 (0-60) |
| 6 | CIGAR | 压缩比对信息 |
| 7 | MRNM | 配对 read 参考 (`=` 表示同 RNAME) |
| 8 | MPOS | 配对 read 位置 |
| 9 | ISIZE | 推算插入片段长度 |
| 10 | SEQ | read 序列 |
| 11 | QUAL | 碱基质量值 |

**FLAG 常用位**:

| 值 | 含义 |
|----|------|
| 0x1 (1) | 成对 reads |
| 0x2 (2) | 正确配对 |
| 0x4 (4) | 未比对 |
| 0x8 (8) | 配对未比对 |
| 0x10 (16) | 反向链 |
| 0x20 (32) | 配对反向链 |
| 0x40 (64) | read 1 |
| 0x80 (128) | read 2 |
| 0x100 (256) | 非主比对 |
| 0x400 (1024) | PCR/光学重复 |

**CIGAR 操作**:

| 字符 | 操作 | 消耗 query | 消耗 reference |
|------|------|-----------|---------------|
| M | 匹配/错配 | Yes | Yes |
| I | 插入 | Yes | No |
| D | 缺失 | No | Yes |
| N | 跳过 (内含子) | No | Yes |
| S | 软剪切 | Yes | No |
| H | 硬剪切 | No | No |
| = | 序列匹配 | Yes | Yes |
| X | 序列错配 | Yes | Yes |

---

### 4. BAM (Binary Alignment Map)

**用途**: SAM 的 BGZF 压缩二进制格式，支持随机访问

**扩展名**: `.bam`

**索引**: `.bai` (传统索引), `.csi` (大染色体索引)

**常用工具**: samtools (view/sort/index/merge), picard, IGV

---

### 5. CRAM

**用途**: 基于参考序列的高压缩比对格式 (比 BAM 小 40-60%)

**扩展名**: `.cram`

**常用工具**: samtools, GATK (支持 CRAM 输入)

---

## 四、基因组区间与注释格式

### 6. BED (Browser Extensible Data)

**用途**: 基因组区间/区域定义

**扩展名**: `.bed`

**坐标系**: **0-based, half-open** `[start, end)` — start 为 0-based，end 不包含在区间内

**列结构** (3-12 列):

| 列 | 名称 | BED3 | BED6 | BED12 |
|----|------|------|------|-------|
| 1 | chrom | ✓ | ✓ | ✓ |
| 2 | chromStart | ✓ | ✓ | ✓ |
| 3 | chromEnd | ✓ | ✓ | ✓ |
| 4 | name | | ✓ | ✓ |
| 5 | score (0-1000) | | ✓ | ✓ |
| 6 | strand (+, -, .) | | ✓ | ✓ |
| 7 | thickStart (CDS) | | | ✓ |
| 8 | thickEnd (CDS) | | | ✓ |
| 9 | itemRgb (颜色) | | | ✓ |
| 10 | blockCount | | | ✓ |
| 11 | blockSizes | | | ✓ |
| 12 | blockStarts | | | ✓ |

**BED 变体**:
- **BED3**: chrom, start, end (最小区域)
- **BED6**: + name, score, strand
- **BED6+4 (narrowPeak)**: + signalValue, pValue, qValue, peak
- **BED12**: 含外显子区块的完整基因模型

**常用工具**: bedtools (intersect/merge/closest/coverage), BEDOPS

---

### 7. narrowPeak (ENCODE 峰格式)

**用途**: ChIP-seq/ATAC-seq/DNase-seq 窄峰（转录因子结合、染色质可及性）

**扩展名**: `.narrowPeak`

**结构**: BED6+4 = 10 列 Tab 分隔

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chrom | 染色体 |
| 2 | chromStart | 0-based 起始 |
| 3 | chromEnd | 终止 |
| 4 | name | 峰名称 (`.` 无名称) |
| 5 | score | 0-1000 显示分数 |
| 6 | strand | `.`（无链方向） |
| 7 | signalValue | 富集信号强度 (fold enrichment) |
| 8 | pValue | -log₁₀(p-value), `-1` 无值 |
| 9 | qValue | -log₁₀(q-value/FDR), `-1` 无值 |
| 10 | peak | 0-based 峰顶点相对 chromStart 偏移 |

**narrowPeak vs broadPeak**:

| 特征 | narrowPeak | broadPeak |
|------|-----------|-----------|
| 适用场景 | TF ChIP-seq, ATAC-seq | 组蛋白修饰 (H3K27me3, H3K9me3) |
| 检测工具 | MACS2, SPP, Genrich | MACS2 --broad, SICER |
| 第 10 列 | 峰顶点偏移 (>0) | -1 (无单一点) |
| 典型宽度 | 100-500 bp | 数 kb ~ 数 Mb |

---

### 8. broadPeak (ENCODE Wide Peak Format)

**用途**: ChIP-seq 组蛋白修饰宽峰 (H3K27me3, H3K9me3 等域状信号)

**扩展名**: `.broadPeak`

**结构**: 同 narrowPeak (BED6+4, 10 列), 但第 10 列为 `-1` (无单一峰顶点)

**与 narrowPeak 的区别**: 见上表 (7. narrowPeak)

---

### 9. ChromHMM 染色质状态 BED4

**用途**: ChromHMM 染色质状态分割模型输出，将基因组划分为离散功能状态

**扩展名**: `.bed`, `.bed.gz`

**结构**: BED4 变体 — `chrom`, `chromStart` (0-based), `chromEnd`, `state`

```
chr1  10000  10600  1_TssA
chr1  10600  11600  2_TssAFlnk
chr1  11600  16200  3_TxFlnk
```

**Roadmap Epigenomics 15 态编码**:

| 编号 | 缩写 | 全称 | 功能 |
|------|------|------|------|
| 1 | TssA | Active TSS | 活跃转录起始位点 |
| 2 | TssAFlnk | Flanking Active TSS | 活跃 TSS 侧翼 |
| 3 | TxFlnk | Transcr at gene 5' and 3' | 基因 5'/3' 端转录 |
| 4 | Tx | Strong transcription | 强转录 |
| 5 | TxWk | Weak transcription | 弱转录 |
| 6 | EnhG | Genic enhancer | 基因区增强子 |
| 7 | Enh | Enhancer | 增强子 |
| 8 | ZNF/Rpts | ZNF genes & repeats | 锌指基因/重复 |
| 9 | Het | Heterochromatin | 异染色质 |
| 10 | TssBiv | Bivalent/Poised TSS | 二价/预备态 TSS |
| 11 | BivFlnk | Flanking Bivalent TSS/Enh | 二价侧翼 |
| 12 | EnhBiv | Bivalent Enhancer | 二价增强子 |
| 13 | ReprPC | Repressed PolyComb | PolyComb 抑制 |
| 14 | ReprPCWk | Weak Repressed PolyComb | 弱 PolyComb 抑制 |
| 15 | Quies | Quiescent/Low | 静止/低信号 |

**常用工具**: ChromHMM (Java), chromstaR (R), genomation (R), Segway

---

### 10. CpG 岛 BED

**用途**: CpG 岛基因组区间注释 (DNA 甲基化分析参考)

**扩展名**: `.bed`

**来源**: UCSC Genome Browser (cpgIslandExt table), Ensembl Regulation

**结构** (BED6):
```
chr1  100000  102500  CpG_Island_1  850  +
chr1  250000  252000  CpG_Island_2  920  +
```

---

### 11. GFF3 (Generic Feature Format v3)

**用途**: 基因组特征注释标准格式 (基因/外显子/CDS/调控元件)

**扩展名**: `.gff3`, `.gff`

**坐标系**: **1-based, fully closed** `[start, end]`

**9 列 Tab 分隔**:

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | seqid | 染色体/contig ID |
| 2 | source | 注释来源 (HAVANA, Maker, Prodigal) |
| 3 | type | 特征类型 (gene, mRNA, exon, CDS, UTR) |
| 4 | start | 1-based 起始 |
| 5 | end | 1-based 终止 |
| 6 | score | 置信分数 (`.` 空) |
| 7 | strand | +, -, . |
| 8 | phase | 阅读框 (0, 1, 2, `.`) |
| 9 | attributes | `tag=value;tag=value` (ID, Parent, Name) |

**关键 attribute tags**:
- `ID=` 特征唯一标识
- `Parent=` 层级关系 (如 exon 的 Parent 为 mRNA)
- `Name=` 显示名称
- `product=` 蛋白产物名称 (微生物基因组)

---

### 12. GTF (Gene Transfer Format)

**用途**: 基因/转录本注释 (ENSEMBL/GENCODE 标准)

**扩展名**: `.gtf`

**坐标系**: **1-based, fully closed** `[start, end]`

**与 GFF3 的关键区别**: attributes 含 `gene_id` 和 `transcript_id` 必填字段

```
chr1  HAVANA  gene  11869  14409  .  +  .  gene_id "ENSG00000290825"; gene_type "lncRNA";
chr1  HAVANA  exon  11869  12227  .  +  .  gene_id "ENSG00000290825"; transcript_id "ENST00000456328";
```

---

## 五、变异数据格式

### 13. VCF (Variant Call Format)

**用途**: 存储遗传变异 (SNP, Indel, CNV, SV)

**扩展名**: `.vcf`, `.vcf.gz`, `.bcf`

**坐标系**: **1-based**

**结构**:
1. 元信息头部 (以 `##` 开头): `##fileformat=VCFv4.3`, `##INFO`, `##FORMAT`, `##contig`
2. 列标题行 (以 `#CHROM` 开头，单 `#`)
3. 数据行: Tab 分隔

**固定列 (8 + N 样本)**:

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | CHROM | 染色体 (1-22, X, Y, MT) |
| 2 | POS | 1-based 变异位置 |
| 3 | ID | dbSNP rsID 或 `.` |
| 4 | REF | 参考等位基因碱基 |
| 5 | ALT | 替代等位基因 (多个用 `,` 分隔) |
| 6 | QUAL | Phred 质量分数 |
| 7 | FILTER | PASS 或过滤原因 |
| 8 | INFO | `key=value` 对 (`;` 分隔) |
| 9 | FORMAT | 样本字段定义 (`:` 分隔) |
| 10+ | Sample_N | 各样本基因型值 |

**INFO 常用字段**:
- `AC`: Allele Count
- `AF`: Allele Frequency
- `AN`: Total Allele Number
- `DP`: 测序深度
- `EAS_AF`, `EUR_AF`, `AFR_AF`, `AMR_AF`, `SAS_AF`: 各人群频率

**FORMAT 常用字段**:
- `GT`: 基因型 (0/0, 0/1, 1/1, ./.)
- `AD`: 等位基因深度
- `DP`: 深度
- `GQ`: 基因型质量
- `PL`: Phred 比例似然值

**索引**: `.tbi` (tabix), `.csi`

**常用工具**: bcftools, GATK, VCFtools, PLINK, SnpEff/ANNOVAR/VEP

---

## 六、定量信号格式

### 14. bigWig

**用途**: 基因组连续定量信号 (覆盖度、保守分数) 的二进制索引格式

**扩展名**: `.bw`, `.bigWig`

**坐标系**: **1-based** (继承自 wiggle)

**特点**: 二进制索引支持远程范围查询；比 bedGraph 小得多；不可直接文本编辑

**常用工具**: bedGraphToBigWig, pyBigWig (Python), rtracklayer::import.bw (R), deepTools (computeMatrix/plotProfile)

---

### 15. bedGraph

**用途**: 基因组连续信号的文本格式

**扩展名**: `.bedGraph`, `.bg`

**坐标系**: **0-based** `[start, end)`

**结构**:
```
track type=bedGraph name="track_label" description="..." visibility=full
chr1  10000  10100  15.42
chr1  10100  10200  18.73
```

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chrom | 染色体 |
| 2 | chromStart | 0-based 起始 |
| 3 | chromEnd | 终止 |
| 4 | value | 信号值 |

**常用工具**: bedtools genomecov, deepTools bamCoverage, bedGraphToBigWig

---

## 七、基因型数据格式 (PLINK)

### 16. PLINK 二进制格式 (bed/bim/fam)

**用途**: GWAS 基因型数据标准存储

| 文件 | 描述 |
|------|------|
| `.bed` | 二进制基因型矩阵 (SNP-major 或 individual-major) |
| `.bim` | 扩展变异信息 (chr, rsID, 遗传距离, bp, A1, A2) |
| `.fam` | 家系/样本信息 (FID, IID, 父, 母, 性别, 表型) |

**BIM 文件列**:

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chromosome | 染色体编号 |
| 2 | snp_id | SNP rs ID |
| 3 | genetic_dist | 遗传距离 (cM) |
| 4 | bp_position | 物理位置 (bp) |
| 5 | allele1 | 等位基因 1 (通常为 minor) |
| 6 | allele2 | 等位基因 2 (通常为 major) |

**FAM 文件列**:

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | family_id | 家系 ID |
| 2 | individual_id | 个体 ID |
| 3 | paternal_id | 父亲 ID (0=未知) |
| 4 | maternal_id | 母亲 ID |
| 5 | sex | 1=男, 2=女, 0=未知 |
| 6 | phenotype | 1=对照, 2=病例, -9/0=缺失 |

### 17. PLINK 文本格式 (ped/map)

**PED**: 前 6 列同 FAM，之后每 2 列代表一个 SNP 的两个等位基因

**MAP**: chr, snp_id, genetic_dist, bp_position（无表头）

**常用工具**: PLINK 1.9/2.0, GCTA, KING, snpStats (R)

---

## 八、转录组学专属格式

### 18. RNA-seq Raw Count Matrix

**结构** (Tab 分隔，行=基因，列=样本):
```
gene_id	sample_01_ctrl	sample_02_ctrl	sample_03_trt	sample_04_trt
ENSG00000000003	5231	5103	3987	3756
ENSG00000000005	12	15	6	7
```

**规则**:
- 第 1 列为基因标识符 (gene_id / gene symbol)
- 后续列为各样本的原始整数计数
- **严禁**使用 FPKM/RPKM/TPM 作为 DESeq2/edgeR 输入

### 19. 标准化表达矩阵 (FPKM / RPKM / TPM)

| 指标 | 归一化对象 | 单位 | 跨样本比较 |
|------|-----------|------|-----------|
| **RPKM** | 基因长度 + 文库大小 | 单端 reads | △ |
| **FPKM** | 基因长度 + 文库大小 | 双端 fragments | △ |
| **TPM** | 基因长度 + 文库大小 | 转录本 | ✓ (最佳) |
| **CPM** | 文库大小 | reads | △ (不考虑基因长度) |

### 20. GEO Series Matrix

**结构**: 两段式 — `!Series_*` 元数据 + `ID_REF` 数据矩阵

```
!Series_title	"Study title"
!Sample_title	!Sample_geo_accession	!Sample_treatment
"sample1"	GSM123456	"control"

ID_REF	GSM123456	GSM123457
probe_1	42.56	41.23
```

### 21. GCT v1.2 (Gene Cluster Text)

**用途**: 基因表达矩阵 (GTEx, Broad Institute)

**扩展名**: `.gct`, `.gct.gz`

**结构**:
```
#1.2
21797	78
Name	Description	Sample_01	Sample_02	...
TSPAN6	na	5231	5103	...
```

- 第 1 行: `#1.2` 版本标识
- 第 2 行: `基因数\t样本数` 维度行
- 第 3 行: `Name\tDescription\t<样本ID列表>` 表头
- 后续行: `基因ID\tna\t<表达值列表>`

**解析注意**: 需跳过前 2 行元数据行 (`#1.2` + 维度行)

---

## 九、蛋白组学专属格式

### 22. MaxQuant proteinGroups.txt

**用途**: MaxQuant 蛋白鉴定与定量核心输出

**扩展名**: `.txt`

**关键列**:

| 列名 | 说明 |
|------|------|
| `Protein IDs` | 蛋白组中所有蛋白质 ID (`;` 分隔) |
| `Majority protein IDs` | 主要蛋白质 ID |
| `Peptide counts (all)` | 总肽段数 |
| `Razor + unique peptides` | 用于定量的肽段 |
| `Sequence coverage [%]` | 序列覆盖度 |
| `Q-value` | 鉴定 FDR (0=最高可靠度) |
| `Score` | Andromeda 得分 |
| `LFQ intensity [sample]` | 各样本 LFQ 强度 |
| `iBAQ` | 基于强度的绝对定量 |
| `Reverse` | `+` 为反库命中（需过滤） |
| `Potential contaminant` | `+` 为可能污染 |
| `Only identified by site` | `+` 为仅修饰位点鉴定 |

**预处理流程**:
1. 过滤 `Reverse == +`
2. 过滤 `Potential contaminant == +`
3. 过滤 `Only identified by site == +`
4. LFQ intensity → log2 转换
5. 缺失值过滤/插补 (至少 50-70% 有效值)

### 23. 蛋白质表达矩阵

**结构**:
```
Protein_ID,Gene,Description,LFQ_Tumor_01,...,LFQ_Normal_03
P00568,AK1,Adenylate kinase 1,25.34,...,22.45
```

**定量方法**:
- **LFQ** (Label-Free): 基于 MS1 峰面积, 20-40% 缺失值
- **TMT** (Tandem Mass Tag): 等重标记, 16/18 plex, <5% 缺失值
- **SILAC**: 代谢标记, H/L ratio
- **DIA/SWATH**: 数据非依赖采集, 碎片离子强度

### 24. mzML

**用途**: 质谱原始数据开放标准格式 (HUPO-PSI)

**扩展名**: `.mzML`

**替代**: `.mzXML` (旧版, 逐步淘汰)

---

### 25. mzTab (HUPO-PSI Quantitative Results Exchange Format)

**用途**: HUPO-PSI 定义的跨组学质谱定量结果交换格式，用于报告蛋白组学和代谢组学定量结果（mzTab-M 为代谢组学变体）

**扩展名**: `.mzTab`

**结构**: Tab 分隔文本，由多个分段组成，每段以大写标识符开头：

```
MTD	mzTab-version	1.0.0
MTD	mzTab-mode	Summary
MTD	mzTab-type	Quantification
MTD	description	Mouse liver lipidomics LC-MS negative mode

SMH	identifier	unit_id	smallmolecule_abundance_sub[1]	...
SML	SMPL001	metabolite_1	3.45E+06	...
```

**核心分段**:

| 分段 | 标识符 | 说明 |
|------|--------|------|
| **MTD** (Metadata) | `MTD` | 文件级元数据：版本、模式、描述 |
| **PRH** (Protein Header) | `PRH` | 蛋白质级列标题 |
| **PRT** (Protein) | `PRT` | 蛋白质定量数据行 |
| **PEH** (Peptide Header) | `PEH` | 肽段级列标题 |
| **PEP** (Peptide) | `PEP` | 肽段定量数据行 |
| **SMH** (Small Molecule Header) | `SMH` | 代谢物级列标题 (mzTab-M) |
| **SML** (Small Molecule) | `SML` | 代谢物定量数据行 (mzTab-M) |

**关键 MTD 行**:
```
MTD	mzTab-version	1.0.0
MTD	mzTab-mode	Summary | Complete
MTD	mzTab-type	Quantification | Identification
MTD	mzTab-ID	project_unique_id
MTD	ms_run[1]-format	[MS, MS:1000584]
```

**常用工具**: jmzTab (Java 验证), MSnbase/Perseus (R), pyteomics/pymzTab (Python)

---

### 26. Protein Atlas 注释表 (Human Protein Atlas Annotation)

**用途**: 以基因为中心的综合注释表，包含组织分布、亚细胞定位、抗体可靠性、蛋白分类、病理预后等 119 列多维注释信息。**非定量表达矩阵**。

**扩展名**: `.tsv`, `.tsv.zip`

**结构**:
```
Gene	Gene synonym	RNA tissue category	Subcellular location	Pathology prognostic
TSPAN6	ENSG00000000003	Expressed in all	Nucleoplasm	Not prognostic
TNMD	ENSG00000000005	Tissue enriched	Plasma membrane	Not prognostic
```

**关键注释类别**:

| 类别 | 示例列名 | 说明 |
|------|---------|------|
| **基因标识** | `Gene`, `Gene synonym`, `Ensembl`, `Gene description` | 基因基本信息 |
| **RNA 组织表达** | `RNA tissue category`, `RNA TS TPM` | 各组织 RNA 表达水平与分类 |
| **蛋白组织表达** | `Protein tissue category`, `Protein tissue distribution` | IHC 定性组织分布 |
| **亚细胞定位** | `Subcellular location`, `Subcellular main location` | IF 验证的亚细胞定位 |
| **抗体可靠性** | `Reliability (IH)`, `Reliability (IF)` | 抗体质量评分 |
| **蛋白分类** | `Protein class`, `Predicted membrane proteins` | 功能分类 |
| **病理预后** | `Pathology prognostic`, `Cancer prognostic details` | 肿瘤预后关联 |

**与 CPTAC 表达矩阵的关键区别**:

| 特性 | CPTAC 表达矩阵 | Protein Atlas 注释表 |
|------|---------------|---------------------|
| 数据类型 | 定量 (log2 TMT) | 定性与分类 |
| 行 | 蛋白质/基因 × 样本 | 基因 × 注释列 |
| 值 | 浮点数值 | 字符串/类别 |
| 用途 | 差异表达, 统计建模 | 基因筛选, 注释, 优先级排序 |

**常用工具**: R (readr::read_tsv), Python (pandas.read_csv), proteinatlas.org 在线查询

---

## 十、代谢组学专属格式

### 27. 代谢物峰矩阵

**结构**:
```
Metabolite_ID,Metabolite_Name,HMDB_ID,m_z,RT_min,Ion_Mode,QC_01,...,Control_04
M001,Glucose,HMDB0000122,179.056,1.23,[M-H]-,5.23E+07,...,4.89E+07
```

**关键注释列**:
- `HMDB_ID`: HMDB 数据库标识符
- `m_z`: 质荷比
- `RT_min`: 保留时间 (分钟)
- `Ion_Mode`: 离子模式 (Positive/Negative)
- `MSI_Level`: 鉴定水平 (1-4)

### 28. 代谢物鉴定水平 (MSI)

| Level | 标准 |
|-------|------|
| **1** | 与标准品 RT + MS/MS 匹配确认 |
| **2** | 与数据库 MS/MS 谱图匹配 |
| **3** | 推定性鉴定 (精确质量 + 同位素分布) |
| **4** | 未知化合物 (仅 m/z + RT) |

### 29. MAF (Metabolite Assignment File)

**用途**: MetaboLights 标准提交格式

**扩展名**: `.maf.tsv`

---

### 30. XLSX 多 Sheet 格式

**用途**: 部分代谢组学数据集 (如 MTBLS3800) 提供 Excel 工作簿，包含多个 sheet，每个 sheet 存储不同类别的数据

**扩展名**: `.xlsx`

**常见 Sheet 结构**:

| Sheet 名称 | 内容 |
|-----------|------|
| `Data` | 主要代谢物定量矩阵 |
| `Metadata` | 样本信息 (分组、临床变量) |
| `Pathway_Enrichment` | 通路富集分析结果 |
| `QC` | 质量控制指标 |
| `Legend` | 列名/缩写的完整解释 |
| `Readme` | 数据集描述与引用 |

**常用工具**: Python (openpyxl, pandas.read_excel), R (readxl, openxlsx)

**注意**: mzTab-M (代谢组学 mzTab 变体) 详见 [蛋白组学专属格式 — mzTab](#mztab-hupo-psi-quantitative-results-exchange-format)

---

## 十一、微生物组学专属格式

### 31. QIIME Classic OTU Table

**结构**:
```
#OTU ID	Sample_01	Sample_02	taxonomy
OTU_1	125	89	k__Bacteria;p__Firmicutes;c__Clostridia;...
```

- 第 1 列: OTU 唯一 ID
- 中间列: 各样本 OTU 计数
- 最后一列: Greengenes 标准分类学字符串 (`k__;p__;c__;o__;f__;g__;s__`)

### 32. BIOM (Biological Observation Matrix)

**用途**: 微生物组学标准 OTU 表格式

**扩展名**: `.biom` (JSON v1), `.h5` (HDF5 v2)

**核心字段**: `rows` (OTU), `columns` (样本), `matrix_type` (dense/sparse), `data`

### 33. Newick 树

**用途**: 系统发育树 (UniFrac 必需)

**扩展名**: `.tre`, `.newick`, `.nwk`

**格式**: `((OTU_1:0.001,OTU_2:0.002):0.85,OTU_3:0.01);`

**规则**: 叶子节点 `ID:length`, 内部节点 `(children)support:length`, 以 `;` 结束

---

## 十二、临床与生物统计格式

### 34. 生存分析数据

**结构**:
```
Patient_ID,Treatment,Age,Sex,Stage,Time_Months,Event,Biomarker
P001,Standard,65,M,III,45.2,1,12.34
P003,Standard,58,M,II,60.0,0,15.23
```

**关键列**:
- `Time_Months`: 观察时间 (>0)
- `Event`: 1=事件发生, 0=删失
- 协变量: Age, Sex, Stage, Treatment

**删失类型**:
- 右删失: 研究结束时事件尚未发生 (最常见)
- 左删失: 事件在研究开始前发生
- 区间删失: 仅知事件发生在某区间内

### 35. CDISC ADaM

**用途**: 临床试验统计分析标准数据集

**ADSL** (受试者级别):
```
USUBJID,ARM,SAFFL,ITTFL,AGE,SEX,RACE,TRTSDT
SITE001-001,Xanomeline_High,Y,Y,76,M,WHITE,2014-01-02
```

**ADAE** (不良事件):
```
USUBJID,AESEQ,AEDECOD,AEBODSYS,AESEV,AESER,AEREL,AEOUT
```

**ADLBC** (实验室, 纵向长格式):
```
USUBJID,VISITNUM,VISIT,LBTESTCD,LBORRES,LBORRESU,LBNRIND
```

### 36. 流行病学研究数据

**变量类型**:

| 类型 | 示例 | 统计方法 |
|------|------|---------|
| **连续** | Age, BMI, SBP | t-test, ANOVA, 线性回归 |
| **二分类** | Sex (M/F), DM (Yes/No) | Chi-square, logistic 回归 |
| **有序分类** | Education level | Kruskal-Wallis, 序数回归 |
| **名义** | Smoking_Status | Chi-square, 多项 logistic |
| **时间** | Follow-up years | 生存分析 |
| **计数** | Visit_Count | Poisson/负二项回归 |

### 37. 纵向/重复测量数据 (长格式)

**结构**:
```
Subject_ID,Timepoint,Week,Treatment,Weight_kg,SBP_mmHg,QoL_Score
S0001,Baseline,0,Drug_A,85.2,142,52
S0001,Week_4,4,Drug_A,83.5,138,61
S0001,Week_24,24,Drug_A,79.8,126,82
```

**宽格式 vs 长格式**:
| 格式 | 描述 | 适用 |
|------|------|------|
| Wide | 每个时间点一列 | 差量计算, 相关矩阵 |
| Long | 每个观测一行 | 混合效应模型, ggplot2 |

### 38. 病例-对照研究数据

| 效应量 | 适用设计 | 计算 |
|--------|---------|------|
| **OR** (Odds Ratio) | 病例-对照, 横断面 | logistic 回归 exp(β) |
| **RR** (Risk Ratio) | 队列研究 | log-binomial/Poisson |
| **HR** (Hazard Ratio) | 队列, RCT | Cox 回归 |

---

## 十三、多组学整合格式

### 39. 多组学样本映射表 (路由表)

**结构**:
```
Sample_ID,Subtype,mRNA_Avail,miRNA_Avail,Protein_Avail,Methyl_Avail,Mutation_Avail
TCGA-A1-A0SB,Basal,Yes,Yes,Yes,Yes,Yes
TCGA-A2-A0T2,Her2,Yes,Yes,No,Yes,Yes
```

**用途**: 标记每组学层的数据可用性，确定最大可整合样本集

### 40. 组学数据矩阵 (对齐格式)

各组学层需满足: **列名 (样本 ID) 完全一致且顺序相同**

```
# mRNA                           # miRNA                      # Protein
Gene TCGA-A1 TCGA-A2             miRNA TCGA-A1 TCGA-A2        Protein TCGA-A1 TCGA-A2
ESR1 3.45   10.67                miR-21 12.34 9.56            ESR1   2.34   9.56
ERBB2 9.87  5.89                 miR-200c 5.67 8.78           ERBB2  8.67   5.12
```

### 41. 样本元数据 (标准格式)

**结构**: 每行一个样本，列=变量/注释
```
Sample_ID,Group,Condition,Cell_Type,Sex,Age,Treatment
Sample_01,Control,Mock,A549,M,45,untreated
Sample_02,Case,SARS-CoV-2,A549,F,52,infected
```

### 42. 药物不良事件数据 (FAERS 格式)

**结构**:
```
safetyreportid,receivedate,patient_drug_medicinalproduct,patient_drug_indication,reaction_meddrapt,serious
12345678,2020-01-15,Drug_X,Hypertension,Nausea,1
```

---

### 43. Python Pickle 格式 (.pkl)

**用途**: Python 对象序列化，在多组学分析中常用于存储预训练模型、预处理后的特征矩阵或分割好的训练/测试集

**扩展名**: `.pkl`, `.pickle`

**特点**:
- 存储任意 Python 对象 (DataFrame, dict, model 等)
- 二进制格式，不可直接文本编辑
- **版本敏感**: 不同 pickle protocol 版本间不完全兼容 (protocol 0-5)
- **安全警告**: 仅从可信来源加载 pickle 文件（可能包含任意代码执行）

**读写**:
```python
import pickle
with open('data.pkl', 'wb') as f:
    pickle.dump(obj, f, protocol=4)
with open('data.pkl', 'rb') as f:
    obj = pickle.load(f)

# pandas DataFrame
df.to_pickle('data.pkl')
df = pd.read_pickle('data.pkl')
```

**常见替代格式**:

| 替代 | 优势 | 劣势 |
|------|------|------|
| **Parquet (.parquet)** | 跨语言, 列存压缩 | 不支持自定义 Python 对象 |
| **Feather (.feather)** | R/Python 互操作 | 仅支持 DataFrame |
| **HDF5 (.h5)** | 大规模, 分块读写 | 依赖较复杂 |
| **JSON (.json)** | 人类可读 | 体积大, 不支持二进制 |

---

### 44. R 数据格式 (.rda / .rds / .RData)

**用途**: R 语言二进制数据存储，用于保存 R 对象（向量、矩阵、数据框、列表、模型对象等）。在多组学分析中广泛使用（如 mixOmics breast.TCGA 训练/测试集）

**扩展名**: `.rda` (多对象), `.rds` (单对象), `.RData` (工作区)

**特点**:
- 保留完整 R 对象结构 (S3/S4 类、属性、因子水平等)
- 二进制压缩格式
- **版本敏感**: R 3.5+ 使用 serialization format 3 (默认)
- 跨平台兼容 (Windows/Mac/Linux)

**读写**:
```r
# 保存/读取多个对象 (.rda)
save(obj1, obj2, obj3, file = "data.rda")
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

---

## 十四、单细胞转录组学格式

### 45. Cell Ranger MEX (Matrix Market Exchange)

**用途**: 10x Genomics Cell Ranger scRNA-seq 管线标准输出，由三个文件组成的稀疏表达矩阵

**扩展名**: `.mtx.gz` + `barcodes.tsv.gz` + `features.tsv.gz`

**文件结构**:

```
filtered_feature_bc_matrix/
├── matrix.mtx.gz        # 稀疏矩阵 (Matrix Market 格式)
├── barcodes.tsv.gz      # 细胞条形码
└── features.tsv.gz      # 基因特征
```

**matrix.mtx.gz 格式**:
```
%%MatrixMarket matrix coordinate integer general
%
36601 5652 46638072
1 1 1
1 2 5
2 1 3
```

- 第 3 行: `基因数 细胞数 非零条目数`
- 后续行: `基因索引 细胞索引 UMI计数` (1-based)

**features.tsv.gz**: `feature_id`, `feature_name`, `feature_type` (Gene Expression / Antibody Capture)

**读取**:
```r
library(Seurat)
counts <- Read10X("filtered_feature_bc_matrix/")
```
```python
import scanpy as sc
adata = sc.read_10x_mtx("filtered_feature_bc_matrix/")
```

---

### 46. h5ad (AnnData)

**用途**: Python scanpy 生态系统的核心数据容器，单细胞和空间转录组学的主流交换格式

**扩展名**: `.h5ad`

**数据结构**: AnnData 围绕 `X` (表达矩阵) 组织四维注释:
- `.X` — 主表达矩阵 (cells × genes, 稀疏 CSR/CSC)
- `.obs` — 细胞注释 DataFrame (cell_type, n_genes, leiden)
- `.var` — 基因注释 DataFrame (highly_variable, n_cells)
- `.obsm` — 多维细胞嵌入 (PCA, UMAP, spatial coordinates)
- `.obsp` — 细胞-细胞成对关系 (邻接图)
- `.uns` — 非结构化注释 (颜色, 分类)
- `.layers` — 额外表达矩阵 (counts, normalized)
- `.raw` — 原始未处理数据

**读写**:
```python
import scanpy as sc
adata = sc.read_h5ad("dataset.h5ad")
adata.write_h5ad("processed.h5ad")
```

**跨平台转换**: SeuratDisk (h5ad ↔ Seurat), zellkonverter (h5ad ↔ SCE)

---

### 47. Seurat Object (.rds)

**用途**: R Seurat 工具包的单细胞数据对象，v5 支持多模态 (RNA + ATAC + ADT)

**扩展名**: `.rds`

**Seurat v5 结构**:
- `assays` — 表达数据层 (RNA, SCT, ATAC)
  - `counts`, `data`, `scale.data` 三层
- `meta.data` — 细胞元数据
- `reductions` — 降维结果 (PCA, UMAP, t-SNE)
- `graphs` — 细胞邻接图 (KNN, SNN)
- `images` — 空间图像 (Visium)
- `commands` — 命令日志

**读取**: `seurat_obj <- readRDS("seurat_object.rds")`

---

### 48. Loom (.loom)

**用途**: 基于 HDF5 的单细胞大数据格式，支持分块增量读取，适合百万级细胞数据集

**扩展名**: `.loom`

**内部结构**: 行=基因, 列=细胞 (与 AnnData 相反)
- `matrix` — 主表达矩阵 (genes × cells)
- `row_attrs/Gene` — 基因名称
- `col_attrs/CellID` — 细胞 ID
- `layers/` — 可选额外层 (spliced, unspliced)

**读取**: `loompy.connect("dataset.loom")` (Python), `loomR` (R), `sc.read_loom()` (scanpy)

---

## 十五、空间转录组学格式

### 49. 10x Visium Spatial

**用途**: 10x Visium 空间基因表达数据，在 scRNA-seq 基础上增加组织空间坐标和图像

**文件结构**:
```
visium_sample/
├── filtered_feature_bc_matrix/     # 同 scRNA-seq
└── spatial/
    ├── tissue_positions_list.csv   # spot 组织坐标
    ├── scalefactors_json.json      # 坐标缩放因子
    ├── tissue_lowres_image.png     # 低分辨率组织图像
    └── tissue_hires_image.png      # 高分辨率组织图像
```

**tissue_positions_list.csv**:
```
barcode,in_tissue,array_row,array_col,pxl_row_in_fullres,pxl_col_in_fullres
```

**读取**:
```r
library(Seurat)
visium <- Load10X_Spatial("visium_sample/")
```
```python
import scanpy as sc
adata = sc.read_visium("visium_sample/")
# adata.obsm['spatial'] 包含空间坐标
```

---

### 50. Xenium (10x In Situ) / CosMx (NanoString)

**用途**: 亚细胞分辨率的原位空间技术，提供单分子级别的空间定位

**Xenium 关键文件**:

| 文件 | 格式 | 内容 |
|------|------|------|
| `cell_feature_matrix.h5` | HDF5 | 细胞 × 基因 UMI 矩阵 |
| `cells.parquet` | Parquet | 细胞边界 + centroid + area |
| `transcripts.parquet` | Parquet | 单分子转录本 x,y 坐标 + gene + qv |
| `cell_boundaries.parquet` | Parquet | 细胞多边形顶点 |
| `morphology_focus.ome.tif` | OME-TIFF | 形态学图像 |

**CosMx 关键文件**: `fov_count.csv`, `tx_file.csv` (转录本坐标), `cell_metadata.csv`, `exprMat_file.csv`

**读取 (SpatialData)**:
```python
import spatialdata as sd
sdata = sd.read_zarr("xenium_sample/")
```

---

### 51. SpatialExperiment / SpatialData

**SpatialExperiment** (R/Bioconductor): 基于 SingleCellExperiment 扩展，添加 `spatialCoords`, `imgData`
```r
library(SpatialExperiment)
spe <- readVisium("visium_sample/")
spatialCoords(spe)
```

**SpatialData** (Python): 跨平台多模态空间数据框架，统一 Visium/Xenium/CosMx/MERFISH 等
```python
import spatialdata as sd
sdata = sd.read_zarr("spatial_sample.zarr")
sdata.images["H&E"]       # 组织图像
sdata.points["transcripts"] # 转录本点
sdata.tables["table"]     # AnnData 表达表
```

---

## 十六、坐标系速查

**坐标系不一致是生物信息学数据处理中最常见的错误来源。**

| 格式 | 坐标系统 | 区间表示 | 实例 (区间 1-3) |
|------|---------|---------|----------------|
| **BED** | 0-based | `[start, end)` | start=0, end=3 |
| **bedGraph** | 0-based | `[start, end)` | start=0, end=3 |
| **narrowPeak** | 0-based | `[start, end)` | start=0, end=3 |
| **SAM/BAM** | 1-based | `[start, end]` | start=1, end=3 |
| **VCF** | 1-based | 单点 | POS=1 |
| **GTF/GFF3** | 1-based | `[start, end]` | start=1, end=3 |
| **Wiggle** | 1-based | 单点/区间 | start=1 |
| **bigWig** | 1-based | 继承 wiggle | start=1 |

**关键转换规则**:
- BED → GFF: start_BED + 1 = start_GFF (0-based → 1-based)
- VCF → BED: POS_VCF - 1 = start_BED (1-based → 0-based)
- **工具混用时务必检查坐标系统，避免 off-by-one 错误！**

---

## 附录: 常用格式转换命令

```bash
# SAM → BAM
samtools view -Sb input.sam > output.bam
samtools sort output.bam -o output.sorted.bam
samtools index output.sorted.bam

# BED → bigBed
bedToBigBed input.bed chrom.sizes output.bb

# bedGraph → bigWig
bedGraphToBigWig input.bedGraph chrom.sizes output.bw

# VCF 压缩 + 索引
bgzip input.vcf
tabix -p vcf input.vcf.gz

# 经典 OTU 表 → BIOM
biom convert -i otu_table.txt -o otu_table.biom --to-json

# GFF3 → GTF
gffread input.gff3 -T -o output.gtf

# PLINK ped/map → bed/bim/fam
plink --file input --make-bed --out output

# GCT 解析 (R)
gct <- read.table("file.gct", skip=2, header=TRUE, check.names=FALSE)
```

---

## 更新日志

- **2025-06-25**: 初始版本，覆盖 51 种格式，涵盖 10 组学 + 临床生物统计
- **2025-06-25**: 新增单细胞转录组学格式 (Cell Ranger MEX, h5ad/AnnData, Seurat/rds, Loom) + 空间转录组学格式 (Visium, Xenium/CosMx, SpatialExperiment, SpatialData)
