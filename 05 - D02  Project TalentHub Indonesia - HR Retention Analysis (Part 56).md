# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 5/6)

## 📝 Catatan / Insight

- Set chart yang perlu dibuat: (1) bar chart attrition rate per dept, (2) line/bar chart per tenure bucket, (3) heatmap kepuasan vs attrition, (4) grouped bar overtime effect
- Konsistensi visual: pakai satu color palette — merah untuk high attrition, hijau untuk low, abu-abu untuk neutral
- Setiap chart harus menjawab satu pertanyaan bisnis spesifik yang disebutkan di judul
- `plt.savefig('chart_name.png', dpi=150, bbox_inches='tight')` — selalu gunakan bbox_inches='tight' agar label tidak terpotong
- Annotasi angka penting langsung di dalam chart (bukan hanya di caption) meningkatkan keterbacaan secara signifikan
- Review chart dari perspektif pembaca non-teknis: apakah insight langsung terbaca dalam 5 detik?

---
## 🚀 Action Items

- [ ] Buat `chart_dept_attrition.png`: horizontal bar chart attrition rate per departemen, sorted descending
- [ ] Buat `chart_tenure_resignation.png`: bar chart attrition rate per tenure bucket dengan annotasi persentase
- [ ] Buat `chart_heatmap.png`: heatmap korelasi semua fitur numerik dengan kolom Attrition_num
- [ ] Buat `chart_satisfaction_attrition.png`: grouped bar — satisfaction level (1–4) vs attrition rate
- [ ] Review semua 4 chart — pastikan judul informatif, label sumbu jelas, dan legenda ada jika perlu
