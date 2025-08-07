Welcome to the MRS wiki
MRS (Metabolism-related Ranking System) is an R package designed for gene prioritization in positive-unlabeled (PU) learning settings. It integrates PU-learning, model comparison, ablation-based feature selection, and final model tuning to identify candidate genes from positive-only data.

Some jargons

PU learning: Positive-unlabeled learning, a machine learning framework for binary classification with only positive labels and unlabeled data.

Spy strategy: A method to estimate class prior and identify reliable negatives using injected positive samples.

Ablation: A technique to evaluate feature importance by systematically removing features.

General introduction
MRS applies a PU-learning pipeline to estimate reliable negative samples from a set of known positive genes. It supports multiple classification models (e.g., XGBoost, Random Forest, SVM) and evaluates them using train/test performance metrics including AUROC, AUPRC, F1, and MCC. An optional ablation module enables interpretation of feature contributions. The final step involves hyperparameter tuning and visualization of model performance. The package is modular and easily extensible to various gene scoring tasks.

Examples
MRS toy example (simulated dataset)

Questions
Visit [issues](https://github.com/YourUsername/MRS/issues) or contact [@YourName](https://github.com/YourName) regarding issues.
