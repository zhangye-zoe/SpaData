# SpaData

**Spatial Multi-omics × Histopathology Data Catalog | 空间多组学与数字病理数据目录**

A living catalog of public spatial molecular measurements paired with histological images, designed for reproducible cell-, tissue- and whole-slide analysis.

持续维护的公开空间分子测量与病理图像配对数据目录，服务于细胞、组织及全切片层级的可复现研究。

## Documentation | 文档

- [Data resources / 数据资源](docs/resources.md): curated datasets, portals and platform priorities.
- [Collection workflow / 收集流程](docs/collection.md): discovery, eligibility, registration, QC and storage.
- [Data standard / 数据标准](docs/standard.md): identifiers, metadata, coordinate systems and annotations.
- [Research roadmap / 研究路线](docs/roadmap.md): organ coverage, hierarchical segmentation and downstream tasks.
- [Catalog / 数据索引](catalog/README.md): machine-readable CSV templates and a starter resource registry.

## Scope | 范围

Human H&E images paired with spatial RNA, protein, metabolite or other molecular measurements are the primary focus. Normal and diseased tissues are both relevant. Same-section pairing, registration quality and molecular coverage are recorded independently; ROI and tissue microarray data are not treated as complete whole-slide supervision.

以人类 H&E 图像及配对的空间转录组、蛋白组、代谢组和其他分子测量为主，兼顾正常与疾病组织。分别记录切片关系、配准质量和分子检测覆盖范围；ROI 和组织芯片不视为完整 WSI 分子监督。

## Quick start | 快速开始

1. Discover a study or portal and register it in `catalog/resources.csv` or `catalog/studies.csv`. / 发现资源后先登记，不急于下载。
2. Screen samples and record original identifiers, section relationships and coverage. / 筛选样本，记录原始编号、切片关系与覆盖范围。
3. Register required assets and verify their integrity and spatial transforms. / 登记文件，验证完整性和空间变换。
4. Standardize and annotate with provenance; freeze versioned patient-level splits for experiments. / 标准化并记录标注来源，按患者冻结实验划分。

This repository stores metadata, documentation and lightweight manifests, not raw patient images or molecular data. External datasets retain their original licenses and access conditions. Candidate entries are not claims of verified or downloaded samples.

本仓库仅保存元数据、文档及轻量索引，不存放患者原始图像或分子数据。外部数据遵循原有许可和访问条件。候选资源不代表已经完成样本核验或下载。
