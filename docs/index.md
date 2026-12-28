---
layout: default
title: EcomUX
description: A multimodal benchmark for visual attention, semantic interface understanding, and computational UX assessment of e-commerce interfaces
---

<div class="project-intro">
  <p class="eyebrow">Multimodal benchmark · E-commerce interfaces</p>
  <p class="project-lead">A benchmark dataset connecting visual attention, interface semantics, and computational user-experience assessment.</p>
  <p><strong>EcomUX</strong> brings together recorded eye-tracking fixations, four-stage semantic annotations, functional relationships, attention trajectories, and interface-level UX indicators across 724 e-commerce interfaces.</p>
  <div class="cta-row">
    <a class="button-link button-primary" href="https://doi.org/10.5281/zenodo.25435396">Download dataset</a>
    <a class="button-link" href="https://github.com/Fangli-Ying/EcomUX">GitHub repository</a>
    <a class="button-link" href="#benchmark-tasks">Explore benchmark</a>
  </div>
  <div class="badge-row">
    <span class="project-badge">724 interfaces</span>
    <span class="project-badge">Web + mobile</span>
    <span class="project-badge">2,896 annotation files</span>
    <span class="project-badge">7 UX indicators</span>
    <span class="project-badge">CC BY 4.0 for EcomUX materials</span>
  </div>
</div>

## Overview

E-commerce interfaces combine visual content, navigation, product information, and interactive controls. Understanding user experience therefore requires more than locating visually salient regions: it also requires identifying what interface elements mean, how they function together, and how viewers move between them.

EcomUX provides a multimodal resource for studying these relationships. It links screenshots and recorded fixations to semantic interface elements, functional relationships, attended regions, and ordered attention paths. It also provides a derived composite UX score and seven component indicators for reproducible analysis.

<div class="figure-frame">
  <img src="ecomux-overview.png" alt="EcomUX overview showing an e-commerce interface, fixation evidence, semantic annotations, and a composite UX score." />
  <p class="figure-caption">An example interface showing how visual attention, semantic structure, and UX assessment are connected.</p>
</div>

<div class="feature-grid">
  <div class="feature-card">
    <span class="feature-number">01 · OBSERVED ATTENTION</span>
    <h3>Fixations and trajectories</h3>
    <p>Recorded fixation locations and durations, duration-weighted heatmaps, and ordered scanpaths show where viewers looked and how their attention changed.</p>
  </div>
  <div class="feature-card">
    <span class="feature-number">02 · SEMANTIC STRUCTURE</span>
    <h3>Elements and relationships</h3>
    <p>Four annotation stages describe visible interface elements, their functional relationships, attended hotspots, and semantic attention paths.</p>
  </div>
  <div class="feature-card">
    <span class="feature-number">03 · COMPUTATIONAL UX</span>
    <h3>Indicators and benchmark tasks</h3>
    <p>Seven normalized indicators form a composite score, supporting visual-attention prediction and interface-level UX-score prediction.</p>
  </div>
</div>

<div class="section-nav">
  <a href="#quick-facts">Quick facts</a>
  <a href="#dataset-access">Download</a>
  <a href="#dataset-contents">Dataset contents</a>
  <a href="#annotation-pipeline">Annotations</a>
  <a href="#ux-indicators">UX indicators</a>
  <a href="#benchmark-tasks">Benchmark</a>
  <a href="#validation">Validation</a>
  <a href="#license-and-source-attribution">License</a>
  <a href="#citation">Citation</a>
</div>

## Quick facts

<div class="stat-grid">
  <div class="stat-card"><span class="stat-value">724</span><span class="stat-label">E-commerce interfaces</span></div>
  <div class="stat-card"><span class="stat-value">2,896</span><span class="stat-label">Semantic annotation files</span></div>
  <div class="stat-card"><span class="stat-value">7</span><span class="stat-label">UX indicators</span></div>
  <div class="stat-card"><span class="stat-value">2</span><span class="stat-label">Reproducible benchmark tasks</span></div>
</div>

| Item | Details |
|---|---|
| Platforms | 701 web and 23 mobile interfaces |
| Source datasets | GazeMining (559), UEyes (86), and VisualFlow (79) |
| Annotation pipeline | Four stages: elements, functional relations, attention hotspots, and semantic paths |
| Dataset splits | 506 training, 109 validation, and 109 test interfaces |
| Annotation quality | 90%–96% fully accurate; Krippendorff's alpha 0.706–0.852 |
| Score validation | Spearman's rho = 0.859 against human UX ratings (N = 100) |

## Dataset access

The complete EcomUX dataset is available through Zenodo.

<p><a class="button-link button-primary" href="https://doi.org/10.5281/zenodo.25435396">Download the complete EcomUX dataset · Zenodo</a></p>

**Dataset DOI:** [10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396)

### Archive composition

| Component | Contents | Size |
|---|---|---:|
| Screenshots | 724 interface screenshots (PNG) | 445.84 MB |
| Fixation records and attention overlays | Fixation CSV files and trajectory visualizations | 448.00 MB |
| Semantic annotations | 2,896 JSON annotation files | 31.06 MB |
| UX indicators and scores | 724 UX evaluation JSON files | 1.57 MB |
| **Complete archive** | **Full dataset and supporting documentation (ZIP)** | **871.35 MB** |

Component sizes refer to uncompressed files. The complete archive size refers to the compressed ZIP package. Sizes use decimal units (1 MB = 1,000,000 bytes). The archive includes screenshots, fixation records, attention visualizations, semantic annotations, UX evaluation files, source metadata, and supporting documentation.

### Dataset composition by source

| Source | Interfaces | Web / Mobile | Annotation files |
|---|---:|---:|---:|
| GazeMining | 559 | 559 / 0 | 2,236 |
| UEyes | 86 | 63 / 23 | 344 |
| VisualFlow | 79 | 79 / 0 | 316 |
| **Total** | **724** | **701 / 23** | **2,896** |

GazeMining screenshots are drawn from the Udeco preprocessing release and matched to the original GazeMining recordings. UEyes interfaces were selected by manual inspection. VisualFlow contributes e-commerce interfaces with supplied per-viewer fixation positions, durations, and viewing order.

## Dataset contents

All 724 interface folders follow the same structure. Use the folder names listed in `source_pages.csv` to locate samples.

```text
<dataset root>/
├── source_pages.csv
├── SOURCES_AND_LICENSES.md
└── <sample_id>/
    ├── screenshot.png
    ├── attention_trajectory.png
    ├── fixations.csv
    ├── text output/
    │   ├── screenshot_step1.json
    │   ├── screenshot_step2.json
    │   ├── attention_step1.json
    │   └── attention_step2.json
    └── UX_Evaluation/
        └── ux_score.json
```

Each interface includes one composite UX score and seven individual indicator values. The fixation CSV records viewer context, location, duration, and available timing or sequence information. The attention trajectory image overlays a duration-weighted heatmap and ordered scanpaths on the original screenshot.

### Reading fixation records

The `x` and `y` columns use screenshot pixels, with the origin at the top-left corner. Duration is measured in milliseconds. To reconstruct viewing order, group records by participant, session, shot, and segment. Within each group, use `sequence_order` where available and the supplied timing information otherwise. Participant scope and timing availability vary by source. For example, VisualFlow viewer indices are local to each interface, and its cumulative fixation clock sums fixation durations rather than measuring elapsed experiment time.

### Read one sample

Run this Python example from the dataset root. It uses only the Python standard library.

```python
import csv
import json
from pathlib import Path

with Path("source_pages.csv").open(encoding="utf-8-sig", newline="") as index:
    sample = Path(next(csv.DictReader(index))["folder"])

with (sample / "fixations.csv").open(encoding="utf-8-sig", newline="") as f:
    fixation = next(csv.DictReader(f))

def read_json(path):
    return json.loads(path.read_text(encoding="utf-8-sig"))

elements = read_json(sample / "text output" / "screenshot_step1.json")
paths = read_json(sample / "text output" / "attention_step2.json")
score = read_json(sample / "UX_Evaluation" / "ux_score.json")

print(fixation["participant_id"], fixation["x"], fixation["y"], fixation["duration_ms"])
print(elements["image_size"])

for path in paths.get("attention_paths", [])[:1]:
    print(path["hotspot_sequence"])

print(f"{score['ux_score']:.2f}")
```

## Annotation pipeline

Thirty interfaces were manually annotated to establish reference examples and consistent criteria. For the remaining interfaces, a vision-language model generated annotations that annotators subsequently verified manually. Each stage is stored in a separate JSON file.

<div class="figure-frame">
  <img src="ecomux-annotation.png" alt="Four-stage EcomUX annotation workflow, from screenshots and fixation records through model-assisted annotation and human verification." />
  <p class="figure-caption">The annotation workflow combines manually prepared reference examples, model-assisted annotation, and human verification.</p>
</div>

| Stage | File | What it describes | Granularity |
|---|---|---|---|
| 1. Interface elements | `screenshot_step1.json` | Visible elements, IDs, bounding boxes, content, semantic categories, and functional roles. | Element |
| 2. Functional relations | `screenshot_step2.json` | E-commerce task descriptions and functional relationships among interface elements. | Interface |
| 3. Attention hotspots | `attention_step1.json` | Attended regions, their locations, semantic descriptions, and corresponding interface elements. | Region |
| 4. Semantic paths | `attention_step2.json` | Ordered hotspot visits, semantic labels, and supported transitions. | Path |

Semantic paths retain only mapped hotspots. Consecutive fixations within the same hotspot are merged into a single visit, while invalid or unmapped fixations break the path. This makes the representation useful for both attention prediction and element-level reasoning.

Element and hotspot IDs are local to each sample. Read the coordinate metadata before drawing boxes. For bounding boxes in `normalized_0_1000` format and `xyxy` order, multiply the two x coordinates by screenshot width divided by 1,000 and the two y coordinates by screenshot height divided by 1,000.

## UX indicators

EcomUX provides seven indicators that characterize interface-element coverage, attention alignment, functional relationships, and fixation dynamics. Four coverage indicators are derived from semantic annotations; three dynamics indicators are calculated from fixation records.

<div class="figure-frame">
  <img src="ecomux-scoring.png" alt="EcomUX scoring framework showing semantic annotations and fixation records contributing to seven indicators and a composite UX score." />
  <p class="figure-caption">Seven indicators are normalized and combined using entropy-derived weights to form the composite UX score.</p>
</div>

| Indicator | Meaning | Data source |
|---|---|---|
| KAC | Proportion of annotated elements covered by at least one attention hotspot. | Annotation |
| TAR | Proportion of hotspots linked to valid interface elements. | Annotation |
| SPC | Supported hotspot transitions divided by total observed transitions. | Annotation |
| FRC | Functional relationship coverage across annotated relations. | Annotation |
| FTF | Hotspot transitions per second of accumulated fixation time. | Fixation |
| RR | Revisit rate: repeat visits relative to total visits. | Fixation |
| NF | Mean number of valid fixations per viewer, averaged across viewers. | Fixation |

### Composite score

All seven indicators are direction-adjusted, min–max normalized, and combined using the entropy weight method. The composite UX score ranges from 0 to 100.

- FTF is transformed using `ln(1 + FTF / (1 s⁻¹))` before normalization.
- NF is transformed using `ln(NF)` before normalization.
- Entropy-derived weights are shared across all 724 interfaces, supporting comparisons across sources and platforms.
- Entropy weighting and equal weighting produce strongly correlated rankings (Spearman's rho = 0.8068).

Use the stored full-precision contributions to reproduce a score. The displayed figures may show rounded values.

<div class="callout">
  <strong>Interpretation note.</strong> The composite UX score is a computational measure derived from semantic annotations and fixation-based indicators. It is not a participant-reported satisfaction score or a direct measurement of usability. Its correlation with human UX ratings provides supporting validation evidence, not equivalence between the two measures.
</div>

## Benchmark tasks

EcomUX provides two reproducible tasks with fixed training, validation, and test splits. Both tasks are evaluated on 109 test interfaces.

### 1. Visual attention prediction

This task evaluates how well computational models predict visual attention patterns on e-commerce interfaces. Pretrained models are evaluated without fine-tuning. The SigLIP convolutional head is trained using the EcomUX training split.

| Model | KL ↓ | NSS ↑ |
|---|---:|---:|
| Central Gaussian | 3.355 | 0.358 |
| DeepGaze I | 3.766 | 0.416 |
| DeepGaze MSDB | 3.173 | 0.728 |
| TranSalNet-Res | 2.970 | 1.122 |
| SigLIP convolutional head (supervised) | **2.854** | 1.105 |

### 2. UX score prediction

This task investigates whether semantic interface information improves prediction of interface-level UX scores. The compared approaches use either the screenshot alone or the screenshot together with semantic information through cross-attention.

Results are mean and sample standard deviation over three random seeds.

| Method | MAE ↓ | RMSE ↓ | Spearman ↑ |
|---|---:|---:|---:|
| Training mean | 15.29 | 17.53 | N/A |
| Screenshot | 13.48 ± 0.62 | 15.53 ± 0.68 | 0.530 ± 0.050 |
| Screenshot + semantics | **12.30 ± 0.27** | **14.47 ± 0.65** | **0.601 ± 0.012** |

Adding element descriptions, bounding boxes, and functional relationships through cross-attention reduces MAE by 8.77% and RMSE by 6.83%, while improving agreement with the dataset-defined UX ranking. Both prediction approaches outperform the training-mean baseline, which predicts the training-set mean for every test interface.

## Validation

EcomUX reports validation of annotation quality, inter-annotator agreement, composite UX scores, and heatmap sensitivity.

| Validation | Result |
|---|---|
| Annotation reliability (100 interfaces, 3 reviewers) | 90%–96% fully accurate; mean score 1.87–1.95 out of 2 |
| Inter-annotator agreement | Krippendorff's alpha: 0.706–0.852 across four stages |
| Composite score vs. human ratings | Spearman's rho = 0.859 overall and 0.901 on the VisualFlow subset |
| Heatmap sensitivity | Median SIM = 0.963–1.000 for selected interpolation-gap, minimum-duration, and viewing-distance changes; 0.813–0.901 for other tested settings |

## License and source attribution

EcomUX distinguishes project-created materials from the original resources used to construct the dataset.

- **EcomUX annotations, derived UX scores, and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0). See the repository's [LICENSE](https://github.com/Fangli-Ying/EcomUX/blob/main/LICENSE).
- **Original upstream materials:** Retain their respective source-specific licenses and redistribution conditions. The CC BY 4.0 license for EcomUX-created materials does not override upstream terms.

| Source | Reference | Upstream terms |
|---|---|---|
| GazeMining | Menges (2021), [Zenodo](https://doi.org/10.5281/zenodo.5031618) | CC0 1.0 |
| Udeco preprocessing release | Aspandi Latif (2022), [Zenodo](https://doi.org/10.18419/DARUS-3251) | CC BY 4.0 |
| UEyes | Jiang et al. (2023), [ACM DOI](https://doi.org/10.1145/3544548.3581096) | CC BY 4.0 |
| VisualFlow | Pang et al. (2016), [ACM DOI](https://doi.org/10.1145/2980179.2982422) | Original copyright and redistribution conditions |

The archive includes `SOURCES_AND_LICENSES.md`, which records attribution and source information and maps each interface to its source through `source_pages.csv`. No new eye-tracking data were collected for this resource; attention paths, fixation locations, and durations derive from the recorded data in the original source datasets.

When redistributing materials from the 79 VisualFlow interfaces, include the original [copyright notice, conditions, and disclaimer](VisualFlow_COPYRIGHT.txt). Using the names of the copyright holders or contributors to endorse or promote derived products requires prior written permission.

## Citation

If you use EcomUX in your research, please cite the dataset:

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

**GitHub repository:** [Fangli-Ying/EcomUX](https://github.com/Fangli-Ying/EcomUX)

**Project website:** [EcomUX](https://fangli-ying.github.io/EcomUX/)

## Contact

For questions, bug reports, dataset corrections, or requests for additional splits, please open an issue in the [GitHub repository](https://github.com/Fangli-Ying/EcomUX) or contact:

**Mingyue Zhao:** [24013703@mail.ecust.edu.cn](mailto:24013703@mail.ecust.edu.cn)

---

*Last updated: December 2026.*

**EcomUX** is maintained by [Fangli-Ying](https://github.com/Fangli-Ying). This website is hosted using [GitHub Pages](https://pages.github.com/).
