# ⚡ Peramalan Permintaan Energi dan Arbitrase Penghematan Biaya Operasional Menggunakan *CatBoost Regressor* dan *Gradient Boosting Machine* untuk Optimasi *Total Cost of Ownership* (TCO) Armada Sepeda Motor Listrik di Indonesia

[Notebook analisis](Analisis_CRISP_DM_Motor_Listrik.ipynb) · [GitHub Project](https://github.com/users/keshakeshiii/projects/1) · [Buka di Colab](https://colab.research.google.com/github/keshakeshiii/indonesia-ev-charging-crisp-dm/blob/main/Analisis_CRISP_DM_Motor_Listrik.ipynb)

**Sumber Data Primer:** Dataset publik Kaggle [**Indonesia EV Motor Listrik & SPKLU 2026**](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-ev-motor-listrik-spklu-telemetry-2026) (*10k EV 2-Wheeler Sessions & SPKLU Battery Swap Telemetry Indonesia 2026* — 10.000 baris, 38 provinsi) yang dimuat otomatis di Google Colab melalui pustaka `kagglehub`.

**Jadwal Pengerjaan Tim:** **12 – 15 Desember 2026 (WIB)**. Seluruh progres dicatat pada kartu *Issue* (`EV-01` s.d. `EV-08`) di papan [GitHub Project](https://github.com/users/keshakeshiii/projects/1).

---

### 👥 Pembagian Peran & Peer Review

| Peran | Anggota | Tanggung Jawab Utama | Reviewer |
| :--- | :--- | :--- | :---: |
| **A · Koordinator / pemilik repo** | `@keshakeshiii` | *Business Understanding*, manajemen papan GitHub Projects, validasi lintas provinsi, *Run All* Colab, & pengumpulan URL final | **B** |
| **B · Data dan metodologi** | `@shabrinanadhifah` | Integrasi dataset Kaggle (`kagglehub`), audit kualitas 10.000 data, *Data Preparation* (`city_tier` & *feature engineering*), pemodelan (*Bayesian Ridge, GBM, CatBoost*), & analisis sensitivitas TCO | **C** |
| **C · Dashboard dan QA** | *(Anggota 3)* | Simulasi *Dynamic TCO* 36 bulan & BEP, desain UI Google Stitch, pengembangan Dashboard Interaktif (AI Studio / Data Studio), rekonsiliasi KPI, & uji filter | **A** |

---

| ID | Pekerjaan | PIC | Mulai | Target | Dependensi | Kriteria selesai |
|---|---|---|---|---|---|---|
| [EV-01](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/1) | Tujuan, ruang lingkup, dan sintesis sumber primer | A | 14 Des | 15 Des | — | Pertanyaan keputusan, sumber, batas inferensi, dan ambang model terdokumentasi |
| [EV-02](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/2) | Audit provenance, skema, dan kualitas Excel | B | 14 Des | 16 Des | — | Kamus semua kolom, hash, nilai kosong dan validitas ID dilaporkan |
| [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3) | Persiapan data dan EDA per kanal | B | 16 Des | 17 Des | [EV-02](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/2) | Baris masuk dan keluar cocok; biaya, energi, dan durasi dapat direkonsiliasi |
| [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4) | Baseline dan evaluasi lintas provinsi | A | 17 Des | 19 Des | [EV-01](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/1), [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3) | Tidak ada provinsi bocor antarlipatan; galat model dibandingkan per kanal |
| [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | Dashboard dan peringkat pilot | C | 17 Des | 20 Des | [EV-03](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/3) | Filter, drill-down, bobot, ambang, dan CSV berfungsi |
| [EV-06](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/6) | QA data dan uji skenario | C | 20 Des | 21 Des | [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4), [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | KPI cocok dengan notebook; kondisi kosong, reset, dan ponsel lolos |
| [EV-07](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/7) | Rekomendasi pilot dan peer review | B | 20 Des | 22 Des | [EV-04](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/4), [EV-05](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/5) | Risiko, sensitivitas, dan metrik verifikasi dibahas dalam review |
| [EV-08](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/8) | Run all di Colab, demo dan pengumpulan | A | 22 Des | 23 Des | [EV-06](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/6), [EV-07](https://github.com/keshakeshiii/indonesia-ev-charging-crisp-dm/issues/7) | Akses Colab diperiksa dari akun tim dan satu perwakilan mengumpulkan URL |

**Alur issue dan review.** Gunakan Backlog → In Progress → Review → Done. Cantumkan issue dalam PR, sertakan bukti pemenuhan kriteria, dan minta satu review silang. Pindahkan ke Done setelah hasil diperiksa. B dan C ditetapkan sebagai peran sampai akun GitHub masing-masing diundang.

**Ritme tim.** Awali dengan pemeriksaan data dan ruang lingkup pada 14 Desember, periksa integrasi pada 20 Desember, lalu lakukan demo dan pemeriksaan akses pada 23 Desember.

```mermaid
gantt
    title Timeline tim · Desember 2026
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section A · Koordinasi dan model
    Tujuan proyek       :a1, 2026-12-14, 2d
    Model dan evaluasi  :a2, 2026-12-17, 3d
    Demo dan Colab      :a3, 2026-12-22, 2d
    section B · Data dan kajian
    Audit Excel         :b1, 2026-12-14, 3d
    Persiapan dan EDA   :b2, 2026-12-16, 2d
    Kajian keputusan    :b3, 2026-12-20, 3d
    section C · Dashboard dan QA
    Dashboard           :c1, 2026-12-17, 4d
    Uji skenario        :c2, 2026-12-20, 2d
    section Pemeriksaan
    Data siap           :milestone, 2026-12-17, 0d
    Integrasi           :milestone, 2026-12-20, 0d
    Target pengumpulan  :milestone, 2026-12-23, 0d
```
