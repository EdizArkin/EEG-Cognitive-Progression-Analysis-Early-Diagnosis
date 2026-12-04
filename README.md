# EEG Cognitive Progression Analysis & Early Diagnosis

A machine-learning pipeline that uses **resting-state EEG/ERP features** to detect **Mild Cognitive Impairment (MCI)** and predict its progression.

[![Paper](https://img.shields.io/badge/IEEE%20ICHORA%202026-10.1109%2FICHORA69329.2026.11537187-00629B)](https://doi.org/10.1109/ICHORA69329.2026.11537187)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![MNE](https://img.shields.io/badge/MNE--Python-topomaps%20%26%20cluster%20tests-1E4E8C)
[![Data](https://img.shields.io/badge/data-Harvard%20Dataverse-lightgrey)](https://doi.org/10.7910/DVN/GDGIVG)

This repository holds the code for the paper *"AI-Driven Brain Signal Analysis for Early Detection and Diagnosis of Neurological Disorders"* (IEEE ICHORA 2026, oral presentation). It covers the full workflow, from integrating behavioural and EEG tables to diagnosis and prognosis models with interpretability analysis. The models use the dataset's **pre-extracted EEG/ERP features**. No raw-signal processing is done.

## Research questions

| | Question | Approach |
|---|---|---|
| **RQ1** | Can ML models predict MCI **prognosis**, i.e. whether a subject improves or worsens between visits? | Longitudinal model, Δ-based progression labels, LOOCV |
| **RQ2** | Can ML models **diagnose** MCI, i.e. separate healthy controls from MCI? | Baseline model, stratified 5-fold CV |
| **RQ3** | Which brain factors are associated with progression, and in which direction? | Feature ranking, t-SNE, parallel coordinates, MNE topomaps |

## Key results

| Task | Data | Best model | Validation | Accuracy (95% bootstrap CI) | Chance |
|---|---|---|---|---|---|
| **Diagnosis**: HC vs. MCI | 82 subjects, 572 features | XGBoost | stratified 5-fold CV | **87.92 % ± 6.71 %** | 53.7 % |
| **Prognosis**: progression vs. regression | 47 subjects × 2 visits | KNN (SelectKBest, k = 10) | leave-one-out | **61.51 % ± 13.86 %** | 50.0 % |

<details>
<summary>Full benchmark tables</summary>

**Baseline diagnosis** (5-fold stratified CV)

| Model | Accuracy ± 95 % CI |
|---|---|
| XGBoost | 87.92 % ± 6.71 % |
| Decision Tree | 83.11 % ± 7.93 % |
| Random Forest | 81.76 % ± 8.54 % |
| SVM | 80.29 % ± 7.94 % |
| Logistic Regression | 79.58 % ± 9.15 % |
| KNN | 79.42 % ± 9.15 % |
| Naive Bayes | 78.15 % ± 8.56 % |

**Longitudinal prognosis** (LOOCV)

| Model | Accuracy ± 95 % CI |
|---|---|
| KNN | 61.51 % ± 13.86 % |
| SVM | 59.55 % ± 12.77 % |
| Logistic Regression | 53.29 % ± 13.83 % |
| XGBoost | 51.07 % ± 13.83 % |
| Decision Tree | 48.73 % ± 14.90 % |
| 1D CNN | 44.68 % ± 13.83 % |
| Naive Bayes | 36.21 % ± 13.83 % |
| Random Forest | 35.91 % ± 12.77 % |

The CIs come from a non-parametric bootstrap with 1,000 resamples. Pairwise McNemar tests on out-of-fold predictions show XGBoost significantly better than Naive Bayes only (p = 0.039). Its differences from the other models are not significant.

</details>

### Main findings

- **Parietal and central biomarkers.** CVT_LPP features at Pz, C3, C4 and O1 are the strongest predictors. This matches the literature on early cortical disruption in MCI.
- **Δ-based progression labels.** Progression is defined from the change in MCI score between visits, not from crossing a diagnostic threshold. This captures sub-clinical change. The two labelling schemes agree on only 27.7 % of subjects.
- **Simple models win with very few samples.** With 47 subjects and 1,799 features, KNN on 10 selected features beats XGBoost, Random Forest and a 1D CNN for prognosis.
- **Leakage control.** Outcome columns and the MRI hippocampal-volume feature are removed, so the models learn from EEG/ERP alone. Imputation, scaling and feature selection are fit inside each CV fold with scikit-learn `Pipeline`.

**Limitations:** The cohort is small and comes from a single dataset, and there is no external validation. Results should be read as a pilot study, not as a clinical tool.

## Pipeline

Run the notebooks in this order:

| # | Notebook | What it does |
|---|---|---|
| 1 | `integratedDataPreparation.ipynb` | Merges baseline and longitudinal tables with MCI scores. Builds the diagnosis label and the Δ-based progression label. |
| 2 | `eda.ipynb` | Missingness, target distributions, correlations, MCI-score trajectories, **MNE-Python** topographic maps and cluster-based permutation tests (HC vs. MCI) |
| 3 | `preprocessing.ipynb` | Leakage removal, wide-format transformation (`_V1` / `_V2` / `_Diff`), KNN imputation, scaling |
| 4 | `model.ipynb` | Model benchmarks, final XGBoost (diagnosis) and KNN (prognosis) models, feature ranking, t-SNE, parallel coordinates, 1D CNN baseline |
| 5 | `modelStatistics.ipynb` | Bootstrap confidence intervals, McNemar tests |

```
├── data/
│   ├── raw/          # original tables from Harvard Dataverse (.xlsx)
│   ├── integrated/   # merged baseline + longitudinal data
│   └── processed/    # model-ready features
├── *.ipynb           # pipeline notebooks (see table above)
├── requirements.txt
├── DATA_CREDIT.md
└── LICENSE
```

## Quick start

```bash
git clone https://github.com/EdizArkin/EEG-Cognitive-Progression-Analysis-Early-Diagnosis.git
cd EEG-Cognitive-Progression-Analysis-Early-Diagnosis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

The data is included under `data/`, so the notebooks run as soon as you clone the repo.

## Dataset

Meghdadi, Amir, 2024, *Longitudinal EEG and ERP biosignatures of MCI*, Harvard Dataverse, V1 ([doi:10.7910/DVN/GDGIVG](https://doi.org/10.7910/DVN/GDGIVG)). The baseline set has 82 subjects (44 HC / 38 MCI). The longitudinal set has 47 subjects with two visits each. See [`DATA_CREDIT.md`](DATA_CREDIT.md) for the acknowledgement and terms of use.

## Citation

```bibtex
@inproceedings{kobak2026eeg,
  title     = {AI-Driven Brain Signal Analysis for Early Detection and Diagnosis of Neurological Disorders},
  author    = {Kobak, Ediz Ark{\i}n and others},
  booktitle = {2026 8th International Congress on Human-Computer Interaction, Optimization and Robotic Applications (ICHORA)},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/ICHORA69329.2026.11537187}
}
```

Please also cite the dataset if you use this code.

## Authors

Ediz Arkın Kobak, Ozgur Imer, Ali Berat Akoglu, Yagmur Dagdemir, Bahar Karadas, Sude Rudar, Kubranur Danisan and Serhat Uzunbayir, İzmir University of Economics.

## License

The code is released under the [MIT License](LICENSE). The data is used under the original Harvard Dataverse terms.