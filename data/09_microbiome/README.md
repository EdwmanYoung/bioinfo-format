# Microbiome Test Dataset — README

## 目录概览

本目录包含微生物组学测试数据集，涵盖 HMP (Human Microbiome Project) 16S rRNA OTU 表和 MGnify (EBI) 人类肠道基因组目录，来源于 NIH HMP 和 EBI MGnify 两个公共数据库。

**文件总数**: 12 | **总大小**: ~135 MB | **项目数**: 2

### 目录结构

```
09_microbiome/
├── README.md
├── hmp/                                (7 files — Human Microbiome Project)
└── mgnify_human_gut/                   (5 files — MGnify Human Gut v2.0.2)
```

---

## 一、按项目归类

### 项目 1: HMP — 人体微生物组计划
**文件夹**: `hmp/`  
**来源**: NIH HMP DACC | **根路径**: `https://www.hmpdacc.org/hmp/`

| 文件 | 大小 | 说明 |
|------|------|------|
| `hmp/hmp_otu_table_v13.txt.gz` | 5.6 MB | HMP Phase 1: 2,910 样本 × 43,140 OTU (QIIME 1.3.0) |
| `hmp/hmp_otu_table_v35.txt.gz` | 9.2 MB | HMP Phase 2 (iHMP): 4,788 样本 × 45,383 OTU |
| `hmp/hmp_v13_sample_map.txt` | 0.6 MB | V13 样本元数据: 4,069 行 × 14 列 (PSN, 身体部位, 临床变量) |
| `hmp/hmp_v35_sample_map.txt` | 1.0 MB | V35 样本元数据: 6,909 行 × 14 列 |
| `hmp/hmp_metadata.csv` | <0.01 MB | 样本基础元数据 |
| `hmp/hmp_variable_dictionary.csv` | 0.1 MB | 789 变量定义字典 (变量名, 数据类型, 允许值) |
| `hmp/hmp_variable_description.csv` | <0.01 MB | 变量描述 |

| 属性 | 值 |
|------|------|
| **物种** | Human (Homo sapiens) |
| **平台** | 16S rRNA V3-V5 区域, 454 测序 |
| **OTU 聚类** | 97% 相似度 (QIIME 1.3.0) |
| **V13 阶段** | HMP Phase 1: 2,910 样本, 18 身体部位 |
| **V35 阶段** | HMP Phase 2 (iHMP): 4,788 样本, 纵向设计 |
| **格式** | QIIME OTU 表 (行=OTU ID, 列=样本ID, 最后行为 taxonomy) |

---

### 项目 2: MGnify — 人类肠道基因组目录
**文件夹**: `mgnify_human_gut/`  
**来源**: EBI MGnify | **版本**: v2.0.2

| 文件 | 大小 | 说明 |
|------|------|------|
| `mgnify_human_gut/mgnify_human_gut_v2.0.2_genomes_metadata.tsv` | 109.8 MB | 289,232 基因组元数据 (24 门, 3,443 种, 101 国) |
| `mgnify_human_gut/mgnify_MGYG000000001.fna` | 3.1 MB | 物种代表基因组: 129 contigs, 3.22 Mbp, N50=47,870 bp |
| `mgnify_human_gut/mgnify_MGYG000000001.faa` | 1.0 MB | 3,182 蛋白序列 |
| `mgnify_human_gut/mgnify_MGYG000000001.gff` | 4.1 MB | 57,130 行 GFF3 (3,182 CDS + 63 ncRNA) |
| `mgnify_human_gut/mgnify_human_gut_v2.0.2_README.txt` | 0.01 MB | 官方版本说明 (含 QA 变更历史) |

| 属性 | 值 |
|------|------|
| **物种** | Human gut microbiome |
| **基因组总数** | 289,232 (MAG + isolate genomes) |
| **物种数** | 3,443 (GTDB r202 分类) |
| **示例基因组** | MGYG000000001: 3.22 Mbp, N50=47,870, 交叉验证 FNA/GFF/元数据一致 |
| **格式** | FASTA (DNA), FASTA (protein), GFF3, TSV |
| **下载** | `https://www.ebi.ac.uk/metagenomics/genome-catalogues/human-gut-v2-0` |

---

## 二、按来源汇总

| 来源 | 项目文件夹 | 文件数 | 大小 |
|------|----------|--------|------|
| NIH HMP | hmp | 7 | ~17 MB |
| EBI MGnify | mgnify_human_gut | 5 | ~118 MB |

## 三、格式分布

| 格式 | 文件数 | 所在项目 |
|------|--------|---------|
| QIIME OTU table (TSV, gz) | 2 | hmp |
| TSV 样本映射 | 2 | hmp |
| CSV 元数据/字典 | 3 | hmp |
| FASTA (DNA) | 1 | mgnify_human_gut |
| FASTA (protein) | 1 | mgnify_human_gut |
| GFF3 | 1 | mgnify_human_gut |
| TSV 基因组元数据 | 1 | mgnify_human_gut |
| TXT README | 1 | mgnify_human_gut |

## 四、研究设计类型

| 设计类型 | 数据集 |
|---------|--------|
| **人群微生物组横截面** | HMP V13 (2,910 样本, 18 身体部位) |
| **纵向微生物组** | HMP V35 (4,788 样本, iHMP 扩展) |
| **基因组目录** | MGnify 人类肠道 v2.0.2 (289,232 基因组, 3,443 种) |
| **参考基因组** | MGYG000000001 (单个物种代表基因组 + 注释) |

## 五、格式说明

| 格式 | 文件示例 | 说明 |
|------|---------|------|
| QIIME OTU 表 | `hmp/hmp_otu_table_v13.txt.gz` | 行=OTU ID, 列=样本ID, 末行=taxonomy, 值=OTU 计数 |
| HMP 样本映射 | `hmp/hmp_v13_sample_map.txt` | PSN (主样本号), 身体部位 (18 类), 亚部位, 访视, 性别 |
| MGnify FNA | `mgnify_human_gut/mgnify_MGYG000000001.fna` | 标准 FASTA: `>contig_id` + 序列行 |
| MGnify FAA | `mgnify_human_gut/mgnify_MGYG000000001.faa` | 蛋白 FASTA: `>gene_id` + 氨基酸序列 |
| MGnify GFF | `mgnify_human_gut/mgnify_MGYG000000001.gff` | GFF3: seqid, source, type, start, end, score, strand, phase, attributes |

## 六、用于下游分析

### 微生物组组成分析
- `hmp/hmp_otu_table_v13.txt.gz` — Alpha 多样性 (Shannon, Chao1), Beta 多样性 (Bray-Curtis, UniFrac), PCoA/NMDS
- `hmp/hmp_otu_table_v35.txt.gz` — 差异丰度分析 (DESeq2, ANCOM-BC), 纵向微生物组轨迹

### 身体部位比较
- `hmp/hmp_v13_sample_map.txt` — 18 个身体部位 (口腔, 皮肤, 肠道, 阴道) 群落比较
- `hmp/hmp_variable_dictionary.csv` — 789 个临床变量与微生物组关联分析

### 基因组分析
- `mgnify_human_gut/mgnify_human_gut_v2.0.2_genomes_metadata.tsv` — 人类肠道微生物基因组多样性 (24 门, 3,443 种)
- `mgnify_human_gut/mgnify_MGYG000000001.fna` — 基因组组装, 基因预测 (Prodigal), 功能注释
- `mgnify_human_gut/mgnify_MGYG000000001.faa` — 蛋白序列 BLAST/KO 功能注释
- `mgnify_human_gut/mgnify_MGYG000000001.gff` — 基因组结构分析, CDS/ncRNA 定位

### 元基因组学
- 基因组元数据 → 宏基因组物种丰度估计参考, Kraken2/Bracken 数据库构建

## 七、已知限制

- **HMP 16S**: V3-V5 区域 454 测序, 非全长 16S; OTU 聚于 97% 相似度 (QIIME 1.3.0)
- **V13 vs V35**: 样本 ID 体系不同 (PSN), 不可直接纵向连接
- **MGnify 基因组**: 仅含 1 个示例 (MGYG000000001), 完整目录含 289,232 基因组 + 4,744 物种代表
- **HMP 样本映射**: V13 含 2,817 唯一 PSN, 与 OTU 表 2,910 样本列之间有 ~93 列差异 (QC 过滤预期结果)
- **MGnify 质量**: 基因组通过 MAG 和 isolate genomes 获取, 质量参差不齐

## 八、数据来源参考

| 来源 | 根 URL | 项目文件夹 |
|------|--------|----------|
| [HMP DACC](https://www.hmpdacc.org) | `https://www.hmpdacc.org/hmp/` | hmp |
| [MGnify (EBI)](https://www.ebi.ac.uk/metagenomics) | `https://www.ebi.ac.uk/metagenomics/genome-catalogues/human-gut-v2-0` | mgnify_human_gut |

### 各项目完整下载链接

```
# HMP OTU 表与样本映射
https://www.hmpdacc.org/hmp/

# MGnify Human Gut v2.0.2
https://www.ebi.ac.uk/metagenomics/genome-catalogues/human-gut-v2-0
ftp://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/

# MGnify 基因组元数据
https://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/genomes-all_metadata.tsv

# MGnify 物种代表基因组 (示例)
https://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/species_catalogue/MGYG000000001/
```

## 九、下载代码 (Download Commands)

以下命令可从原始来源下载所有微生物组学数据文件。

### HMP (Human Microbiome Project)

```bash
mkdir -p hmp

# HMP OTU 表 (16S V13 区域)
curl -L -o "hmp/HMPv13_OTU_table.txt" \
  "https://www.hmpdacc.org/HMP/HMQCP/otu_table_psn_v13.txt.gz"
# gunzip hmp/HMPv13_OTU_table.txt.gz

# HMP OTU 表 (16S V35 区域)
curl -L -o "hmp/HMPv35_OTU_table.txt" \
  "https://www.hmpdacc.org/HMP/HMQCP/otu_table_psn_v35.txt.gz"
# gunzip hmp/HMPv35_OTU_table.txt.gz

# HMP 样本映射 (V13)
curl -L -o "hmp/HMPv13_metadata.tsv" \
  "https://www.hmpdacc.org/HMP/HMQCP/v13_map_uniquebyPSN.txt"

# HMP 样本映射 (V35)
curl -L -o "hmp/HMPv35_metadata.tsv" \
  "https://www.hmpdacc.org/HMP/HMQCP/v35_map_uniquebyPSN.txt"

# HMP 变量字典
curl -L -o "hmp/HMP_variable_dictionary.csv" \
  "https://www.hmpdacc.org/sites/default/files/2020-11/SOP_LIMS_Specimen%20Collection_02292020.pdf"
# 注意: 变量字典需从 HMP 文档页面手动提取
```

### MGnify Human Gut v2.0.2 (EBI)

```bash
mkdir -p mgnify_human_gut

# MGnify 基因组元数据
curl -L -o "mgnify_human_gut/genomes-all_metadata.tsv" \
  "https://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/genomes-all_metadata.tsv"

# MGnify 物种代表基因组 (示例: MGYG000000001)
curl -L -o "mgnify_human_gut/MGYG000000001.tar.gz" \
  "ftp://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/species_catalogue/MGYG000000001/MGYG000000001.tar.gz"

# 解压得到: MGYG000000001.fna (MAG), MGYG000000001.faa (蛋白质), MGYG000000001.gff3 (注释)

# 完整目录 (289,232 基因组):
# ftp://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/human-gut/v2.0.2/
# 物种代表列表: species_reps.tsv, genome_catalogue.csv
```

## 十、更新日志

- **2025-06-25**: 数据文件按来源归入 2 个项目文件夹 (hmp, mgnify_human_gut)
- **首次创建**: 下载 12 个微生物组学测试文件
