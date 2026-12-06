# Evaluation Metrics

## 1. Metrik Evaluasi

Evaluasi dilakukan untuk membandingkan kinerja algoritma Decision Tree dan Random Forest dalam mengklasifikasikan status pengairan (ON/OFF). Metrik yang digunakan meliputi:

| **Metrik** | **Rumus** | **Keterangan** |
|---|---|---|
| Accuracy | (TP + TN) / (TP + TN + FP + FN) | Mengukur proporsi seluruh prediksi yang benar. |
| Precision | TP / (TP + FP) | Mengukur ketepatan prediksi pada kelas ON. |
| Recall | TP / (TP + FN) | Mengukur kemampuan model mengenali kelas ON. |
| F1-Score | 2 × (Precision × Recall) / (Precision + Recall) | Mengukur keseimbangan antara Precision dan Recall. |

Keterangan:
- **TP (True Positive):** Data ON yang diprediksi ON.
- **TN (True Negative):** Data OFF yang diprediksi OFF.
- **FP (False Positive):** Data OFF yang diprediksi ON.
- **FN (False Negative):** Data ON yang diprediksi OFF.

Kelas positif dalam penelitian ini adalah status pengairan ON (1), sedangkan kelas negatif adalah OFF (0).

## 2. Hasil Evaluasi Model

Hasil pengujian kedua algoritma menggunakan 718 data uji adalah sebagai berikut:

| **Metrik** | **Decision Tree** | **Random Forest** |
|---|---:|---:|
| Accuracy | 99,58% | 100% |
| Precision | 99,07% | 100% |
| Recall | 100% | 100% |
| F1-Score | 99,53% | 100% |

## 3. Confusion Matrix

### Decision Tree

| **Aktual / Prediksi** | **OFF (0)** | **ON (1)** |
|---|---:|---:|
| OFF (0) | 396 | 3 |
| ON (1) | 0 | 319 |

### Random Forest

| **Aktual / Prediksi** | **OFF (0)** | **ON (1)** |
|---|---:|---:|
| OFF (0) | 399 | 0 |
| ON (1) | 0 | 319 |

## 4. Analisis Hasil

Berdasarkan hasil evaluasi, Random Forest memperoleh nilai 100% pada seluruh metrik, sedangkan Decision Tree memperoleh Accuracy sebesar 99,58%, Precision 99,07%, Recall 100%, dan F1-Score 99,53%.

Random Forest menunjukkan hasil klasifikasi yang lebih baik pada dataset pengujian karena seluruh data berhasil diklasifikasikan dengan benar. Sementara itu, Decision Tree menghasilkan tiga kesalahan prediksi pada kelas OFF yang diklasifikasikan sebagai ON.

Dengan demikian, Random Forest memiliki kinerja lebih baik dibandingkan Decision Tree pada pengujian dataset ini. Namun, pengujian menggunakan dataset atau periode pengamatan lain tetap diperlukan untuk mengetahui kemampuan generalisasi model.
