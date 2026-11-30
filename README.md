# MBGWO-Based Feature Selection for Network Intrusion Detection

A study using the **NF-ToN-IoT V2** dataset to evaluate a modified Binary Grey Wolf Optimizer (MBGWO) for feature selection and compare Support Vector Machine (SVM) and Random Forest (RF).

> **Status:** Setup and implementation in progress. No performance results are reported until experiments have been executed and verified.

## Objectives

1. Prepare NF-ToN-IoT V2 for binary intrusion detection.
2. Implement a binary Grey Wolf Optimizer baseline and document the proposed MBGWO modifications.
3. Select features using training data only and validation-based fitness.
4. Compare SVM and Random Forest on the same data partitions and selected features.
5. Report accuracy, precision, recall, F1-score, confusion matrices, selected-feature count, and runtime.

## Dataset

Source: [University of Queensland — NF-ToN-IoT datasets](https://staff.itee.uq.edu.au/marius/NIDS_datasets/)

- Target: `Label` (0 = benign, 1 = attack).
- `Attack` is attack-family metadata; exclude it from model inputs.
- IP address fields and other non-numeric fields need explicit preprocessing decisions.
- The dataset is not included in this repository. Download it from the source and keep local dataset files outside version control.

The initial development sample contains **847,019 rows**, with approximately **36.01% benign** and **63.99% attack** records. These are dataset statistics, not classifier results.

## Experimental safeguards

- Split the data before fitting preprocessing or feature selection.
- Fit imputers, encoders, and scalers on training data only.
- Use validation data for optimizer fitness and model selection.
- Keep the test set untouched until final evaluation.
- Use identical partitions and selected features for SVM and RF.
- Fix and record random seeds.
- Report class-sensitive metrics because the classes are imbalanced.

## Repository layout

```text
.
├── data/                 # Local datasets (not committed)
├── notebooks/            # Reproducible experiments
├── reference/            # Original implementation and reference material
├── results/              # Generated metrics and figures
├── requirements.txt
└── README.md
```

## Setup

Python 3.10+ is recommended.

```bash
pip install -r requirements.txt
```

Run notebooks in Google Colab or Jupyter after providing the dataset path.

## Academic integrity and AI-use note

The authors are responsible for understanding, adapting, executing, validating, and interpreting all code and results. Disclose AI assistance for brainstorming, explanations, or debugging according to the course instructions. Do not present unexecuted or unverified outputs as experimental findings.

## References

- NF-ToN-IoT V2: https://staff.itee.uq.edu.au/marius/NIDS_datasets/
- Mirjalili, S., Mirjalili, S. M., & Lewis, A. (2014). Grey Wolf Optimizer. *Advances in Engineering Software*, 69, 46–61. https://doi.org/10.1016/j.advengsoft.2013.12.007
