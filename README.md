# Hybrid LLM-Based Data Cleaning Framework for EHR

## 👩‍💻 Author
**Chanda Chouhan (2026)**

---

## 📌 Overview
This repository presents a **Hybrid LLM-Based Framework for Automated Data Cleaning in Electronic Health Records (EHR)**.

The proposed system integrates **prompt-based Large Language Models (LLMs)** with **statistical and rule-based validation techniques** to address common data quality issues such as:
- Missing values  
- Outliers  
- Inconsistent formats  

---

## 📊 Dataset
- Jharkhand COVID-19 dataset (24 district-level records)  
- Expanded to **750 records** using synthetic noise  

### Introduced Data Issues:
- Missing values  
- Outliers (extreme scaling)  
- Inconsistent categorical formats  
- Invalid medical values  

---

## ⚙️ Methodology
1. Data preprocessing  
2. Noise injection  
3. LLM-based cleaning (API)  
4. Validation layer:
   - IQR (Interquartile Range)  
   - Z-score  
   - Rule-based constraints  
5. Machine learning evaluation (Random Forest)  

---

## 📈 Results

| Method | Completeness (%) | Outlier Reduction (%) | Accuracy (%) |
|--------|------------------|----------------------|--------------|
| Mean | 78 | 60 | 72 |
| Median | 82 | 65 | 75 |
| Rule-Based | 85 | 70 | 78 |
| **Hybrid LLM** | **96** | **92** | **88** |

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
python src/data_cleaning.py
