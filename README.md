# LMPNN + Conformal Prediction + XAI
## Indonesian Health Q&A Classification

Skripsi S1 Informatika — Universitas Sebelas April (UNSAP) 2026

---

## 📌 Overview
Klasifikasi pertanyaan kesehatan berbahasa Indonesia menggunakan **K-Nearest Neighbor (KNN)** 
dengan kerangka **Conformal Prediction** dan **Explainable AI (XAI)**.

## 📊 Dataset
- **Sumber:** Alodokter / Kaggle (Samudra 2025)
- **Raw:** 288.105 sampel → **Filtered:** 81.064 sampel
- **Kelas:** 107 kategori medis

## 🛠️ Tech Stack
- Python, Scikit-learn, Jupyter Notebook
- TF-IDF (max_features=5000, ngram=(1,2))
- Sastrawi (stemming Bahasa Indonesia)

## 📈 Results
| Metric | Score |
|---|---|
| Accuracy | 44.75% |
| F1-Macro | 45.48% |
| F1-Weighted | 44.82% |
| vs Random Baseline | **48.1× lebih baik** |
| Empirical Coverage (ε=0.10) | 89.61% |

## 👤 Author
**Alif Gumelar Syah Moeslim** — NIM 220660121161  
Universitas Sebelas April (UNSAP)
