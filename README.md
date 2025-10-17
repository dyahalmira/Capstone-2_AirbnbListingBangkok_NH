# 🗺️ Dari Data Mentah Hingga Strategi Profit: Analisis Pasar Airbnb [Nama Kota/Wilayah Anda]

Proyek ini mendokumentasikan proses analisis pasar Airbnb, mengubah set data besar menjadi panduan investasi yang terfokus pada profitabilitas dan kinerja berbasis lokasi (kecamatan).

---

## 💾 Tahap 1: Mendisiplinkan Data

Awalnya, data pasar ini penuh dengan "kebisingan" yang bisa menyesatkan analisis. Kami melakukan pembersihan data kritis (Data Cleaning) sebelum memulai analisis:

1.  **Pengendalian Outlier Harga dan Tingkat Hunian:**
    * **Harga:** Kami memotong *outlier* harga ekstrem dan memutuskan menggunakan **Median Price** sebagai metrik utama, karena data harga *skewed* (tidak terdistribusi normal).
    * **Occupancy Rate (OR):** Kami mengoreksi nilai OR yang tidak logis (> 100%) agar skalanya menjadi 0-1, yang memungkinkan perbandingan *demand* yang valid antar-wilayah.
2.  **Penanganan Data Kosong (Imputasi):**
    * **Data Review:** Kami mengisi nilai yang kosong pada metrik ulasan (review) dengan nilai 0, mengasumsikan *listing* yang belum memiliki ulasan setara dengan kinerja ulasan nol pada saat itu.

---

## 📊 Tahap 2: Menganalisa Peningkatan Revenue (Analisis Wilayah)

Setelah data bersih, analisis berfokus pada dua pertanyaan utama: "Di mana lokasi terbaik untuk berinvestasi?" dan "Strategi *stay type* apa yang menghasilkan pendapatan tertinggi?"

1.  **Pemetaan Kinerja (Analisis Kuadran):** Kami membuat grafik perbandingan (Scatter Plot) yang memplot **Occupancy Rate (OR)** melawan **Median Price** di setiap kecamatan.
2.  **Analisis RevPAN (Profitabilitas):** Kami menghitung metrik **RevPAN (Revenue Per Available Night)** untuk setiap kategori durasi inap, mengidentifikasi segmen pasar yang paling efisien.

---

## 💡 Tahap 3: Rekomendasi Bisnis Berbasis Wilayah

Analisis ini menghasilkan saran investasi yang kuat, berlandaskan pada karakteristik geografis dan kinerja pasar:

* **Prioritas Investasi (Wilayah):** Wilayah seperti **Samphanthawong** teridentifikasi sebagai pilihan utama karena **OR dan Median Price tertinggi** di kuadran.
* **Optimalisasi Revenue (Stay Type):** Analisis RevPAN menunjukkan bahwa segmen **31+ Days (Long-Term Stay)** menawarkan pendapatan tertinggi per malam yang tersedia.

---

## ⚙️ Python Dependencies

Proyek ini menggunakan *library* berikut untuk proses *Data Cleaning*, perhitungan statistik, hingga pembuatan grafik eksplorasi awal:

| Library | Fungsi Utama dalam Proyek |
| :--- | :--- |
| **`pandas`** | Manajemen Data (DataFrame), *Data Cleaning*, dan Agregasi data (pengelompokan data per `neighbourhood`). |
| **`numpy`** | Operasi Matematika Cepat, digunakan untuk perhitungan koreksi **Occupancy Rate** dan manipulasi *array* data. |
| **`matplotlib`** | Pembuatan dasar dan kustomisasi visualisasi data (misalnya, grafik garis atau bar chart) untuk eksplorasi data awal. |
| **`seaborn`** | Digunakan untuk membuat visualisasi statistik yang lebih informatif dan estetik (misalnya, Box Plot atau Histogram) sebelum disajikan final di Tableau. |

---

