# 代谢组学数据格式说明 (Metabolomics Data Formats)

## 1. 代谢物峰矩阵 (Metabolite Peak/Intensity Matrix)

### 概述
代谢物峰矩阵存储每个代谢物在每个样本中的色谱峰面积或质谱信号强度，是代谢组学下游统计分析的核心输入。

### 文件扩展名
- `.csv`, `.tsv` — 文本表格
- `.xlsx` — Excel 表格 (含多 sheet)
- `.maf.tsv` — MetaboLights 标准 Metabolite Assignment File

### 结构规范

```
Metabolite_ID,Metabolite_Name,HMDB_ID,KEGG_ID,Pathway,RT_min,m_z,Ion_Mode,QC_01,...,Control_04
M001,Glucose,HMDB0000122,C00031,Glycolysis,1.23,179.056,[M-H]-,5.23E+07,...,4.89E+07
```

- **行**: 代谢物/化合物特征（一个代谢物一行）
- **列**: 前几列为代谢物注释信息，后续列为各样本的峰面积/强度值
- **值**: 峰面积、峰高或标准化强度（通常非常大，建议 log2 转换后分析）

### 代谢物注释信息列
| 列名 | 说明 | 来源 |
|------|------|------|
| `Metabolite_ID` | 唯一标识符 | 自定义 |
| `Metabolite_Name` | 化合物名称 | 标准命名 |
| `HMDB_ID` | HMDB 数据库 ID | `hmdb.ca` |
| `KEGG_ID` | KEGG 化合物 ID | `genome.jp/kegg` |
| `Pathway` | 代谢通路 | KEGG, MetaCyc |
| `RT_min` | 保留时间 (分钟) | 色谱分离 |
| `m_z` | 质荷比 | 质谱检测 |
| `Ion_Mode` | 离子模式 (Pos/Neg) | 离子源 |

### 样本类型
- **QC**: 质量控制样本（pooled QC），用于评估分析批次稳定性
- **Case / Control**: 实验样本/对照样本
- **Blank**: 空白对照，用于去除背景信号

### 常用工具
- **峰检测/对齐**: XCMS, MZmine, MS-DIAL, Compound Discoverer, Progenesis QI
- **R/Bioconductor**: XCMS, MetaboAnalystR, ropls, mixOmics
- **在线平台**: MetaboAnalyst, Workflow4Metabolomics

### 下游分析应用
- PCA / PLS-DA 多元统计分析
- 差异代谢物筛选（t-test, fold-change, VIP score）
- 代谢通路富集分析（MetPA, MSEA）
- 生物标志物发现（ROC, random forest）
- 代谢网络分析
- 多组学整合（与转录组、蛋白组关联）

---

## 2. LC-MS 特征表 (LC-MS Feature Table)

### 概述
在非靶向代谢组学中，LC-MS 检测产生大量的"特征"（feature），每个特征由一个 m/z 和保留时间（RT）对定义，部分特征可被鉴定为已知代谢物。

### 结构规范

```
Feature_ID,mz,RT_min,Ion_Mode,Annotation,Adduct,Formula,MSI_Level,QC_01,...,Control_04
FT001,179.056,1.23,Neg,Glucose,[M-H]-,C6H12O6,1,5.23E+07,...,4.89E+07
FT010,219.027,6.78,Neg,Unknown_01,[M-H]-,Unknown,3,4.56E+06,...,5.45E+06
```

### 鉴定水平 (MSI Levels)
| Level | 说明 |
|-------|------|
| **1** | 与标准品匹配确认（RT + MS/MS） |
| **2** | 与数据库谱图匹配（MS/MS library） |
| **3** | 推定性鉴定（精确质量 + 同位素分布匹配） |
| **4** | 未知化合物（仅 m/z + RT） |

### 常用工具
- **特征检测**: XCMS, MZmine 3, MS-DIAL
- **鉴定**: SIRIUS, GNPS, MetFrag, mzCloud

---

## 3. 代谢组学样本元数据

### 结构规范
```
Sample_ID,Group,Subject_ID,Sex,Age,BMI,Collection_Date,Collection_Time,Fasting_Status,Injection_Order,Batch
Case_01,Disease,S001,M,52,28.5,2024-01-15,08:30,Yes,2,Batch_01
```

### 关键字段
- **Fasting_Status**: 空腹状态（代谢物受饮食影响极大）
- **Collection_Time**: 采样时间（昼夜节律影响代谢物水平）
- **Injection_Order**: 进样顺序（用于评估仪器漂移）
- **Batch**: 分析批次（用于批次效应校正）

### 质量控制注意事项
- QC 样本应均匀分布在整个分析序列中
- 建议在序列开始注入至少 5-10 个 QC 用于平衡柱 (column conditioning)
- RSD (相对标准偏差) < 30% 的代谢物可保留用于后续分析

---

## 4. mzTab (HUPO-PSI Metabolomics/Lipidomics Standard)

### 概述
mzTab 是 HUPO-PSI (Proteomics Standards Initiative) 定义的跨组学定量结果交换格式，用于报告质谱（MS）基础的蛋白组学和代谢组学定量结果。mzTab-M 是其代谢组学/脂质组学变体。

### 文件扩展名
- `.mzTab` — 标准文本格式

### 结构规范

mzTab 是 Tab 分隔的文本文件，由多个分段组成，每个分段以大写字母标识符号开头：

```
MTD	mzTab-version	1.0.0
MTD	mzTab-mode	Summary
MTD	mzTab-type	Quantification
MTD	description	Mouse liver lipidomics LC-MS negative mode

SMH	identifier	unit_id	smallmolecule_abundance_sub[1]	...
SML	SMPL001	metabolite_1	3.45E+06	...
SML	SMPL002	metabolite_1	2.89E+06	...
```

### 核心分段

| 分段 | 标识符 | 说明 |
|------|--------|------|
| **MTD** (Metadata) | `MTD` | 文件级元数据：版本、模式、描述、联系方式 |
| **SMH** (Small Molecule Header) | `SMH` | 代谢物级列标题 |
| **SML** (Small Molecule) | `SML` | 代谢物定量数据行 |
| **SFH** (Small Molecule Feature Header) | `SFH` | LC-MS 特征级列标题 |
| **SFL** (Small Molecule Feature) | `SFL` | LC-MS 特征定量数据行 |

### 关键 MTD 元数据行

```
MTD	mzTab-version	1.0.0
MTD	mzTab-mode	Summary | Complete
MTD	mzTab-type	Quantification | Identification
MTD	mzTab-ID	project_unique_id
MTD	title	Dataset title
MTD	description	Human-readable description
MTD	smallmolecule_search_engine_score[1]	MS:1001470|speclib:NR_Lmatch
MTD	ms_run[1]-format	[MS, MS:1000584]
```

### 常用工具
- **验证**: jmzTab (Java), mzTab-M validator
- **R**: MSnbase, Perseus (mzTab 导入)
- **Python**: pyteomics, pymzTab
- **在线**: MetaboLights, Metabolomics Workbench 均支持 mzTab 导出

### 下游分析应用
- 代谢组学结果报告与交换
- MetaboLights 标准提交格式
- 跨工具定量结果比较
- 多组学整合 (与 mzIdentML 蛋白结果联合)

---

## 5. XLSX 多 Sheet 格式

### 概述
部分代谢组学数据集（如 MTBLS3800）提供 Excel 工作簿，包含多个 sheet，每个 sheet 存储不同类别的数据（如原始数据、处理结果、通路富集、元数据）。

### 文件扩展名
- `.xlsx`

### 常见 Sheet 结构

| Sheet 名称 | 内容 |
|-----------|------|
| `Data` | 主要代谢物定量矩阵 |
| `Metadata` | 样本信息 (分组、临床变量) |
| `Pathway_Enrichment` | 通路富集分析结果 |
| `QC` | 质量控制指标 |
| `Legend` | 列名/缩写的完整解释 |
| `Readme` | 数据集描述与引用 |

### 常用工具
- **读取 (R)**: readxl::read_excel(), openxlsx
- **读取 (Python)**: pandas.read_excel(), openpyxl
- **注意**: 需先列出 sheet 名称 (`excel_sheets()` / `sheet_names`)，再按需读取

---

## 示例数据来源

- **MetaboLights**: `ebi.ac.uk/metabolights` — 最大的公共代谢组学数据库
- **Metabolomics Workbench**: `metabolomicsworkbench.org` — NIH 代谢组学数据存储库
- **MetaboAnalyst**: `metaboanalyst.ca` — 在线分析平台，含示例数据
- **GNPS**: `gnps.ucsd.edu` — 非靶向代谢组学分子网络平台
- **HMDB**: `hmdb.ca` — 人类代谢组数据库
