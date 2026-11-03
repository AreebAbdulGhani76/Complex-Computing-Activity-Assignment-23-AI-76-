# NoisyData Ensemble

### Multi-Model Ensemble Learning for Noisy Data Classification

A machine learning project that explores the impact of data preprocessing, supervised learning algorithms, and ensemble techniques on classification performance using the Titanic Survival dataset.

The project compares Decision Tree, Naïve Bayes, and Support Vector Machine (SVM) models with an AdaBoost ensemble classifier to understand how different learning approaches perform on real-world data.

---

## Project Overview

Real-world datasets often contain missing values, irrelevant features, and inconsistencies that can affect machine learning performance.

This project develops a classification pipeline that preprocesses the Titanic dataset, trains multiple supervised learning models, and evaluates the effectiveness of ensemble learning.

The primary objective is to understand whether combining learning techniques can improve classification performance compared to individual models.

## Objectives

- Perform data preprocessing and handle missing values.
- Remove irrelevant features and prepare the dataset.
- Encode categorical variables and standardize numerical features.
- Train multiple supervised machine learning models.
- Apply ensemble learning using AdaBoost.
- Compare models using classification evaluation metrics.
- Analyze model performance through visualizations and confusion matrices.

## Dataset

**Dataset:** Titanic Survival Dataset

The dataset contains passenger information used to predict whether a passenger survived the Titanic disaster.

| Feature | Description |
|---|---|
| Pclass | Passenger class |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings or spouses aboard |
| Parch | Number of parents or children aboard |
| Fare | Passenger fare |
| Embarked | Port of embarkation |
| Survived | Target variable |

The target variable is `Survived`, where:

- `0` — Did not survive
- `1` — Survived

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Workflow

```text
Titanic Dataset
      |
      v
Data Preprocessing
      |
      v
Missing Value Handling
      |
      v
Feature Selection & Encoding
      |
      v
Feature Standardization
      |
      v
Model Training
      |
      +-------------------+
      |         |         |
      v         v         v
 Decision    Naive      SVM
  Tree       Bayes
      |         |         |
      +---------+---------+
                |
                v
        AdaBoost Ensemble
                |
                v
       Model Evaluation
                |
                v
 Accuracy | Precision | Recall
         F1-Score
                |
                v
       Confusion Matrices
```

## Models Implemented

### 1. Decision Tree Classifier

A tree-based supervised learning algorithm that makes predictions using feature-based decision rules.

### 2. Gaussian Naïve Bayes

A probabilistic classification algorithm based on Bayes' theorem and the assumption of conditional independence between features.

### 3. Support Vector Machine (SVM)

A supervised learning algorithm that identifies an optimal decision boundary to separate different classes.

### 4. AdaBoost Classifier

An ensemble learning technique that combines multiple weak learners into a stronger classifier by iteratively focusing on previously misclassified samples.

## Model Evaluation

The models are evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Overall correct predictions |
| Precision | Correct positive predictions |
| Recall | Ability to identify actual positive cases |
| F1-Score | Balance between precision and recall |
| Confusion Matrix | Detailed classification results |

Cross-validation is also used to assess model performance across multiple data splits.

## Results & Analysis

The notebook compares individual classifiers against the AdaBoost ensemble.

The following observations are explored:

- How preprocessing influences classification performance.
- Differences between probabilistic, tree-based, and margin-based classifiers.
- Whether boosting improves the predictive performance of the model.
- How overfitting can affect generalization.
- How regularization and pruning can help control model complexity.

The final model comparison is based on the evaluation metrics and visualizations generated in the notebook.

## Visualizations

The project includes:

- Model performance comparison bar chart.
- Confusion matrices for individual classifiers.
- Confusion matrix for the AdaBoost ensemble.
- Classification metric comparison.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/noisydata-ensemble-classification.git
```

Navigate to the project directory:

```bash
cd noisydata-ensemble-classification
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and execute the cells to reproduce the analysis.

## Project Structure

```text
noisydata-ensemble-classification/
│
├── ml_assignment.ipynb
├── README.md
└── requirements.txt
```

## Learning Outcomes

Through this project, I explored:

- Practical data preprocessing techniques.
- Supervised machine learning algorithms.
- Ensemble learning and boosting.
- Classification performance evaluation.
- Cross-validation and model comparison.
- Overfitting, regularization, and model generalization.

## Conclusion

This project demonstrates a complete machine learning classification workflow, from data preprocessing to model evaluation.

By comparing multiple supervised learning algorithms with an AdaBoost ensemble, the project provides practical insights into the strengths and limitations of individual classifiers and ensemble learning techniques when working with real-world data.

---

**Author:** Areeb Abdul Ghani  
**Field:** Artificial Intelligence | Machine Learning  
**Project Type:** Academic Machine Learning Project
