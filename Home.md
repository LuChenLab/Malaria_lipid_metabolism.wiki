# Welcome to the MRS wiki

MRS (**M**etabolism-**R**elated **S**core, version 2.0.0) is an R package designed for gene prioritization in positive-only scenarios using **Spy-based positive-unlabeled (PU) learning**. Given a feature matrix and a list of positive genes, a single call to `MRS_pipeline()` runs the full locked pipeline: leakage-safe data splitting, reliable negative identification, ablation-first feature selection, and final XGBoost tuning with candidate scoring.

Some jargons  
* PU learning: Positive-unlabeled learning is a machine learning framework for binary classification using only positive and unlabeled data. MRS adopts a Spy-based mehtod, which injects a small fraction of positive samples into the unlabeled set ("spies") to estimate the class prior and identify reliable negatives.  
* Ablation-first feature selection: A technique that ranks features by importance with a base model, then scores top-K feature subsets by cross-validation to choose the best K.

## General introduction  
The MRS package provides a robust machine learning framework for gene classification in datasets containing only positive samples. It is built upon the well-established [caret](https://github.com/topepo/caret) infrastructure with XGBoost as the final classifier, enabling flexible modeling, cross-validation, and performance evaluation. 

Originally developed to prioritize metabolism-related genes in *Plasmodium falciparum*, MRS implements a semi-supervised learning pipeline centered around the Spy PU-learning strategy. This approach identifies reliable negative samples from unlabeled data, enabling accurate classifier training without known negatives.

The MRS 2.0.0 pipeline is leakage-safe by design — the train/test split is locked first and the test partition is never touched during model development:  
1. Stratified 70/30 train/test split locked first (internal default seed).
2. Global-median imputation of missing feature values.
3. Spy-based PU learning (with inner grid search over spy ratio and threshold) to identify reliable negatives from the unlabeled genes, fitted on the training partition only.
4. Ablation-first feature selection with base XGBoost (feature importance → top-K subsets scored by 10-fold CV → best K).
5. Full XGBoost hyperparameter tuning on the selected features, followed by candidate scoring and ranking.

In the reference example bundled with the package (K4C3_GO: 24 positive genes, 177 conserved candidates, package default seed), the pipeline selects K = 15 features and recovers the target gene **CAP (PF3D7_1368000)** at **rank 6** in the reference environment (R 4.0.2, caret 6.0-90).

While designed for gene prioritization tasks, MRS is broadly applicable to other binary classification problems where only positive labels are available. It is particularly suitable for biological, clinical, and high-throughput screening scenarios involving semi-supervised data constraints.

## Examples  
* [MRS example on *Plasmodium falciparum* data](https://github.com/LuChenLab/Malarialipidmetabolism/blob/main/MRS_Package/Tutorial.md)

## Questions  
Visit [issues](https://github.com/LuChenLab/Malarialipidmetabolism/issues) or contact [@yang-qingxin](https://github.com/yang-qingxin) regarding issues.
