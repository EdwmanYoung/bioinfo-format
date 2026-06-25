# 蛋白组学数据格式说明 (Proteomics Data Formats)

## 1. 蛋白质表达矩阵 (Protein Expression Matrix)

### 概述
蛋白质表达矩阵存储每个蛋白质在每个样本中的定量值（丰度/强度），是蛋白质组学下游分析的核心输入。

### 文件扩展名
- `.csv`, `.tsv` — 文本表格
- `.rds`, `.Rdata` — R 语言对象 (SummarizedExperiment)

### 结构规范

```
Protein_ID,Gene_Name,Description,MW_kDa,Seq_Length,LFQ_Tumor_01,...,LFQ_Normal_03
P00568,AK1,Adenylate kinase isoenzyme 1,21.6,194,25.34,...,22.45
P04406,GAPDH,Glyceraldehyde-3-phosphate dehydrogenase,36.1,335,34.56,...,33.01
```

- **行**: 蛋白质/蛋白组（Protein Group）
- **列**: 前几列为蛋白质元数据（ID、基因名、分子量等），后续列为样本的定量值
- **值**: 经 log2 转换的 LFQ (Label-Free Quantification) 强度，或 TMT 报告离子强度

### 定量方法对比

| 方法 | 原理 | 单位 | 适用场景 |
|------|------|------|---------|
| **LFQ (Label-Free)** | 基于 MS1 峰面积 | log2 intensity | 大规模队列、临床样本 |
| **TMT (Tandem Mass Tag)** | 等重标签标记 | Reporter ion intensity | 小批量精确比较（≤18 plex） |
| **iTRAQ** | 等重标签（4/8 plex） | Reporter ion intensity | 较早期标记方法 |
| **SILAC** | 代谢标记 (heavy/light) | H/L ratio | 细胞培养、模式生物 |
| **DIA/SWATH** | 数据非依赖采集 | Fragment ion intensity | 高重现性定量 |

### 常用工具
- **搜库/定量**: MaxQuant, FragPipe, Proteome Discoverer, Spectronaut, DIA-NN
- **下游分析 R/Bioconductor**: DEP, limma, proDA, MSstats, Perseus
- **Python**: AlphaPept, pyOpenMS, DIA-NN

### 下游分析应用
- 差异表达蛋白分析（DEP）
- 蛋白-蛋白相互作用网络（STRING, Cytoscape）
- 通路富集分析（KEGG, Reactome, WikiPathways）
- 激酶-底物关系推断
- 蛋白质复合体分析
- 药物靶点发现

---

## 2. MaxQuant proteinGroups.txt

### 概述
MaxQuant 是最流行的非标定量（LFQ）蛋白质组学软件，`proteinGroups.txt` 是其核心输出文件，包含蛋白质鉴定和定量信息。

### 文件扩展名
- `proteinGroups.txt`

### 结构规范

```
Protein IDs	Majority protein IDs	Peptide counts	Protein names	Gene names	Q-value	Score	LFQ intensity T_01	iBAQ	Reverse	Potential contaminant
P00568	P00568	12	Adenylate kinase 1	AK1	0	323.31	25340000	4.32E+08			+
```

### 关键列说明

| 列名 | 说明 |
|------|------|
| `Protein IDs` | 蛋白组中所有蛋白质 ID（`;` 分隔） |
| `Majority protein IDs` | 主要蛋白质 ID |
| `Peptide counts (all)` | 总肽段数 |
| `Razor + unique peptides` | 用于定量的肽段数 |
| `Unique peptides` | 唯一肽段数 |
| `Sequence coverage [%]` | 序列覆盖度 |
| `Mol. weight [kDa]` | 分子量 |
| `Sequence length` | 序列长度（氨基酸数） |
| `Q-value` | 鉴定 FDR（0 为最高可靠度） |
| `Score` | Andromeda 搜库得分 |
| `LFQ intensity [sample]` | 各样本的 Label-Free 定量强度 |
| `iBAQ` | 基于强度的绝对定量 |
| `Reverse` | `+` 表示反库命中（应过滤） |
| `Potential contaminant` | `+` 表示可能污染（如角蛋白） |
| `Only identified by site` | `+` 表示仅有修饰位点鉴定 |

### 数据预处理流程
1. 过滤逆库命中（Reverse = `+`）
2. 过滤污染物（Potential contaminant = `+`）
3. 过滤仅修饰位点鉴定（Only identified by site = `+`）
4. 对 LFQ intensity 进行 log2 转换
5. 缺失值过滤/插补（至少 50-70% 有效值）

### 常用工具
- **MaxQuant 下游**: Perseus (GUI), DEP (R), MSstats (R)
- **质控**: PTXQC

---

## 3. 样本元数据 (Proteomics Sample Metadata)

### 结构规范
```
Sample_ID,Group,Tissue_Type,Patient_ID,Sex,Age,TMT_Channel,Raw_File,Injection_Order
Tumor_01,Tumor,Lung_ADC,P001,M,65,126,20190815_TMT01_01.raw,1
```

### 关键信息
- **Group**: 实验分组（Tumor vs Normal, Treatment vs Control）
- **TMT_Channel**: TMT 标记实验中每个样本对应的报告离子通道
- **Raw_File**: 原始质谱文件名
- **Injection_Order**: 进样顺序（用于评估批次效应）
- **Patient_ID**: 配对样本关联（Tumor/Normal 来自同一患者）

### 下游分析应用
- 批次效应评估与校正（ComBat, RUV）
- 配对差异分析（Tumor vs paired Normal）
- 协变量校正

---

## 4. 蛋白组注释表 (Protein Atlas Annotation Table)

### 概述
Human Protein Atlas (HPA) 提供以基因为中心的综合注释表，**非定量表达矩阵**，而是包含组织分布、亚细胞定位、抗体可靠性、蛋白分类、病理预后等多维注释信息。

### 文件扩展名
- `.tsv`, `.tsv.zip`

### 结构规范

```
Gene	Gene synonym	Ensembl	...	RNA tissue category	...	Subcellular location	...	Pathology prognostic
TSPAN6	ENSG00000000003	...	Expressed in all	...	Nucleoplasm	...	Not prognostic
TNMD	ENSG00000000005	...	Tissue enriched	...	Plasma membrane	...	Not prognostic
```

### 关键注释类别 (119 列)

| 类别 | 示例列名 | 说明 |
|------|---------|------|
| **基因标识** | `Gene`, `Gene synonym`, `Ensembl`, `Gene description` | 基因基本信息 |
| **RNA 组织表达** | `RNA tissue category`, `RNA TS TPM`, `RNA tissue distribution` | 各组织 RNA 表达水平与分类 |
| **蛋白组织表达** | `Protein tissue category`, `Protein tissue distribution` | IHC 定性组织分布 |
| **亚细胞定位** | `Subcellular location`, `Subcellular main location` | IF 验证的亚细胞定位 |
| **抗体可靠性** | `Reliability (IH)`, `Reliability (IF)` | 抗体质量评分 |
| **蛋白分类** | `Protein class`, `Predicted membrane proteins` | 功能分类 |
| **病理预后** | `Pathology prognostic`, `Cancer prognostic details` | 肿瘤预后关联 |

### 与表达矩阵的关键区别

| 特性 | CPTAC 表达矩阵 | Protein Atlas 注释表 |
|------|---------------|---------------------|
| 数据类型 | 定量 (log2 TMT) | 定性与分类 |
| 行 | 蛋白质/基因 × 样本 | 基因 × 注释列 |
| 值 | 浮点数值 | 字符串/类别 |
| 用途 | 差异表达, 统计建模 | 基因筛选, 注释, 优先级排序 |
| 样本维度 | 特定队列 (153/110) | 多组织整合 |

### 常用工具
- **R**: readr::read_tsv(), dplyr (筛选/连接)
- **Python**: pandas.read_csv(sep='\t')
- **在线**: proteinatlas.org 交互式查询

### 下游分析应用
- 候选基因组织特异性筛选
- 靶标蛋白亚细胞定位过滤 (膜蛋白/分泌蛋白优先)
- IHC 抗体可用性评估
- 肿瘤预后信息整合
- 多组学靶标优先级排序

---

## 示例数据来源

- **PRIDE**: `ebi.ac.uk/pride` — 最大的公共蛋白质组学数据库
- **CPTAC**: `proteomics.cancer.gov` — 癌症蛋白质组学门户
- **ProteomeXchange**: `proteomexchange.org` — 蛋白质组学数据联盟
- **MaxQuant 示例数据**: 软件内置测试数据集
- **tidyproteomics**: Caltech 示例数据（ProteomeDiscoverer, FragPipe, MaxQuant output）
