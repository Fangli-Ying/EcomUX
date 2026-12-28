---
layout: default
title: EcomUX
description: A multimodal benchmark dataset for semantic attention and UX assessment of e-commerce interfaces
---

[![EcomUX Materials: CC BY 4.0](https://img.shields.io/badge/EcomUX%20Materials-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

![Interfaces: 724](https://img.shields.io/badge/Interfaces-724-informational)
![Platform: Web + Mobile](https://img.shields.io/badge/Platform-Web%20%2B%20Mobile-informational)

# EcomUX

**A Multimodal Benchmark Dataset for Semantic Attention and UX Assessment of E-Commerce Web Interfaces**

**Authors:** Mingyue Zhao and Fangli Ying

EcomUX is a multimodal benchmark dataset that connects recorded visual attention, interface semantics, functional structure, and interface-level user experience (UX) assessment across e-commerce interfaces. It supports research on semantic attention analysis, multimodal interface understanding, visual attention prediction, and computational UX assessment.

![EcomUX example showing a flower store interface, fixation records, a heatmap, element and hotspot annotations, and a composite UX score](ecomux-overview.png)

**Navigate:** [Quick Facts](#quick-facts) | [Download](#download) | [Dataset Contents](#dataset-contents) | [Annotation Schema](#annotation-schema) | [UX Indicators](#ux-indicators) | [Benchmark Tasks](#benchmark-tasks) | [Validation](#validation) | [License](#license) | [Citation](#citation)

---

## Quick Facts

| Item | Description |
|---|---|
| Interfaces | 724 e-commerce interfaces |
| Platforms | 701 web and 23 mobile interfaces |
| Source datasets | GazeMining (559), UEyes (86), VisualFlow (79) |
| Annotation files | 2,896 JSON files across four annotation stages |
| Attention evidence | Fixation records, duration-weighted heatmaps, and ordered scanpaths |
| UX assessment | Seven indicators combined into a composite score (0–100) |
| Dataset splits | 506 training, 109 validation, and 109 test interfaces |
| Annotation quality | 90%–96% fully accurate; Krippendorff's alpha 0.706–0.852 |
| Score validity | Spearman's rho = 0.859 against human UX ratings (N = 100) |

## Download

The complete EcomUX dataset is available through Zenodo.

<**[Download the Complete EcomUX Dataset (Zenodo)](https://doi.org/10.5281/zenodo.25435396)**>

**Archive information**

| Component | Contents | Size |
|---|---|---:|
| Screenshots | 724 interface screenshots (PNG) | 445.84 MB |
| Fixation records and attention overlays | Fixation CSV files and trajectory visualizations | 448.00 MB |
| Semantic annotations | 2,896 JSON annotation files | 31.06 MB |
| UX indicators and scores | 724 UX evaluation JSON files | 1.57 MB |
| **Complete archive** | **Full dataset and supporting documentation (ZIP)** | **871.35 MB** |

Component sizes refer to uncompressed files. The complete archive size refers to the compressed ZIP package. Sizes use decimal units (1 MB = 1,000,000 bytes).

The archive includes the interface screenshots, fixation records, attention visualizations, semantic annotations, UX evaluation files, source metadata, and supporting documentation.

## Dataset Contents

EcomUX contains 724 interface folders organized using a consistent directory structure.

Replace `<sample_id>` with a folder name listed in `source_pages.csv`.

```text
<dataset root>/
│
├── source_pages.csv
├── SOURCES_AND_LICENSES.md
│
├── <sample_id>/
│   ├── screenshot.png
│   ├── attention_trajectory.png
│   ├── fixations.csv
│   │
│   ├── text output/
│   │   ├── screenshot_step1.json
│   │   ├── screenshot_step2.json
│   │   ├── attention_step1.json
│   │   └── attention_step2.json
│   │
│   └── UX_Evaluation/
│       └── ux_score.json
```

Each fixation CSV contains the recorded viewers for the corresponding interface. The attention trajectory image combines duration-weighted heatmaps and ordered scanpaths over the original screenshot.

### Dataset Composition

| Source | Interfaces | Web / Mobile | Annotation Files |
|---|---:|---:|---:|
| GazeMining | 559 | 559 / 0 | 2,236 |
| UEyes | 86 | 63 / 23 | 344 |
| VisualFlow | 79 | 79 / 0 | 316 |
| **Total** | **724** | **701 / 23** | **2,896** |

Each interface includes one composite UX score and seven individual indicator values. These can be used for regression, ranking, correlation analysis, and further UX-related research without recalculating the original labels.

### Reading One Sample

The following Python example reads one interface using only the Python standard library.

Run it from the dataset root directory.

```python
import csv
import json
from pathlib import Path

# Read the dataset index
with Path("source_pages.csv").open(
    encoding="utf-8-sig", newline=""
) as index:
    sample = Path(next(csv.DictReader(index))["folder"])

# Read one fixation record
with (sample / "fixations.csv").open(
    encoding="utf-8-sig", newline=""
) as f:
    fixation = next(csv.DictReader(f))

# Read JSON annotation files
def read_json(path):
    return json.loads(path.read_text(encoding="utf-8-sig"))

elements = read_json(
    sample / "text output" / "screenshot_step1.json"
)

paths = read_json(
    sample / "text output" / "attention_step2.json"
)

score = read_json(
    sample / "UX_Evaluation" / "ux_score.json"
)

print(
    fixation["participant_id"],
    fixation["x"],
    fixation["y"],
    fixation["duration_ms"]
)

print(elements["image_size"])

for path in paths.get("attention_paths", [])[:1]:
    print(path["hotspot_sequence"])

print(f"{score['ux_score']:.2f}")
```

## Annotation Schema

EcomUX uses a four-stage semantic annotation pipeline to connect interface structure with observed visual attention.

Thirty interfaces were manually annotated to establish reference examples. For the remaining interfaces, a vision-language model generated annotations that were subsequently manually verified.

![EcomUX four-stage annotation workflow showing manual reference examples, model-assisted annotation, human verification, and four JSON outputs](ecomux-annotation.png)

| Stage | Description | Annotation Granularity |
|---|---|---|
| Interface Element Analysis | Identifies visible elements, including IDs, bounding boxes, content, semantic categories, and functional roles. | Element |
| Functional Relationship Analysis | Describes the e-commerce task and functional relationships among interface elements. | Interface |
| Attention Hotspot Analysis | Identifies attended regions, their locations, semantic descriptions, and corresponding interface elements. | Region |
| Semantic Path Construction | Reconstructs the order in which viewers visit hotspots, including semantic labels and supported transitions. | Path |

Semantic paths retain only mapped hotspots. Consecutive fixations within the same hotspot are merged into a single visit, while invalid or unmapped fixations break the path.

This representation supports both visual attention prediction and semantic, element-level reasoning.

## UX Indicators

EcomUX introduces seven indicators to characterize interface coverage, attention alignment, functional relationships, and fixation dynamics.

Four coverage indicators are derived from semantic annotations, while three dynamics indicators are calculated from fixation records.

All indicators are direction-adjusted, min-max normalized, and combined using entropy weighting to produce a composite UX score between 0 and 100.

![EcomUX scoring framework showing semantic annotations, fixation records, seven UX indicators, and the composite UX score](ecomux-scoring.png)

### Seven Indicators

| Indicator | Description | Data Source |
|---|---|---|
| KAC | Element coverage: proportion of annotated elements covered by attention hotspots. | Annotation |
| TAR | Region-to-element matching: proportion of hotspots linked to valid interface elements. | Annotation |
| SPC | Supported transitions relative to total semantic transitions. | Annotation |
| FRC | Functional relationship coverage across annotated relations. | Annotation |
| FTF | Fixation transition frequency across hotspots (1/s). | Fixation |
| RR | Revisitation rate: repeat visits relative to total visits. | Fixation |
| NF | Mean number of valid fixations per viewer, averaged across viewers. | Fixation |

### Scoring Notes

- FTF and NF are transformed using `ln(1 + FTF / (1 s⁻¹))` and `ln(NF)`, respectively, before normalization.
- Entropy-derived weights are shared across all 724 interfaces, supporting comparable scores across sources and platforms.
- Entropy weighting and equal weighting produce strongly correlated rankings (Spearman's rho = 0.8068).

## Benchmark Tasks

EcomUX provides two benchmark tasks using fixed training, validation, and test splits.

### 1. Visual Attention Prediction

The attention prediction task evaluates how well computational models predict visual attention patterns on e-commerce interfaces.

Pretrained models are evaluated without fine-tuning. The SigLIP convolutional head is trained using the EcomUX training split.

Evaluation is conducted on 109 test interfaces.

| Model | KL ↓ | NSS ↑ |
|---|---:|---:|
| Central Gaussian | 3.355 | 0.358 |
| DeepGaze I | 3.766 | 0.416 |
| DeepGaze MSDB | 3.173 | 0.728 |
| TranSalNet-Res | 2.970 | 1.122 |
| SigLIP Conv. Head (Supervised) | **2.854** | 1.105 |

### 2. UX Score Prediction

The second task investigates whether multimodal information improves the prediction of interface-level UX scores.

Two approaches are compared:

- Screenshot-only prediction.
- Screenshot and semantic information combined through cross-attention.

Results are reported as mean and sample standard deviation over three random seeds, evaluated on 109 test interfaces.

| Method | MAE ↓ | RMSE ↓ | Spearman ↑ |
|---|---:|---:|---:|
| Training Mean | 15.29 | 17.53 | N/A |
| Screenshot | 13.48 ± 0.62 | 15.53 ± 0.68 | 0.530 ± 0.050 |
| Screenshot + Semantics | **12.30 ± 0.27** | **14.47 ± 0.65** | **0.601 ± 0.012** |

Adding element descriptions, bounding boxes, and functional relationships through cross-attention reduces MAE by 8.77% and RMSE by 6.83%, while improving agreement with the dataset-defined UX ranking.

Both prediction approaches outperform the training-mean baseline, which predicts the training-set mean for every test interface.

## Validation Summary

EcomUX includes validation of annotation quality, inter-annotator agreement, composite UX scores, and heatmap sensitivity.

| Validation | Result |
|---|---|
| Annotation reliability (100 interfaces, 3 reviewers) | 90%–96% fully accurate; mean score 1.87–1.95 out of 2 |
| Inter-annotator agreement | Krippendorff's alpha: 0.706–0.852 across four stages |
| Composite score vs. human ratings | Spearman's rho = 0.859 overall and 0.901 on the VisualFlow subset |
| Heatmap sensitivity | Median SIM = 0.963–1.000 for selected interpolation-gap, minimum-duration, and viewing-distance changes; 0.813–0.901 for other tested settings |

The composite UX score is a computational measure derived from semantic annotations and fixation-based indicators. Its correlation with human UX ratings provides supporting validation evidence, but it should not be interpreted as a direct measurement of user satisfaction.

## License

EcomUX uses source-specific licensing to distinguish project-created materials from the original resources.

- **EcomUX annotations, derived UX scores, and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0). See the repository's [LICENSE](https://github.com/Fangli-Ying/EcomUX/blob/main/LICENSE).
- **Original upstream materials:** Retain their respective source-specific licenses and redistribution conditions.

The dataset archive includes `SOURCES_AND_LICENSES.md`, which records attribution and source information and maps each interface to its corresponding source through `source_pages.csv`.

The upstream terms include:

- GazeMining recordings are released under CC0 1.0.
- The Udeco preprocessing release and UEyes v1 are released under CC BY 4.0.
- VisualFlow materials retain their original copyright and redistribution conditions.

When redistributing materials from the 79 VisualFlow interfaces, include the original [VisualFlow copyright notice, conditions, and disclaimer](VisualFlow_COPYRIGHT.txt).

Using the names of copyright holders or contributors to endorse or promote derived products requires prior written permission.

### Upstream Sources

| Source | Reference | Upstream Terms |
|---|---|---|
| GazeMining | Menges (2021), [Zenodo](https://doi.org/10.5281/zenodo.5031618) | CC0 1.0 |
| Udeco Preprocessing Release | Aspandi Latif (2022), [Zenodo](https://doi.org/10.18419/DARUS-3251) | CC BY 4.0 |
| UEyes | Jiang et al. (2023), [ACM DOI](https://doi.org/10.1145/3544548.3581096) | CC BY 4.0 |
| VisualFlow | Pang et al. (2016), [ACM DOI](https://doi.org/10.1145/2980179.2982422) | Original copyright and redistribution terms |

No new eye-tracking data were collected for this resource. Attention paths, fixation locations, and durations derive from the recorded eye-tracking data of the original source datasets.

The CC BY 4.0 license for EcomUX-created materials does not override the rights or redistribution restrictions applicable to upstream materials.

## Citation

If you use EcomUX in your research, please cite the dataset using the following reference:

```bibtex
@dataset{zhao_2026_25435396,
  author    = {Zhao, Mingyue and Ying, Fangli},
  title     = {EcomUX: A Multimodal Benchmark Dataset for
               Semantic Attention and UX Assessment of E-Commerce
               Web Interfaces},
  month     = dec,
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25435396},
  url       = {https://doi.org/10.5281/zenodo.25435396}
}
```

**Dataset DOI:** [10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396)

**GitHub Repository:** [Fangli-Ying/EcomUX](https://github.com/Fangli-Ying/EcomUX)

**Project Website:** [EcomUX](https://fangli-ying.github.io/EcomUX/)

## Contact

For questions, bug reports, dataset corrections, or requests for additional splits, please open an issue in the [GitHub repository](https://github.com/Fangli-Ying/EcomUX) or contact:

**Mingyue Zhao:** [24013703@mail.ecust.edu.cn](mailto:24013703@mail.ecust.edu.cn)

---

*Last updated: December 2026.*

**EcomUX** is maintained by [Fangli-Ying](https://github.com/Fangli-Ying).  
This website is hosted using [GitHub Pages](https://pages.github.com/).
