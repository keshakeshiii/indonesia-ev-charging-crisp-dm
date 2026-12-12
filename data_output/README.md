
# Folder Luaran Data (Deployment Output)

Folder ini menyimpan ringkasan hasil pemodelan *CatBoost Regressor* dan *Gradient Boosting Machine* (GBM), serta simulasi *Dynamic Total Cost of Ownership* (TCO) selama 36 bulan yang diekspor dari Google Colab ke Google Drive. Luaran data tersebut menjadi sumber utama dalam pengembangan dashboard interaktif untuk mendukung proses pengambilan keputusan berbasis data (*Data-Driven Decision Making*).

File luaran disusun dalam dua format, yaitu CSV untuk kebutuhan analisis data secara terperinci dan JSON untuk kebutuhan penyajian ringkasan informasi serta integrasi dengan aplikasi dashboard.

### 1. `FP_EV_Indonesia_Dashboard.csv`

Memuat 10.000 baris transaksi beserta hasil prediksi energi, penghematan biaya, BEP, dan status kelayakan TCO.

File ini memuat data transaksi pengisian energi sepeda motor listrik beserta hasil pengolahan data dan pemodelan *Machine Learning*. Informasi yang disajikan mencakup:

- Karakteristik pengguna sepeda motor listrik.
- Distribusi transaksi berdasarkan wilayah.
- Jenis infrastruktur pengisian energi.
- Karakteristik konsumsi energi kendaraan.
- Hasil prediksi kebutuhan energi.
- Estimasi penghematan biaya operasional.
- Simulasi *Dynamic Total Cost of Ownership* selama 36 bulan.
- Analisis titik impas (*Break-Even Point*).
- Status kelayakan ekonomi berdasarkan simulasi TCO.

File ini digunakan sebagai sumber data utama untuk visualisasi, penyaringan data (*filtering*), perbandingan indikator, dan analisis interaktif pada dashboard.

### 2. `FP_EV_Indonesia_Summary.json`

Memuat ringkasan KPI nasional, metrik evaluasi model, dan agregasi 38 provinsi untuk Dashboard Google AI Studio.

File ini menyimpan hasil agregasi pengolahan data dalam format terstruktur yang mendukung integrasi dengan aplikasi web. Informasi yang disajikan meliputi:

- *Key Performance Indicators* (KPI) nasional.
- Ringkasan karakteristik konsumsi energi.
- Hasil evaluasi performa model CatBoost dan GBM.
- Ringkasan prediksi kebutuhan energi.
- Ringkasan penghematan biaya operasional.
- Hasil simulasi kelayakan ekonomi.
- Agregasi data pada 38 provinsi di Indonesia.

Penggunaan format JSON bertujuan untuk mempermudah pertukaran data antara hasil pengolahan Google Colab dan aplikasi dashboard Google AI Studio.

Pemisahan kedua format luaran tersebut bertujuan untuk meningkatkan efisiensi pengelolaan data, mempermudah integrasi antarsistem, serta mendukung pengembangan dashboard yang terstruktur, informatif, dan mudah diperbarui.

---

# Desain UI (Google Stitch) & Aplikasi Dashboard (Google AI Studio)

Pengembangan dashboard dilakukan melalui pendekatan yang mengintegrasikan perancangan antarmuka pengguna (*User Interface/User Experience*) dengan implementasi aplikasi web interaktif.

Pendekatan ini bertujuan untuk menerjemahkan hasil pengolahan data, pemodelan Machine Learning, dan simulasi ekonomi menjadi informasi visual yang lebih mudah dipahami dan dimanfaatkan oleh pengguna dalam pengambilan keputusan.

## 1. Desain UI/UX – Google Stitch

- **Platform:** [Google Stitch](https://stitch.withgoogle.com)
- **Fungsi Utama:** Perancangan antarmuka dan pengalaman pengguna dashboard.
- **Struktur Dashboard:** Menggunakan tata letak dua tab utama.

Perancangan antarmuka memperhatikan aspek keterbacaan informasi, konsistensi visual, kemudahan navigasi, serta efektivitas penyampaian hasil analisis.

Pembagian dashboard menjadi dua tab bertujuan untuk memisahkan fokus analisis operasional dan analisis kelayakan ekonomi agar pengguna dapat memahami informasi secara sistematis.

### Tab 1 – Peramalan Energi & Profil Operasional

Tab ini berfokus pada penyajian hasil analisis karakteristik penggunaan sepeda motor listrik dan prediksi kebutuhan energi berdasarkan hasil pemodelan Machine Learning.

Informasi yang disajikan meliputi:

- KPI konsumsi energi nasional.
- Distribusi aktivitas pengisian energi pada 38 provinsi.
- Profil karakteristik pengguna sepeda motor listrik.
- Segmentasi pengguna berdasarkan aktivitas operasional.
- Perbandingan jenis infrastruktur pengisian energi.
- Pola konsumsi energi berdasarkan wilayah.
- Karakteristik durasi dan biaya pengisian.
- Hasil prediksi kebutuhan energi menggunakan CatBoost dan GBM.
- Perbandingan performa model Machine Learning.
- Identifikasi wilayah potensial untuk pengembangan infrastruktur pengisian.

Informasi tersebut disajikan melalui indikator KPI, grafik, tabel, dan visualisasi interaktif sehingga pengguna dapat mengidentifikasi pola konsumsi energi, memahami karakteristik operasional, serta mengevaluasi kebutuhan infrastruktur pengisian.

### Tab 2 – Simulasi Dynamic TCO & Analisis BEP

Tab ini berfokus pada analisis kelayakan ekonomi penggunaan armada sepeda motor listrik melalui simulasi *Total Cost of Ownership* (TCO) selama periode 36 bulan.

Informasi dan fitur yang dirancang meliputi:

- Simulasi biaya kepemilikan kendaraan selama 36 bulan.
- Perbandingan biaya operasional kendaraan listrik dan kendaraan konvensional.
- Estimasi biaya konsumsi energi.
- Estimasi penghematan biaya operasional.
- Perbandingan akumulasi pengeluaran.
- Analisis *Break-Even Point* (BEP).
- Estimasi waktu pengembalian investasi.
- Simulasi perubahan parameter biaya operasional.
- Analisis skenario penggunaan kendaraan.
- Evaluasi status kelayakan ekonomi berdasarkan TCO.

Simulasi dinamis dirancang untuk memungkinkan pengguna mengevaluasi berbagai skenario berdasarkan perubahan parameter biaya dan karakteristik penggunaan kendaraan.

Hasil analisis diharapkan dapat menjadi dasar pertimbangan dalam menentukan kelayakan investasi, efisiensi biaya operasional, serta strategi transisi menuju penggunaan armada sepeda motor listrik.

## 2. Aplikasi Web Interaktif – Google AI Studio

- **Platform:** [Google AI Studio](https://aistudio.google.com)
- **Fungsi Utama:** Implementasi dan publikasi aplikasi dashboard interaktif.
- **Sumber Data:** File output CSV dan JSON dari Google Drive.
- **Referensi Antarmuka:** Hasil desain UI/UX dari Google Stitch.

Google AI Studio digunakan sebagai platform implementasi aplikasi dashboard berdasarkan rancangan antarmuka yang telah dibuat menggunakan Google Stitch.

Aplikasi dirancang untuk mengintegrasikan hasil pengolahan data, prediksi model Machine Learning, serta simulasi ekonomi ke dalam satu sistem visualisasi yang terpusat.

Fitur utama aplikasi dashboard yang dirancang meliputi:

- Visualisasi KPI nasional.
- Penyaringan data berdasarkan wilayah dan kategori (*Interactive Filtering*).
- Eksplorasi karakteristik konsumsi energi.
- Perbandingan indikator operasional.
- Visualisasi hasil pemodelan Machine Learning.
- Penyajian grafik dan tabel interaktif.
- Simulasi Dynamic TCO selama 36 bulan.
- Analisis Break-Even Point (BEP).
- Evaluasi penghematan biaya operasional.
- Penyajian informasi pendukung pengambilan keputusan bisnis.

Publikasi aplikasi web bertujuan untuk meningkatkan aksesibilitas hasil analisis sehingga pengguna dapat memperoleh informasi dan melakukan eksplorasi data tanpa harus menjalankan ulang kode pemrograman pada Google Colab.

---

# Integrasi Data & Dashboard

Integrasi data dan dashboard merupakan bagian dari tahapan **Deployment** dalam kerangka metodologi **CRISP-DM (*Cross-Industry Standard Process for Data Mining*)**.

Tahapan ini bertujuan untuk mengimplementasikan hasil pengolahan data dan pemodelan menjadi sistem pendukung keputusan yang dapat dimanfaatkan secara praktis.

Integrasi dilakukan melalui pembagian fungsi beberapa platform yang saling mendukung, mulai dari pengolahan data, penyimpanan hasil analisis, perancangan antarmuka, hingga implementasi aplikasi web interaktif.

## 1. Data Processing & Modeling

**Platform:** Google Colab

Google Colab digunakan untuk pengolahan data, pemodelan Machine Learning, evaluasi model, dan simulasi kelayakan ekonomi.

Tahapan pengolahan data meliputi:

- Pemahaman karakteristik data (*Data Understanding*).
- Pembersihan data (*Data Cleaning*).
- Eksplorasi data (*Exploratory Data Analysis*).
- Pembentukan variabel (*Feature Engineering*).
- Persiapan data pemodelan (*Data Preparation*).
- Pengembangan model CatBoost Regressor.
- Pengembangan model Gradient Boosting Machine (GBM).
- Evaluasi dan perbandingan performa model.
- Prediksi kebutuhan energi sepeda motor listrik.
- Simulasi Dynamic TCO selama 36 bulan.
- Analisis Break-Even Point (BEP).
- Ekspor hasil pengolahan data dalam format CSV dan JSON.

Hasil pemodelan tersebut selanjutnya dimanfaatkan dalam analisis operasional dan simulasi kelayakan ekonomi armada sepeda motor listrik.

## 2. Data Storage

**Platform:** Google Drive

Google Drive digunakan sebagai media penyimpanan file luaran CSV dan JSON yang dihasilkan melalui proses pengolahan data di Google Colab.

Penyimpanan data secara terpusat bertujuan untuk:

- Mempermudah pengelolaan file hasil pengolahan data.
- Mendukung kolaborasi antaranggota tim.
- Menyediakan dokumentasi hasil analisis.
- Mempermudah akses terhadap hasil pemodelan.
- Mendukung integrasi data dengan aplikasi dashboard.
- Mempermudah proses pemeliharaan dan pembaruan data.
- Menjaga konsistensi sumber data yang digunakan dalam dashboard.

Penggunaan Google Drive juga mendukung proses pembaruan data apabila terdapat perubahan dataset, parameter pemodelan, maupun skenario simulasi ekonomi.

## 3. UI/UX Design

**Platform:** Google Stitch

Google Stitch digunakan untuk merancang antarmuka dashboard yang informatif, intuitif, dan interaktif.

Proses perancangan mencakup:

- Penyusunan struktur halaman dashboard.
- Pengaturan hierarki informasi.
- Perancangan tata letak dua tab utama.
- Pemilihan komponen visualisasi data.
- Penempatan indikator KPI.
- Perancangan grafik dan tabel.
- Pengaturan navigasi antartab.
- Konsistensi warna, tipografi, dan elemen visual.
- Perancangan komponen interaktif.
- Optimalisasi pengalaman pengguna (*User Experience*).

Rancangan antarmuka berorientasi pada kebutuhan pengguna (*User-Centered Design*) agar informasi yang bersifat kompleks, seperti hasil prediksi Machine Learning dan simulasi kelayakan investasi, dapat disampaikan secara lebih sederhana dan mudah dipahami.

## 4. Dashboard Deployment

**Platform:** Google AI Studio

Google AI Studio digunakan untuk mengimplementasikan desain antarmuka dan mengintegrasikan hasil pengolahan data ke dalam aplikasi web interaktif.

Tahapan implementasi dashboard meliputi:

- Implementasi desain antarmuka dari Google Stitch.
- Integrasi sumber data CSV dan JSON.
- Penyajian indikator KPI nasional.
- Visualisasi hasil analisis operasional.
- Visualisasi hasil prediksi Machine Learning.
- Implementasi fitur penyaringan data.
- Implementasi simulasi Dynamic TCO.
- Penyajian hasil analisis Break-Even Point.
- Pengujian fungsi dan konsistensi informasi dashboard.
- Publikasi aplikasi web interaktif.

Implementasi dashboard bertujuan untuk menjembatani hasil analisis teknis dengan kebutuhan pengguna bisnis sehingga informasi tidak hanya berhenti pada output pemodelan, tetapi dapat dimanfaatkan sebagai dasar evaluasi dan pengambilan keputusan.

## 5. Business Decision Support

Dashboard dirancang untuk mendukung pengambilan keputusan terkait kebutuhan energi, efisiensi operasional, penghematan biaya, kelayakan investasi, dan optimasi *Total Cost of Ownership* (TCO) armada sepeda motor listrik di Indonesia.

Dari perspektif Manajemen Operasional dan Manajemen Rantai Pasok (*Supply Chain Management*), dashboard diharapkan dapat mendukung beberapa kebutuhan pengambilan keputusan, antara lain:

- **Energy Demand Planning:** Mendukung perencanaan kebutuhan energi berdasarkan karakteristik penggunaan sepeda motor listrik dan hasil pemodelan prediktif.

- **Fleet Operational Efficiency:** Mendukung evaluasi efisiensi operasional armada berdasarkan konsumsi energi, biaya, dan karakteristik penggunaan kendaraan.

- **Charging Infrastructure Planning:** Mendukung perencanaan kebutuhan infrastruktur pengisian energi berdasarkan distribusi aktivitas pengisian dan karakteristik wilayah.

- **Regional Development Analysis:** Mengidentifikasi wilayah potensial untuk pengembangan infrastruktur dan ekosistem sepeda motor listrik.

- **Operational Cost Saving:** Mengevaluasi potensi penghematan biaya operasional melalui penggunaan kendaraan listrik dibandingkan kendaraan konvensional.

- **Investment Feasibility Analysis:** Mendukung evaluasi kelayakan investasi pengadaan armada sepeda motor listrik berdasarkan simulasi ekonomi.

- **Break-Even Point Analysis:** Mengestimasi waktu pencapaian titik impas investasi berdasarkan akumulasi biaya dan penghematan operasional.

- **Total Cost of Ownership Optimization:** Mendukung optimalisasi biaya kepemilikan kendaraan melalui simulasi Dynamic TCO selama 36 bulan.

- **Sustainable Transportation Strategy:** Mendukung penyusunan strategi transisi menuju sistem transportasi yang lebih efisien dan berkelanjutan.

---

# Arsitektur Integrasi Sistem

| Tahapan | Platform | Fungsi Utama | Luaran |
| :--- | :--- | :--- | :--- |
| Data Processing | Google Colab | Pembersihan dan eksplorasi data | Dataset terstruktur |
| Machine Learning | Google Colab | Pemodelan CatBoost dan GBM | Prediksi kebutuhan energi |
| Model Evaluation | Google Colab | Evaluasi performa model | Metrik evaluasi |
| Economic Simulation | Google Colab | Simulasi Dynamic TCO dan BEP | Analisis kelayakan ekonomi |
| Data Storage | Google Drive | Penyimpanan hasil pengolahan data | File CSV dan JSON |
| UI/UX Design | Google Stitch | Perancangan antarmuka dashboard | Desain UI/UX dua tab |
| Dashboard Deployment | Google AI Studio | Implementasi dan publikasi dashboard | Aplikasi web interaktif |
| Decision Support | Interactive Dashboard | Penyajian informasi pendukung keputusan | Rekomendasi dan pertimbangan bisnis |

---

# Business Value & Project Outcomes

Melalui integrasi Google Colab, Google Drive, Google Stitch, dan Google AI Studio, proyek ini dirancang untuk menghasilkan sistem pendukung keputusan (*Decision Support System*) yang menghubungkan kemampuan analisis data, pemodelan prediktif, simulasi ekonomi, dan visualisasi interaktif dalam satu alur kerja yang terintegrasi.

Nilai bisnis yang diharapkan dari pengembangan proyek ini meliputi:

- Peningkatan kualitas pengambilan keputusan berbasis data.
- Peningkatan efisiensi perencanaan kebutuhan energi.
- Optimalisasi biaya operasional armada.
- Peningkatan pemahaman terhadap karakteristik penggunaan sepeda motor listrik.
- Identifikasi peluang pengembangan infrastruktur pengisian.
- Evaluasi kelayakan investasi secara sistematis.
- Peningkatan aksesibilitas hasil analisis melalui dashboard interaktif.
- Dukungan terhadap strategi transformasi transportasi berkelanjutan.

Dengan demikian, implementasi CRISP-DM tidak hanya berorientasi pada keberhasilan pengembangan model Machine Learning, tetapi juga pada penciptaan nilai bisnis (*Business Value Creation*) melalui pemanfaatan hasil analisis untuk mendukung efisiensi operasional, optimalisasi biaya, perencanaan investasi, dan pengembangan ekosistem sepeda motor listrik yang berkelanjutan di Indonesia.
