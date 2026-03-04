# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 4/6)

## 📝 Catatan / Insight

- `JobSatisfaction` dan `EnvironmentSatisfaction` di-scale 1–4 — karyawan dengan skor 1–2 memiliki probabilitas resign 2–3× lebih tinggi
- Faktor lain yang berkorelasi kuat: `OverTime` (Yes = risiko lebih tinggi), `JobLevel` (level rendah), `DistanceFromHome` (jauh)
- Heatmap korelasi Pearson hanya valid untuk variabel numerik — encode `Attrition` menjadi 0/1 dulu
- Gunakan `df.corr()['Attrition_num'].sort_values(ascending=False)` untuk ranking fitur berdasarkan korelasi
- Perhatikan multikolinearity: `TotalWorkingYears` dan `YearsAtCompany` biasanya sangat berkorelasi satu sama lain
- Insight actionable: intervensi paling efektif adalah pada faktor yang bisa dikontrol perusahaan (overtime policy, job level progression)

---
## 🚀 Action Items

- [ ] Buat kolom `Attrition_num`: `df['Attrition_num'] = (df['Attrition'] == 'Yes').astype(int)`
- [ ] Plot heatmap korelasi dengan `sns.heatmap(df[numeric_cols].corr(), annot=True, fmt='.2f', cmap='coolwarm')`
- [ ] Print top 10 fitur berkorelasi dengan Attrition: `df.corr()['Attrition_num'].abs().sort_values(ascending=False).head(10)`
- [ ] Analisis `OverTime`: hitung attrition rate karyawan OverTime=Yes vs No
- [ ] Buat boxplot: distribusi `MonthlyIncome` untuk karyawan yang resign vs yang bertahan
