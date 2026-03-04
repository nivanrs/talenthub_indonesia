# Proyek: HR Retention Analysis — TalentHub Indonesia

## Ringkasan
Analisis faktor-faktor yang mendorong *attrition* (resign) karyawan di perusahaan manufaktur. Dataset mencakup 1.000+ data karyawan dengan kolom departemen, tenure, skor kepuasan, status attrition, dan variabel demografis lainnya. Output akhir berupa Excel dashboard 6 sheet siap digunakan HR team.

## Tech Stack
- Python (pandas, matplotlib, seaborn)
- openpyxl untuk Excel dashboard multi-sheet
- Jupyter Notebook

## Tujuan Analisis
- Mengidentifikasi departemen dan kelompok karyawan dengan risiko attrition tertinggi
- Menemukan korelasi antara kepuasan kerja, tenure, dan keputusan resign
- Menghasilkan rekomendasi konkret dan actionable untuk menurunkan attrition rate

## Langkah Pengerjaan
1. Load dataset, EDA awal — shape, dtypes, distribusi nilai
2. Data cleaning — deteksi anomali, nilai hilang, dan duplikasi
3. Analisis attrition per departemen dan kelompok tenure
4. Analisis skor kepuasan dan faktor korelasi dengan attrition
5. Visualisasi — heatmap korelasi, bar chart, line chart tenure
6. Output Excel dashboard: Summary, Raw Data, Anomaly Log, Analysis, Charts, Recommendations
