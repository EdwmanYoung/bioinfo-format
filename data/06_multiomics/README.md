# Multi-Omics Integration Test Dataset — README

## 目录概览

本目录包含多组学整合测试数据集，涵盖 TCGA BRCA、MLOmics 泛癌、CancerMOBI-Bench 基准数据集、COPD 多组学，来源于 TCGA (NCI GDC)、MLOmics (GitHub)、CancerMOBI-Bench (Zenodo)、wangzlab/COPD_multiomics (GitHub)。

**文件总数**: 93 | **总大小**: ~770 MB | **项目数**: 6

### 目录结构

```
06_multiomics/
├── README.md
├── cancermobi_manifest.txt
├── tcga_brca_standalone/              (5 files — MLOmics TCGA BRCA)
├── mlomics_pancancer/                 (3 files — MLOmics Pan-cancer)
├── cancermobi_tcga_drug_response/     (10 files — CancerMOBI-Bench TCGA)
├── cancermobi_synthetic_intersim/     (24 files — InterSIM synthetic)
├── cancermobi_intersim_ref_values/    (10 files — InterSIM reference)
├── cancermobi_bk_set/                 (9 files — Background knowledge)
├── cancermobi_string_ppi/             (1 file — STRING PPI)
├── breast_tcga_rda/                   (1 file — R data)
└── copd_multiomics/                   (30 files — COPD multi-omics)
```

---

## 一、按项目归类

### 项目 1: TCGA BRCA 多组学 (独立来源)
**文件夹**: `tcga_brca_standalone/`  
**来源**: MLOmics | **根路径**: `https://github.com/SxZhangMaker/MLOmics`

| 文件 | 大小 | 模态 | 样本 | 特征 |
|------|------|------|------|------|
| `tcga_brca_standalone/mrna.csv` | 31.9 MB | mRNA 表达 | 988 | 2,000 基因 |
| `tcga_brca_standalone/mirna_raw.csv` | 0.8 MB | miRNA 表达 | 988 | 184 miRNA |
| `tcga_brca_standalone/protein.csv` | 1.0 MB | 蛋白表达 (RPPA) | 379 | 142 蛋白 |
| `tcga_brca_standalone/clinical.csv` | 2.6 MB | 临床数据 | 989 | 217 临床变量 |
| `tcga_brca_standalone/subtype.txt` | 8.7 KB | PAM50 亚型 | 989 | LumA/LumB/Her2/Basal/Normal |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **癌种** | BRCA (乳腺癌) |
| **mRNA/miRNA 一致性** | 988/988 完全匹配 |
| **蛋白子集** | 379 样本 (RPPA) |
| **格式** | CSV (逗号/空格分隔) |

---

### 项目 2: MLOmics 泛癌
**文件夹**: `mlomics_pancancer/`  
**来源**: MLOmics | **根路径**: `https://github.com/SxZhangMaker/MLOmics`

| 文件 | 大小 | 模态 | 样本 | 特征 |
|------|------|------|------|------|
| `mlomics_pancancer/Pan-cancer_mRNA.csv` | 317.7 MB | mRNA 表达 | 8,314 | 3,217 基因 |
| `mlomics_pancancer/Pan-cancer_miRNA.csv` | 59.0 MB | miRNA 表达 | 8,314 | 383 miRNA |
| `mlomics_pancancer/Pan-cancer_label_num.csv` | 29.9 KB | 癌种标签 | 8,314 | 33 癌种 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **覆盖** | 33 癌种 (TCGA) |
| **基因数** | 3,217 (已验证全部唯一) |

---

### 项目 3: CancerMOBI-Bench TCGA 药物反应
**文件夹**: `cancermobi_tcga_drug_response/`  
**来源**: CancerMOBI-Bench (Zenodo) | **根路径**: `https://zenodo.org/api/records/17993142`

| 文件 | 大小 | 说明 |
|------|------|------|
| `cancermobi_.../cancermobi_TCGA_drug_response_Cisplatin-BLCA_*.pkl` | 45.7 MB | BLCA 顺铂药物反应 (CNV+DNAm+SNV+mRNA+miRNA) |
| `cancermobi_.../cancermobi_TCGA_drug_response_Temozolomide-LGG_*.pkl` | 85.8 MB | LGG 替莫唑胺药物反应 (5 模态) |
| `cancermobi_.../cancermobi_TCGA_sample_info.tsv` | 1.0 MB | TCGA 样本信息 |
| `cancermobi_.../cancermobi_TCGA_mRNA_gene_list.csv` | 2.3 MB | mRNA 基因列表 |
| `cancermobi_.../cancermobi_TCGA_hgnc_complete_set.txt` | 15.8 MB | HGNC 完整基因集 |
| `cancermobi_.../cancermobi_TCGA_TCGA_cpg2gene_mapping.csv` | 19.4 MB | CpG 到基因映射 |
| `cancermobi_.../cancermobi_TCGA_TCGA_miRNA2gene_mapping.csv` | 26.4 MB | miRNA 到基因映射 |
| `cancermobi_.../cancermobi_TCGA_TCGA_protein2gene_mapping.csv` | 0.02 MB | 蛋白到基因映射 |
| `cancermobi_.../cancermobi_TCGA_TCGA_drug_info_fromDing2016.csv` | 0.3 MB | 药物信息 |
| `cancermobi_.../cancermobi_TCGA_drug_name_standardization_fromDing2016.csv` | 0.01 MB | 药物名称标准化 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **数据格式** | Python pickle (协议4) 用于 drug response PKL |
| **模态** | CNV + DNAm + SNV + mRNA + miRNA |

---

### 项目 4: CancerMOBI-Bench 合成数据 (InterSIM)
**文件夹**: `cancermobi_synthetic_intersim/` (24 files: 6 shift × 4 文件)  
**文件夹**: `cancermobi_intersim_ref_values/` (10 files)

| 子目录 | 文件数 | 说明 |
|--------|--------|------|
| `cancermobi_synthetic_intersim/` | 24 | 6 shift (0.5-5) × 4 files (_data, _label, _bk, _splits), n=100, BRCA-ref |
| `cancermobi_intersim_ref_values/` | 10 | 参考值: CpG 映射, 表达/甲基化/蛋白相关性, 均值/标准差 |

| 属性 | 值 |
|------|------|
| **物种** | Synthetic (Human BRCA 参考) |
| **样本** | n=100 per shift |
| **shift 范围** | 0.5, 1, 2, 3, 4, 5 (效应大小) |
| **模态** | 甲基化 + mRNA 表达 + 蛋白 |

---

### 项目 5: CancerMOBI-Bench 背景知识集
**文件夹**: `cancermobi_bk_set/`

| 文件 | 说明 |
|------|------|
| `cancermobi_.../cancermobi_bk_set_processed_drug_bks.csv` | 药物背景知识 (4.3 MB) |
| `cancermobi_.../cancermobi_bk_set_processed_drug_response_task_bks.csv` | 药物反应任务定义 |
| `cancermobi_.../cancermobi_bk_set_processed_prog_bks.csv` | 预后背景知识 |
| `cancermobi_.../cancermobi_bk_set_processed_survival_task_bks.csv` | 生存分析任务定义 (8 行) |
| `cancermobi_.../cancermobi_bk_set_raw_cgi_cgi_biomarkers_latest.tsv` | CGI 生物标志物 |
| `cancermobi_.../cancermobi_bk_set_raw_civic_01-June-2025-ClinicalEvidenceSummaries.tsv` | CIViC 临床证据 (June 2025) |
| `cancermobi_.../cancermobi_bk_set_raw_oncokb_oncokb_biomarker_diagnostic.tsv` | OncoKB 诊断标志物 |
| `cancermobi_.../cancermobi_bk_set_raw_oncokb_oncokb_biomarker_prognostic.tsv` | OncoKB 预后标志物 |
| `cancermobi_.../cancermobi_bk_set_raw_oncokb_oncokb_biomarker_therapeutic.tsv` | OncoKB 治疗标志物 |

---

### 项目 6: STRING PPI 网络
**文件夹**: `cancermobi_string_ppi/`

| 文件 | 大小 | 说明 |
|------|------|------|
| `cancermobi_.../cancermobi_STRING_PPI_data_topology_filtered0.7.csv` | 11.8 MB | STRING 蛋白互作网络, 置信度 >0.7 拓扑过滤 |

---

### 项目 7: Breast TCGA R 数据
**文件夹**: `breast_tcga_rda/`

| 文件 | 大小 | 说明 |
|------|------|------|
| `breast_tcga_rda/breast.TCGA.rda` | 0.7 MB | R 二进制数据 (TCGA 乳腺多组学) |

### 项目 8: COPD 多组学 (气道微生物-宿主互作)
**文件夹**: `copd_multiomics/`  
**来源**: wangzlab/COPD_multiomics | **参考**: Yan et al. 2022 *Nature Microbiology*

| 子目录 | 文件数 | 说明 |
|------|--------|------|
| `copd_multiomics/metagenome/` | 3 | 气道宏基因组: 物种分类 (4,835), KO功能 (6,679), KEGG模块 (463) |
| `copd_multiomics/transcriptome/` | 4 | 宿主转录组: 表达计数 (22,434), WGCNA模块 (498) |
| `copd_multiomics/proteome/` | 3 | 痰液+血清蛋白组 (282 蛋白 × 59 样本) |
| `copd_multiomics/metabolome/` | 6 | 代谢组: 原始+标准化丰度 (~1,670), WGCNA模块 (129) |
| `copd_multiomics/integration/` | 13 | 多组学整合: WGCNA eigengene, KEGG模块得分, GMT/GCT |
| `copd_multiomics/metadata.txt` | 1 | 样本元数据 (135 样本 × 22 临床变量) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **疾病** | COPD (慢性阻塞性肺疾病) |
| **样本数** | 135 (宏基因组), 130 (转录组), 59 (蛋白组), 129 (代谢组) |
| **平台** | 宏基因组 (Illumina), LC-MS (代谢组), DIA-MS (蛋白组) |
| **格式** | TSV (tab分隔), GCT, GMT, KEG |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| MLOmics | tcga_brca_standalone, mlomics_pancancer | 8 | ~412 MB |
| CancerMOBI-Bench | cancermobi_* (5 folders) | 54 | ~325 MB |
| wangzlab/COPD | copd_multiomics | 30 | ~32 MB |
| 其他 | breast_tcga_rda | 1 | ~0.7 MB |

## 三、数据模态分布

| 模态 | 所在项目 |
|------|---------|
| mRNA 表达 | tcga_brca, mlomics_pancancer, cancermobi_synthetic, copd_multiomics |
| miRNA 表达 | tcga_brca, mlomics_pancancer |
| 蛋白表达 | tcga_brca (RPPA), copd_multiomics (DIA-MS, 痰液+血清) |
| DNA 甲基化 | cancermobi_tcga (CpG 映射), cancermobi_synthetic |
| CNV + SNV | cancermobi_tcga (drug response PKL) |
| 宏基因组 | copd_multiomics (物种分类 + KEGG功能) |
| 代谢组 | copd_multiomics (LC-MS, ~1,670 特征) |
| 临床/生存 | tcga_brca, cancermobi_bk_set, copd_multiomics |
| 药物反应 | cancermobi_tcga |
| 背景知识 | cancermobi_bk_set (CGI + CIViC + OncoKB) |
| PPI 网络 | cancermobi_string_ppi |

## 四、格式说明

| 格式 | 项目 | 说明 |
|------|------|------|
| CSV (逗号) | tcga_brca (mrna, mirna, clinical) | 标准 CSV |
| CSV (空格) | tcga_brca (protein, subtype) | 空格分隔 |
| TSV | cancermobi_tcga (sample_info, bk_set), copd_multiomics | tab 分隔 |
| GCT | copd_multiomics (integration) | Gene Cluster Text v1.2 |
| GMT | copd_multiomics (integration) | Gene Matrix Transposed (基因集) |
| KEG | copd_multiomics (integration) | KEGG KO 层级 Markup |
| Python pickle | cancermobi_tcga (drug_response) | pickle 协议4, 含 dict |
| R data (.rda) | breast_tcga_rda | R 二进制格式 |

## 五、用于下游分析

### 多组学整合
- **tcga_brca_standalone** — mRNA + miRNA + 蛋白 + 临床 + PAM50 亚型 (多模态生存预测)
- **mlomics_pancancer** — 33 癌种跨癌种比较 (3,217 基因 × 383 miRNA)

### 药物反应预测
- **cancermobi_tcga_drug_response** — CNV+DNAm+SNV+mRNA+miRNA → 药物敏感性 (PKL)

### 合成数据基准
- **cancermobi_synthetic_intersim** — 6 个效应大小, 多组学方法验证

### 生物标志物
- **cancermobi_bk_set** — CIViC + OncoKB + CGI 已知生物标志物

### COPD 多组学整合
- **copd_multiomics** — MetaG→MetaB→HostT→HostP 链式中介分析
- **copd_multiomics/integration** — WGCNA 共表达模块, KEGG 功能富集 (GSEA), random forest

## 六、已知限制

- **来源分离**: tcga_brca_standalone + mlomics_pancancer 来自 MLOmics; cancermobi_* 来自 CancerMOBI-Bench; copd_multiomics 来自 wangzlab (不同预处理管道, 不可直接合并)
- **样本量差异**: tcga_brca mRNA/miRNA 988 vs 蛋白 379; COPD 蛋白组仅 59 样本
- **Pickle 依赖**: cancermobi drug response PKL 需 Python 读取
- **R data**: breast.TCGA.rda 需 R 环境加载
- **COPD 设计**: 横截面, 无法推断因果关系 (mediation 仅统计关联)

## 七、数据来源参考

| 来源 | 根URL | 项目文件夹 |
|------|------|----------|
| [MLOmics](https://github.com/SxZhangMaker/MLOmics) | `https://github.com/SxZhangMaker/MLOmics` | tcga_brca_standalone, mlomics_pancancer |
| [CancerMOBI-Bench](https://zenodo.org/records/17993142) | `https://zenodo.org/api/records/17993142/files/data.zip/content` | cancermobi_* (5 folders) |
| [COPD_multiomics](https://github.com/wangzlab/COPD_multiomics) | `https://github.com/wangzlab/COPD_multiomics` | copd_multiomics |
| [TCGA (NCI GDC)](https://portal.gdc.cancer.gov/) | `https://portal.gdc.cancer.gov/` | 原始数据来源 |

### 各项目完整下载链接

```
# MLOmics
https://github.com/SxZhangMaker/MLOmics

# CancerMOBI-Bench
https://zenodo.org/api/records/17993142/files/data.zip/content

# COPD Multi-Omics (Yan et al. 2022)
https://github.com/wangzlab/COPD_multiomics

# TCGA 原始数据
https://portal.gdc.cancer.gov/
```

## 八、下载代码 (Download Commands)

以下命令可从原始来源下载所有多组学数据文件。

### TCGA BRCA (MLOmics)

```bash
mkdir -p tcga_brca_standalone

# 从 MLOmics GitHub 仓库下载 CSV 文件
BASE="https://raw.githubusercontent.com/SxZhangMaker/MLOmics/main/data"

curl -L -o "tcga_brca_standalone/mrna.csv"        "${BASE}/mrna.csv"
curl -L -o "tcga_brca_standalone/mirna_raw.csv"   "${BASE}/mirna_raw.csv"
curl -L -o "tcga_brca_standalone/protein.csv"      "${BASE}/protein.csv"
curl -L -o "tcga_brca_standalone/clinical.csv"     "${BASE}/clinical.csv"
curl -L -o "tcga_brca_standalone/subtype.txt"      "${BASE}/subtype.txt"
```

### MLOmics 泛癌

```bash
mkdir -p mlomics_pancancer

curl -L -o "mlomics_pancancer/Pan-cancer_mRNA.csv" \
  "https://raw.githubusercontent.com/SxZhangMaker/MLOmics/main/data/Pan-cancer_mRNA.csv"
curl -L -o "mlomics_pancancer/Pan-cancer_miRNA.csv" \
  "https://raw.githubusercontent.com/SxZhangMaker/MLOmics/main/data/Pan-cancer_miRNA.csv"
curl -L -o "mlomics_pancancer/Pan-cancer_label_num.csv" \
  "https://raw.githubusercontent.com/SxZhangMaker/MLOmics/main/data/Pan-cancer_label_num.csv"
```

### CancerMOBI-Bench (Zenodo)

```bash
# 下载完整 data.zip (~300 MB), 然后提取各子目录
curl -L -o "cancermobi_data.zip" \
  "https://zenodo.org/api/records/17993142/files/data.zip/content"

unzip cancermobi_data.zip -d cancermobi_temp/

# 移动到对应子目录:
mkdir -p cancermobi_tcga_drug_response
mkdir -p cancermobi_synthetic_intersim
mkdir -p cancermobi_intersim_ref_values
mkdir -p cancermobi_bk_set
mkdir -p cancermobi_string_ppi
# 按需移动文件...
rm -rf cancermobi_temp/ cancermobi_data.zip
```

### Breast TCGA R 数据 (mixOmics)

```bash
mkdir -p breast_tcga_rda

# mixOmics breast.TCGA 数据集 (需安装 R 包 mixOmics 后加载)
# install.packages("BiocManager")
# BiocManager::install("mixOmics")
# 在 R 中: data(breast.TCGA); save(data.train, data.test, file="breast.TCGA.rda")

# 备选: 从 mixOmics GitHub 下载原始 R 数据
curl -L -o "breast_tcga_rda/breast.TCGA.rda" \
  "https://github.com/mixOmicsTeam/mixOmics/raw/master/data/breast.TCGA.rda"

# COPD 多组学 (Yan et al. 2022, Nature Microbiology)
# 详⻅ copd_multiomics/README.md 中的完整下载命令
BASE="https://raw.githubusercontent.com/wangzlab/COPD_multiomics/main"
mkdir -p copd_multiomics/{metagenome,transcriptome,proteome,metabolome,integration}

# 核心数据集 (5-Datasets/)
curl -L -o "copd_multiomics/metadata.txt" "$BASE/5-Datasets/metadata.txt"
curl -L -o "copd_multiomics/metagenome/taxonomy.txt" "$BASE/5-Datasets/taxonomy.txt"
curl -L -o "copd_multiomics/metagenome/metagenome.txt" "$BASE/5-Datasets/metagenome.txt"
curl -L -o "copd_multiomics/metagenome/metagenome_module.txt" "$BASE/5-Datasets/metagenome_module.txt"
curl -L -o "copd_multiomics/transcriptome/transcriptome_count.txt" "$BASE/5-Datasets/transcriptome_count.txt"
curl -L -o "copd_multiomics/transcriptome/transcriptome_module.txt" "$BASE/5-Datasets/transcriptome_module.txt"
curl -L -o "copd_multiomics/transcriptome/transcriptome_module_assign.txt" "$BASE/5-Datasets/transcriptome_module_assign.txt"
curl -L -o "copd_multiomics/transcriptome/HostT_name_mapping.txt" "$BASE/5-Datasets/HostT_name_mapping.txt"
curl -L -o "copd_multiomics/proteome/serum_proteome.txt" "$BASE/5-Datasets/serum_proteome.txt"
curl -L -o "copd_multiomics/proteome/sputum_proteome.txt" "$BASE/5-Datasets/sputum_proteome.txt"
curl -L -o "copd_multiomics/proteome/protein_information.txt" "$BASE/5-Datasets/protein_information.txt"
curl -L -o "copd_multiomics/metabolome/metabolome_intensity.txt" "$BASE/5-Datasets/metabolome_intensity.txt"
curl -L -o "copd_multiomics/metabolome/metabolome_normalized.txt" "$BASE/5-Datasets/metabolome_normalized.txt"
curl -L -o "copd_multiomics/metabolome/metabolome_module.txt" "$BASE/5-Datasets/metabolome_module.txt"
curl -L -o "copd_multiomics/metabolome/metabolome_module_assign.txt" "$BASE/5-Datasets/metabolome_module_assign.txt"
curl -L -o "copd_multiomics/metabolome/MetaB_name_mapping.txt" "$BASE/5-Datasets/MetaB_name_mapping.txt"
curl -L -o "copd_multiomics/metabolome/compound_information.txt" "$BASE/5-Datasets/compound_information.txt"

# 整合数据集 (4-Multi-Omic Integration/datasets/)
INTEG="https://raw.githubusercontent.com/wangzlab/COPD_multiomics/main/4-Multi-Omic%20Integration/datasets"
curl -L -o "copd_multiomics/integration/metadata.txt" "$INTEG/metadata.txt"
curl -L -o "copd_multiomics/integration/1_hostT.module_eigengene.txt" "$INTEG/1_hostT.module_eigengene.txt"
curl -L -o "copd_multiomics/integration/1_metaB.module_assign.txt" "$INTEG/1_metaB.module_assign.txt"
curl -L -o "copd_multiomics/integration/1_metaB.module_eigengene.txt" "$INTEG/1_metaB.module_eigengene.txt"
curl -L -o "copd_multiomics/integration/1_metagenome-scores.gct" "$INTEG/1_metagenome-scores.gct"
curl -L -o "copd_multiomics/integration/bin_membership.txt" "$INTEG/bin_membership.txt"
curl -L -o "copd_multiomics/integration/bin_species.txt" "$INTEG/bin_species.txt"
curl -L -o "copd_multiomics/integration/cmbd2metabo.txt" "$INTEG/cmpd2metabo.txt"
curl -L -o "copd_multiomics/integration/KEGG_modules.gmt" "$INTEG/KEGG_modules.gmt"
curl -L -o "copd_multiomics/integration/KEGG_modules.tab" "$INTEG/KEGG_modules.tab"
curl -L -o "copd_multiomics/integration/ko01000.keg" "$INTEG/ko01000.keg"
curl -L -o "copd_multiomics/integration/pathway.gmt" "$INTEG/pathway.gmt"
curl -L -o "copd_multiomics/integration/protein_info.txt" "$INTEG/protein_info.txt"
```

## 九、更新日志

- **2026-06-26**: 新增 COPD 多组学数据集 (wangzlab/COPD_multiomics, 30 文件, ~32 MB)
- **2025-06-25**: 数据文件按来源归入 7 个项目文件夹
- **2025-06-25**: 确认 Pan-cancer mRNA 3,217 基因为正确版本
- **首次创建**: 下载多组学整合测试文件
