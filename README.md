# UAS Teknik Optimasi Kelompok 13

Repositori ini berisi berkas komputasi untuk Take-Home Case Study Mata Kuliah Teknik Optimasi Semester Gasal 2026/2027, Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya.

## Informasi Tugas dan Kelompok

| Keterangan | Informasi |
| :--- | :--- |
| **Mata Kuliah** | Teknik Optimasi |
| **Dosen Pengampu** | Dr. Belgis Ainatul Iza, S.Si., M.Mat. |
| **Kelompok** | Kelompok 13 |
| **Dataset Tahap 1** | `Matriks_Penugasan` (`data/Dataset_Optimasi_EV.xlsx`) |
| **Dataset Tahap 2** | `Data_4` (`data/Dataset_Optimasi_EV.xlsx`) |
| **Skenario Eksperimen** | Skenario 4: Pengetatan ambang batas aman kapasitas menjadi 75% |

### Anggota Kelompok 13

| No. | Kode | Nama Lengkap | NIM |
| :---: | :---: | :--- | :--- |
| 1 | Agt. 1 | Diyanti Pratiwi | 24031554016 |
| 2 | Agt. 2 | Kartika Nur Savira | 24031554049 |
| 3 | Agt. 3 | Rahmawati Dian Pratiwi | 24031554183 |
| 4 | Agt. 4 | Maria Agatha Metri Tetrajati | 24031554189 |

## Struktur Repositori

| Berkas / Direktori | Deskripsi |
| :--- | :--- |
| `UAS_Teknik_Optimasi_Kelompok_13.ipynb` | Notebook utama terdiri dari Tahap 1 (Bagian 1A dan 1B) serta Tahap 2 (Bagian 2A dan 2B). |
| `data/Dataset_Optimasi_EV.xlsx` | Dataset operasional armada dan deret waktu baterai kendaraan listrik. |
| `UAS Optimasi 2026.pdf` | Dokumen panduan resmi Take-Home Case Study. |
| `requirements.txt` | Daftar pustaka Python yang diperlukan untuk menjalankan notebook. |
| `.gitignore` | Konfigurasi berkas yang diabaikan oleh Git. |

## Ringkasan Hasil Komputasi

### Tahap 1: Masalah Penugasan Armada (Assignment Problem)
- **Bagian 1A (Kondisi Normal):** Total biaya operasional optimal $Z_{1A} = 750{,}00$ ribu Rupiah (diverifikasi melalui `scipy.optimize.linear_sum_assignment` dan Metode Hungarian, dengan 4 kombinasi optimal alternatif ekuivalen).
- **Bagian 1B (Skenario 4):** Median laju degradasi armada bernilai `0,2305 %/siklus`. Unit `Baterai_2` (`0,252 %/siklus`) dan `Baterai_4` (`0,239 %/siklus`) dikenakan penalti biaya 15% pada seluruh rute. Total biaya optimal meningkat menjadi $Z_{1B} = 794{,}25$ ribu Rupiah dengan selisih $\Delta Z_1 = +44{,}25$ ribu Rupiah (`+5,90%`).

### Tahap 2: Penjadwalan Penggantian dan Mode Pengisian Baterai (ILP)
- **Bagian 2A (Kondisi Normal pada `Data_4`):** Diselesaikan menggunakan `scipy.optimize.milp` (solver HiGHS) dengan linearisasi Big-M ($M = 100$). Diperoleh total biaya siklus hidup optimal $Z_{2A} = 7.780{,}94$ ribu Rupiah, terdiri atas biaya *Normal Charging* `3.990,28` ribu Rupiah (90 siklus), *Fast Charging* `1.848,89` ribu Rupiah (60 siklus, tepat memenuhi kuota 40%), dan 1 kali penggantian baterai pada siklus ke-75 sebesar `1.941,77` ribu Rupiah. Kapasitas efektif minimum tercatat sebesar `70,12%` pada siklus ke-150.
- **Bagian 2B (Skenario 4 pada `Data_4`):** Ambang batas aman kapasitas diperketat menjadi `75%` dengan kuota penggantian maksimal `3` kali (diverifikasi melalui solver library `scipy.optimize.milp` dan pencarian manual DFS *branch-and-bound*). Total biaya siklus hidup optimal meningkat menjadi $Z_{2B} = 7.842{,}92$ ribu Rupiah dengan selisih $\Delta Z_2 = +61{,}98$ ribu Rupiah (`+0,797%`), yang terdiri atas selisih biaya penggantian `+2,92` ribu Rupiah dan selisih biaya pengisian `+59,06` ribu Rupiah. Penggantian baterai tetap dilakukan `1` kali (kuota tambahan tidak terpakai) dengan pergeseran dari siklus ke-75 menjadi siklus ke-78 (`1.944,69` ribu Rupiah), pemanfaatan *Fast Charging* berkurang dari `60` menjadi `57` siklus (`38,0%`), dan kapasitas efektif minimum tercatat sebesar `75,03%`.

## Dependensi dan Cara Menjalankan

Untuk menjalankan notebook, diperlukan Python 3 dan seluruh pustaka pada `requirements.txt`. Instalasi dapat dilakukan melalui perintah berikut:

```bash
pip install -r requirements.txt
```

Setelah instalasi selesai, buka dan jalankan notebook utama `UAS_Teknik_Optimasi_Kelompok_13.ipynb` menggunakan Jupyter Notebook atau VS Code.
