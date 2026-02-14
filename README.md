# 💳 Fraud Transaction Classification

## Introduction

**Fraud Transaction Classification** is a machine learning portfolio project developed by **Pranay Varanasi**.  

This project focuses on detecting fraudulent credit card transactions using classification algorithms and data analysis techniques. The goal is to build a predictive model that can accurately distinguish between legitimate and fraudulent transactions based on historical transaction data.

The implementation is developed entirely in Jupyter Notebook and demonstrates practical applications of machine learning in financial fraud detection.

---

## Table of Contents

- [Introduction](#introduction)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [Installation](#installation)
- [Dependencies](#dependencies)
- [Usage](#usage)
- [Methodology](#methodology)
- [Model Training](#model-training)
- [Evaluation Metrics](#evaluation-metrics)
- [Results](#results)
- [Configuration](#configuration)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [Contributors](#contributors)
- [License](#license)

---

## Project Structure

```
Fraud-Transaction-Classification/
│
├── credit card fraud.ipynb
└── README.md
```

- `credit card fraud.ipynb` – Main notebook containing data preprocessing, exploratory data analysis (EDA), model training, and evaluation.

---

## Dataset

The dataset used in this project contains anonymized credit card transaction records.  

Typical features may include:

- Transaction time
- Transaction amount
- PCA-transformed features (V1, V2, V3, ..., etc.)
- Class label (0 = Legitimate, 1 = Fraudulent)

Fraud detection datasets are typically highly imbalanced, meaning fraudulent transactions represent a very small percentage of total transactions.

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Fraud-Transaction-Classification
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

- **Windows**
```bash
venv\Scripts\activate
```

- **Mac/Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

If a `requirements.txt` file exists:

```bash
pip install -r requirements.txt
```

Otherwise install manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

---

## Dependencies

- Python 3.x
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Usage

1. Launch Jupyter Notebook:

```bash
jupyter notebook
```

2. Open:

```
credit card fraud.ipynb
```

3. Run all cells sequentially.

The notebook performs:

- Data loading
- Data cleaning
- Exploratory Data Analysis (EDA)
- Handling class imbalance
- Model training
- Model evaluation
- Visualization of results

---

## Methodology

The workflow typically includes:

1. Data preprocessing
   - Handling missing values
   - Feature scaling
   - Addressing class imbalance

2. Exploratory Data Analysis (EDA)
   - Distribution analysis
   - Correlation heatmaps
   - Fraud vs non-fraud comparisons

3. Model selection
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Other classification algorithms (if implemented)

4. Model evaluation using classification metrics

---

## Model Training

The model is trained on labeled transaction data where:

- `0` represents legitimate transactions
- `1` represents fraudulent transactions

The dataset is typically split into:

- Training set
- Testing set

Feature scaling and preprocessing steps are applied before model training.

---

## Evaluation Metrics

Because fraud detection is an imbalanced classification problem, accuracy alone is not sufficient.

Common metrics include:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

Special attention is given to **Recall**, as detecting fraudulent transactions is critical.

---

## Results

The notebook generates:

- Confusion Matrix
- Classification Report
- ROC Curve (if implemented)
- Model performance comparison

The results demonstrate the effectiveness of machine learning algorithms in identifying fraudulent transactions.

---

## Configuration

You can modify:

- Train-test split ratio
- Random seed
- Model hyperparameters
- Threshold values for classification
- Resampling techniques (if used)

Experimenting with these parameters can improve detection performance.

---

## Examples

Example outputs include:

- 📊 Confusion matrix visualization  
- 📈 ROC curve  
- 📉 Class distribution plots  
- 📄 Classification report  

---

## Troubleshooting

**Class imbalance causing poor recall**  
Consider using resampling techniques like SMOTE or undersampling.

**Overfitting issues**  
Use cross-validation and tune hyperparameters.

**Notebook running slowly**  
Reduce dataset size or optimize model parameters.

**Library installation errors**  
Ensure compatible Python version (3.8–3.11 recommended).

---

## Future Improvements

- Implement SMOTE for better imbalance handling
- Hyperparameter tuning with GridSearchCV
- Cross-validation
- Deploy as a web application
- Real-time fraud detection system
- Model explainability using SHAP or LIME
- Compare multiple advanced algorithms (XGBoost, LightGBM)

---

## Contributors

**Pranay Varanasi**  
Portfolio Project

---

## License

License: Unspecified  

This project is shared for educational and portfolio demonstration purposes.
