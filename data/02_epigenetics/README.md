# Epigenetics Test Dataset — README

## 目录概览

本目录包含表观遗传学测试数据集，涵盖 BED、narrowPeak、ChromHMM 染色质状态、GEO 甲基化矩阵、CpG 岛注释等格式，来源于 ENCODE、Roadmap Epigenomics、GEO、ChIP-Atlas、UCSC 五个公共数据库。

**文件总数**: 24 | **总大小**: ~441 MB | **项目数**: 5

### 目录结构

```
02_epigenetics/
├── README.md
├── encode_chipseq/                     (2 files — ENCODE ChIP-seq peaks)
├── roadmap_chromhmm/                   (8 files — Roadmap Epigenomics ChromHMM)
├── geo_methylation/                    (2 files — GEO Illumina 450K methylation)
├── chipatlas/                          (11 files — ChIP-Atlas peaks + reference lists)
└── ucsc_cpg_islands/                   (1 file — UCSC CpG island annotation)
```

---

## 一、按项目归类

### 项目 1: ENCODE ChIP-seq 峰文件
**文件夹**: `encode_chipseq/`  
**来源**: ENCODE | **根路径**: `https://www.encodeproject.org/`

| 文件 | 大小 | 靶标 | 细胞系 | 峰数 | 格式 |
|------|------|------|--------|------|------|
| `encode_chipseq/CTCF_GM12878.narrowPeak.gz` | 1.0 MB | CTCF | GM12878 | 44,982 | narrowPeak |
| `encode_chipseq/H3K4me3_GM12878_rep1.narrowPeak.gz` | 0.9 MB | H3K4me3 | GM12878 | 74,470 | narrowPeak |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), hg38 |
| **实验** | ENCSR000DZN (CTCF), ENCSR000DTU (H3K4me3) |
| **格式** | narrowPeak (10 列 BED 变体) |
| **染色体集** | CTCF: chr1-22,X 标准染色体; H3K4me3: 含 alt contigs |

---

### 项目 2: Roadmap Epigenomics 染色质状态
**文件夹**: `roadmap_chromhmm/`  
**来源**: Roadmap Epigenomics | **根路径**: `https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/ChmmModels/coreMarks/jointModel/final/`

| 文件 | 大小 | 细胞/组织 | 状态数 | 片段数 |
|------|------|----------|--------|--------|
| `roadmap_chromhmm/roadmap_E001_I3_15state.bed.gz` | 2.7 MB | ESC (I3) | 15 | ~511K |
| `roadmap_chromhmm/roadmap_E003_H1_15state.bed.gz` | 2.4 MB | H1 ESC | 15 | ~511K |
| `roadmap_chromhmm/roadmap_E004_H1_BMP4_mesend_15state.bed.gz` | 1.6 MB | H1 BMP4 中内胚层 | 15 | ~280K |
| `roadmap_chromhmm/roadmap_E037_blood_15state.bed.gz` | 1.5 MB | 血液 (CD4 记忆 T 细胞) | 15 | ~511K |
| `roadmap_chromhmm/roadmap_E066_liver_15state.bed.gz` | 2.7 MB | 肝 | 15 | ~511K |
| `roadmap_chromhmm/roadmap_E071_brain_hippocampus_15state.bed.gz` | 2.6 MB | 脑海马 | 15 | ~511K |
| `roadmap_chromhmm/roadmap_E129_osteoblast_15state.bed.gz` | 2.8 MB | 成骨细胞 (Osteoblast) | 15 | ~511K |

**元数据**:

| 文件 | 大小 | 说明 |
|------|------|------|
| `roadmap_chromhmm/roadmap_metadata.tsv` | 0.02 MB | 127 个表观基因组完整元数据 (EID, 组织, 类型, 年龄, 性别) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), hg19 |
| **模型** | ChromHMM 15-state (core 5-mark joint model) |
| **状态** | TssA, TssAFlnk, TxFlnk, Tx, TxWk, EnhG, Enh, ZNF/Rpts, Het, TssBiv, BivFlnk, EnhBiv, ReprPC, ReprPCWk, Quies |
| **格式** | BED4 (chr, start, end, state), gzip 压缩 |

---

### 项目 3: GEO DNA 甲基化数据集
**文件夹**: `geo_methylation/`  
**来源**: GEO (NCBI) | **根路径**: `https://www.ncbi.nlm.nih.gov/geo/`

| 文件 | 大小 | GEO ID | 平台 | 样本 | 探针数 |
|------|------|--------|------|------|--------|
| `geo_methylation/GSE50498_series_matrix.txt.gz` | 62.4 MB | GSE50498 | Illumina 450K | 48 骨骼肌 (24 年轻/24 年老) | 237,318 (~49%) |
| `geo_methylation/GSE75248_series_matrix.txt.gz` | 43.5 MB | GSE75248 | Illumina 450K | 335 胎盘 | 16,714 (~3.4%) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **格式** | GEO Series Matrix (含平台/样本/探针元数据 + β 值矩阵), gzip 压缩 |
| **GSE50498** | 年龄相关 DNA 甲基化研究, 探针经预过滤 |
| **GSE75248** | 胎盘差异甲基化位点, 仅含统计学显著位点 |

---

### 项目 4: ChIP-Atlas 峰文件与参考列表
**文件夹**: `chipatlas/`  
**来源**: ChIP-Atlas | **根路径**: `https://chip-atlas.org/`

#### 峰文件 (7 BED files)

| 文件 | 大小 | 靶标 | 峰数 |
|------|------|------|------|
| `chipatlas/chipatlas_hg38_CTCF_DRX013180.bed` | 2.9 MB | CTCF | 25,000+ |
| `chipatlas/chipatlas_hg38_CTCF_DRX013190.bed` | 3.5 MB | CTCF | 25,000+ |
| `chipatlas/chipatlas_hg38_CTCF_DRX013200.bed` | 2.0 MB | CTCF | 25,000+ |
| `chipatlas/chipatlas_hg38_TP53_DRX135461.bed` | 0.3 MB | TP53 | 3,600+ |
| `chipatlas/chipatlas_hg38_TP53_DRX135462.bed` | 0.3 MB | TP53 | 3,600+ |
| `chipatlas/chipatlas_hg38_PARK7_peaks.bed` | 0.01 MB | PARK7/DJ-1 | 165 |
| `chipatlas/chipatlas_SRX018625_peaks.bed` | 0.5 MB | — | 6,100+ |

#### 参考列表 (4 TSV files)

| 文件 | 大小 | 内容 |
|------|------|------|
| `chipatlas/chipatlas_experimentList.tsv` | 287.7 MB | 741,497 实验 (9 列标题, tab 分隔) |
| `chipatlas/chipatlas_experimentList_head.tsv` | <0.01 MB | 实验列表表头预览 |
| `chipatlas/chipatlas_antigenList.tsv` | 9.2 MB | 7,567 抗原 × 11 基因组 |
| `chipatlas/chipatlas_celltypeList.tsv` | 9.3 MB | 9,121 细胞类型 × 11 基因组 |

| 属性 | 值 |
|------|------|
| **物种** | Human (hg38), Mouse (mm10), Rat (rn6) 等 11 基因组 |
| **格式** | BED (峰文件), TSV (参考列表) |
| **实验列表** | 已添加 9 列标题行 |

---

### 项目 5: UCSC CpG 岛注释
**文件夹**: `ucsc_cpg_islands/`  
**来源**: UCSC Genome Browser | **根路径**: `https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/`

| 文件 | 大小 | 条目数 | 说明 |
|------|------|--------|------|
| `ucsc_cpg_islands/cpgIslandExt_hg38.bed` | 1.1 MB | 32,038 | CpG 岛基因组坐标 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens), hg38 |
| **格式** | BED6 (chr, start, end, name, length, CpG 密度等) |
| **来源文件** | `cpgIslandExt.txt.gz` (UCSC Table Browser) |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| ENCODE | encode_chipseq | 2 | ~1.8 MB |
| Roadmap Epigenomics | roadmap_chromhmm | 8 | ~18 MB |
| GEO | geo_methylation | 2 | ~106 MB |
| ChIP-Atlas | chipatlas | 11 | ~315 MB |
| UCSC | ucsc_cpg_islands | 1 | ~1.1 MB |

## 三、格式分布

| 格式 | 文件数 | 所在项目 |
|------|--------|---------|
| narrowPeak (10-col BED) | 2 | encode_chipseq |
| BED4 (ChromHMM) | 7 | roadmap_chromhmm |
| BED (ChIP-Atlas peaks) | 7 | chipatlas |
| BED6 (CpG 岛) | 1 | ucsc_cpg_islands |
| GEO Series Matrix | 2 | geo_methylation |
| TSV (metadata/reference) | 5 | roadmap_chromhmm (1), chipatlas (4) |

## 四、研究设计类型

| 设计类型 | 数据集 |
|---------|--------|
| **ChIP-seq 峰参考** | CTCF (ENCODE ×2 + ChIP-Atlas ×3), TP53 (ChIP-Atlas ×2), H3K4me3 (ENCODE ×1), PARK7 (×1), SRX018625 (×1) |
| **染色质状态** | 7 种组织/细胞 ChromHMM 15-state 分割 (ESC, 中内胚层, 血液, 肝, 脑, 成骨) |
| **DNA 甲基化** | GSE50498 (年龄比较, 48 样本), GSE75248 (胎盘差异甲基化, 335 样本) |
| **基因组注释** | CpG 岛 (32,038 条目), ChIP-Atlas 实验元数据参考 (741K 实验) |

## 五、格式说明

| 格式 | 文件示例 | 列说明 |
|------|---------|--------|
| narrowPeak | `encode_chipseq/CTCF_GM12878.narrowPeak.gz` | chr, start, end, name, score, strand, signalValue, pValue, qValue, peak (10 列) |
| ChromHMM BED4 | `roadmap_chromhmm/roadmap_E001_I3_15state.bed.gz` | chr, start, end, state (1-15) |
| ChIP-Atlas BED | `chipatlas/chipatlas_hg38_CTCF_DRX013180.bed` | chr, start, end, name, score, strand, signalValue, pValue, qValue (BED9+) |
| BED6 CpG 岛 | `ucsc_cpg_islands/cpgIslandExt_hg38.bed` | chr, start, end, name, length, cpgNum, gcNum, perCpg, perGc, obsExp |
| GEO Series Matrix | `geo_methylation/GSE50498_series_matrix.txt.gz` | 平台/样本/探针元数据 + β 值矩阵 |

## 六、用于下游分析

### ChIP-seq 分析
- `encode_chipseq/CTCF_GM12878.narrowPeak.gz` + `H3K4me3_*` — 启动子/绝缘子锚定, 增强子-启动子环预测
- `chipatlas/chipatlas_hg38_*.bed` — 不同靶标峰集比较, motif 富集, 基因组注释重叠

### 染色质状态分析
- `roadmap_chromhmm/roadmap_*_15state.bed.gz` — 跨组织染色质状态比较, 功能元件识别
- `roadmap_chromhmm/roadmap_metadata.tsv` — 表观基因组选择参考 (127 个)

### DNA 甲基化分析
- `geo_methylation/GSE50498_series_matrix.txt.gz` — 年龄相关差异甲基化, 450K 预处理流程
- `geo_methylation/GSE75248_series_matrix.txt.gz` — 胎盘差异甲基化位点富集分析

### 基因组注释
- `ucsc_cpg_islands/cpgIslandExt_hg38.bed` — CpG 岛与基因启动子重叠, 甲基化靶标区域
- `chipatlas/chipatlas_experimentList.tsv` — 选择合适 ChIP-seq 实验用于下游分析

## 七、已知限制

- **染色体集不一致**: encode_chipseq 中 CTCF_GM12878 仅用标准染色体 (chr1-22,X); H3K4me3_GM12878 (同一细胞系) 含 alt contigs — ENCODE 不同实验的处理差异
- **PARK7 峰极少**: 仅 165 个峰, 对于 TF ChIP-seq 异常偏低
- **GSE50498 截断**: 仅含 237,318/485,577 探针 (~49%), 为预过滤后数据
- **GSE75248 严重截断**: 仅含 16,714/485,577 探针 (~3.4%), 仅为统计学显著的差异甲基化位点
- **Roadmap 参考基因组**: hg19 (ChIP-Atlas/ENCODE/UCSC 为 hg38), liftOver 需注意
- **chipatlas_experimentList.tsv**: 文件较大 (287.7 MB), 载入需注意内存

## 八、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [ENCODE](https://www.encodeproject.org) | `https://www.encodeproject.org/` | encode_chipseq |
| [Roadmap Epigenomics](https://egg2.wustl.edu/roadmap/) | `https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/` | roadmap_chromhmm |
| [GEO (NCBI)](https://www.ncbi.nlm.nih.gov/geo/) | `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSEXXXXX` | geo_methylation |
| [ChIP-Atlas](https://chip-atlas.org) | `https://chip-atlas.org/peak_browser/` | chipatlas |
| [UCSC Genome Browser](https://genome.ucsc.edu) | `https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/` | ucsc_cpg_islands |

### 各项目完整下载链接

```
# ENCODE ChIP-seq
https://www.encodeproject.org/experiments/ENCSR000DZN/  # CTCF GM12878
https://www.encodeproject.org/experiments/ENCSR000DTU/  # H3K4me3 GM12878

# Roadmap Epigenomics ChromHMM
https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/ChmmModels/coreMarks/jointModel/final/

# GEO DNA 甲基化
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE50498
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE75248

# ChIP-Atlas
https://chip-atlas.org/peak_browser/
https://chip-atlas.org/experiment_list

# UCSC CpG 岛
https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/cpgIslandExt.txt.gz
```

## 九、下载代码 (Download Commands)

以下命令可从原始来源下载数据文件。

### ENCODE ChIP-seq

```bash
mkdir -p encode_chipseq

# CTCF GM12878 narrowPeak (ENCSR000DZN)
curl -L -o "encode_chipseq/CTCF_GM12878.narrowPeak.gz" \
  "https://www.encodeproject.org/files/ENCFF001UTS/@@download/ENCFF001UTS.bed.gz"

# H3K4me3 GM12878 narrowPeak (ENCSR000DTU, replicate 1)
curl -L -o "encode_chipseq/H3K4me3_GM12878_rep1.narrowPeak.gz" \
  "https://www.encodeproject.org/files/ENCFF001UTT/@@download/ENCFF001UTT.bed.gz"
```

### Roadmap Epigenomics ChromHMM

```bash
mkdir -p roadmap_chromhmm

# ChromHMM 15-state segmentations (core 5-mark joint model)
BASE="https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/ChmmModels/coreMarks/jointModel/final"

for eid in E001 E003 E004 E037 E066 E071 E129; do
  curl -L -o "roadmap_chromhmm/${eid}_15_coreMarks_mnemonics.bed.gz" \
    "${BASE}/${eid}_15_coreMarks_mnemonics.bed.gz"
done

# Roadmap 元数据
curl -L -o "roadmap_chromhmm/roadmap_metadata.tsv" \
  "https://docs.google.com/spreadsheets/d/1yikGx4MsO9Ei36b64yOy9Vb6oPC5IBGlFbYEt-N6gOM/export?format=tsv"
```

### GEO DNA 甲基化

```bash
mkdir -p geo_methylation

# GSE50498 — 年龄相关 DNA 甲基化 (Illumina 450K)
curl -L -o "geo_methylation/GSE50498_series_matrix.txt.gz" \
  "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE50nnn/GSE50498/matrix/GSE50498_series_matrix.txt.gz"

# GSE75248 — 胎盘差异甲基化 (Illumina 450K)
curl -L -o "geo_methylation/GSE75248_series_matrix.txt.gz" \
  "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE75nnn/GSE75248/matrix/GSE75248_series_matrix.txt.gz"
```

### ChIP-Atlas 峰文件与参考列表

```bash
mkdir -p chipatlas

# 峰文件需从 ChIP-Atlas 交互式界面下载，无直接 API
# 访问: https://chip-atlas.org/peak_browser/
# 选择靶标 (CTCF/TP53/PARK7) → 选择实验 ID → 下载 BED

# 实验列表 (~287 MB, 需注意下载时间)
curl -L -o "chipatlas/experimentList.tab" \
  "https://dbarchive.biosciencedbc.jp/kyushu-u/hg38/colo/experimentList.tab"

# 抗原列表
curl -L -o "chipatlas/antigenList.tab" \
  "https://dbarchive.biosciencedbc.jp/kyushu-u/hg38/colo/antigenList.tab"

# 细胞类型列表
curl -L -o "chipatlas/celltypeList.tab" \
  "https://dbarchive.biosciencedbc.jp/kyushu-u/hg38/colo/celltypeList.tab"
```

### UCSC CpG 岛

```bash
mkdir -p ucsc_cpg_islands

# UCSC hg38 CpG 岛注释
curl -L -o "ucsc_cpg_islands/cpgIslandExt.txt.gz" \
  "https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/cpgIslandExt.txt.gz"
# gunzip cpgIslandExt.txt.gz
# 转换为 BED: awk '{print $2,$3,$4,$5,$6,$7,$8,$9,$10,$11}' cpgIslandExt.txt > cpgIslandExt_hg38.bed
```

## 十、更新日志

- **2025-06-25**: 数据文件按来源归入 5 个项目文件夹 (encode_chipseq, roadmap_chromhmm, geo_methylation, chipatlas, ucsc_cpg_islands)
- **2025-06-25**: 重命名 roadmap_E129_lung → roadmap_E129_osteoblast_15state.bed.gz (细胞类型修正); 添加 chipatlas_experimentList.tsv 列标题
- **首次创建**: 下载 24 个表观遗传学测试文件
