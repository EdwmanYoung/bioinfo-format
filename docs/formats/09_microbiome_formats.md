# 微生物组学数据格式说明 (Microbiome Data Formats)

## 1. QIIME OTU 表 (Classic Tab-Delimited Format)

### 概述
QIIME (Quantitative Insights Into Microbial Ecology) 经典的 OTU 表格式，以 Tab 分隔文本存储，行=OTU/ASV，列=样本，最后一行包含分类学注释字符串。

### 文件扩展名
- `.txt`, `.tsv` — 未压缩
- `.txt.gz` — gzip 压缩

### 结构规范

```
#OTU ID	Sample_01	Sample_02	Sample_03	Sample_04	taxonomy
OTU_1	125	89	276	43	k__Bacteria;p__Firmicutes;c__Clostridia;o__Clostridiales;f__Lachnospiraceae;g__Roseburia;s__
OTU_2	0	342	12	198	k__Bacteria;p__Bacteroidetes;c__Bacteroidia;o__Bacteroidales;f__Bacteroidaceae;g__Bacteroides;s__
OTU_3	45	0	0	12	k__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Escherichia;s__coli
```

### 列说明

| 列位置 | 名称 | 说明 |
|--------|------|------|
| 第 1 列 | `#OTU ID` | OTU 唯一标识符 |
| 第 2 列 ~ 倒数第 2 列 | 样本 ID | 各样本中的 OTU 计数 (整数) |
| 最后一列 | `taxonomy` | 分类学注释字符串，以 `; ` 分隔各级别 |

### 分类学注释格式
使用 Greengenes 标准前缀格式:
```
k__Kingdom;p__Phylum;c__Class;o__Order;f__Family;g__Genus;s__Species
```

- `k__`: Kingdom (界)
- `p__`: Phylum (门)
- `c__`: Class (纲)
- `o__`: Order (目)
- `f__`: Family (科)
- `g__`: Genus (属)
- `s__`: Species (种)
- 空分类级别表示为 `__` (如 `s__` 表示物种未鉴定)

### 常用工具
- **读取**: QIIME 1.x (`parse_otu_table.py`), phyloseq (`import_qiime()`)
- **转换**: `biom convert` (转换为 BIOM 格式)
- **R**: phyloseq, microbiome, vegan

### 下游分析应用
- Alpha 多样性 (Shannon, Chao1, Simpson, Faith's PD)
- Beta 多样性 (Bray-Curtis, UniFrac, Jaccard)
- PCoA/NMDS 降维可视化
- 差异丰度分析 (DESeq2, ANCOM-BC, ALDEx2, LEfSe)
- 群落组成堆叠图

---

## 2. BIOM 格式 (Biological Observation Matrix)

### 概述
BIOM 是微生物组学中的现代标准格式，以 JSON (v1) 或 HDF5 (v2) 格式存储观测矩阵。BIOM 格式是 Genomics Standards Consortium 推荐的候选标准。

### 文件扩展名
- `.biom` — JSON 格式 (BIOM v1)
- `.json` — JSON 格式
- `.h5` / `.hdf5` — HDF5 格式 (BIOM v2)

### JSON 结构 (BIOM v1)

```json
{
    "id": "otu_table_01",
    "format": "Biological Observation Matrix 1.0.0",
    "format_url": "http://biom-format.org",
    "type": "OTU table",
    "generated_by": "QIIME 1.9.1",
    "date": "2025-06-25T00:00:00",
    "rows": [
        {"id": "OTU_1", "metadata": {"taxonomy": ["k__Bacteria", "p__Firmicutes", ...]}},
        {"id": "OTU_2", "metadata": {"taxonomy": ["k__Bacteria", "p__Bacteroidetes", ...]}}
    ],
    "columns": [
        {"id": "Sample_01", "metadata": {"BodySite": "gut", "Sex": "M"}},
        {"id": "Sample_02", "metadata": {"BodySite": "oral", "Sex": "F"}}
    ],
    "matrix_type": "sparse",
    "shape": [2, 2],
    "data": [[0, 0, 125], [1, 1, 342]]
}
```

### 关键字段

| 字段 | 说明 |
|------|------|
| `rows` | OTU/ASV 列表，含 ID 和分类学元数据 |
| `columns` | 样本列表，含样本元数据 |
| `matrix_type` | `dense` 或 `sparse` |
| `data` | 稀疏格式: `[row_index, col_index, value]`；稠密格式: 按行展开的二维数组 |

### BIOM 格式优势
- 单文件包含 OTU 丰度、分类学、样本元数据
- 跨工具互操作性好
- 稀疏矩阵节省存储空间
- Earth Microbiome Project 标准格式

### 常用工具
- **QIIME 2**: 原生支持 BIOM (`.qza` Artifacts)
- **BIOM-Format**: `biom convert` 命令行工具
- **R**: phyloseq (`import_biom()`), biomformat
- **Python**: `biom-format` 包

### 格式转换
```bash
# 经典 OTU 表 → BIOM
biom convert -i otu_table.txt -o otu_table.biom --table-type "OTU table" --to-json

# BIOM → 经典 OTU 表
biom convert -i otu_table.biom -o otu_table.txt --to-tsv --header-key taxonomy

# BIOM v1 → BIOM v2
biom convert -i otu_table.biom -o otu_table.h5 --to-hdf5
```

---

## 3. 系统发育树文件 (Newick / NEXUS)

### 概述
系统发育树存储 OTU/ASV 代表序列之间的进化距离关系，是计算 UniFrac 距离的必需输入。

### 文件扩展名
- `.tre`, `.tree`, `.nwk`, `.newick` — Newick 格式
- `.nex`, `.nexus` — NEXUS 格式

### Newick 格式结构

```
(((((OTU_1:0.00123,OTU_2:0.00098)0.850:0.02345,OTU_3:0.01234)0.920:0.04567,OTU_4:0.03456)0.780:0.08901,OTU_5:0.05678)0.990:0.12345);
```

**语法规则**:
- 叶子节点: `OTU_ID:branch_length`
- 内部节点: `(children) support:branch_length`
- 语句以分号 `;` 结束
- 支持值 (support) 通常为 bootstrap 值
- 分支长度通常表示进化距离 (替换/位点)

### 有根树与无根树
| 属性 | 有根树 (Rooted) | 无根树 (Unrooted) |
|------|----------------|-------------------|
| 进化方向 | 有明确祖先 | 仅显示相对关系 |
| UniFrac 要求 | 必须是有根树 | 需要 midpoint rooting |
| 读取函数 | `read_tree()` | `read_tree()` + `root()` |

### 常用工具
- **构建**: FastTree, RAxML, IQ-TREE, QIIME `make_phylogeny.py`
- **操作**: ape (R), phangorn (R), ETE3 (Python), DendroPy (Python)
- **可视化**: ggtree (R), iTOL (在线), FigTree

### 下游分析应用
- UniFrac 距离计算 (weighted/unweighted)
- 系统发育 Alpha 多样性 (Faith's PD)
- 微生物组进化分析

---

## 4. 宏基因组组装格式 (FASTA / FAA)

### 概述
宏基因组组装结果以标准 FASTA/FAA 格式存储，包含 contig 序列、基因序列或蛋白序列。

### 文件扩展名
- `.fna`, `.fasta`, `.fa` — 核苷酸序列 (contigs)
- `.faa` — 氨基酸序列 (预测蛋白)
- `.ffn` — 基因核苷酸序列 (CDS)

### Contig FASTA 结构

```
>MGYG000000001_contig_1 length=47870 cov=12.5
ATGCTAGCTAGCTACGATCGTAGCTAGCTAGCTAGCTAGCTAGCTAGCTA
...
>MGYG000000001_contig_2 length=32150 cov=8.3
GCTAGCTAGCTACGATCGATCGTACGTAGCTACGATCGTAGCTAGCTAGC
```

### 蛋白 FASTA 结构

```
>MGYG000000001_00001 CDS=1..987 strand=+ gene=dnaA product=Chromosomal replication initiator protein DnaA
MAQSKRDVNFTKIRNVNLTDQQFALFENFEVSIHKSDNQIELLAPKTYICEIQGCVELDLLLQFAQGNAVMISGSCGVGKTHLLTAIGNAIKNENPNARVVYMTSENFISDFVNSIRDDKVDEFRKRYSQADLLLVDDIQFIAGKESIQEEFFHTFNALHDNNKQIILTSDRTPEQISLUEERLISRFNSGLVITIVQPPELETRVAQIVNLAH
```

### GFF3 注释结构 (基因组特征)

```
##gff-version 3
MGYG000000001_1	Prodigal_v2.6.3	CDS	1	987	.	+	0	ID=MGYG000000001_00001;Name=dnaA;product=Chromosomal replication initiator protein DnaA;eC_number=3.6.5.-;COG=COG0593;KEGG=K02313
MGYG000000001_1	Prodigal_v2.6.3	CDS	1030	2145	.	+	0	ID=MGYG000000001_00002;Name=dnaN;product=DNA polymerase III subunit beta;COG=COG0592;KEGG=K02338
```

GFF3 9 列结构:
| 列 | 名称 | 说明 |
|----|------|------|
| 1 | seqid | 序列标识符 (contig ID) |
| 2 | source | 注释来源 (如 Prodigal, eggNOG) |
| 3 | type | 特征类型 (CDS, tRNA, rRNA, ncRNA) |
| 4 | start | 起始位置 (1-based) |
| 5 | end | 终止位置 (1-based) |
| 6 | score | 置信分数 (`.` 为空) |
| 7 | strand | 方向 (`+`, `-`) |
| 8 | phase | 阅读框 (0, 1, 2, `.`) |
| 9 | attributes | `key=value;key=value` 注释 |

---

## 5. 样本元数据 (Mapping File / Sample Metadata)

### 概述
描述每个样本的实验条件、临床信息和测序参数。

### 文件扩展名
- `.txt`, `.tsv`, `.csv`
- QIIME mapping file: `.txt` (Tab 分隔)

### QIIME Mapping File 结构规范

```
#SampleID	BarcodeSequence	LinkerPrimerSequence	BodySite	Sex	Age	Visit	Description
Sample_01	ACGTACGTAC	GTGCCAGCMGCCGCGGTAA	Oral	M	34	1	Oral cavity sample
Sample_02	TGCATGCATG	GTGCCAGCMGCCGCGGTAA	Gut	F	28	1	Stool sample
Sample_03	CATGCATGCA	GTGCCAGCMGCCGCGGTAA	Gut	M	45	2	Follow-up stool
```

### 必需列 (QIIME 1.x)
| 列 | 说明 |
|----|------|
| `#SampleID` | 样本唯一标识符（必须与 OTU 表列名一致） |
| `BarcodeSequence` | barcode 序列 (QIIME 1.x 必需) |
| `LinkerPrimerSequence` | 引物序列 (QIIME 1.x 必需) |
| `Description` | 样本描述 |

### 通用元数据列
| 列 | 说明 | 分析用途 |
|----|------|---------|
| `Sample_ID` | 唯一标识符 | 数据对齐 |
| `BodySite` | 身体部位 (18 类 HMP 标准) | 分组比较 |
| `Sex` | 性别 | 协变量 |
| `Age` | 年龄 | 协变量 |
| `Visit` | 访视次数 | 纵向分析 |
| `Group` | 分组 (Control/Case) | 差异分析 |
| `Treatment` | 处理条件 | 实验设计 |

### 变量字典 (HMP 格式)
变量字典记录所有临床变量的定义、数据类型和允许值:

```
Variable_Name	DataType	Description	Allowed_Values
HMPbodysubsite	String	Body subsite	Stool, Supragingival_plaque, ...
Sex	String	Sex	Male, Female
visit_number	Integer	Visit number	1, 2, 3
```

---

## 6. 典型 QIIME 工作流输出

完整的 QIIME 16S rRNA 分析产生以下核心文件:

| 文件 | 格式 | 内容 |
|------|------|------|
| `otu_table.biom` | BIOM | OTU 丰度表 + 分类学 + 样本元数据 |
| `otu_table.txt` | Tab TSV | 经典 OTU 表 (legacy) |
| `rep_set.fna` | FASTA | OTU 代表序列 |
| `rep_set.tre` | Newick | 系统发育树 |
| `alignment.fasta` | FASTA | 多序列比对 |
| `taxonomy.txt` | TSV | OTU→分类学映射 |
| `mapping_file.txt` | TSV | 样本元数据 |
| `tree/` | Newick | bootstrap 树集 |

### 宏基因组分析流程输出

| 文件 | 格式 | 内容 |
|------|------|------|
| `contigs.fasta` | FASTA | 组装 contig |
| `bins/` | FASTA | 分箱后的 MAG |
| `genes.faa` | FAA | 预测蛋白序列 |
| `genes.gff` | GFF3 | 基因注释 |
| `abundance.tsv` | TSV | 物种/基因丰度表 |
| `kegg_annotation.tsv` | TSV | KEGG 功能注释 |

---

## 7. 格式对比总览

| 格式 | 类型 | 用途 | 核心工具 |
|------|------|------|---------|
| **QIIME OTU 表** | Tab TSV | OTU × 样本 丰度矩阵 | QIIME 1.x, phyloseq |
| **BIOM** | JSON/HDF5 | 标准 OTU 表 | QIIME 2, phyloseq |
| **Newick** | 文本 | 系统发育树 | FastTree, ape, ggtree |
| **FASTA (核苷酸)** | 文本 | contig/代表序列 | BLAST, BWA, samtools |
| **FAA (蛋白)** | 文本 | 预测蛋白序列 | eggNOG, KEGG, InterProScan |
| **GFF3** | 文本 | 基因组特征注释 | bedtools, gffread |
| **Mapping File** | TSV/CSV | 样本元数据 | QIIME, phyloseq |

---

## 示例数据来源

- **HMP DACC**: https://www.hmpdacc.org — 人体微生物组计划 (16S/宏基因组/宏转录组)
- **MGnify (EBI)**: https://www.ebi.ac.uk/metagenomics — 微生物组基因组目录
- **Earth Microbiome Project**: https://earthmicrobiome.org — 全球微生物组
- **QIIME 2**: https://qiime2.org — 含 "Moving Pictures" 教程示例数据
- **phyloseq**: Bioconductor 包 — 含 GlobalPatterns 示例数据集
- **Greengenes2**: https://ftp.microbio.me/greengenes_release — 16S 参考序列与分类学
