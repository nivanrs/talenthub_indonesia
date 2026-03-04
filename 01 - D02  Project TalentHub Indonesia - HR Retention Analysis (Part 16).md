# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 1/6)

## 📝 Catatan / Insight

- Dataset HR TalentHub: 1.470 baris, 35 kolom — mencakup info demografis, pekerjaan, kepuasan, dan status attrition karyawan
- Kolom target: `Attrition` (Yes/No) — ini yang akan diprediksi dan dianalisis penyebabnya
- Workflow standar: Load → Shape/Dtypes → Missing Values → Value Counts pada kolom kategorik
- Distribusi awal penting untuk dilihat: apakah dataset balanced? (attrition rate biasanya 10–20%)
- Kolom `MonthlyIncome`, `TotalWorkingYears`, `YearsAtCompany` adalah kandidat fitur utama yang berkorelasi dengan attrition
- Simpan dataset asli tanpa modifikasi sebelum masuk ke tahap cleaning

---
## 🚀 Action Items

- [ ] Load `dataset/data.csv` ke pandas, print `df.shape` dan `df.dtypes`
- [ ] Jalankan `df.isnull().sum()` dan `df.describe()` untuk ringkasan statistik awal
- [ ] Print value counts kolom `Attrition` — hitung attrition rate keseluruhan (%)
- [ ] Identifikasi kolom-kolom yang akan menjadi fokus analisis (dept, tenure, satisfaction, income)
- [ ] Buat salinan `df_raw = df.copy()` sebelum masuk ke tahap cleaning
