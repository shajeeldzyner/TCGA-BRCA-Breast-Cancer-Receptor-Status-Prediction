# TCGA-BRCA-Breast-Cancer-Receptor-Status-Prediction
Dataset: The Cancer Genome Atlas, Breast Invasive Carcinoma (TCGA-BRCA) Programming environment: Python, Jupyter Notebook Project approach: Supervised machine learning, binary classification

Breast Cancer Receptor Prediction Using Machine Learning
Project Overview
This study investigates whether RNA-seq gene expression can predict ER, PR and HER2 receptor status in breast cancer patients using supervised machine learning.
Dataset
	•	Source: TCGA-BRCA, NCI Genomic Data Commons
	•	RNA-seq files: 561
	•	Clinical records: 1,097
	•	Matched patients: 554
	•	Gene expression features: ESR1, PGR and ERBB2
Machine Learning Methods
	•	Logistic Regression
	•	Random Forest
	•	Support Vector Machine (SVM)
	•	Majority-class baseline
	•	80/20 stratified train-test split
	•	Five-fold cross-validation
	•	GridSearchCV hyperparameter tuning
	•	Bootstrap 95% confidence intervals
Research Results
Receptor
Selected Model
Accuracy
ROC-AUC
F1-score
ER
SVM
97.17%
0.9570
0.9814
PR
SVM
83.81%
0.9585
0.8682
HER2
Logistic Regression
85.87%
0.7919
0.6061
Research Workflow
	1	Research objectives
	2	Data loading and patient matching
	3	Exploratory data analysis
	4	Data cleaning and quality control
	5	Data splitting and preprocessing
	6	Machine learning model selection
	7	Training and cross-validation
	8	Held-out model testing
	9	Results and model comparison
	10	Final visualizations
	11	Conclusion and limitations
Data Source
NCI Genomic Data Commons: https://portal.gdc.cancer.gov/
Raw sequencing and clinical data are not included in this repository.
Conclusion
The preliminary results demonstrate strong predictive discrimination for ER and PR receptor status. HER2 prediction remains challenging, particularly for positive cases.
Further transcriptomic analysis, clinical label verification and independent external validation are required.
This project is intended for academic research and is not validated for clinical diagnostic use.
