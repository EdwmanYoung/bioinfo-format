## 一、多组学综合基准数据集（强烈推荐）

### 1. MLOmics — 癌症多组学机器学习数据库
| 项目 | 详情 |
|------|------|
| **简介** | 包含8,314个患者样本，覆盖32种癌症类型，整合基因组、表观组、转录组、蛋白组四种组学数据，已预处理为可直接用于机器学习任务的格式 |
| **数据类型** | 基因组、表观基因组、转录组、蛋白组 |
| **下载地址** | [Figshare](https://figshare.com/articles/dataset/MLOmics_Cancer_Multi-Omics_Database_for_Machine_Learning/28729127) |
| **GitHub** | [chenzRG/Cancer-Multi-Omics-Benchmark](https://github.com/chenzRG/Cancer-Multi-Omics-Benchmark) |
| **相关文章** | Li et al. *Cancer Multi-Omics Database for Machine Learning*. Nature Scientific Data (2025)  |

### 2. CancerMOBI-Bench — 多组学生物标志物发现基准
| 项目 | 详情 |
|------|------|
| **简介** | 评估多组学生物标志物发现计算方法的基准平台，包含5个TCGA癌症数据集和20种基线方法 |
| **数据类型** | 基因组、转录组、表观组、蛋白组 |
| **下载地址** | [Zenodo](https://doi.org/10.5281/zenodo.17860662) |
| **GitHub** | [athanzli/CancerMOBI-Bench](https://github.com/athanzli/CancerMOBI-Bench) |
| **相关文章** | Li et al. *Benchmarking computational methods for multi-omics biomarker discovery in cancer*. Briefings in Bioinformatics (2026)  |

### 3. COMET — 综合生物多组学评估基准
| 项目 | 详情 |
|------|------|
| **简介** | 首个涵盖DNA、RNA、蛋白的跨组学综合基准，包含17个多样化任务 |
| **数据类型** | DNA、RNA、蛋白序列及跨分子任务 |
| **相关文章** | *COMET: Benchmark for Comprehensive Biological Multi-Omics Evaluation Tasks and Language Models* (2024)  |

---

## 二、基因组学

### 1. TCGA (The Cancer Genome Atlas)
| 项目 | 详情 |
|------|------|
| **简介** | 里程碑式癌症基因组学项目，提供超过20,000个原发癌症和匹配正常样本的分子特征数据 |
| **数据类型** | 基因组、转录组、表观组、蛋白组、临床元数据 |
| **下载地址** | [GDC Data Portal](https://portal.gdc.cancer.gov/) |
| **分析平台** | [cBioPortal](https://www.cbioportal.org/) |
| **相关文章** | Weinstein et al. *The Cancer Genome Atlas Pan-Cancer analysis project*. Nature Genetics (2013) |

### 2. 1000 Genomes Project
| 项目 | 详情 |
|------|------|
| **简介** | 人类遗传变异参考数据集，提供全球人群的SNP、Indel和结构变异数据 |
| **下载地址** | [NCBI FTP](https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/) |
| **相关文章** | 1000 Genomes Project Consortium. *A global reference for human genetic variation*. Nature (2015) |

### 3. GSA (Genome Sequence Archive) — 中国组学数据存储库
| 项目 | 详情 |
|------|------|
| **简介** | 中国基因组数据存储库，支持WGS、WES、RNA-Seq等数据归档 |
| **下载地址** | [https://ngdc.cncb.ac.cn/gsa-human](https://ngdc.cncb.ac.cn/gsa-human) |
| **相关文章** | 中国胰腺癌研究：WGS/WES/RNA-Seq数据，登录号 HRA005195  |

---

## 三、表观遗传学

### 1. ENCODE (Encyclopedia of DNA Elements)
| 项目 | 详情 |
|------|------|
| **简介** | 人类基因组功能元件百科全书，包含ChIP-seq、ATAC-seq、DNase-seq、甲基化等多种表观组数据 |
| **数据类型** | ChIP-seq、ATAC-seq、DNase-seq、WGBS、RNA-seq |
| **下载地址** | [ENCODE Portal](https://www.encodeproject.org/) |
| **批量下载** | 通过REST API或metadata TSV文件批量下载 |
| **相关文章** | *Regulatory genomic circuitry of human disease loci by integrative epigenomics*. Nature (2021)  |

### 2. Roadmap Epigenomics
| 项目 | 详情 |
|------|------|
| **简介** | 125种人类细胞/组织的表观基因组图谱 |
| **下载地址** | [GEO Roadmap](https://www.ncbi.nlm.nih.gov/geo/roadmap/epigenomics/) |
| **可视化** | [UCSC Track Hub](http://genome.ucsc.edu/) |
| **相关文章** | Kundaje et al. *Integrative analysis of 111 reference human epigenomes*. Nature (2015) |

### 3. ChIP-Atlas
| 项目 | 详情 |
|------|------|
| **简介** | 整合超过30万个ChIP-seq、ATAC-seq和Bisulfite-seq实验数据 |
| **下载地址** | [https://chip-atlas.org](https://chip-atlas.org) |
| **相关文章** | Oki et al. *ChIP-Atlas 2021 update*. Nucleic Acids Research (2021)  |

---

## 四、转录组学

### 1. GEO (Gene Expression Omnibus)
| 项目 | 详情 |
|------|------|
| **简介** | 高通量基因表达和功能基因组学数据公共存储库，含芯片和测序数据 |
| **下载地址** | [https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/) |
| **批量下载** | 使用GEOquery R包或SRA Toolkit |
| **相关文章** | 多组学整合分析示例：GSE9327, GSE32018, GSE56315等DLBCL数据集  |

### 2. GTEx (Genotype-Tissue Expression)
| 项目 | 详情 |
|------|------|
| **简介** | 人类组织基因型-表达关联项目，提供多组织基因表达数据 |
| **下载地址** | [GTEx Portal](https://gtexportal.org/) |
| **相关文章** | GTEx Consortium. *Genetic effects on gene expression across human tissues*. Nature (2017) |

### 3. SRA (Sequence Read Archive)
| 项目 | 详情 |
|------|------|
| **简介** | 高通量测序原始数据存储库 |
| **下载地址** | [https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi) |
| **工具** | SRA Toolkit: `prefetch` + `fasterq-dump` |

---

## 五、蛋白组学

### 1. PRIDE (PRoteomics IDEntifications Database)
| 项目 | 详情 |
|------|------|
| **简介** | 蛋白质组学数据主要存储库，支持质谱鉴定数据 |
| **下载地址** | [https://www.ebi.ac.uk/pride/](https://www.ebi.ac.uk/pride/) |
| **相关文章** | 多组学整合分析中常用PRIDE存储蛋白组数据  |

### 2. CPTAC (Clinical Proteomic Tumor Analysis Consortium)
| 项目 | 详情 |
|------|------|
| **简介** | 临床蛋白组肿瘤分析联盟，提供癌症蛋白组学数据 |
| **下载地址** | [CPTAC Data Portal](https://proteomics.cancer.gov/data-portal) |
| **相关文章** | CPTAC系列文章，见Nature系列 |

### 3. ProteomicsDB
| 项目 | 详情 |
|------|------|
| **简介** | 蛋白质组学数据库，含癌症蛋白组谱和药物-靶点互作 |
| **下载地址** | [https://www.proteomicsdb.org/](https://www.proteomicsdb.org/) |

---

## 六、代谢组学

### 1. Metabolomics Workbench
| 项目 | 详情 |
|------|------|
| **简介** | NIH代谢组学数据存储库，含LC-MS、GC-MS、NMR数据 |
| **下载地址** | [https://www.metabolomicsworkbench.org/](https://www.metabolomicsworkbench.org/) |
| **示例数据** | 食管癌代谢组学：Project ID PR001876 (DOI: 10.21228/M87426)  |
| **相关文章** | 胰腺癌脂质组学：Study ID ST003734  |

### 2. MetaboLights
| 项目 | 详情 |
|------|------|
| **简介** | EBI代谢组学数据存储库 |
| **下载地址** | [https://www.ebi.ac.uk/metabolights/](https://www.ebi.ac.uk/metabolights/) |
| **示例** | 拟南芥根分泌物代谢组：MTBLS441  |

### 3. Human Metabolome Database (HMDB)
| 项目 | 详情 |
|------|------|
| **简介** | 人类代谢物综合数据库 |
| **下载地址** | [https://hmdb.ca/](https://hmdb.ca/) |

---

## 七、微生物组学 / 宏基因组学

### 1. HMP (Human Microbiome Project)
| 项目 | 详情 |
|------|------|
| **简介** | 人类微生物组计划，提供16S rRNA和鸟枪法宏基因组数据 |
| **下载地址** | [HMP DACC](https://www.hmpdacc.org/) |
| **SRA项目** | SRP002395 (16S), SRP002012 (454) |
| **相关文章** | 超过5,700个样本和10,000个测序准备的数据  |

### 2. MGnify (EBI)
| 项目 | 详情 |
|------|------|
| **简介** | EBI微生物组分析资源，提供宏基因组分析流程和基因组目录 |
| **下载地址** | [https://www.ebi.ac.uk/metagenomics/](https://www.ebi.ac.uk/metagenomics/) |
| **FTP** | [https://www.ebi.ac.uk/metagenomics/browse/genomes](https://www.ebi.ac.uk/metagenomics/browse/genomes) |
| **API工具** | [mg-toolkit](https://github.com/EBI-Metagenomics/emg-toolkit)  |
| **相关文章** | Mitchell et al. *MGnify: the microbiome analysis resource in 2020*. NAR (2020)  |

### 3. NCBI SRA 宏基因组数据
| 项目 | 详情 |
|------|------|
| **下载地址** | [https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi) |
| **工具** | SRA Toolkit: `parallel-fastq-dump` |
| **相关文章** | 宏基因组数据下载和分析流程  |

---

## 八、临床统计学 / 生物统计学

### 1. SEER (Surveillance, Epidemiology, and End Results)
| 项目 | 详情 |
|------|------|
| **简介** | 美国癌症统计参考数据集，用于竞争风险分析 |
| **下载地址** | [SEER Data Access](https://seer.cancer.gov/data/access.html) |
| **使用要求** | 需申请SEER Research Plus数据权限，完成SEER*Stat账户认证 |
| **相关文章** | 美国癌症统计公共使用数据库  |

### 2. NHANES (National Health and Nutrition Examination Survey)
| 项目 | 详情 |
|------|------|
| **简介** | 美国人群健康和营养状况综合调查，含问卷、体检和实验室数据 |
| **下载地址** | [https://wwwn.cdc.gov/nchs/nhanes/default.aspx](https://wwwn.cdc.gov/nchs/nhanes/default.aspx) |
| **数据格式** | SAS Transport (.XPT) 或 CSV |
| **R包** | `RNHANES`包可直接下载和分析 |
| **相关文章** | CDC NHANES官方文档  |

### 3. MIMIC (Medical Information Mart for Intensive Care)
| 项目 | 详情 |
|------|------|
| **简介** | 重症监护医学信息数据库，含去标识化的电子病历数据 |
| **下载地址** | [PhysioNet](https://physionet.org/content/mimiciii/1.4/) |
| **Demo数据** | [MIMIC-IV Demo](https://physionet.org/static/published-projects/mimic-iv-demo/mimic-iv-clinical-database-demo-2.2.zip) |
| **使用要求** | 需注册PhysioNet账户，完成CITI培训并签署数据使用协议 |
| **相关文章** | MIMIC系列文章，见Nature系列和PhysioNet引用  |

---

## 九、数据下载工具推荐

| 工具 | 用途 | 下载地址 |
|------|------|----------|
| **SRA Toolkit** | NCBI SRA数据下载 | [https://github.com/ncbi/sra-tools](https://github.com/ncbi/sra-tools) |
| **GEOquery** | GEO数据R包下载 | Bioconductor: `BiocManager::install("GEOquery")` |
| **TCGAbiolinks** | TCGA数据R包下载 | Bioconductor: `BiocManager::install("TCGAbiolinks")` |
| **mg-toolkit** | MGnify数据批量下载 | [GitHub](https://github.com/EBI-Metagenomics/emg-toolkit) |
| **RNHANES** | NHANES数据R包分析 | CRAN: `install.packages("RNHANES")` |

---

