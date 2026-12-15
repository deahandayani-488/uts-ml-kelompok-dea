# Prediksi Kepuasan Penumpang Maskapai Penerbangan

Tugas Besar / UTS Machine Learning — Benchmark **Hong et al. (2023)**.

## Identitas Kelompok
- **Nomor Kelompok:** [0]
- **Anggota:**
  1. [DEA HESTI HANDAYANI] — `[251552010025]`
  2. [SITI ZAHRA RAMADHANI] — `[251552010045]`
  

## Hasil Evaluasi Hold-Out Test Set (n = 25.976)
| Rank | Model | CV Acc (Mean±Std) | Test Acc | Test Precision | Test Recall | Test F1 | Test ROC-AUC |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **HistGradientBoosting** | 0.9645±0.0012 | 0.9647 | 0.9749 | 0.9438 | **0.9591** | 0.9954 |
| 2 | **Random Forest** | 0.9611±0.0017 | 0.9619 | 0.9703 | 0.9421 | **0.9560** | 0.9937 |
| 3 | **MLP Neural Network** | 0.9583±0.0011 | 0.9595 | 0.9615 | 0.9455 | **0.9534** | 0.9935 |
| 4 | **Decision Tree** | 0.9519±0.0019 | 0.9537 | 0.9617 | 0.9316 | **0.9464** | 0.9871 |
| 5 | **Logistic Regression** | 0.8748±0.0025 | 0.8714 | 0.8683 | 0.8336 | **0.8506** | 0.9255 |
| 6 | **Gaussian Naive Bayes** | 0.8653±0.0031 | 0.8619 | 0.8589 | 0.8203 | **0.8391** | 0.9204 |
| 7 | **Dummy Baseline** | 0.5667±0.0000 | 0.5610 | 0.0000 | 0.0000 | **0.0000** | 0.5000 |

## Temuan Utama
- **Model Terbaik:** **HistGradientBoosting** (Test Accuracy **96.47%**, F1-Score **0.9591**, ROC-AUC **0.9954**), diikuti **Random Forest** (Test Accuracy **96.19%**).
- **Benchmark Hong et al. (2023):** Model *tree-based ensemble* mengungguli model linear (Logistic Regression: 87.14%) secara signifikan, dengan prediktor utama `Inflight wifi service`, `Type of Travel`, `Online boarding`, dan `Class`.
