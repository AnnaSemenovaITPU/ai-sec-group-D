# IoT Intrusion Detection — AI Security Group Project

**Group:** D  
**Institution:** IT Park University (ITPU)  
**Programme:** Master's Programme  
**Project:** Build, Attack, Defend and Explain an AI Security Detector  
**Deadline:** 20 January 2027, 23:59 (Tashkent time)  
**Status:** In progress — Baseline completed (1 January 2027)

## 1. Problem and Dataset

### 1.1 Problem Statement

Internet of Things (IoT) devices introduce security risks
that require effective network intrusion detection.

This project investigates machine learning-based binary
classification of normal and malicious IoT network traffic,
with a focus on detection performance, adversarial robustness,
explainability and security compliance.

### 1.2 Dataset

- Dataset: RT-IoT2022
- Source: UCI Machine Learning Repository
- Dataset ID: 942
- URL: https://archive.ics.uci.edu/dataset/942
- Original target: Attack_type
- Classification task: Binary classification
- Target encoding: Normal = 0, Attack = 1

| Dataset Characteristic | Original Dataset | Cleaned Dataset |
|---|---:|---:|
| Observations | 123,117 | 117,911 |
| Features | 83 | 82 |
| Normal traffic | 12,507 | 12,011 |
| Attack traffic | 110,610 | 105,900 |
| Missing values | 0 | 0 |
| Infinite values | 0 | 0 |

Normal traffic includes MQTT_Publish, Thing_Speak and Wipro_bulb. The remaining nine observed traffic classes are mapped to Attack.

The cleaned dataset remains imbalanced, with approximately 89.81% attack traffic and 10.19% normal traffic. This imbalance is considered when interpreting model performance.

The raw dataset is retrieved directly from UCI and is not stored in the repository.

## 2. Methodology

### 2.1 Data Preparation

The dataset was retrieved using the ucimlrepo package and examined for missing values, infinite values, duplicate observations, conflicting labels and constant features.

The following cleaning steps were performed:

- Removed 107 observations with identical features but conflicting binary labels.
- Removed 5,099 duplicate observations after resolving label conflicts.
- Removed one constant feature (bwd_URG_flag_count).
- Retained 117,911 observations and 82 input features.
- Applied a stratified 80/20 train-test split with random_state=42.

| Data Partition | Observations |
|---|---:|
| Training set | 94,328 |
| Test set | 23,583 |
| Total | 117,911 |

Exact duplicate removal was performed before splitting to reduce the risk of duplicate-related data leakage.

### 2.2 Feature Preprocessing

The cleaned dataset contains 80 numerical and two categorical features (proto and service).

Categorical features were transformed using OneHotEncoder with handle_unknown="ignore". Numerical features were standardised for Logistic Regression and retained without scaling for Random Forest.

Both preprocessing pipelines produced 93 transformed features. Preprocessing was fitted exclusively on the training set.

No class balancing was applied.

### 2.3 Baseline Models

Two supervised machine learning models were trained:

- Logistic Regression: solver="lbfgs", max_iter=2000, random_state=42.
- Random Forest: n_estimators=100, random_state=42.

Both models were implemented using scikit-learn pipelines. No hyperparameter optimisation was performed.

### 2.4 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Macro F1-score
- Balanced accuracy
- Confusion matrix
- False positive rate
- False negative rate
- Per-class classification report

Precision, recall and binary F1-score use Attack (label 1) as the positive class.

All subsequent experiments must use the same held-out test set to ensure comparability.

### 2.5 Reproducibility

The dataset fingerprint, cleaning configuration, model parameters, software versions, exact train-test indices and transformed feature names are exported to results/metrics/.

These artifacts provide a common experimental reference for subsequent poisoning, defence and explainability experiments.

## 3. Threat Model

**Responsible:** Role 2

At least five threats will be identified using STRIDE
and MITRE ATLAS, with corresponding risk levels.

| Threat ID | Threat | STRIDE | MITRE ATLAS ID | Risk Level |
|---|---|---|---|---|
| Pending | | | | |

## 4. Experimental Results

### 4.1 Baseline Performance

**Responsible:** Role 1 — Anna Semenova

**Status:** Completed

| Model | Accuracy | Precision | Recall | F1-score | Macro F1 | Balanced Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9897 | 0.9953 | 0.9932 | 0.9942 | 0.9720 | 0.9760 |
| Random Forest | 0.9992 | 0.9993 | 0.9998 | 0.9996 | 0.9978 | 0.9968 |

The majority-class accuracy reference is 0.8981. Both models outperform this reference.

#### Error Analysis

| Model | TN | FP | FN | TP | Total Errors | FPR | FNR |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 2,303 | 99 | 145 | 21,036 | 244 | 0.0412 | 0.0068 |
| Random Forest | 2,387 | 15 | 4 | 21,177 | 19 | 0.0062 | 0.0002 |

#### Model Comparison

![Baseline Model Comparison](results/figures/baseline_model_comparison.png)

#### Confusion Matrices

**Logistic Regression**

![Logistic Regression Confusion Matrix](results/figures/logistic_regression_confusion_matrix.png)

**Random Forest**

![Random Forest Confusion Matrix](results/figures/random_forest_confusion_matrix.png)

#### Observations

Random Forest outperformed Logistic Regression across all reported evaluation metrics and produced 92.21% fewer classification errors.

Its lower false positive rate could help reduce alert fatigue, while its lower false negative rate indicates stronger attack detection on the held-out test set.

Both models will serve as baselines for subsequent security experiments. Random Forest will also be used for SHAP-based explainability.

The high baseline performance does not establish adversarial robustness or generalisability to unseen IoT environments.

#### Experimental Artifacts

- [Baseline notebook](notebooks/01_baseline.ipynb)
- [Evaluation metrics](results/metrics/baseline_metrics.csv)
- [Error analysis](results/metrics/baseline_errors.csv)
- [Experiment configuration](results/metrics/baseline_config.json)
- [Train-test indices](results/metrics/baseline_split_indices.json)
- [Transformed feature names](results/metrics/baseline_feature_names.csv)
### 4.2 Data Poisoning Attack

**Responsible:** Role 3

The attack will introduce label corruption into 10% and
20% of the training data.

The test set will remain unchanged.

| Model | Poisoning Rate | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|---:|
| TBD | 0% | TBD | TBD | TBD | TBD |
| TBD | 10% | TBD | TBD | TBD | TBD |
| TBD | 20% | TBD | TBD | TBD | TBD |

Performance degradation will be measured against the
corresponding clean baseline.

### 4.3 Defence Evaluation

**Responsible:** Role 3

Suspicious training samples will be identified and removed.
Models will be retrained and evaluated against the same
held-out test set.

| Model | Poisoning Rate | Metric | Before Defence | After Defence |
|---|---:|---|---:|---:|
| TBD | TBD | TBD | TBD | TBD |

## 5. Explainability and Ethics

**Responsible:** Role 4

### 5.1 Global Explainability

SHAP analysis of the top 10 Random Forest features.

### 5.2 Local Explainability

- Explanation of one correct prediction
- Explanation of one incorrect prediction

### 5.3 Fairness and Ethical Risks

Pending analysis.

## 6. Security and Compliance

**Responsible:** Role 2

### 6.1 Dependency Security

- Pinned requirements.txt
- pip-audit execution
- Saved vulnerability audit output

### 6.2 Framework Mapping

| Threat | Defence | NIST AI RMF | EU AI Act | OWASP Guidance |
|---|---|---|---|---|
| Pending | | | | |

The mapping will address the Govern, Map, Measure
and Manage functions of the NIST AI RMF.

## 7. Limitations

The following limitations were identified during baseline development:

- **Class imbalance:** Attack traffic represents approximately 89.81% of the cleaned dataset.
- **Rare attack classes:** Binary stratification preserves the normal-to-attack ratio but does not guarantee proportional representation of individual attack types.
- **Potential shortcut learning:** Network port features may capture dataset-specific patterns rather than generalisable attack behaviour.
- **Generalisability:** Random splitting may distribute similar network flows across training and test sets. Performance in independent IoT environments has not been established.
- **Data cleaning:** Removing duplicate and conflicting observations before splitting reduces ambiguity and duplicate-related leakage but may exclude legitimate repeated flows and affect the evaluation population.
- **Adversarial robustness:** High baseline performance does not demonstrate resistance to data poisoning or other adversarial attacks.
- **Dataset coverage:** Amazon Alexa traffic is mentioned in the dataset description but was not observed in the retrieved target labels.

Additional security, explainability and operational limitations will be documented following the remaining experiments.

## 8. Team Members and Contributions

| Team Member | Role | Responsibility |
|---|---|---|
| Anna Semenova | Role 1 | Repo Lead and Baseline |
| Bakhtiyorbek Djamutdinov | TBD | Pending confirmation |
| Nurbek Erkinov | TBD | Pending confirmation |
| Abdulaziz Rasulov | TBD | Pending confirmation |

Final contributions will be updated before submission.

## 9. Repository Structure

    ai-sec-group-D/
    ├── README.md
    ├── .gitignore
    ├── notebooks/
    │   └── 01_baseline.ipynb
    ├── results/
    │   ├── metrics/
    │   │   ├── baseline_metrics.csv
    │   │   ├── baseline_errors.csv
    │   │   ├── baseline_config.json
    │   │   ├── baseline_split_indices.json
    │   │   └── baseline_feature_names.csv
    │   └── figures/
    │       ├── baseline_model_comparison.png
    │       ├── logistic_regression_confusion_matrix.png
    │       └── random_forest_confusion_matrix.png
    └── docs/

The pinned requirements.txt file and dependency security audit will be added by Role 2.

Additional notebooks and experimental artifacts will be added as the project progresses.

## 10. How to Run

### 10.1 Baseline Experiment

1. Open notebooks/01_baseline.ipynb in Google Colab.
2. Execute all cells sequentially from top to bottom.
3. The notebook retrieves the RT-IoT2022 dataset directly from UCI.
4. Data cleaning, splitting, preprocessing, model training and evaluation are performed automatically.
5. Evaluation metrics, figures and reproducibility artifacts are exported to results/.

### 10.2 Reproducibility Requirements

Before conducting subsequent experiments, team members should:

- Verify the dataset fingerprint against baseline_config.json.
- Verify the training and test indices against baseline_split_indices.json.
- Preserve the original held-out test set.
- Use the same baseline preprocessing and model configurations.
- Verify transformed feature names against baseline_feature_names.csv.

The software versions used during baseline development are recorded in baseline_config.json.

A pinned dependency file and clean-environment compatibility verification are pending.

Instructions for poisoning, defence and SHAP experiments will be added by the responsible team members.

## 11. AI Assistance Declaration

ChatGPT was used to assist with initial project planning,
repository organisation and README structuring.

Additional AI-assisted activities will be documented
as the project progresses.

Team members remain responsible for understanding,
executing and validating their own work.

## 12. Ethical Use

All security experiments will be conducted exclusively
on the project's own models and dataset.

No attacks will be performed against real systems
or external services.

## 13. References

1. UCI Machine Learning Repository — RT-IoT2022.
   https://archive.ics.uci.edu/dataset/942

2. MITRE ATLAS.
   https://atlas.mitre.org/

3. NIST AI Risk Management Framework.
   https://www.nist.gov/itl/ai-risk-management-framework

4. EU Artificial Intelligence Act.
   https://eur-lex.europa.eu/eli/reg/2024/1689/oj

5. OWASP.
   https://owasp.org/

Additional references will be included as the project
progresses.
