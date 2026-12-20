# EcomUX: A Multimodal Benchmark Dataset for Semantic Attention and UX Assessment of E-Commerce Web Interfaces

EcomUX is a multimodal benchmark dataset for studying visual attention and assessing user experience (UX) across **724 e-commerce interfaces** on web and mobile platforms. It links recorded fixations to the visual elements people viewed and the functions those elements serve. For example, researchers can trace how viewers shifted their attention between a product headline and the image it describes.

Each sample includes a screenshot, fixation records, and an overlay showing a duration-weighted heatmap and individual scanpaths. Four stages of semantic annotation identify visual elements, describe their functional relationships, associate attention hotspots with elements, and record the order in which viewers visited those hotspots.

Each interface also has a **composite UX score ranging from 0 to 100**. We use entropy weighting to combine seven indicators that measure which elements viewers attended to and how their attention shifted over time. The two benchmark tasks are visual attention prediction and UX score prediction.

**Authors:** Mingyue Zhao and Fangli Ying

[Project website](https://fangli-ying.github.io/EcomUX/) · [Benchmark and validation](docs/index.md#benchmark-tasks)

![EcomUX example showing a flower store interface, three fixation records, a heatmap, element and hotspot annotations, and a composite UX score of 57.99 out of 100](ecomux-overview.png)

*Example from `visualflow_0138/`. The table shows the first three fixations from one viewer. The heatmap summarizes fixation duration across viewers. The annotation panel follows a headline and its product images from element labels to observed hotspot visits.*

## Dataset composition

| Source | Interfaces | How EcomUX uses the source |
| --- | ---: | --- |
| GazeMining | 559 | Screenshots from the Udeco preprocessing release, matched to the original GazeMining recordings. Gaze coordinates are aligned to the screenshot crop and fixations are extracted with REMoDNaV. |
| UEyes | 86 | 63 web and 23 mobile interfaces, selected by manual inspection. The supplied fixations are retained in screenshot coordinates. |
| VisualFlow | 79 | E-commerce interfaces with the supplied per-viewer fixation positions, durations, and viewing order. |

Across the three sources, 701 interfaces are web interfaces and 23 are mobile interfaces.

Use `source_pages.csv` to find a sample by folder, interface ID, or source. Each row also identifies the upstream release and its license notice.

## Files in each sample

Each interface folder contains eight files in five categories. Paths below are relative to that folder.

| Content | Path | What it contains |
| --- | --- | --- |
| Interface | `screenshot.png` | The screenshot used as the coordinate reference. |
| Attention visualization | `attention_trajectory.png` | The screenshot with a fixation-duration heatmap and scanpaths. Numbered markers and arrows show fixation order. |
| Fixations | `fixations.csv` | One row per fixation, including viewer context, location, duration, and available timing or sequence information. |
| Semantic annotations | `text output/*.json` | Four files describing elements, functional relations, hotspots, and paths. The release contains 2,896 annotation files in total. |
| UX score | `UX_Evaluation/ux_score.json` | The composite score and each indicator’s raw value, preprocessing, normalized value, weight, and contribution. |

### Reading fixation records

The `x` and `y` columns use screenshot pixels. The origin is the top-left corner. `duration_ms` is measured in milliseconds. To reconstruct viewing order, group records by participant, session, shot, and segment. Within each group, use `sequence_order` where available and the supplied timing information otherwise. Participant scope and timing availability vary by source. For example, VisualFlow viewer indices are local to each interface, and its cumulative fixation clock sums fixation durations rather than measuring elapsed experiment time.

The **Heatmap** panel in the figure isolates the duration layer for readability. The released `attention_trajectory.png` overlays both the smoothed duration map and the ordered scanpaths on the interface.

## Four annotation stages

Thirty interfaces were annotated manually to establish consistent criteria and provide reference examples. For the remaining interfaces, a vision-language model generated the annotations, and the annotators verified them manually. The four files answer different questions about the same screenshot.

![Qwen3-VL-Plus annotation workflow with manual reference examples, human verification and four JSON outputs](ecomux-annotation.png)

| Stage | File in `text output/` | Question answered |
| --- | --- | --- |
| 1. Elements | `screenshot_step1.json` | What is on the interface? Each element has an ID such as `E7`, a semantic label, a role, and a bounding box. |
| 2. Functional relations | `screenshot_step2.json` | Which elements work together? Each relation links element IDs and describes their connection, such as a headline naming a pictured product. |
| 3. Attention hotspots | `attention_step1.json` | Where did viewers fixate? Hotspot records identify regions, link them to interface elements where applicable, and summarize attention. |
| 4. Attention paths | `attention_step2.json` | In what order did viewers visit hotspots? Paths record ordered hotspot IDs and preserve returns to earlier regions. |

Consecutive fixations in the same hotspot form one visit. Invalid or unmapped fixations break the path.

Element and hotspot IDs are local to each sample. Read the coordinate metadata before drawing boxes. For `normalized_0_1000` boxes in `xyxy` format, multiply the two x values by the screenshot width divided by 1,000 and the two y values by the height divided by 1,000.

In the illustrated sample, relation `R1` links the headline (`E7`) to the orchid images (`E8`). Hotspot `H1` corresponds to the headline. Its recorded duration of 1,087 ms is the mean among viewers who fixated on that region. Path `P1` visits `H1 → H2 → H1 → H2 → H6`, preserving the return to the headline.

## Composite UX score

Each interface receives a **derived score from 0 to 100**. It summarizes seven indicators of how recorded attention relates to the annotated interface. It is a computational target for analysis or prediction. The source studies did not collect this number as a participant rating of satisfaction or usability.

![How semantic annotations and fixation records contribute to seven indicators and a composite UX score of 57.99 for VisualFlow 0138](ecomux-scoring.png)

| Indicator | Quantity measured before normalization |
| --- | --- |
| KAC | Fraction of annotated elements covered by at least one hotspot. |
| TAR | Fraction of hotspots mapped to an annotated element. |
| SPC | Fraction of observed hotspot transitions supported by an annotated functional relation. |
| FRC | For each functional relation, the fraction of its elements covered by hotspots, averaged across relations. |
| FTF | Hotspot transitions per second of accumulated fixation time, averaged across viewers. |
| RR | Fraction of hotspot visits that return to a previously visited hotspot, averaged across viewers. |
| NF | Mean number of valid fixations per viewer. |

The score is **100 × the sum of the seven weighted, normalized indicator values**. FTF and NF receive logarithmic transformations before direction-adjusted min–max normalization. Weights are determined by the entropy weight method across the collection. Use the stored full-precision contributions to reproduce a score. The figure displays rounded normalized values. For VisualFlow 0138, the resulting score rounds to **57.99**. For screenshot-only prediction, keep the score file and its indicator values out of the model inputs.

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

| Check                                               | Result                                                     |
| --------------------------------------------------- | ---------------------------------------------------------- |
| Annotation reliability, 100 interfaces, 3 reviewers | Fully accurate 90% to 96%, mean score 1.87 to 1.95 of 2    |
| Inter annotator agreement                           | Krippendorff alpha 0.706 to 0.852 across four stages       |
| Composite score vs human rating                     | Spearman rho = 0.859 overall, 0.901 on VisualFlow subset   |
| Heatmap sensitivity                                 | GazeMining median SIM 0.963–1.000 for selected interpolation-gap, minimum-duration and viewing-distance changes, and 0.813–0.901 for other tested settings |

## Quick start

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

## Attribution, citation, and reuse

- **EcomUX annotations, derived UX scores, and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE).

When reporting results, identify **EcomUX**, link to the [project website](https://fangli-ying.github.io/EcomUX/), and cite the upstream sources used in your analysis. For an individual interface, the `source_pages.csv` identifies the relevant source records.

- **GazeMining and Udeco.** Credit Raphael Menges for the original recordings and the Udeco release for the preprocessed screenshots. The original GazeMining package carries CC0 1.0. The Udeco release lists CC BY 4.0. [GazeMining record](https://doi.org/10.5281/zenodo.5031618) · [Udeco record](https://doi.org/10.18419/DARUS-3251) · `GazeMining_LEGAL.txt`
- **UEyes.** Cite Jiang et al., *UEyes: Understanding Visual Saliency across User Interface Types* (2023). The v1 dataset release lists CC BY 4.0. [Paper](https://doi.org/10.1145/3544548.3581096) · [Dataset](https://doi.org/10.5281/zenodo.8010312) · `UEyes_README.md`
- **VisualFlow.** Cite Pang, Cao, Lau, and Chan, *Directing User Attention via Visual Flow on Web Designs* (2016). EcomUX uses 79 interfaces from VisualFlow. When redistributing VisualFlow materials, include the [original copyright notice, conditions, and disclaimer](docs/VisualFlow_COPYRIGHT.txt). Using the names of the copyright holders or contributors to endorse or promote derived products requires prior written permission. [Paper](https://doi.org/10.1145/2980179.2982422)

EcomUX adds coordinate processing, attention overlays, annotations, and scores. Materials from each upstream dataset retain their original license terms.
