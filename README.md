# Rencana tim dan timeline

[Notebook analisis](Analisis_CRISP_DM_Motor_Listrik.ipynb) · [GitHub Project](https://github.com/users/keshakeshiii/projects/1) · [Buka di Colab](https://colab.research.google.com/github/keshakeshiii/indonesia-ev-charging-crisp-dm/blob/main/Analisis_CRISP_DM_Motor_Listrik.ipynb)

Untuk menjalankan seluruh sel, unggah workbook lokal bernama asli saat Colab meminta file.

**Jadwal usulan.** 14–23 Desember 2026, WIB. Sesuaikan jika dosen memberi tanggal pengumpulan resmi. Bukti kerja dicatat di issue, commit, dan PR masing-masing.

| Peran | Tanggung jawab | Reviewer |
|---|---|---|
| A · Koordinator / pemilik repo | Tujuan, validasi lintas provinsi, rekomendasi pilot, dan pengumpulan Colab | B |
| B · Data dan metodologi | Kamus data, provenance, aturan kualitas, rekonsiliasi, dan tinjauan analisis | C |
| C · Dashboard dan QA | Dashboard, filter, rekonsiliasi KPI, uji browser, dan demo | A |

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
