# 临床医学统计学数据格式说明 (Clinical Medical Statistics Data Formats)

## 1. 生存分析数据 (Survival Data)

### 概述
生存数据是肿瘤学和其他慢性病临床研究中最核心的疗效终点数据，记录患者从入组到事件发生（死亡/复发/进展）的时间及删失状态。

### 文件扩展名
- `.csv`, `.tsv`

### 结构规范

```
Patient_ID,Treatment_Arm,Age,Sex,Stage,ECOG_Score,Time_Months,Event,Biomarker_Level
P001,Standard,65,M,III,1,45.2,1,12.34
P003,Standard,58,M,II,0,60.0,0,15.23
```

### 关键列说明

| 列名 | 说明 | 值范围 |
|------|------|--------|
| `Time_Months` | 观察时间（月） | 正数 > 0 |
| `Event` | 事件发生状态 | 1=事件发生, 0=删失 (censored) |
| `Treatment_Arm` | 治疗组别 | Standard / Experimental |
| `ECOG_Score` | 体力状况评分 | 0-5 (0=完全活动, 5=死亡) |
| `Stage` | 肿瘤分期 | I, II, III, IV |
| `Biomarker_Level` | 连续生物标志物值 | 实数 |

### 删失 (Censoring) 类型
| 类型 | 说明 | 示例 |
|------|------|------|
| **右删失** (最常见) | 研究结束时事件尚未发生 | 患者存活到研究结束 |
| **左删失** | 事件在研究开始前已发生 | 无法确定精确发病时间 |
| **区间删失** | 仅知事件发生在某个区间内 | 定期随访发现复发 |

### 常用分析工具
- **R**: survival, survminer, glmnet (Cox Lasso)
- **Python**: lifelines, scikit-survival
- **SAS**: PROC LIFETEST, PROC PHREG

### 下游分析应用
- Kaplan-Meier 生存曲线
- Log-rank 检验（组间生存差异）
- Cox 比例风险回归（多变量分析）
- 生存森林（Random Survival Forest）
- 时间依赖性 ROC 曲线
- 竞争风险模型（Fine-Gray）

### Cox 回归公式
```
Surv(Time_Months, Event) ~ Treatment_Arm + Age + Sex + Stage + Biomarker_Level
```

---

## 2. CDISC ADaM 格式 (Clinical Trial Analysis Dataset)

### 概述
CDISC (Clinical Data Interchange Standards Consortium) 定义了临床试验数据的标准格式。ADaM (Analysis Data Model) 是用于统计分析的衍生数据集。

### 常见 ADaM 数据集类型
| 数据集 | 全称 | 内容 |
|--------|------|------|
| **ADSL** | Subject-Level Analysis Dataset | 每个受试者一行，人口学+基线 |
| **ADAE** | Adverse Event Analysis Dataset | 不良事件数据 |
| **ADLB** | Laboratory Analysis Dataset | 实验室检查数据（纵向） |
| **ADTTE** | Time-to-Event Analysis Dataset | 生存/事件时间数据 |
| **ADVS** | Vital Signs Analysis Dataset | 生命体征数据 |

### ADSL 关键变量
| 变量 | 说明 |
|------|------|
| `USUBJID` | 唯一受试者标识符 |
| `STUDYID` | 研究标识符 |
| `SITEID` | 研究中心标识符 |
| `ARM` / `ARMCD` | 治疗组别 |
| `SAFFL` | 安全性分析集标识 (Y/N) |
| `ITTFL` | 意向治疗分析集标识 (Y/N) |
| `PPROTFL` | 符合方案集标识 (Y/N) |
| `TRTSDT` / `TRTEDT` | 治疗开始/结束日期 (ISO 8601) |

### 不良事件 (AE) 关键变量
| 变量 | 说明 |
|------|------|
| `AESEQ` | 不良事件序号 |
| `AETERM` / `AEDECOD` | 报告术语 / 标准术语 (MedDRA) |
| `AEBODSYS` | 系统器官分类 (SOC) |
| `AESEV` | 严重程度 (MILD/MODERATE/SEVERE) |
| `AESER` | 严重不良事件 (SAE) 标识 (Y/N) |
| `AEREL` | 与研究药物关系 |
| `AEOUT` | 转归 |
| `AESTDY` / `AEENDY` | 发生/结束相对天数 |

### 实验室数据 (LB) 纵向格式
```
USUBJID,VISITNUM,VISIT,VISITDY,LBTESTCD,LBTEST,LBORRES,LBORRESU,LBNRIND
```

### 常用工具
- **R**: haven (SAS 导入), admiral (ADaM 生成), xportr
- **SAS**: 行业标准
- **Python**: cdisc-rules-engine

### 下游分析应用
- 安全性分析（不良事件发生率、CTCAE 分级变化）
- 疗效分析（主要/次要终点）
- 亚组分析（森林图）
- 期中分析（IDMC）
- 药物警戒信号检测

---

## 3. 纵向实验数据 (Longitudinal Laboratory Data)

### 概述
多次随访的实验室检测值，以"长格式"(long format) 存储，每个受试者在每个访视的每个检测项目占一行。

### 结构规范
```
USUBJID,VISITNUM,VISIT,VISITDY,LBTESTCD,LBTEST,LBORRES,LBORRESU,LBNRIND
SITE001-001,1,BASELINE,1,WBC,Leukocytes,6.5,10^9/L,NORMAL
SITE001-001,2,WEEK 4,28,WBC,Leukocytes,6.8,10^9/L,NORMAL
```

### 关键变量
- `VISITDY`: 研究天数（相对治疗开始的日期）
- `LBNRIND`: 参考范围标识（NORMAL/HIGH/LOW）
- `LBSTRESN`: 标准化数值结果

### 常用工具
- **R**: lme4, nlme (混合效应模型), mmrm
- **SAS**: PROC MIXED, PROC GLIMMIX

### 下游分析应用
- 混合效应重复测量模型 (MMRM)
- 线性混合效应模型 (LME)
- 实验室异常值分析 (shift table)
- 药物性肝损伤评估 (Hy's Law)

---

## 4. 本项目数据文件说明

### 数据来源
本目录包含来自已发表临床研究及 **PHUSE/CDISC Pilot Project** 的真实临床数据：
- **PHUSE/CDISC Pilot** (`github.com/phuse-org/phuse-scripts`): CDISC ADaM 标准测试数据集
- **FDA FAERS** (openFDA API): 真实上市后不良事件报告
- **R survival 包**: 经典临床试验数据集 (GBSG2, NCCTG Lung, PBC 等)

### 文件清单

**生存数据 (Survival Data):**

| 文件 | 记录数 | 来源 |
|------|--------|------|
| `gbsg2_breast_cancer_survival.csv` | 686 | German Breast Cancer Study Group 2 RCT (Schumacher 1994) |
| `lung_cancer_survival.csv` | 228 | NCCTG Advanced Lung Cancer (Loprinzi 1994) |
| `larynx_cancer_survival.csv` | 90 | Larynx cancer clinical study (Kardaun 1983) |
| `lymphoma_survival.csv` | 80 | Lymphoma survival study |
| `leukemia_aml_survival.csv` | 42 | AML survival after chemotherapy |

**CDISC ADaM 格式数据:**

| 文件 | 记录数 | CDISC 域 | 内容 |
|------|--------|----------|------|
| `cdisc_adsl_subject_level.csv` | 254 × 48列 | ADSL | 受试者级分析数据 (人口学 + 治疗分配 + 分析集标识) |
| `cdisc_adtte_time_to_event.csv` | 254 × 26列 | ADTTE | 时间至事件 (生存终点) |
| `cdisc_adae_adverse_events.csv` | 1,191 × 55列 | ADAE | 不良事件 (MedDRA 编码) |
| `cdisc_adlbc_lab_chemistry.csv` | 74,264 × 46列 | ADLBC | 化学实验室检查 (纵向, 多访视) |

**不良事件数据:**

| 文件 | 记录数 | 来源 |
|------|--------|------|
| `fda_faers_adverse_events.csv` | 750 | FDA FAERS 真实上市后报告 (2020-2024) |

**纵向实验数据:**

| 文件 | 记录数 | 来源 |
|------|--------|------|
| `kidney_transplant_longitudinal.csv` | 863 | 肾移植纵向研究 |
| `stanford_heart_transplants_longitudinal.csv` | 172 | Stanford 心脏移植研究 |
| `aids_cohort_longitudinal.csv` | 78 | Multicenter AIDS Cohort Study (MACS) |

**源文件 (SAS XPT格式):**
- `adae.xpt`, `adsl.xpt`, `adtte.xpt`, `adlbc.xpt` — PHUSE/CDISC Pilot 原始 SAS 传输文件

---

## 外部数据库参考

- **Project Data Sphere**: `projectdatasphere.org` — 癌症临床试验数据
- **Vivli**: `vivli.org` — 临床研究数据共享平台
- **ClinicalTrials.gov**: `clinicaltrials.gov` — 临床试验注册与结果
- **CDISC**: `cdisc.org` — 数据标准文件
