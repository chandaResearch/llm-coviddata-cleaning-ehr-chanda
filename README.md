# Hybrid LLM-Based Data Cleaning Framework for EHR

## Author
Chanda Chouhan

## 📌 Overview
This project implements a hybrid framework combining Large Language Models (LLMs) with statistical validation techniques for automated data cleaning in Electronic Health Records (EHR).

The system handles:
- Missing values
- Outliers
- Inconsistent formats

## 📊 Dataset
- Jharkhand COVID-19 dataset (24 districts)
- Expanded to 750 records using synthetic noise

## ⚙️ Methodology
- Prompt-based LLM cleaning (API)
- Statistical validation (IQR, Z-score)
- Rule-based constraints
- Machine learning evaluation (Random Forest)

## 📈 Results
- Data Completeness: 96%
- Outlier Reduction: 92%
- Model Accuracy: 88%

## 🚀 How to Run

```bash
pip install -r requirements.txt
python src/data_cleaning.py
