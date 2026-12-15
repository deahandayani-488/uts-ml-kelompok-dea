# Dokumentasi Dataset — Airline Passenger Satisfaction

## 1. Sumber & Konteks
- **Nama Dataset:** Airline Passenger Satisfaction (US Airline Passenger Satisfaction Survey)
- **Referensi Literatur Utama:** Hong et al. (2023), *"Prediction of US airline passenger satisfaction using machine learning algorithms."*
- **Pembagian File:**
  - `train.csv`: 103.904 baris × 25 kolom (digunakan untuk EDA, *feature engineering*, validasi silang, dan pelatihan model).
  - `test.csv`: 25.976 baris × 25 kolom (dikunci sebagai *hold-out test set* untuk evaluasi akhir).
- **Integritas Data Uji:** SHA-256 `test.csv` tercatat pada `data/test_index_hash.txt`.

## 2. Deskripsi Fitur (25 Kolom)
| Nama Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `Unnamed: 0` | Integer | Indeks bawaan file CSV (dihapus sebelum pemodelan) |
| `id` | Integer | ID unik penumpang (dihapus sebelum pemodelan) |
| `Gender` | Kategorikal | Jenis kelamin penumpang (`Female`, `Male`) |
| `Customer Type` | Kategorikal | Tipe loyalitas (`Loyal Customer`, `disloyal Customer`) |
| `Age` | Numerik | Usia penumpang (tahun) |
| `Type of Travel` | Kategorikal | Tujuan penerbangan (`Personal Travel`, `Business travel`) |
| `Class` | Ordinal/Kat | Kelas kabin (`Eco`, `Eco Plus`, `Business`) |
| `Flight Distance` | Numerik | Jarak penerbangan (mil) |
| `Inflight wifi service` | Ordinal (0–5) | Kepuasan layanan Wi-Fi di pesawat (`0` = *Not Applicable*) |
| `Departure/Arrival time convenient` | Ordinal (0–5) | Kenyamanan jadwal keberangkatan/kedatangan |
| `Ease of Online booking` | Ordinal (0–5) | Kemudahan pemesanan tiket daring |
| `Gate location` | Ordinal (0–5) | Kemudahan akses lokasi gerbang keberangkatan |
| `Food and drink` | Ordinal (0–5) | Kepuasan makanan dan minuman |
| `Online boarding` | Ordinal (0–5) | Kemudahan proses *online boarding* |
| `Seat comfort` | Ordinal (0–5) | Kenyamanan kursi |
| `Inflight entertainment` | Ordinal (0–5) | Kepuasan hiburan selama penerbangan |
| `On-board service` | Ordinal (0–5) | Kualitas layanan awak kabin |
| `Leg room service` | Ordinal (0–5) | Kenyamanan ruang kaki |
| `Baggage handling` | Ordinal (0–5) | Kualitas penanganan bagasi |
| `Checkin service` | Ordinal (0–5) | Kualitas layanan *check-in* |
| `Inflight service` | Ordinal (0–5) | Kualitas pelayanan selama penerbangan |
| `Cleanliness` | Ordinal (0–5) | Kebersihan kabin |
| `Departure Delay in Minutes` | Numerik | Keterlambatan keberangkatan (menit) |
| `Arrival Delay in Minutes` | Numerik | Keterlambatan kedatangan (menit; mengandung *missing values*) |
| `satisfaction` | Target Biner | Label target (`satisfied` vs `neutral or dissatisfied`) |
