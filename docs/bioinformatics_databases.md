# Bioinformatics Public Databases — Complete Reference

## 目录

1. [综合数据中心](#一综合数据中心)
2. [基因组学](#二基因组学)
3. [表观遗传学](#三表观遗传学)
4. [转录组学](#四转录组学)
5. [蛋白组学](#五蛋白组学)
6. [代谢组学](#六代谢组学)
7. [微生物组学](#七微生物组学)
8. [癌症多组学](#八癌症多组学)
9. [临床/流行病学](#九临床流行病学)
10. [通路与互作](#十通路与互作)
11. [蛋白结构与功能](#十一蛋白结构与功能)
12. [变异与疾病](#十二变异与疾病)
13. [单细胞组学](#十三单细胞组学)
14. [数据下载工具](#十四数据下载工具)

---

## 一、综合数据中心

全球三大生物信息学数据中心，互为镜像，提供多类型数据存储与检索。

### NCBI (美国国家生物技术信息中心)
- **网站**: https://www.ncbi.nlm.nih.gov
- **涵盖**: GenBank, GEO, SRA, dbSNP, PubMed, RefSeq, ClinVar, dbGaP, SRA
- **API**: Entrez Programming Utilities (E-utilities), `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`

### EMBL-EBI (欧洲生物信息学研究所)
- **网站**: https://www.ebi.ac.uk
- **涵盖**: ENA, ArrayExpress, PRIDE, Expression Atlas, MetaboLights, AlphaFold DB, UniProt, GWAS Catalog
- **API**: RESTful APIs, dbfetch

### DDBJ (日本 DNA 数据库)
- **网站**: https://www.ddbj.nig.ac.jp
- **涵盖**: DDBJ Sequence Read Archive (DRA), DDBJ Omics Archive

### CNCB/NGDC (中国国家生物信息中心)
- **网站**: https://ngdc.cncb.ac.cn
- **涵盖**: GSA (Genome Sequence Archive), GWH, Genome Variation Map, MethBank

---

## 二、基因组学

### 参考基因组与注释
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Ensembl** | 脊椎动物基因组浏览器与注释 | https://www.ensembl.org |
| **UCSC Genome Browser** | 多物种基因组浏览器, ENCODE 轨道 | https://genome.ucsc.edu |
| **GENCODE** | 人/小鼠高质量基因注释 | https://www.gencodegenes.org |
| **RefSeq** (NCBI) | 参考序列数据库 | https://www.ncbi.nlm.nih.gov/refseq |
| **GenBank** (NCBI) | 原始核苷酸序列 | https://www.ncbi.nlm.nih.gov/genbank |

### 遗传变异
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **dbSNP** (NCBI) | 单核苷酸多态性数据库 | https://www.ncbi.nlm.nih.gov/snp |
| **gnomAD** | 大规模人群等位基因频率 (141,456 个体) | https://gnomad.broadinstitute.org |
| **1000 Genomes Project** | 全球人类遗传变异参考 | https://www.internationalgenome.org |
| **1000 Genomes FTP** | — | https://ftp.1000genomes.ebi.ac.uk/vol1/ftp |
| **dbVar** (NCBI) | 基因组结构变异 | https://www.ncbi.nlm.nih.gov/dbvar |
| **DGVa** (EBI) | 基因组结构变异存档 | https://www.ebi.ac.uk/dgva |

### GWAS
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **GWAS Catalog** (EBI) | GWAS 结果汇总数据库 | https://www.ebi.ac.uk/gwas |
| **PGS Catalog** | 多基因风险评分目录 | https://www.pgscatalog.org |
| **OpenGWAS / IEU** | 大规模 GWAS 汇总统计 | https://gwas.mrcieu.ac.uk |

### 肿瘤基因组学 (见第八节)

---

## 三、表观遗传学

### 综合表观基因组
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **ENCODE** | 功能基因组元件百科全书 | https://www.encodeproject.org |
| **Roadmap Epigenomics** | 127 种人类参考表观基因组 | https://www.ncbi.nlm.nih.gov/geo/roadmap/epigenomics |
| **BLUEPRINT** | 血细胞表观基因组 | http://www.blueprint-epigenome.eu |
| **IHEC** | 国际人类表观基因组联盟 | https://ihec-epigenomes.org |
| **DeepBlue** | 表观基因组数据 API | https://deepblue.mpi-inf.mpg.de |

### 染色质与转录调控
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Cistrome DB** | ChIP-seq/ATAC-seq 综合数据库 | http://cistrome.org/db |
| **ChIP-Atlas** | 30万+ ChIP-seq/ATAC-seq 实验整合 | https://chip-atlas.org |
| **JASPAR** | 转录因子结合基序数据库 | https://jaspar.genereg.net |
| **HOCOMOCO** | 人/鼠转录因子结合模型 | https://hocomoco11.autosome.org |
| **ReMap** | 转录因子 ChIP-seq 图谱 | https://remap.univ-amu.fr |

### DNA 甲基化
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **MethBase** | DNA 甲基化数据库 | https://www.bioconductor.org/packages/methBase |
| **EWAS Atlas** | EWAS 知识库 | https://ngdc.cncb.ac.cn/ewas |
| **MethBank** | 单碱基分辨率甲基化组 | https://ngdc.cncb.ac.cn/methbank |
| **DiseaseMeth** | 人类疾病甲基化数据库 | http://bio-bigdata.hrbmu.edu.cn/diseasemeth |

---

## 四、转录组学

### 表达数据库
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **GEO** (NCBI) | 基因表达综合数据库, 最大公共转录组存储库 | https://www.ncbi.nlm.nih.gov/geo |
| **ArrayExpress** (EBI) | 功能基因组学数据存档 | https://www.ebi.ac.uk/biostudies/arrayexpress |
| **Expression Atlas** (EBI) | 跨条件/组织/物种基因表达 | https://www.ebi.ac.uk/gxa |
| **GTEx** | 基因型-组织表达, 54 组织 eQTL | https://gtexportal.org |
| **SRA** (NCBI) | 原始测序数据存档 | https://www.ncbi.nlm.nih.gov/sra |
| **ENA** (EBI) | 欧洲核苷酸存档 | https://www.ebi.ac.uk/ena |

### 重处理数据
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Recount3** | GEO/GTEx/TCGA 统一重处理 RNA-seq | https://rna.recount.bio |
| **ARCHS4** | GEO/SRA 统一处理表达矩阵 | https://maayanlab.cloud/archs4 |

### 转录因子/调控
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **TRANSFAC** | 转录因子结合位点数据库 | https://genexplain.com/transfac |
| **RegNetwork** | 转录/转录后调控网络 | https://regnetworkweb.org |
| **miRBase** | miRNA 序列与注释数据库 | https://www.mirbase.org |
| **starBase/ENCORI** | RNA-RNA/RNA-蛋白互作 | https://rnasysu.com/encori |

---

## 五、蛋白组学

### 蛋白组数据存储
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **PRIDE** (EBI) | 最大蛋白组学数据存储库 | https://www.ebi.ac.uk/pride |
| **ProteomeXchange** | 全球蛋白组学数据联盟 | http://www.proteomexchange.org |
| **MassIVE** (UCSD) | 质谱交互虚拟环境 | https://massive.ucsd.edu |
| **jPOST** | 日本蛋白组学标准存储库 | https://jpostdb.org |
| **iProX** | 中国蛋白组学数据存储 | https://www.iprox.cn |

### 蛋白注释与表达
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **UniProt** | 蛋白质序列与功能综合数据库 | https://www.uniprot.org |
| **Human Protein Atlas** | 蛋白表达、定位与病理 | https://www.proteinatlas.org |
| **CPTAC** | 临床肿瘤蛋白组分析联盟 | https://proteomics.cancer.gov/data-portal |
| **CPTAC Data Portal** | CPTAC 数据下载门户 | https://cptac-data-portal.georgetown.edu |
| **ProteomicsDB** | 癌症蛋白组谱与药物-靶点 | https://www.proteomicsdb.org |
| **PaxDb** | 蛋白丰度数据库 | https://pax-db.org |
| **PeptideAtlas** | 肽段鉴定与蛋白表达 | https://peptideatlas.org |

---

## 六、代谢组学

### 代谢组数据存储
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **MetaboLights** (EBI) | 最大代谢组学数据存储库 | https://www.ebi.ac.uk/metabolights |
| **Metabolomics Workbench** (NIH) | 代谢组学数据与实验方案 | https://www.metabolomicsworkbench.org |
| **Metabolomics Workbench REST API** | 编程访问 | https://www.metabolomicsworkbench.org/data/index.php |
| **GNPS** | 非靶向代谢组学分子网络 | https://gnps.ucsd.edu |
| **MetabolomeExpress** | GC-MS 代谢组学数据 | https://www.metabolome-express.org |

### 代谢物参考
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **HMDB** | 人类代谢组数据库 (217,920 代谢物) | https://hmdb.ca |
| **ChEBI** (EBI) | 生物活性化学实体 | https://www.ebi.ac.uk/chebi |
| **PubChem** (NCBI) | 化学物质与生物活性 | https://pubchem.ncbi.nlm.nih.gov |
| **LipidMaps** | 脂质分类与标准 | https://www.lipidmaps.org |
| **KEGG Compound** | KEGG 代谢物参考 | https://www.genome.jp/kegg/compound |
| **METLIN** | MS/MS 谱图库 (Scripps) | https://metlin.scripps.edu |
| **MoNA** | MassBank of North America, 谱图库 | https://mona.fiehnlab.ucdavis.edu |

### 分析平台
| 平台 | 功能 | 网址 |
|------|------|------|
| **MetaboAnalyst** | 代谢组学一站式分析 | https://www.metaboanalyst.ca |
| **Workflow4Metabolomics** | Galaxy 代谢组学工作流 | https://workflow4metabolomics.usegalaxy.fr |

---

## 七、微生物组学

### 微生物组数据
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **HMP DACC** (NIH) | 人体微生物组计划数据 | https://www.hmpdacc.org |
| **iHMP** | 整合人体微生物组计划 | https://www.hmpdacc.org/ihmp |
| **MGnify** (EBI) | 微生物组基因组目录与分析 | https://www.ebi.ac.uk/metagenomics |
| **MGnify FTP** | — | ftp://ftp.ebi.ac.uk/pub/databases/metagenomics |
| **MGnify Human Gut v2.0.2** | 人类肠道基因组目录 (289,232 基因组) | https://www.ebi.ac.uk/metagenomics/genome-catalogues/human-gut-v2-0 |
| **Earth Microbiome Project** | 全球微生物组 | https://earthmicrobiome.org |
| **gutMGene** | 肠道微生物-宿主基因互作 | https://bio-annotation.cn/gutmgene |
| **miFaser** | 微生物组功能注释 | https://mifaser.org |

### 参考数据库
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Greengenes2** | 16S rRNA 参考数据库 | https://ftp.microbio.me/greengenes_release |
| **SILVA** | rRNA 基因数据库 | https://www.arb-silva.de |
| **GTDB** | 基因组分类数据库 (317,542 基因组) | https://gtdb.ecogenomic.org |
| **RDP** | 核糖体数据库计划 | https://rdp.cme.msu.edu |
| **UNITE** | 真菌 ITS 数据库 | https://unite.ut.ee |

### 分析平台
| 平台 | 功能 | 网址 |
|------|------|------|
| **MicrobiomeAnalyst** | 微生物组一站式分析 | https://www.microbiomeanalyst.ca |
| **QIIME 2** | 微生物组分析流程 | https://qiime2.org |
| **MG-RAST** | 宏基因组快速注释 | https://www.mg-rast.org |

---

## 八、癌症多组学

| 数据库 | 描述 | 网址 |
|--------|------|------|
| **TCGA** (GDC) | 33 种癌症多组学 | https://portal.gdc.cancer.gov |
| **cBioPortal** | 整合多组学肿瘤数据可视化 | https://www.cbioportal.org |
| **ICGC** | 国际癌症基因组联盟 | https://dcc.icgc.org |
| **COSMIC** | 癌症体细胞突变目录 | https://cancer.sanger.ac.uk/cosmic |
| **CCLE** | 癌症细胞系百科全书 | https://sites.broadinstitute.org/ccle |
| **UCSC Xena** | 泛癌多组学浏览器 | https://xena.ucsc.edu |
| **TARGET** | 儿童癌症基因组 | https://ocg.cancer.gov/programs/target |
| **PCAWG** | 泛癌全基因组分析 | https://dcc.icgc.org/pcawg |
| **DepMap** | 癌症依赖性图谱 | https://depmap.org |

### 多组学基准数据集
| 数据集 | 描述 | 网址 |
|--------|------|------|
| **MLOmics** | 8,314 样本 × 32 种癌症 4 组学 | https://figshare.com/articles/dataset/MLOmics_Cancer_Multi-Omics_Database_for_Machine_Learning/28729127 |
| **CancerMOBI-Bench** | 5 TCGA 癌症 + 20 基线方法 | https://zenodo.org/doi/10.5281/zenodo.17860662 |
| **mixOmics breast.TCGA** | TCGA 乳腺癌 150 样本多组学 | https://github.com/mixOmicsTeam/mixOmics |
| **ASTERICS TCGA BRCA** | TCGA 乳腺癌导出 CSV | https://doi.org/10.15454/YNMQUY |

---

## 九、临床/流行病学

### 临床试验
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **ClinicalTrials.gov** | 全球临床试验注册 | https://clinicaltrials.gov |
| **CDISC** | 临床数据交换标准 | https://www.cdisc.org |
| **PHUSE/CDISC Pilot** | CDISC ADaM 测试数据集 | https://github.com/phuse-org/phuse-scripts |
| **Project Data Sphere** | 癌症临床试验数据共享 | https://www.projectdatasphere.org |
| **Vivli** | 临床研究数据共享平台 | https://vivli.org |

### 公共卫生与流行病学
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **NHANES** (CDC) | 美国国家健康与营养调查 | https://wwwn.cdc.gov/nchs/nhanes |
| **BRFSS** (CDC) | 行为风险因素监测 | https://www.cdc.gov/brfss |
| **SEER** (NCI) | 美国癌症统计 | https://seer.cancer.gov |
| **UK Biobank** | 50 万人大规模前瞻性队列 | https://www.ukbiobank.ac.uk |
| **Framingham Heart Study** | 经典心血管队列 | https://www.framinghamheartstudy.org |
| **WHO GHO** | 全球健康观察站 | https://www.who.int/data/gho |
| **GBD** | 全球疾病负担研究 | https://www.healthdata.org/gbd |
| **MIMIC-III** (PhysioNet) | 重症监护去标识化 EHR 数据 | https://physionet.org/content/mimiciii/1.4 |
| **MIMIC-IV** (PhysioNet) | MIMIC 第四版 | https://physionet.org/content/mimiciv/2.2 |

### 药物安全
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **FDA FAERS** | FDA 不良事件报告系统 | https://open.fda.gov/data/faers |
| **SIDER** | 药物副作用数据库 | http://sideeffects.embl.de |
| **DrugBank** | 药物-靶点综合数据库 | https://go.drugbank.com |

---

## 十、通路与互作

### 通路数据库
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **KEGG** | 通路、化合物、药物综合 | https://www.genome.jp/kegg |
| **Reactome** | 人工审核生物通路 | https://reactome.org |
| **WikiPathways** | 社区维护通路 | https://www.wikipathways.org |
| **BioCyc / MetaCyc** | 代谢通路数据库 | https://metacyc.org |
| **Pathway Commons** | 通路数据聚合 | https://www.pathwaycommons.org |

### 蛋白互作 (PPI)
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **STRING** | 已知与预测蛋白互作 | https://string-db.org |
| **BioGRID** | 实验验证蛋白/遗传互作 | https://thebiogrid.org |
| **IntAct** (EBI) | 分子互作数据库 | https://www.ebi.ac.uk/intact |
| **STITCH** | 化学-蛋白互作网络 | http://stitch.embl.de |
| **HIPPIE** | 人类蛋白互作集成 | http://cbdm-01.zdv.uni-mainz.de/~mschaefer/hippie |

### 基因本体与功能
| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Gene Ontology (GO)** | 标准化基因功能注释 | https://geneontology.org |
| **MSigDB** | 分子标签数据库 (GSEA) | https://www.gsea-msigdb.org |
| **Enrichr** | 基因集富集分析 | https://maayanlab.cloud/Enrichr |

---

## 十一、蛋白结构与功能

| 数据库 | 描述 | 网址 |
|--------|------|------|
| **PDB** (wwPDB) | 三维大分子结构 | https://www.rcsb.org |
| **AlphaFold DB** (EBI/DeepMind) | AI 预测蛋白结构 (2亿+ 结构) | https://alphafold.ebi.ac.uk |
| **SCOP** | 蛋白结构分类 | https://scop.mrc-lmb.cam.ac.uk |
| **CATH** | 蛋白结构域分类 | https://www.cathdb.info |
| **InterPro** (EBI) | 蛋白家族/结构域/功能位点 | https://www.ebi.ac.uk/interpro |
| **Pfam** | 蛋白家族数据库 | https://www.ebi.ac.uk/interpro (已合并入 InterPro) |

---

## 十二、变异与疾病

| 数据库 | 描述 | 网址 |
|--------|------|------|
| **ClinVar** (NCBI) | 临床意义变异 | https://www.ncbi.nlm.nih.gov/clinvar |
| **dbGaP** (NCBI) | 基因型与表型数据库 | https://www.ncbi.nlm.nih.gov/gap |
| **EGA** (EBI) | 欧洲基因组-表型存档 (受控访问) | https://ega-archive.org |
| **OMIM** | 在线人类孟德尔遗传 | https://www.omim.org |
| **Orphanet** | 罕见病与孤儿药 | https://www.orpha.net |
| **DisGeNET** | 基因-疾病关联 | https://www.disgenet.org |
| **DECIPHER** | 基因组变异临床解读 | https://www.deciphergenomics.org |
| **PharmGKB** | 药物基因组学知识库 | https://www.pharmgkb.org |

---

## 十三、单细胞组学

| 数据库 | 描述 | 网址 |
|--------|------|------|
| **Human Cell Atlas** | 人类所有细胞参考图谱 | https://www.humancellatlas.org |
| **Single Cell Expression Atlas** (EBI) | 单细胞表达数据 | https://www.ebi.ac.uk/gxa/sc |
| **CZ CellxGene** | Chan Zuckerberg 单细胞浏览器 | https://cellxgene.cziscience.com |
| **Single Cell Portal** (Broad) | Broad 研究所 scRNA-seq | https://singlecell.broadinstitute.org/single_cell |
| **PanglaoDB** | 单细胞基因表达数据库 | https://panglaodb.se |
| **hECA** | 人类 ensemble 细胞图谱 | https://eca.xglab.ac.cn |
| **TISSUES** | 组织特异性基因/蛋白表达 | https://tissues.jensenlab.org |

---

## 十四、数据下载工具

| 工具 | 用途 | 安装/网址 |
|------|------|----------|
| **SRA Toolkit** | NCBI SRA 数据下载 | https://github.com/ncbi/sra-tools |
| **GEOquery** (R) | GEO 数据下载 | `BiocManager::install("GEOquery")` |
| **TCGAbiolinks** (R) | TCGA 数据下载 | `BiocManager::install("TCGAbiolinks")` |
| **GDC Data Transfer Tool** | TCGA/GDC 批量下载 | https://gdc.cancer.gov/access-data/gdc-data-transfer-tool |
| **mg-toolkit** | MGnify 数据批量下载 | https://github.com/EBI-Metagenomics/emg-toolkit |
| **RNHANES** (R) | NHANES 数据下载分析 | `install.packages("RNHANES")` |
| **pysradb** (Python) | SRA/GEO 元数据查询 | `pip install pysradb` |
| **ffq** (Python) | 从 GEO/SRA 获取 FASTQ URL | `pip install ffq` |

---

## 更新日志

- **2025-06-25**: 初始版本，覆盖 14 大类 100+ 数据库，含完整 URL 和访问方式
