# 生物统计学数据格式说明 (Biostatistics Data Formats)

## 1. 流行病学研究数据 (Epidemiological Study Data)

### 概述
流行病学数据记录大规模人群的健康相关信息，用于疾病风险因素分析、发病率/患病率估计和公共卫生决策。

### 文件扩展名
- `.csv`, `.tsv`, `.sav` (SPSS), `.dta` (Stata), `.sas7bdat` (SAS)

### 结构规范

```
Subject_ID,Age,Sex,BMI,Smoking_Status,Diabetes_Hx,SBP,DBP,Total_Chol,HDL,LDL,Outcome_DM5yr,Outcome_CVD10yr
S0001,45,M,26.3,Never,No,118,76,185,52,115,No,No
S0002,52,F,31.2,Former,Yes,142,88,220,42,152,Yes,Yes
```

### 变量类型
| 类型 | 示例 | 统计方法 |
|------|------|---------|
| **连续变量** | Age, BMI, SBP, Cholesterol | t-test, ANOVA, 线性回归 |
| **二分类变量** | Sex (M/F), Diabetes (Yes/No) | Chi-square, logistic 回归 |
| **有序分类** | Income_Quartile, Education | Kruskal-Wallis, 序数回归 |
| **名义分类** | Smoking_Status, Region | Chi-square, 多项 logistic |
| **时间变量** | Follow-up years, Age at diagnosis | 生存分析 |
| **计数变量** | Health_Visit_Count | Poisson/负二项回归 |

### 常用分析工具
- **R**: epiR, epibasix, Epi, survival, lme4
- **SAS**: PROC FREQ, PROC LOGISTIC, PROC GENMOD
- **Stata**: 流行病学标准工具
- **Python**: statsmodels, lifelines, scipy.stats

### 下游分析应用
- 描述性统计（均值、中位数、频率分布）
- OR/RR 估计（logistic 回归, log-binomial, Poisson）
- 趋势检验（Mantel-Haenszel, Cochran-Armitage）
- 混杂因素调整（分层分析, 多变量回归）
- 剂量-反应关系
- 交互作用/效应修饰

---

## 2. 重复测量数据 (Repeated Measures Data / Longitudinal)

### 概述
同一受试者在多个时间点的测量值，以长格式 (long format) 存储，每行记录一个受试者在一个时间点的一次观测。

### 结构规范

```
Subject_ID,Timepoint,Week,Treatment,Weight_kg,SBP_mmHg,HR_bpm,Pain_Score_VAS,QoL_Score
S0001,Baseline,0,Drug_A,85.2,142,78,7.5,52
S0001,Week_4,4,Drug_A,83.5,138,76,5.2,61
S0001,Week_24,24,Drug_A,79.8,126,72,1.5,82
```

### 宽格式 vs 长格式
| 格式 | 描述 | 适用场景 |
|------|------|---------|
| **宽格式** (wide) | 每个时间点一列 | 差量计算, 相关性分析 |
| **长格式** (long) | 每个观测一行 | 混合效应模型, 绘图 (ggplot2) |

### 常用分析工具
- **R**: lme4, nlme, mmrm, gee, geepack
- **SAS**: PROC MIXED, PROC GLIMMIX, PROC GENMOD (GEE)
- **Python**: statsmodels (MixedLM, GEE)

### 下游分析应用
- 混合效应重复测量模型 (MMRM)
- 线性/非线性混合效应模型 (LME/NLME)
- 广义估计方程 (GEE)
- 广义线性混合模型 (GLMM)
- 纵向数据缺失机制评估 (MCAR/MAR/MNAR)
- 变化分数的组间比较

---

## 3. 病例-对照研究数据 (Case-Control Study Data)

### 概述
病例-对照研究是最经典的流行病学研究设计之一，从确定的病例（患病者）和对照（未患病者）出发，回顾性收集暴露因素。

### 结构规范

```
Subject_ID,Case_Control,Age,Sex,Smoking_PackYears,Family_History,Genetic_Risk_Score
CC001,Case,58,M,25,Yes,3.45
CC006,Control,55,M,5,No,0.89
```

### 关键变量
| 变量 | 说明 | 分析用途 |
|------|------|---------|
| `Case_Control` | Case=1, Control=0 | 结局变量 |
| `Genetic_Risk_Score` | 多基因风险评分 | 遗传易感性 |
| `Family_History` | 家族病史 | 遗传+环境因素 |
| `Environmental_Exposure` | 环境暴露水平 | 外源性风险因素 |
| `Smoking_PackYears` | 吸烟包年 | 剂量-反应关系 |

### 常用分析方法
- **单变量**: 卡方检验、t 检验
- **多变量**: 条件/非条件 logistic 回归
- **匹配分析**: 条件 logistic 回归（按年龄/性别匹配）
- **基因-环境交互**: logistic 回归中含乘积项

### 效应量指标
| 指标 | 适用设计 | 说明 |
|------|---------|------|
| **OR** (Odds Ratio) | 病例-对照、横断面 | logistic 回归系数指数化 |
| **RR** (Risk Ratio) | 队列研究 | log-binomial/Poisson 回归 |
| **HR** (Hazard Ratio) | 队列研究、RCT | Cox 回归 |

---

## 4. 公共卫生调查数据 (Public Health Survey Data)

### 概述
大规模人群健康调查数据（如 NHANES, BRFSS），包含多维度健康相关信息，用于人口健康监测和健康政策评估。

### 典型变量域
| 域 | 变量示例 |
|----|---------|
| **人口学** | Age, Sex, Race, Education, Income, Marital_Status |
| **健康行为** | Smoking, Alcohol, Physical_Activity, Diet |
| **健康状态** | Self_Rated_Health, Chronic_Disease_Count, BMI |
| **医疗利用** | Health_Visit_LastYear, Insurance_Type |
| **心理健康** | Depression_Score (PHQ-9), Anxiety_Score (GAD-7) |
| **地区** | Region, Urban_Rural |

### 常用分析工具
- **R**: survey (复杂抽样设计), srvyr, NHANES
- **SAS**: PROC SURVEYFREQ, PROC SURVEYREG, PROC SURVEYLOGISTIC
- **在线**: CDC WONDER, HealthData.gov

### 下游分析应用
- 加权患病率/发病率估计
- 健康不平等分析（社会经济梯度）
- 趋势分析（年龄-时期-队列模型）
- 空间流行病学（GIS 映射）
- 健康社会决定因素分析

---

## 5. 本项目数据文件说明

本目录包含 **42 个真实生物统计学数据集**，总计约 128,000 行记录，覆盖四大类研究设计。

### 数据来源
- **CDC NHANES** (CRAN NHANES 包): 美国国家健康与营养调查
- **Framingham Heart Study** (Kaggle/HuggingFace 镜像): 经典心血管病队列
- **R datasets 生态** (survival, MASS, boot, Ecdat, COUNT, mosaicData 等包): 经同行评议的医学研究数据集
- **UCI ML Repository / OpenML**: 公开机器学习基准数据
- **sklearn**: 糖尿病进展数据 (Efron et al. 2004)

### 主要文件清单

**流行病学研究数据 (14 个文件):**

| 文件 | 记录数 | 核心内容 |
|------|--------|---------|
| `framingham_heart_study.csv` | 4,238 | CVD 风险因素, 10年 CHD 预测, 血压/胆固醇/血糖 |
| `monica.csv` | 6,367 | WHO MONICA 心血管趋势监测 |
| `nassCDS.csv` | 26,217 | NHTSA 交通事故伤害流行病学 |
| `NMES1988.csv` | 4,406 | 美国国家医疗支出调查 1988 |
| `nhanes_survey_data.csv` | 10,000 | CDC NHANES (76变量: 实验室 + 体检 + 问卷) |
| `pbc.csv` | 418 | Mayo Clinic 原发性胆汁性胆管炎试验 |
| `birthwt.csv` | 189 | 低出生体重风险因素 (Hosmer & Lemeshow) |
| `heart_disease_openml.csv` | 303 | Cleveland Clinic 心脏病诊断 |

**纵向/重复测量数据 (7 个文件):**

| 文件 | 记录数 | 核心内容 |
|------|--------|---------|
| `flchain.csv` | 7,874 | 血清游离轻链纵向筛查 (MGUS) |
| `colon.csv` | 1,858 | 结肠癌辅助化疗 RCT (复发事件) |
| `transplant.csv` | 815 | 肝移植等候名单 (竞争风险) |
| `respiratory.csv` | 555 | 儿童呼吸道疾病重复测量 |
| `bladder.csv` | 340 | 膀胱癌复发数据 |
| `cgd.csv` | 203 | 慢性肉芽肿病 (复发感染, 交叉设计) |
| `pharmacoSmoking.csv` | 125 | 戒烟 RCT 重复测量 |

**病例-对照研究数据 (10 个文件):**

| 文件 | 记录数 | 核心内容 |
|------|--------|---------|
| `nwtco.csv` | 4,028 | National Wilms Tumor Study (病例-队列) |
| `pima_indians_diabetes.csv` | 768 | Pima 印第安妇女糖尿病 (NIDDK) |
| `esoph.csv` | 88 | 食管癌病例-对照 (酒精/烟草, Breslow & Day) |
| `infert.csv` | 248 | 自然/人工流产后不孕症 |

**公共卫生调查数据 (11 个文件):**

| 文件 | 记录数 | 核心内容 |
|------|--------|---------|
| `HI.csv` | 22,272 | 健康保险和医疗利用调查 |
| `DoctorContacts.csv` | 20,186 | 医生就诊和医疗服务利用 |
| `DoctorVisits.csv` | 5,190 | 澳大利亚医生就诊调查 |
| `azprocedure.csv` | 3,589 | Arizona 医院手术住院日 |
| `medpar.csv` | 1,495 | Medicare 住院数据 |
| `HELPrct.csv` | 453 | Health Evaluation and Linkage to Primary Care RCT |

---

## 外部数据库参考

- **NHANES**: `cdc.gov/nchs/nhanes` — 美国全国健康与营养调查
- **BRFSS**: `cdc.gov/brfss` — 行为风险因素监测系统
- **UK Biobank**: `ukbiobank.ac.uk` — 50 万人前瞻性队列
- **WHO GHO**: `who.int/data/gho` — 全球健康观察站
- **GBD**: `healthdata.org/gbd` — 全球疾病负担研究
- **Framingham Heart Study**: `framinghamheartstudy.org` — 经典心血管病队列
