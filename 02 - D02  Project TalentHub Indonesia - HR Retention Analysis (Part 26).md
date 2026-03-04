# D02 | Project: TalentHub Indonesia - HR Retention Analysis (Part 2/6)

## 📝 Catatan / Insight

- Anomali yang umum ditemukan: nilai negatif di kolom income/tenure, duplikat employee ID, record dengan semua nilai NULL
- Strategi impute: median per departemen untuk kolom numerik, modus untuk kolom kategorik minor
- Kolom dengan missing value > 50% sebaiknya di-drop karena tidak informatif
- Buat `anomaly_log` DataFrame terpisah yang mencatat semua temuan: jenis anomali, jumlah baris, dan treatment yang dilakukan
- Setelah cleaning, bandingkan `df_raw.shape` vs `df_clean.shape` — dokumentasikan berapa baris yang dihapus
- Data yang bersih adalah fondasi analisis yang akurat — jangan skip tahap ini

---
## 🚀 Action Items

- [ ] Cek duplikat: `df.duplicated(subset=['EmployeeID']).sum()` — hapus jika ada
- [ ] Deteksi nilai negatif di semua kolom numerik: `(df[numeric_cols] < 0).sum()`
- [ ] Impute missing values: `df['col'].fillna(df.groupby('Department')['col'].transform('median'))`
- [ ] Buat DataFrame `anomaly_log` yang merekam semua anomali yang ditemukan beserta jumlahnya
- [ ] Simpan `df_clean` setelah semua cleaning selesai, print perbandingan shape sebelum dan sesudah
