# Folder Luaran Data (Deployment Output)
Folder ini menyimpan ringkasan hasil pemodelan CatBoost & GBM serta simulasi Dynamic TCO 36 bulan yang diekspor dari Google Colab ke Google Drive:

- `FP_EV_Indonesia_Dashboard.csv` (10.000 baris transaksi + hasil prediksi energi, penghematan biaya, BEP, dan status kelayakan TCO).
- `FP_EV_Indonesia_Summary.json` (Ringkasan KPI nasional, metrik evaluasi model, dan agregasi 38 provinsi untuk Dashboard Google AI Studio).

# Desain UI (Google Stitch) & Aplikasi Dashboard (Google AI Studio)
- **Desain UI/UX:** Dibuat menggunakan Google Stitch (`stitch.withgoogle.com`) dengan tata letak 2 tab (*Peramalan Energi & Profil Operasional* serta *Simulasi Dynamic TCO & Analisis BEP*).
- **Aplikasi Web Interaktif:** Dibangun dan dipublikasikan menggunakan Google AI Studio (`aistudio.google.com`) yang terhubung dengan output CSV/JSON dari Google Drive.

# Integrasi Data & Dashboard
- **Data Processing & Modeling:** Google Colab digunakan untuk pengolahan data, pemodelan machine learning, evaluasi model, dan simulasi kelayakan ekonomi.
- **Data Storage:** Google Drive digunakan sebagai media penyimpanan file luaran CSV dan JSON.
- **UI/UX Design:** Google Stitch digunakan untuk merancang antarmuka dashboard yang informatif, intuitif, dan interaktif.
- **Dashboard Deployment:** Google AI Studio digunakan untuk mengimplementasikan desain antarmuka dan mengintegrasikan hasil pengolahan data ke dalam aplikasi web interaktif.
- **Business Decision Support:** Dashboard dirancang untuk mendukung pengambilan keputusan terkait kebutuhan energi, efisiensi operasional, penghematan biaya, kelayakan investasi, dan optimasi Total Cost of Ownership (TCO) armada sepeda motor listrik di Indonesia.
