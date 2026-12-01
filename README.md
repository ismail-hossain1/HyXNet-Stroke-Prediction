# HyXNet-Stroke-Prediction

Official implementation of **HyXNet**, an explainable hybrid ensemble framework for brain stroke risk prediction with class-imbalance handling, SHAP and LIME explainability, external dataset validation, and an interactive Streamlit deployment interface.

## Repository Structure

| File | Description |
| :--- | :--- |
| `Brain Stroke Preprocessing.ipynb` | Initial dataset loading, inspection, basic cleaning, and missing-value handling. |
| `Brain Stroke Preprocessing part 2.ipynb` | Data cleaning, exploratory data analysis (EDA), stratified train/validation/test splitting, and saving split/metadata artifacts. |
| `Baseline Model (Brain Stroke).ipynb` | Training-fitted preprocessing (imputation, encoding, scaling), class-imbalance handling, and evaluation of baseline machine learning models. |
| `Proposed Model(Brain Stroke).ipynb` | Construction, weight/threshold optimization, evaluation, and SHAP/LIME explainability of **HyXNet**. |
| `hyxnet_without_smote.ipynb` | Ablation experiment evaluating **HyXNet** without SMOTETomek class balancing. |
| `External Dataset Validation.ipynb` | Cross-dataset generalization and evaluation on an independent external brain stroke dataset. |
| `Runtime_Complexity_Analysis.ipynb` | Computational cost and execution/runtime complexity analysis across models. |
| `HyXNet Deployment.ipynb` | Interactive prototype and deployment workflow using Streamlit. |

## Datasets

* **Primary Dataset:** Public cerebral stroke dataset curated by Liu et al. (available via Mendeley Data / Kaggle).
* **External Validation Dataset:** Public Brain Stroke Prediction dataset curated by Akbasli (available via Kaggle).

*(Note: Please download the datasets directly from their respective public repositories and update local file paths as needed before running the notebooks.)*

## Getting Started

## Getting Started

1. Clone the repository:

   ```bash
   git clone [https://github.com/ismail-hossain1/HyXNet-Stroke-Prediction.git](https://github.com/ismail-hossain1/HyXNet-Stroke-Prediction.git)
   cd HyXNet-Stroke-Prediction
   ```

2. Install dependencies and open the notebooks in order starting with preprocessing and splitting (`Brain Stroke Preprocessing part 2.ipynb` / `01_Preprocessing_and_Splitting.ipynb`), followed by baseline and proposed model training.
