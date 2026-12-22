# GenreKu

**Klasifikasi genre musik berdasarkan fitur audio menggunakan K-Nearest Neighbor (KNN)**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hildaaarhmyynis/GenreKu/blob/main/Tubes_KNNGenreMusik_Final.ipynb)

Tugas Besar Mata Kuliah Kecerdasan Buatan, Semester Ganjil 2026/2027.

## Deskripsi
GenreKu memprediksi genre sebuah lagu dari karakteristik audionya. Model mengenali 10 genre: blues, classical, country, disco, hiphop, jazz, metal, pop, reggae, dan rock.

## Dataset
[GTZAN Music Genre Classification](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification), terdiri dari 1.000 lagu berdurasi 30 detik (100 lagu per genre).

## Metode
```mermaid
flowchart LR
    A[Berkas audio] --> B[Ekstraksi fitur] --> C[Normalisasi z-score] --> D[KNN] --> E[Prediksi genre]
```

- Pembagian data: 80% latih dan 20% uji
- Nilai k = 5, dipilih dengan 10-fold cross validation pada data latih
- Metrik jarak: Euclidean

## Hasil
| Pengujian | Akurasi |
|---|---|
| KNN Euclidean pada data uji | **72,0%** |
| KNN Manhattan pada data uji | 67,5% |
| Tanpa normalisasi | 26,0% |
| 10 lagu di luar dataset (model 53 fitur) | 60,0% |

Rata-rata F1-score pada data uji adalah 0,719. Genre classical paling mudah dikenali (F1 0,844), sedangkan disco paling sulit (F1 0,579).

## Struktur Repository
| Nama | Keterangan |
|---|---|
| `Tubes_KNNGenreMusik_Final.ipynb` | Kode program |
| `perhitungan_manual/` | Perhitungan manual KNN |
| `sample_lagu/` | Fitur audio GTZAN (CSV) |
| `hasil_program/` | Output notebook (PDF) |

## Cara Menjalankan
1. Buka notebook melalui tombol **Open in Colab**.
2. Siapkan akses Kaggle dan Google Drive.
3. Pilih **Runtime > Run all**.
4. Unggah lagu uji saat diminta. Cantumkan genre di akhir nama berkas, misalnya `judul-jazz.mp3`.

## Perhitungan Manual
<details>
<summary>Lihat perhitungan (6 data latih, 2 fitur, k = 3)</summary>

Hasil prediksi adalah blues, sedangkan genre sebenarnya country.

![Halaman 1](perhitungan_manual/1.jpg)
![Halaman 2](perhitungan_manual/2.jpg)
![Halaman 3](perhitungan_manual/3.jpg)

</details>

## Keterbatasan
- Dataset berisi lagu lama dan sebagian labelnya diketahui keliru.
- Terdapat 4 sampel uji yang identik dengan data latih.
- Model hanya mengenali 10 genre.

## Tim Penyusun
- Hilda Rahmayani S - 101032400010
- Farah Fadhilah - 101032430007 
- Saraya Abharina - 101032400191
