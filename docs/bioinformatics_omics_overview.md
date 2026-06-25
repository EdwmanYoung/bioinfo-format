# Bioinformatics Omics Knowledge Overview

## 概述

组学（Omics）技术通过高通量检测手段，从不同分子层面系统解析生物系统。本文件按照中心法则信息流（DNA → RNA → Protein → Metabolite），对主要组学类型进行系统梳理。

---

## 一、组学层级总览

```
DNA (基因组学)
  └── 表观调控 (表观遗传学)
       └── RNA (转录组学) ──┬── 单细胞转录组学 (scRNA-seq)
            │               └── 空间转录组学 (Spatial)
            └── 蛋白质 (蛋白组学)
                 └── 代谢物 (代谢组学)
                      └── 表型

[微生物组] ← → [宿主各组学层] (贯穿所有层级)
[环境暴露] (暴露组学 — 影响表观遗传学与代谢组学)
```

| 组学层 | 检测分子 | 核心技术 | 揭示信息 |
|--------|---------|---------|---------|
| **基因组学** | DNA | NGS (Illumina/ONT/PacBio) | 遗传蓝图：变异、结构、疾病风险 |
| **表观遗传学** | DNA 甲基化/染色质 | Bisulfite-seq, ChIP-seq, ATAC-seq | 基因调控：不改变序列的可遗传变化 |
| **转录组学** | RNA (mRNA/ncRNA) | RNA-seq (bulk) | 基因表达：何时、何处、多少 |
| **单细胞转录组学** | 单细胞 RNA | scRNA-seq (10x/Smart-seq/MERFISH) | 细胞异质性：亚群、轨迹、通讯 |
| **空间转录组学** | 空间定位 RNA | Visium/Xenium/CosMx/HDST | 空间基因表达：组织位置、微环境 |
| **蛋白组学** | 蛋白质/翻译后修饰 | LC-MS/MS | 功能执行者：丰度、修饰、互作 |
| **代谢组学** | 小分子代谢物 | MS, NMR | 生化表型：最接近可观察表型 |
| **微生物组学** | 微生物群落 DNA/RNA | 16S rRNA, 宏基因组, 宏转录组 | 共生生态：组成、功能、动态 |

---

## 二、基因组学 (Genomics)

### 研究内容
研究生物体完整的 DNA 序列，识别从单核苷酸变异 (SNP) 到大型结构变异 (SV) 的全谱遗传变异。

### 核心技术
| 技术 | 读长 | 错误率 | 应用场景 |
|------|------|--------|---------|
| Illumina (短读长) | 50-300 bp | <0.1% | WGS, WES, GWAS 主流平台 |
| PacBio HiFi | 10-25 kbp | <0.1% (CCS) | 结构变异, 单倍型定相 |
| Oxford Nanopore | 10-100+ kbp | 2-5% | 实时测序, 重复区解析 |
| 基因分型芯片 | — | <0.01% | 大规模 GWAS, PRS |

### 关键概念
- **SNP/SNV**: 单核苷酸多态性/变异
- **Indel**: 插入/缺失 (< 50 bp)
- **CNV**: 拷贝数变异
- **SV**: 结构变异 (易位、倒位、大片段缺失)
- **LD**: 连锁不平衡 (Linkage Disequilibrium)
- **MAF**: 次要等位基因频率
- **HWE**: Hardy-Weinberg 平衡

### 主要分析流程
```
FASTQ → 比对 (BWA/bowtie2) → SAM/BAM
  → 变异检测 (GATK/DeepVariant) → VCF
    → 注释 (VEP/ANNOVAR/SnpEff)
      → 关联分析 (PLINK/REGENIE/SAIGE)
        → 功能解读
```

### 关键数据库
- 1000 Genomes: 人群遗传变异参考
- gnomAD: 大规模人群等位基因频率
- ClinVar: 临床意义变异
- dbSNP: SNP 综合数据库
- GWAS Catalog: GWAS 结果汇总
- OMIM: 孟德尔遗传病

---

## 三、表观遗传学 (Epigenetics / Epigenomics)

### 研究内容
研究不改变 DNA 序列但影响基因表达的可遗传变化，包括 DNA 甲基化、组蛋白修饰、染色质可及性和染色质三维构象。

### 主要机制与检测技术

| 机制 | 对基因表达影响 | 检测技术 | 格式 |
|------|--------------|---------|------|
| DNA 甲基化 (5mC) | 启动子甲基化通常抑制转录 | WGBS, RRBS, 850K/EPIC 芯片 | BED, bedGraph, IDAT |
| 组蛋白修饰 | H3K4me3 激活, H3K27me3 抑制 | ChIP-seq | narrowPeak/broadPeak, bigWig |
| 染色质可及性 | 开放区域可被转录因子结合 | ATAC-seq, DNase-seq | narrowPeak, bigWig |
| 染色质三维构象 | 增强子-启动子环状互作 | Hi-C, HiChIP, 4C-seq | .hic, .cool, .mcool |
| 转录因子结合 | 调控基因转录 | ChIP-seq, CUT&RUN | narrowPeak, bigWig |

### 关键概念
- **CpG 岛**: CpG 二核苷酸密集区域，常位于启动子
- **DMR**: 差异甲基化区域
- **DMP**: 差异甲基化位点
- **Beta 值**: 甲基化水平 (0~1)
- **M 值**: log2(Beta/(1-Beta))，更适用于统计建模
- **ChromHMM**: 染色质状态分割模型 (15/18/25 态)
- **EWAS**: 表观基因组关联研究

### 主要分析流程
```
FASTQ → 比对 → BAM
  → ChIP-seq: MACS2 峰检测 → narrowPeak → 基序分析 (HOMER/MEME)
  → ATAC-seq: MACS2/Genrich → narrowPeak → 差异可及性 (DiffBind)
  → WGBS: Bismark/MethylDackel → 甲基化矩阵 → DMR/DMP (DSS/DMRcate)
```

### 关键数据库
- ENCODE: 功能基因组元件百科全书
- Roadmap Epigenomics: 127 种人类参考表观基因组
- BLUEPRINT: 血细胞表观基因组
- IHEC: 国际人类表观基因组联盟
- Cistrome DB: ChIP-seq/ATAC-seq 数据库
- JASPAR: 转录因子结合基序数据库

---

## 四、转录组学 (Transcriptomics)

### 研究内容
定量检测细胞/组织中全部 RNA 转录本，反映特定条件下的基因表达谱。

### 技术演进

| 技术 | 通量 | 分辨率 | 适用场景 |
|------|------|--------|---------|
| 基因表达芯片 | 低-中 | 基因水平 | 早期公共数据再分析 |
| Bulk RNA-seq | 高 | 基因/转录本水平 | 差异表达, WGCNA, GSEA |
| scRNA-seq | 高 (10x Genomics) | 单细胞 | 细胞异质性, 发育轨迹 |
| Spatial Transcriptomics | 中 (Visium/MERFISH) | 组织空间位置 | 空间表达模式 |
| Long-read RNA-seq | 低-中 | 全长转录本 | 可变剪接, 融合基因 |

### 定量指标

| 指标 | 全称 | 归一化对象 | 特点 |
|------|------|-----------|------|
| **Raw Counts** | 原始计数 | 无 | DESeq2/edgeR 输入 |
| **RPKM** | Reads Per Kilobase per Million | 基因长度 + 文库大小 | 单端 reads 标准化 |
| **FPKM** | Fragments Per Kilobase per Million | 基因长度 + 文库大小 | 双端 fragments 标准化 |
| **TPM** | Transcripts Per Million | 基因长度 + 文库大小 | 样本间可比性最佳 |
| **CPM** | Counts Per Million | 文库大小 | 不校正基因长度 |

### 差异表达分析流程
```
Raw Counts 矩阵
  → 预过滤 (低表达基因)
    → 归一化 (DESeq2: median-of-ratios / edgeR: TMM)
      → 差异检验 (负二项模型/Wald test/似然比检验)
        → 多重检验校正 (BH FDR < 0.05)
          → 下游: GSEA, ORA, WGCNA, 通路分析
```

### 关键概念
- **DEG**: 差异表达基因
- **log2FC**: log2 倍数变化
- **FDR**: 错误发现率
- **GSEA**: 基因集富集分析
- **WGCNA**: 加权基因共表达网络分析
- **eQTL**: 表达数量性状位点

### 关键数据库
- GEO: 最大的公共基因表达数据库
- GTEx: 人类多组织表达 + eQTL
- SRA: 原始测序数据存储
- Expression Atlas (EBI): 跨条件基因表达
- Recount3: 统一重处理 RNA-seq 数据
- ARCHS4: GEO/SRA 统一处理表达矩阵

---

## 五、单细胞转录组学 (Single-cell Transcriptomics)

### 研究内容
以单个细胞为分辨率研究基因表达，揭示细胞异质性、稀有细胞群体和发育轨迹，是对传统 bulk RNA-seq "平均化"局限的根本性突破。

### 核心技术

| 技术 | 细胞通量 | 特点 |
|------|---------|------|
| **10x Genomics Chromium** | 500-10,000/样本 | 主流微滴平台, 3'/5' 端捕获 |
| **Smart-seq2 / Smart-seq3** | 100-1,000/板 | 全长转录本覆盖, 更好的基因检出 |
| **Parse Biosciences** | 10,000-100,000 | 超大通量组合 barcoding |
| **10x Flex (Fixed RNA)** | 10,000-1,000,000 | 固定样本, 高通量, 可冻存 |
| **BD Rhapsody** | 1,000-10,000 | 微孔板平台 |
| **CITE-seq** | 同上 | scRNA-seq + 表面蛋白 (ADT) |
| **10x Multiome** | 1,000-10,000 | scRNA-seq + scATAC-seq (同一细胞) |

### 关键概念
- **UMI** (Unique Molecular Identifier): 消除 PCR 重复, 获得绝对计数
- **Doublet/Multiplet**: 一个液滴含多个细胞, 需检测和过滤
- **Dropout**: 基因未检出 (转录本捕获效率 ~10-20%), 导致高稀疏度 (70-95% 零值)
- **Cell Barcode**: 10x 条形码格式 `GEM_Well-1` (如 `AAACCCAAGAAACTCA-1`)
- **Clustering**: 基于基因表达相似性分组细胞 (Louvain/Leiden)
- **Cell Type Annotation**: 使用已知标志物 (marker gene) 自动/手动标注
- **Trajectory/Pseudotime**: 沿发育/分化过程的拟时间排序 (RNA velocity, Slingshot, Monocle)
- **Batch Effect**: 技术性变异的校正 (Harmony, scVI, Seurat CCA)

### 主要分析流程
```
Cell Ranger (mkfastq → count)
  → filtered_feature_bc_matrix/ (mtx + barcodes + features)
    → Seurat / scanpy:
      QC (nCount, nFeature, %mito) → 归一化 → HVG 选择
        → PCA → UMAP/t-SNE → 聚类 → 细胞类型标注
          → 差异表达 (pseudobulk/wilcox) → 功能富集
            → 拟时序 (RNA velocity / Monocle 3)
              → 细胞通讯 (CellChat / NicheNet)
```

### 关键数据库
- **Cellxgene (CZ CELLxGENE)**: 最大 scRNA-seq 数据门户，数万个标准化 h5ad
- **Human Cell Atlas**: 人类所有细胞类型参考图谱
- **Single Cell Portal (Broad)**: 单细胞数据集集合
- **Tabula Sapiens**: 15 器官人类单细胞参考
- **PanglaoDB**: 小鼠+人类 scRNA-seq 标志物数据库
- **SCEA (EBI)**: 单细胞表达图谱

### 核心文件格式
| 格式 | 用途 | 详见 |
|------|------|------|
| Cell Ranger MEX (mtx/barcodes/features) | 10x 标准输出 | `formats/10_single_cell_spatial_formats.md` |
| h5ad (AnnData) | Python scanpy 核心格式 | `formats/10_single_cell_spatial_formats.md` |
| Seurat/rds | R Seurat 对象 | `formats/10_single_cell_spatial_formats.md` |
| Loom | HDF5 大规模格式 | `formats/10_single_cell_spatial_formats.md` |

---

## 六、空间转录组学 (Spatial Transcriptomics)

### 研究内容
在组织原位检测基因表达，将转录组信息与组织形态学结合。回答 "哪个细胞在组织中什么位置表达什么基因"。

### 主要技术对比

| 技术 | 分辨率 | 通量 | 原理 |
|------|--------|------|------|
| **10x Visium** | 55 μm spot (1-10 细胞) | 5,000 spots | 空间条形码捕获 + NGS |
| **Xenium (10x)** | 亚细胞 (~0.2 μm) | 数百基因 | 原位杂交 + 成像 |
| **CosMx SMI (NanoString)** | 亚细胞 (~0.2 μm) | 1,000-6,000 基因 | 原位杂交 + 成像 |
| **MERFISH (Vizgen)** | 亚细胞 (~0.1 μm) | 500-10,000 基因 | 多重误差稳健 FISH |
| **Slide-seq V2** | 10 μm bead | 50,000 beads | 微珠阵列 + NGS |
| **Stereo-seq (华大)** | 500 nm spot | 数十亿 spots | DNA 纳米球阵列 |
| **Visium HD** | 2 μm bin | 数百万 bins | 高分辨率空间条形码 |

### 关键概念
- **Spot**: 空间捕获位置 (Visium: 55 μm, 含 1-10 个细胞)
- **Spatial Domain**: 组织区域的功能区段 (使用空间聚类检测)
- **Spatially Variable Genes (SVG)**: 表达随空间位置显著变化的基因
- **Cell-Cell Communication (空间)**: 基于空间邻近性的配体-受体互作
- **Deconvolution**: 从 Visium spot 中推断细胞类型组成 (RCTD, cell2location, SPOTlight)
- **Niche/Tissue Microenvironment**: 细胞类型共定位形成的功能单位
- **Image Registration**: 组织图像与空间坐标的对齐

### 主要分析流程
```
Visium: spaceranger count
  → filtered_feature_bc_matrix/ + spatial/ (tissue_positions_list.csv + 图像)
    → Seurat (Load10X_Spatial) / squidpy (sc.read_visium)
      → QC + 归一化 → 空间特征选择 (SVG)
        → 降维 (PCA/UMAP) → 空间聚类
          → 空间细胞类型推断 (去卷积)
            → 空间邻域分析 (细胞互作)
              → 空间功能区域注释

Xenium/CosMx: 厂商管线
  → SpatialData (Python) / SpatialExperiment (R)
    → 转录本坐标 → 细胞分割 → 表达矩阵
      → 单细胞空间分析
```

### 关键数据库
- **SpatialDB**: 空间转录组学专用数据库
- **10x Genomics Datasets**: Visium/Xenium 官方示例
- **SpatialLIBD**: 人类脑 Visium + snRNA-seq 示例数据 (Bioconductor)
- **Human Cell Atlas (Spatial)**: 空间单细胞参考图谱
- **Allen Brain Atlas (MERFISH)**: 小鼠全脑空间转录组

### 核心文件格式
| 格式 | 用途 | 详见 |
|------|------|------|
| Visium spatial/ | 空间坐标 + 组织图像 | `formats/10_single_cell_spatial_formats.md` |
| Xenium Parquet | 亚细胞转录本定位 | `formats/10_single_cell_spatial_formats.md` |
| SpatialExperiment (rds) | R 空间数据标准 | `formats/10_single_cell_spatial_formats.md` |
| SpatialData Zarr | Python 多模态空间框架 | `formats/10_single_cell_spatial_formats.md` |

---

## 七、蛋白组学 (Proteomics)

### 研究内容
鉴定和定量细胞/组织中的全部蛋白质，包括翻译后修饰 (PTM)、蛋白复合体和蛋白-蛋白互作。

### 定量方法对比

| 方法 | 原理 | 标记 | 适用场景 | 缺失值 |
|------|------|------|---------|--------|
| **LFQ** | MS1 峰面积 | 无标记 | 大规模队列 | ~20-40% |
| **TMT** | 等重标签 (16/18 plex) | 报告离子强度 | 中小批量精确比较 | <5% |
| **iTRAQ** | 等重标签 (4/8 plex) | 报告离子强度 | 较早期方法 | <5% |
| **SILAC** | 代谢标记 (重/轻氨基酸) | H/L ratio | 细胞系 | <5% |
| **DIA/SWATH** | 数据非依赖采集 | 碎片离子强度 | 高通量可重现 | <10% |

### 搜库/定量工具
| 工具 | 类型 | 特点 |
|------|------|------|
| **MaxQuant** | 开源 | LFQ/TMT, 最流行 |
| **FragPipe** | 开源 | MSFragger 引擎, 快速 |
| **Proteome Discoverer** | 商业 | Thermo 官方 |
| **Spectronaut** | 商业 | DIA 标准 |
| **DIA-NN** | 开源 | DIA 深度学习 |

### 关键概念
- **蛋白组**: 一个基因组编码的全部蛋白质
- **PTM**: 翻译后修饰 (磷酸化、乙酰化、泛素化等)
- **FDR**: 肽段/蛋白质鉴定假发现率 (通常 <1%)
- **iBAQ**: 基于强度的绝对定量
- **Protein Group**: 共享肽段的一组蛋白质

### 下游分析流程
```
proteinGroups.txt (MaxQuant)
  → 过滤 (逆库、污染物、仅修饰位点)
    → log2 转换 + 缺失值过滤/插补
      → 差异蛋白分析 (limma/DEP/proDA)
        → 通路富集 (KEGG/Reactome)
          → PPI 网络 (STRING)
```

### 关键数据库
- PRIDE: 最大蛋白组学数据存储库
- ProteomeXchange: 蛋白组学数据联盟
- CPTAC: 临床肿瘤蛋白组分析
- Human Protein Atlas: 蛋白表达与定位
- UniProt: 蛋白质序列与功能
- STRING: 蛋白-蛋白互作

---

## 八、代谢组学 (Metabolomics)

### 研究内容
检测生物样本中全部小分子代谢物 (<1,500 Da)，包括糖类、氨基酸、核苷酸、脂质等。**代谢组是最接近表型的组学层。**

### 两大策略

| 策略 | 说明 | 优势 | 局限 |
|------|------|------|------|
| **非靶向 (Untargeted)** | 尽可能多检测代谢物特征 | 发现新生物标志物 | 鉴定困难, 半定量 |
| **靶向 (Targeted)** | 针对已知代谢物标准品定量 | 绝对定量, 高灵敏度 | 覆盖范围有限 |

### 检测平台
| 平台 | 检测对象 | 灵敏度 | 特点 |
|------|---------|--------|------|
| **LC-MS** | 极性/非挥发性代谢物 | 高 | 最常用, 覆盖面广 |
| **GC-MS** | 挥发性/衍生化代谢物 | 高 | 数据库成熟 (NIST) |
| **NMR** | 所有含氢代谢物 | 低-中 | 无损, 高重现性 |
| **CE-MS** | 极性/离子性代谢物 | 极高 | 适合单细胞 |

### 代谢物鉴定水平 (MSI)
| Level | 标准 |
|-------|------|
| **1** | 与标准品 RT + MS/MS 匹配确认 |
| **2** | 与数据库 MS/MS 谱图匹配 |
| **3** | 推定性 (精确质量 + 同位素分布) |
| **4** | 未知 (仅 m/z + RT) |

### 关键概念
- **QC 样本**: 混合质控，评估仪器稳定性
- **RSD**: 相对标准偏差 (<30% 可保留)
- **VIP**: 变量投影重要性 (PLS-DA)
- **m/z**: 质荷比
- **RT**: 保留时间

### 下游分析流程
```
峰检测 (XCMS/MZmine)
  → 峰对齐 + 填充缺失
    → 归一化 (内标/PQN/VSN)
      → 单变量: t-test + fold change
      → 多变量: PCA, PLS-DA, OPLS-DA
        → 代谢物鉴定 (SIRIUS/GNPS)
          → 通路富集 (MetPA/MSEA)
```

### 关键数据库
- MetaboLights (EBI): 最大代谢组学数据库
- Metabolomics Workbench (NIH): 数据与实验方案
- HMDB: 人类代谢组综合数据库
- GNPS: 分子网络与谱图库
- KEGG: 代谢通路参考
- LipidMaps: 脂质分类与标准

---

## 九、微生物组学 (Microbiomics)

### 研究内容
研究宿主或环境微生物群落的组成、功能和动态变化。

### 核心方法

| 方法 | 靶标 | 分辨率 | 提供信息 |
|------|------|--------|---------|
| **16S rRNA** | V3-V4/V3-V5 可变区 | 属水平 | 群落组成, Alpha/Beta 多样性 |
| **ITS** | ITS1/ITS2 区间 | 种水平 | 真菌群落组成 |
| **宏基因组 (Shotgun)** | 全 DNA | 种/株水平 | 组成 + 功能基因 |
| **宏转录组** | 全 RNA | 种水平 + 活性 | 活跃基因表达 |
| **宏蛋白组** | 全蛋白 | 功能层面 | 实际执行功能 |
| **宏代谢组** | 代谢物 | 功能输出 | 微生物-宿主代谢互作 |

### 关键指标

| 指标 | 类型 | 说明 |
|------|------|------|
| **Shannon Index** | Alpha 多样性 | 丰富度 + 均匀度 |
| **Chao1** | Alpha 多样性 | 估计物种总丰富度 |
| **Observed OTUs** | Alpha 多样性 | 观察到的 OTU 数 |
| **Faith's PD** | Alpha 多样性 | 谱系多样性 |
| **Bray-Curtis** | Beta 多样性 | 基于丰度的群落差异 |
| **UniFrac** | Beta 多样性 | 基于系统发育的群落差异 |
| **Weighted UniFrac** | Beta 多样性 | 考虑丰度的 UniFrac |
| **PCoA/NMDS** | 降维可视化 | 低维表示群落相似性 |

### 关键概念
- **OTU**: 操作分类单元 (通常 97% 相似度)
- **ASV**: 扩增子序列变体 (DADA2/deblur, 单碱基分辨率)
- **MAG**: 宏基因组组装基因组
- **LEfSe**: 线性判别分析效应大小
- **ANCOM-BC**: 基于偏差校正的微生物组成分析

### 主要分析流程
```
FASTQ → 质控 (fastp/cutadapt)
  → 16S: DADA2/QIIME2 → ASV/OTU 表 + 代表序列 + 系统发育树
    → Alpha/Beta 多样性
      → 差异丰度 (ANCOM-BC/DESeq2/ALDEx2)
        → 功能预测 (PICRUSt2/Tax4Fun)
  → 宏基因组: 组装 (MEGAHIT/metaSPAdes) → 分箱 (MetaBAT/CONCOCT) → MAGs
    → 基因预测 → 功能注释 (eggNOG/KEGG)
```

### 关键数据库
- HMP (NIH): 人体微生物组计划
- MGnify (EBI): 微生物组基因组目录
- Greengenes2 / SILVA / GTDB: 16S 参考数据库
- Earth Microbiome Project: 全球微生物组
- gutMGene: 肠道微生物-宿主基因互作

---

## 十、多组学整合 (Multi-Omics Integration)

### 整合策略

| 策略 | 描述 | 代表方法 |
|------|------|---------|
| **水平整合** | 同组学跨队列 meta 分析 | Meta-analysis, mega-analysis |
| **垂直整合** | 不同组学层之间关联 | MOFA, DIABLO, SGCCA |
| **网络整合** | 基于互作网络的整合 | SNF, WGCNA, NetICS |
| **知识驱动** | 基于通路/本体的整合 | GSEA, PARADIGM, Pathifier |

### 核心方法

| 方法 | 类型 | 工具 | 核心思想 |
|------|------|------|---------|
| **MOFA** | 无监督 | MOFA2 (R/Python) | 多组学因子分析 |
| **DIABLO** | 有监督 | mixOmics (R) | 稀疏判别 + 特征选择 |
| **SGCCA** | 有监督 | RGCCA (R) | 稀疏广义典型相关分析 |
| **SNF** | 无监督 | SNFtool (R) | 相似性网络融合 |
| **iClusterPlus** | 无监督 | iClusterPlus (R) | 联合隐变量聚类 |
| **JIVE** | 无监督 | r.jive (R) | 联合+个体变异分解 |

### 关键挑战
- **数据异构性**: 不同平台和实验室的技术变异
- **样本对齐**: 同一患者需有全部组学数据
- **维度灾难**: 数万特征 × 数百样本
- **缺失值**: 并非每个样本都有全部组学数据
- **标准化**: 跨组学尺度统一 (Z-score, 分位数归一化)
- **生物学解释**: 从统计关联到因果推断

---

## 十一、分析工具生态系统

### 通用编程语言与包

| 语言 | 核心包 | 适用领域 |
|------|--------|---------|
| **R/Bioconductor** | DESeq2, edgeR, limma, Seurat, mixOmics | 统计分析与可视化 |
| **Python** | scanpy, pydeseq2, biotite, statsmodels | 机器学习与大规模处理 |
| **SAS** | PROC LIFETEST, PROC PHREG, PROC MIXED | 临床试验统计分析 |
| **Shell/Pipeline** | samtools, bedtools, bcftools, fastp | 数据预处理与格式转换 |

### 在线分析平台

| 平台 | 功能 | 网址 |
|------|------|------|
| **MetaboAnalyst** | 代谢组学一站化分析 | metaboanalyst.ca |
| **MicrobiomeAnalyst** | 微生物组分析 | microbiomeanalyst.ca |
| **cBioPortal** | 肿瘤多组学可视化 | cbioportal.org |
| **UCSC Xena** | 泛癌多组学浏览器 | xena.ucsc.edu |
| **Galaxy** | 通用生物信息学工作流 | usegalaxy.org |
| **GenePattern** | 基因组分析模块 | genepattern.broadinstitute.org |

---

## 十二、关键数据库速查

| 数据库 | 全称 | 类型 | 网址 |
|--------|------|------|------|
| **NCBI** | National Center for Biotechnology Information | 综合中心 | ncbi.nlm.nih.gov |
| **EBI/EMBL-EBI** | European Bioinformatics Institute | 综合中心 | ebi.ac.uk |
| **GEO** | Gene Expression Omnibus | 转录组 | ncbi.nlm.nih.gov/geo |
| **SRA** | Sequence Read Archive | 原始测序 | ncbi.nlm.nih.gov/sra |
| **TCGA** | The Cancer Genome Atlas | 癌症多组学 | portal.gdc.cancer.gov |
| **GTEx** | Genotype-Tissue Expression | 表达+eQTL | gtexportal.org |
| **ENCODE** | Encyclopedia of DNA Elements | 表观组 | encodeproject.org |
| **PRIDE** | PRoteomics IDEntifications | 蛋白组 | ebi.ac.uk/pride |
| **MetaboLights** | — | 代谢组 | ebi.ac.uk/metabolights |
| **HMDB** | Human Metabolome Database | 代谢组 | hmdb.ca |
| **UniProt** | Universal Protein Resource | 蛋白 | uniprot.org |
| **Ensembl** | — | 基因组 | ensembl.org |
| **HMP** | Human Microbiome Project | 微生物组 | hmpdacc.org |
| **cBioPortal** | — | 癌症可视化 | cbioportal.org |
| **ClinVar** | — | 临床变异 | ncbi.nlm.nih.gov/clinvar |
| **gnomAD** | Genome Aggregation Database | 人群频率 | gnomad.broadinstitute.org |
| **STRING** | — | 蛋白互作 | string-db.org |
| **KEGG** | Kyoto Encyclopedia of Genes and Genomes | 通路 | genome.jp/kegg |
| **Reactome** | — | 通路 | reactome.org |
| **GWAS Catalog** | — | GWAS 结果 | ebi.ac.uk/gwas |
| **PDB** | Protein Data Bank | 蛋白结构 | rcsb.org |
| **AlphaFold DB** | — | 预测结构 | alphafold.ebi.ac.uk |

---

## 更新日志

- **2025-06-25**: 初始版本，覆盖 7 大组学 + 多组学整合 + 工具生态 + 数据库速查
