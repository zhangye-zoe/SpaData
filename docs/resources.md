# Data Resources | 数据资源

[Home / 首页](../README.md) · [Collection / 收集流程](collection.md) · [Standard / 数据标准](standard.md)

This is a discovery guide, not a verified sample inventory. A dataset may contain H&E images without precise registration, full-slide molecular coverage or public raw files. Verify these properties for each physical section before downloading in bulk.

本页用于发现候选资源，而不是已核验的样本清单。存在 H&E 不代表有细胞级配准、全切片分子覆盖或可公开下载的原始文件。批量下载前必须逐切片核实。

## 1. Curated datasets | 已整理的数据集

| Resource / 资源 | Modality / 组学 | Potential use / 潜在用途 | Screening notes / 筛选重点 |
| --- | --- | --- | --- |
| [HEST-1k](https://huggingface.co/datasets/MahmoodLab/hest) · [Code](https://github.com/mahmoodlab/HEST) | RNA | Cell and tissue modelling / 细胞及组织建模 | Xenium vs spot-based assays; original accession; coverage / 区分平台、原始编号及覆盖 |
| [STimage-1K4M](https://github.com/JiawenChenn/STimage-1K4M) | RNA | Large-scale tissue supervision / 大规模组织监督 | Spot-based data; overlaps with HEST; obtain original WSI / 检查重复及原始全切片 |
| [spora](https://spora.epfl.ch/docs/) | Protein | Cross-platform cellular phenotyping / 跨平台细胞表型 | H&E and mask availability differ by cohort / 各队列的 H&E 与掩膜可用性不同 |
| [Orion CRC](https://github.com/labsyspharm/orion-crc/blob/main/datarelease-README.md) | Protein | Same-section colorectal tissue analysis; clinical applications / 同切片结直肠组织分析及临床任务 | Check full-resolution H&E, registered multiplex channels, masks and outcome files / 核对全分辨率图像、配准、掩膜及结局 |
| [SAHA](https://saha-project.org/) | RNA, protein | Multi-organ reference atlas / 多器官参考图谱 | Check current access and TMA versus WSI; do not assume direct download / 核实访问权限及组织芯片与 WSI 的区别 |
| [PathoCellBench](https://papers.miccai.org/miccai-2025/0670-Paper4441.html) | Protein-derived labels / 蛋白推导标签 | External cellular validation / 外部细胞分类验证 | Check TMA/ROI scope, cell masks and redistribution terms / 核实覆盖范围、细胞掩膜及许可 |

**First pilot / 首个新平台试点:** Orion CRC is a useful candidate for moving from RNA supervision to spatial protein supervision at tissue scale. Test one or two sections before committing storage to the entire cohort. / 建议先选 1–2 张 Orion CRC 切片验证读取、配准和组织级标注，再扩大下载。

## 2. Discovery portals | 长期数据发现入口

| Portal / 入口 | Focus / 主要用途 |
| --- | --- |
| [10x Genomics Datasets](https://www.10xgenomics.com/datasets) | Xenium, Visium, Visium HD; original files and metadata / 原始数据和配准信息 |
| [Bruker Spatial Biology](https://brukerspatialbiology.com/products/cosmx-spatial-molecular-imager/ffpe-dataset/) | CosMx / GeoMx demonstration data / 示例数据 |
| [HTAN](https://data.humantumoratlas.org/) | Tumour atlases, multimodal cohorts and clinical metadata / 肿瘤图谱、多模态队列、临床信息 |
| [HuBMAP](https://portal.hubmapconsortium.org/) | Normal human multi-organ molecular atlases / 正常人体多器官图谱 |
| [Harvard Tissue Atlas](https://www.tissue-atlas.org/data-overview) | CyCIF, Orion and other tissue imaging studies / 多重成像及组织研究 |
| [HISSTA](https://kbds.re.kr/hissta/) | Human spatial transcriptomics discovery / 人体空间转录组检索 |
| [SODB](https://gene.ai.tencent.com/SpatialOmics/) | Spatial omics discovery / 空间组学检索 |
| [STOmicsDB](https://db.cngb.org/stomics/) | Spatial omics datasets and literature / 空间组学数据与文献 |
| [GEO](https://www.ncbi.nlm.nih.gov/geo/) · [ArrayExpress](https://www.ebi.ac.uk/biostudies/arrayexpress) | Primary molecular study accessions / 原始组学研究 |
| [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/) | Imaging datasets / 生物成像数据 |
| [METASPACE](https://metaspace2020.eu/) · [MetaboLights](https://www.ebi.ac.uk/metabolights/) | Spatial metabolomics and lipidomics discovery / 空间代谢及脂质组 |
| [Zenodo](https://zenodo.org/) · [Figshare](https://figshare.com/) | Study supplements and archived files / 论文补充数据与归档 |

## 3. Platform priorities | 平台优先级

The priorities below are proposed for histology-grounded cell/tissue research; they are not rankings of assay quality. Resolution, H&E availability and coverage vary by study.

以下优先级仅针对病理形态驱动的细胞及组织研究，并非平台质量排名。分辨率、H&E 和覆盖范围需逐研究核验。

| Modality | Platform | Priority / 优先级 | Research value and caveat / 价值及限制 |
| --- | --- | --- | --- |
| RNA | Xenium, CosMx, MERFISH/MERSCOPE | Core / 核心 | Molecule/cell-level phenotyping; confirm same-section H&E and molecule coordinates / 细胞表型，核实同切片 H&E 及分子坐标 |
| RNA | Visium HD, Stereo-seq | Core / 核心 | High-resolution bins and tissue domains; cell-level assignment requires validation / 高分辨率区域与组织域，单细胞归属需验证 |
| RNA | Visium, legacy ST | Expansion / 扩展 | Spot-level tissue composition and domains; not individual-cell labels / 组织组成及功能域，不直接提供单细胞标签 |
| Protein | Orion, CyCIF, CODEX/PhenoCycler | Core / 核心 | Cellular phenotypes and tissue architecture; verify registration and panels / 细胞表型和组织结构，核实配准及抗体面板 |
| Protein | IMC, MIBI | Expansion / 扩展 | Multiplex phenotyping; often ROI-limited / 多重表型，常受 ROI 限制 |
| RNA / Protein | GeoMx DSP | Expansion / 扩展 | Region-level measurements; not dense pixel/cell labels / 区域级测量，非密集像素或细胞标签 |
| Metabolite / Lipid | MALDI-MSI, DESI-MSI | Exploratory / 探索 | Metabolic domains; verify registration, spatial resolution and molecular identification / 代谢域，核查配准、分辨率及分子鉴定 |
| Epigenome | Spatial ATAC-seq and other spatial epigenomics | Exploratory / 探索 | Regulatory states; confirm actual histology and assay resolution / 调控状态，确认病理图像与检测分辨率 |

## 4. Literature search | 文献检索

Use PubMed, Google Scholar, bioRxiv, publisher supplementary materials and the portals above. Start with the following query patterns; combine with organ names and disease states.

使用 PubMed、Google Scholar、bioRxiv、期刊补充材料和以上资源。将下列检索式与器官和疾病名称组合：

- `"spatial transcriptomics" "H&E" "whole slide" [organ]`
- `Xenium OR CosMx OR MERFISH "same section" histology [organ]`
- `"multiplex immunofluorescence" "H&E" registered [organ]`
- `"imaging mass cytometry" histology registration [organ]`
- `"mass spectrometry imaging" histology paired [organ]`
- `"spatial multiomics" "tissue architecture" [organ]`

For each paper, inspect Data Availability, Methods, supplementary sample tables, data repositories and original assay outputs. Record the original DOI/accession and all aliases. An article being open access does not imply unrestricted data access.

每篇文章依次查看 Data Availability、Methods、补充样本表、原始数据库及检测输出。登记 DOI、accession 和所有别名；开放获取文章不意味着数据可自由访问。

## 5. Reference standards | 生物学参考资源

- [Human Reference Atlas / ASCT+B](https://humanatlas.io/asctb-tables): anatomical structures, cell types and biomarkers / 解剖结构、细胞类型和标志物。
- [Cell Ontology](https://obophenotype.github.io/cell-ontology/), [UBERON](https://obophenotype.github.io/uberon/), [MONDO](https://mondo.monarchinitiative.org/): harmonized cell, anatomy and disease terms / 统一细胞、解剖及疾病术语。
- [Human Cell Atlas](https://data.humancellatlas.org/): candidate single-cell expression references / 单细胞表达参考。
- [SpatialData](https://spatialdata.scverse.org/): multi-modal spatial representation and coordinate transformations / 多模态空间数据及坐标变换。

Reference atlases support annotation but are not automatically matched ground truth for a new tissue. Check tissue, species, disease, assay, donor and panel compatibility.

参考图谱可辅助标注，但并非新切片的直接真值，必须检查组织、物种、疾病、平台、供体及检测面板的匹配程度。

The initial registry is in [resources.csv](../catalog/resources.csv). Resource links are starting points; access, counts and individual sample compatibility must be rechecked. / 初始资源索引见 CSV；访问状态、数量和样本适用性需进一步核验。
