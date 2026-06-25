# 转录组学数据格式说明 (Transcriptomics Data Formats)

## 1. RNA-seq 原始计数矩阵 (Raw Count Matrix)

### 概述
RNA-seq 原始计数矩阵存储每个基因在每个样本中的测序读数（reads/fragments）数量，是差异表达分析的核心输入。

### 文件扩展名
- `.csv`, `.tsv` — 文本表格
- `.rds`, `.Rdata` — R 语言 SummarizedExperiment / DESeqDataSet 对象

### 结构规范

```
gene_id,gene_name,sample_01_ctrl,sample_02_ctrl,sample_03_trt,sample_04_trt
ENSG00000000003,TSPAN6,5231,5103,3987,3756
ENSG00000000005,TNMD,12,15,6,7
ENSG00000000419,DPM1,2890,2754,2645,2534
```

- **行**: 基因/转录本（一个基因一行）
- **列**: 第一列为基因 ID，可选第二列为基因名称，后续列为各样本的原始计数
- **值**: 非负整数（raw counts）
- **注意**: 不可使用标准化后的值（FPKM/RPKM/TPM）输入 DESeq2/edgeR，必须用原始整数计数

### 常用工具
- **差异表达**: DESeq2, edgeR, limma-voom (R)
- **标准化**: TMM (edgeR), RLE/median-of-ratios (DESeq2), quantile normalization
- **Python**: PyDESeq2, pydeseq2, scanpy (single-cell)
- **比对/定量**: STAR, salmon, kallisto, RSEM, featureCounts, HTSeq-count

### 下游分析应用
- 差异表达基因分析（DEG）
- 基因集富集分析（GSEA, ORA）
- WGCNA 共表达网络
- 通路分析（KEGG, GO, Reactome）
- 细胞类型去卷积（CIBERSORTx, EPIC）
- 药物反应预测

### 关键参数
| 参数 | 说明 |
|------|------|
| 测序深度 | 各样本总 reads 数，需在差异分析中归一化 |
| 文库类型 | single-end vs paired-end, stranded vs unstranded |
| 基因模型 | 基因水平 vs 转录本水平 |

---

## 2. 标准化表达矩阵 (FPKM / RPKM / TPM)

### 概述
标准化表达值用于样本间比较、可视化和下游机器学习分析。

### 归一化方法对比

| 方法 | 标准化对象 | 单位 | 特点 |
|------|-----------|------|------|
| **RPKM** | Reads Per Kilobase per Million | 单端 reads | 对基因长度和测序深度双归一 |
| **FPKM** | Fragments Per Kilobase per Million | 双端 fragments | 配对末端测序的等效 RPKM |
| **TPM** | Transcripts Per Million | 转录本 | 样本间总和相等，更适合跨样本比较 |
| **CPM** | Counts Per Million | reads | 仅按文库大小归一，不考虑基因长度 |

### TPM 计算
1. 将每个基因的 counts 除以基因长度 (kb) → RPK
2. 将所有 RPK 求和后归一化为每百万 → TPM

### 结构规范 (与计数矩阵相同格式，值为浮点数)
```
gene_id,gene_name,sample_01_ctrl,sample_02_ctrl,sample_03_trt,sample_04_trt
ENSG00000000003,TSPAN6,42.56,41.23,32.45,30.89
ENSG00000000005,TNMD,0.12,0.14,0.06,0.07
```

### 常用工具
- **标准化**: DESeq2::fpkm(), edgeR::rpkm(), tximport (从 transcript-level 汇总)
- **可视化**: ggplot2, pheatmap, ComplexHeatmap, plotly

---

## 3. GEO Series Matrix 格式

### 概述
GEO (Gene Expression Omnibus) 使用 SOFT 格式存储提交的表达数据。Series Matrix 文件是一种简化的表格格式，包含元数据和表达矩阵。

### 文件扩展名
- `_series_matrix.txt.gz`
- `.soft`, `.soft.gz`

### 结构规范

```
!Series_title	"Title of the experiment"
!Series_geo_accession	"GSE12345"
!Series_summary	"Description of the study"
!Series_type	"Expression profiling by high throughput sequencing"
!Series_platform_id	"GPL11154"
!Series_sample_organism	"Homo sapiens"

!Sample_title	!Sample_geo_accession	!Sample_source_name	!Sample_treatment
"sample1 name"	GSM123456	"tissue type"	"control"
"sample2 name"	GSM123457	"tissue type"	"treated"

# Expression values
ID_REF	GSM123456	GSM123457	GSM123458	GSM123459
probe_1	42.56	41.23	32.45	30.89
probe_2	22.34	21.67	20.89	19.87
```

### 关键元素
- `!Series_*` — 实验级元数据（以 `!` 开头）
- `!Sample_*` — 样本级元数据表
- `ID_REF` — 第一个数据列的标识符列名
- 数据表头为 GEO 样本 ID（GSM 编号）

### 常用工具
- **R**: GEOquery::getGEO(), limma
- **Python**: GEOparse
- **在线**: NCBI GEO 页面直接下载

### 下游分析应用
- 公共数据集挖掘/再利用
- 跨研究 meta 分析
- 新型生物标志物验证

---

## 4. 样本元数据 (Sample Metadata)

### 概述
描述每个样本的实验条件和临床信息，是差异表达分析中实验设计（design formula）的基础。

### 结构规范
```
Sample_ID,Group,Treatment,Cell_Line,Run_Accession,Library_Size,Pct_Aligned
Sample_01,Control,untreated,N052611,SRR1039508,18453210,94.3
```

### 关键列
- `Sample_ID` — 样本唯一标识符
- `Group` — 实验分组（Control / Case）
- `Treatment` — 处理条件
- 其他协变量（Batch, Sex, Age, RIN 等）

### 下游分析应用
- 主成分分析（PCA）着色
- 差异表达模型设计（`~ batch + condition`）
- 批次效应校正（ComBat, RUVseq, sva）
- 质量控制评价

---

## 示例数据来源

- **airway**: Bioconductor 标准 RNA-seq 示例数据集（Himes et al. 2014, PLOS ONE）
- **pasilla**: Bioconductor 果蝇 RNA-seq 示例数据集
- **GEO**: `ncbi.nlm.nih.gov/geo` — 最大的公共转录组数据存储库
- **TCGA/GTEx**: 大规模人类组织转录组数据库
- **Recount3**: 统一重处理的 RNA-seq 数据资源
