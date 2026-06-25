# Metabolomics Test Dataset — README

## 目录概览

本目录包含代谢组学测试数据集，涵盖 NMR、LC-MS、GC-MS 三种平台，来源于 MetaboLights、Metabolomics Workbench、MetaboAnalyst 三个公共数据库。

**文件总数**: 19 | **总大小**: ~17 MB | **项目数**: 12

### 目录结构

```
05_metabolomics/
├── README.md
├── proj01_human_cachexia_urine_nmr/
├── proj02_human_kidney_disease_urine_nmr/
├── proj03_bovine_diet_rumen_nmr/
├── proj04_bovine_urine_timeseries_nmr/
├── proj05_mouse_spinalcord_lcms/
├── proj06_mouse_liver_lcms_mztab/
├── proj07_arabidopsis_gcms_mztab/
├── proj08_MTBLS670_human_plasma_proteaseK_lcms/
├── proj09_MTBLS3800_covid19_plasma_lcms/
├── proj10_ST003013_escc_serum_nmr/
├── proj11_ST003014_escc_urine_nmr/
└── proj12_ST003015_escc_tissue_nmr/
```

---

## 一、按项目归类

### 项目 1: Human Cachexia Urine NMR
**文件夹**: `proj01_human_cachexia_urine_nmr/`  
**来源**: MetaboAnalyst | **引用**: Eisner R et al. DOI:10.1007/s11306-010-0232-9

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj01_human_cachexia_urine_nmr/metaboanalyst_human_cachexia.csv` | 32 KB | 代谢物浓度矩阵 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | ¹H NMR |
| **样本** | 77 尿液 |
| **特征** | 63 代谢物浓度 |
| **分组** | cachexic (47) vs control (30) |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/human_cachexia.csv` |

---

### 项目 2: Human Kidney Disease Urine NMR
**文件夹**: `proj02_human_kidney_disease_urine_nmr/`  
**来源**: MetaboAnalyst | **引用**: Psihogios NG et al. PMID:17705523

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj02_human_kidney_disease_urine_nmr/metaboanalyst_nmr_bins.csv` | 77 KB | Binned NMR 谱 (0.04 ppm 等宽) |
| `proj02_human_kidney_disease_urine_nmr/metaboanalyst_nmr_peaks.zip` | 41 KB | 50 个峰列表 CSV 文件 (分组: Healthy / Kidney_disease) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | ¹H NMR |
| **样本** | 50 尿液 |
| **特征** | 200 bins (0.22–9.98 ppm) |
| **分组** | patient (25) vs control (25), 严重肾病 |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/nmr_bins.csv` |
|        | `https://api2.xialab.ca/api/download/metaboanalyst/nmr_peaks.zip` |

---

### 项目 3: Bovine Diet Rumen NMR
**文件夹**: `proj03_bovine_diet_rumen_nmr/`  
**来源**: MetaboAnalyst | **引用**: Ametaj BN et al. DOI:10.1007/s11306-010-0227-6

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj03_bovine_diet_rumen_nmr/metaboanalyst_cow_diet.csv` | 10 KB | 代谢物浓度矩阵 |

| 属性 | 值 |
|------|------|
| **物种** | Bovine (牛) |
| **平台** | ¹H NMR |
| **样本** | 39 瘤胃液 |
| **特征** | 47 代谢物 |
| **分组** | 0% / 15% / 30% / 45% 谷物饲料 (4组) |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/cow_diet.csv` |

---

### 项目 4: Bovine Urine Time Series NMR
**文件夹**: `proj04_bovine_urine_timeseries_nmr/`  
**来源**: MetaboAnalyst | **引用**: 未发表数据

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj04_bovine_urine_timeseries_nmr/metaboanalyst_time_series.csv` | 2.8 KB | 化合物浓度矩阵 |

| 属性 | 值 |
|------|------|
| **物种** | Bovine (牛) |
| **平台** | ¹H NMR |
| **样本** | 14 尿液 (7头 × 2时间点) |
| **特征** | 32 化合物 |
| **分组** | Day1 vs Day4 (配对) |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/time_series.csv` |

---

### 项目 5: Mouse Spinal Cord LC-MS
**文件夹**: `proj05_mouse_spinalcord_lcms/`  
**来源**: MetaboAnalyst | **引用**: Saghatelian et al. PMID:15533037

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj05_mouse_spinalcord_lcms/metaboanalyst_lcms_table.csv` | 48 KB | LC-MS 峰强度矩阵 |
| `proj05_mouse_spinalcord_lcms/metaboanalyst_lcms_3col_peaks.zip` | 60 KB | 12 个 3 列峰列表 CSV (m/z, RT, intensity) |

| 属性 | 值 |
|------|------|
| **物种** | Mouse (小鼠) |
| **平台** | LC-MS |
| **样本** | 12 脊髓 |
| **特征** | 410 峰强度 (table); 3 列峰列表 (zip) |
| **分组** | WT (6) vs KO (6) |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/lcms_table.csv` |
|        | `https://api2.xialab.ca/api/download/metaboanalyst/lcms_3col_peaks.zip` |

---

### 项目 6: Mouse Liver LC-MS mzTab
**文件夹**: `proj06_mouse_liver_lcms_mztab/`  
**来源**: MetaboAnalyst | **引用**: Hartler et al. DOI:10.1038/nmeth.4470

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj06_mouse_liver_lcms_mztab/metaboanalyst_MouseLiver_negative.mzTab` | 1.4 MB | mzTab 2.0 标准格式 |

| 属性 | 值 |
|------|------|
| **物种** | Mouse (小鼠) |
| **平台** | LC-MS (LTQ Orbitrap Velos, 负离子) |
| **样本** | 15 肝脏 |
| **特征** | mzTab 定量表 (含元数据 + 蛋白/代谢物鉴定 + 定量值) |
| **分组** | 3 组小鼠肝脏 |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/MouseLiver_negative.mzTab` |

---

### 项目 7: Arabidopsis GC-MS mzTab
**文件夹**: `proj07_arabidopsis_gcms_mztab/`  
**来源**: MetaboAnalyst | **引用**: MS-DIAL mzTab 示例

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj07_arabidopsis_gcms_mztab/metaboanalyst_gcms_tms_height.mzTab` | 237 KB | mzTab 2.0 标准格式 |

| 属性 | 值 |
|------|------|
| **物种** | Arabidopsis (拟南芥) |
| **平台** | GC-MS (MS-DIAL 处理) |
| **样本** | 6 叶片 |
| **特征** | mzTab 定量表 |
| **分组** | Cont (3) vs MeKo (3) |
| **下载** | `https://api2.xialab.ca/api/download/metaboanalyst/gcms_tms_height.mzTab` |

---

### 项目 8: MTBLS670 — Human Plasma Proteinase K LC-MS
**文件夹**: `proj08_MTBLS670_human_plasma_proteaseK_lcms/`  
**来源**: MetaboLights (EBI) | **研究ID**: [MTBLS670](https://www.ebi.ac.uk/metabolights/MTBLS670)

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj08_MTBLS670_human_plasma_proteaseK_lcms/MTBLS670_POS_maf.tsv` | 562 KB | 代谢物注释文件 (MAF): 命名代谢物 + 丰度 + 数据库映射 |
| `proj08_MTBLS670_human_plasma_proteaseK_lcms/MTBLS670_sample_metadata.txt` | 4 KB | 官方样本元数据 (s_MTBLS670.txt) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens, NCBITAXON:9606) |
| **平台** | LC-MS 正离子 |
| **样本** | 19 血浆 |
| **特征** | 866 命名代谢物 (MAF); TXAM 列含 36 检测 |
| **分组** | 蛋白酶 K 处理 (10) vs 对照 (9) |
| **组织** | 血液 (blood plasma), MUG_urology |
| **下载** | `ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS670/s_MTBLS670.txt` |
|        | `ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS670/` (MAF 文件) |

---

### 项目 9: MTBLS3800 — COVID-19 Plasma LC-MS
**文件夹**: `proj09_MTBLS3800_covid19_plasma_lcms/`  
**来源**: MetaboLights (EBI) | **研究ID**: [MTBLS3800](https://www.ebi.ac.uk/metabolights/MTBLS3800)

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj09_MTBLS3800_covid19_plasma_lcms/MTBLS3800_sample_metadata.csv` | 8 KB | 172 样本临床元数据 (从 supplementary XLSX 提取) |
| `proj09_MTBLS3800_covid19_plasma_lcms/MTBLS3800_supplementary.xlsx` | 595 KB | 16 个补充表 (ANOVA, PCA, PLS-DA, 通路富集, 代谢物定量) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | LC-MS 正/负离子 |
| **样本** | 172 血浆 |
| **特征** | 16 补充表 (差异代谢物, 统计分析结果) |
| **分组** | Control (25) / Asymptomatic (28) / Mild (27) / Severe (36) / Discharged (27) / Deceased (29) |
| **研究** | COVID-19 严重程度分级血浆代谢组学 (Sci Rep 2022) |
| **下载** | `ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS3800/FILES/41598_2022_5667_MOESM2_ESM.xlsx` |

---

### 项目 10: ST003013 — ESCC Postoperative Serum NMR
**文件夹**: `proj10_ST003013_escc_serum_nmr/`  
**来源**: Metabolomics Workbench | **研究ID**: [ST003013](https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003013)

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj10_ST003013_escc_serum_nmr/ST003013_AN004946_Results.txt` | 7.3 MB | NMR bin 强度矩阵 |
| `proj10_ST003013_escc_serum_nmr/ST003013_sample_metadata.csv` | 7.6 KB | 样本元数据 (本地生成) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | ¹H NMR 600MHz |
| **样本** | 195 血清 |
| **特征** | 4,000 bins (0.5–8.5 ppm) |
| **分组** | ESCC_PostOperation (108) vs Healthy_Control (87) |
| **研究** | NMR- and MS-based omics reveal characteristic metabolome atlas... ESCC (part-Ⅱ) |

---

### 项目 11: ST003014 — ESCC Urine NMR
**文件夹**: `proj11_ST003014_escc_urine_nmr/`  
**来源**: Metabolomics Workbench | **研究ID**: [ST003014](https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003014)

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj11_ST003014_escc_urine_nmr/ST003014_AN004947_Results.txt` | 2.1 MB | NMR bin 强度矩阵 |
| `proj11_ST003014_escc_urine_nmr/ST003014_sample_metadata.csv` | 5.1 KB | 样本元数据 (本地生成) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | ¹H NMR 600MHz |
| **样本** | 147 尿液 |
| **特征** | 1,600 bins (0.5–8.5 ppm) |
| **分组** | ESCC (108) vs Healthy_Control (39) |
| **研究** | 同上 (part-Ⅲ); 含术前/术后分层 |

---

### 项目 12: ST003015 — ESCC Tissue NMR
**文件夹**: `proj12_ST003015_escc_tissue_nmr/`  
**来源**: Metabolomics Workbench | **研究ID**: [ST003015](https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003015)

| 文件 | 大小 | 说明 |
|------|------|------|
| `proj12_ST003015_escc_tissue_nmr/ST003015_AN004948_Results.txt` | 4.5 MB | NMR bin 强度矩阵 |
| `proj12_ST003015_escc_tissue_nmr/ST003015_sample_metadata.csv` | 3.6 KB | 样本元数据 (本地生成) |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | ¹H NMR 600MHz |
| **样本** | 108 组织 |
| **特征** | 4,250 bins (0.5–9.0 ppm) |
| **分组** | Tumor_Tissue (54) vs Normal_Tissue (54), 配对 |
| **研究** | 同上 (part-Ⅰ); 3 家医院收集 |

---

## 二、按来源/平台汇总

### 2.1 来源分布

| 来源 | 项目 | 文件数 | 大小 |
|------|------|--------|------|
| MetaboAnalyst | proj01–proj07 | 9 | ~2.9 MB |
| MetaboLights | proj08–proj09 | 4 | ~1.2 MB |
| Metabolomics Workbench | proj10–proj12 | 6 | ~13.4 MB |

### 2.2 平台分布

| 平台 | 项目 | 人体项目 | 动物/植物 |
|------|------|---------|----------|
| ¹H NMR | proj01,02,03,04,10,11,12 | 4 (01,02,10,11,12) | 2 (03,04) |
| LC-MS | proj05,06,08,09 | 2 (08,09) | 2 (05,06) |
| GC-MS | proj07 | 0 | 1 (07) |

### 2.3 物种分布

| 物种 | 项目 |
|------|------|
| Human | proj01, 02, 08, 09, 10, 11, 12 (7个项目) |
| Bovine | proj03, 04 (2个项目) |
| Mouse | proj05, 06 (2个项目) |
| Arabidopsis | proj07 (1个项目) |

---

## 三、研究设计类型

| 设计类型 | 项目 |
|---------|------|
| **病例-对照** | proj01 (恶病质), proj02 (肾病), proj10 (ESCC 血清), proj11 (ESCC 尿液) |
| **多组比较** | proj03 (4组饲料), proj09 (6组 COVID-19 严重度) |
| **配对设计** | proj04 (Day1/Day4), proj12 (肿瘤/正常组织) |
| **处理-对照** | proj08 (蛋白酶K处理) |
| **WT/KO 比较** | proj05 (小鼠基因敲除) |
| **多批次参考** | proj06 (3组小鼠肝脏), proj07 (Arabidopsis 处理组) |

---

## 四、格式说明

| 格式 | 项目 | 说明 |
|------|------|------|
| CSV 浓度矩阵 | proj01, 03, 04 | 行=样本, 列=代谢物, 单元格=浓度/强度 |
| CSV bin 矩阵 | proj02, 10, 11, 12 | 行=样本, 列=ppm bin, 单元格=NMR 强度 |
| 3列峰列表 (ZIP) | proj02, 05 | m/z, RT, intensity 三列格式, 每样本一个文件 |
| mzTab 2.0 | proj06, 07 | HUPO-PSI 标准, 含元数据 + 定量表 |
| MetaboLights MAF | proj08 | 代谢物注释 + 丰度 + 数据库映射 |
| XLSX 补充表 | proj09 | 16 补充表: ANOVA, PCA, PLS-DA, 通路富集 |
| 样本元数据 (TXT/CSV) | proj08, 09, 10, 11, 12 | 样本ID、分组标签、临床变量 |

---

## 五、用于下游分析

### 差异代谢物分析
- **proj01** (human_cachexia) — 两样本 t 检验/Wilcoxon (63 代谢物)
- **proj02** (nmr_bins) — 多重检验校正 (200 bins)
- **proj10/11/12** (ST003013/14/15) — 大样本量, 多平台 NMR
- **proj09** (MTBLS3800) — 多组 ANOVA + PLS-DA (172 样本, 6 组)

### 多变量统计分析
- **proj10** (ST003013, 195×4000) — PCA, PLS-DA, OPLS-DA
- **proj08** (MTBLS670 MAF, 866×36) — 代谢物聚类, 通路富集
- **proj05** (lcms_table, 410×12) — 小样本高维特征

### 时间序列/配对分析
- **proj04** (time_series) — 配对 t 检验
- **proj12** (ST003015) — 配对肿瘤/正常组织比较

### 格式转换参考
- **proj06** (MouseLiver mzTab) — mzTab → CSV/TSV 转换练习
- **proj07** (gcms_tms mzTab) — GC-MS mzTab 结构参考
- **proj02** (nmr_peaks.zip) — 峰列表合并为单个矩阵的处理流程

---

## 六、已知限制

- **物种覆盖**: 7 个人类项目 + 5 个动物/植物项目 (保留作为格式参考和分析练习)
- **ST NMR 数据**: 为 bin 强度矩阵, 不含已鉴定代谢物名称, 需下游处理
- **mzTab 文件**: 需专用解析器 (jmzTab, rzmzTab 等)
- **MW HTTP 下载**: Metabolomics Workbench 需浏览器会话下载, 不能通过 curl/wget 直接获取; ST003013/14/15 数据文件通过 MW 网页手动下载
- **MTBLS670 全特征 XLSX**: 已删除 (检测标志 1/0, 非定量值); 定量数据见 `proj08_MTBLS670_human_plasma_proteaseK_lcms/MTBLS670_POS_maf.tsv`
- **MTBLS3800**: 原始定量矩阵需从 supplementary XLSX 的 16 个表中提取; `MTBLS3800_sample_metadata.csv` 为提取的样本分组信息

---

## 七、数据来源参考

| 数据库 | 根URL | 项目文件夹 |
|--------|------|----------|
| [MetaboAnalyst](https://www.metaboanalyst.ca) | `https://api2.xialab.ca/api/download/metaboanalyst/` | proj01–proj07 |
| [MetaboLights](https://www.ebi.ac.uk/metabolights/) | `ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/` | proj08–proj09 |
| [Metabolomics Workbench](https://www.metabolomicsworkbench.org/) | `https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=` | proj10–proj12 |

### 各项目完整下载链接

```
# MetaboAnalyst API
https://api2.xialab.ca/api/download/metaboanalyst/human_cachexia.csv
https://api2.xialab.ca/api/download/metaboanalyst/nmr_bins.csv
https://api2.xialab.ca/api/download/metaboanalyst/nmr_peaks.zip
https://api2.xialab.ca/api/download/metaboanalyst/cow_diet.csv
https://api2.xialab.ca/api/download/metaboanalyst/time_series.csv
https://api2.xialab.ca/api/download/metaboanalyst/lcms_table.csv
https://api2.xialab.ca/api/download/metaboanalyst/lcms_3col_peaks.zip
https://api2.xialab.ca/api/download/metaboanalyst/MouseLiver_negative.mzTab
https://api2.xialab.ca/api/download/metaboanalyst/gcms_tms_height.mzTab

# MetaboLights EBI FTP
ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS670/
ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS3800/

# Metabolomics Workbench (浏览器下载)
https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003013
https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003014
https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003015

# 研究页面
https://www.ebi.ac.uk/metabolights/MTBLS670
https://www.ebi.ac.uk/metabolights/MTBLS3800
```

---

## 八、下载代码 (Download Commands)

以下命令可从原始来源下载所有代谢组学数据文件。

### MetaboAnalyst API (proj01–proj07)

```bash
# 项目 1: Human Cachexia Urine NMR
mkdir -p proj01_human_cachexia_urine_nmr
curl -L -o "proj01_human_cachexia_urine_nmr/metaboanalyst_human_cachexia.csv" \
  "https://api2.xialab.ca/api/download/metaboanalyst/human_cachexia.csv"

# 项目 2: Human Kidney Disease Urine NMR
mkdir -p proj02_human_kidney_disease_urine_nmr
curl -L -o "proj02_human_kidney_disease_urine_nmr/metaboanalyst_nmr_bins.csv" \
  "https://api2.xialab.ca/api/download/metaboanalyst/nmr_bins.csv"
curl -L -o "proj02_human_kidney_disease_urine_nmr/metaboanalyst_nmr_peaks.zip" \
  "https://api2.xialab.ca/api/download/metaboanalyst/nmr_peaks.zip"

# 项目 3: Bovine Diet Rumen NMR
mkdir -p proj03_bovine_diet_rumen_nmr
curl -L -o "proj03_bovine_diet_rumen_nmr/metaboanalyst_cow_diet.csv" \
  "https://api2.xialab.ca/api/download/metaboanalyst/cow_diet.csv"

# 项目 4: Bovine Urine Time Series NMR
mkdir -p proj04_bovine_urine_timeseries_nmr
curl -L -o "proj04_bovine_urine_timeseries_nmr/metaboanalyst_time_series.csv" \
  "https://api2.xialab.ca/api/download/metaboanalyst/time_series.csv"

# 项目 5: Mouse Spinal Cord LC-MS
mkdir -p proj05_mouse_spinalcord_lcms
curl -L -o "proj05_mouse_spinalcord_lcms/metaboanalyst_lcms_table.csv" \
  "https://api2.xialab.ca/api/download/metaboanalyst/lcms_table.csv"
curl -L -o "proj05_mouse_spinalcord_lcms/metaboanalyst_lcms_3col_peaks.zip" \
  "https://api2.xialab.ca/api/download/metaboanalyst/lcms_3col_peaks.zip"

# 项目 6: Mouse Liver LC-MS mzTab
mkdir -p proj06_mouse_liver_lcms_mztab
curl -L -o "proj06_mouse_liver_lcms_mztab/metaboanalyst_MouseLiver_negative.mzTab" \
  "https://api2.xialab.ca/api/download/metaboanalyst/MouseLiver_negative.mzTab"

# 项目 7: Arabidopsis GC-MS mzTab
mkdir -p proj07_arabidopsis_gcms_mztab
curl -L -o "proj07_arabidopsis_gcms_mztab/metaboanalyst_gcms_tms_height.mzTab" \
  "https://api2.xialab.ca/api/download/metaboanalyst/gcms_tms_height.mzTab"
```

### MetaboLights EBI FTP (proj08–proj09)

```bash
# 项目 8: MTBLS670 — Human Plasma LC-MS
mkdir -p proj08_MTBLS670_human_plasma_proteaseK_lcms
curl -L -o "proj08_MTBLS670_human_plasma_proteaseK_lcms/MTBLS670_POS_maf.tsv" \
  "ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS670/m_MTBLS670_lcms_mass_spectrometry_v2_maf.tsv"
curl -L -o "proj08_MTBLS670_human_plasma_proteaseK_lcms/s_MTBLS670.txt" \
  "ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS670/s_MTBLS670.txt"

# 项目 9: MTBLS3800 — COVID-19 Plasma LC-MS
mkdir -p proj09_MTBLS3800_covid19_plasma_lcms
curl -L -o "proj09_MTBLS3800_covid19_plasma_lcms/MTBLS3800_supplementary.xlsx" \
  "ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS3800/MTBLS3800_supplementary.xlsx"
# 样本元数据需从 supplementary XLSX 中提取
```

### Metabolomics Workbench (proj10–proj12, 需浏览器下载)

```bash
# Metabolomics Workbench 不支持 curl 直接下载, 需通过浏览器访问:
# ST003013: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003013
# ST003014: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003014
# ST003015: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?Mode=Study&StudyID=ST003015
# 各研究页面 → "Download" → 选择数据文件下载

# 下载后放入对应目录:
mkdir -p proj10_ST003013_escc_serum_nmr
mkdir -p proj11_ST003014_escc_urine_nmr
mkdir -p proj12_ST003015_escc_tissue_nmr
# 样本元数据已生成为各目录下的 *_metadata.csv 文件
```

## 九、更新日志

- **2025-06-25**: 数据文件按项目归入 12 个独立文件夹; README 更新路径引用
- **2025-06-25**: 删除 2 个低质量 XLSX 文件 (MTBLS670 全特征检测标志表); README 重构为按项目归类
- **2025-06-25**: 从 MetaboAnalyst API 下载全部 9 个示例数据集
- **2025-06-25**: 为 ST003013/14/15 生成样本元数据 CSV; 下载 MTBLS670 官方元数据; 下载 MTBLS3800 COVID-19 补充数据
- **2025-06-25**: 修正 ST003013/14/15 疾病标注 (子宫内膜癌 → 食管鳞状细胞癌 ESCC)
- **2025-06-25**: 添加所有文件的完整下载链接
- **首次创建**: 原始 4 个 NMR/LC-MS 文件下载
