# Beyond segmentation accuracy
### Pathology-aware artificial intelligence for quantitative Alzheimer’s disease neuropathology

**Yuzhuo Zhang† · Sukhera Ahmad Yar† · Zefeng Yuan · Xingyi Ma<sup>*</sup> · Farah Deeba Memon<sup>*</sup>**

Aberdeen Institute of Data Science and Artificial Intelligence, South China Normal University, Guangzhou, China  
School of Biomedical Engineering, Harbin Institute of Technology, Shenzhen, China

† Equal contribution · * Corresponding authors

![Graphical abstract: hidden count errors, size–shape trade-offs and simulated review](Graphical_Abstract.png)

## Overview

Accurate pixel-level segmentation does not necessarily guarantee reliable neuropathological measurements. This study evaluates whether model selection changes when the objective is quantitative assessment of AT8-immunostained tissue, rather than segmentation overlap alone.

The analysis compares U-Net v2, ResNet18-UNet and SegFormer-B0 on 3,655 image fields from 12 patients in ADNP-15, using patient-grouped internal evaluation across five training seeds. It distinguishes fully contained from border-touching components, evaluates foreground area and object morphology, and investigates uncertainty-guided field prioritization.

## Key findings

| Measurement | Principal finding |
| --- | --- |
| Total component counts | ResNet18-UNet: lowest mean absolute error (0.711 components per field) |
| Fully contained component counts | SegFormer-B0: lowest mean absolute error (0.542 components per field) |
| Opposing count errors | 14.9% of fields for ResNet18-UNet under equal-folder weighting |
| Relative diameter error | 10.3% for ResNet18-UNet; 11.4% for SegFormer-B0 |
| Simulated review | Prioritizing 25% of fields captured 37.1% of pooled complete-count error |

These findings motivate selecting models according to the biological measurement of interest. The evaluation is internal to ADNP-15; it does not establish independent clinical performance.

## Research code

[Download the code archive](ADNP15-Pathology-Aware-Evaluation-main.zip)

The archive preserves the contributor's code-only snapshot (source commit `9e2da1d1a7763959c8f9d32f9536cab466b010af`), including its detailed README and evaluation documentation.

| Directory | Contents |
| --- | --- |
| `Stage2Formal/` | Model implementations, data preparation, training and metrics |
| `Stage2Extension/` | Study run plans, training, scoring and statistical analysis |
| `Stage3Manuscript/` | Quantitative component analysis and aggregation |
| `docs/` | Evaluation workflow and input requirements |
| `tests/` | Synthetic checks and unit tests |

Unzip the archive and consult its README for the reference environment, eligible input contract, GPU requirements and full workflow. These commands provide basic code checks without the study data:

```bash
python Stage2Extension/code/frozen.py
python Stage3Manuscript/code/run_stage3.py --self-test
python -m unittest discover -s tests -v
```

The archive contains source code, documentation and experimental design configurations; it is not an archive of trained runs. Synthetic tests are not study measurements.

## Data availability

The original ADNP-15 dataset is available from its authors at [Zenodo](https://doi.org/10.5281/zenodo.15039035), subject to the provider's access and reuse terms. The code archive does not redistribute raw study images, masks, field-level records, private manifests or trained weights. Authorized inputs and study-specific eligibility checks are required for full evaluation.

Dataset reference: Zhao et al., *IRBM* (2025), [doi:10.1016/j.irbm.2025.100913](https://doi.org/10.1016/j.irbm.2025.100913).

## Citation and correspondence

Zhang Y, Sukhera AY, Yuan Z, Ma X, Memon FD. **Beyond segmentation accuracy: pathology-aware artificial intelligence for quantitative Alzheimer’s disease neuropathology.** Manuscript.

Corresponding authors: [Xingyi Ma](mailto:maxy@hit.edu.cn) · [Farah Deeba Memon](mailto:dr.deeba@scnu.edu.cn)

## Acknowledgment

Research code snapshot supplied by the study collaborator. Original dataset and annotations are credited to the ADNP-15 investigators.
