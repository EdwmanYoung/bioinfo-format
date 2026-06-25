# 表观遗传学数据格式说明 (Epigenetics Data Formats)

## 1. DNA 甲基化矩阵 (Methylation Beta/Matrix)

### 概述
DNA 甲基化数据通常以矩阵形式存储，行代表 CpG 位点（探针），列代表样本，值代表甲基化水平（Beta 值 0~1 或 M 值）。

### 文件扩展名
- `.csv`, `.tsv` — 甲基化矩阵
- `.idat` — Illumina 原始信号强度文件（二色荧光，需成对使用：`_Red.idat` + `_Grn.idat`）
- `.Rdata`, `.rds` — R 语言对象

### Beta 值结构规范 (CSV 格式)

```
Sample_ID,Group,Sex,Age,cg00000292,cg00002426,cg00003994,...
Sample_01,Tumor,M,65,0.8234,0.1245,0.5678,...
Sample_02,Tumor,M,72,0.8012,0.1567,0.5234,...
```

- **行**: 每个样本一行
- **列**: 前几列为样本元数据（Sample_ID, Group, Sex, Age），后续列为 CpG 探针
- **值**: Beta 值范围 [0, 1]，0 = 完全未甲基化，1 = 完全甲基化
- **缺失值**: 通常用 `NA` 表示

### 常用平台
| 平台 | CpG 位点数 | 覆盖范围 |
|------|-----------|---------|
| Illumina 450K | ~485,000 | 启动子、基因体、CpG 岛 |
| Illumina EPIC (850K) | ~850,000 | 450K + 增强子区域 |
| Illumina EPIC v2 | ~930,000 | 更广泛的调控区域 |
| WGBS (全基因组) | 数百万~数十亿 | 全基因组 CpG 位点 |
| RRBS (简化代表) | 100万~400万 | CpG 岛富集区域 |

### 常用工具
- **R/Bioconductor**: minfi, ChAMP, RnBeads, missMethyl, DMRcate
- **Python**: methylpy, methylcheck, pycoMeth
- **标准化/预处理**: BMIQ, SWAN, Noob, FunNorm

### 下游分析应用
- 差异甲基化位点/区域分析（DMP/DMR）
- 甲基化与基因表达关联分析
- 表观遗传时钟/年龄预测
- 肿瘤亚型分类
- 表观基因组关联研究（EWAS）
- 拷贝数变异推断（从甲基化阵列）

---

## 2. narrowPeak / broadPeak (ChIP-seq / ATAC-seq 峰文件)

### 概述
narrowPeak 和 broadPeak 都是 BED6+4 格式（10 列），存储 ChIP-seq、ATAC-seq 等实验的富集峰区域。

### 文件扩展名
- `.narrowPeak` — 窄峰（转录因子、ATAC-seq）
- `.broadPeak` — 宽峰（组蛋白修饰）
- `.bed` — 通用区间格式

### 结构规范 (narrowPeak)

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chrom | 染色体名称 |
| 2 | chromStart | 峰起始位置 (0-based) |
| 3 | chromEnd | 峰终止位置 |
| 4 | name | 峰名称（常用 `.`） |
| 5 | score | 分数 0-1000 |
| 6 | strand | 链方向 (`.`, `+`, `-`) |
| 7 | signalValue | 富集信号强度 |
| 8 | pValue | -log10(p-value)，`-1` 为无值 |
| 9 | qValue | -log10(q-value/FDR)，`-1` 为无值 |
| 10 | peak | 峰顶点相对偏移量 (narrowPeak 有效值，broadPeak 为 `-1`) |

### narrowPeak 示例
```
chr14  106873419  106873927  .  1000  .  549.76  -1  4.68  262
chr14  106765063  106765608  .  1000  .  537.08  -1  4.68  241
```

### narrowPeak vs broadPeak 区别
| 特征 | narrowPeak | broadPeak |
|------|-----------|-----------|
| 适用场景 | TF ChIP-seq, ATAC-seq | 组蛋白修饰 (H3K27me3, H3K9me3) |
| 峰形态 | 尖锐、点源 | 宽广、域状 |
| 峰检测工具 | MACS2, SPP | MACS2 --broad, SICER |
| 第10列 | 峰顶点偏移 (>0) | -1 (无单一点) |
| 典型宽度 | 100-500 bp | 数 kb ~ 数 Mb |

### 常用工具
- **峰检测**: MACS2, SICER, HOMER, Genrich (ATAC-seq)
- **操作**: bedtools, BEDOPS
- **注释**: ChIPseeker (R), HOMER annotatePeaks
- **基序分析**: MEME, HOMER findMotifs

### 下游分析应用
- 差异结合分析（DiffBind）
- 靶基因注释
- 转录因子结合基序富集
- 超级增强子鉴定（ROSE）
- 染色质状态分割（ChromHMM, Segway）

---

## 3. bedGraph

### 概述
bedGraph 是存储基因组连续信号的文本格式，常用于 ChIP-seq/ATAC-seq/DNase-seq 的信号覆盖度轨迹。

### 文件扩展名
- `.bedGraph`
- `.bg`

### 结构规范

```
track type=bedGraph name="track_label" description="..." visibility=full color=255,0,0
chr1  10000  10100  15.42
chr1  10100  10200  18.73
```

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | chrom | 染色体 |
| 2 | chromStart | 起始位置 (0-based) |
| 3 | chromEnd | 终止位置 |
| 4 | value | 信号值（覆盖度、RPKM、fold enrichment 等） |

### 常用工具
- **生成**: bedtools genomecov, deepTools bamCoverage
- **可视化**: IGV, UCSC Genome Browser (track line)
- **转换**: bedGraphToBigWig (UCSC 工具)

### 下游分析应用
- 基因组浏览器可视化
- 定量信号比较
- 峰区域信号汇总

---

## 4. bigWig

### 概述
bigWig 是 bedGraph 的二进制压缩索引格式，支持快速随机访问，是 UCSC Genome Browser 使用的标准信号格式。

### 坐标系
**1-based** (继承自 wiggle 格式)

### 文件扩展名
- `.bw`, `.bigWig`, `.bigwig`
- `.bigBed` — 对应 BED 的二进制格式

### 特点
- 二进制索引，支持远程范围查询
- 比 bedGraph 小得多
- 不可直接文本编辑，需用工具转换

### 常用工具
- **转换**: bedGraphToBigWig, wigToBigWig
- **读取**: pyBigWig (Python), rtracklayer::import.bw (R), bigWigToWig

### 下游分析应用
- 基因组浏览器远程加载
- deepTools computeMatrix / plotProfile
- 信号 meta-gene 分析

---

## 5. CpG 岛 BED 文件

### 概述
CpG 岛是基因组中 CpG 二核苷酸密度较高的区域，通常与基因启动子相关，是 DNA 甲基化分析的重要注释。

### BED 格式示例
```
chr1  100000  102500  CpG_Island_1  850  +
chr1  250000  252000  CpG_Island_2  920  +
```

### 常见来源
- UCSC Genome Browser (Table: cpgIslandExt)
- Illumina 芯片 manifest 文件
- Ensembl Regulation

---

## 6. ChromHMM 染色质状态 BED 文件

### 概述
ChromHMM 是染色体状态分割模型，基于多种组蛋白修饰 ChIP-seq 数据将基因组划分为不同的功能状态。Roadmap Epigenomics 项目使用 ChromHMM 15 态或 18 态模型对 127 种人类参考表观基因组进行了系统注释。

### 文件格式
BED4 变体：`chrom`, `chromStart`, `chromEnd`, `state`

### 文件扩展名
- `.bed`, `.bed.gz`

### Roadmap 15 态编码

| 编号 | 状态缩写 | 全称 | 功能描述 |
|------|---------|------|---------|
| 1 | TssA | Active TSS | 活跃转录起始位点 |
| 2 | TssAFlnk | Flanking Active TSS | 活跃 TSS 侧翼区域 |
| 3 | TxFlnk | Transcr at gene 5' and 3' | 基因 5'/3' 端转录区 |
| 4 | Tx | Strong transcription | 强转录 |
| 5 | TxWk | Weak transcription | 弱转录 |
| 6 | EnhG | Genic enhancer | 基因区增强子 |
| 7 | Enh | Enhancer | 增强子 |
| 8 | ZNF/Rpts | ZNF genes & repeats | 锌指基因与重复序列 |
| 9 | Het | Heterochromatin | 异染色质 |
| 10 | TssBiv | Bivalent/Poised TSS | 二价/预备态 TSS |
| 11 | BivFlnk | Flanking Bivalent TSS/Enh | 二价 TSS/增强子侧翼 |
| 12 | EnhBiv | Bivalent Enhancer | 二价增强子 |
| 13 | ReprPC | Repressed PolyComb | PolyComb 抑制 |
| 14 | ReprPCWk | Weak Repressed PolyComb | 弱 PolyComb 抑制 |
| 15 | Quies | Quiescent/Low | 静止/低信号 |

### BED4 示例
```
chr1  10000  10600  1_TssA
chr1  10600  11600  2_TssAFlnk
chr1  11600  16200  3_TxFlnk
chr1  16200  18800  4_Tx
```

### 常用工具
- **ChromHMM**: Java 工具包 (LearnModel, MakeSegmentation)
- **R/Bioconductor**: chromstaR, SaaRclust, genomation
- **可视化**: UCSC Browser (track line), IGV, WashU Epigenome Browser
- **下游分析**: GenomicRanges (R) 做状态富集分析、过渡概率矩阵

### 下游分析应用
- 基因组区域功能注释
- 组织/细胞类型特异性状态比较
- 增强子/启动子功能分类
- 调控区域的表观基因组特征描述

---

## 7. GEO Series Matrix 交叉参考

GEO (Gene Expression Omnibus) 的 Series Matrix 格式也广泛用于存储 DNA 甲基化芯片数据（如 Illumina 450K/EPIC/EPICv2）。详细格式定义见:

> **文档**: `docs/formats/03_transcriptomics_formats.md` — "3. GEO Series Matrix 格式"

尽管该格式在转录组学文档中定义，其结构（元数据段 + `ID_REF` 数据矩阵）同样适用于 GEO 提交的表观遗传学数据，仅数据值从表达值变为 Beta 值 (0~1)。

常用 GEO 甲基化数据集: GSE50498、GSE75248、GSE42861、GSE40279 等。

---

## 示例数据来源

- **ENCODE**: `encodeproject.org` — 广泛的 ChIP-seq/ATAC-seq/DNase-seq 数据
- **Roadmap Epigenomics**: `roadmapepigenomics.org` — 多组织组蛋白修饰和甲基化
- **GEO**: `ncbi.nlm.nih.gov/geo` — 公开表观遗传学数据集
- **ARRmData / minfiData**: Bioconductor 示例数据包
