# EGFR Inhibitor Activity Prediction with Interpretable ML

**TL;DR:** Predicted pIC50 of 5,588 EGFR inhibitors from molecular structure (Morgan fingerprints + XGBoost / Random Forest). Scaffold-split R² = 0.44, versus 0.68 with a random split. SHAP highlighted substructures consistent with known EGFR inhibitor motifs.

## Data
- Source: chEMBL, target CHEMBL203 (EGFR)
- Filters: IC50, nM, relation "=", biochemical assays only, no data-validity flags
- Duplicate molecules merged by median; IC50 converted to pIC50
- Final dataset: 5,588 molecules ('egfr_clean.csv')

## Method
- Features: Morgan fingerprints (radius 2, 2048 bits)
- Split: scaffold split (80/20) to test generalization to unseen chemotypes
- Models: Random Forest, XGBoost, mean baseline

## Results
| Model | Split | R² | RMSE |
|---|---|---|---|
| XGBoost | Random | 0.68 | 0.68 |
| XGBoost | Scaffold | 0.44 | 0.94 |
| Random Forest | Scaffold | 0.47 | n/a |
| Mean baseline | Scaffold | -0.09 | 1.31 |

The gap between random (R² 0.68) and scaffold split (R² 0.44) shows that random splitting overestimates performance by letting structurally similar molecules leak across train and test.

![performance](model_performance.png)

## Interpretation (SHAP on XGBoost)
![shap summary](shap_summary.png)
![substructures](shap_substructures.png)

SHAP analysis highlighted Morgan bits that map to nitrogen-containing fused heteroaromatic rings and anilino-type NH linkers. These motifs are consistent with known EGFR kinase inhibitor scaffolds, suggesting the model captured medicinally relevant structure. Bits are hashed, shown molecules are representative examples, and these are model-learned associations, not causal claims.

## Limitations
- Scaffold split is a conservative evaluation, so R² is moderate.
- Predictions regress toward the mean at the extremes of pIC50.
- SHAP was computed on XGBoost because TreeExplainer is much faster on its shallow trees.

## Reproduce
Open the notebook in Colab and run all cells. Requires: rdkit, xgboost, shap, scikit-learn, pandas, numpy, matplotlib.

Data: ChEMBL (CC BY-SA 3.0).
