# ⚡ Peramalan Permintaan Energi dan Arbitrase Penghematan Biaya Operasional Menggunakan *CatBoost Regressor* dan *Gradient Boosting Machine* untuk Optimasi *Total Cost of Ownership* (TCO) Armada Sepeda Motor Listrik di Indonesia

[Notebook analisis](Analisis_CRISP_DM_Motor_Listrik.ipynb) · [GitHub Project](https://github.com/users/keshakeshiii/projects/1) · [Buka di Colab](https://colab.research.google.com/github/keshakeshiii/indonesia-ev-charging-crisp-dm/blob/main/Analisis_CRISP_DM_Motor_Listrik.ipynb) · [Dashboard Interaktif](https://sites.google.com/view/indonesia-ev-two-wheeler-fleet/full-page-embed)

**Sumber Data Primer:** Dataset publik Kaggle [**Indonesia EV Motor Listrik & SPKLU 2026**](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-ev-motor-listrik-spklu-telemetry-2026) (*10k EV 2-Wheeler Sessions & SPKLU Battery Swap Telemetry Indonesia 2026* - 10.000 baris, 38 provinsi).

**Integrasi File Google Drive:** File Excel dataset disimpan di `/content/drive/MyDrive/Colab Notebooks/Data Kaggle/indonesia_ev_motor_listrik_spklu.xlsx` dan dibaca langsung di Google Colab menggunakan `pd.read_excel()`.

**Jadwal Pengerjaan Tim:** **12 – 15 Desember 2026 (WIB)**. Seluruh progres dicatat pada kartu *Issue* (`EV-01` s.d. `EV-08`) di papan [GitHub Project](https://github.com/users/keshakeshiii/projects/1).

---

### 👥 Pembagian Peran & Peer Review

| Peran | Anggota | Tanggung Jawab Utama | Reviewer |
| :--- | :--- | :--- | :---: |
| **A · Koordinator / pemilik repo** | `@keshakeshiii` | *Business Understanding*, manajemen papan GitHub Projects, validasi lintas provinsi, *Run All* Colab, & pengumpulan URL final | **B** |
| **B · Data dan metodologi** | `@shabrinanadhifah` | Integrasi file Excel Google Drive, audit kualitas 10.000 data, *Data Preparation* (`city_tier` & *feature engineering*), pemodelan (*Bayesian Ridge, GBM, CatBoost*), ekspor `.csv`/`.json` ke Drive, & analisis sensitivitas Monte Carlo | **C** |
| **C · Dashboard dan QA** | `@riangermita-h` | Simulasi *Dynamic TCO* 36 bulan & BEP, desain antarmuka UI di **Google Stitch**, integrasi data & publikasi aplikasi di **Google AI Studio**, rekonsiliasi KPI, & uji filter | **A** |

---

### 📋 Rencana Kerja & Jadwal (12 – 15 Desember 2026)

| ID | Pekerjaan | PIC | Mulai | Target | Dependensi | Kriteria Selesai (*Definition of Done*) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| [EV-01](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/1) | Tujuan proyek, ruang lingkup CRISP-DM, & kriteria keberhasilan | A | 12 Des | 12 Des | — | Latar belakang 38 provinsi, tujuan bisnis, target $R^2 > 0,98$, & ambang BEP terdokumentasi di Colab |
| [EV-02](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/2) | Koneksi Google Drive & audit kualitas file Excel `indonesia_ev_motor_listrik_spklu.xlsx` | B | 12 Des | 12 Des | — | File Excel terbaca di Colab (`pd.read_excel`), terverifikasi 10.000 baris, 0 *missing values*, & 0 duplikat ID |
| [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3) | *Data Preparation* (`city_tier` nasional, *feature engineering*) & EDA | B | 13 Des | 13 Des | [EV-02](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/2) | Kategori bersih, fitur `soc_delta_pct`, biaya degradasi baterai, *opportunity cost* waktu tunggu, & grafik EDA selesai |
| [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4) | Pelatihan & evaluasi model (*Bayesian Ridge, GBM, CatBoost* + *5-Fold CV*) | A & B | 13 Des | 13 Des | [EV-01](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/1), [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3) | Perbandingan RMSE, MAE, & $R^2$ untuk `energy_consumed_kwh` & `cost_savings_vs_pertalite_idr` + grafik *Feature Importance* |
| [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | Simulasi *Dynamic TCO* 36 bulan, ekspor Drive, desain UI **Google Stitch**, & build **Google AI Studio** | B & C | 14 Des | 14 Des | [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3), [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4) | File `FP_EV_Indonesia_Dashboard.csv` & `Summary.json` tersimpan di Drive; UI Stitch selesai & aplikasi Google AI Studio terpublikasi |
| [EV-06](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/6) | QA data dashboard AI Studio, rekonsiliasi KPI, & uji skenario filter | C | 14 Des | 15 Des | [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | Angka KPI dashboard Google AI Studio cocok 100% dengan *notebook* Colab; seluruh filter & upload CSV berfungsi normal |
| [EV-07](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/7) | Simulasi sensitivitas Monte Carlo (Pertalite +10%–25%), rekomendasi, & *peer review* | B | 15 Des | 15 Des | [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4), [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | Matriks rekomendasi manajerial tersusun & seluruh perhitungan telah diperiksa silang antar-anggota |
| [EV-08](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/8) | *Run All* di Google Colab, lampiran *screenshot* Stitch/AI Studio/GitHub, & pengumpulan URL | A | 15 Des | 15 Des | [EV-06](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/6), [EV-07](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/7) | Seluruh sel berjalan tanpa *error*, tautan & *screenshot* Dashboard Google AI Studio terpasang, & 1 URL dikumpulkan |

**Alur Issue dan Review:** Gunakan kolom **Todo → In progress → Done** di papan GitHub Project. Setelah menyelesaikan tugas, minta *reviewer* (sesuai tabel peran) memeriksa hasil sebelum kartu dipindahkan ke **Done**.

```mermaid
gantt
    title Timeline Tim CRISP-DM · 12–15 Desember 2026
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section A · Koordinator & Model
    Tujuan & Ruang Lingkup (EV-01)              :a1, 2026-12-12, 1d
    Evaluasi Model (EV-04)                      :a2, 2026-12-13, 1d
    Run All Colab & Pengumpulan (EV-08)         :a3, 2026-12-15, 1d
    section B · Data & Metodologi
    Koneksi Excel Drive & Audit (EV-02)         :b1, 2026-12-12, 1d
    Data Prep, Feature Eng & EDA (EV-03)        :b2, 2026-12-13, 1d
    Sensitivitas Monte Carlo & Review (EV-07)   :b3, 2026-12-15, 1d
    section C · Dashboard (Stitch & AI Studio)
    TCO, UI Stitch & App AI Studio (EV-05)      :c1, 2026-12-14, 1d
    QA Filter & Rekonsiliasi KPI (EV-06)        :c2, 2026-12-14, 2d
    section Pemeriksaan
    Data & Model Siap           :milestone, 2026-12-13, 0d
    Dashboard AI Studio Selesai :milestone, 2026-12-14, 0d
    Pengumpulan Final           :milestone, 2026-12-15, 0d
```
