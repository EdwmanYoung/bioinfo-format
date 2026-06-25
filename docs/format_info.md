# 生物信息学与生物统计 — 格式规范权威来源参考

生信组学格式规范最权威、最完善的来源，建议按以下优先级查阅。

---

## 一、核心权威标准库（强烈推荐）

### 1. hts-specs（SAM / BAM / CRAM / VCF / BCF / tabix）
- **网址**: https://samtools.github.io/hts-specs/
- **涵盖**: SAMv1, BAM, CRAMv3, VCFv4.3, BCFv2, tabix, CSI (Coordinate Sorted Index)
- **维护方**: Broad Institute, Wellcome Sanger Institute, 全球开源社区
- **特点**: 高通量测序核心格式的"宪法"级规范，所有主流软件 (samtools, bcftools, GATK, Picard, IGV) 均依此实现
- **关键文档**:
  - SAMv1: https://samtools.github.io/hts-specs/SAMv1.pdf — 11 个必填列、FLAG 位定义、CIGAR 操作
  - VCFv4.3: https://samtools.github.io/hts-specs/VCFv4.3.pdf — 8 固定列、INFO/FORMAT 标签
  - CRAMv3: https://samtools.github.io/hts-specs/CRAMv3.pdf — 参考压缩比对

### 2. UCSC Genome Browser 格式规范
- **网址**: https://genome.ucsc.edu/FAQ/FAQformat.html
- **涵盖**: BED (3-12列), bigBed, Wiggle, bigWig, bedGraph, GTF, GFF, MAF, PSL, chain, net
- **特点**: 基因组注释和可视化领域的"事实标准"，格式定义极为详细，含每列精确说明和示例
- **关键文档**:
  - BED: https://genome.ucsc.edu/FAQ/FAQformat.html#format1 — 0-based/half-open 坐标
  - bigWig: https://genome.ucsc.edu/goldenPath/help/bigWig.html
  - bedGraph: https://genome.ucsc.edu/goldenPath/help/bedgraph.html
  - narrowPeak: https://genome.ucsc.edu/FAQ/FAQformat.html#format12 — ENCODE BED6+4

### 3. ENCODE Project 数据标准
- **网址**: https://www.encodeproject.org/data-standards/
- **涵盖**: narrowPeak, broadPeak, bigBed, bigWig, IDR (Irreproducible Discovery Rate), ChIP-seq/ATAC-seq/DNase-seq 实验标准
- **特点**: 功能基因组学数据生成和处理的完整标准体系
- **关键文档**:
  - ChIP-seq 标准: https://www.encodeproject.org/chip-seq/
  - ATAC-seq 标准: https://www.encodeproject.org/atac-seq/
  - 峰格式 (narrowPeak/broadPeak): 10 列 BED6+4, UCSC 定义

### 4. NCBI / EMBL-EBI / DDBJ（INSDC 三方联盟）
- **INSDC**: https://www.insdc.org
- **NCBI**: https://www.ncbi.nlm.nih.gov
- **EBI-ENA**: https://www.ebi.ac.uk/ena
- **DDBJ**: https://www.ddbj.nig.ac.jp
- **涵盖**: SRA, FASTQ, GenBank flat file, RefSeq, GEO SOFT/MINiML, BioProject, BioSample
- **特点**: 全球三大核酸数据库联合维护，是数据提交和存储的"官方标准"

### 5. GFF/GTF 规范
- **GFF3** (Generic Feature Format v3): http://gmod.org/wiki/GFF3 — Sequence Ontology / GMOD 项目定义
- **GTF2** (Gene Transfer Format): 由 UCSC 和 Ensembl 共同维护
- **特点**: 基因注释的通用格式。GFF3 以 `ID=` / `Parent=` 建立层级；GTF2 以 `gene_id` / `transcript_id` 必填。两者均为 9 列 Tab 分隔，1-based 坐标，但 attributes 格式不同。
- **转换工具**: `gffread` (Cufflinks 套件), `AGAT` (Another GTF/GFF Analysis Toolkit)

### 6. Global Alliance for Genomics and Health (GA4GH)
- **网址**: https://www.ga4gh.org
- **涵盖**: htsget (流式访问), refget (参考序列), Variant Representation (VRS), Phenopackets (表型)
- **特点**: 下一代基因组数据互操作标准

---

## 二、序列与比对格式标准

| 格式 | 扩展名 | 规范来源 | 坐标系统 | 关键规范 URL |
|------|--------|---------|---------|-------------|
| **FASTA** | `.fa`, `.fna`, `.faa` | NCBI / INSDC | N/A | https://www.ncbi.nlm.nih.gov/genbank/fastaformat |
| **FASTQ** | `.fq`, `.fastq` | Wellcome Sanger / Illumina | N/A | https://samtools.github.io/hts-specs/ (quality encoding) |
| **SAM** | `.sam` | hts-specs | 1-based | https://samtools.github.io/hts-specs/SAMv1.pdf |
| **BAM** | `.bam` | hts-specs | 1-based | https://samtools.github.io/hts-specs/SAMv1.pdf |
| **CRAM** | `.cram` | hts-specs / ENA | 1-based | https://samtools.github.io/hts-specs/CRAMv3.pdf |
| **PAF** | `.paf` | minimap2 (社区) | 0-based | https://github.com/lh3/miniasm/blob/master/PAF.md |

---

## 三、基因组区间与注释格式标准

| 格式 | 扩展名 | 规范来源 | 坐标系统 | 关键规范 URL |
|------|--------|---------|---------|-------------|
| **BED** | `.bed` | UCSC | **0-based [)** | https://genome.ucsc.edu/FAQ/FAQformat.html#format1 |
| **narrowPeak** | `.narrowPeak` | UCSC / ENCODE | **0-based [)** | https://genome.ucsc.edu/FAQ/FAQformat.html#format12 |
| **broadPeak** | `.broadPeak` | UCSC / ENCODE | **0-based [)** | https://genome.ucsc.edu/FAQ/FAQformat.html#format13 |
| **GFF3** | `.gff3` | GMOD / Sequence Ontology | **1-based []** | http://gmod.org/wiki/GFF3 |
| **GTF** | `.gtf` | UCSC / Ensembl | **1-based []** | https://genome.ucsc.edu/FAQ/FAQformat.html#format4 |
| **bedGraph** | `.bedGraph` | UCSC | **0-based [)** | https://genome.ucsc.edu/goldenPath/help/bedgraph.html |
| **bigWig** | `.bw` | UCSC | **1-based** | https://genome.ucsc.edu/goldenPath/help/bigWig.html |
| **bigBed** | `.bb` | UCSC | **0-based [)** | https://genome.ucsc.edu/goldenPath/help/bigBed.html |
| **WIG** | `.wig` | UCSC | **1-based** | https://genome.ucsc.edu/goldenPath/help/wiggle.html |

---

## 四、变异检测格式标准

| 格式 | 扩展名 | 规范来源 | 坐标系统 | 关键规范 URL |
|------|--------|---------|---------|-------------|
| **VCF v4.3** | `.vcf`, `.vcf.gz` | hts-specs | **1-based** | https://samtools.github.io/hts-specs/VCFv4.3.pdf |
| **BCF v2** | `.bcf` | hts-specs | **1-based** | https://samtools.github.io/hts-specs/BCFv2.pdf |
| **PLINK bed/bim/fam** | `.bed`, `.bim`, `.fam` | PLINK (Harvard/Chris Chang) | 1-based (bim) | https://www.cog-genomics.org/plink/1.9/formats |
| **PLINK ped/map** | `.ped`, `.map` | PLINK | 1-based (map) | https://www.cog-genomics.org/plink/1.9/formats |
| **Variant Representation (VRS)** | JSON | GA4GH | — | https://vrs.ga4gh.org |

---

## 五、组学专用标准

### 转录组学 (Transcriptomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **GEO SOFT / MINiML** | NCBI | https://www.ncbi.nlm.nih.gov/geo/info/soft.html |
| **GEO Series Matrix** | NCBI | https://www.ncbi.nlm.nih.gov/geo/info/geo_serial_matrix.html |
| **GCT v1.2** | Broad Institute (GTEx) | https://software.broadinstitute.org/software/igv/GCT |
| **ENCODE RNA-seq 标准** | ENCODE | https://www.encodeproject.org/rna-seq/ |
| **GENCODE 注释** | Ensembl / Sanger | https://www.gencodegenes.org |
| **refFlat** | UCSC | https://genome.ucsc.edu/FAQ/FAQformat.html#format9 |
| **Expression Atlas** | EMBL-EBI | https://www.ebi.ac.uk/gxa |

### 表观遗传学 (Epigenomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **ENCODE ChIP-seq** | ENCODE | https://www.encodeproject.org/chip-seq/ |
| **ENCODE ATAC-seq** | ENCODE | https://www.encodeproject.org/atac-seq/ |
| **ENCODE DNA Methylation** | ENCODE | https://www.encodeproject.org/dna-methylation/ |
| **Roadmap Epigenomics** | NIH | https://www.ncbi.nlm.nih.gov/geo/roadmap/epigenomics |
| **IDAT (Illumina 甲基化芯片)** | Illumina | https://support.illumina.com/array/array_kits/infinium-methylationepic-beadchip-kit.html |
| **IHEC 数据标准** | IHEC | https://ihec-epigenomes.org |

### 蛋白组学 (Proteomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **HUPO-PSI mzML** | HUPO Proteomics Standards Initiative | https://www.psidev.info/mzML |
| **HUPO-PSI mzIdentML** | HUPO-PSI | https://www.psidev.info/mzIdentML |
| **HUPO-PSI mzTab** | HUPO-PSI | https://www.psidev.info/mzTab |
| **ProteomeXchange** | Global Proteomics Consortium | http://www.proteomexchange.org |
| **PRIDE 提交标准** | EMBL-EBI | https://www.ebi.ac.uk/pride/markdownpage/pridefileformats |
| **MaxQuant proteinGroups** | MaxQuant (Cox Lab, MPI) | https://www.maxquant.org |
| **CPTAC 数据标准** | NCI CPTAC | https://proteomics.cancer.gov/data-portal |

### 代谢组学与脂质组学 (Metabolomics & Lipidomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **MetaboLights / ISA-Tab** | EMBL-EBI | https://www.ebi.ac.uk/metabolights |
| **HUPO-PSI mzML** | HUPO-PSI | https://www.psidev.info/mzML |
| **HUPO-PSI mzTab / mzTab-M** | HUPO-PSI | https://www.psidev.info/mzTab |
| **HUPO-PSI mzIdentML** | HUPO-PSI | https://www.psidev.info/mzIdentML |
| **Metabolomics Standards Initiative (MSI)** | Metabolomics Society | https://metabolomicssociety.org |
| **Metabolomics Workbench** | NIH | https://www.metabolomicsworkbench.org |
| **Metabolomics Standards Initiative (MSI)** | Metabolomics Society | https://metabolomicssociety.org |
| **LipidMaps** | UCSD / LIPID MAPS Consortium | https://www.lipidmaps.org |
| **HMDB** | Wishart Lab | https://hmdb.ca |

### 微生物组学与宏基因组学 (Microbiome & Metagenomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **BIOM Format** | Genomics Standards Consortium (GSC) | http://biom-format.org |
| **MIxS (Minimum Information about any (x) Sequence)** | GSC | https://gensc.org/mixs |
| **MIMMARKS/MIMS/MIMAG** | GSC | https://gensc.org/mixs |
| **QIIME 2 Artifact (QZA)** | QIIME 2 | https://qiime2.org |
| **Greengenes Taxonomy** | Greengenes Consortium | https://ftp.microbio.me/greengenes_release |
| **SILVA rRNA DB** | ARB-SILVA | https://www.arb-silva.de |
| **GTDB Taxonomy** | Australian Centre for Ecogenomics | https://gtdb.ecogenomic.org |
| **MGnify Genome Catalogues** | EMBL-EBI | https://www.ebi.ac.uk/metagenomics |

### 单细胞转录组学 (Single-cell Transcriptomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **Human Cell Atlas (HCA)** | HCA Consortium | https://www.humancellatlas.org |
| **10x Genomics Cell Ranger (MEX/MTX)** | 10x Genomics | https://support.10xgenomics.com |
| **10x HDF5 (.h5)** | 10x Genomics | https://support.10xgenomics.com |
| **h5ad (AnnData)** | scverse (scanpy) | https://anndata.readthedocs.io |
| **Loom (.loom)** | Linnarsson Lab | http://loompy.org |
| **Seurat Object (RDS)** | Satija Lab | https://satijalab.org/seurat |
| **SingleCellExperiment (RDS)** | Bioconductor | https://bioconductor.org/packages/SingleCellExperiment |
| **Single Cell Expression Atlas** | EMBL-EBI | https://www.ebi.ac.uk/gxa/sc |
| **CZ CellxGene (h5ad)** | Chan Zuckerberg | https://cellxgene.cziscience.com |
| **scVI / scvi-tools** | scverse | https://scvi-tools.org |

**核心文件格式**:

| 格式 | 扩展名 | 说明 | 详见 |
|------|--------|------|------|
| Cell Ranger MEX | `.mtx.gz` + `barcodes.tsv.gz` + `features.tsv.gz` | 10x 标准三元组输出 | `formats/10_single_cell_spatial_formats.md` |
| h5ad (AnnData) | `.h5ad` | Python scanpy 核心格式, 细胞×基因 | `formats/10_single_cell_spatial_formats.md` |
| Seurat Object | `.rds` | R Seurat 对象序列化 | `formats/10_single_cell_spatial_formats.md` |
| SingleCellExperiment | `.rds` | Bioconductor 标准容器 | `formats/10_single_cell_spatial_formats.md` |
| Loom | `.loom` | HDF5 后端, 大规模分块读取 | `formats/10_single_cell_spatial_formats.md` |
| 10x HDF5 | `.h5` | 10x 合并 HDF5 格式 | `formats/10_single_cell_spatial_formats.md` |
| 单细胞计数 CSV/TSV | `.csv`, `.tsv` | 基因×细胞 密集矩阵 | `formats/10_single_cell_spatial_formats.md` |

### 空间转录组学 (Spatial Transcriptomics)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **10x Visium** | 10x Genomics | https://support.10xgenomics.com/spatial-gene-expression |
| **Xenium (10x)** | 10x Genomics | https://www.10xgenomics.com/platforms/xenium |
| **CosMx (NanoString)** | NanoString/Bruker | https://nanostring.com/products/cosmx-spatial-molecular-imager |
| **MERFISH (Vizgen)** | Vizgen | https://vizgen.com/technology |
| **SpatialExperiment (R)** | Bioconductor | https://bioconductor.org/packages/SpatialExperiment |
| **SpatialData (Python)** | scverse | https://spatialdata.scverse.org |
| **squidpy** | scverse | https://squidpy.readthedocs.io |
| **Giotto (R/Python)** | GiottoSuite | https://giottosuite.readthedocs.io |
| **SpatialDB** | SpatialDB Consortium | https://www.spatialomics.org/SpatialDB |

**核心文件格式**:

| 格式 | 扩展名 | 说明 | 详见 |
|------|--------|------|------|
| Visium spatial/ | `tissue_positions_list.csv` + 图像 | 10x Visium 空间坐标+图像 | `formats/10_single_cell_spatial_formats.md` |
| Xenium Parquet | `.parquet` | 亚细胞分辨率转录本定位 | `formats/10_single_cell_spatial_formats.md` |
| SpatialExperiment | `.rds` | Bioconductor 空间数据标准类 | `formats/10_single_cell_spatial_formats.md` |
| SpatialData Zarr | `.zarr` | 多模态空间数据框架 | `formats/10_single_cell_spatial_formats.md` |
| h5ad (with spatial) | `.h5ad` | AnnData + `.obsm['spatial']` 坐标 | `formats/10_single_cell_spatial_formats.md` |

### 多组学整合 (Multi-Omics Integration)

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **MultiAssayExperiment** (R) | Bioconductor | https://bioconductor.org/packages/MultiAssayExperiment |
| **Muon (MuData)** (Python) | scverse | https://muon.readthedocs.io |
| **ISA-Tab / ISA-JSON** | ISA Commons | https://isa-tools.org |
| **OMOP Common Data Model** | OHDSI | https://ohdsi.org/omop |

### 通用数据交换与序列化格式

| 标准/规范 | 扩展名 | 维护方 | 网址 |
|-----------|--------|--------|------|
| **Python Pickle** | `.pkl`, `.pickle` | Python Software Foundation | https://docs.python.org/3/library/pickle.html |
| **R RDS/RDA** | `.rds`, `.rda`, `.RData` | R Project | https://stat.ethz.ch/R-manual/R-devel/library/base/html/readRDS.html |
| **HDF5** | `.h5`, `.hdf5` | The HDF Group | https://www.hdfgroup.org/solutions/hdf5 |
| **Apache Parquet** | `.parquet` | Apache Software Foundation | https://parquet.apache.org |
| **Apache Arrow/Feather** | `.feather`, `.arrow` | Apache Software Foundation | https://arrow.apache.org |
| **JSON** | `.json` | ECMA / IETF | https://www.json.org |
| **XLSX (Office Open XML)** | `.xlsx` | ECMA-376 / ISO 29500 | https://www.ecma-international.org/publications-and-standards/standards/ecma-376 |

---

## 六、临床与生物统计学标准

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **CDISC SDTM / ADaM** | Clinical Data Interchange Standards Consortium | https://www.cdisc.org |
| **CDISC SDTMIG** | CDISC | https://www.cdisc.org/standards/foundational/sdtmig |
| **CDISC ADaMIG** | CDISC | https://www.cdisc.org/standards/foundational/adam |
| **SAS XPORT (XPT)** | SAS Institute / FDA | https://support.sas.com |
| **MedDRA** | ICH / MSSO | https://www.meddra.org |
| **HL7 FHIR** | Health Level Seven | https://www.hl7.org/fhir |
| **DICOM** (医学影像) | NEMA | https://www.dicomstandard.org |
| **OMOP CDM** (观察性研究) | OHDSI | https://ohdsi.org/omop |
| **STROBE** (流行病学报告标准) | STROBE Initiative | https://www.strobe-statement.org |
| **CONSORT** (RCT 报告标准) | CONSORT Group | https://www.consort-statement.org |
| **TRIPOD** (预测模型报告标准) | TRIPOD Group | https://www.tripod-statement.org |
| **SEER Data Dictionary** | NCI SEER | https://seer.cancer.gov/data-software/documentation |
| **MIMIC Code Repository** | MIT/PhysioNet | https://physionet.org/content/mimiciii/1.4 |

---

## 七、生物信息学流程/工作流标准

| 标准/规范 | 维护方 | 网址 |
|-----------|--------|------|
| **CWL (Common Workflow Language)** | CWL Community | https://www.commonwl.org |
| **WDL (Workflow Description Language)** | Broad Institute / OpenWDL | https://openwdl.org |
| **Nextflow (nf-core)** | Seqera Labs / nf-core Community | https://nf-co.re |
| **Snakemake** | Köster Lab | https://snakemake.readthedocs.io |
| **Galaxy** | Galaxy Community | https://usegalaxy.org |
| **GA4GH WES (Workflow Execution Service)** | GA4GH | https://www.ga4gh.org |

---

## 八、FAIR 原则与数据管理

### GO-FAIR
- **网址**: https://www.go-fair.org/fair-principles/
- **四项核心原则**:
  - **F**indable (可发现): 富元数据、永久标识符 (DOI)、索引化
  - **A**ccessible (可访问): 开放协议、认证授权、元数据永存
  - **I**nteroperable (可互操作): 标准格式、受控词汇、本体论映射
  - **R**eusable (可重用): 明确许可、数据溯源、社区标准

### FAIRsharing
- **网址**: https://fairsharing.org/
- **作用**: 搜索和比对跨领域数据标准、数据库和政策的注册库

### 相关标准注册库
- **Identifiers.org**: https://identifiers.org — 生命科学永久标识符注册
- **BioPortal**: https://bioportal.bioontology.org — 本体论存储库
- **EDAM**: https://edamontology.org — 生物信息学操作/数据/格式本体

---

## 九、国内实用参考

| 平台 | 描述 | 网址 |
|------|------|------|
| **国家基因组科学数据中心 (NGDC)** | 中国基因组数据存储与格式标准 | https://ngdc.cncb.ac.cn |
| **国家生物信息中心 (CNCB)** | 国际标准中文解读与适配 | https://cncb.ac.cn |
| **GSA (Genome Sequence Archive)** | 中国版 SRA | https://ngdc.cncb.ac.cn/gsa |
| **GSA-Human** | 人类基因组数据受控访问 | https://ngdc.cncb.ac.cn/gsa-human |
| **MethBank** | 甲基化组数据标准 | https://ngdc.cncb.ac.cn/methbank |
| **Gene Expression Nebulas (GEN)** | 中国版 GEO | https://ngdc.cncb.ac.cn/gen |
| **国家微生物科学数据中心 (NMDC)** | 微生物组数据标准 | https://nmdc.cn |

---

## 十、格式验证工具速查

| 格式 | 验证工具 | 安装/网址 |
|------|---------|----------|
| **FASTQ** | FastQC, fastp | `conda install fastqc fastp` |
| **SAM/BAM** | samtools quickcheck, Picard ValidateSamFile | `conda install samtools picard` |
| **VCF** | bcftools +VCFValidator, GATK ValidateVariants | `conda install bcftools gatk4` |
| **BED** | bedtools, BEDOPS | `conda install bedtools bedops` |
| **GFF3** | AGAT (gff3_validate), GenomeTools | `conda install agat genometools-genometools` |
| **GTF** | gffread (--validate), AGAT | `conda install gffread` |
| **bigWig** | UCSC tools (bigWigInfo, bigWigValidate) | http://hgdownload.soe.ucsc.edu/admin/exe |
| **BIOM** | biom-format (biom validate-table) | `pip install biom-format` |
| **PLINK** | plink --check-sex, --mendel | https://www.cog-genomics.org/plink/2.0 |
| **CDISC** | Pinnacle 21 Community | https://www.pinnacle21.com/products/community |

---

## 十一、坐标系对照速查

> **坐标系不一致是生物信息学数据处理最常见的错误来源！**

| 格式 | 坐标系统 | 区间表示 | BED → 转换 |
|------|---------|---------|------------|
| **BED / bedGraph / narrowPeak** | **0-based** | `[start, end)` | 本体 |
| **SAM / BAM** | **1-based** | `[start, end]` | POS = BED_start + 1 |
| **VCF** | **1-based** | 单点 | POS = BED_start + 1 |
| **GFF3 / GTF** | **1-based** | `[start, end]` | start = BED_start + 1 |
| **Wiggle / bigWig** | **1-based** | 单点/区间 | start = BED_start + 1 |

**核心转换规则**:
- BED → GFF/GTF: `start_GFF = start_BED + 1`
- VCF → BED: `start_BED = POS_VCF - 1`
- GFF → BED: `start_BED = start_GFF - 1`

---

## 十二、本项目内部格式文档索引

本项目的详细格式定义文档 (含结构规范、示例、下游分析):

| 文档 | 涵盖 |
|------|------|
| `docs/formats/01_genomics_formats.md` | VCF, BED, FASTA, PLINK (bed/bim/fam, ped/map) |
| `docs/formats/02_epigenetics_formats.md` | Methylation Matrix, narrowPeak/broadPeak, bedGraph, bigWig, CpG Island BED, **ChromHMM BED4 (15态)**, GEO Series Matrix 交叉引用 |
| `docs/formats/03_transcriptomics_formats.md` | Raw Count Matrix, FPKM/RPKM/TPM, GEO Series Matrix, GCT v1.2, Sample Metadata |
| `docs/formats/04_proteomics_formats.md` | Protein Expression Matrix, MaxQuant proteinGroups, mzML, **Protein Atlas Annotation Table** |
| `docs/formats/05_metabolomics_formats.md` | Metabolite Peak Matrix, LC-MS Feature Table, MAF, **mzTab**, **XLSX 多 Sheet**, MSI Levels |
| `docs/formats/06_multiomics_formats.md` | Sample Mapping Table, Aligned Matrices, DIABLO/MOFA 工作流, **Python pickle (.pkl)**, **R .rda/.rds** |
| `docs/formats/07_clinical_stats_formats.md` | Survival Data, CDISC ADaM (ADSL/ADAE/ADLBC/ADTTE), Longitudinal Lab |
| `docs/formats/08_biostatistics_formats.md` | Epidemiological, Repeated Measures (Long/Wide), Case-Control, Survey |
| `docs/formats/09_microbiome_formats.md` | QIIME OTU Table, BIOM, Newick Tree, FASTA/FAA/GFF3 (MAG) |
| `docs/formats/10_single_cell_spatial_formats.md` | Cell Ranger MEX (mtx/barcodes/features), h5ad/AnnData, Seurat (rds), SingleCellExperiment, Loom, 10x HDF5, Visium spatial, Xenium Parquet, SpatialExperiment, SpatialData Zarr |
| `docs/bioinformatics_formats_complete.md` | **统一格式完整参考** — 36+ 种格式 + 坐标系速查 + 转换命令 |
| `docs/bioinformatics_databases.md` | **数据库完整参考** — 14 类 100+ 数据库 + URL |
| `docs/bioinformatics_omics_overview.md` | **组学知识总览** — 7 大组学 + 核心技术 + 分析流程 |
| `docs/format_info.md` | **本文件** — 格式规范权威来源 + 通用数据交换格式 + 验证工具 |

---

## 更新日志

- **2025-06-25**: 全面扩展至 12 大类 + 通用数据交换格式节，新增 mzTab/pickle/RDA/XLSX/ChromHMM/ProteinAtlas 格式，完善坐标系标注和内部文档索引
- **2025-06-25**: 新增单细胞转录组学与空间转录组学格式标准，扩展单细胞组学节为详细格式表格，新增空间转录组学独立节
- **首次创建**: 核心权威标准库 + 组学专用标准 + FAIR 原则 + 国内参考
