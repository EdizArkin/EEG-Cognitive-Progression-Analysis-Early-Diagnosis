# EEG-Cognitive-Progression-Analysis-Early-Diagnosis

**Machine-learning pipeline for the early detection (diagnosis) and prognosis tracking of Mild Cognitive Impairment (MCI) from pre-extracted resting-state EEG and ERP features.**

📄 Paper: E. A. Kobak *et al.*, *AI-Driven Brain Signal Analysis for Early Detection and Diagnosis of Neurological Disorders*, **IEEE ICHORA 2026** (oral presentation) — [doi:10.1109/ICHORA69329.2026.11537187](https://doi.org/10.1109/ICHORA69329.2026.11537187)

---

## Key results

| Task | Data | Best model | Validation | Result |
|---|---|---|---|---|
| **Diagnosis** — Healthy Control vs. MCI | 82 subjects (baseline) | XGBoost | stratified k-fold CV | **87.92% ± 6.71%** accuracy |
| **Prognosis** — cognitive progression | 94 longitudinal observations | KNN | leave-one-out | **61.51% ± 13.86%** accuracy |

- Works on the dataset's pre-extracted EEG/ERP features (622 spectral and temporal features after cleaning and integration); no raw-signal processing is performed
- Data pipeline in Python (pandas, NumPy, scikit-learn); MNE-Python is used for topographic mapping and cluster-based permutation tests
- Interpretability analysis (feature importance, t-SNE, parallel coordinates) points to **parietal and central** EEG biomarkers
- A simple 1D CNN is included as a comparison for the prognosis task, with bootstrap confidence intervals

**Limitations:** the cohort is small (82 subjects), so fold-to-fold variance is high and results should be read as exploratory rather than clinical-grade.

## Pipeline

Run the notebooks in this order:

| # | Notebook | What it does |
|---|---|---|
| 1 | `integratedDataPreparation.ipynb` | Merges baseline and longitudinal tables with MCI scores; builds the binary diagnosis label and the progression attribute |
| 2 | `eda.ipynb` | Data quality, missingness patterns, distributions |
| 3 | `preprocessing.ipynb` | Cleaning, wide-format transformation, KNN imputation, encoding/scaling, feature selection and PCA |
| 4 | `model.ipynb` | Model benchmarks, final diagnosis (XGBoost) and prognosis (KNN) models, interpretability analysis, 1D CNN comparison |
| 5 | `modelStatistics.ipynb` | Statistical evaluation and confidence intervals of the final models |

```
├── data/
│   ├── raw/          # original tables from Harvard Dataverse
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

## Dataset

Meghdadi, Amir, 2024, *Longitudinal EEG and ERP biosignatures of MCI*, Harvard Dataverse, V1 — [doi:10.7910/DVN/GDGIVG](https://doi.org/10.7910/DVN/GDGIVG). See `DATA_CREDIT.md` for the full acknowledgement and licence conditions.

## Citation

If you use this code, please cite the paper above and the dataset.

```bibtex
@inproceedings{kobak2026eeg,
  title     = {AI-Driven Brain Signal Analysis for Early Detection and Diagnosis of Neurological Disorders},
  author    = {Kobak, Ediz Ark{\i}n and others},
  booktitle = {8th International Congress on Human-Computer Interaction, Optimization and Robotic Applications (ICHORA)},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/ICHORA69329.2026.11537187}
}
```

## License

Code: MIT (see `LICENSE`). Data: under the original Harvard Dataverse terms.