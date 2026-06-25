# 单细胞与空间转录组学数据格式说明 (Single-Cell & Spatial Transcriptomics Formats)

## 1. 概述

单细胞 RNA 测序 (scRNA-seq) 和空间转录组学 (Spatial Transcriptomics) 产生的数据格式与传统 bulk RNA-seq 有显著差异：数据维度为 **细胞 × 基因** (而非样本 × 基因)，通常包含数万到数百万细胞，且空间转录组学额外包含组织空间坐标信息。

### 核心概念对比

| 特性 | Bulk RNA-seq | scRNA-seq | 空间转录组学 |
|------|-------------|-----------|-------------|
| 观测单元 | 样本 (组织匀浆) | 单个细胞 | 组织空间位点 (spot) |
| 典型规模 | 10² 样本 | 10³–10⁶ 细胞 | 10³–10⁴ spots |
| 坐标信息 | 无 | 无 (仅细胞) | 有 (2D 组织坐标) |
| 稀疏度 | 低 (5-20% 零值) | 高 (70-95% 零值) | 中-高 |
| 关键元数据 | 样本分组 | 细胞类型, UMAP/t-SNE 坐标 | 组织位置, 图像配准 |

---

## 2. 10x Genomics Cell Ranger 输出格式

### 概述
Cell Ranger 是 10x Genomics 官方的 scRNA-seq 数据处理管线，输出的三种标准格式构成了 scRNA-seq 数据交换的事实标准。

### 文件结构 (filtered_feature_bc_matrix/)

```
sample_name/
├── filtered_feature_bc_matrix/
│   ├── matrix.mtx.gz          # 稀疏表达矩阵 (Matrix Market 格式)
│   ├── barcodes.tsv.gz        # 细胞条形码列表
│   ├── features.tsv.gz        # 基因特征列表 (或 genes.tsv)
│   └── matrix.mtx             # 未压缩版本 (可选)
├── raw_feature_bc_matrix/     # 原始 (未过滤) 矩阵
│   └── ...
├── web_summary.html           # 运行质控报告
├── metrics_summary.csv        # 关键指标汇总
└── cloupe.cloupe              # Loupe Browser 可视化文件
```

### 2.1 matrix.mtx.gz (Matrix Market 稀疏矩阵)

**格式**: Matrix Market Exchange Format (文本)

```
%%MatrixMarket matrix coordinate integer general
%
36601 5652 46638072
1 1 1
1 2 5
2 1 3
```

- **第 1 行**: `%%MatrixMarket` 文件头 + 格式描述符
- **第 2 行**: 注释行 (`%` 开头)
- **第 3 行**: `基因数 细胞数 非零条目数`
- **后续行**: `基因索引 细胞索引 UMI计数` (1-based 索引)

**关键属性**:
- 稀疏矩阵格式 (99%+ 的条目为零, 仅存储非零值)
- 行 = 基因 (features), 列 = 细胞 (barcodes)
- 值 = UMI (Unique Molecular Identifier) 整数计数

### 2.2 barcodes.tsv.gz

```
AAACCCAAGAAACTCA-1
AAACCCAAGAAACTGT-1
AAACCCAAGAAACTTG-1
```

- 每行一个细胞条形码
- 条码格式: `GEM_well-1` (如 `AAACCCAAGAAACTCA-1`)
- 行顺序与 `matrix.mtx` 列索引一致
- 后缀 `-1` 表示 GEM well 1

### 2.3 features.tsv.gz (或 genes.tsv)

```
ENSG00000243485	MIR1302-2HG	Gene Expression
ENSG00000237613	FAM138A	Gene Expression
ENSG00000186092	OR4F5	Gene Expression
```

| 列 | 名称 | 说明 |
|----|------|------|
| 1 | feature_id | 基因唯一标识 (Ensembl ID) |
| 2 | feature_name | 基因符号 (gene symbol) |
| 3 | feature_type | 特征类型: `Gene Expression`, `Antibody Capture`, `CRISPR Guide Capture` 等 |

**注意**: Cell Ranger v3+ 使用 `features.tsv.gz` (含 feature_type 列)，旧版 v2 使用 `genes.tsv` (仅 2 列: gene_id, gene_name)。

### 读取代码

**R (Seurat)**:
```r
library(Seurat)
counts <- Read10X("filtered_feature_bc_matrix/")
seurat_obj <- CreateSeuratObject(counts = counts)
```

**Python (scanpy)**:
```python
import scanpy as sc
adata = sc.read_10x_mtx("filtered_feature_bc_matrix/")
```

---

## 3. h5ad (AnnData — Python 标准格式)

### 概述
h5ad 是 AnnData 对象的 HDF5 持久化格式，是 scanpy 生态系统的核心数据容器，已成为单细胞和空间转录组学的主流交换格式。

### 文件扩展名
- `.h5ad`

### 数据结构

AnnData 的核心设计是围绕 `X` (表达矩阵) 的四个维度的注释：

```
AnnData object
├── .X      # 主表达矩阵 (细胞 × 基因), 稀疏 CSR/CSC 或密集 ndarray
├── .obs    # 细胞注释 DataFrame (细胞 × 元数据列)
├── .var    # 基因注释 DataFrame (基因 × 注释列)
├── .obsm   # 多维细胞嵌入 (PCA, UMAP, t-SNE, spatial coordinates)
├── .varm   # 多维基因嵌入
├── .obsp   # 细胞-细胞 成对关系 (邻接图, 距离)
├── .varp   # 基因-基因 成对关系
├── .uns    # 非结构化注释 (颜色, 分类, 参数)
├── .layers # 额外的表达矩阵 (归一化, 原始等)
└── .raw    # 原始 (未处理) 表达数据
```

### 关键属性

| 属性 | 维度 | 典型内容 |
|------|------|---------|
| `.X` | cells × genes | 经归一化的 log1p 表达值 (稀疏矩阵) |
| `.obs` | cells × metadata | cell_type, n_genes, percent_mito, leiden |
| `.var` | genes × metadata | gene_symbol, highly_variable, n_cells |
| `.obsm['X_umap']` | cells × 2 | UMAP 坐标 |
| `.obsm['spatial']` | spots × 2 | 空间坐标 (空间转录组学) |
| `.uns['log1p']` | — | 归一化参数记录 |
| `.raw` | cells × genes | 原始 UMI 计数矩阵 |

### 读写

```python
import scanpy as sc

# 读取
adata = sc.read_h5ad("dataset.h5ad")

# 写入
adata.write_h5ad("processed.h5ad")

# 检查
print(adata)
# AnnData object with n_obs × n_vars = 10234 × 36601
#     obs: 'n_genes', 'percent_mito', 'leiden', 'cell_type'
#     var: 'gene_symbol', 'highly_variable'
#     obsm: 'X_umap', 'X_pca'
#     layers: 'counts'
```

### 常用工具
- **Python**: scanpy, squidpy (空间), cellxgene, scvi-tools, muon
- **R 互操作**: anndata::read_h5ad(), SeuratDisk (h5ad ↔ Seurat), zellkonverter
- **在线**: cellxgene Explorer, Single Cell Portal

---

## 4. Seurat 对象 (.rds / .RData)

### 概述
Seurat 是 R 语言中最流行的单细胞分析工具包，其 SeuratObject 使用 R 的 `.rds` 格式持久化。

### 文件扩展名
- `.rds` — 单个 Seurat 对象
- `.RData`, `.rda` — 可含多个对象

### Seurat v5 对象结构

```
SeuratObject (v5)
├── assays           # 表达数据层列表
│   ├── RNA          # RNA assay
│   │   ├── counts   # 原始 UMI 计数 (dgCMatrix)
│   │   ├── data     # 归一化数据 (log-normalized)
│   │   └── scale.data # 缩放数据
│   └── SCT          # SCTransform 校正 assay
├── meta.data        # 细胞元数据 data.frame
├── reductions       # 降维结果 (PCA, UMAP, t-SNE)
├── graphs           # 细胞邻接图 (KNN, SNN)
├── images           # 空间图像信息 (Visium)
└── commands         # 命令执行日志
```

### 读取

```r
library(Seurat)

# 读取 Seurat 对象
seurat_obj <- readRDS("seurat_object.rds")

# 检查
seurat_obj
# An object of class Seurat
# 36601 features across 5652 samples within 1 assay
# Active assay: RNA (36601 features, 2000 variable features)
#  3 layers present: counts, data, scale.data
#  2 dimensional reductions calculated: pca, umap
```

### 跨平台转换

```r
# Seurat → h5ad (Python)
library(SeuratDisk)
SaveH5Seurat(seurat_obj, "temp.h5seurat")
Convert("temp.h5seurat", dest = "h5ad")

# h5ad → Seurat
Convert("dataset.h5ad", dest = "h5seurat")
seurat_obj <- LoadH5Seurat("dataset.h5seurat")
```

---

## 5. SingleCellExperiment (R/Bioconductor)

### 概述
SingleCellExperiment (SCE) 是 Bioconductor 的单细胞数据标准容器，基于 SummarizedExperiment 扩展。

### 文件扩展名
- `.rds`, `.RData` (R 序列化)

### 对象结构

```
SingleCellExperiment
├── assays        # 表达矩阵列表 (counts, logcounts, normcounts)
├── colData       # 细胞级元数据 (DataFrame)
├── rowData       # 基因级元数据 (DataFrame)
├── reducedDims   # 降维结果列表 (PCA, UMAP, t-SNE, NMF)
├── altExps       # 替代实验 (如 ADT, HTO)
├── colPairs      # 细胞-细胞关系 (SelfHits)
├── rowPairs      # 基因-基因关系
└── metadata      # 任意 R 列表
```

### 读取

```r
library(SingleCellExperiment)
sce <- readRDS("sce_object.rds")

# 访问
assay(sce, "counts")     # 原始计数
assay(sce, "logcounts")  # 归一化值
colData(sce)             # 细胞元数据
reducedDim(sce, "UMAP")  # UMAP 坐标
```

### 常用工具
- **分析**: scran, scater, batchelor, slingshot, monocle3
- **互操作**: sceasy (SCE ↔ h5ad ↔ Seurat), zellkonverter

---

## 6. Loom (.loom)

### 概述
Loom 是基于 HDF5 的单细胞大数据格式，专为大规模数据集 (百万级细胞) 设计，支持分块增量读取。

### 文件扩展名
- `.loom`

### 特点
- HDF5 后端，列存优化
- 支持分块读取，无需将整个数据集加载到内存
- 行 = 基因, 列 = 细胞 (与 AnnData 相反)
- 支持行/列属性 (row_attrs, col_attrs)
- 多层表达矩阵 (matrix, layers/)

### 内部结构

```
/
├── matrix            # 主表达矩阵 (genes × cells)
├── layers/           # 可选额外层 (spliced, unspliced)
├── row_attrs/        # 基因属性
│   ├── Gene
│   └── Accession
├── col_attrs/        # 细胞属性
│   ├── CellID
│   ├── ClusterID
│   └── nUMI
└── attrs/            # 全局属性
    └── LOOM_SPEC_VERSION
```

### 读写

```python
import loompy

# 读取
with loompy.connect("dataset.loom") as ds:
    matrix = ds[:, :]       # 全矩阵
    gene_names = ds.ra["Gene"]
    clusters = ds.ca["ClusterID"]

# scanpy 互操作
import scanpy as sc
adata = sc.read_loom("dataset.loom")
```

### 常用工具
- **Python**: loompy, scanpy (read_loom / write_loom)
- **R**: loomR
- **在线**: SCope (loom 可视化)

---

## 7. 10x HDF5 (.h5)

### 概述
10x Genomics 提供单一 `.h5` 文件的替代输入格式，将 mtx + barcodes + features 合并为一个 HDF5 文件。

### 文件扩展名
- `.h5`

### 内部结构

```
/
├── matrix/
│   ├── barcodes       # 细胞条形码 (N 个)
│   ├── data           # UMI 计数值 (非零条目)
│   ├── indices        # 基因索引
│   ├── indptr         # 压缩稀疏列 (CSC) 指针
│   └── shape          # [基因数, 细胞数]
└── matrix/
    └── features/
        ├── id          # Ensembl gene ID
        ├── name        # 基因符号
        ├── feature_type # Gene Expression
        └── _all_tag_keys # 基因组
```

### 读取

**R**:
```r
counts <- Read10X_h5("filtered_feature_bc_matrix.h5")
```

**Python**:
```python
import scanpy as sc
adata = sc.read_10x_h5("filtered_feature_bc_matrix.h5")
```

---

## 8. 单细胞计数矩阵 (CSV/TSV)

### 概述
最简单的单细胞表达数据交换格式为 CSV/TSV 表格，行 = 基因, 列 = 细胞。

### 结构规范

```
gene_id	AAACCCAAGAAACTCA-1	AAACCCAAGAAACTGT-1	AAACCCAAGAAACTTG-1
ENSG00000243485	0	0	2
ENSG00000237613	0	1	5
ENSG00000186092	3	0	1
```

- 适用于小规模数据 (≤10,000 细胞)
- 值通常为原始 UMI 计数
- 需配套细胞元数据文件

### 细胞元数据

```
cell_id	nCount_RNA	nFeature_RNA	percent_mito	cell_type	seurat_clusters
AAACCCAAGAAACTCA-1	3245	1523	3.2	T cell	0
AAACCCAAGAAACTGT-1	5120	2345	1.8	B cell	1
```

**关键列**: `nCount_RNA` (总 UMI), `nFeature_RNA` (检出基因数), `percent_mito` (线粒体比例), `cell_type` (细胞类型标注)

---

## 9. 10x Visium 空间转录组学格式

### 概述
10x Visium 在 scRNA-seq 基础上增加了组织空间坐标信息，每个 "spot" (55 μm 直径) 捕获其位置的基因表达。

### 文件结构

```
visium_sample/
├── filtered_feature_bc_matrix/     # 同 scRNA-seq (表达矩阵)
│   ├── matrix.mtx.gz
│   ├── barcodes.tsv.gz
│   └── features.tsv.gz
├── spatial/
│   ├── tissue_positions_list.csv   # 每个 spot 的组织坐标
│   ├── scalefactors_json.json      # 坐标缩放因子
│   ├── tissue_lowres_image.png     # 低分辨率组织图像
│   ├── tissue_hires_image.png      # 高分辨率组织图像
│   └── detected_tissue_image.jpg   # 检测到的组织区域
└── web_summary.html
```

### 9.1 tissue_positions_list.csv

```
barcode,in_tissue,array_row,array_col,pxl_row_in_fullres,pxl_col_in_fullres
AAACAAGTATCTCCCA-1,1,0,2,4987,13022
AAACACCAATAACTGC-1,1,0,4,4989,12252
```

| 列 | 说明 |
|----|------|
| barcode | Spot 条形码 |
| in_tissue | 1 = 组织内 spot, 0 = 组织外 |
| array_row | 阵列行位置 |
| array_col | 阵列列位置 |
| pxl_row_in_fullres | 全分辨率图像中的行像素坐标 |
| pxl_col_in_fullres | 全分辨率图像中的列像素坐标 |

### 9.2 scalefactors_json.json

```json
{
    "spot_diameter_fullres": 89.44,
    "tissue_hires_scalef": 0.1701,
    "tissue_lowres_scalef": 0.0510,
    "fiducial_diameter_fullres": 145.75
}
```

- `spot_diameter_fullres`: 全分辨率下 spot 直径 (像素)
- `tissue_hires_scalef`: 高分辨率图像缩放因子
- `tissue_lowres_scalef`: 低分辨率图像缩放因子
- `fiducial_diameter_fullres`: 基准点直径

### 读取

**R (Seurat)**:
```r
library(Seurat)
visium <- Load10X_Spatial("visium_sample/")
```

**Python (scanpy + squidpy)**:
```python
import scanpy as sc
import squidpy as sq

adata = sc.read_visium("visium_sample/")
# adata.obsm['spatial'] 包含空间坐标
sq.pl.spatial_scatter(adata, color="total_counts")
```

---

## 10. SpatialExperiment (R/Bioconductor)

### 概述
SpatialExperiment 是 Bioconductor 的空间转录组学数据标准类，基于 SingleCellExperiment 扩展，添加了空间坐标和图像管理。

### 对象结构

```
SpatialExperiment
├── (继承所有 SingleCellExperiment 插槽)
├── spatialCoords    # 空间坐标矩阵 (spots × 2 或 3)
├── imgData          # 图像元数据 (DataFrame)
├── spatialData      # 空间元数据 (DataFrame)
└── spatialDataNames # 空间数据列名
```

### 读取

```r
library(SpatialExperiment)
library(VisiumIO)

# 读取 Visium 数据
spe <- readVisium("visium_sample/")

# 访问空间坐标
spatialCoords(spe)
# 访问图像
imgData(spe)
```

---

## 11. Xenium (10x 原位) / CosMx (NanoString)

### 概述
Xenium 和 CosMx 是亚细胞分辨率的原位空间技术，产生单分子级别的空间坐标和转录本分配。

### Xenium 输出格式

```
xenium_sample/
├── cell_feature_matrix.h5      # 细胞 × 基因 矩阵 (HDF5)
├── cells.parquet               # 细胞边界 + 质控指标 (Parquet)
├── cell_boundaries.parquet     # 细胞多边形边界
├── transcripts.parquet         # 单分子转录本定位
├── nucleus_boundaries.parquet  # 细胞核边界
├── morphology_focus.ome.tif    # 形态学图像 (OME-TIFF)
└── analysis_summary.html       # 分析摘要
```

### 关键文件

| 文件 | 格式 | 内容 |
|------|------|------|
| `cell_feature_matrix.h5` | HDF5 | 细胞 × 基因 UMI 计数矩阵 |
| `cells.parquet` | Parquet | `cell_id`, `x_centroid`, `y_centroid`, `cell_area`, `nucleus_area`, `total_counts` |
| `transcripts.parquet` | Parquet | `transcript_id`, `feature_name`, `x_location`, `y_location`, `cell_id`, `qv` |
| `cell_boundaries.parquet` | Parquet | 每个细胞的顶点坐标列表 (多边形) |

### Python 读取 (Xenium)

```python
import spatialdata as sd

# 读取 Xenium 输出
sdata = sd.read_zarr("xenium_sample/")
# sdata.tables["table"] 包含 AnnData 对象
# sdata.points["transcripts"] 包含单个转录本定位
```

### CosMx 输出格式

CosMx 输出为 CSV/TSV 表格，包含：
- `fov_count.csv`: 每个视野 (FOV) 的细胞计数
- `tx_file.csv`: 转录本坐标文件 (x, y, z, target, cell_id)
- `cell_metadata.csv`: 细胞元数据 (面积, 坐标, 聚类)
- `exprMat_file.csv`: 细胞 × 基因表达矩阵

---

## 12. 其他空间技术格式

### Slide-seq / Slide-seqV2

**格式**: 类似 Visium, Bead 条形码 × 空间坐标
- Bead 定位文件 (CSV): `barcode`, `x`, `y`
- 计数矩阵 (MTX 或 CSV)

### MERFISH (Vizgen)

**格式**: 专有的 HDF5 格式
- `cell_metadata.csv`: 细胞边界和质控
- `detected_transcripts.csv`: 单个转录本位置
- 兼容 `SpatialExperiment` (通过 VizgenReader)

### HDST (High-Definition Spatial Transcriptomics)

**格式**: 2D 网格捕获区域
- TSV 表达矩阵 + 空间坐标文件

### STARmap

**格式**: 3D 原位测序
- 体积图像栈 (TIFF) + 细胞位置 + 基因身份
- 兼容 AnnData with 3D spatial coordinates

---

## 13. 空间数据互操作: SpatialData

### 概述
SpatialData 是一个跨平台的空间组学数据框架，统一了多种空间技术的数据格式。

### 支持的技术
Xenium, Visium, CosMx, MERFISH, MERSCOPE, stereo-seq, seqFISH

### 数据结构

```
SpatialData
├── images        # 组织图像 (OME-TIFF, PNG, JPEG)
├── labels        # 分割掩码 (细胞/区域)
├── points        # 点数据 (转录本坐标)
├── shapes        # 多边形/圆形 (细胞边界)
└── tables        # AnnData 表格 (表达 + 注释)
```

### 读写

```python
import spatialdata as sd

# 读取
sdata = sd.read_zarr("spatial_sample.zarr")

# 访问各组件
sdata.images["H&E"]       # 组织染色图像
sdata.points["transcripts"] # 转录本点
sdata.tables["table"]     # AnnData 表达表
```

---

## 14. 常用工具与数据库

### 分析工具

| 工具 | 语言 | 用途 |
|------|------|------|
| **scanpy** | Python | scRNA-seq 全流程 (QC, 归一化, 聚类, 差异, 可视化) |
| **Seurat** | R | scRNA-seq 全流程 (v5 支持多模态) |
| **scran/scater** | R/Bioconductor | 单细胞归一化与质控 |
| **scvi-tools** | Python | 深度生成模型 (scVI, totalVI, scArches) |
| **squidpy** | Python | 空间组学分析 (邻域富集, 细胞互作) |
| **Giotto** | R/Python | 空间组学分析框架 |
| **Seurat v5** | R | 空间转录组学 (Visium, Slide-seq) |
| **SpatialExperiment** | R | 空间数据标准类 |
| **SpatialData** | Python | 多技术空间数据框架 |
| **monocle3** | R | 拟时序分析 |
| **velocyto** | Python/R | RNA velocity (剪接/未剪接动态) |
| **CellChat** | R | 配体-受体互作推断 |
| **Harmony** | R/Python | 批次效应校正 |
| **cellxgene** | Python | 交互式数据探索 |

### 主要数据库

| 数据库 | URL | 说明 |
|--------|-----|------|
| **Human Cell Atlas** | `https://www.humancellatlas.org` | 人类单细胞参考图谱 |
| **Cellxgene (CZ CELLxGENE)** | `https://cellxgene.cziscience.com` | 最大的 scRNA-seq 数据门户 |
| **Single Cell Portal (Broad)** | `https://singlecell.broadinstitute.org` | 单细胞数据集集合 |
| **GEO** | `https://www.ncbi.nlm.nih.gov/geo/` | 公共 scRNA-seq 数据 (h5ad/mtx/loom) |
| **SCEA (Single Cell Expression Atlas)** | `https://www.ebi.ac.uk/gxa/sc/` | EBI 单细胞表达图谱 |
| **Human Cell Landscape (TISSUE)** | `https://bis.zju.edu.cn/TISSUE/` | 人类细胞景观 |
| **PanglaoDB** | `https://panglaodb.se/` | 小鼠+人类 scRNA-seq 标志物 |
| **Tabula Sapiens** | `https://tabula-sapiens-portal.ds.czbiohub.org` | 多器官人类单细胞参考 |
| **SpatialDB** | `https://www.spatialomics.org/SpatialDB` | 空间转录组学数据库 |
| **10x Genomics Datasets** | `https://www.10xgenomics.com/datasets` | 官方示例数据集 |

---

## 15. 格式快速对照表

| 格式 | 扩展名 | 类型 | 生态 | 数据维度 | 是否含空间坐标 |
|------|--------|------|------|---------|---------------|
| **Cell Ranger MEX** | `.mtx.gz` + `.tsv.gz` | 稀疏矩阵 | 10x | 基因 × 细胞 | 否 |
| **h5ad (AnnData)** | `.h5ad` | HDF5 | Python (scanpy) | 细胞 × 基因 | 可选 (.obsm['spatial']) |
| **Seurat** | `.rds` | R 序列化 | R (Seurat) | 细胞 × 基因 | 可选 (@images) |
| **SingleCellExperiment** | `.rds` | R 序列化 | R/Bioconductor | 细胞 × 基因 | 否 |
| **SpatialExperiment** | `.rds` | R 序列化 | R/Bioconductor | spots × 基因 | 是 |
| **Loom** | `.loom` | HDF5 | 跨语言 | 基因 × 细胞 | 否 |
| **10x HDF5** | `.h5` | HDF5 | 10x | 基因 × 细胞 | 否 |
| **单细胞 TSV/CSV** | `.csv`, `.tsv` | 文本 | 通用 | 基因 × 细胞 | 否 |
| **Visium spatial/** | `tissue_positions_list.csv` + 图像 | 混合 | 10x | spots × 基因 | 是 |
| **Xenium** | `.parquet` + `.h5` | Parquet/HDF5 | 10x | 亚细胞 | 是 (单分子) |
| **SpatialData** | `.zarr` | Zarr | Python | 多模态 | 是 |

---

## 示例数据来源

- **10x Genomics Datasets**: `https://www.10xgenomics.com/datasets` — 官方 scRNA-seq/Visium/Xenium 示例
- **Cellxgene Discover**: `https://cellxgene.cziscience.com/collections` — 数万个已发布 h5ad
- **Tabula Sapiens**: `https://tabula-sapiens-portal.ds.czbiohub.org` — 15 器官人类单细胞参考
- **SpatialLIBD**: Bioconductor 包, 含人类脑 Visium + snRNA-seq 示例
- **scRNAseq (Bioconductor)**: `https://bioconductor.org/packages/scRNAseq/` — 多个 scRNA-seq 数据集
