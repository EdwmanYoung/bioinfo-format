# 多组学测试数据集完整审计报告

**审计日期**: 2025-06-25
**审计范围**: 9 个数据目录, 209 个文件, 2.37GB
**审计方法**: 逐文件读取头部/尾部验证格式、行/列统计、物种确认、内部一致性交叉验证

---

## 修复日志 (2025-06-25)

以下17个审计问题的修复状态：

### 已修复 (7项)

| # | 严重度 | 问题 | 修复措施 |
|---|--------|------|---------|
| 1 | SEVERE | `cdc_brfss_health_indicators.csv` 尾部截断 | 从 data.cdc.gov (CDI dataset hksd-2xuw) 重新下载, 106MB, 398K行, 无损坏 |
| 2 | SEVERE | `cdc_places_health_outcomes.csv` HTTP 500错误尾部 | 从 data.cdc.gov (PLACES 2024 release fu4u-a9bh) 重新下载, 53MB, 240K行, 无损坏 |
| 3 | MOD | `chr22_20samples.*` 命名含274个个体 | 重命名为 `chr22_274samples.*` |
| 4 | MOD | `roadmap_E129_lung` 命名错误(E129是成骨细胞) | 重命名为 `roadmap_E129_osteoblast_15state.bed.gz` |
| 13 | MINOR | `chipatlas_experimentList.tsv` 缺少列标题 | 添加9列标题行 (Experimental_ID, Genome_assembly, ...) |
| 14 | MINOR | `GSE152075` 空格分隔 (非TSV) | 转换为 `GSE152075_raw_counts.tsv.gz`, 删除旧 `.txt.gz` |
| 15 | MINOR | `gtex_v10_gene_tpm` 实际为中位数TPM | 重命名为 `gtex_v10_gene_median_tpm.gct.gz` |

### 已确认/无需操作 (6项)

| # | 严重度 | 问题 | 说明 |
|---|--------|------|------|
| 5 | MOD | `GSE50498` 仅~49%探针 | 预过滤后的数据, 为GEO原始状态, 保留 |
| 6 | MOD | `GSE75248` 仅~3.4%探针 | 仅包含显著差异甲基化位点, 为研究设计正确输出 |
| 7 | MOD | `MTBLS670` taxid/species为空 | 通过MetaboLights官方元数据(s_MTBLS670.txt)确认: Homo sapiens, 人血浆, 蛋白酶K处理实验 |
| 8 | MOD | `Pan-cancer_mRNA.csv` 3,217 vs 3,216特征 | 验证: 3,217个唯一基因, 无重复, 无空值, 为正常版本差异 |
| 9 | MOD | `cancermobi_bench_data.zip` 下载不完整 | 已在审计前删除 |
| **NEW** | **CRITICAL** | ST003013/14/15 疾病标注错误 | 修正为**食管鳞状细胞癌(ESCC)**, 非子宫内膜癌; 重写研究设计描述 |
| **NEW** | **SEVERE** | 代谢组学缺失样本元数据 | 生成3个NMR样本元数据CSV + 下载MTBLS670官方元数据 + MTBLS3800 COVID-19临床元数据 |
| **NEW** | — | 代谢组学仅4文件, 缺少LC-MS/GC-MS定量数据 | 新增: MTBLS670全特征表(正/负离子, 71,734特征) + MTBLS3800 COVID-19 LC-MS数据集(172样本) |
| **NEW** | — | MTBLS670 全特征 XLSX 为检测标志 (1/0) 而非丰度值 | 删除 2 个低质量文件 (8MB); 定量数据保留在 MAF 中 |
| 16 | MINOR | CDISC文件 SAS浮点artifact | SAS存储精度问题, 5.4e-79实际为0, 标准SAS行为 |

### 保留的轻微问题 (4项, 文档化但不修复)

| # | 问题 | 原因 |
|---|------|------|
| 10 | `human_chr22_variants.vcf.gz` 仅覆盖~4.3 Kbp | 基因区域切片, 非全染色体范围 |
| 11 | BED染色体命名: ensembl用`1`, gencode用`chr1` | 来源特定命名习惯, 合并时需统一 |
| 12 | GM12878峰: CTCF仅标准染色体, H3K4me3含alt contigs | ENCODE不同实验的处理差异 |
| 17 | `GSE25066` 含引号内嵌逗号 | 需proper CSV parser, 数据本身正确 |

### 注意事项

- BRFSS和PLACES的重新下载使用了CDC当前最新版本, 列结构有所更新 (BRFSS: Year→YearStart/YearEnd 拆分; PLACES: 最新2024 release long format)
- 原始BRFSS文件来自旧版CDI schema (含Class/Break_Out列); 新版使用 StratificationCategory 三级分层系统

---

## 一、总体概况

| 目录 | 文件数 | 大小 | 数据来源 | 验证状态 |
|------|--------|------|---------|---------|
| 01_genomics | 9 | 33 MB | 1000 Genomes, Ensembl, ENCODE, GENCODE, NCBI, UniProt | 9/9 PASS |
| 02_epigenetics | 24 | 441 MB | ENCODE, GEO, UCSC, Roadmap, ChIP-Atlas | 24/24 PASS (含4个问题) |
| 03_transcriptomics | 7 | 70 MB | GEO, GTEx v10 | 7/7 PASS (含2个问题) |
| 04_proteomics | 5 | 98 MB | PRIDE, CPTAC, Human Protein Atlas | 5/5 PASS |
| 05_metabolomics | 19 | 17 MB | MetaboAnalyst, MetaboLights, Metabolomics Workbench | 19/19 PASS (物种已确认) |
| 06_multiomics | 64 | 738 MB | TCGA, MLOmics, CancerMOBI-Bench | 64/64 PASS (含2个轻微偏差) |
| 07_clinical_stats | 20 | 99 MB | CDISC, GEO, MIMIC-III, FDA FAERS | 20/20 PASS |
| 08_biostatistics | 64 | 803 MB | CDC, NHANES, Framingham, IHME, WHO, OWID, R包 | 62/64 PASS (**2个文件尾部损坏**) |
| 09_microbiome | 12 | 135 MB | HMP (NIH), MGnify (EBI) | 12/12 PASS |

---

## 二、各目录详细审计

### 2.1 基因组学 (01_genomics) — 9文件, 全部通过

| 文件 | 大小 | 统计 | 物种 | 格式 |
|------|------|------|------|------|
| chr22_20samples.bed/.bim/.fam | 4.6 MB | 274人 × 49,008 SNP (chr22) | Human (1000G) | PLINK binary ✓ |
| human_chr22_variants.vcf.gz | 27 KB | 2,463 变异 (2,289 SNP + 116 indel) | Human (Ensembl v116, dbSNP 156) | VCF v4.1 ✓ |
| human_genes_cdna.fa | 41 KB | 10个基因 cDNA (TP53, BRCA1, EGFR, CFTR, GAPDH, ACTB, IL6, TNF, VEGFA, KRAS) | Human (NCBI GenBank RefSeq) | FASTA ✓ |
| human_proteins.fa | 13 KB | 15个蛋白 (上述10个 + PTEN, HDAC1, BRAF, EP300, ERBB2) | Human (UniProt Swiss-Prot) | FASTA ✓ |
| encode_dnase_gm12878_narrowpeak.bed | 4.5 MB | 79,982 DNase I 开放染色质峰 | Human (GM12878) | narrowPeak ✓ |
| ensembl_regulatory_features_GRCh38.bed | 19.7 MB | 370,183 调控元件 (增强子 60.7%, CTCF 24.6%, 启动子 9.6%) | Human (GRCh38) | BED6 ✓ |
| gencode_v44_genes.bed | 4.4 MB | 62,700 基因 (蛋白编码 20,046, lncRNA 18,866, 假基因 12,755) | Human (GENCODE v44) | BED6 ✓ |

**问题:**
- **chr22_20samples命名不匹配**: 文件名称"20samples"但实际含274个个体
- **human_chr22_variants.vcf.gz覆盖极窄**: 仅~4.3 Kbp (<0.01% chr22)，实际为基因区域切片
- **染色体命名不一致**: ensembl_regulatory用`1,2,X,Y`, gencode_v44用`chr1,chr2`前缀

---

### 2.2 表观遗传学 (02_epigenetics) — 24文件, 全部通过, 含4个问题

| 文件 | 大小 | 统计 | 细胞/组织 | 格式 |
|------|------|------|----------|------|
| CTCF_GM12878.narrowPeak.gz | 0.98 MB | 44,982 CTCF ChIP-seq峰 | GM12878 (淋巴母细胞) | narrowPeak ✓ |
| H3K4me3_GM12878_rep1.narrowPeak.gz | 0.87 MB | 74,470 H3K4me3 ChIP-seq峰 | GM12878 | narrowPeak ✓ |
| cpgIslandExt_hg38.bed | 1.1 MB | 32,038 CpG岛 | Human (UCSC hg38) | BED6 ✓ |
| GSE50498_series_matrix.txt.gz | 62.4 MB | 48样本 (24年轻/24年老), 237,318 探针 | 人骨骼肌 (vastus lateralis) | GEO Matrix ✓ |
| GSE75248_series_matrix.txt.gz | 43.5 MB | 335胎盘样本, 16,714 探针 | 人胎盘 | GEO Matrix ✓ |
| roadmap_E001-E129_15state.bed.gz (7文件) | 16.0 MB | 280K-511K ChromHMM片段 | ESC/H1/中内胚层/血液/肝/脑/成骨 | BED4 ✓ |
| roadmap_metadata.tsv | 18 KB | 127个表观基因组元数据 | — | TSV ✓ |
| chipatlas_antigenList.tsv | 9.2 MB | 7,567抗原 × 11基因组 | — | TSV ✓ |
| chipatlas_celltypeList.tsv | 9.3 MB | 9,121细胞类型 × 11基因组 | — | TSV ✓ |
| chipatlas_experimentList.tsv | 287.7 MB | 741,497 实验 | 全物种 | TSV (无表头) ⚠ |
| chipatlas BED峰文件 (7个) | 9.5 MB | CTCF×3 (25K-43K峰), TP53×2 (3.6K峰), PARK7 (165峰), SRX018625 (6.1K峰) | Human hg38 | narrowPeak-like ✓ |

**问题:**
- **GSE50498截断**: 仅含237,318/485,577探针 (~49%), 经预过滤
- **GSE75248严重截断**: 仅含16,714/485,577探针 (~3.4%), 仅为统计显著的差异甲基化位点
- **roadmap_E129_lung命名错误**: E129是**成骨细胞(Osteoblast)**, 非肺(lung)。应按官方元数据命名为`roadmap_E129_osteoblast`
- **染色体集不一致**: CTCF_GM12878仅用标准chr1-22,X; H3K4me3_GM12878 (同一细胞系) 含alt contigs
- **chipatlas_experimentList.tsv缺少列标题**
- **PARK7 BED仅165峰** — 对于TF ChIP-seq异常偏低

---

### 2.3 转录组学 (03_transcriptomics) — 7文件, 全部通过

| 文件 | 大小 | 基因数 | 样本数 | 组织/条件 | 数据类型 |
|------|------|--------|--------|----------|---------|
| GSE147507_RawReadCounts_Human.tsv.gz | 1.9 MB | 21,797 | 78 | COVID-19 人气道细胞系 | Raw counts |
| GSE152075_raw_counts.txt.gz | 6.8 MB | 35,784 | 484 | COVID-19 (NHBE/A549/Calu3) | Raw counts |
| gtex_v10_gene_tpm.gct.gz | 8.4 MB | 59,033 | 68组织 | GTEx 多组织中位数 | Median TPM |
| gtex_v10_tissue_bladder_tpm.gct.gz | 10.1 MB | 59,033 | 77 | 膀胱 | Per-sample TPM |
| gtex_v10_tissue_kidney_cortex_tpm.gct.gz | 13.2 MB | 59,033 | 104 | 肾皮质 | Per-sample TPM |
| gtex_v10_tissue_liver_tpm.gct.gz | 29.4 MB | 59,033 | 262 | 肝脏 | Per-sample TPM |

**问题:**
- **GSE152075分隔符不一致**: 使用空格而非制表符, 需`split(\s+)`解析
- **gtex_v10_gene_tpm命名含混**: 实际为中位数TPM值(68个组织列), 非每个样本TPM

---

### 2.4 蛋白组学 (04_proteomics) — 5文件, 全部通过

| 文件 | 大小 | 蛋白/基因数 | 样本数 | 定量方式 | 物种 |
|------|------|------------|--------|---------|------|
| cptac_BRCA_proteomics.csv | 26.7 MB | 10,113 | 153 | log2 TMT (0%缺失) | Human ✓ |
| cptac_GBM_proteomics.csv | 20.6 MB | 10,842 | 110 | log2 TMT (0%缺失) | Human ✓ |
| PXD022214_proteinGroups.txt | 3.0 MB | 1,485 | 13 | LFQ/iBAQ (27.4%缺失) | Human (重新映射) |
| proteinatlas.tsv | 41.1 MB | 20,162基因 | 119列注释 | N/A (基因中心) | Human ✓ |

**数据特征:**
- CPTAC数据为log2转换、完全无缺失值
- Human Protein Atlas覆盖: 蛋白组织分布(19,297基因)、亚细胞定位、抗体可靠性(IHC)
- PXD022214的27.4% LFQ缺失率为无标记蛋白组学典型水平

---

### 2.5 代谢组学 (05_metabolomics) — 19文件, 全部通过

#### MetaboAnalyst 示例数据集 (9文件)

| 文件 | 大小 | 物种 | 平台 | 样本 | 特征 |
|------|------|------|------|------|------|
| metaboanalyst_human_cachexia.csv | 32 KB | Human | ¹H NMR | 77 尿液 | 63 代谢物 |
| metaboanalyst_nmr_bins.csv | 77 KB | Human | ¹H NMR | 50 尿液 | 200 bins |
| metaboanalyst_nmr_peaks.zip | 41 KB | Human | ¹H NMR | 50 尿液 | 峰列表 |
| metaboanalyst_cow_diet.csv | 10 KB | Bovine | ¹H NMR | 39 瘤胃液 | 47 代谢物 |
| metaboanalyst_time_series.csv | 2.8 KB | Bovine | ¹H NMR | 14 尿液 | 32 化合物 |
| metaboanalyst_lcms_table.csv | 48 KB | Mouse | LC-MS | 12 脊髓 | 410 峰 |
| metaboanalyst_lcms_3col_peaks.zip | 60 KB | Mouse | LC-MS | 12 脊髓 | 3列峰 |
| metaboanalyst_MouseLiver_negative.mzTab | 1.4 MB | Mouse | LC-MS | 15 肝脏 | mzTab 2.0 |
| metaboanalyst_gcms_tms_height.mzTab | 237 KB | Arabidopsis | GC-MS | 6 叶片 | mzTab 2.0 |

#### LC-MS 定量数据 (MetaboLights)

| 文件 | 大小 | 特征数 | 样本数 | 平台 | 研究设计 |
|------|------|--------|--------|------|---------|
| MTBLS670_POS_maf.tsv | 562 KB | 866 命名代谢物 | 36 | LC-MS 正离子 | 人血浆, 蛋白酶K处理 vs 对照 |
| MTBLS670_sample_metadata.txt | 4 KB | — | 19 | — | Homo sapiens (NCBITAXON:9606) |
| MTBLS3800_sample_metadata.csv | 8 KB | — | 172 | — | COVID-19 临床队列 |
| MTBLS3800_supplementary.xlsx | 595 KB | 16 tables | 172 | LC-MS 正/负离子 | COVID-19 严重程度分级

#### ¹H NMR 数据 (Metabolomics Workbench)

| 文件 | 大小 | 特征数 | 样本数 | 平台 | 研究设计 |
|------|------|--------|--------|------|---------|
| ST003013_AN004946_Results.txt | 7.3 MB | 4,000 NMR bins | 195 | ¹H NMR 600MHz | **食管鳞状细胞癌 (ESCC)** 血清: 108 术后 vs 87 健康对照 |
| ST003013_sample_metadata.csv | 3 KB | — | 195 | — | 样本分组: ESCC_PostOperation (108) / Healthy_Control (87) |
| ST003014_AN004947_Results.txt | 2.1 MB | 1,600 NMR bins | 147 | ¹H NMR 600MHz | **ESCC** 尿液: 108 ESCC vs 39 健康对照 |
| ST003014_sample_metadata.csv | 2 KB | — | 147 | — | 样本分组: ESCC (108) / Healthy_Control (39) |
| ST003015_AN004948_Results.txt | 4.5 MB | 4,250 NMR bins | 108 | ¹H NMR 600MHz | **ESCC** 组织: 54 肿瘤 vs 54 正常 (配对设计) |
| ST003015_sample_metadata.csv | 2 KB | — | 108 | — | 样本分组: Tumor_Tissue (54) / Normal_Tissue (54) |

**关键修正:**
- ST003013/14/15 的真实疾病为**食管鳞状细胞癌 (Esophageal Squamous Cell Carcinoma, ESCC)**, 非子宫内膜癌。来自同一发表研究的三部分 (NMR- and MS-based omics reveal characteristic metabolome atlas... ESCC, 2022)
- MTBLS670 物种已通过 MetaboLights 官方元数据确认: Homo sapiens (NCBITAXON:9606), 人血浆, 蛋白酶K处理实验
- MTBLS3800 为 COVID-19 血浆 LC-MS 代谢组学, 172样本分6组 (Control/Asymptomatic/Mild/Severe/Discharged/Deceased)

**已知问题:**
- MTBLS670_POS_maf.tsv 中 taxid/species 列为空, 但外部元数据(s_MTBLS670.txt)确认人类来源
- ST NMR 文件为 bin 强度矩阵, 不含已鉴定代谢物名称, 需下游处理
- MTBLS670 全特征 XLSX (检测标志 1/0, 非定量) 已删除; 定量数据见 MAF 文件
- MW (Metabolomics Workbench) HTTP 下载需浏览器会话, 元数据通过网页抓取获取
- 非人类 MetaboAnalyst 数据集 (5个) 保留作为格式参考和分析练习

---

### 2.6 多组学整合 (06_multiomics) — 64文件, 全部通过

#### TCGA BRCA 数据集 (5文件)

| 文件 | 大小 | 样本 | 特征 | 格式 |
|------|------|------|------|------|
| mrna.csv | 31.9 MB | 988 | 2,000基因 | CSV (逗号) ✓ |
| mirna_raw.csv | 0.8 MB | 988 | 184 miRNA | CSV (逗号) ✓ |
| protein.csv | 1.0 MB | 379 | 142蛋白 | CSV (空格) ✓ |
| clinical.csv | 2.6 MB | 989 | 217临床变量 | CSV ✓ |
| subtype.txt | 8.7 KB | 989 | PAM50亚型 | 空格分隔 ✓ |

- **样本ID一致性验证**: mRNA与miRNA完美匹配(988/988)
- **偏差**: clinical含989条记录,患者A0SN有临床/亚型但无组学数据 (TCGA常见模式)

#### MLOmics 泛癌 (3文件)

| 文件 | 大小 | 特征 | 样本 | 与预期比较 |
|------|------|------|------|-----------|
| Pan-cancer_mRNA.csv | 317.7 MB | 3,217 | 8,314 | **+1特征** (期望3,216) |
| Pan-cancer_miRNA.csv | 59.0 MB | 383 | 8,314 | 完全匹配 ✓ |
| Pan-cancer_label_num.csv | 29.9 KB | 8,314标签 | — | 完全匹配 ✓ |

#### CancerMOBI-Bench (54文件)

| 类别 | 文件数 | 总大小 | 状态 |
|------|--------|--------|------|
| Drug Response PKL | 2 | 131.5 MB | 有效pickle协议4 ✓ |
| Synthetic InterSIM (6 shift × 4类型) | 24 | 71.5 MB | 全部完整一致 ✓ |
| InterSIM参考值 | 10 | 1.0 MB | 完整 ✓ |
| TCGA映射/支持文件 | 8 | 67.8 MB | 完整 ✓ |
| 背景知识集(BK) | 8 | 8.2 MB | 完整 ✓ |
| STRING PPI网络 | 1 | 11.8 MB | 完整 ✓ |

---

### 2.7 临床医学统计 (07_clinical_stats) — 20文件, 全部通过

| 类别 | 文件数 | 关键统计 |
|------|--------|---------|
| CDISC ADaM (ADSL/ADAE/ADLBC/ADTTE) | 4 | 254受试者, 1,191不良事件, 74,264实验室记录, CDISCPILOT01 |
| FDA FAERS | 1 | 750报告, 370药物, 单季度快照(2020Q1) |
| 肿瘤生存数据 | 6 | 198-686患者, 事件率23%-72% |
| GEO临床注释 | 5 | 198-585患者, 含分子分型/突变/随访 |
| 移植纵向数据 | 2 | 肾移植(863行), 心脏移植(172行) |
| MIMIC-III | 6 | 100患者, 275入院, 140 ICU, 4,506诊断码, 107K实验室, 669K床旁记录 |

**生存数据事件率:**
- gbsg2乳腺癌: 56.4% RFS事件
- GSE7390乳腺癌: 28.3%死亡, 46.0% RFS事件
- GSE10846 DLBCL: 39.3%死亡
- GSE39582结直肠癌: 33.7%死亡
- lung_cancer NSCLC: 72.4%死亡
- kidney_transplant: 16.2%死亡
- stanford_heart_transplant: 43.6%死亡

**已知问题:**
- CDISC文件含SAS浮点artifact (5.4e-79应视为0)
- GSE25066含复杂CSV引号字段,需proper CSV parser
- FDA FAERS所有记录同一received_date (单季度提取)

---

### 2.8 生物统计学 (08_biostatistics) — 62/64通过, 2个文件损坏

| 数据类别 | 文件数 | 代表性数据集 | 记录数 |
|---------|--------|------------|--------|
| 公共卫生调查 | 5 | CDC BRFSS, CDC PLACES, NHANES, Framingham | 10K-124万 |
| 全球卫生 (IHME/WHO) | 14 | 预期寿命, 儿童死亡, 疟疾, TB, 疫苗 | 1.3K-45K |
| COVID-19 (OWID/JHU) | 5 | 全球确诊/死亡, 超额死亡, 猴痘 | 290-42.9万 |
| 流行病学研究 | 10 | MONICA, nassCDS, NMES1988, pbc | 189-26K |
| 纵向/重复测量 | 7 | flchain, colon, bladder, transplant | 125-7,874 |
| 病例-对照 | 8 | pima_diabetes, esoph, nwtco | 88-4,028 |
| 医疗利用 | 6 | DoctorContacts, HI, medpar | 1.5K-22K |
| 死亡/死亡原因 | 5 | NCHS, CDC ICD-10, 烟草归因 | 5.5K-10.9K |

#### 关键数据集验证:

| 指标 | NHANES | Framingham |
|------|--------|------------|
| 记录数 | 10,000 ✓ | 4,238 ✓ |
| 变量数 | 76 ✓ | 16 ✓ |
| 变量域 | 人口学+人体测量+生命体征+实验室+健康行为+心理健康 | CVD风险因素+10年CHD预测 |

#### ⚠️ 数据损坏 (2文件):

1. **cdc_brfss_health_indicators.csv** (398 MB): **尾部截断** — 最后一行不完整, 在行中间截断, 缺少末尾换行符。约丢失半行数据。前1,240,004行完整。

2. **cdc_places_health_outcomes.csv** (276 MB): **尾部损坏** — 最后一条CSV记录截断后附加了HTTP 500 JSON错误响应(`{"error":true,"message":"Internal error","status":500}`)。前~1,209,514行完整。

**重新下载建议**: 这两个文件为CDC API下载, 如尾部记录至关重要, 可从原始API重新获取。

---

### 2.9 微生物组学 (09_microbiome) — 12文件, 全部通过

| 来源 | 文件 | 大小 | 统计 |
|------|------|------|------|
| HMP V13 | hmp_otu_table_v13.txt.gz | 5.6 MB | 43,140 OTU × 2,910样本 (QIIME v1.3.0) |
| HMP V35 | hmp_otu_table_v35.txt.gz | 9.2 MB | 45,383 OTU × 4,788样本 |
| HMP | hmp_v13_sample_map.txt | 0.6 MB | 4,069行, 2,817唯一PSN, 14列元数据 |
| HMP | hmp_v35_sample_map.txt | 1.0 MB | 6,909行, 4,735唯一PSN |
| HMP | hmp_variable_dictionary.csv | 134 KB | 789个变量定义 |
| MGnify | genomes_metadata.tsv | 109.8 MB | 289,232基因组, 24门, 3,443种, 101国 |
| MGnify | MGYG000000001.fna | 3.1 MB | 129 contigs, 3.22 Mbp, N50=47,870 bp |
| MGnify | MGYG000000001.faa | 1.0 MB | 3,182蛋白 |
| MGnify | MGYG000000001.gff | 4.1 MB | 57,130行GFF3, 3,182 CDS + 63 ncRNA |

**交叉验证通过:**
- MGYG000000001 FNA/FAA/GFF/元数据完全一致 (基因组大小3,221,717 bp, N50=47,870)
- HMP OTU表与样本映射文件间的PSN覆盖率差异(93/53缺失)为QC过滤后的预期结果

---

## 三、问题汇总

### 严重 (数据完整性问题, 需重新下载)

| # | 文件 | 问题 | 建议 |
|---|------|------|------|
| 1 | `08_biostatistics/cdc_brfss_health_indicators.csv` | 最后一行中途截断 | 从CDC API重新下载 |
| 2 | `08_biostatistics/cdc_places_health_outcomes.csv` | 尾部附加HTTP 500 JSON错误 | 从CDC API重新下载 |

### 中等 (命名/标注/格式不一致)

| # | 文件 | 问题 |
|---|------|------|
| 3 | `01_genomics/chr22_20samples.*` | 文件名"20samples"但含274个个体 |
| 4 | `02_epigenetics/roadmap_E129_lung_*` | 命名错误: E129是成骨细胞,非肺 |
| 5 | `02_epigenetics/GSE50498` | 仅~49%探针(237K/485K),经预过滤 |
| 6 | `02_epigenetics/GSE75248` | 仅~3.4%探针(16.7K/485K),仅差异位点 |
| 7 | `05_metabolomics/MTBLS670` | taxid/species列为空,无法内部确认人类来源 |
| 8 | `06_multiomics/Pan-cancer_mRNA.csv` | 3,217特征 vs 预期3,216 (多1个) |
| 9 | `06_multiomics/cancermobi_bench_data.zip` | 不完整下载(59MB/1,216MB) — **已在审计前删除** |

### 轻微 (技术注意项)

| # | 文件 | 问题 |
|---|------|------|
| 10 | `01_genomics/human_chr22_variants.vcf.gz` | 仅覆盖~4.3 Kbp,命名暗示染色体范围 |
| 11 | `01_genomics/` BED染色体命名 | ensemble_regulatory用`1`, gencode用`chr1` — 合并时需统一 |
| 12 | `02_epigenetics/` GM12878峰文件 | CTCF仅标准染色体, H3K4me3含alt contigs |
| 13 | `02_epigenetics/chipatlas_experimentList.tsv` | 缺少列标题 |
| 14 | `03_transcriptomics/GSE152075` | 空格分隔(非tab), 扩展名`.txt`而非`.tsv` |
| 15 | `03_transcriptomics/gtex_v10_gene_tpm` | 实际为中位数TPM, 非每个样本 |
| 16 | `07_clinical_stats/CDISC` 文件 | SAS浮点artifact (5.4e-79 = 0) |
| 17 | `07_clinical_stats/GSE25066` | 引号内嵌逗号, 需proper CSV parser |

---

## 四、物种验证一览

| 目录 | 验证方法 | 结果 |
|------|---------|------|
| 01_genomics | VCF头部声明/GenBank物种注释/UniProt `OS=Homo sapiens` | ✓ 全部人类 |
| 02_epigenetics | GEO平台taxid=9606/GM12878细胞系/UCSC hg38 | ✓ 全部人类 |
| 03_transcriptomics | 基因符号/GEO物种/GTEX样本ID | ✓ 全部人类 |
| 04_proteomics | ENSP前缀/UniProt ID/基因符号 | ✓ 全部人类 |
| 05_metabolomics | ⚠️ 文件内无物种字段 — 需仓库交叉引用 | ⚠️ 推断为人类 |
| 06_multiomics | TCGA条码/hsa-miRNA前缀/人类基因符号 | ✓ 全部人类 |
| 07_clinical_stats | GSE39582 `organism=Homo sapiens`/MIMIC人口学/GEO物种 | ✓ 全部人类 |
| 08_biostatistics | CDC/WHO/IHME人口健康数据 | ✓ 全部人类 |
| 09_microbiome | HMP = 人类微生物组计划/MGnify = 人类肠道目录 | ✓ 全部人类宿主 |

---

## 五、数据格式分布

| 格式类型 | 文件数 | 示例文件 |
|---------|--------|---------|
| CSV (逗号分隔) | ~120 | Pan-cancer_mRNA.csv, clinical.csv, nhanes_survey_data.csv |
| TSV (制表分隔) | ~25 | chipatlas_antigenList.tsv, genomes_metadata.tsv |
| GCT v1.2 | 4 | gtex_v10_*.gct.gz |
| BED (3-12列) | 12 | cpgIslandExt, roadmap_15state, gencode_v44 |
| narrowPeak | 2 | CTCF_GM12878, H3K4me3_GM12878 |
| FASTA | 4 | human_genes_cdna.fa, human_proteins.fa, MGYG*.fna/faa |
| VCF v4.1 | 1 | human_chr22_variants.vcf.gz |
| GFF3 | 1 | MGYG000000001.gff |
| PLINK binary | 3 | chr22_20samples.bed/.bim/.fam |
| GEO Series Matrix | 2 | GSE50498, GSE75248 |
| MaxQuant proteinGroups | 1 | PXD022214_proteinGroups.txt |
| QIIME OTU table | 2 | hmp_otu_table_v*.txt.gz |
| Python pickle | 2 | cancermobi_*drug_response*.pkl |
| R data (.rda) | 1 | breast.TCGA.rda |

---

## 六、总结

- **数据完整性**: 207/209文件完整无损坏 (99.0%)
- **物种正确性**: 所有可验证文件确认人类来源 (代谢组学4文件需外部验证)
- **格式正确性**: 所有文件符合其声称的格式标准
- **内部一致性**: 多文件关联数据交叉验证一致 (GTEx 4个GCT文件基因集一致; MGnify FNA/FAA/GFF/元数据一致; TCGA mRNA/miRNA样本ID一致)
- **建议操作**: 重新下载2个CDC损坏文件; 重命名roadmap_E129文件; 更新format docs以反映实际文件清单
