# Collection Workflow | 数据收集流程

[Home / 首页](../README.md) · [Resources / 数据资源](resources.md) · [Standard / 数据标准](standard.md)

## 1. Eligibility | 准入标准

Prefer human specimens with original H&E image files, spatial molecular coordinates and traceable public study identifiers. Both normal and pathological tissue are valuable. Retain non-H&E or unpaired samples as auxiliary references only, not paired supervision.

优先收集具备原始 H&E、空间分子坐标和可追溯公开研究编号的人体样本，兼顾正常与病变组织。无 H&E 或未配对数据可作为辅助参考，但不作为配对监督。

| Tier / 等级 | Relationship / 配对关系 | Use / 用途 |
| --- | --- | --- |
| A | Same physical section with validated cell correspondence / 同一物理切片且细胞对应经过验证 | Cell-level supervision / 细胞级监督 |
| B | Same section with registered spot, bin or ROI measurements / 同切片的 spot、bin 或 ROI 配准 | Tissue/domain supervision / 组织与功能域监督 |
| C | Serial sections with validated regional registration / 连续切片且区域配准经过验证 | Region-level supervision, not exact cell matches / 区域监督，不当作精确细胞对应 |
| D | Same donor/specimen with no validated spatial mapping / 同供体或标本但无可靠空间映射 | Clinical or biological references / 临床或生物学参考 |
| U | Unknown or not yet checked / 未确认 | Discovery only / 仅候选 |

Tier is independent of image extent and assay coverage. An A-tier ROI is not a full-slide sample. A low-error registration between serial sections does not establish individual cell identity.

配对等级独立于图像范围及分子覆盖。A级 ROI 不等于全切片；连续切片即使配准误差低，也不证明单细胞一一对应。

Record separately: image extent (WSI / TMA / ROI / patch), molecular footprint, physical units, panel, resolution, registration uncertainty, access and licensing. / 单独记录图像范围、检测覆盖、物理单位、面板、分辨率、配准不确定性和访问许可。

## 2. Lifecycle | 数据生命周期

| State / 状态 | Exit requirement / 完成条件 |
| --- | --- |
| discovered / 已发现 | Record resource link or DOI, provisional organ and platform / 记录资源及初步信息 |
| screened / 已筛选 | Review sample eligibility, H&E, assay files and access / 核实准入及访问 |
| indexed / 已建索引 | Create stable study, donor (if known), section, asset and pairing records / 创建稳定编号及索引 |
| downloaded / 已下载 | Required assets acquired; retain checksums and logs / 保存必需文件、校验值和日志 |
| verified / 已核验 | File integrity, spatial mapping and coverage validated for intended task / 验证完整性、配准和覆盖 |
| standardized / 已标准化 | Reproducible conversion and canonical coordinates / 可复现转换及统一坐标 |
| annotated / 已标注 | Labels, ontology and provenance recorded; uncertain labels flagged / 标签、本体和来源已记录 |
| ready / 可用于实验 | Task-specific QC and versioned data split frozen / 完成任务质控及冻结数据划分 |
| excluded / 已排除 | Record reason; retain metadata / 记录原因并保留元数据 |

Unknown information is not a negative finding. Use `unknown` rather than `false` for unverified yes/no fields. Use `not_applicable` when the field does not apply.

未核实的信息不等于否定结论。未知字段填 `unknown`，不适用字段填 `not_applicable`。

## 3. Screening checklist | 筛选清单

- [ ] Original paper, DOI/accession, sample identifiers and data version / 原始文章、编号及数据版本
- [ ] Public access or explicit application requirement; license and redistribution terms / 公开访问或申请要求、许可与再分发条件
- [ ] Actual H&E image (not merely a figure screenshot or DAPI/IF image) and acquisition resolution / 真实 H&E 文件及扫描分辨率
- [ ] Physical section relationship and coordinate transformations / 物理切片关系及坐标变换
- [ ] Raw molecules or spatial matrix, coordinates, gene/protein panel and masks / 分子或表达矩阵、坐标、检测面板及掩膜
- [ ] Molecular measurement footprint versus tissue footprint / 分子检测与实际组织覆盖
- [ ] Patient/donor identity, organ, disease, preparation and available clinical outcomes / 供体、器官、疾病、样本处理及临床结局
- [ ] Duplicate checks across aggregators and original datasets / 跨聚合库和原始数据查重

## 4. Download and QC | 下载与质量控制

Start with one or two representative samples per platform. Download metadata first, then only required assets, and retain original folder names. Use resumable downloads, record URL, version, bytes and checksum where available. Never modify original files in place.

每个平台先测试 1–2 个代表性样本。优先获取元数据，再下载必需文件并保留原始目录；支持断点续传，记录 URL、版本、大小及可用的校验值；不得直接修改原文件。

| QC domain / 质控范围 | Checks / 检查项 |
| --- | --- |
| Integrity / 完整性 | File opens; expected dimensions, matrix shape, feature and cell IDs; checksum / 文件可读、维度及编号一致 |
| Registration / 配准 | Overlay at multiple scales; matched landmarks; median and high-percentile error in µm; local failures / 多尺度叠加、地标、微米误差及局部失败 |
| Coverage / 覆盖 | Tissue mask, molecular footprint, intersection and covered fraction; ignore unmeasured regions / 组织掩膜、检测范围、交集及覆盖比例；忽略未测区域 |
| Molecular / 分子 | Platform-specific transcript/protein QC, panel, controls, missing channels and segmentation quality / 平台特异性分子质控、面板、对照及分割质量 |
| Biological / 生物学 | Marker consistency, tissue plausibility, uncertain subtypes and disease-specific differences / 标志物、组织合理性、不确定亚型与疾病差异 |
| Leakage / 泄漏 | Duplicate donor, specimen, serial sections and re-exported datasets; split by donor / 同供体、标本、连续切片及重复数据，按供体划分 |

Do not impose a universal registration error threshold across assays. Establish task-dependent tolerances, document the method and report spatially varying uncertainty. A cell-level task is more sensitive to local errors than coarse tissue classification.

不设置跨平台统一的配准误差阈值；应依据任务确定容许误差并记录局部不确定性。细胞级任务比粗粒度组织任务对配准误差更敏感。

## 5. Storage | 存储结构

Keep large assets outside Git. A suggested server layout:

大型文件保存在服务器而非 Git，推荐结构：

```text
SpaData-storage/
├── raw/                 # source/version/original paths
├── standardized/        # sample or paired-set ID
├── derived/             # task/version/sample ID
├── references/          # scRNA, markers, ontologies
├── manifests/           # private local paths and checksums
└── logs/                # download, conversion, QC
```

Raw files are immutable. Standardized outputs are reproducible. Derived outputs include model, code commit, parameters and parent asset IDs. Keep credentials, restricted donor-level data and absolute server paths out of the public repository.

原始数据不可修改；标准化文件可复现；衍生结果记录模型、代码版本、参数及上游文件编号。凭据、受限供体数据及私人服务器绝对路径不进入公开仓库。

## 6. Deduplication and experimental releases | 去重及实验版本

Match original accession, source sample ID, donor/specimen identity, section and file hashes. Aggregators are aliases, not new biological samples. A physical section can have several assays and export versions. Do not merge serial sections into a single section identifier.

依据原始 accession、样本号、供体/标本、切片及文件哈希去重。聚合数据的多个入口是别名，并非新增生物学样本；一个切片可有多个检测或导出版本，不将连续切片混为同一编号。

Freeze an experiment-specific manifest containing sample IDs, pairing IDs, labels and ontology versions, masks, QC decisions, code commit, and train/validation/test membership. Keep all sections from the same donor in one split when identity is known; otherwise flag uncertain identities and avoid unsupported independence claims.

冻结实验清单，记录样本和配对编号、标签及本体版本、掩膜、质控决策、代码版本和划分。同供体切片放入同一划分；供体未知时明确标记，不宣称未经证实的独立性。
