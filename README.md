# Klasifikasi Serangan Jaringan Menggunakan Random Forest

Proyek kelompok mata kuliah **Machine Learning**, Teknik Informatika, Universitas Indraprasta PGRI.
Dataset: **NSL-KDD** (Kaggle). Metode: **Random Forest** (100 pohon, `random_state=42`).

## Anggota kelompok

| No | Nama | NPM |
|:--:|------|-----|
| 1 | Mochamad Iqbal Kasuma | 202343500504 |
| 2 | Muhammad Ibnu Alfarizi | 202343500498 |
| 3 | Nicolaus Yulian | 202343500428 |
| 4 | Ahya Nur Wahyudin | 202343500534 |

## Isi repositori

| File | Fungsi |
|------|--------|
| `RandomForest_NSLKDD_Colab.ipynb` | Notebook lengkap. Bisa dijalankan di Google Colab, data diunduh otomatis. |
| `index.html` | Aplikasi web "Detektor serangan jaringan". |
| `model.json` | Model Random Forest yang sudah dilatih (100 pohon) untuk aplikasi web. |
| `meta.json`, `sample.json` | Data pendukung aplikasi: contoh koneksi, hasil evaluasi, sampel uji. |

## Hasil

| Pengujian | Akurasi |
|-----------|---------|
| Data uji KDDTest+ (22.544 koneksi, ada jenis serangan baru) | **77,07%** |
| Split 80:20 dari KDDTrain+ (serangan sejenis) | **99,9%** |

Model sangat baik mengenali lalu lintas normal (recall 97%), tetapi sebagian serangan baru yang tidak ada di data latih masih lolos (recall serangan 62%).

## Cara menjalankan

**Google Colab**: unggah `RandomForest_NSLKDD_Colab.ipynb` ke colab.research.google.com, lalu pilih *Runtime > Run all*. File `KDDTrain+.txt` dan `KDDTest+.txt` diunduh otomatis.

**Aplikasi web**: buka `index.html` lewat server statis (misalnya GitHub Pages). Model dijalankan langsung di browser, tidak ada data yang dikirim ke server.
