# Data Standard | 数据标准

[Home / 首页](../README.md) · [Catalog / 索引模板](../catalog/README.md)

## 1. Entities and identifiers | 实体及编号

```text
Study ──< Patient/Donor ──< Physical section ──< Asset
                                  │                │
                                  └──< Annotation  └── Pairing ── another asset
```

A study is a biological cohort or published investigation, a sample is a physical tissue section, and an asset is a file or logical data object. A pair links an image asset to a molecular asset; a serial-section pair may link assets from different samples. One assay can have multiple files sharing an assay ID. Do not encode mutable disease labels or platform names into the stable internal ID.

Study 表示研究或队列，Sample 表示物理组织切片，Asset 表示文件或逻辑数据对象。Pairing 连接图像与分子数据，连续切片配对可跨 Sample。同一检测的多个文件共享 assay ID。稳定编号不编码可能变化的疾病标签或平台名称。

| Entity / 实体 | Example ID (illustrative only) / 示例 |
| --- | --- |
| Resource | RES000001 |
| Study | STD000001 |
| Patient/donor | DON000001 |
| Section/sample | SMP000001 |
| Assay | ASY000001 |
| Asset | AST000001 |
| Pair | PAIR000001 |
| Annotation | ANN000001 |

Examples are fictional identifiers, not actual sample entries. / 示例编号不代表真实样本。

## 2. Metadata design | 元数据设计

See [catalog documentation](../catalog/README.md) for the field dictionary and CSV templates. Key dimensions:

核心维度见索引说明及 CSV 模板：

- **Biology / 生物学:** species, anatomical site, tissue, disease, normal/tumour/adjacent/metastatic status, donor, specimen, FFPE/frozen preparation.
- **Imaging / 图像:** stain, physical section, image extent, pixel size (x/y), image dimensions, pyramid and coverage.
- **Assay / 检测:** modality, platform, assay identifier, panel, assay version, spatial unit, coordinate unit, raw/processed level.
- **Pairing / 配对:** section relationship, spatial resolution, transformation, landmarks, error, coverage and independent QC.
- **Provenance / 可追溯性:** DOI, accession, original identifiers, original URLs, release, license, checksum, code and annotation versions.

## 3. File representations | 文件表示

| Data / 数据 | Recommended representation / 建议格式 |
| --- | --- |
| H&E WSI | Original SVS/NDPI/TIFF plus optional pyramidal OME-TIFF or OME-Zarr / 保留原始格式，可选标准化 |
| Multiplex images / 多通道图像 | OME-TIFF or OME-Zarr with channel metadata / 含通道元数据 |
| Cell/spot expression / 表达矩阵 | AnnData (H5AD), sparse counts and feature metadata / 稀疏计数与特征元数据 |
| Molecule coordinates / 分子坐标 | Parquet, explicit x/y/units and gene IDs / 明确坐标单位及基因编号 |
| Cell and tissue boundaries / 细胞与组织轮廓 | GeoParquet with declared pixel/physical coordinate system / 声明坐标系 |
| Dense masks / 密集掩膜 | Zarr with integer instance/semantic IDs and ignore mask / 实例、语义编号及忽略掩膜 |
| Registration / 配准 | JSON or SpatialData transform objects; displacement field if required / 必要时保存位移场 |
| Integrated object / 统一对象 | SpatialData Zarr, optionally referencing separately stored original WSI / 可保留独立原始 WSI |

Use [SpatialData](https://spatialdata.scverse.org/) as a candidate interoperable representation (images, labels, points, shapes, tables and transformations), not a requirement to duplicate every large image. Confirm library support and conversion fidelity for each format.

建议以 SpatialData 作为可互操作的表示方式，统一图像、掩膜、点、轮廓、表格及变换，但不要求复制所有大型图像；逐格式核实支持及转换保真度。

## 4. Coordinate conventions | 坐标约定

Use a named canonical physical coordinate system in micrometres for each paired set. Preserve original coordinates, image level, origin, orientation, axis order, per-axis pixel size and transform direction. Store forward transformations and inverse mappings when valid. For nonrigid transforms, save field grid, units, direction and valid region. Never silently assume pixel coordinates are physical coordinates or swap x/y with row/column.

每个配对组定义以微米为单位的规范坐标系。保留原始坐标、图像层级、原点、方向、轴顺序、各轴像素尺寸及变换方向。保存正向变换和有效逆变换；非刚性变换记录位移场网格、单位、方向及有效区域。严禁默认像素等于微米或混用 x/y 与行列坐标。

Coverage fraction is area(tissue ∩ valid molecular footprint) / area(tissue within the declared image extent); report the denominator and method. A fraction measured within a TMA core or ROI is not a whole-slide coverage fraction.

覆盖比例为声明图像范围内组织与有效分子检测区域的交集面积除以组织面积。记录分母和计算方法；TMA 或 ROI 内覆盖率不等于 WSI 覆盖率。

## 5. Annotation axes | 标注维度

Maintain four linked but distinct annotation axes instead of forcing every biological concept into a single hierarchy.

维护四个相互关联但彼此独立的标注维度，不把所有生物学概念强行放入一棵树。

| Axis / 维度 | Example / 示例 | Standard / 参考 |
| --- | --- | --- |
| Anatomy / 解剖 | Kidney → cortex → glomerulus / 肾脏→皮质→肾小球 | UBERON, ASCT+B |
| Cell identity / 细胞身份 | Epithelial → podocyte / 上皮谱系→足细胞 | Cell Ontology (CL), ASCT+B |
| Pathology / 病理状态 | Fibrosis, tumour, inflammation / 纤维化、肿瘤、炎症 | MONDO, OncoTree where appropriate / 适用时 |
| Molecular phenotype / 分子表型 | Hypoxia, proliferation, immune activation / 缺氧、增殖、免疫激活 | GO, explicit marker/pathway definition / 明确标志物和通路 |

Reference: [ASCT+B](https://humanatlas.io/asctb-tables), [CL](https://obophenotype.github.io/cell-ontology/), [UBERON](https://obophenotype.github.io/uberon/), [MONDO](https://mondo.monarchinitiative.org/), [OncoTree](https://oncotree.mskcc.org/), [HGNC](https://www.genenames.org/), [Ensembl](https://www.ensembl.org/), [UniProt](https://www.uniprot.org/), [GO](https://geneontology.org/).

Represent relations such as `is_a`, `part_of`, `located_in`, and `expresses_marker` explicitly. A functional domain may cross multiple anatomical regions; cell, structure and tissue masks may overlap across layers. Do not collapse these into mutually exclusive classes.

显式记录类别继承、组成、位置及标志物关系。功能域可跨越多个解剖区域；不同层级的细胞、结构和组织掩膜可重叠，不强行映射为互斥类别。

## 6. Annotation evidence and uncertainty | 标注证据与不确定性

Record annotation scope (cell, structure, tissue, functional domain, slide), method (expert, molecularly inferred, model prediction, combined), supporting panel/reference, class ID, version, confidence definition, annotator or model version, input assets, and spatial validity. Distinguish cell nucleus masks from whole-cell masks.

记录标注范围、方式（专家、分子推导、模型预测、联合）、参考面板、类别编号、版本、置信度定义、标注者或模型版本、输入文件及有效空间范围。区分细胞核和完整细胞掩膜。

Molecular measurements are evidence, not automatically ground truth. Transcript contamination, segmentation errors, missing panel genes and alignment errors can propagate into labels. Separate original labels from refined labels, reserve independent evaluation references where possible, and leave unmeasured or ambiguous regions ignored rather than marking them negative.

分子测量是证据而非自动真值；转录本污染、分割误差、面板缺失和配准误差都可能传播至标签。保留原始与纠正后标签，尽量使用独立评估参考，将未测量或不明确区域标为忽略而非负例。
