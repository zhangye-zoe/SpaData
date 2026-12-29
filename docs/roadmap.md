# Research Roadmap | 研究路线

[Home / 首页](../README.md) · [Resources / 数据资源](resources.md)

## 1. Multiscale pathology | 多尺度病理研究

Molecularly grounded multiscale pathology connects cell identity, anatomical structures, tissue architecture and functional spatial organization to biological and clinical tasks.

分子信息驱动的多尺度病理研究，将细胞身份、解剖结构、组织架构、空间功能组织与生物学及临床问题连接起来。

```text
Paired histology + spatial molecular measurements
                     |
       +-------------+-------------+
       |             |             |
      Cell        Structure       Tissue
       |             |             |
       +------ Whole-slide -------+
                     |
        Biological & clinical tasks
```

| Level / 层级 | Target / 目标 |
| --- | --- |
| Cell / 细胞 | Nuclei/cell instances, lineage, subtype, molecular state / 细胞核及细胞实例、谱系、亚型与分子状态 |
| Structure / 结构 | Glands, vessels, glomeruli, follicles and other instances / 腺体、血管、肾小球及滤泡等结构实例 |
| Tissue / 组织 | Epithelium, stroma, fat, muscle, tumour and other regions / 上皮、间质、脂肪、肌肉及肿瘤区域 |
| Functional domain / 功能域 | Immune niches, hypoxia, proliferation, metabolic domains / 免疫生态位、缺氧、增殖、代谢区域 |
| Slide / 全切片 | Hierarchical spatial organization and regional heterogeneity / 层级空间组织及区域异质性 |

## 2. Organ coverage | 器官扩展

Priority reflects proposed research value and anatomical diversity, not verified dataset availability. Maintain separate healthy, adjacent, inflammatory and neoplastic cohorts where possible.

优先级基于研究价值及结构多样性，不代表已确认的数据量。尽量分别维护正常、癌旁、炎症及肿瘤队列。

| Priority | Organ / 器官 | Structures / 组织结构 | Candidate applications / 潜在任务 |
| --- | --- | --- | --- |
| P0 | Breast / 乳腺 | Ducts, lobules, stroma, adipose / 导管、小叶、间质、脂肪 | IDC, DCIS, tumour subtypes / 浸润癌、原位癌、分型 |
| P0 | Colorectum / 结直肠 | Crypts, mucosa, glands, muscle / 隐窝、黏膜、腺体、肌层 | Adenocarcinoma, budding, IBD / 腺癌、肿瘤出芽、炎症 |
| P0 | Lung / 肺 | Alveoli, airways, vessels / 肺泡、气道、血管 | LUAD, LUSC, fibrosis / 肺腺癌、鳞癌及纤维化 |
| P1 | Kidney / 肾 | Glomeruli, tubules, interstitium / 肾小球、肾小管、间质 | Renal cancer, CKD / 肾癌、慢性肾病 |
| P1 | Liver / 肝 | Lobules, central veins, portal tracts / 肝小叶、中央静脉、门管区 | HCC, fibrosis, zonation / 肝癌、纤维化、代谢分区 |
| P1 | Skin / 皮肤 | Epidermis, dermis, follicles / 表皮、真皮、毛囊 | Melanoma, inflammatory disease / 黑色素瘤及炎症 |
| P1 | Prostate / 前列腺 | Glands, basal layers, stroma / 腺体、基底层、间质 | Gleason grading / Gleason 分级 |
| P1 | Pancreas / 胰腺 | Islets, acini, ducts / 胰岛、腺泡、导管 | PDAC, diabetes / 胰腺癌、糖尿病 |
| P2 | Stomach / 胃 | Gastric glands, mucosa, muscle / 胃腺、黏膜、肌层 | Gastric cancer, metaplasia / 胃癌、肠化生 |
| P2 | Lymph node / 淋巴结 | Follicles, germinal centres, T-cell zones / 滤泡、生发中心、T细胞区 | Lymphoma, metastasis / 淋巴瘤、转移 |
| P2 | Brain / 脑 | Cortex, white/grey matter / 皮层、白质、灰质 | Glioma, neurodegeneration / 胶质瘤、神经退行性疾病 |
| P2 | Bladder / 膀胱 | Urothelium, lamina propria, muscle / 尿路上皮、固有层、肌层 | Invasion depth / 浸润深度 |
| P2 | Ovary / 卵巢 | Follicles, stroma, vessels / 卵泡、间质、血管 | Ovarian cancer microenvironment / 卵巢癌微环境 |
| P3 | Heart / 心脏 | Myocardium, vessels, fibrosis / 心肌、血管、纤维组织 | Cardiomyopathy / 心肌病 |
| P3 | Small intestine / 小肠 | Villi, crypts, mucosa / 绒毛、隐窝、黏膜 | Inflammation, absorptive dysfunction / 炎症、吸收异常 |

## 3. Hierarchical panoptic segmentation | 层级全景分割

Conventional panoptic segmentation assigns nonoverlapping thing instances and stuff regions within one layer. A multiscale pathology task instead needs several linked layers: individual cells, anatomical instances, tissue regions and potentially overlapping molecular domains. Define each layer's valid mask, class ontology, instance IDs and cross-layer relations; do not assume one panoptic label map can express all biology.

传统全景分割在同一层级内对互斥的实例和区域进行标注。多尺度病理则需要细胞、解剖结构、组织区域及可能重叠的分子功能域。分别定义各层有效掩膜、类别本体、实例编号及层级关系，不假设单张全景标签图可以表达全部生物学信息。

| Supervision / 监督 | Appropriate targets / 适合目标 |
| --- | --- |
| Validated same-section molecular cells / 验证的同切片分子细胞 | Cell identity and local phenotype / 细胞身份及局部表型 |
| Registered spots or bins / 配准 spot 或 bin | Regional composition and function; weak tissue supervision / 区域组成与功能，弱组织监督 |
| Protein and transcript markers / 蛋白及转录标志物 | Evidence of biological states, not necessarily anatomical borders / 生物状态证据，不必然等于解剖边界 |
| Independent pathology annotations / 独立病理标注 | Anatomical and pathological boundaries / 解剖及病理边界 |

Suggested evaluation: PQ and instance-level F1 for structures/cells; Dice, mIoU and boundary metrics for tissue; agreement with independent molecular or expert annotations for domains; coverage-aware evaluation, cross-organ and cross-platform tests, and patient-level splits.

建议评价：结构与细胞使用 PQ 和实例 F1；组织使用 Dice、mIoU 及边界指标；功能域与独立分子或专家标注比较；按有效覆盖区域评估，并进行跨器官、跨平台及患者级划分。

## 4. Downstream applications | 下游任务

| Task / 任务 | Additional data required / 额外数据要求 |
| --- | --- |
| Spatial cell composition and neighbourhoods / 细胞组成及邻域 | Reliable cell positions, labels, coverage and donor replication / 可靠位置、标签、覆盖及多供体 |
| Tissue architecture and diagnostic grading / 组织结构及诊断分级 | Independent pathological regions and slide labels / 独立病理区域及切片标签 |
| Molecular phenotype inference / 分子表型推断 | Measured molecular targets and held-out assay validation / 实测分子及独立检测验证 |
| Tumour microenvironment and niches / 肿瘤微环境与生态位 | Cell and tissue annotations plus biological reference / 细胞组织标注及生物学参考 |
| Prognosis / 预后 | Patient-level outcome, follow-up, censoring and confounders / 结局、随访、删失及混杂因素 |
| Treatment response / 治疗响应 | Treatment metadata, response labels and independent cohorts / 治疗信息、响应标签及独立队列 |

Spatial association is not evidence of causal regulatory interaction. Clinical tasks require appropriate outcome labels and independent validation; molecular measurements alone cannot establish prognosis or treatment response.

空间相关性不等于因果调控关系。临床任务必须有相应结局标签与独立验证，不能仅依靠分子数据证明预后或治疗响应。

## 5. Milestones | 阶段规划

All counts below are aspirational planning targets, not verified inventory or promised availability. Prioritize independent donors, useful assay coverage and reliable evidence over raw section counts.

以下数量为规划目标，并非已核验库存或可获取数量。优先独立供体、有效覆盖及可靠证据，而不是单纯追求切片数量。

| Stage / 阶段 | Proposed scope / 规划 | Deliverable / 产出 |
| --- | --- | --- |
| I — Cellular / 细胞 | 3 organs, approximately 70–100 paired sections / 3器官，约70–100张 | Reliable fine-grained cellular supervision / 可靠细粒度细胞监督 |
| II — Tissue and WSI / 组织及全切片 | 8–10 organs, approximately 300–500 sections / 8–10器官，约300–500张 | Multiscale tissue/structure segmentation benchmark / 多尺度组织及结构分割基准 |
| III — Cross-modal atlas / 跨组学图谱 | 15+ organs, approximately 1,000+ sections / 15+器官，约1000张以上 | Cross-organ, cross-platform molecularly grounded pathology / 跨器官、跨平台分子驱动病理 |

Near-term actions: index existing sections, import candidate resource metadata, screen for duplicates, test one new protein platform, establish an annotation standard, and only then scale acquisition. Protect time for ongoing research rather than downloading all candidates immediately.

近期行动：登记已有切片、导入候选资源元数据、查重、试跑一个新蛋白组平台、建立标注标准后再批量扩展；避免无目的下载占据当前研究时间。
