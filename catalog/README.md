# Catalog | 数据索引

[Home / 首页](../README.md) · [Data standard / 数据标准](../docs/standard.md)

UTF-8 CSV files use English machine-readable headers and stable identifiers. This initial release includes a starter resource list and header-only sample-level templates, not a populated biological dataset. Add verified records incrementally; do not manufacture missing sample, donor or assay IDs.

CSV 使用 UTF-8、英文机器可读字段及稳定编号。本版本提供初始资源索引和仅含表头的样本级模板，并非已经填充的生物学数据集。逐步增加核实后的记录，不编造缺失的样本、供体或检测编号。

## Tables | 表结构

| File / 文件 | One row / 每行含义 | Key / 主键 |
| --- | --- | --- |
| [resources.csv](resources.csv) | Discovery resource or portal / 数据发现资源 | resource_id |
| [studies.csv](studies.csv) | Study or cohort / 研究或队列 | study_id |
| [patients.csv](patients.csv) | Donor within resolved study context / 已明确归属的供体 | patient_id |
| [samples.csv](samples.csv) | Physical section / 物理切片 | sample_id |
| [assets.csv](assets.csv) | File or logical data object / 文件或逻辑对象 | asset_id |
| [pairings.csv](pairings.csv) | Image–molecular spatial relation / 图像与分子配对 | pair_id |
| [annotations.csv](annotations.csv) | Annotation set and evidence / 标注集及证据 | annotation_id |

Relationships: studies → patients → samples → assets; pairings reference two assets; annotations reference a sample and label asset, with an optional pairing and provenance assets. Patient IDs may remain unknown; no direct personal identifiers should be stored. Multiple discovery resources may reference a study; use semicolon-separated resource IDs for aliases, and preserve original sample accessions. If the same biological donor appears in multiple studies and can be reliably linked, document that relationship before splitting.

关系：研究→供体→切片→文件；配对关联两个文件；标注关联切片及标签文件，可引用配对与证据文件。供体未知时保留未知，不记录直接身份标识。一个研究可以来自多个发现资源，用分号分隔资源编号并保留原始 accession；跨研究同一供体若可可靠确认，划分数据前应明确关联。

## Field dictionary | 字段说明

### Resource and study | 资源与研究

| Fields / 字段 | Meaning / 含义 |
| --- | --- |
| resource_id, study_id | Stable internal keys / 稳定内部编号 |
| name, title, resource_type | Resource or study description / 资源或研究名称及类型 |
| resource_ids | Discovery resource IDs; semicolon-separated / 发现来源编号 |
| doi, accession, publication_year | Original paper and repository identifiers / 原始文章及数据库编号 |
| url, source_url, access_url | Discovery page, original source or download entry / 发现页面、原始来源或下载入口 |
| modality, platform, priority | Assay category, technique, collection priority / 组学、技术及收集优先级 |
| access_status, license | Public/request/restricted/unknown; explicit license identifier or URL / 访问条件及许可 |
| version, last_checked | Release or revision; ISO date of actual verification / 版本及真实核验日期 |
| status, notes | Lifecycle stage and caveats / 处理状态及备注 |

### Patient and physical section | 供体与物理切片

| Fields / 字段 | Meaning / 含义 |
| --- | --- |
| patient_id, original_patient_id | Internal donor ID and source pseudonym; do not expose restricted identifiers / 内部供体号及来源假名，不公开受限编号 |
| study_id, specimen_id, original_sample_id, sample_id | Study, original specimen, source section and internal section IDs / 研究、标本、原始切片及内部切片号 |
| species, organ, organ_ontology_id, tissue | Species, organ, ontology ID and tissue site / 物种、器官、本体号及组织部位 |
| disease, disease_ontology_id, disease_state | Diagnosis, ontology ID and normal/tumour/adjacent/etc. / 疾病及组织状态 |
| preparation, section_index | FFPE/frozen/other and serial section order when known / 样本处理及连续切片顺序 |
| has_he, has_cell_mask, has_cell_type, has_tissue_mask | true/false/unknown availability flags / 可用性标记 |
| has_clinical_data, clinical_data_url | Clinical metadata availability and lawful source / 临床信息及合规来源 |
| source_sample_url | Original section metadata / 原始切片元数据 |

### Asset | 文件或数据对象

| Fields / 字段 | Meaning / 含义 |
| --- | --- |
| asset_id, sample_id, assay_id | File, physical section and assay keys / 文件、切片及检测编号 |
| asset_type, modality, platform, panel_id | File role, omics, technique and measured panel / 文件角色、组学、技术及面板 |
| image_extent, stain | WSI/TMA/ROI/patch/unknown and stain / 图像范围及染色 |
| mpp_x, mpp_y, width_px, height_px | Physical pixel sizes in µm and level-0 dimensions / 每像素微米数及原始维度 |
| spatial_unit, coordinate_unit, coordinate_system | Molecule/cell/bin/spot/ROI/pixel, px/um etc., named system / 空间粒度、单位和坐标系 |
| data_level, format, source_url, relative_path | Raw/processed/derived, file format, original URL, relative storage path / 数据级别、格式、来源及相对路径 |
| size_bytes, checksum_sha256, version | File size, content hash and release / 大小、哈希及版本 |
| access_status, license, status | Access terms, license, lifecycle / 访问条件、许可及状态 |

### Pairing and annotation | 配对与标注

| Fields / 字段 | Meaning / 含义 |
| --- | --- |
| pair_id, image_asset_id, molecular_asset_id | Pair and linked assets / 配对及两端文件编号 |
| section_relationship, alignment_level, tier | Same/serial/unpaired/unknown; cell/bin/spot/ROI/region/unknown; A/B/C/D/U / 切片关系、粒度及准入等级 |
| transform_asset_id, target_coordinate_system | Transform record and destination coordinate system / 变换及目标坐标 |
| registration_method, alignment_error_um, error_statistic | Registration/QC method, error in µm, statistic (median/p95 etc.) / 配准及误差统计量 |
| footprint_asset_id, coverage_ratio, coverage_denominator | Valid assay footprint, fraction in [0,1] and denominator description / 有效检测区域、覆盖比例及分母 |
| qc_status, qc_notes | unknown/pass/fail/partial plus evidence / 质控结果及依据 |
| annotation_id, annotation_asset_id, sample_id, pair_id | Annotation and associated data / 标注及关联数据 |
| scope, annotation_method | Cell/structure/tissue/domain/slide and expert/molecular/model/combined / 标注层级及方法 |
| evidence_asset_ids, reference_url, ontology, ontology_version | Semicolon-separated evidence assets, reference and ontology / 证据文件及参考本体 |
| confidence_definition, version, creator, code_commit | Meaning of confidence, label version, model/annotator and reproducibility / 置信度定义、版本、创建方式及代码版本 |
| valid_mask_asset_id | Spatial validity mask; unmeasured regions excluded / 有效范围掩膜 |
| notes | Additional caveats / 补充说明 |

## Conventions | 填写约定

Use ISO dates (YYYY-MM-DD), decimal fractions (not percentages), integer bytes, SHA-256 when available and explicit units. Use `unknown` for unknown information and `not_applicable` for inapplicable fields; optional foreign keys may be blank when no linked entity exists. Do not use a made-up ID to represent missing data. Numeric fields may be blank if unmeasured; explain in notes. Keep IDs unique and immutable.

采用 ISO 日期、0–1 小数比例、整数字节数、可用的 SHA-256 及明确单位。未知信息填 unknown，不适用填 not_applicable；不存在关联实体时可选外键留空，不使用虚构编号。未测数值可留空并备注。编号唯一且保持不变。

The resource list is marked `discovered` because sample-level screening has not been completed. Update `last_checked` only after an actual verification. Resource-level candidate status is not a claim of public downloads.

资源列表初始为 discovered，因为尚未完成逐样本筛选。实际核验后才填写 last_checked。候选资源状态不代表已确认可公开下载。
