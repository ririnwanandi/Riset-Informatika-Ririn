# Dataset Rencana Riset Kecil

**Dataset:** Irrigation-Dataset, dataset yang berisi data kondisi lingkungan dan kelembaban tanah untuk klasifikasi status pengairan tanaman.

**Sumber yang dipakai:** Mendeley Data, *Irrigation-Dataset* — [https://data.mendeley.com/datasets/67gkrzbwrr/1](https://data.mendeley.com/datasets/67gkrzbwrr/1), 
DOI: 10.17632/67gkrzbwrr.1.

## Karakteristik Dataset
| **Atribut** | **Keterangan** |
|---|---|
| Nama dataset | Irrigation-Dataset |
| Jumlah data awal | 3.589 baris |
| Jumlah data setelah pembersihan | 3.588 baris |
| Jumlah fitur masukan | 5 atribut |
| Variabel target | `irrigation` |
| Kelas target | ON (1) dan OFF (0) |
| Jenis data | Data kelembaban tanah dan kondisi lingkungan |
| Sumber data | Mendeley Data |

## Struktur Data

Dataset memiliki atribut yang menggambarkan kondisi tanaman dan lingkungan, yaitu:

- `Time`: waktu pencatatan data.
- `crop type`: jenis tanaman.
- `Temperature`: temperatur lingkungan.
- `Humidity`: kelembaban udara.
- `Soil Moisture`: kelembaban tanah.
- `Soil Temperature`: temperatur tanah.
- `irrigation`: status pengairan (ON/OFF).
- `best time`: informasi waktu pengairan yang tersedia pada dataset.

## Fitur yang Dipakai

| **Atribut** | **Peran** | **Keterangan** |
|---|---|---|
| `crop type` | Fitur masukan | Jenis tanaman |
| `Temperature` | Fitur masukan | Temperatur lingkungan |
| `Humidity` | Fitur masukan | Kelembaban udara |
| `Soil Moisture` | Fitur masukan | Kelembaban tanah |
| `Soil Temperature` | Fitur masukan | Temperatur tanah |
| `irrigation` | Target | Status pengairan ON/OFF |

Atribut `Time` digunakan untuk mengurutkan data secara kronologis sebelum pembagian dataset, bukan sebagai fitur masukan. Atribut `best time` tidak digunakan sebagai fitur karena berpotensi menyebabkan *data leakage* dalam proses klasifikasi.

## Rencana Penggunaan

Dataset digunakan untuk membandingkan kinerja algoritma Decision Tree dan Random Forest dalam mengklasifikasikan status pengairan berdasarkan kelembaban tanah dan kondisi lingkungan.

Tahapan penggunaan dataset meliputi:

1. Melakukan eksplorasi dan pemeriksaan data.
2. Membersihkan data yang memiliki nilai target kosong sehingga diperoleh 3.588 baris.
3. Menangani nilai kosong pada fitur menggunakan median berdasarkan data latih.
4. Mengurutkan data berdasarkan waktu dan membaginya secara kronologis dengan rasio 80:20.
5. Menggunakan 2.870 baris untuk data latih dan 718 baris untuk data uji.
6. Melatih dan menguji model Decision Tree serta Random Forest.
7. Mengevaluasi model menggunakan Accuracy, Precision, Recall, dan F1-Score serta menganalisis Feature Importance.

Berkas dataset digunakan sebagai sumber data eksperimen penelitian dan disimpan pada folder `UTS/Dataset`.
