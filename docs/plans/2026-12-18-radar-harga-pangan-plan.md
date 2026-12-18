# Radar Harga Pangan Nataru: Rencana Implementasi

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Satu notebook yang bisa direproduksi untuk mengambil data PIHPS Lampung, menguji kenaikan harga periode Nataru (RQ1), dan membuat/menilai prakiraan 7 & 14 hari kerja (RQ2).

**Architecture:** Semua kode di `radar_harga_pangan.ipynb`, dibagi 11 bagian (0-10) sesuai spek §7. Sumber notebook ditulis dalam format percent (`# %%`) di scratchpad, lalu dikonversi dengan jupytext dan dieksekusi dengan `jupyter nbconvert --execute`. Pengujian memakai sel `assert` di dalam notebook. Data mentah dan hasil backtest di-cache ke disk.

**Tech Stack:** Python 3.14 (venv `.venv`), pandas, numpy, scipy, statsmodels, prophet, lightgbm, holidays, plotly, matplotlib, requests, jupyter, jupytext.

**Spec:** `docs/specs/2026-12-18-radar-harga-pangan-nataru-design.md`

## Global Constraints
- Wilayah Lampung `province_id=10`; nasional `province_id=""`; `price_type_id=1`, `tipe_laporan=1`.
- Data mulai 2018-01-01. Pengambilan per kuartal, jeda ≥ 2 detik, coba ulang 3×, cache `data/raw/{wilayah}_{YYYY}Q{q}.json`.
- Baseline RQ1 1-20 Nov; jendela 25 Nov s.d. 7 Jan; musim 2018/19-2025/26.
- Hold-out RQ2 terkunci 2025-12-01 s.d. 2026-01-15.
- Horizon 7 & 14 hari kerja; titik awal backtest 2-mingguan 2023-01-01 s.d. 2025-11-30.
- Tanpa commit/push sampai Fabio meminta; tanpa atribusi AI.
- Tidak ada klaim sebab-akibat di teks notebook/README.

## Review Focus
1. Sel `"-"` dan periode awal yang seluruhnya kosong untuk sebagian komoditas, lalu menjadi NaN, tidak memunculkan galat, dan dilaporkan jumlahnya.
2. Nama komoditas level 1 & level 2 bisa sama (mis. "Beras"), lalu kunci data memakai (`level`, `name`), bukan nama saja.
3. Kuartal yang saling bersinggungan, atau kolom tanggal ganda, lalu dibuang duplikatnya, dan tanggal unik dicek dengan `assert`.
4. Kuartal berjalan (2026Q4) tidak boleh diambil dari cache lama, lalu selalu diambil ulang.
5. Harga ≤ 0 atau lonjakan harian > 50%, lalu ditandai sebagai outlier dan dilaporkan, tidak diam-diam dihapus.

---

### Task 1: Lingkungan proyek
**Files:** Create `requirements.txt`, `.gitignore`, folder `data/raw`, `data/processed`, `reports/figures`, `docs/`.
- [ ] Buat venv `.venv` dengan Python 3.14 dan instal requirements. Hasil yang diharapkan: semua `import` berhasil.
- [ ] Jalankan `git init` (tanpa commit).

### Task 2: Bagian 0-3 (pengaturan, ambil data, pembersihan, hold-out)
**Interfaces (Produces):**
- `ambil_kuartal(wilayah:str, prov_id:str, tahun:int, q:int) -> dict`
- `muat_semua(wilayah, prov_id) -> pd.DataFrame` (kolom: `tanggal, wilayah, level, kelompok, komoditas, harga`)
- `parse_harga(s:str) -> float` (`"16,550"` menjadi 16550.0; `"-"` menjadi NaN)
- `bersihkan(df) -> pd.DataFrame` (tambah kolom `log_harga`, `diimputasi:bool`, `outlier:bool`)
- `seri(df, wilayah, komoditas) -> pd.Series` (indeks tanggal hari kerja)
- Konstanta `HOLDOUT_MULAI`, `HOLDOUT_SELESAI`
- [ ] Sel `assert`: `parse_harga("16,550")==16550.0`, `np.isnan(parse_harga("-"))`, tanggal unik per (wilayah, level, komoditas), tidak ada harga ≤ 0 setelah pembersihan, imputasi hanya untuk celah ≤ 3 hari kerja.
- [ ] Eksekusi, lalu assert lolos; cetak jumlah baris, rentang tanggal, dan jumlah NaN per komoditas.

### Task 3: Bagian 4-5 (EDA + RQ1)
**Interfaces (Produces):**
- `efek_nataru(s:pd.Series, musim:int) -> dict(kenaikan_rata, kenaikan_puncak)`
- `tabel_rq1 -> DataFrame` per komoditas: rata-rata, CI95 bootstrap (10.000 resample, seed 42), k_naik/n, p Wilcoxon satu sisi eksak, q BH, persentil placebo
- [ ] Sel `assert`: pada seri sintetis yang naik tepat 10% di jendela, `efek_nataru` memberi kenaikan_rata ≈ 0,10 (toleransi 1e-6).
- [ ] Plot EDA (tren tiap komoditas, pola rata-rata Nov-Jan) disimpan ke `reports/figures/`.
- [ ] Posisi musim 2026 berjalan ditampilkan dan dibandingkan dengan sebaran historis.

### Task 4: Bagian 6-8 (uji stasioner, model, backtest, DM)
**Interfaces (Produces):**
- `uji_stasioner(s) -> DataFrame` (ADF & KPSS pada level dan diff1, plus kesimpulan)
- `MODEL = {naive, drift, ets, arima_fourier, prophet, lgbm}`; masing-masing `fit_predict(train:pd.Series, h:int) -> DataFrame(mean, lo80, hi80, lo95, hi95)` dalam skala harga
- `backtest(s, model, h, titik_awal) -> DataFrame` (cache `data/processed/backtest_*.parquet`)
- `dm_test(e1, e2, h) -> (stat, p)` dengan koreksi HLN, HAC lag h-1
- `mase(y, yhat, y_train)`
- [ ] Sel `assert`: `dm_test(e, e, h)` pada galat identik memberi p = NaN atau 1 (tidak signifikan); pada e2 = 2*e1 memberi stat < 0 dan p < 0,05 untuk n = 200; MASE naive pada data latihnya sendiri = 1 (lag 1).
- [ ] Ljung-Box residual, ARCH-LM, cakupan interval, tabel metrik, dan DM vs naive.

### Task 5: Bagian 9-10 (hold-out, prakiraan final, ekspor)
- [ ] Pilih model per komoditas & horizon: MASE validasi terkecil dengan MASE < 1, selain itu naive.
- [ ] Buka hold-out sekali dan laporkan metriknya.
- [ ] Prakiraan dari data terakhir (±17 Des 2026), simpan `data/processed/prakiraan_2026.csv`.
- [ ] Ekspor dashboard `docs/index.html` (Plotly) dan grafik.
- [ ] Sel tahap 3 `evaluasi_tahap3()` yang membandingkan `prakiraan_2026.csv` dengan data aktual setelah diambil ulang. Sebelum 2027-01-12 sel ini hanya mencetak "belum waktunya".

### Task 6: README, Restart & Run All, verifikasi
- [ ] `jupyter nbconvert --execute` dari kernel bersih, lalu tanpa galat.
- [ ] README: temuan (angka diambil dari keluaran run terakhir), metode, keterbatasan, cara menjalankan, sumber & referensi.
- [ ] Cocokkan setiap angka di README dengan keluaran notebook.

### Task 7: Pengingat & dokumentasi proyek
- [ ] Pengingat terjadwal 2027-01-12 untuk tahap 3.
- [ ] Dokumentasi `fabio-projects` untuk proyek baru (PROJECT_CONTEXT, CURRENT_PROGRESS, TODO) + `CLAUDE.local.md` di folder proyek.
