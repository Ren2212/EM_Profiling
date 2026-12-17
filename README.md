# An Explainable Machine Learning Approach to Profiling Entrepreneurial Mindset

This repository contains the MSc thesis project **An Explainable Machine Learning Approach to Profiling Entrepreneurial Mindset**, developed as part of the MSc in Computer Science and Engineering (AI & Algorithms) at the Technical University of Denmark (DTU).

The project explores how machine learning can model entrepreneurial-action inclination from five selected entrepreneurial mindset dimensions, and how Explainable AI (XAI) can make model predictions more interpretable.

**Project focus:** Applied Machine Learning, Predictive Modeling, Explainable AI (XAI), Interpretable Machine Learning, and Human-Centered AI.

## Project Overview

The notebook builds and evaluates binary classification models using questionnaire-based data. It compares Logistic Regression, Random Forest, and Gradient Boosting, tunes a Random Forest model using five-fold cross-validated grid search, and applies SHAP to examine the factors influencing predictions.

The aim is not to produce a definitive psychological assessment. The model provides an exploratory, data-driven profile based on selected input dimensions and the available dataset.

## Research Dimensions and Features

The model uses five input features:

| Dataset feature | Dimension represented |
| --- | --- |
| PBC | Proactiveness / perceived behavioural control |
| Innova | Innovativeness |
| Locus | Locus of control / resilience-related dimension |
| Risk | Risk-taking propensity |
| Intention | Entrepreneurial intention / self-efficacy-related dimension |

The target variable is Inclination, converted to a binary label for classification. The five input features are rescaled from their original seven-point scale to a 0–100 range.

The notebook assigns project-defined profile labels based on predicted probability:
- **High Entrepreneurial Mindset:** predicted probability of 0.6 or higher.
- **Emerging:** predicted probability below 0.6.

These labels and the probability threshold are interpretation choices for this project, not validated diagnostic categories.

## Machine Learning Workflow

The main implementation is in [EM_Profiling_ipynb_.ipynb](EM_Profiling_ipynb_.ipynb).

1. **Data loading and exploration** — reads Dataset.csv with pandas and examines its structure and descriptive statistics.
2. **Feature selection** — selects the five entrepreneurial mindset dimensions listed above.
3. **Preprocessing** — rescales the selected features to a 0–100 range.
4. **Target preparation** — converts Inclination into a binary classification target.
5. **Data splitting** — creates stratified training, validation, and test subsets with a fixed random seed.
6. **Model development** — trains and compares Logistic Regression, Random Forest, and Gradient Boosting.
7. **Model selection and tuning** — selects Random Forest and applies GridSearchCV with five-fold cross-validation, optimizing ROC-AUC.
8. **Evaluation** — evaluates the tuned model on the held-out test set using accuracy, ROC-AUC, and a classification report; the notebook also generates a confusion matrix and ROC curve.
9. **Prediction and profiling** — estimates class probabilities and assigns the project-defined profile labels.
10. **Feature analysis** — examines Random Forest feature importance.
11. **Explainability** — uses SHAP to explore global feature contributions and individual predictions.

## Explainable AI with SHAP

SHAP (SHapley Additive exPlanations) is used to investigate how model features contribute to predictions. The notebook includes:
- **SHAP summary plot** — shows the distribution and direction of feature contributions across observations.
- **SHAP bar plot** — summarizes global feature importance.
- **SHAP force plot** — illustrates how feature values contribute to an individual prediction.
- **SHAP waterfall plot** — breaks down feature contributions for a selected observation.

These visualizations support interpretation of the model beyond aggregate performance metrics.

## Repository Contents

```text
EM_Profiling/
├── An Explainable Machine Learning Approach to Profiling Entrepreneurial Mindset.pdf
├── EM_Profiling_ipynb_.ipynb
├── Dataset.csv
├── BFS
├── DFS.c
├── LCS.c
├── activty selection
├── insertion sort
├── merge sort
└── quick sort
```

| File | Description |
| --- | --- |
| [Thesis PDF](An%20Explainable%20Machine%20Learning%20Approach%20to%20Profiling%20Entrepreneurial%20Mindset.pdf) | Written thesis report |
| [Jupyter Notebook](EM_Profiling_ipynb_.ipynb) | Data processing, model training, evaluation, prediction, and SHAP explainability |
| [Dataset.csv](Dataset.csv) | Dataset used by the notebook |
| BFS, DFS.c, LCS.c | Additional C algorithm exercises |
| activty selection, insertion sort, merge sort, quick sort | Additional algorithm exercise files |

The C algorithm exercises are separate coursework materials included in this repository; they are not part of the entrepreneurial mindset profiling pipeline.

## Technologies

- **Python**
- **pandas** and **NumPy** — data handling and numerical operations
- **scikit-learn** — preprocessing, classification, model selection, and evaluation
- **SHAP** — model explainability
- **Matplotlib** — visualizations
- **Joblib** — saving the trained model and feature order
- **Jupyter Notebook / Google Colab** — interactive development environment

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Ren2212/EM_Profiling.git
cd EM_Profiling
```

### 2. Install the Python dependencies

```bash
python -m pip install pandas numpy scikit-learn joblib shap matplotlib
```

### 3. Run the notebook

Open EM_Profiling_ipynb_.ipynb in Jupyter Notebook, JupyterLab, or Google Colab.

The notebook currently reads the dataset from this Colab path:

```python
df = pd.read_csv("/content/Dataset.csv")
```

If running locally, change it to:

```python
df = pd.read_csv("Dataset.csv")
```

Then run the notebook cells in order. Dataset.csv is included in this repository.

## Generated Outputs

When the relevant notebook cells are executed, the workflow can produce:
- Model comparison results for Logistic Regression, Random Forest, and Gradient Boosting.
- Classification metrics and a test-set ROC curve.
- test_set_predictions.csv — test observations, true labels, predicted entrepreneurial-action likelihood, and profile label.
- Random Forest feature-importance values and plot.
- SHAP global and individual explanation plots.
- final_em_random_forest.pkl — serialized tuned Random Forest model.
- feature_order.pkl — serialized feature-name order.

These are generated outputs; they are not all stored in the repository by default.

## Reproducibility and Interpretation Notes

- The notebook uses fixed random seeds for its train/validation/test splits and model initialization to support repeatability.
- Reported performance depends on the dataset, split, preprocessing, and hyperparameter search.
- The five selected features are proxies for broader entrepreneurial mindset dimensions; they should not be interpreted as complete measures of a person's capabilities or potential.
- The 0.6 probability threshold is a project-defined rule for assigning profile labels, not a validated psychometric cut-off.
- SHAP explains the behavior of the fitted model; it does not establish causal relationships between features and entrepreneurial behavior.
- For rigorous reuse, verify data provenance, consent and privacy requirements, class balance, possible data leakage, and generalization to independent populations.

## Additional Algorithm Exercises

The repository also includes C implementations of breadth-first search, depth-first search, longest common subsequence, activity selection, and sorting exercises. These are retained as supplementary coursework examples and are independent of the MSc thesis notebook.

## License

No license is currently specified in the repository. Unless a license is added, the project remains subject to the applicable default copyright rules.
