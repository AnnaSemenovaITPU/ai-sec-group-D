# IoT Intrusion Detection — AI Security Group Project

**Group:** D  
**Institution:** IT Park University (ITPU)  
**Programme:** Master's Programme  
**Project:** Build, Attack, Defend and Explain an AI Security Detector  
**Deadline:** 20 January 2027, 23:59 (Tashkent time)  
**Status:** In progress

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

Dataset characteristics and data quality findings will be
documented after exploratory data analysis.

## 2. Methodology

### 2.1 Data Preparation

- Dataset loading using ucimlrepo
- Data quality assessment and cleaning
- Binary target construction
- Feature preprocessing
- Data leakage assessment
- Stratified 80/20 train-test split
- Random state: 42

### 2.2 Baseline Models

- Logistic Regression
- Random Forest

### 2.3 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

All experiments will use a consistent held-out test set.
Preprocessing will be fitted using training data only.

## 3. Threat Model

**Responsible:** Role 2

At least five threats will be identified using STRIDE
and MITRE ATLAS, with corresponding risk levels.

| Threat ID | Threat | STRIDE | MITRE ATLAS ID | Risk Level |
|---|---|---|---|---|
| Pending | | | | |

## 4. Experimental Results

### 4.1 Baseline Performance

**Responsible:** Role 1

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | TBD | TBD | TBD | TBD |
| Random Forest | TBD | TBD | TBD | TBD |

Confusion matrices will be added after model evaluation.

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

Dataset, methodological, security and operational
limitations will be documented based on the findings
of the completed experiments.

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
    ├── results/
    │   ├── metrics/
    │   └── figures/
    └── docs/

The pinned requirements.txt file will be added by Role 2.

## 10. How to Run

Detailed execution instructions will be provided after
the experimental notebooks and dependencies are finalised.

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
