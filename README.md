# Open-Set Recognition of Unseen Cashew Pests and Diseases

**MSc Artificial Intelligence course research project**  
Abdulhamid Aley Rashid | Atatürk University

![Status](https://img.shields.io/badge/status-data%20audit%20in%20progress-orange)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Data](https://img.shields.io/badge/dataset-CCMT%20v1-green)

## Research problem

Conventional closed-set classifiers assign unfamiliar inputs to known classes. This research evaluates whether image classifiers can reject unfamiliar cashew pest and disease conditions while maintaining reliable known-class classification.

The proposed contribution is a duplicate-aware comparison across withheld-condition scenarios under known-only threshold selection. It is an empirical comparison, not a claim of a new algorithm or absolute novelty.

## Dataset and current evidence

| Class | Original images |
|---|---:|
| Anthracnose | 1,729 |
| Gummosis | 392 |
| Healthy | 1,368 |
| Leaf miner | 1,378 |
| Red rust | 1,682 |
| **Total** | **6,549** |

The original folder gumosis is normalized to gummosis without modifying images. The Kaggle exploration found 6,549 readable RGB images, zero decoding failures, one byte-identical duplicate group (two Red rust images), zero cross-label exact conflicts, and no EXIF metadata. See [exploration evidence](results/exploration/).

Source: [CCMT v1](https://data.mendeley.com/datasets/bwh3zbpkpv/1) · [Dataset DOI](https://doi.org/10.17632/bwh3zbpkpv.1) · [Data paper](https://doi.org/10.1016/j.dib.2023.109306).

## Experimental design (planned)

| Scenario | Held-out unknown | Known categories |
|---|---|---|
| E1 | Anthracnose | Gummosis, Healthy, Leaf miner, Red rust |
| E2 | Gummosis | Anthracnose, Healthy, Leaf miner, Red rust |
| E3 | Leaf miner | Anthracnose, Gummosis, Healthy, Red rust |
| E4 | Red rust | Anthracnose, Gummosis, Healthy, Leaf miner |

Planned architectures: ResNet18 and MobileNetV3-Small. Planned novelty scores: maximum softmax probability, entropy, maximum logit, energy and feature-prototype distance. Report AUROC, AUPR-unknown, OSCR, known macro F1, known acceptance and unknown rejection. Target-unknown samples must not be used for model fitting, tuning or calibration; thresholds are fitted only on known validation data.

The Gummosis contact sheet shows bark/trunk imagery, unlike the sampled Healthy and Leaf miner leaves. Report its results separately and consider a leaf-only sensitivity analysis after organ screening.

See [research protocol](docs/research_protocol.md) and [experiment log](docs/experiment_log.md).

## Reproduce the current stage

### Kaggle

1. Run Notebook 00 or reuse the verified raw archive at /kaggle/working/ccmt_data/Raw Cashew.zip.
2. Run Notebook 01 and 02A in order in the same session, or attach the raw archive and manifest to a later notebook and adjust its configuration paths.
3. Save the raw-only archive as a private Kaggle dataset if needed across sessions. Internet is needed only for download; no GPU yet.

### Local Jupyter

From the repository root:

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
~~~

On Windows, activate with .venv\\Scripts\\activate. Notebook 00 can reuse data/raw/CCMT.zip or data/raw/Raw Cashew.zip; enable DOWNLOAD_FULL explicitly if neither exists. Local generated evidence is in outputs/. No dataset or weights are committed.

## Notebook roadmap

| Stage | Status |
|---|---|
| 00 — Dataset preparation | Implemented; original extraction completed |
| 01 — Dataset exploration | Completed in Kaggle; clean source copy included |
| 02A — Near-duplicate screening | Implemented; real dataset run pending |
| 02B — Visual review/grouping | Planned |
| 03 — Group-aware open-set partitions | Planned |
| 04 — Baseline training | Planned |
| 05 — Open-set scoring | Planned |
| 06 — Statistical evaluation | Planned |
| 07 — Final results | Planned |

## Limitations and responsible interpretation

Duplicate-aware grouping cannot guarantee independent specimens or farms without identifiers. Model performance is not yet available. Within-dataset holdout evaluation does not establish performance on Tanzanian farms or actual novel pathogens. Rejection is not a diagnosis. Gummosis organ-type bias must be discussed. The literature gap is a candidate empirical gap, not an assertion of being first.

## References

- Mensah et al. (2023). CCMT: Dataset for crop pest and disease detection. Data in Brief, 49, 109306. https://doi.org/10.1016/j.dib.2023.109306
- Hendrycks & Gimpel (2017). A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks. https://arxiv.org/abs/1610.02136
- Liu et al. (2020). Energy-based Out-of-distribution Detection. https://arxiv.org/abs/2010.03759
- Vaze et al. (2022). Open-Set Recognition: A Good Closed-Set Classifier Is All You Need? https://www.robots.ox.ac.uk/~vgg/research/osr/

## Licensing

CCMT is distributed under CC BY 4.0; follow the original repository's terms and attribution. No code license selected yet. Choose one before public release. The dataset is not redistributed in this repository.
