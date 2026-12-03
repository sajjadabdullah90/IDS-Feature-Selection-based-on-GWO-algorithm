# Intrusion Detection Using GWO and MBGWO Feature Selection

A reproducible notebook-based experiment for binary network intrusion detection using the **NF-ToN-IoT V2** dataset. The project adapts the original Grey Wolf Optimization (GWO) / binary GWO feature-selection approach to the NF-ToN-IoT flow dataset and compares a full-training-data **Linear SVM (LinearSVC)** with **Random Forest** using the same MBGWO-selected features.

> **Current deliverable:** one final Google Colab/Jupyter notebook (the dataset is obtained separately from its official source). The earlier KDD notebooks, datasets, screenshots, and experiment drafts have been removed from this fork's default branch to keep the submission focused. The original project remains available in the upstream repository linked below.

## Open the final notebook

- **[View the final notebook on GitHub](ton-iot-mbgwo/notebooks/IDS_Feature_Selection_MBGWO_Full_Training_Data_Experiment.ipynb)**
- **[Open directly in Google Colab](https://colab.research.google.com/github/sajjadabdullah90/IDS-Feature-Selection-based-on-GWO-algorithm/blob/main/ton-iot-mbgwo/notebooks/IDS_Feature_Selection_MBGWO_Full_Training_Data_Experiment.ipynb)**

## Project workflow

1. Load and inspect the prepared NF-ToN-IoT V2 CSV.
2. Explore dataset structure, descriptive statistics, missing values, duplicates, class distribution, and feature relationships.
3. Clean the data and separate the binary target:
   - `Label = 0`: benign traffic
   - `Label = 1`: attack traffic
4. Exclude target/metadata fields (`Label`, `Attack`) and raw source/destination IP addresses from the model features.
5. Create stratified training, validation, and held-out test partitions.
6. Fit imputation, scaling, and encoding on training data only.
7. Apply the teacher-style GWO and modified binary GWO (MBGWO) feature-selection methods. The optimizer evaluates candidate subsets using bounded training/validation search samples.
8. Train LinearSVC and Random Forest on **all rows in the training partition**, using the same MBGWO-selected feature subset.
9. Evaluate both classifiers on the same untouched test partition using accuracy, balanced accuracy, precision, recall, F1-score, false-positive/false-negative rates, confusion matrices, and runtime.
10. Plot optimizer convergence, selected-feature counts, model metrics, and confusion matrices. The final notebook generates a run-specific conclusion from the executed results.

## Dataset

- **Dataset:** NF-ToN-IoT V2
- **Source:** [University of Queensland — Network Intrusion Detection datasets](https://staff.itee.uq.edu.au/marius/NIDS_datasets/)
- **Prepared input expected by the notebook:** `NF-ToN-IoT-V2_5_percent.csv`
- **Dataset size in the saved run:** 847,019 input rows before cleaning.

The dataset CSV is not committed to this repository. Obtain the dataset from its official source and prepare the same CSV used by the notebook. In Google Drive, the notebook currently expects:

```text
/content/drive/MyDrive/Colab Notebooks/NF-ToN-IoT-V2_5_percent.csv
```

If your file is stored elsewhere, update `DATA_PATH` in the dataset-loading cell.

## Experimental design

The saved notebook run uses a stratified 80/20 train/test split, followed by an 80/20 train/validation split of the training partition. Preprocessing is fitted only on the training partition. The test set is held out until final evaluation.

**Full-training-data clarification:** “Full training data” means every record in the training partition is used to fit the final classifiers. The test partition remains separate and is never added to model training.

The GWO/MBGWO fitness search is intentionally bounded to at most 4,000 training and 2,000 validation records per candidate evaluation to keep repeated optimization evaluations computationally manageable.

### Important SVM distinction

The final full-data classifier is **LinearSVC (linear kernel)**, selected for scalability with the complete training partition. The feature-selection fitness function uses an **RBF-kernel SVC** on the bounded search subset. This distinction is documented in the notebook and must be considered when interpreting the experiment. The final LinearSVC and Random Forest models are compared fairly against each other because they use the same selected features, training rows, and held-out test rows.

## Results from the saved notebook execution

The following values are taken from the latest saved execution outputs currently stored in the notebook. Runtimes may vary between Colab sessions and hardware.

### Feature selection

| Method | Selected features | Validation balanced accuracy |
|---|---:|---:|
| GWO | 39 / 41 | 0.8491 |
| MBGWO | 30 / 41 | 0.8266 |

MBGWO selected 9 fewer features than GWO. It retained 30 of 41 transformed candidate features (approximately 26.83% feature reduction).

### Final classifier comparison

| Metric | LinearSVC | Random Forest |
|---|---:|---:|
| Accuracy | 0.7822 | 0.9902 |
| Balanced accuracy | 0.7876 | 0.9889 |
| Precision | 0.8761 | 0.9911 |
| Recall | 0.7683 | 0.9936 |
| F1-score | 0.8187 | 0.9924 |
| False positive rate | 0.1932 | 0.0158 |
| False negative rate | 0.2317 | 0.0064 |
| False negatives | 25,118 | 697 |
| False positives | 11,783 | 963 |
| Training time (seconds) | 21.47 | 299.60 |

In this saved run, Random Forest achieved stronger test metrics and fewer false negatives/false positives, while LinearSVC trained substantially faster. For an intrusion detection system, false negatives are especially important because they represent attacks missed by the detector. These results are specific to the prepared 5% dataset sample and this train/test split; they should not be presented as performance on the entire original NF-ToN-IoT dataset.

## How to run

1. Open the notebook using the Google Colab link above.
2. Connect Google Drive when prompted.
3. Place `NF-ToN-IoT-V2_5_percent.csv` at the configured path, or edit `DATA_PATH`.
4. Select **Runtime → Run all**.
5. Review the generated metrics, plots, and automatically generated conclusion after execution.

The notebook uses Python and common data-science libraries: NumPy, pandas, Matplotlib, Seaborn, SciPy, and scikit-learn. A Colab Python runtime is recommended because the final Random Forest is trained on the complete training partition and can require several minutes and substantial memory.

## Repository structure

```text
.
├── README.md
└── ton-iot-mbgwo/
    └── notebooks/
        └── IDS_Feature_Selection_MBGWO_Full_Training_Data_Experiment.ipynb
```

## Source acknowledgement

This work is adapted from the original [IDS Feature Selection based on GWO Algorithm repository](https://github.com/ahmedyounis1st/IDS-Feature-Selection-based-on-GWO-algorithm). The original repository contains the source implementation and its earlier KDD/NSL-KDD experiments. This fork adapts the workflow for NF-ToN-IoT V2 and documents the dataset-specific changes in the notebook.

Dataset source: [NF-ToN-IoT / NIDS datasets — University of Queensland](https://staff.itee.uq.edu.au/marius/NIDS_datasets/).

## Limitations

- The experiment uses a prepared 5% sample rather than the complete NF-ToN-IoT V2 corpus.
- GWO/MBGWO fitness is estimated on bounded search subsets, not the entire training/validation partitions.
- The task is binary benign-versus-attack classification; attack-family classification is not performed.
- The optimizer uses a small population and iteration budget for computational feasibility.
- Runtime depends on the Colab hardware/runtime allocation.
- The final LinearSVC and feature-selection RBF-SVC are different SVM variants, as described above.
