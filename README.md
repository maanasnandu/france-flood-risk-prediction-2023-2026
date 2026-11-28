# France Flood & Wildlife Triage (1982–2026)

Tried predicting 2023-2026 Flood Risk across **34,483 French Communes** using historical disaster, rainfal and biodiversity data to aid wildlife rescue teams.

## Key Findings:
* **Targeting Top 20%:** Deployin rescue teams to just the **top 20% highest-risk prone communes** could capture **50% of all actual 2023-2026 floods**.

* **10/10 hotspot precision:** Among the top 10 highest risk prone communes with recorded threatened wildlife species in the unseen/hidden test set (incluing Saint-Paul in La Réunion, Marseille, and Grasse), Model predicted **10 out of 10 actually flooded** between 2023 and 2026.

![Cumulative Gains Curve](images/cumulative_gains.png)

## About Data 
Data is sourced from **Animalert's Flood & Fauna Open Dataset** ('https://www.data.gouv.fr/datasets/eaux-faune-inondations-et-biodiversite-en-france-1982-2026')

Combined 4 raw CSV tables (`communes-inondations`, `communes-par-crue`, `especes-par-crue`, and `contexte-hydro`).

1. I strictly limited the historical records at **January 1, 2023**.Features were engineered strictly from **1982–2022** floods to predict whether a commune would flood in **2023–2026** 

2. Because rainfall and species were only logged for major floods (~70% `NaN` across all communes), missingness was captured via a binary flag (`flag_major_flood_history`) before train-only median/zero imputation and 99th-percentile outlier capping.


## Model Training and Benchmark (80/20 stratified split for fairness)

**Logistic Regression** with `class_weight='balanced' achieved **0.8011 Train AUC** and **0.7839 Test AUC** It
outperformed tree-based ensembles on Test AUC with minimal overfitting, handling sparse `departement` one-hot encodings cleanly while prioritizing recall for disaster triage.



How to Run
1. Download the 4 CSV files from [Animalert Flood & Fauna](https://animalert.app/en/research/flood-and-fauna#telechargements) (Etalab Open Licence 2.0) and place them in a `data/` folder.
2. Install dependencies: `pip install pandas numpy scikit-learn matplotlib kds`
3. Run `src/data_source.ipynb`.