# Biostatistics Test Dataset — README

## 目录概览

本目录包含生物统计学测试数据集，涵盖公共卫生调查、全球卫生指标、COVID-19 流行病学、生存分析、病例-对照研究、医疗利用、死亡统计，来源于 CDC、NHANES、Framingham 心脏研究、IHME GBD、WHO、OWID、JHU 及 R 包内置数据集。

**文件总数**: 64 | **总大小**: ~803 MB | **项目数**: 9

### 目录结构

```
08_biostatistics/
├── README.md
├── cdc_nchs/                           (5 files — CDC BRFSS/PLACES/NCHS + NHANES)
├── framingham/                         (1 file — Framingham Heart Study)
├── ihme_gbd/                           (12 files — IHME Global Burden of Disease)
├── who_un/                             (4 files — WHO GHO + UN life tables)
├── owid_jhu/                           (5 files — OWID + JHU COVID-19/monkeypox)
├── r_survival/                         (15 files — R survival-analysis datasets)
├── r_epidemiology/                     (12 files — R epidemiological study datasets)
├── r_healthcare/                       (8 files — R healthcare utilization datasets)
└── mortality_cancer/                   (2 files — Cancer mortality statistics)
```

---

## 一、按项目归类

### 项目 1: CDC / NCHS 公共卫生调查
**文件夹**: `cdc_nchs/`  
**来源**: CDC Socrata API, NHANES, NCHS

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `cdc_nchs/cdc_brfss_health_indicators.csv` | 106.2 MB | 398K | CDC 慢性病指标 (CDI) |
| `cdc_nchs/cdc_places_health_outcomes.csv` | 53.6 MB | 240K | CDC PLACES 2024 县级健康指标 |
| `cdc_nchs/nhanes_survey_data.csv` | 2.6 MB | 10,000 | NHANES: 人口学, 人体测量, 实验室, 健康行为 |
| `cdc_nchs/cdc_mortality_icd10_detailed.csv` | 1.0 MB | — | CDC ICD-10 详细死亡率 |
| `cdc_nchs/nchs_leading_causes_death_us.csv` | 0.8 MB | — | NCHS 美国主要死因 |

| 属性 | 值 |
|------|------|
| **BRFSS 设计** | 横截面, 重复 (年), 全美 50 州 |
| **PLACES 设计** | 县级横截面 2024, 全美 3,142 县 |
| **NHANES 设计** | 分层多阶段抽样, 76 变量 |
| **格式** | CSV (UTF-8) |

---

### 项目 2: Framingham 心脏研究
**文件夹**: `framingham/`  
**来源**: Framingham Heart Study

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `framingham/framingham_heart_study.csv` | 0.3 MB | 4,238 | 首次访视: CVD 风险因素, 10 年 CHD 预测 |

| 属性 | 值 |
|------|------|
| **设计** | 纵向队列 (1948-) |
| **变量** | 16 (年龄, 性别, SBP, DBP, 胆固醇, BMI, 吸烟, 糖尿病) |
| **结局** | death, CVD, CHD, 随访时间 |
| **用途** | Framingham Risk Score 计算, Cox 回归, 列线图构建 |

---

### 项目 3: IHME 全球疾病负担 (GBD)
**文件夹**: `ihme_gbd/`  
**来源**: IHME GBD | **根路径**: `https://ghdx.healthdata.org/gbd-results-tool`

| 文件 | 大小 | 说明 |
|------|------|------|
| `ihme_gbd/life_expectancy_gapminder_un_ihme.csv` | 1.2 MB | 全球预期寿命 (1950-2020) |
| `ihme_gbd/healthy_life_expectancy_ihme.csv` | 0.2 MB | 健康预期寿命 (HALE) |
| `ihme_gbd/healthcare_access_quality_ihme.csv` | 0.03 MB | 医疗可及性与质量指数 (HAQ) |
| `ihme_gbd/child_mortality_1950_2017_ihme.csv` | 0.07 MB | 5 岁以下死亡率 (1950-2017) |
| `ihme_gbd/child_mortality_ihme_2017.csv` | 0.03 MB | 儿童死亡率 (2017) |
| `ihme_gbd/child_mortality_cme_2018.csv` | 0.2 MB | 5 岁以下死亡率 (2018) |
| `ihme_gbd/child_deaths_1950_2017_ihme.csv` | 0.06 MB | 儿童死亡数 (1950-2017) |
| `ihme_gbd/infant_deaths_ihme.csv` | 0.1 MB | 婴儿死亡数 |
| `ihme_gbd/infant_mortality_ihme.csv` | 0.2 MB | 婴儿死亡率 |
| `ihme_gbd/malaria_deaths_ihme.csv` | 0.1 MB | 疟疾死亡 |
| `ihme_gbd/cancer_deaths_grouped_ihme.csv` | 0.5 MB | 全球癌症死亡分组统计 |
| `ihme_gbd/deaths_air_pollution_ihme.csv` | 0.3 MB | 空气污染归因死亡 |

| 属性 | 值 |
|------|------|
| **覆盖** | 195 国家/地区, 多年度 |
| **格式** | CSV |
| **用途** | 全球疾病负担比较, DALY/HALE 分析 |

---

### 项目 4: WHO / UN 全球卫生
**文件夹**: `who_un/`  
**来源**: WHO GHO, UN

| 文件 | 大小 | 说明 |
|------|------|------|
| `who_un/tb_burden_estimates_who.csv` | 0.6 MB | 结核病负担估计 |
| `who_un/vaccine_coverage_disease_burden_who.csv` | 0.3 MB | 疫苗覆盖与疾病负担 |
| `who_un/maternal_mortality_ratio_global.csv` | 0.2 MB | 全球孕产妇死亡比 (WHO/MMEIG) |
| `who_un/life_expectancy_sex_un.csv` | 0.5 MB | 分性别预期寿命 (UN) |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | 跨国卫生系统绩效比较, MDG/SDG 追踪 |

---

### 项目 5: OWID / JHU 流行病学监测
**文件夹**: `owid_jhu/`  
**来源**: Our World in Data, Johns Hopkins CSSE

| 文件 | 大小 | 记录数 | 说明 |
|------|------|--------|------|
| `owid_jhu/covid19_owid_global.csv` | 93.8 MB | 290K+ | OWID 全球 COVID-19: 确诊/死亡/疫苗/政策 |
| `owid_jhu/covid19_global_confirmed_jhu.csv` | 1.7 MB | — | JHU 全球确诊时序 |
| `owid_jhu/covid19_global_deaths_jhu.csv` | 1.2 MB | — | JHU 全球死亡时序 |
| `owid_jhu/excess_mortality_owid.csv` | 1.7 MB | — | 超额死亡率估计 |
| `owid_jhu/monkeypox_owid_global.csv` | 12.6 MB | — | 猴痘全球统计 |

| 属性 | 值 |
|------|------|
| **OWID 关键列** | 每日确诊/死亡/疫苗, 人口, GDP, 发展指数, 政府响应严格度指数 |
| **JHU 状态** | 已停止更新 (2023-03-10), OWID 持续更新 |
| **用途** | SIR 模型, 有效繁殖数 Rt, 超额死亡估计 |

---

### 项目 6: R 生存分析数据集
**文件夹**: `r_survival/`  
**来源**: R 包 (survival, MASS, rms 等)

| 文件 | 大小 | 说明 |
|------|------|------|
| `r_survival/bladder.csv` | 0.01 MB | 膀胱癌复发 (survival) |
| `r_survival/cancer.csv` | 0.01 MB | 癌症生存 |
| `r_survival/colon.csv` | 0.09 MB | 结肠癌复发 |
| `r_survival/diabetic.csv` | 0.01 MB | 糖尿病 |
| `r_survival/flchain.csv` | 0.3 MB | 游离轻链与生存 (survival) |
| `r_survival/heart.csv` | 0.01 MB | 心脏病 |
| `r_survival/hepatoCellular.csv` | 0.04 MB | 肝细胞癌 |
| `r_survival/ICU.csv` | 0.01 MB | ICU 住院 |
| `r_survival/melanoma.csv` | <0.01 MB | 黑色素瘤生存 |
| `r_survival/mgus.csv` | 0.01 MB | 意义未明单克隆丙种球蛋白病 (survival) |
| `r_survival/mgus2.csv` | 0.06 MB | MGUS 长期随访 (survival) |
| `r_survival/nwtco.csv` | 0.1 MB | 神经母细胞瘤研究 (survival) |
| `r_survival/pbc.csv` | 0.04 MB | 原发性胆汁性肝硬化 (survival) |
| `r_survival/respiratory.csv` | 0.02 MB | 呼吸系统疾病 |
| `r_survival/transplant.csv` | 0.02 MB | 器官移植 |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | Cox 比例风险模型, 复发事件分析 (AG/PTT), 竞争风险 |

---

### 项目 7: R 流行病学研究数据集
**文件夹**: `r_epidemiology/`  
**来源**: R 包 (MASS, Epi, survival 等) + OpenML

| 文件 | 大小 | 说明 |
|------|------|------|
| `r_epidemiology/badhealth.csv` | 0.01 MB | 健康状况数据 |
| `r_epidemiology/birthwt.csv` | <0.01 MB | 低出生体重 (189 样本, MASS) |
| `r_epidemiology/cgd.csv` | 0.02 MB | 慢性肉芽肿病 (survival) |
| `r_epidemiology/diabetes_progression.csv` | 0.09 MB | 糖尿病进展 (442 患者) |
| `r_epidemiology/heart_disease_openml.csv` | 0.02 MB | 心脏病 (OpenML) |
| `r_epidemiology/HELPrct.csv` | 0.06 MB | 健康评估与干预 |
| `r_epidemiology/infert.csv` | 0.01 MB | 不孕症研究 |
| `r_epidemiology/larynx.csv` | <0.01 MB | 喉癌 |
| `r_epidemiology/monica.csv` | 0.2 MB | WHO MONICA 项目 (心血管趋势) |
| `r_epidemiology/pharmacoSmoking.csv` | 0.01 MB | 药物戒烟 RCT |
| `r_epidemiology/pima_indians_diabetes.csv` | 0.02 MB | Pima 印第安人糖尿病 (768 样本) |
| `r_epidemiology/std.csv` | 0.05 MB | 性传播疾病 |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | 逻辑回归, 倾向评分匹配, 线性混合效应模型 |

---

### 项目 8: R 医疗利用数据集
**文件夹**: `r_healthcare/`  
**来源**: R 包 (AER, Ecdat, mediation 等)

| 文件 | 大小 | 说明 |
|------|------|------|
| `r_healthcare/azprocedure.csv` | 0.1 MB | 亚利桑那州手术 |
| `r_healthcare/Doctor.csv` | 0.01 MB | 医生数据 |
| `r_healthcare/DoctorContacts.csv` | 2.0 MB | 医生联系 (22K) |
| `r_healthcare/DoctorVisits.csv` | 0.2 MB | 医生就诊次数 |
| `r_healthcare/HI.csv` | 1.4 MB | 健康保险 |
| `r_healthcare/medpar.csv` | 0.04 MB | Medicare 住院 |
| `r_healthcare/nassCDS.csv` | 2.3 MB | 美国车祸数据 (NHTSA) |
| `r_healthcare/NMES1988.csv` | 0.3 MB | 全国医疗支出调查 (1988) |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | 计数模型 (Poisson/负二项), 医疗支出分析 |

---

### 项目 9: 癌症死亡率统计
**文件夹**: `mortality_cancer/`

| 文件 | 大小 | 说明 |
|------|------|------|
| `mortality_cancer/cancer_deaths_tobacco_attribution.csv` | 0.04 MB | 烟草归因癌症死亡 |
| `mortality_cancer/lung_cancer_mortality_rates.csv` | 0.2 MB | 肺癌死亡率 |

| 属性 | 值 |
|------|------|
| **格式** | CSV |
| **用途** | Joinpoint 回归, 年龄-时期-队列分析 |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| CDC / NCHS / NHANES | cdc_nchs | 5 | ~164 MB |
| Framingham Heart Study | framingham | 1 | ~0.3 MB |
| IHME GBD | ihme_gbd | 12 | ~3 MB |
| WHO / UN | who_un | 4 | ~1.6 MB |
| OWID / JHU | owid_jhu | 5 | ~111 MB |
| R packages (survival) | r_survival | 15 | ~0.7 MB |
| R packages (epidemiology) | r_epidemiology | 12 | ~0.5 MB |
| R packages (healthcare) | r_healthcare | 8 | ~6.7 MB |
| Cancer mortality | mortality_cancer | 2 | ~0.2 MB |

## 三、研究设计分布

| 研究设计 | 文件数 | 代表数据集 |
|---------|--------|-----------|
| 横截面调查 | 5 | CDC BRFSS, PLACES, NHANES |
| 纵向队列 | 10 | Framingham, diabetes_progression, colon, bladder |
| 全球卫生监测 | 16 | IHME GBD, WHO 生命统计 |
| 流行病学监测 | 5 | COVID-19 确诊/死亡/超额死亡时序 |
| 病例-对照 | 8 | pima_diabetes, birthwt, cgd |
| 死亡统计 | 5 | NCHS 死因, CDC ICD-10, 癌症死亡率 |
| 医疗利用 | 8 | DoctorVisits, medpar, NMES1988 |

## 四、关键数据集详解

### NHANES 调查 (10,000 样本 × 76 变量)
- 人口学 / 人体测量 (BMI, 腰围) / 生命体征 (SBP, DBP, HR)
- 实验室 (血脂四项, 血糖, HbA1c) / 健康行为 (吸烟, 饮酒, 体力活动)
- 心理健康 (PHQ-9 抑郁评分)

### Framingham 心脏研究 (4,238 样本 × 16 变量)
- CVD 风险因素: 年龄, 性别, SBP, DBP, 胆固醇, BMI, 吸烟, 糖尿病
- 结局: death, CVD, CHD, 随访时间
- 10 年 CHD 预测模型 (Framingham Risk Score)

### COVID-19 OWID Global (~290K 行)
- 时间序列: 每日新增确诊/死亡/疫苗
- 国家元数据: 人口, GDP, 发展指数, 老龄化率
- 政策指标: 政府响应严格度指数 (Stringency Index)

## 五、用于下游分析

### 公共卫生监测
- `cdc_nchs/cdc_brfss_*` — 慢性病患病率地域差异, 时间趋势
- `ihme_gbd/` — 全球疾病负担比较, DALY/HALE 分析
- `who_un/` — 跨国卫生系统绩效比较

### 流行病学建模
- `owid_jhu/covid19_owid_global.csv` — SIR 模型, 有效繁殖数 Rt
- `owid_jhu/excess_mortality_owid.csv` — 超额死亡估计
- `mortality_cancer/lung_cancer_mortality_rates.csv` — Joinpoint 回归, APC 分析

### 风险因素关联
- `framingham/framingham_heart_study.csv` — 逻辑回归 (CVD 预测), Cox 回归
- `cdc_nchs/nhanes_survey_data.csv` — 多变量关联, 健康不平等分析
- `r_epidemiology/pima_indians_diabetes.csv` — ML 分类 (Logistic/SVM/RF)

### 纵向/生存分析
- `r_epidemiology/diabetes_progression.csv` — 线性混合效应模型
- `r_survival/pbc.csv`, `r_survival/transplant.csv`, `r_survival/colon.csv` — Cox 比例风险
- `r_survival/bladder.csv` — 复发事件分析 (AG/PTT models)

### 病例-对照
- `r_epidemiology/pima_indians_diabetes.csv`, `r_epidemiology/birthwt.csv` — 逻辑回归, 倾向评分匹配
- `r_epidemiology/larynx.csv` — 吸烟归因风险评估

## 六、已知限制

- **CDC BRFSS**: 旧版 CDI Schema (含 Class/Break_Out 列)
- **CDC PLACES**: 2024 release long format
- **NHANES**: 10,000 子集, 全量 200K+
- **Framingham**: 首次访视数据, 非完全纵向
- **COVID-19 JHU**: 已停止更新 (2023-03-10)
- **IHME 数据**: 特定年份快照, 非实时

## 七、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [CDC Socrata API](https://data.cdc.gov) | `https://data.cdc.gov/api/views/{id}/rows.csv?accessType=DOWNLOAD` | cdc_nchs |
| [NHANES](https://wwwn.cdc.gov/nchs/nhanes/) | `https://wwwn.cdc.gov/nchs/nhanes/` | cdc_nchs |
| [Framingham](https://www.framinghamheartstudy.org/) | `https://www.framinghamheartstudy.org/` | framingham |
| [IHME GBD](https://ghdx.healthdata.org/gbd-results-tool) | `https://ghdx.healthdata.org/gbd-results-tool` | ihme_gbd |
| [WHO GHO](https://www.who.int/data/gho) | `https://www.who.int/data/gho` | who_un |
| [OWID COVID-19](https://github.com/owid/covid-19-data) | `https://github.com/owid/covid-19-data` | owid_jhu |
| [JHU CSSE](https://github.com/CSSEGISandData/COVID-19) | `https://github.com/CSSEGISandData/COVID-19` | owid_jhu |
| R packages (survival, MASS, Epi, AER) | CRAN | r_survival, r_epidemiology, r_healthcare |

### 代表性下载链接

```
# CDC Socrata API
https://data.cdc.gov/api/views/hksd-2xuw/rows.csv?accessType=DOWNLOAD   # CDI
https://data.cdc.gov/api/views/fu4u-a9bh/rows.csv?accessType=DOWNLOAD   # PLACES 2024

# OWID COVID-19
https://github.com/owid/covid-19-data/blob/master/public/data/owid-covid-data.csv

# JHU COVID-19
https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data

# WHO
https://www.who.int/data/gho/data/indicators

# IHME GBD
https://ghdx.healthdata.org/gbd-results-tool
```

## 八、下载代码 (Download Commands)

以下命令可从原始来源下载所有生物统计学数据文件。

### CDC NCHS (Socrata API)

```bash
mkdir -p cdc_nchs

# CDC Chronic Disease Indicators (CDI)
curl -L -o "cdc_nchs/cdc_chronic_disease_indicators.csv" \
  "https://data.cdc.gov/api/views/hksd-2xuw/rows.csv?accessType=DOWNLOAD"

# CDC PLACES 2024 (地方健康数据)
curl -L -o "cdc_nchs/cdc_places_2024.csv" \
  "https://data.cdc.gov/api/views/fu4u-a9bh/rows.csv?accessType=DOWNLOAD"

# BRFSS (行为风险因素监测)
curl -L -o "cdc_nchs/cdc_brfss_2023.csv" \
  "https://data.cdc.gov/api/views/d2rk-yvas/rows.csv?accessType=DOWNLOAD"

# NHANES (国家健康与营养调查) — 需按周期/组件下载
# 访问: https://wwwn.cdc.gov/nchs/nhanes/
```

### Framingham 心脏研究

```bash
mkdir -p framingham

# Framingham 教学数据集 (多种来源)
# R 包: riskCommunicator, framingham, fsr
# 在 R 中: data(framingham, package="riskCommunicator")

# 备选: 从 Kaggle 等公开数据平台获取
# https://www.kaggle.com/datasets/amanajmera1/framingham-heart-study-dataset
```

### IHME GBD (全球疾病负担)

```bash
mkdir -p ihme_gbd

# IHME GBD 数据需通过 GBD Results Tool 交互式下载
# 访问: https://ghdx.healthdata.org/gbd-results-tool
# 选择指标 → 位置 → 年份 → 下载 CSV
```

### WHO / UN

```bash
mkdir -p who_un

# WHO GHO (全球卫生观察站)
# 访问: https://www.who.int/data/gho/data/indicators
# 选择指标 → 下载 CSV / JSON

# UN 人口数据
curl -L -o "who_un/un_population_2024.csv" \
  "https://population.un.org/wpp/Download/Files/1_Indicators%20(Standard)/CSV/"
```

### OWID / JHU COVID-19

```bash
mkdir -p owid_jhu

# OWID COVID-19 完整数据集
curl -L -o "owid_jhu/owid-covid-data.csv" \
  "https://github.com/owid/covid-19-data/raw/master/public/data/owid-covid-data.csv"

# JHU CSSE COVID-19 时间序列
curl -L -o "owid_jhu/JHU_CSSE_COVID-19.zip" \
  "https://github.com/CSSEGISandData/COVID-19/archive/refs/heads/master.zip"
```

### R 包内置数据集

```bash
mkdir -p r_survival r_epidemiology r_healthcare

# R 包内置数据集通过 R 直接加载:
# survival: data(cancer, package="survival")
# MASS: data(Melanoma, package="MASS")
# Epi: data(bdendo11, package="Epi")
# AER: data(HMDA, package="AER")
```

### 死亡率与癌症统计

```bash
mkdir -p mortality_cancer

# NCHS 死亡率数据
curl -L -o "mortality_cancer/nchs_mortality_2015.csv" \
  "https://data.cdc.gov/api/views/r8kw-7aab/rows.csv?accessType=DOWNLOAD"

# SEER 癌症统计 (需 SEER*Stat 软件)
# 访问: https://seer.cancer.gov/seerstat/
```

## 九、更新日志

- **2025-06-25**: 数据文件按来源/用途归入 9 个项目文件夹 (cdc_nchs, framingham, ihme_gbd, who_un, owid_jhu, r_survival, r_epidemiology, r_healthcare, mortality_cancer)
- **2025-06-25**: 从 CDC API 重新下载 BRFSS 和 PLACES (修复尾部截断)
- **首次创建**: 下载 64 个生物统计学测试文件
