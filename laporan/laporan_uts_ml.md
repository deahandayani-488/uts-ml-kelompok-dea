# LAPORAN UTS MACHINE LEARNING
## Prediksi Kepuasan Penumpang Maskapai Penerbangan & Benchmark Hong et al. (2023)

- **Nomor Kelompok:** [Isi Nomor Kelompok]
- **Anggota:**
  1. [Nama Anggota 1] — `[NIM 1]`
  2. [Nama Anggota 2] — `[NIM 2]`
  3. [Nama Anggota 3] — `[NIM 3]`

## 1. Pendahuluan & Metodologi
Eksperimen menggunakan dataset *Airline Passenger Satisfaction* (`train.csv` = 103.904 baris; `test.csv` = 25.976 baris dengan verifikasi SHA-256). Seluruh imputasi median `Arrival Delay in Minutes`, encoding, dan `StandardScaler` dibungkus dalam `ColumnTransformer` dengan **5-Fold Stratified CV** pada `train.csv` sebelum diuji satu kali pada `test.csv`.

## 2. Hasil Perbandingan Model
| Rank | Model | CV Acc (Mean±Std) | Test Acc | Test Precision | Test Recall | Test F1 | Test ROC-AUC |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **HistGradientBoosting** | 0.9645±0.0012 | 0.9647 | 0.9749 | 0.9438 | **0.9591** | 0.9954 |
| 2 | **Random Forest** | 0.9611±0.0017 | 0.9619 | 0.9703 | 0.9421 | **0.9560** | 0.9937 |
| 3 | **MLP Neural Network** | 0.9583±0.0011 | 0.9595 | 0.9615 | 0.9455 | **0.9534** | 0.9935 |
| 4 | **Decision Tree** | 0.9519±0.0019 | 0.9537 | 0.9617 | 0.9316 | **0.9464** | 0.9871 |
| 5 | **Logistic Regression** | 0.8748±0.0025 | 0.8714 | 0.8683 | 0.8336 | **0.8506** | 0.9255 |
| 6 | **Gaussian Naive Bayes** | 0.8653±0.0031 | 0.8619 | 0.8589 | 0.8203 | **0.8391** | 0.9204 |
| 7 | **Dummy Baseline** | 0.5667±0.0000 | 0.5610 | 0.0000 | 0.0000 | **0.0000** | 0.5000 |

## 3. Pembahasan & Kesimpulan
**HistGradientBoosting** meraih performa tertinggi (**Akurasi 96.47%**, **F1-Score 0.9591**, **ROC-AUC 0.9954**) dengan selisih CV vs Test di bawah 0,3%. Temuan ini selaras dengan **Hong et al. (2023)** serta mengonfirmasi bahwa layanan digital (`Inflight wifi service`, `Online boarding`) dan segmen perjalanan (`Type of Travel`, `Class`) merupakan determinan utama kepuasan penumpang.
