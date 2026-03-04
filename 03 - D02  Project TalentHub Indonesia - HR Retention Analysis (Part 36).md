# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 3/6)

## 📝 Catatan / Insight

- Attrition Rate per departemen: `groupby('Department')['Attrition'].apply(lambda x: (x=='Yes').mean() * 100)`
- Departemen dengan attrition tertinggi biasanya: Sales, R&D, dan Human Resources
- Analisis tenure cohort: kelompokkan `YearsAtCompany` ke bucket (0–1, 1–3, 3–5, 5–10, 10+) dan hitung attrition rate per bucket
- Fenomena "honeymoon period": karyawan 0–1 tahun sering memiliki attrition tinggi karena masih di fase adaptasi
- Karyawan dengan tenure 3–5 tahun bisa juga berisiko jika tidak ada promosi — ini disebut "mid-career plateau"
- Cross-tabulation dept × tenure_bucket memberikan gambaran paling komprehensif

---
## 🚀 Action Items

- [ ] Hitung attrition rate per departemen, simpan sebagai `dept_attrition` DataFrame
- [ ] Buat kolom `tenure_bucket` dengan `pd.cut(df['YearsAtCompany'], bins=[0,1,3,5,10,50])`
- [ ] Hitung attrition rate per tenure bucket, identifikasi bucket mana yang paling berisiko
- [ ] Buat crosstab: `pd.crosstab(df['Department'], df['tenure_bucket'], values=df['Attrition_num'], aggfunc='mean')`
- [ ] Identifikasi kombinasi dept + tenure_bucket dengan attrition rate > 30% sebagai "high-risk group"
