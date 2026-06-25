# Clinical Medical Statistics Test Dataset — README

## 目录概览

本目录包含临床医学统计测试数据集，涵盖 CDISC ADaM 标准、肿瘤生存分析、GEO 临床注释、MIMIC-III 重症监护、FDA 不良事件、移植纵向数据，来源于 CDISC Pilot、GEO、MIMIC-III、FDA FAERS 等公共数据库。

**文件总数**: 20 | **总大小**: ~99 MB | **项目数**: 5

### 目录结构

```
07_clinical_stats/
├── README.md
├── cdisc_adam_pilot/                   (4 files — CDISC ADaM Pilot study)
├── fda_faers/                          (1 file — FDA adverse event reporting)
├── geo_oncology_survival/              (7 files — GEO + GBSG2 oncology survival)
├── mimic_iii_demo/                     (6 files — MIMIC-III ICU demo)
└── transplant_longitudinal/            (2 files — Kidney + Heart transplant)
```

---

## 一、按项目归类

### 项目 1: CDISC ADaM 临床试验 (CDISCPILOT01)
**文件夹**: `cdisc_adam_pilot/`  
**来源**: CDISC Pilot (PHUSE) | **根路径**: `https://github.com/phuse-org/phuse-scripts/tree/master/data/adam/cdisc`

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `cdisc_adam_pilot/cdisc_adsl_subject_level.csv` | 0.1 MB | 254 | 受试者级别 (ADSL): 人口学, 治疗组, 试验完成状态 |
| `cdisc_adam_pilot/cdisc_adae_adverse_events.csv` | 0.4 MB | 1,191 | 不良事件 (ADAE): 事件类型, 严重度, 相关性 |
| `cdisc_adam_pilot/cdisc_adlbc_lab_chemistry.csv` | 24.4 MB | 74,264 | 实验室化学 (ADLBC): 纵向实验室检查结果 |
| `cdisc_adam_pilot/cdisc_adtte_time_to_event.csv` | 0.1 MB | 254 | 时间至事件 (ADTTE): 无进展生存, 截尾指标 |

| 属性 | 值 |
|------|------|
| **设计** | 随机双盲 RCT (老年阿尔茨海默病) |
| **分组** | Placebo (85) vs Xanomeline Low Dose (84) vs Xanomeline High Dose (85) |
| **格式** | CSV (SAS 传输格式导出), 含浮点 artifact (5.4e-79 = 0) |
| **注意** | 测试数据集, 非真实临床试验 |

---

### 项目 2: FDA 不良事件报告
**文件夹**: `fda_faers/`  
**来源**: FDA FAERS | **根路径**: `https://open.fda.gov/data/faers/`

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `fda_faers/fda_faers_adverse_events.csv` | 0.1 MB | 750 | 不良事件报告, 370 种药物 |

| 属性 | 值 |
|------|------|
| **数据范围** | 2020Q1 单季度快照 |
| **记录** | 750 报告 × 370 药物 |
| **用途** | 药物安全信号检测, 不成比例分析 (PRR, ROR) |

---

### 项目 3: 肿瘤生存数据集 (GEO + GBSG2)
**文件夹**: `geo_oncology_survival/`  
**来源**: GEO (NCBI) + R 包 TH.data

| 文件 | 大小 | 患者数 | 事件率 | 研究 |
|------|------|--------|--------|------|
| `geo_oncology_survival/gbsg2_breast_cancer_survival.csv` | 0.02 MB | 686 | 56.4% RFS | 德国乳腺癌研究组 |
| `geo_oncology_survival/geo_gse7390_breast_cancer_clinical.csv` | 0.02 MB | 198 | 28.3% OS | 淋巴结阴性乳腺癌 |
| `geo_oncology_survival/geo_gse10846_dlbcl_clinical.csv` | 0.05 MB | 420 | 39.3% OS | 弥漫大 B 细胞淋巴瘤 |
| `geo_oncology_survival/geo_gse11121_breast_cancer_clinical.csv` | 0.01 MB | 200 | — | 乳腺癌 |
| `geo_oncology_survival/geo_gse25066_breast_cancer_clinical.csv` | 0.06 MB | 508 | — | 乳腺癌新辅助化疗 |
| `geo_oncology_survival/geo_gse39582_colorectal_cancer_clinical.csv` | 0.1 MB | 585 | 33.7% OS | 结直肠癌 |
| `geo_oncology_survival/lung_cancer_survival.csv` | 0.01 MB | 228 | 72.4% OS | NSCLC 生存 |

| 属性 | 值 |
|------|------|
| **物种** | Human |
| **格式** | CSV (含时间/状态 + 协变量) |
| **分析用途** | Kaplan-Meier, Cox 回归, 竞争风险模型 |

---

### 项目 4: MIMIC-III 重症监护 (Demo)
**文件夹**: `mimic_iii_demo/`  
**来源**: PhysioNet MIMIC-III Demo | **根路径**: `https://physionet.org/content/mimiciii-demo/1.4/`

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `mimic_iii_demo/mimic_patients.csv` | <0.01 MB | 100 | 患者人口学 |
| `mimic_iii_demo/mimic_admissions.csv` | 0.05 MB | 275 | 入院记录 |
| `mimic_iii_demo/mimic_icustays.csv` | 0.01 MB | 140 | ICU 停留 |
| `mimic_iii_demo/mimic_diagnoses_icd.csv` | 0.1 MB | 4,506 | ICD-9 诊断码 |
| `mimic_iii_demo/mimic_labevents.csv` | 11.7 MB | 107K | 实验室检查 |
| `mimic_iii_demo/mimic_chartevents.csv` | 61.7 MB | 669K | 床旁监护 (生命体征, 液体平衡, 用药) |

| 属性 | 值 |
|------|------|
| **样本** | 100 患者 (可公开访问的 Demo 子集) |
| **格式** | CSV |
| **用途** | ICU 时间序列, SOFA/APACHE 评分, 合并症分析 |

---

### 项目 5: 移植纵向数据
**文件夹**: `transplant_longitudinal/`

| 文件 | 大小 | 样本 | 事件率 | 说明 |
|------|------|------|--------|------|
| `transplant_longitudinal/kidney_transplant_longitudinal.csv` | 0.01 MB | 863 | 16.2% 死亡 | 肾移植后肾功能衰退 |
| `transplant_longitudinal/stanford_heart_transplants_longitudinal.csv` | 0.01 MB | 172 | 43.6% 死亡 | 心脏移植生存 |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | 纵向数据分析, 移植生存, 重复测量模型 |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| CDISC (PHUSE) | cdisc_adam_pilot | 4 | ~25 MB |
| FDA FAERS | fda_faers | 1 | ~0.1 MB |
| GEO + R packages | geo_oncology_survival | 7 | ~0.3 MB |
| MIMIC-III (PhysioNet) | mimic_iii_demo | 6 | ~73 MB |
| Transplant registries | transplant_longitudinal | 2 | ~0.02 MB |

## 三、研究设计类型

| 设计类型 | 项目 | 关键数据集 |
|---------|------|-----------|
| **RCT 临床试验** | cdisc_adam_pilot | ADSL + ADAE + ADLBC + ADTTE |
| **不良事件监测** | fda_faers | FAERS 750 报告 |
| **肿瘤生存分析** | geo_oncology_survival | 7 肿瘤数据集 (乳腺癌, DLBCL, CRC, NSCLC) |
| **重症监护纵向** | mimic_iii_demo | Chartevents + Labevents (669K+107K) |
| **移植生存** | transplant_longitudinal | 肾移植 (863) + 心脏移植 (172) |

## 四、格式说明

| 格式 | 文件示例 | 说明 |
|------|---------|------|
| CDISC ADaM CSV | `cdisc_adam_pilot/cdisc_adsl_subject_level.csv` | SAS 传输格式导出, 含浮点 artifact |
| 生存分析 CSV | `geo_oncology_survival/gbsg2_breast_cancer_survival.csv` | time + status + 协变量 |
| GEO 临床 CSV | `geo_oncology_survival/geo_gse39582_colorectal_cancer_clinical.csv` | 组织学, 分期, 突变状态, 随访 |
| MIMIC CSV | `mimic_iii_demo/mimic_chartevents.csv` | ICU 床旁监护: 生命体征, 液体平衡, 用药 |

## 五、用于下游分析

### 生存分析
- `geo_oncology_survival/gbsg2_*` — KM: 激素治疗 vs 无治疗, Cox: 年龄/肿瘤大小/分级
- `geo_oncology_survival/geo_gse10846_*` — DLBCL 总生存分析 (420 患者, 8 年随访)
- `geo_oncology_survival/lung_cancer_survival.csv` — NSCLC 高事件率 (72.4%)

### 纵向数据分析
- `cdisc_adam_pilot/cdisc_adlbc_lab_chemistry.csv` — 重复测量 ANOVA / 混合效应模型
- `transplant_longitudinal/kidney_transplant_longitudinal.csv` — 移植后肾功能衰退轨迹

### 临床试验分析
- `cdisc_adam_pilot/` — CDISC 标准全流程: 人口学 → 安全性 → 有效性评估
- `fda_faers/fda_faers_adverse_events.csv` — 药物安全信号检测

### 重症监护分析
- `mimic_iii_demo/mimic_chartevents.csv` — ICU 时间序列, SOFA/APACHE 评分
- `mimic_iii_demo/mimic_diagnoses_icd.csv` — Charlson 合并症指数

## 六、已知限制

- **CDISC SAS artifact**: 5.4e-79 应视为 0 (SAS 浮点精度)
- **GSE25066**: 引号内嵌逗号, 需 proper CSV parser
- **FDA FAERS**: 所有记录同一 received_date (2020Q1 单季度)
- **MIMIC-III Demo**: 仅 100 患者子集, 不适用于大规模流行病学分析
- **CDISC Pilot**: 测试数据集, 非真实临床试验

## 七、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [CDISC Pilot](https://github.com/phuse-org/phuse-scripts) | `https://github.com/phuse-org/phuse-scripts/tree/master/data/adam/cdisc` | cdisc_adam_pilot |
| [FDA FAERS](https://open.fda.gov/data/faers/) | `https://open.fda.gov/data/faers/` | fda_faers |
| [GEO (NCBI)](https://www.ncbi.nlm.nih.gov/geo/) | `https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSEXXXXX` | geo_oncology_survival |
| [MIMIC-III](https://physionet.org/content/mimiciii-demo/) | `https://physionet.org/content/mimiciii-demo/1.4/` | mimic_iii_demo |
| [TH.data (R)](https://CRAN.R-project.org/package=TH.data) | `https://CRAN.R-project.org/package=TH.data` | geo_oncology_survival |

### 各项目完整下载链接

```
# CDISC Pilot
https://github.com/phuse-org/phuse-scripts/tree/master/data/adam/cdisc

# FDA FAERS
https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html

# GEO 临床
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7390
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE10846
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE11121
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25066
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE39582

# MIMIC-III Demo (需 CITI 培训 + PhysioNet 账号)
https://physionet.org/content/mimiciii-demo/1.4/

# GBSG2 (R 包)
https://CRAN.R-project.org/package=TH.data
```

## 八、下载代码 (Download Commands)

以下命令可从原始来源下载所有临床医学统计数据文件。

### CDISC ADaM Pilot

```bash
mkdir -p cdisc_adam_pilot

# PHUSE CDISC Pilot 数据集 (GitHub)
BASE="https://raw.githubusercontent.com/phuse-org/phuse-scripts/master/data/adam/cdisc"

for f in adsl adae adlbc adtte; do
  curl -L -o "cdisc_adam_pilot/${f}.csv" "${BASE}/${f}.csv"
done
```

### FDA FAERS

```bash
mkdir -p fda_faers

# FDA FAERS 药物不良事件 (openFDA API)
# 2024 Q1 数据
curl -o "fda_faers/faers_2024q1_drug.zip" \
  "https://fis.fda.gov/content/Exports/faers_ascii_2024q1.zip"
# 备选: openFDA API (JSON)
# curl "https://api.fda.gov/drug/event.json?search=receivedate:[20230101+TO+20231231]&limit=1000"
```

### GEO 肿瘤生存数据

```bash
mkdir -p geo_oncology_survival

# GEO Series Matrix (含临床+表达数据)
for gse in GSE7390 GSE10846 GSE11121 GSE25066 GSE39582; do
  nnn=$(echo $gse | sed 's/GSE//' | sed 's/...$/nnn/')
  curl -L -o "geo_oncology_survival/${gse}_series_matrix.txt.gz" \
    "https://ftp.ncbi.nlm.nih.gov/geo/series/${nnn}/${gse}/matrix/${gse}_series_matrix.txt.gz"
done

# GBSG2 乳腺癌数据 (R 包 TH.data)
# 在 R 中:
# install.packages("TH.data")
# data("GBSG2", package="TH.data")
# write.csv(GBSG2, "geo_oncology_survival/GBSG2.csv", row.names=FALSE)
```

### MIMIC-III Demo (需认证)

```bash
mkdir -p mimic_iii_demo

# MIMIC-III 需 CITI 培训 + PhysioNet 账号
# 登录后下载: https://physionet.org/content/mimiciii-demo/1.4/
# 备选: wget -r -np -nH --cut-dirs=3 -e robots=off \
#   https://physionet.org/files/mimiciii-demo/1.4/
```

### 移植纵向数据

```bash
mkdir -p transplant_longitudinal

# 需从原始研究论文获取, 无公开直接下载链接
# 参考: Azzalini & Bowman (1990) — Kidney transplant data
# R 包 SemiPar 中含示例: data(kidney, package="SemiPar")
```

## 九、更新日志

- **2025-06-25**: 数据文件按来源归入 5 个项目文件夹 (cdisc_adam_pilot, fda_faers, geo_oncology_survival, mimic_iii_demo, transplant_longitudinal)
- **首次创建**: 下载 20 个临床医学统计测试文件
