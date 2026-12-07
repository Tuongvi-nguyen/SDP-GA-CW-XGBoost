# SDP-GA-CW-XGBoost
Software Defect Prediction using Genetic Algorithm, Class Weighting and XGBoost on NASA MDP datasets


## 1. Project Overview

This project evaluates the individual and combined effects of Genetic Algorithm (GA)-based feature selection and Class Weighting on the performance of XGBoost for software defect prediction using the NASA MDP datasets.

**Author:** Nguyen Thi Tuong Vi – 47K21.1  
**Supervisor:** Dr. Hoang Thi Thanh Ha  
**Major:** Management Information Systems  
**Institution:** University of Economics – The University of Danang

## 2. Research Objectives

- Evaluate the effectiveness of Class Weighting in improving defective module detection.
- Investigate whether GA-based feature selection can reduce the number of features while maintaining predictive performance.
- Assess the additional benefits of combining GA and Class Weighting within XGBoost.

## 3. Datasets

The experiments are conducted on two NASA MDP datasets: KC1 and CM1.

| Dataset | Instances | Features | Non-defective | Defective | Defect Ratio |
|---|---:|---:|---:|---:|---:|
| KC1 | 1,162 | 21 | 868 | 294 | 25.30% |
| CM1 | 327 | 37 | 285 | 42 | 12.84% |

The target variable is **Defective**, encoded as:

- 0: Non-defective module
- 1: Defective module

## 4. Experimental Design

Four experimental configurations are designed to evaluate the individual and combined contributions of each technique.

| Experiment | Class Weighting | GA Feature Selection | Classifier |
|---|---|---|---|
| TN1 – Baseline | No | No | XGBoost |
| TN2 – CW | Yes | No | XGBoost |
| TN3 – GA | No | Yes | XGBoost |
| TN4 – GA + CW | Yes | Yes | XGBoost |

All configurations are evaluated using stratified 5-fold cross-validation, resulting in 40 outer-fold evaluations across the two datasets.

Feature selection, class weight calculation, and preprocessing are performed without using the outer test set to prevent data leakage.

## 5. Genetic Algorithm Configuration

GA is implemented as a wrapper-based feature selection method using XGBoost to evaluate candidate feature subsets.

| Parameter | Value |
|---|---|
| Encoding | Binary |
| Population size | 20 |
| Maximum generations | 50 |
| Evaluation budget | 100 distinct valid feature subsets |
| Selection | Tournament |
| Crossover | Uniform |
| Crossover probability | 0.9 |
| Mutation parameter | 0.05 |
| Feature penalty coefficient | 0.01 |
| Random seed | 42 |

The fitness function prioritizes validation F1-score while penalizing the proportion of selected features.

**Fitness = 0.99 × (1 − F1_validation) + 0.01 × (Selected Features / Total Features)**

The optimization objective is to minimize the fitness value.

## 6. Experimental Results

The following results represent the average performance across five folds.

### KC1 Dataset

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| TN1 | **0.7849** | **0.6541** | 0.3129 | 0.4203 | **0.7100** |
| TN2 | 0.7023 | 0.4273 | 0.5241 | **0.4689** | 0.7045 |
| TN3 | 0.7711 | 0.6044 | 0.2756 | 0.3769 | 0.7054 |
| TN4 | 0.6936 | 0.4204 | **0.5305** | 0.4653 | 0.6960 |

### CM1 Dataset

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| TN1 | 0.8593 | 0.3200 | 0.1417 | 0.1902 | 0.6968 |
| TN2 | 0.8227 | **0.3889** | 0.1889 | 0.2184 | 0.6947 |
| TN3 | **0.8654** | 0.3733 | 0.2083 | **0.2655** | **0.7223** |
| TN4 | 0.8166 | 0.2545 | **0.2389** | 0.2355 | 0.6714 |

## 7. Key Findings

- Class Weighting improves defective module detection on both datasets.
- GA reduces the number of input features by approximately 49.52%–56.22%.
- The combined approach achieves the highest Recall on both datasets.
- Compared with the baseline, TN4 improves F1-score by approximately 10.7% on KC1 and 23.8% on CM1.
- On KC1, TN4 maintains an F1-score close to TN2 while using approximately half of the original features.
- The effectiveness of each technique varies depending on dataset characteristics and evaluation objectives.

## 8. Experimental Environment

- Python 3.12.13
- XGBoost 2.1.4
- MEALPY 3.0.3
- NumPy 1.26.0
- Scikit-learn 1.6.1
- Pandas
- Matplotlib
- Google Colaboratory

## 9. Repository Structure

- `data/` — NASA MDP datasets or dataset acquisition instructions.
- `results/` — Detailed experimental results, evaluation metrics, and configuration information.
- `figures/` — Experimental visualizations and performance comparison charts.
- `GA_MEALPY_CW_XGBoost.ipynb` — Main experimental notebook.
- `requirements.txt` — Required Python dependencies.
- `README.md` — Project documentation.

## 10. How to Run

1. Clone or download this repository.
2. Install the required Python dependencies using `pip install -r requirements.txt`.
3. Prepare the KC1 and CM1 datasets in the `data/` directory.
4. Open the main notebook using Jupyter Notebook or Google Colab.
5. Configure the dataset and output directory paths.
6. Execute the notebook cells sequentially.

## 11. Limitations and Future Work

The current study is limited to two datasets, a single run of stratified 5-fold cross-validation, and a fixed classification threshold.

Future research may extend the evaluation to additional datasets, incorporate repeated cross-validation and statistical significance testing, and investigate alternative class weights, classification thresholds, and GA search strategies.

## 12. Research Contribution

This study provides additional empirical evidence on the individual and combined effects of feature selection and cost-sensitive learning in software defect prediction.

The experimental findings highlight the trade-offs between defective module detection, predictive performance, feature reduction, and execution time, providing a reference for selecting suitable prediction configurations.

## Acknowledgments

The author would like to express sincere gratitude to Dr. Hoang Thi Thanh Ha for her guidance and support throughout the research process.

This repository is intended for academic research and educational purposes.
