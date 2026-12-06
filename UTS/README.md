**PROPOSAL PENELITIAN**
# Perbandingan Kinerja Algoritma Decision Tree dan Random Forest dalam Klasifikasi Status Pengairan Menggunakan Data Kelembaban Tanah dan Lingkungan. 

**1. LATAR BELAKANG**

Sektor pertanian membutuhkan pengelolaan pengairan yang tepat untuk mendukung pertumbuhan tanaman dan mengoptimalkan penggunaan air. Pemberian air yang tidak sesuai dengan kebutuhan tanaman dapat menyebabkan pemborosan air maupun kondisi tanah yang kurang optimal. Oleh karena itu, diperlukan pendekatan yang dapat membantu menentukan status pengairan berdasarkan kondisi tanah dan lingkungan. Salah satu pendekatan yang dapat digunakan adalah pemanfaatan teknologi machine learning untuk menganalisis data dan menghasilkan klasifikasi status pengairan.

Data kelembaban tanah menjadi salah satu informasi penting dalam menentukan kebutuhan pengairan. Selain itu, kondisi lingkungan seperti temperatur dan kelembaban udara juga dapat memberikan informasi tambahan dalam proses pengambilan keputusan. Penelitian sebelumnya telah menunjukkan pemanfaatan metode machine learning untuk mendukung pengelolaan irigasi dan analisis kelembaban tanah. Berbagai algoritma dapat digunakan untuk mempelajari pola hubungan antara atribut lingkungan dengan keputusan pengairan, sehingga memungkinkan dilakukannya klasifikasi berdasarkan data yang tersedia.

Algoritma Decision Tree dan Random Forest merupakan dua metode machine learning yang dapat digunakan untuk permasalahan klasifikasi. Decision Tree melakukan klasifikasi berdasarkan serangkaian aturan keputusan yang dibentuk dari atribut masukan. Sementara itu, Random Forest menggabungkan sejumlah pohon keputusan untuk menghasilkan prediksi berdasarkan hasil dari beberapa model. Kedua algoritma tersebut memiliki pendekatan yang berbeda sehingga menarik untuk dibandingkan dalam mengklasifikasikan status pengairan berdasarkan data kelembaban tanah dan kondisi lingkungan.

Penelitian ini menggunakan dataset Irrigation-Dataset yang tersedia pada Mendeley Data. Dataset tersebut berisi data pengamatan terkait kondisi lingkungan dan kelembaban tanah serta status pengairan. Penelitian difokuskan pada perbandingan kinerja algoritma Decision Tree dan Random Forest dalam mengklasifikasikan status pengairan ON dan OFF. Hasil klasifikasi dievaluasi menggunakan metrik Accuracy, Precision, Recall, dan F1-Score. Selain itu, analisis feature importance dilakukan untuk mengetahui atribut yang memiliki kontribusi relatif terhadap proses klasifikasi. Melalui penelitian ini, diharapkan dapat diketahui algoritma yang memberikan kinerja lebih baik pada dataset yang digunakan serta atribut yang paling berkontribusi dalam menentukan status pengairan.

# 2. Rumusan Masalah 
1. Bagaimana penerapan algoritma Decision Tree dan Random Forest dalam mengklasifikasikan status pengairan berdasarkan data kelembaban tanah dan kondisi lingkungan?
2. Bagaimana perbandingan kinerja algoritma Decision Tree dan Random Forest berdasarkan metrik Accuracy, Precision, Recall, dan F1-Score?
3. Atribut apa yang memiliki kontribusi relatif paling besar dalam proses klasifikasi status pengairan berdasarkan analisis feature importance pada kedua algoritma?

**3. Tujuan Penelitian**
1. Menerapkan algoritma Decision Tree dan Random Forest untuk mengklasifikasikan status pengairan berdasarkan data kelembaban tanah dan kondisi lingkungan.
2. Membandingkan kinerja kedua algoritma menggunakan metrik Accuracy, Precision, Recall, dan F1-Score untuk mengetahui perbedaan performa klasifikasinya.
3. Mengidentifikasi atribut yang memiliki kontribusi relatif paling besar dalam proses klasifikasi status pengairan menggunakan analisis feature importance.

**4. Metode Penelitian**
Penelitian ini menggunakan pendekatan kuantitatif dengan metode eksperimen untuk membandingkan kinerja algoritma *Decision Tree* dan *Random Forest* dalam klasifikasi status pengairan. Dataset yang digunakan adalah *Irrigation-Dataset* dari Mendeley Data, dengan atribut masukan berupa jenis tanaman, temperatur, kelembaban udara, kelembaban tanah, dan temperatur tanah. Status pengairan ON dan OFF digunakan sebagai variabel target.
Tahapan penelitian meliputi pengumpulan dan eksplorasi dataset, prapemrosesan data, pembagian dataset secara kronologis dengan rasio 80:20, pelatihan kedua algoritma, serta pengujian menggunakan data pengujian. Selanjutnya, kinerja model dibandingkan berdasarkan metrik Accuracy, *Precision*, *Recall*, dan *F1-Score*. Analisis *confusion matrix* digunakan untuk melihat hasil klasifikasi, sedangkan *feature importance* digunakan untuk mengetahui kontribusi relatif setiap atribut terhadap proses klasifikasi.


# Research Gap

## Penelitian Terdahulu

| No. | Peneliti (Tahun) | Fokus Penelitian | Research Gap |
|---|---|---|---|
| 1 | Challa et al. (2024) [8] | Prediksi kelembaban tanah menggunakan beberapa algoritma Machine Learning. | Berfokus pada prediksi kelembaban tanah, sedangkan penelitian ini berfokus pada klasifikasi status pengairan ON/OFF. |
| 2 | Roy et al. (2024) [12] | Sistem irigasi cerdas menggunakan kombinasi Decision Tree dan Random Forest. | Menggunakan pendekatan gabungan, sedangkan penelitian ini membandingkan kedua algoritma secara terpisah. |
| 3 | Jawad et al. (2025) [15] | Pengurangan pemborosan air menggunakan metode Hybrid ANN. | Menggunakan pendekatan ANN, sedangkan penelitian ini menggunakan Decision Tree dan Random Forest untuk klasifikasi pengairan. |
