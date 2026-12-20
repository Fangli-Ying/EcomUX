---
layout: default
title: EcomUX
description: A multimodal benchmark dataset for semantic attention and UX assessment of e-commerce interfaces
---

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) — Upstream materials retain their [source-specific terms](#license).

![Interfaces: 724](https://img.shields.io/badge/Interfaces-724-informational)
![Platform: Web + Mobile](https://img.shields.io/badge/Platform-Web%20%2B%20Mobile-informational)

**EcomUX** is a multimodal benchmark dataset that links recorded visual attention, interface semantics, functional structure, and interface level UX quality for e-commerce interfaces. It is built for research on semantic attention analysis, multimodal interface understanding, and computational UX assessment.

**Authors:** Mingyue Zhao and Fangli Ying

![EcomUX example showing a flower store interface, three fixation records, a heatmap, element and hotspot annotations, and a composite UX score of 57.99 out of 100](ecomux-overview.png)

Jump to: [Quick facts](#quick-facts) | [Download](#download) | [Contents](#dataset-contents) | [Annotation schema](#annotation-schema) | [Indicators](#ux-indicators) | [Benchmark](#benchmark-tasks) | [License](#license) | [Citation](#citation)

## Quick facts

| Item               | Value                                                           |
| ------------------ | --------------------------------------------------------------- |
| Interfaces         | 724 e-commerce interfaces, 701 web + 23 mobile                  |
| Source datasets    | GazeMining (559), UEyes (86), VisualFlow (79)                   |
| Annotation files   | 2,896 JSON files, four annotation stages                        |
| Attention evidence | Fixation records, duration weighted heatmaps, ordered scanpaths |
| UX label           | Seven indicators aggregated into one composite score, 0 to 100  |
| Splits             | 506 train / 109 validation / 109 test                           |
| Annotation quality | 90% to 96% fully accurate, Krippendorff alpha 0.706 to 0.852    |
| Score validity     | Spearman rho = 0.859 against human UX ratings (N = 100)         |

## Download

| Package                                   | Size      | Link                                                                               |
| ----------------------------------------- | --------- | ---------------------------------------------------------------------------------- |
| Screenshots (724 PNG)                     | 445.84 MB | [https://doi.org/10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396) |
| Fixation records and attention overlays   | 448.00 MB | [https://doi.org/10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396) |
| JSON annotations (2,896 files)            | 31.06 MB  | [https://doi.org/10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396) |
| Indicators and UX scores (724 JSON files) | 1.57 MB   | [https://doi.org/10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396) |
| Full archive (ZIP)                        | 871.35 MB | [https://doi.org/10.5281/zenodo.25435396](https://doi.org/10.5281/zenodo.25435396) |

Component sizes refer to uncompressed files. The full archive size includes the compressed data and supporting documentation (1 MB = 1,000,000 bytes).

## Dataset contents

All 724 interface folders follow the same structure. Replace `<sample_id>` with a folder name from `source_pages.csv`.

```text
<dataset root>/
  source_pages.csv
  SOURCES_AND_LICENSES.md
  <sample_id>/
    screenshot.png
    attention_trajectory.png
    fixations.csv
    text output/
      screenshot_step1.json
      screenshot_step2.json
      attention_step1.json
      attention_step2.json
    UX_Evaluation/
      ux_score.json
```

Each fixation CSV includes the viewers for that interface. The trajectory PNG overlays the duration-weighted heatmap and ordered scanpaths on the screenshot.

Composition by source, from the resource paper:

| Source     | Interfaces | Web / Mobile | Annotation files |
| ---------- | ---------- | ------------ | ---------------- |
| GazeMining | 559        | 559 / 0      | 2,236            |
| UEyes      | 86         | 63 / 23      | 344              |
| VisualFlow | 79         | 79 / 0       | 316              |
| Total      | 724        | 701 / 23     | 2,896            |

Each interface carries one composite UX score and seven indicator values, so any subset can be used for regression, ranking, or correlation analysis without re-deriving the labels.

### Read one sample

Run this Python example from the dataset root. It uses only the standard library.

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

## Annotation schema

Thirty interfaces were manually annotated to establish reference examples. For the remaining interfaces, a vision-language model generated annotations that the annotators manually verified. Each stage has its own JSON file.

![Qwen3-VL-Plus annotation workflow with manual reference examples, human verification and four JSON outputs](ecomux-annotation.png)

| Stage                            | What is annotated                                                                   | Granularity |
| -------------------------------- | ----------------------------------------------------------------------------------- | ----------- |
| Interface element analysis       | Visible elements with id, bounding box, content, semantic category, functional role | Element     |
| Functional relationship analysis | E-commerce task description plus functional relations among elements                | Interface   |
| Attention hotspot analysis       | Attended regions with location, semantic description, element reference             | Region      |
| Semantic path construction       | Hotspot visit order per viewer, semantic labels, supported transitions              | Path        |

Semantic paths keep only mapped hotspots: consecutive fixations inside one hotspot collapse into a single visit, and invalid or unmapped fixations break the path. This is what makes the dataset usable both for saliency style prediction and for element level reasoning.

## UX indicators

Four coverage indicators come from the annotations, three dynamics indicators come from the fixation records. All seven are direction adjusted, min max normalized, and combined by entropy weighting into the composite score.

![How semantic annotations and fixation records contribute to seven indicators and a composite UX score of 57.99 for VisualFlow 0138](ecomux-scoring.png)

| Indicator | Meaning                                                       | Source     |
| --------- | ------------------------------------------------------------- | ---------- |
| KAC       | Element coverage: annotated elements covered by hotspots      | Annotation |
| TAR       | Region to element matching: hotspots linked to valid elements | Annotation |
| SPC       | Supported transitions over total transitions                  | Annotation |
| FRC       | Functional relationship coverage across annotated relations   | Annotation |
| FTF       | Fixation transition frequency across hotspots (1/s)           | Fixation   |
| RR        | Revisitation rate, repeat visits over total visits            | Fixation   |
| NF        | Mean fixation count per interface                             | Fixation   |

Scoring notes:

- FTF and NF are transformed as ln(1 + FTF / (1 s⁻¹)) and ln(NF) before normalization.
- Weights are shared across all 724 interfaces, so scores are comparable across sources and platforms.
- Entropy weighting and equal weighting produce strongly correlated rankings (Spearman rho = 0.8068).

## Benchmark tasks

Two reproducible tasks with fixed splits: attention prediction and UX score prediction.

### Attention prediction on 109 test interfaces

Pretrained models are evaluated without fine tuning; the SigLIP convolutional head is trained on the EcomUX training split.

| Model                          | KL    | NSS   |
| ------------------------------ | ----- | ----- |
| Central Gaussian               | 3.355 | 0.358 |
| DeepGaze I                     | 3.766 | 0.416 |
| DeepGaze MSDB                  | 3.173 | 0.728 |
| TranSalNet-Res                 | 2.970 | 1.122 |
| SigLIP conv. head (supervised) | 2.854 | 1.105 |

### UX score prediction on 109 test interfaces

Mean and sample standard deviation over three seeds.

| Method                 | MAE            | RMSE           | Spearman        |
| ---------------------- | -------------- | -------------- | --------------- |
| Training mean          | 15.29          | 17.53          | n/a             |
| Screenshot             | 13.48 +/- 0.62 | 15.53 +/- 0.68 | 0.530 +/- 0.050 |
| Screenshot + semantics | 12.30 +/- 0.27 | 14.47 +/- 0.65 | 0.601 +/- 0.012 |

Adding element descriptions, bounding boxes, and functional relations through cross attention reduces MAE by 8.77% and RMSE by 6.83%, and improves agreement with the dataset defined UX ranking. Both variants beat the training mean baseline, which predicts the training-set mean for every test interface.

## Validation summary

| Check                                               | Result                                                                                                                                                     |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Annotation reliability, 100 interfaces, 3 reviewers | Fully accurate 90% to 96%, mean score 1.87 to 1.95 of 2                                                                                                    |
| Inter annotator agreement                           | Krippendorff alpha 0.706 to 0.852 across four stages                                                                                                       |
| Composite score vs human rating                     | Spearman rho = 0.859 overall, 0.901 on VisualFlow subset                                                                                                   |
| Heatmap sensitivity                                 | GazeMining median SIM 0.963–1.000 for selected interpolation-gap, minimum-duration and viewing-distance changes, and 0.813–0.901 for other tested settings |

## License

- EcomUX annotations, derived UX scores, and documentation: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](https://github.com/fangli-ying/EcomUX/blob/main/LICENSE).
- Source code, scripts, and baselines: [MIT License](https://opensource.org/license/mit).

The archive records attribution and source-specific terms and maps each sample to its source in `source_pages.csv`. The Udeco screenshot release and UEyes v1 list CC BY 4.0. The original GazeMining recordings carry CC0 1.0. When redistributing materials from the 79 VisualFlow interfaces, include the [original copyright notice, conditions, and disclaimer](VisualFlow_COPYRIGHT.txt). Using the names of the copyright holders or contributors to endorse or promote derived products requires prior written permission.

### Upstream sources

| Source                      | Reference                                                                                 | Upstream terms                                                          |
| --------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| GazeMining                  | Menges 2021, [doi:10.5281/zenodo.5031618](https://doi.org/10.5281/zenodo.5031618)         | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)           |
| Udeco preprocessing release | Aspandi Latif 2022, [doi:10.18419/DARUS-3251](https://doi.org/10.18419/DARUS-3251)        | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)               |
| UEyes                       | Jiang et al. 2023, [doi:10.1145/3544548.3581096](https://doi.org/10.1145/3544548.3581096) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)               |
| VisualFlow                  | Pang et al. 2016, [doi:10.1145/2980179.2982422](https://doi.org/10.1145/2980179.2982422)  | [Original copyright and redistribution terms](VisualFlow_COPYRIGHT.txt) |

No new eye tracking data were collected for this resource. Attention paths and durations derive from the recorded fixations of the source datasets.

## Citation

```bibtex
@dataset{zhao_2026_25435396,
  author       = {Zhao, Mingyue and
                  Ying, Fangli},
  title        = {EcomUX: A Multimodal Benchmark Dataset for
                   Semantic Attention and UX Assessment of E-Commerce
                   Web Interfaces
                  },
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25435396},
  url          = {https://doi.org/10.5281/zenodo.25435396},
}
```

## Contact

Questions, bug reports, and requests for additional splits: open an issue in this repository or write to [Mingyue Zhao](mailto:24013703@mail.ecust.edu.cn)

Last updated: 2026-12-18.
