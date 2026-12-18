# Rancangan: Radar Harga Pangan Nataru Lampung

Tanggal: 2026-12-18, Status: **draf, menunggu persetujuan Fabio**

## 1. Maksud dan alasan

Proyek data science sederhana tetapi benar secara metodologi, tentang isu yang sedang ramai: kenaikan harga pangan menjelang Natal & Tahun Baru (Nataru). Hasilnya dipakai untuk tiga kanal:

- **GitHub**: repo publik yang bisa direproduksi, sebagai portofolio.
- **LinkedIn**: dua postingan bertahap, ditambah satu evaluasi setelah tahun baru.
- **Story Instagram**: satu visual vertikal per tahap.

Prinsip utama dari Fabio: **tidak boleh asal posting**. Setiap angka harus berasal dari pipeline yang sudah diuji. Klaimnya juga harus sesuai dengan apa yang benar-benar bisa dibuktikan oleh data.

## 2. Pertanyaan riset

- **RQ1: Studi kenaikan (event study):** apakah harga pangan di Lampung pada periode Nataru lebih tinggi daripada baseline November? Komoditas apa saja, seberapa besar, dan seberapa konsisten selama 8 musim Nataru (2018-2025)?
- **RQ2: Prakiraan:** berapa harga 7 dan 14 hari kerja ke depan untuk komoditas utama, lengkap dengan interval prediksi? Model mana yang terbukti lebih baik daripada patokan sederhana?

## 3. Sasaran, bukan sasaran, anti-sasaran

**Sasaran**
**Jadwal dipadatkan atas permintaan Fabio (18 Des 2026)**: seluruh pembangunan tahap 1 dan 2 dikerjakan pada 18 Des 2026.
- Tahap 1 (dibangun 18 Des; jadwal posting pilihan Fabio): hasil RQ1 beserta uji statistik.
- Tahap 2 (dibangun 18 Des; disarankan diposting 1-2 hari setelah tahap 1): prakiraan Nataru 2026 dari model yang lolos evaluasi. Titik awal prakiraan = data terakhir yang tersedia (±17 Des 2026), horizon 14 hari kerja (sampai ±8 Jan 2027).
- Tahap 3 (±12 Jan 2027, tidak bisa lebih cepat karena harga aktualnya belum ada): evaluasi terbuka, yaitu prakiraan dibandingkan harga aktual. Notebook menyediakan sel evaluasi yang tinggal dijalankan. Pengingat dipasang agar tidak terlupa.

**Bukan sasaran (untuk sekarang)**
- Pembaruan otomatis harian lewat GitHub Actions. Ini kandidat lanjutan, bukan bagian tahap 1-3.
- Model deep learning (LSTM/Transformer). Data per komoditas kecil dan proyek ini memang dibuat sederhana.
- Analisis per kabupaten/pasar.

**Anti-sasaran (gagal walaupun kodenya jalan)**
- Klaim sebab-akibat ("naik **karena** Nataru"). Desember juga musim hujan yang mengganggu pasokan, dan data harga saja tidak bisa memisahkan efek permintaan dari efek cuaca. Klaim yang sah: "naik **pada periode** Nataru".
- Menyentuh data uji (hold-out) sebelum evaluasi akhir.
- Memilih komoditas yang hasilnya bagus saja (cherry-picking). Semua komoditas yang dianalisis harus dilaporkan.
- Menampilkan prakiraan tanpa interval prediksi.
- Memakai angka yang bukan hasil eksekusi terbaru pipeline.

## 4. Data

| Hal | Isi |
|---|---|
| Sumber | PIHPS Bank Indonesia, harga **pasar tradisional**, `https://www.bi.go.id/hargapangan` |
| Endpoint | `WebSite/TabelHarga/GetGridDataDaerah?price_type_id=1&province_id=10&tipe_laporan=1&start_date=…&end_date=…` (JSON). Lampung = `province_id=10`; nasional = `province_id` kosong |
| Cakupan | 10 kelompok (level 1) dan 31 baris komoditas (level 2) |
| Frekuensi | Harian hari kerja; akhir pekan & libur tidak ada |
| Rentang | Tersedia paling tidak sejak Des 2018 (sudah dicek); dipakai 1 Jan 2018 s.d. data terbaru |
| Format | Kolom per tanggal `dd/mm/yyyy`; nilai berupa teks `"16,550"`; kosong = `"-"` |

**Temuan uji coba (18 Des 2026):**
- Satu kuartal Lampung terambil dalam ±1,4 detik dari luar browser.
- Permintaan rentang 3 tahun sekaligus gagal (timeout), jadi pengambilan dilakukan **per kuartal** lalu disimpan.
- Desember 2018 punya 2 sel kosong dan Desember 2020 punya 4 untuk cabai rawit merah.

**Etika pengambilan data:**
- Jeda antarpermintaan minimal 2 detik.
- User-Agent generik.
- Data mentah disimpan agar tidak perlu mengambil ulang.
- Sumber selalu dicantumkan di repo dan postingan.
- Syarat penggunaan tertulis PIHPS belum ditemukan, jadi dicatat sebagai keterbatasan.

**Keterbatasan data yang harus disebut:**
- Nilai provinsi adalah rata-rata pasar. Jumlah pasar yang dipantau bisa berubah antartahun (bias komposisi) dan ini tidak bisa dideteksi dari data provinsi.
- Data harga saja tidak mencakup pasokan atau cuaca.

## 5. Metode

### 5.1 Persiapan data (berlaku untuk RQ1 & RQ2)
1. **Data mentah tidak diubah**: JSON per kuartal disimpan di `data/raw/`.
2. **Parsing**: teks menjadi angka (Rp/kg); tanggal `dd/mm/yyyy`; format panjang `tanggal × komoditas × wilayah`.
3. **Kalender**: indeks hari kerja. Akhir pekan tidak diimputasi (memang bukan hari pasar yang dilaporkan).
4. **Nilai kosong**: celah ≤ 3 hari kerja diisi interpolasi linear pada log-harga dan **ditandai**. Celah lebih panjang dibiarkan kosong dan dilaporkan.
5. **Outlier**: deteksi dengan filter Hampel pada log-return. Outlier **ditandai dan diperiksa**, tidak dihapus otomatis.
6. **Transformasi**: log-harga. Alasannya, perubahan harga pangan bersifat persentase dan variansnya membesar saat harga tinggi.

### 5.2 Apakah data harus stasioner?
Tidak semua metode mensyaratkannya, tetapi **semua harus diuji dan ditangani sesuai metodenya**:

| Metode | Syarat stasioner | Penanganan |
|---|---|---|
| ARIMA | Ya, setelah differencing | ADF + KPSS menentukan orde `d`. Differencing dilakukan di dalam model, bukan memaksa data |
| ETS, Prophet | Tidak | Tren & musiman dimodelkan langsung |
| LightGBM | Tidak formal, tetapi pohon keputusan tidak bisa mengekstrapolasi tren | Target = log-return (stasioner), lalu dikembalikan ke harga |
| Regresi (RQ1) | Ya, untuk menghindari regresi lancung | Pakai perubahan log dalam tahun yang sama, bukan level harga |
| Uji Diebold-Mariano | Selisih galat harus stasioner (kovarians) | Cek ADF/KPSS pada selisih galat |

ADF (H0: ada akar unit) dan KPSS (H0: stasioner) dipakai **berpasangan** karena hipotesis nolnya berlawanan:
- ADF menolak, KPSS tidak menolak: stasioner.
- ADF tidak menolak, KPSS menolak: perlu differencing.
- Hasil bertentangan: dilaporkan apa adanya, dan pilihan `d` diambil lewat kinerja backtest.

### 5.3 RQ1: Studi kenaikan Nataru
- **Komoditas**: 10 kelompok level 1 (semua dilaporkan), wilayah Lampung. Nasional dipakai sebagai pembanding.
- **Baseline**: rata-rata log-harga 1-20 November tahun yang sama. Batasnya sengaja dibuat sebelum jendela agar keduanya tidak tumpang tindih.
- **Jendela Nataru**: 25 November s.d. 7 Januari (H-30 sampai H+13 dari Natal).
- **Musim**: 2018/19 sampai 2025/26 = 8 musim. Ketersediaan November 2018 belum dicek. Bila kosong, jumlah musim menjadi 7 dan ini dilaporkan.
- **Musim 2026 (sedang berjalan)**: kenaikan dari baseline sampai data terbaru ditampilkan secara deskriptif dan dibandingkan dengan sebaran historis pada hari yang sama. Musim ini tidak ikut diuji.
- **Catatan kebocoran**: RQ1 memakai musim 2025/26 karena sifatnya deskriptif. Untuk RQ2, periode itu tetap terkunci: tidak boleh memengaruhi pemilihan model, fitur, atau hiperparameter.
- **Ukuran efek per tahun**:
  - `kenaikan_rata = exp(mean log p_jendela - mean log p_baseline) - 1`
  - `kenaikan_puncak` = memakai maksimum rata-rata bergerak 5 hari kerja.
- **Inferensi** (n = 8 tahun, jadi utamakan ukuran efek & ketidakpastian, bukan p-value semata):
  1. Rata-rata kenaikan + **CI bootstrap 95%** (resampling tahun).
  2. Konsistensi arah: "naik di k dari 8 tahun".
  3. **Wilcoxon signed-rank satu sisi, eksak**. Alasan satu sisi: hipotesisnya terarah, yaitu naik.
  4. **Koreksi uji ganda Benjamini-Hochberg** untuk 10 komoditas.
  5. Catatan daya uji: dengan n = 8, p eksak satu sisi terkecil = 1/256 ≈ 0,0039. Jadi signifikansi hanya mungkin bila hampir semua tahun konsisten. Ini harus ditulis di README.
- **Uji placebo (robustness)**: hitung ukuran efek yang sama untuk setiap bulan lain dengan pola tanggal serupa (baseline tanggal 1-20, jendela dari tanggal 25 sepanjang 44 hari). Jendela yang beririsan dengan Nataru atau Ramadan-Idulfitri dikeluarkan. Lalu cek apakah kenaikan Nataru berada di ekor atas sebarannya (persentil empiris). Tujuannya membedakan "Nataru istimewa" dari "harga memang biasa naik-turun segini".

### 5.4 RQ2: Prakiraan
- **Komoditas** (6): cabai rawit merah, cabai merah keriting, bawang merah, telur ayam ras, daging ayam ras, beras medium. Nama persis disesuaikan dengan daftar PIHPS saat implementasi.
- **Horizon**: 7 dan 14 hari kerja.
- **Pembagian waktu**:
  - Latih: 2018 s.d. 30 Nov 2025.
  - Validasi: backtesting rolling-origin, titik awal mingguan 2023-2025 (sebelum hold-out).
  - **Hold-out terkunci: 1 Des 2025 s.d. 15 Jan 2026**, hanya dibuka satu kali di evaluasi akhir.
  - Prakiraan final: titik awal = data terbaru (±17 Des 2026).
- **Variabel kalender**: dummy jendela Nataru; dummy Ramadan/Idulfitri dan Iduladha (tanggalnya bergeser tiap tahun, jadi tidak tertangkap musiman tahunan); suku Fourier untuk musiman tahunan.
- **Model** (urut dari sederhana):
  1. Naive dan naive + drift (patokan wajib)
  2. ETS
  3. ARIMA + Fourier + dummy libur (dynamic harmonic regression). SARIMA musiman tidak dipakai karena periodenya ±260 hari kerja.
  4. Prophet dengan hari libur
  5. LightGBM dengan fitur lag log-return dan kalender
- **Diagnostik**: Ljung-Box pada residual (harus white noise); ARCH-LM untuk volatilitas (terutama cabai); cakupan interval prediksi (target 80% & 95%).
- **Metrik**:
  - MASE (utama, tidak bergantung skala, relatif terhadap naive)
  - MAE, RMSE, MAPE
  - akurasi arah naik/turun, untuk komunikasi ke pembaca
- **Perbandingan model**: uji Diebold-Mariano dengan koreksi Harvey-Leybourne-Newbold, per komoditas & horizon, melawan naive dan antar-model terbaik. Varians dihitung dengan HAC lag h-1 karena galat prakiraan h-langkah saling berkorelasi. Tumpang tindih antartitik awal mingguan disebut sebagai keterbatasan.
- **Pemilihan model untuk tahap 2**:
  - Model terbaik di backtest validasi, **dengan syarat** MASE < 1 (mengalahkan naive).
  - Bila tidak ada yang mengalahkan naive pada suatu komoditas, itu dilaporkan jujur ("harga komoditas ini sulit diprediksi"), dan prakiraannya memakai naive dengan intervalnya.

### 5.5 Urutan kerja
1. Ambil data, lalu simpan mentah.
2. Bersihkan & validasi (uji otomatis untuk parsing).
3. Kunci hold-out.
4. EDA & dekomposisi STL.
5. RQ1 + uji, lalu **cek ulang**, lalu aset tahap 1, lalu Fabio meninjau, lalu posting.
6. RQ2: uji stasioner, lalu backtest, lalu diagnostik, lalu DM.
7. Evaluasi akhir sekali di hold-out, lalu prakiraan Nataru 2026, lalu aset tahap 2, lalu Fabio meninjau, lalu posting.
8. Setelah 15 Jan 2027: bandingkan dengan aktual, lalu aset tahap 3.

## 6. Pendekatan yang dipertimbangkan

| Pendekatan | Kelebihan | Kekurangan |
|---|---|---|
| A. Studi kenaikan saja | Cepat, risiko salah kecil | Repo minim sisi ML |
| B. Prakiraan saja | Menonjolkan ML | Mirip repo yang sudah ada (PanganCast, harga-pangan); prakiraan cabai yang meleset terlihat publik |
| **C. Gabungan bertahap (dipilih Fabio)** | Temuan kokoh dulu, prakiraan menyusul, dan evaluasi terbuka jadi pembeda | Lebih banyak pekerjaan; jadwal ketat menjelang Natal |

Pembeda dari proyek terdahulu: fokus Lampung, studi kenaikan 8 musim Nataru dengan uji statistik & placebo, dan evaluasi terbuka setelah kejadian. Repo terdahulu disebut sebagai karya terkait.

## 7. Keluaran

**Permintaan Fabio (18 Des 2026): semua kode dalam satu berkas.** Semua kode ada di satu notebook, `radar_harga_pangan.ipynb`. Berkas lain hanya data, hasil, dan teks.

```
radar-harga-pangan-lampung/
├── radar_harga_pangan.ipynb   # SATU-SATUNYA berkas kode (lihat bagian di bawah)
├── README.md                  # temuan, metode, keterbatasan, cara menjalankan, sumber
├── requirements.txt
├── data/raw/                  # JSON per kuartal (tidak diubah, cache pengambilan)
├── data/processed/            # data bersih + kolom penanda (ditulis notebook)
├── reports/figures/           # grafik (ditulis notebook)
├── docs/index.html            # dashboard statis Plotly (ditulis notebook), lalu GitHub Pages
├── konten/                    # draf LinkedIn (.md) + gambar 1080×1350 & story 1080×1920
└── docs/specs/                # dokumen ini
```

Isi notebook, berurutan:
0. Pengaturan: pustaka, konstanta (wilayah, komoditas, tanggal hold-out), seed acak
1. Ambil data PIHPS per kuartal, dengan cache: kalau berkas mentah sudah ada, tidak diambil ulang
2. Pembersihan & validasi, ditutup sel `assert` (pengganti pytest) untuk parsing, kalender, dan imputasi
3. Penguncian hold-out
4. EDA: plot, statistik ringkas, nilai kosong, outlier, dekomposisi STL
5. RQ1: studi kenaikan Nataru, bootstrap, Wilcoxon, BH, placebo, posisi musim 2026
6. RQ2a: uji ADF + KPSS (level & differencing), ARCH-LM
7. RQ2b: model & backtest rolling-origin
8. RQ2c: diagnostik residual (Ljung-Box), cakupan interval, MASE/MAE/RMSE/MAPE, uji DM (dengan sel `assert` untuk fungsi DM pada contoh yang hasilnya diketahui)
9. Evaluasi akhir sekali di hold-out, lalu prakiraan Nataru 2026
10. Ekspor grafik, dashboard HTML, dan tabel angka untuk konten

Aturan: sebelum angka apa pun dipakai di README atau postingan, notebook dijalankan **Restart & Run All** tanpa galat. Notebook disimpan beserta keluarannya supaya bisa dibaca di GitHub.

- **Dashboard**: HTML statis (Plotly) di GitHub Pages, tanpa server.
- **Konten**: Claude hanya menyiapkan draf teks & gambar. Fabio yang memposting. Visual story mengikuti gaya story Fabio yang sudah ada (`Projects/story-instagram`).
- **Gaya bahasa posting (permintaan Fabio)**: draf LinkedIn & teks story ditulis dulu, lalu diproses dengan skill **`humanizer`** yang sudah terpasang supaya tidak terdengar seperti tulisan AI. Setelah itu dicek manual: angka tetap sama dengan keluaran notebook, tidak ada klaim sebab-akibat, dan sumber data dicantumkan.

## 8. Keputusan teknis (keputusan Claude, bisa dikoreksi)

- **Python 3.14** (satu-satunya versi yang terpasang) dalam `venv` proyek. Sudah dicek: statsmodels, prophet, lightgbm, plotly, dan holidays punya wheel siap pakai untuk 3.14.
- **Pustaka**:
  - `statsmodels`: ADF, KPSS, ARIMA/SARIMAX, ETS, Ljung-Box, ARCH-LM, HAC
  - `scipy`: Wilcoxon
  - `prophet`, `lightgbm`, `plotly`, `matplotlib`, `pandas`
- **Uji Diebold-Mariano + koreksi HLN** ditulis sendiri (pendek) dan diuji dengan sel `assert` di notebook.
- **Tanggal hari raya**: dari pustaka `holidays` (Indonesia), lalu dicek manual terhadap kalender resmi untuk Idulfitri/Iduladha 2018-2027.
- **Bahasa**: kode & README berbahasa Indonesia. Istilah teknis tetap dalam bahasa aslinya.
- **Git**: `git init` di folder proyek. Tidak ada commit/push tanpa izin Fabio, dan tanpa atribusi AI di pesan commit.
- **Nama repo**: `radar-harga-pangan-lampung` (publik, akun `fabiobanyu`). Pembuatan repo di GitHub menunggu izin Fabio.

## 9. Risiko pengerjaan & penanganannya

| Risiko | Dampak | Penanganan |
|---|---|---|
| **Patahan struktural**: lonjakan COVID 2020, krisis minyak goreng & HET 2022, lonjakan beras 2023-24 (El Niño) | Model deret waktu bisa salah membaca tren; ukuran efek tahun itu ekstrem | Ditandai di EDA. RQ1 memakai perubahan dalam tahun yang sama (relatif tahan). Di RQ2 diuji model dengan data latih sejak 2018 vs sejak 2023, dan dipilih lewat backtest |
| **Intervensi pemerintah** saat Nataru (operasi pasar/SPHP, HET) | Kenaikan teredam; efek Nataru tercampur kebijakan | Disebut sebagai keterbatasan; klaim tetap "pada periode Nataru" |
| **Cabai sangat volatil** | Model mungkin tidak bisa mengalahkan naive | Dilaporkan jujur; interval prediksi lebar ditampilkan |
| **n = 8 musim** | Daya uji kecil | Utamakan ukuran efek + CI + konsistensi arah, lalu placebo |
| **Kalender hari kerja**: periode tahunan tidak tepat 260 hari | Suku Fourier meleset bila memakai indeks baris | Fourier dihitung dari hari-ke-berapa dalam tahun (tanggal asli), bukan urutan baris |
| **Tanggal Idulfitri/Iduladha** dari pustaka `holidays` bisa berupa perkiraan | Dummy salah tempat | Dicek manual terhadap kalender resmi 2018-2027 |
| **Waktu komputasi backtest** (6 komoditas × 2 horizon × 5 model × ±150 titik awal; Prophet ±1 detik per fit) | Run-all bisa > 30 menit | Titik awal backtest dibuat 2-mingguan (±75); hasil backtest disimpan agar tidak dihitung ulang tanpa perlu |
| **Satu notebook = risiko state tersembunyi** | Angka bergantung urutan eksekusi sel | Wajib Restart & Run All sebelum angka dipakai |
| **Prophet di Windows/Python 3.14** | Instalasi backend (cmdstan) bisa gagal | Wheel tersedia (sudah dicek). Bila tetap gagal, Prophet dikeluarkan dan hal itu dicatat |
| **Server PIHPS lambat/menolak** | Pengambilan data gagal | Per kuartal, jeda 2 detik, coba ulang 3×, cache mentah |
| **Semua dikerjakan dalam satu hari** | Terburu-buru, cek ulang terlewat | Urutan tetap dijaga: bagian 0-5 (tahap 1) selesai dan dicek dulu sebelum RQ2. Restart & Run All wajib. Fabio meninjau sebelum posting |
| **Tahap 3 terlupa** | Evaluasi terbuka tidak terjadi | Pengingat terjadwal ±12 Jan 2027 + catatan di dokumentasi proyek (`fabio-projects`) |

## 10. Referensi (status baca)

Sudah dibaca dari ringkasan; naskah lengkap dicek ulang sebelum dikutip di README:

1. Hyndman, R.J. & Athanasopoulos, G. *Forecasting: Principles and Practice* (3rd ed.). https://otexts.com/fpp3, baseline, CV deret waktu, MASE.
2. Diebold, F.X. & Mariano, R.S. (1995). Comparing predictive accuracy. *JBES*. Harvey, Leybourne & Newbold (1997), koreksi sampel kecil. Dipakai antara lain di https://arxiv.org/pdf/2601.06371
3. SARIMAX harga cabai nasional, *Jurnal Statistika dan Aplikasinya* 7(1), 2023. https://journal.unj.ac.id/unj/index.php/statistika/article/download/30348/15362/
4. ARIMA 12 komoditas pokok, *JISEBI* Vol. 3. https://e-journal.unair.ac.id/index.php/JISEBI/article/download/5663/3897
5. ARIMAX dengan dummy Natal & Iduladha, skripsi UPN Veteran Jatim (2025). https://repository.upnjatim.ac.id/43794/
6. Temporal Fusion Transformer untuk harga komoditas strategis Indonesia, ScienceDirect. https://www.sciencedirect.com/science/article/pii/S2590123026011679
7. Prophet & deep learning vs ARIMA, harga pangan grosir, https://arxiv.org/pdf/2107.12770
8. Karya terkait (GitHub): PanganCast https://github.com/BenyRonald77/pangancast, harga-pangan https://github.com/Rizky28eka/harga-pangan

## 11. Yang diserahkan ke pembangun

- Nama komoditas level 2 yang persis.
- Ambang Hampel.
- Jumlah suku Fourier (dipilih lewat AICc/backtest).
- Hiperparameter LightGBM (dibuat sederhana dan tetap).
- Detail tata letak grafik.

Semuanya harus dicatat di README atau notebook.
