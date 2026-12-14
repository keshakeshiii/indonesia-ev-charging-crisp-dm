# Folder Luaran Data (Deployment Output)

Luaran sel Fase 6 pada notebook. File dihasilkan di Google Drive, lalu salinannya diunggah ke folder ini.

| File | Isi |
| :--- | :--- |
| `FP_EV_Indonesia_Dashboard.csv` | 10.000 sesi, 28 kolom: atribut sesi, prediksi energi dan penghematan, biaya degradasi, biaya tunggu, selisih CAPEX, BEP, *Net TCO* 3 tahun, kategori BEP, dan skor TCO. |
| `FP_EV_Indonesia_Summary.json` | KPI nasional, metrik tiga model (Bayesian Ridge, GBM, CatBoost), ringkasan per segmen, *city tier*, dan 38 provinsi, serta hasil Monte Carlo. |

## Ringkasan Hasil
- Rata-rata energi **2,08 kWh/sesi** dan penghematan **Rp 14.261/hari**.
- BEP nasional **17,1 bulan**; Ojol 9,8 bulan dan Kurir 13,4 bulan.
- Total reduksi emisi **33.084 kg CO₂**.
