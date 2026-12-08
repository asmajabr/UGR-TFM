\# Predictive Analysis of Software Quality Using Machine Learning (UGR-TFM)



\- \*\*Student:\*\* Asma Jaradat  

\- \*\*Supervisor:\*\* Manuel Capel Tuñón  

\- \*\*Program:\*\* Máster Universitario en Desarrollo de Software — Universidad de Granada  

\- \*\*Project Type:\*\* Type 1 — Practical Application Project (T1)



\## Repository Contents

\- \*\*Datasets (`data/`):\*\* NASA MDP / PROMISE software defect datasets (`PC1`, `JM1`, `KC1`, `KC2`).

\- \*\*Exploratory Notebooks (`notebooks/`):\*\* Initial data audit, structural complexity analysis (`loc`, `v(g)`, `branchCount`), and baseline Decision Tree evaluations.

\- \*\*Reports (`reports/`):\*\* Deliverable 1 — \*Dataset Characterisation Report\*.



\## Planned Next Steps

1\. Refactor exploratory notebooks into a unified, reproducible pipeline.

2\. Expand baseline comparisons across multiple classifiers (`DummyClassifier`, scaled `LogisticRegression`, `DecisionTreeClassifier).

3\. Evaluate class-imbalance strategies: `class\_weight='balanced'` on raw splits vs. training-only `SMOTE` (`imblearn.pipeline.Pipeline).



\# NASA-promise-dataset-repository

This repository contains 5 datasets, namely, KC1, JM1, CM1, KC2, PC1 in CSV and ARFF formats.

These datasets are used to train Software Defect Prediction Models.

All these datasets are obtained from the NASA promise dataset repository.



Link to the data repository - http://promise.site.uottawa.ca/SERepository/datasets-page.html

