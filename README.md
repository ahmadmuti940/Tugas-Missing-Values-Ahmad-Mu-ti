# Tugas Data Preprocessing - Mengatasi Missing Values

Repositori ini dibuat untuk memenuhi tugas mata kuliah Bussiness Intelligence dalam melakukan tahapan *data preprocessing* pada dataset yang memiliki data kosong (*missing values*).

## Identitas
* **Nama:** Ahmad Mu'ti Rosyad
* **NIM:** 2433024

## Kriteria Dataset
* **Nama File:** `Social_Network_2433024.csv`
* **Jumlah Baris:** 17 Baris (Minimal 15 baris)
* **Jumlah Data Kosong (Missing Values):** Berjumlah tepat 7 data kosong yang tersebar di kolom `Age` dan `EstimatedSalary`.

## Tahapan Preprocessing yang Dilakukan
1. **Import Dataset:** Membaca data dengan menghilangkan kolom `User ID` karena tidak relevan untuk training model.
2. **Handling Missing Values:** Mengisi 7 data kosong (`NaN`) menggunakan strategi nilai rata-rata (`mean`) dengan `SimpleImputer`.
3. **Encoding Categorical Data:** Mengubah kolom teks `Gender` (Male/Female) menjadi variabel biner biner (0 dan 1) memanfaatkan `OneHotEncoder` dan `ColumnTransformer`.
4. **Splitting Dataset:** Membagi data menjadi *Training Set* (80%) dan *Test Set* (20%) secara konsisten menggunakan `train_test_split(random_state=1)`.
5. **Feature Scaling:** Menyetarakan skala nilai pada fitur numerik (`Age` dan `EstimatedSalary`) menggunakan `StandardScaler` agar performa model optimal.

## File dalam Repositori
* `Social_Network_2433024.csv` : File dataset mentah yang sudah dimodifikasi agar memiliki *missing values*.
* `Tugas_Missing_Values.ipynb` : File Jupyter Notebook (Google Colab) yang berisi baris kode preprocessing dari tahap awal hingga akhir tanpa *error*.
