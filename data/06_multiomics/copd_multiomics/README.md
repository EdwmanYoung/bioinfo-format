# COPD Multi-Omics Test Dataset — README

## 目录概览

本目录包含 COPD (Chronic Obstructive Pulmonary Disease) 多组学测试数据集，来源于 Yan et al. 2022 *Nature Microbiology* 发表的气道微生物-宿主互作多组学研究。

**文件总数**: 30 | **总大小**: ~32 MB | **组学类型**: 4 + 整合

### 目录结构

```
copd_multiomics/
├── README.md
├── metadata.txt                         (样本元数据: 135 样本 × 22 列)
├── metagenome/                          (3 files — 气道宏基因组)
│   ├── taxonomy.txt                     (物种分类丰度)
│   ├── metagenome.txt                   (KEGG 功能基因丰度)
│   └── metagenome_module.txt            (KEGG 模块丰度)
├── transcriptome/                       (4 files — 宿主转录组)
│   ├── transcriptome_count.txt          (宿主基因表达计数)
│   ├── transcriptome_module.txt         (WGCNA 模块 eigengene)
│   ├── transcriptome_module_assign.txt  (基因→模块分配)
│   └── HostT_name_mapping.txt          (模块名称映射)
├── proteome/                            (3 files — 痰液+血清蛋白组)
│   ├── sputum_proteome.txt              (痰液蛋白表达)
│   ├── serum_proteome.txt               (血清蛋白表达)
│   └── protein_information.txt          (蛋白质注释信息)
├── metabolome/                          (6 files — 代谢组)
│   ├── metabolome_intensity.txt         (代谢物原始强度)
│   ├── metabolome_normalized.txt        (标准化代谢物丰度)
│   ├── metabolome_module.txt            (WGCNA 模块 eigengene)
│   ├── metabolome_module_assign.txt     (代谢物→模块分配)
│   ├── MetaB_name_mapping.txt          (模块名称映射)
│   └── compound_information.txt         (化合物注释)
└── integration/                         (13 files — 多组学整合)
    ├── metadata.txt                     (整合用元数据)
    ├── 1_hostT.module_eigengene.txt     (宿主转录 WGCNA 模块)
    ├── 1_metaB.module_eigengene.txt     (代谢组 WGCNA 模块)
    ├── 1_metaB.module_assign.txt        (代谢物→模块分配)
    ├── 1_metagenome-scores.gct          (宏基因组 KEGG 模块得分)
    ├── bin_membership.txt               (基因→MAG bin 分配)
    ├── bin_species.txt                  (MAG bin→物种映射)
    ├── cmbd2metabo.txt                  (化合物→代谢物通路映射)
    ├── protein_info.txt                 (蛋白质信息)
    ├── KEGG_modules.gmt                 (KEGG 模块基因集, GMT)
    ├── KEGG_modules.tab                 (KEGG 模块注释表)
    ├── ko01000.keg                      (KEGG KO 层级结构)
    └── pathway.gmt                      (KEGG 通路基因集, GMT)
```

---

## 一、研究概述

| 属性 | 值 |
|------|------|
| **疾病** | COPD (慢性阻塞性肺疾病) |
| **研究设计** | 横截面, 病例-对照 |
| **样本数** | 135 (宏基因组), 130 (转录组), 59 (血清蛋白), 129 (代谢组) |
| **组学层** | 宏基因组 + 转录组 + 蛋白组 (痰液+血清) + 代谢组 |
| **样品类型** | 痰液 (宏基因组/转录组/痰液蛋白), 血清 (血清蛋白/代谢组) |
| **参考文献** | Yan et al. 2022, *Nature Microbiology* |
| **GitHub** | https://github.com/wangzlab/COPD_multiomics |

### 研究设计

```
气道微生态 (Airway Microbiome-Host Interaction)
    │
    ├── 宏基因组 (Metagenome)
    │   ├── 物种分类丰度 (taxonomy: ~4,800 物种/菌株)
    │   ├── KEGG 功能基因丰度 (~6,700 KOs)
    │   └── KEGG 模块定量 (463 模块)
    │
    ├── 宿主转录组 (Host Transcriptome)
    │   ├── 基因表达计数 (~22,400 基因)
    │   └── WGCNA 共表达模块 (498 模块)
    │
    ├── 蛋白质组 (Proteome)
    │   ├── 痰液蛋白 (sputum: ~280 蛋白)
    │   └── 血清蛋白 (serum: ~280 蛋白)
    │
    ├── 代谢组 (Metabolome)
    │   ├── 代谢物强度/标准化丰度 (~1,670 特征)
    │   └── WGCNA 共丰度模块 (129 模块)
    │
    └── 多组学整合 (Multi-Omic Integration)
        ├── 宏基因组→代谢组 (MetaG → MetaB) mediation
        ├── 代谢组→宿主转录组 (MetaB → HostT) mediation
        ├── 宿主转录组→宿主蛋白 (HostT → HostP) mediation
        └── 跨组学网络 (WGCNA + mediation + random forest)
```

---

## 二、文件说明

### 样本元数据

| 文件 | 大小 | 说明 |
|------|------|------|
| `metadata.txt` | 10.6 KB | 135 样本 × 22 列: SampleID, Site, Group, Age, Gender, CurrentSmoking, CAT, mMRC, GOLD, FreqExac, pre-FEV1, ICS/LABA/LAMA (用药), NUE/MO/EOS/LYM (炎症细胞), MetaG/MetaB/HostT/HostP 标记 |

### 宏基因组

| 文件 | 大小 | 行数 | 说明 |
|------|------|------|------|
| `metagenome/taxonomy.txt` | 5.1 MB | 4,835 | 物种分类丰度矩阵 (#NAME + 135 样本) |
| `metagenome/metagenome.txt` | 5.4 MB | 6,679 | KEGG KO 功能基因丰度矩阵 |
| `metagenome/metagenome_module.txt` | 776 KB | 463 | KEGG 模块定量矩阵 |

### 转录组

| 文件 | 大小 | 行数 | 说明 |
|------|------|------|------|
| `transcriptome/transcriptome_count.txt` | 9.0 MB | 22,434 | 宿主基因表达计数 (130 样本) |
| `transcriptome/transcriptome_module.txt` | 808 KB | 498 | WGCNA 模块 eigengene 值 |
| `transcriptome/transcriptome_module_assign.txt` | 372 KB | 19,735 | 基因→WGCNA 模块分配 |
| `transcriptome/HostT_name_mapping.txt` | 15 KB | 497 | 模块名称→生物学功能映射 |

### 蛋白组

| 文件 | 大小 | 行数 | 说明 |
|------|------|------|------|
| `proteome/sputum_proteome.txt` | 137 KB | 282 | 痰液蛋白丰度 (59 样本) |
| `proteome/serum_proteome.txt` | 184 KB | 282 | 血清蛋白丰度 (59 样本) |
| `proteome/protein_information.txt` | 54 KB | 281 | 蛋白质 ID, 名称, 注释 |

### 代谢组

| 文件 | 大小 | 行数 | 说明 |
|------|------|------|------|
| `metabolome/metabolome_intensity.txt` | 2.6 MB | 1,673 | 代谢物原始质谱强度 (129 样本) |
| `metabolome/metabolome_normalized.txt` | 2.7 MB | 1,673 | 标准化代谢物丰度 |
| `metabolome/metabolome_module.txt` | 207 KB | 129 | WGCNA 模块 eigengene |
| `metabolome/metabolome_module_assign.txt` | 37 KB | 1,672 | 代谢物→模块分配 |
| `metabolome/MetaB_name_mapping.txt` | 4 KB | 128 | 模块名称映射 |
| `metabolome/compound_information.txt` | 415 KB | 1,672 | 化合物 ID, 名称, KEGG/STITCH 映射 |

### 多组学整合

| 文件 | 大小 | 说明 |
|------|------|------|
| `integration/metadata.txt` | 2.8 KB | 整合用元数据 (SampleID, Age, Gender, Smoking, ICS, Site, Disease) |
| `integration/1_hostT.module_eigengene.txt` | 812 KB | 宿主转录 WGCNA 模块 eigengene |
| `integration/1_metaB.module_eigengene.txt` | 208 KB | 代谢组 WGCNA 模块 eigengene |
| `integration/1_metaB.module_assign.txt` | 31 KB | 代谢物→模块分配 |
| `integration/1_metagenome-scores.gct` | 781 KB | GCT 格式宏基因组 KEGG 模块得分 |
| `integration/bin_membership.txt` | 9.3 MB | 367,437 行 — 基因→MAG bin 分配 |
| `integration/bin_species.txt` | 8 KB | 277 行 — MAG bin→物种映射 |
| `integration/cmbd2metabo.txt` | 22 KB | 化合物→代谢物通路映射表 |
| `integration/protein_info.txt` | 58 KB | 蛋白质 ID/名称/注释 |
| `integration/KEGG_modules.gmt` | 65 KB | 669 行 — KEGG 模块基因集 (GMT 格式) |
| `integration/KEGG_modules.tab` | 100 KB | KEGG 模块详细注释 |
| `integration/ko01000.keg` | 1.2 MB | KEGG KO 层级结构 (KO01000) |
| `integration/pathway.gmt` | 576 KB | 1,329 行 — KEGG 通路基因集 (GMT 格式) |

---

## 三、格式分布

| 格式 | 文件数 | 说明 |
|------|--------|------|
| TSV (tab分隔) | 27 | 丰度矩阵, 模块分配, 映射表 |
| GCT | 1 | Gene Cluster Text (GSEA 兼容) |
| GMT | 2 | Gene Matrix Transposed (基因集富集) |
| KEG | 1 | KEGG KO 层级 Markup |

---

## 四、用于下游分析

### 差异丰度分析
- `metagenome/taxonomy.txt` — 物种差异丰度 (DESeq2, ANCOM-BC)
- `metagenome/metagenome.txt` — KO 功能差异分析
- `transcriptome/transcriptome_count.txt` — 宿主差异表达基因 (DESeq2, edgeR)

### 多组学整合
- `integration/1_metagenome-scores.gct` + `integration/1_hostT.module_eigengene.txt` — 跨组学关联
- `integration/bin_species.txt` + `integration/bin_membership.txt` — MAG 物种归属与基因分配
- `integration/KEGG_modules.gmt` — 功能模块富集分析 (GSEA)
- `integration/pathway.gmt` — 通路富集分析

### WGCNA 共表达/共丰度网络
- `transcriptome/transcriptome_module*.txt` — 宿主基因共表达模块
- `metabolome/metabolome_module*.txt` — 代谢物共丰度模块

### Mediation 分析
- 数据支持 MetaG→MetaB→HostT→HostP 链式中介分析

---

## 五、格式说明

| 文件 | 格式 | 行结构 |
|------|------|--------|
| `taxonomy.txt`, `metagenome.txt`, `transcriptome_count.txt` | TSV 矩阵 | 第 1 行 `#NAME + 样本ID...`; 第 1 列为特征名 |
| `*_module.txt` (eigengene) | TSV | 行=模块, 列=样本 |
| `*_module_assign.txt` | TSV | 行=特征, 列=模块分配 |
| `serum/sputum_proteome.txt` | TSV | 行=样本 (SampleID), 列=蛋白 |
| `.gct` | GCT v1.2 | `#1.2`, 维度行, 数据矩阵 |
| `.gmt` | GMT | 每行: 基因集名 URL 基因列表... |
| `.keg` | KEGG Markup | KEGG 层级结构 (A/B/C/D 分类) |

---

## 六、已知限制

- **样本量偏小**: 痰液蛋白/血清蛋白仅 59 个共同样本
- **数据源**: 横截面设计, 无法推断因果关系 (mediation 仅统计关联)
- **平台**: 宏基因组为鸟枪法 (Illumina), 代谢组为 LC-MS, 蛋白组为 DIA-MS
- **bin_membership.txt**: 较大 (9.3 MB), 含 367K 行基因→MAG 映射

---

## 七、数据来源参考

| 项目 | URL |
|------|-----|
| **原始仓库** | https://github.com/wangzlab/COPD_multiomics |
| **论文** | Yan et al. 2022, *Nature Microbiology* |
| **数据目录** | `5-Datasets/` + `4-Multi-Omic Integration/datasets/` |

---

## 八、下载代码

```bash
# 根目录
BASE="https://raw.githubusercontent.com/wangzlab/COPD_multiomics/main"

# 样本元数据
curl -L -o "metadata.txt" "$BASE/5-Datasets/metadata.txt"

# 宏基因组
mkdir -p metagenome
curl -L -o "metagenome/taxonomy.txt" "$BASE/5-Datasets/taxonomy.txt"
curl -L -o "metagenome/metagenome.txt" "$BASE/5-Datasets/metagenome.txt"
curl -L -o "metagenome/metagenome_module.txt" "$BASE/5-Datasets/metagenome_module.txt"

# 转录组
mkdir -p transcriptome
curl -L -o "transcriptome/transcriptome_count.txt" "$BASE/5-Datasets/transcriptome_count.txt"
curl -L -o "transcriptome/transcriptome_module.txt" "$BASE/5-Datasets/transcriptome_module.txt"
curl -L -o "transcriptome/transcriptome_module_assign.txt" "$BASE/5-Datasets/transcriptome_module_assign.txt"
curl -L -o "transcriptome/HostT_name_mapping.txt" "$BASE/5-Datasets/HostT_name_mapping.txt"

# 蛋白组
mkdir -p proteome
curl -L -o "proteome/serum_proteome.txt" "$BASE/5-Datasets/serum_proteome.txt"
curl -L -o "proteome/sputum_proteome.txt" "$BASE/5-Datasets/sputum_proteome.txt"
curl -L -o "proteome/protein_information.txt" "$BASE/5-Datasets/protein_information.txt"

# 代谢组
mkdir -p metabolome
curl -L -o "metabolome/metabolome_intensity.txt" "$BASE/5-Datasets/metabolome_intensity.txt"
curl -L -o "metabolome/metabolome_normalized.txt" "$BASE/5-Datasets/metabolome_normalized.txt"
curl -L -o "metabolome/metabolome_module.txt" "$BASE/5-Datasets/metabolome_module.txt"
curl -L -o "metabolome/metabolome_module_assign.txt" "$BASE/5-Datasets/metabolome_module_assign.txt"
curl -L -o "metabolome/MetaB_name_mapping.txt" "$BASE/5-Datasets/MetaB_name_mapping.txt"
curl -L -o "metabolome/compound_information.txt" "$BASE/5-Datasets/compound_information.txt"

# 多组学整合
INTEG="https://raw.githubusercontent.com/wangzlab/COPD_multiomics/main/4-Multi-Omic%20Integration/datasets"
mkdir -p integration
curl -L -o "integration/metadata.txt" "$INTEG/metadata.txt"
curl -L -o "integration/1_hostT.module_eigengene.txt" "$INTEG/1_hostT.module_eigengene.txt"
curl -L -o "integration/1_metaB.module_assign.txt" "$INTEG/1_metaB.module_assign.txt"
curl -L -o "integration/1_metaB.module_eigengene.txt" "$INTEG/1_metaB.module_eigengene.txt"
curl -L -o "integration/1_metagenome-scores.gct" "$INTEG/1_metagenome-scores.gct"
curl -L -o "integration/bin_membership.txt" "$INTEG/bin_membership.txt"
curl -L -o "integration/bin_species.txt" "$INTEG/bin_species.txt"
curl -L -o "integration/cmbd2metabo.txt" "$INTEG/cmpd2metabo.txt"
curl -L -o "integration/KEGG_modules.gmt" "$INTEG/KEGG_modules.gmt"
curl -L -o "integration/KEGG_modules.tab" "$INTEG/KEGG_modules.tab"
curl -L -o "integration/ko01000.keg" "$INTEG/ko01000.keg"
curl -L -o "integration/pathway.gmt" "$INTEG/pathway.gmt"
curl -L -o "integration/protein_info.txt" "$INTEG/protein_info.txt"
```

## 九、更新日志

- **2026-06-26**: 从 wangzlab/COPD_multiomics 下载 30 个数据文件，按组学类型分 5 个子目录归类
