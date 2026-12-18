# Radar Harga Pangan Nataru Lampung

Menjelang Natal dan Tahun Baru, harga pangan di pasar sering ramai dibicarakan, tapi jarang dicek seberapa besar kenaikannya dari tahun ke tahun. Proyek ini mengeceknya untuk Lampung dengan data harga harian PIHPS Bank Indonesia (pasar tradisional), 2018-2026. Ada dua pertanyaan:

1. **RQ1.** Pada periode Nataru (25 Nov s.d. 7 Jan), berapa kenaikan harga dibanding awal November (1-20 Nov)? Seberapa konsisten kenaikan itu dari musim ke musim, 2018/19-2025/26?
2. **RQ2.** Bisakah harga 7 dan 14 hari kerja ke depan diprakirakan lebih baik daripada tebakan paling sederhana, yaitu "harga besok sama dengan harga hari ini"?

Semua analisis ada di satu notebook: [`radar_harga_pangan.ipynb`](radar_harga_pangan.ipynb).

## Hasil singkat

**RQ1: yang naik jelas cabai, telur, dan bawang merah. Beras dan daging sapi praktis datar.**

![Tabel kenaikan](reports/figures/06_tabel_rq1.png)

| Kelompok | Kenaikan rata-rata | CI 95% | Musim naik |
|---|---|---|---|
| Cabai rawit | +32,8% | +8,1% s.d. +63,7% | 6 dari 8 |
| Cabai merah | +11,3% | -1,7% s.d. +28,3% | 6 dari 8 |
| Telur ayam | +7,2% | +4,1% s.d. +10,5% | 7 dari 8 |
| Bawang merah | +6,1% | -2,5% s.d. +14,1% | 7 dari 8 |
| Beras | +0,3% | -0,1% s.d. +0,7% | 6 dari 8 |

- Telur ayam paling konsisten: naik di 7 dari 8 musim, dan seluruh rentang CI-nya di atas nol.
- Cabai rawit kenaikannya paling besar, tapi juga paling liar. Pada 2021/22 naik +114%, sementara pada 2019/20 dan 2023/24 malah turun.
- Uji placebo membandingkan periode Nataru dengan jendela acak non-Nataru. Hasilnya, kenaikan cabai rawit, cabai merah, telur, bawang merah, dan minyak goreng lebih besar daripada jendela biasa (q BH < 0,05). Daging sapi juga lolos uji placebo, tapi besarnya hanya +0,2% (harganya hampir tidak pernah bergerak), jadi tidak berarti secara praktis.
- Dengan 8 musim, uji Wilcoxon tidak ada yang signifikan setelah koreksi BH. Karena itu, yang dijadikan pegangan adalah besar kenaikan dan CI-nya, bukan p-value.

![Heatmap per musim](reports/figures/04_rq1_heatmap_musim.png)

**Musim 2026/27 (data s.d. 18 Des 2026):** cabai merah sudah +13,1%, sedikit di atas median musim lalu pada tanggal yang sama (+10,8%). Cabai rawit masih datar (0,0%), padahal median musim lalu +14,5%. Beras +1,9%, lebih tinggi dari semua 8 musim sebelumnya pada titik yang sama.

**RQ2: untuk harga harian, tebakan "harga tetap" sulit dikalahkan.**

Tujuh model diuji dengan backtest rolling-origin: 75 titik awal, Jan 2023 s.d. Nov 2025. Hasilnya:

- Untuk 4 dari 6 komoditas, tidak ada model yang mengalahkan naive di kedua horizon.
- Bawang merah (ARIMA + Fourier) dan telur (ETS) sedikit lebih baik, dengan galat 2-5% lebih kecil. Namun uji Diebold-Mariano menyatakan bedanya tidak nyata (q > 0,6).
- Prophet paling buruk, dengan galat 1,3-4× naive.

![Rasio galat model vs naive](reports/figures/07_backtest_rasio_h14.png)

Prakiraan dari data 17 Des 2026 sudah dibekukan di [`data/processed/prakiraan_2026.csv`](data/processed/prakiraan_2026.csv) dan akan dibandingkan dengan harga sebenarnya mulai 12 Januari 2027.

![Tabel prakiraan](reports/figures/09_tabel_prakiraan.png)

Rentang 80% lebih penting daripada angka tengahnya. Contohnya cabai rawit: sampai 11 Jan harganya bisa di mana saja antara Rp59.903 dan Rp95.537.

## Metode

**Data.** Data diambil dari endpoint tabel harga per daerah PIHPS (`GetGridDataDaerah`), Lampung dan nasional, per kuartal. JSON mentah disimpan di `data/raw/`. Hari tanpa laporan sama sekali (libur) dibuang. Celah ≤ 3 hari diinterpolasi pada log-harga, sedangkan outlier hanya ditandai, tidak dihapus.

**RQ1.** Untuk tiap musim dihitung d = rata-rata log-harga 25 Nov s.d. 7 Jan dikurangi rata-rata log-harga 1-20 Nov. Inferensinya memakai tiga alat:

- CI 95% bootstrap (10.000 resample);
- Wilcoxon satu sisi dengan koreksi Benjamini-Hochberg;
- uji placebo terhadap 37 jendela non-Nataru dengan pola tanggal yang sama, tanpa periode Ramadan-Lebaran.

**RQ2.** Pengujiannya disusun begini:

- **Stasioneritas.** ADF dan KPSS dipakai berpasangan. Pada level, hasilnya bertentangan; pada log-return, stasioner. Karena itu ARIMA memakai d = 1. Uji ARCH-LM menunjukkan volatilitas bergerombol di 5 dari 6 komoditas.
- **Model.** Naive, drift, ETS(A,Ad,N), ARIMA(p,1,q) + Fourier + dummy Nataru/Lebaran/Iduladha (spesifikasi dipilih dengan AIC pada data s.d. 2022), versi ARIMA dengan 3 tahun data terakhir, Prophet, dan LightGBM (strategi langsung, interval dari regresi kuantil).
- **Evaluasi.** Metrik yang dipakai: MASE, MAE, rasio MAE terhadap naive, akurasi arah, dan cakupan interval 80/95%. Perbandingan antarmodel diuji dengan Diebold-Mariano plus koreksi HLN.
- **Hold-out.** Periode 1 Des 2025 s.d. 15 Jan 2026 dikunci sampai model terpilih.

**Aturan pemilihan model.** Model harus mengalahkan naive di horizon 7 dan 14 hari kerja; dari yang lolos, dipilih MASE terkecil. Kalau tidak ada yang lolos, dipakai naive.

## Batasan

- Hasil ini hanya menunjukkan bahwa harga naik *pada periode* Nataru, bukan *karena* Nataru. Desember juga musim hujan dan ada operasi pasar, dan data harga saja tidak bisa memisahkan efek-efek itu.
- n = 8 musim, sehingga daya ujinya kecil.
- PIHPS adalah rata-rata dari pasar yang melapor, dan komposisi pasarnya bisa berubah antar-tahun.
- Prakiraan hanya memakai harga masa lalu. Cuaca, pasokan, dan kebijakan tidak masuk ke dalam model.

## Menjalankan ulang

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name radar-pangan
.\.venv\Scripts\jupyter.exe nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 --ExecutePreprocessor.kernel_name=radar-pangan radar_harga_pangan.ipynb
```

- Run pertama mengambil data sekitar 5 menit. Backtest sekitar 8 menit dengan 6 proses paralel, dan hasilnya disimpan sebagai cache di `data/processed/`.
- `prakiraan_2026.csv` tidak akan ditimpa. Mulai 12 Jan 2027, menjalankan ulang notebook akan otomatis mengisi `evaluasi_tahap3.csv`.

## Struktur

```
radar_harga_pangan.ipynb   notebook utama (data, uji, model, grafik)
data/raw/                  JSON PIHPS per kuartal
data/processed/            data bersih, tabel hasil (CSV), cache backtest
reports/figures/           grafik & tabel PNG (01-09)
docs/index.html            dashboard interaktif (Plotly)
docs/specs, docs/plans     rancangan & rencana kerja
```

## Sumber & referensi

- Bank Indonesia. Pusat Informasi Harga Pangan Strategis Nasional (PIHPS). https://www.bi.go.id/hargapangan
- Hyndman, R.J. & Athanasopoulos, G. *Forecasting: Principles and Practice*, ed. 3. OTexts. https://otexts.com/fpp3
- Hyndman, R.J. & Koehler, A.B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22(4), 679-688.
- Diebold, F.X. & Mariano, R.S. (1995). Comparing predictive accuracy. *Journal of Business & Economic Statistics*, 13(3), 253-263.
- Harvey, D., Leybourne, S. & Newbold, P. (1997). Testing the equality of prediction mean squared errors. *International Journal of Forecasting*, 13(2), 281-291.
- Kwiatkowski, D., Phillips, P.C.B., Schmidt, P. & Shin, Y. (1992). Testing the null hypothesis of stationarity against the alternative of a unit root. *Journal of Econometrics*, 54, 159-178.
- Taylor, S.J. & Letham, B. (2018). Forecasting at scale. *The American Statistician*, 72(1), 37-45.
- Ke, G. et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *NeurIPS 30*.
