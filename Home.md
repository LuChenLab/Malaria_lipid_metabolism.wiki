# Welcome to the MRS wiki

MRS (**M**etabolism-related **R**anking **S**ystem) is an R package designed for gene prioritization in positive-unlabeled (PU) learning settings. It integrates PU-learning, model comparison, ablation-based feature selection, and final model tuning to identify candidate genes from positive-only data.

Some jargons  
* PU learning: Positive-unlabeled learning, a machine learning framework for binary classification with only positive labels and unlabeled data.  
* Spy strategy: A method to estimate class prior and identify reliable negatives using injected positive samples.  
* Ablation: A technique to evaluate feature importance by systematically removing features.  

## General introduction  
MRS applies a PU-learning pipeline to estimate reliable negative samples from a set of known positive genes. The $i$ th classification model is evaluated using metrics including AUROC, AUPRC, F1, and MCC. Users can choose from multiple models (XGBoost, Random Forest, SVM, etc.) and optionally perform feature ablation. The final model is fine-tuned and visualized using ROC and PR curves. The pipeline is modular, reproducible, and tailored for gene prioritization tasks under limited positive labels.

## Examples  
* [MRS toy example (simulated dataset)](MRS-toy-example-(simulated-dataset))

## Questions  
Visit [issues](https://github.com/YourUsername/MRS/issues) or contact [@YourName](https://github.com/YourName) regarding issues.
