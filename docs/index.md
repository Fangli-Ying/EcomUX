---
layout: default
title: EcomUX
description: A multimodal benchmark dataset for semantic attention and UX assessment of e-commerce web interfaces
---

![License: CC BY 4.0](https://img.shields.io/badge/Data%20%26%20Docs-CC%20BY%204.0-lightgrey.svg)
![Code: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)
![Interfaces: 724](https://img.shields.io/badge/Interfaces-724-informational)
![Platform: Web + Mobile](https://img.shields.io/badge/Platform-Web%20%2B%20Mobile-informational)

**EcomUX** is a multimodal benchmark dataset that links recorded visual attention, interface semantics, functional structure, and interface level UX quality for e-commerce web interfaces. It is built for research on semantic attention analysis, multimodal interface understanding, and computational UX assessment.

Jump to: [Quick facts](#quick-facts) | [Download](#download) | [Contents](#dataset-contents) | [Annotation schema](#annotation-schema) | [Indicators](#ux-indicators) | [Benchmark](#benchmark-tasks) | [License](#license) | [Citation](#citation)

## Quick facts

| Item               | Value                                                          |
| ------------------ | -------------------------------------------------------------- |
| Interfaces         | 724 e-commerce interfaces, 701 web + 23 mobile                 |
| Source datasets    | GazeMining (559), UEyes (86), VisualFlow (79)                  |
| Annotation files   | 2,896 JSON files, four annotation stages                       |
| Attention evidence | Raw fixations, duration weighted heatmaps, ordered scanpaths   |
| UX label           | Seven indicators aggregated into one composite score, 0 to 100 |
| Splits             | 506 train / 109 validation / 109 test                          |
| Annotation quality | 90% to 96% fully accurate, Krippendorff alpha 0.706 to 0.852   |
| Score validity     | Spearman rho = 0.859 against human UX ratings (N = 100)        |

## Download

| Package                        | Size | Link                          |
| ------------------------------ | ---- | ----------------------------- |
| Screenshots (724 PNG)          | TODO | [Zenodo DOI: TODO]            |
| Fixation records and heatmaps  | TODO | [Zenodo DOI: TODO]            |
| JSON annotations (2,896 files) | TODO | [Zenodo DOI: TODO]            |
| Indicators and UX scores (CSV) | TODO | [Zenodo DOI: TODO]            |
| Full archive                   | TODO | [Hugging Face / Zenodo: TODO] |

> Placeholder note: replace the TODO cells with the final archive links (Zenodo DOI or Hugging Face dataset page) before submitting the resource paper. Keep one canonical DOI, and use the GitHub repository link only as a mirror.

## Dataset contents

Recommended repository layout. Adjust the folder names to match the archive you actually publish.

```
ecomux/
  screenshots/            # 724 screenshots, file name equals page_id
  fixations/              # raw fixation records, one file per viewer and interface
  heatmaps/               # duration weighted attention heatmaps (JET colormap)
  scanpaths/              # rendered scanpaths with ordered fixation markers
  annotations/            # 2,896 JSON files, four annotation stages
  indicators.csv          # seven indicators per interface
  ux_scores.csv           # composite UX score per interface (0 to 100)
  splits/
    train.txt             # 506 page_ids
    val.txt               # 109 page_ids
    test.txt              # 109 page_ids
  metadata/
    sources.csv           # source dataset, upstream DOI, license, attribution
```

Composition by source, from the resource paper:

| Source     | Interfaces | Web / Mobile | Annotation files |
| ---------- | ---------- | ------------ | ---------------- |
| GazeMining | 559        | 559 / 0      | 2,236            |
| UEyes      | 86         | 63 / 23      | 344              |
| VisualFlow | 79         | 79 / 0       | 316              |
| Total      | 724        | 701 / 23     | 2,896            |

Each interface carries one composite UX score and seven indicator values, so any subset can be used for regression, ranking, or correlation analysis without re-deriving the labels.

### Loading the labels

```python
import pandas as pd

scores = pd.read_csv("ux_scores.csv")
indicators = pd.read_csv("indicators.csv")
df = scores.merge(indicators, on="page_id")
print(df[["page_id", "ux_score", "KAC", "TAR", "SPC"]].head())
```

### Reading one annotation

```python
import json

with open("annotations/gazemining_0001.json", encoding="utf-8") as f:
    record = json.load(f)

print(record["page_id"], record["ux_score"])
for path in record["attention_paths"]:
    print(path["path_id"], "->", " -> ".join(path["hotspot_sequence"]))
```

## Annotation schema

Four stages, each stored as its own JSON file per interface, together with a per interface summary record.

| Stage                            | What is annotated                                                                   | Granularity |
| -------------------------------- | ----------------------------------------------------------------------------------- | ----------- |
| Interface element analysis       | Visible elements with id, bounding box, content, semantic category, functional role | Element     |
| Functional relationship analysis | E-commerce task description plus functional relations among elements                | Interface   |
| Attention hotspot analysis       | Attended regions with location, semantic description, element reference             | Region      |
| Semantic path construction       | Hotspot visit order per viewer, semantic labels, supported transitions              | Path        |

Semantic paths keep only mapped hotspots: consecutive fixations inside one hotspot collapse into a single visit, and invalid or unmapped fixations break the path. This is what makes the dataset usable both for saliency style prediction and for element level reasoning.

## UX indicators

Four coverage indicators come from the annotations, three dynamics indicators come from the fixation records. All seven are direction adjusted, min max normalized, and combined by entropy weighting into the composite score.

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

- FTF and NF are transformed as ln(1 + FTF / 1 s) and ln(NF) before normalization.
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

Adding element descriptions, bounding boxes, and functional relations through cross attention reduces MAE by 8.77% and RMSE by 6.83%, and improves agreement with the dataset defined UX ranking. Both variants beat the training mean baseline, which is the number to report when comparing new models.

## Validation summary

| Check                                               | Result                                                     |
| --------------------------------------------------- | ---------------------------------------------------------- |
| Annotation reliability, 100 interfaces, 3 reviewers | Fully accurate 90% to 96%, mean score 1.87 to 1.95 of 2    |
| Inter annotator agreement                           | Krippendorff alpha 0.706 to 0.852 across four stages       |
| Composite score vs human rating                     | Spearman rho = 0.859 overall, 0.901 on VisualFlow subset   |
| Heatmap sensitivity                                 | Median SIM 0.963 to 1.000 under sensible parameter changes |

## License

- Dataset, annotations, and documentation: **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See `LICENSE`.
- Source code, scripts, and baselines: **MIT License**. See `LICENSE-CODE`.

Third party screenshots and fixation records are redistributed under the terms of their upstream datasets. Please keep the attribution table in `metadata/sources.csv` intact when you redistribute any subset.

### Upstream sources

| Source                      | Reference                                      | Upstream terms      |
| --------------------------- | ---------------------------------------------- | ------------------- |
| GazeMining                  | Menges 2021, doi:10.5281/zenodo.5031618        | See upstream record |
| Udeco preprocessing release | Aspandi Latif 2022, doi:10.18419/DARUS-3251    | See upstream record |
| UEyes                       | Jiang et al. 2023, doi:10.1145/3544548.3581096 | See upstream record |
| VisualFlow                  | Pang et al. 2016, doi:10.1145/2980179.2982422  | See upstream record |

No new eye tracking data were collected for this resource. Attention paths and durations derive from the recorded fixations of the source datasets.

## Citation

```bibtex
@inproceedings{ecomux2027,
  title     = {EcomUX: A Multimodal Benchmark Dataset for Semantic Attention and UX Assessment of E-Commerce Web Interfaces},
  author    = {TODO: full author list},
  booktitle = {Proceedings of the ACM Web Conference (WWW 2027), Resource Track},
  year      = {2027},
  publisher = {ACM},
  doi       = {TODO}
}
```

Plain text form:

> TODO: author list (2027). SAGE-UX: A Multimodal Benchmark Dataset for Semantic Attention and UX Assessment of E-Commerce Web Interfaces. In Proceedings of the ACM Web Conference (WWW 2027), Resource Track.

## Contact

Questions, bug reports, and requests for additional splits: open an issue in this repository or write to TODO: contact email.

Last updated: 2026-12-18.
