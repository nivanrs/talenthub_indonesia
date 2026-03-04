# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 6/6)

## 📝 Catatan / Insight

- Excel output struktur 6 sheet: `Summary`, `Raw Data`, `Anomaly Log`, `Analysis`, `Charts`, `Recommendations`
- openpyxl: gunakan `PatternFill` untuk conditional formatting — merah untuk attrition rate > 25%, kuning untuk 15–25%, hijau untuk < 15%
- Sheet `Summary` harus bisa dipahami oleh HR manager tanpa membaca sheet lain — berisi KPI utama dalam format tabel ringkas
- Sheet `Recommendations` berisi minimum 5 rekomendasi konkret: siapa yang harus melakukan apa, berdasarkan temuan mana, dengan target metrik yang spesifik
- Nama sheet menggunakan CamelCase atau underscore, hindari spasi agar kompatibel dengan berbagai platform
- Final check: jalankan semua cell notebook dari awal (Kernel → Restart & Run All) untuk memastikan reproducibility

---
## 🚀 Action Items

- [ ] Buat workbook openpyxl dengan 6 sheet sesuai struktur di atas
- [ ] Isi sheet `Summary`: 4 KPI utama (total karyawan, attrition rate, dept terkena, faktor utama)
- [ ] Embed 4 chart PNG ke sheet `Charts` menggunakan `from openpyxl.drawing.image import Image`
- [ ] Tulis minimal 5 rekomendasi spesifik di sheet `Recommendations` dengan format: Temuan → Dampak → Aksi → Target
- [ ] Test reproducibility: Kernel → Restart & Run All, pastikan semua cell selesai tanpa error
