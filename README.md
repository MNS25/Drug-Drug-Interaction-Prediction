# Drug-drug-interaction-prediction

A Deep Learning project for **Drug-Drug Interaction (DDI) Prediction** using **ChemBERTa**, a Transformer model pre-trained on chemical molecular representations (SMILES).

The model predicts whether two drugs interact with each other based on their molecular structures.

---

## Project Overview

Drug-Drug Interactions (DDIs) are a major concern in healthcare because combining certain medications may lead to unexpected side effects or reduced treatment effectiveness.

This project leverages **ChemBERTa** to learn molecular representations from **SMILES strings** and classify whether a pair of drugs interacts.

---

## Features

- Fine-tuned **ChemBERTa-zinc-base-v1**
- Binary Drug-Drug Interaction Classification
- Weighted Cross Entropy Loss for class imbalance
- Hugging Face Transformers integration
- Performance evaluation using multiple metrics
- Confusion Matrix & ROC Curve visualization

---

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Datasets & Evaluate
- Scikit-learn
- NumPy & Pandas
- Matplotlib & Seaborn

---

## Project Structure

```text
DDI-ChemBERTa/
├── data/
│   └── README.md
├── images/
│   ├── confusion_matrix.png
│   └── roc_curve.png
├── model/
├── notebook/
│   └── DDI_ChemBERTa.ipynb
├── .gitignore
├── requirements.txt
└── README.md

```

---

## Dataset

The dataset is **not included** in this repository.

You can download it from Kaggle:

https://www.kaggle.com/datasets/mohamedwaelmahdy/ddi-dataset

After downloading, place:

```
DDI_balanced_cleaned.csv
```

inside the `data/` folder.

---

## Model

Pre-trained model:

```
seyonec/ChemBERTa-zinc-base-v1
```

Architecture:

- ChemBERTa Encoder
- Sequence Classification Head
- Weighted Cross Entropy Loss
- AdamW Optimizer

---

## Training Configuration

| Parameter | Value |
|-----------|------:|
| Epochs | 5 |
| Learning Rate | 2e-5 |
| Batch Size | 32 |
| Max Sequence Length | 128 |
| Weight Decay | 0.01 |

---

# Results

| Metric | Score |
|--------|------:|
| Accuracy | **91.82%** |
| Precision | **95.29%** |
| Recall | **92.48%** |
| F1-score | **93.86%** |
| ROC-AUC | **96.35%** |

---

## Classification Report

| Class | Precision | Recall | F1-score |
|------:|----------:|-------:|---------:|
| 0 | 0.85 | 0.90 | 0.88 |
| 1 | 0.95 | 0.92 | 0.94 |

---

# Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

# ROC Curve

![ROC Curve](images/ROC_curve.png)

---

## Installation

Clone the repository

```bash
git clone https://github.com/MNS25/Drug-Drug-Interaction-Prediction.git
```

Move into the project directory

```bash
cd DDI-ChemBERTa
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Project

Open the notebook:

```
notebook/DDI Model.ipynb
```

Run all notebook cells.

---

## Required Packages

```
torch
transformers
datasets
evaluate
accelerate
numpy
pandas
scikit-learn
matplotlib
seaborn
jupyter
```

---

## Future Improvements

- Multi-class Drug Interaction Prediction
- Hyperparameter Optimization
- Larger and More Diverse Dataset
- Model Explainability (SHAP / LIME)
- Deploy as a REST API
- Build a Web Interface

---

## Author

**Mohamed Mansour**

LinkedIn:
>  https://www.linkedin.com/in/mohamed-mansour-966021329/

GitHub:
> https://github.com/MNS25

---

## Acknowledgments

- Hugging Face
- PyTorch
- ChemBERTa Authors
- Kaggle

