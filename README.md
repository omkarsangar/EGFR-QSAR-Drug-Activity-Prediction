EGFR Drug Activity Prediction Using Machine Learning

Project Overview

This project develops an exploratory QSAR-based Machine Learning model to predict EGFR inhibitor activity using molecular descriptors obtained from ChEMBL bioactivity data.

The study uses Random Forest Regression to predict pChEMBL values from six molecular descriptors.

Target Information

- Target: Epidermal Growth Factor Receptor (EGFR)
- ChEMBL Target ID: CHEMBL203
- Activity endpoint: IC50
- Prediction endpoint: pChEMBL
- Dataset: ChEMBL

Molecular Descriptors

Six molecular descriptors were used:

- Molecular Weight (MolWt)
- LogP
- Hydrogen Bond Donors (HBD)
- Hydrogen Bond Acceptors (HBA)
- Topological Polar Surface Area (TPSA)
- Rotatable Bonds

Methodology

1. EGFR bioactivity data collection from ChEMBL.
2. Data cleaning and preprocessing.
3. Molecular descriptor calculation using RDKit.
4. Dataset preparation and compound-level aggregation.
5. Random Forest Regression.
6. Random train-test split evaluation.
7. Murcko scaffold-based validation.
8. Hyperparameter tuning using GroupKFold.
9. Final model evaluation and prediction export.

Model Performance

Random Split

- MAE: 0.763
- RMSE: 1.025
- R²: 0.406

Final Scaffold Test

- MAE: 1.024
- RMSE: 1.274
- R²: 0.014

## Model Visualization

### Final Scaffold Test: Actual vs Predicted

![EGFR QSAR Scaffold Test](EGFR_QSAR_Scaffold_Test.png)

The plot shows the difference between actual and predicted pChEMBL values for unseen chemical scaffolds.

Key Findings

The model performed better on a random split than on scaffold-based validation. This suggests limited generalization to chemically distinct, unseen scaffolds.

Hyperparameter tuning did not substantially improve scaffold test performance.

Limitations

- The dataset contains a limited number of unique compounds.
- Only six molecular descriptors were used.
- Scaffold-based predictive performance was weak.
- The model is exploratory and is not validated for real-world drug discovery decisions.

Tools & Technologies

Python, Google Colab, RDKit, Pandas, NumPy, Scikit-learn, Matplotlib, ChEMBL.

Project Goal

To explore the application of machine learning and molecular descriptors in computational drug discovery and EGFR inhibitor activity prediction.

Note: This is an educational and exploratory QSAR project, not an experimentally validated drug activity prediction system.
