# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-01 00:37:30 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-flash-lite-latest) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
- **Total Entry:** 123 | **Win Rate:** 62.6% | **Net P/L:** $-74.42 | **Puncak Profit:** $5.48 (Erosi: 1458.03%)

## Perintah Aktif untuk MT5 (`strategy_command.json`)
- **Mode:** `CAUTIOUS` | **Min Peluang:** `63%` | **Cut Profit:** `10.0% - 15.0%` | **Max Posisi (Lot 0.01):** `500`
- **Aturan Saldo:** Jeda `60 menit` jika saldo turun `>=10.0%` dari saldo tertinggi, lalu lanjut entry otomatis
- **Jarak Tambah ATR:** `0.35` | **Auto-Cut Goyah:** `AKTIF`
- **Alasan Arahan:** Cut profit 10%-15% | Entry terbuka selama sinyal candle memenuhi | Jeda 1 jam bila saldo turun >=10% puncak | Mode CAUTIOUS (Entry #111 - #120: $-7.78, Net=$-74.42, RugiBesar=38): min peluang 63%, ATR 0.35.

## Memori & Pembelajaran Kesalahan (`error_memory.json`)
- **Evaluasi Ke-:** 1 | **Streak Evaluasi Rugi:** 1
- **Pola Rugi Terekam:** Tahan >=10m: `10` | Skor Tinggi (>=75): `37` | Cut Tidak Stabil: `0`

## Klasifikasi Tiap Entry
- Untung Besar: 28
- Untung Kecil: 25
- Rugi Kecil: 8
- Rugi Besar: 38
- Auto-Cut Untung (Chart/Berita Tidak Stabil): 24
- Auto-Cut Rugi (Chart/Berita Tidak Stabil): 0

## Rata-Rata Jeda Waktu / Durasi Tahan
- Entry ke TP: 13.19 menit
- Entry ke SL: 9.38 menit
- Entry ke Auto-Cut (Tanpa TP/SL): 2.9 menit

## Rekap Tiap 10 Kali Entry
- **Entry #1 - #10:** RUGI ($-2.68) | 9W / 1L | Rata-rata durasi: 1.83 menit
- **Entry #11 - #20:** RUGI ($-33.89) | 2W / 8L | Rata-rata durasi: 17.46 menit
- **Entry #21 - #30:** RUGI ($-19.63) | 4W / 6L | Rata-rata durasi: 1.2 menit
- **Entry #31 - #40:** UNTUNG ($18.58) | 9W / 1L | Rata-rata durasi: 2.18 menit
- **Entry #41 - #50:** UNTUNG ($16.02) | 9W / 1L | Rata-rata durasi: 1.84 menit
- **Entry #51 - #60:** RUGI ($-15.01) | 5W / 5L | Rata-rata durasi: 2.15 menit
- **Entry #61 - #70:** RUGI ($-26.55) | 3W / 7L | Rata-rata durasi: 2.09 menit
- **Entry #71 - #80:** RUGI ($-0.41) | 7W / 3L | Rata-rata durasi: 6.17 menit
- **Entry #81 - #90:** RUGI ($-17.79) | 6W / 4L | Rata-rata durasi: 7.82 menit
- **Entry #91 - #100:** UNTUNG ($3.74) | 6W / 4L | Rata-rata durasi: 6.42 menit
- **Entry #101 - #110:** UNTUNG ($35.42) | 10W / 0L | Rata-rata durasi: 2.4 menit
- **Entry #111 - #120:** RUGI ($-7.78) | 6W / 4L | Rata-rata durasi: 5.61 menit
- **Entry #121 - #123:** RUGI ($-24.44) | 1W / 2L | Rata-rata durasi: 24.14 menit

## Analisis Evaluasi AI
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, Lot 0.01):

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup tinggi di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. 
* **Puncak & Erosi Profit:** *Peak profit* tercatat sangat rendah di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara **1,458.03%** dari puncaknya. 
* **Auto-Cut vs SL:** Sebagian besar profit diamankan melalui *auto-cut* tidak stabil (*cut profit* 10-15%). Namun, kerugian didominasi oleh **RUGI_BESAR (38 trade)** akibat tersangkut *Stop Loss (SL)* dengan nominal minus yang jauh lebih besar daripada rata-rata profit kemenangan, sehingga menggerus seluruh akumulasi modal.

### 2. Evaluasi Durasi Tahan Trade
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang relatif wajar untuk tercapai pada timeframe M5+M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini cukup cepat, mengindikasikan volatilitas XAUUSD/EURUSD sering kali langsung menembus batas risiko sebelum tren berbalik.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat singkat yaitu **2.9 menit**, menunjukkan mekanisme pengaman berfungsi cepat memotong posisi ketika kondisi pasar tidak stabil atau memenuhi ambang batas *profit-cut* dini.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal (#31-#50) dan blok tertentu (#101-#110) sangat produktif. Namun, performa memburuk secara drastis pada blok akhir (#61 hingga #123), terutama pada 3 trade terakhir (#121-#123) yang menghasilkan *net loss* besar dengan durasi tahan yang melar.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor teknikal tinggi (M5/M15 > 75), tetapi gagal mengantisipasi pembalikan arah pasar yang tajam, berujung pada kerugian besar saat posisi ditahan terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Risk-to-Reward Ratio (RRR) & Turunkan Batas SL:** Ubah jarak SL atau perketat *Trailing Stop* agar kerugian per trade tidak melebihi besarnya rata-rata *Take Profit*. Hindari membiarkan posisi rugi bertahan >10 menit.
2. **Naikkan Standar Skor Minimal (`min_probabilitas`):** Karena kategori `rugi_skor_tinggi_ge_75` mendominasi kesalahan, naikkan ambang batas filter sinyal minimum dari 63% menjadi minimal **70%–75%** untuk menyaring sinyal palsu di XAUUSD.
3. **Perpendek Durasi Auto-Cut Maksimal (Time-based Exit):** Tambahkan aturan *time-stop* keras (misalnya maksimal tahan 5-7 menit untuk scalping M5), sehingga posisi yang tidak bergerak sesuai arah dalam waktu singkat langsung dipotong otomatis guna mencegah lonjakan *Drawdown* akibat terseret tren melawan posisi.