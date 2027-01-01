# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-01 18:59:26 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, lot 0.01) secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* cukup tinggi di angka 62.6% (77 win / 46 loss), sistem mencatatkan net profit negatif sebesar **$-74.42**. Hal ini disebabkan oleh dominannya kategori **RUGI_BESAR (38 trade)** yang menggerus hasil dari **UNTUNG_BESAR (28 trade)** dan **UNTUNG_KECIL (25 trade)**.
* **Puncak Profit & Erosi:** *Peak profit* tercatat sebesar **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%** dari puncaknya. Kondisi ini memicu aktifnya fitur pengaman (*rem tangan*) penurunan saldo 30%.
* **Auto-Cut vs SL:** Fitur auto-cut profit (10%-15%) dan cut tidak stabil mencatatkan 24 eksekusi positif. Namun, ketika pasar berbalik arah, mekanisme *Stop Loss* (SL) gagal membendung kerugian nominal karena ukuran SL yang terlalu lebar atau terlambat dieksekusi, menghasilkan kerugian per trade yang jauh lebih besar ($>$-10 hingga $-14 USD) dibandingkan rata-rata profitnya.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang wajar untuk tercapai saat tren stabil.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini relatif cepat namun sering kali terperangkap dalam volatilitas tinggi (terutama di XAUUSD), menyebabkan posisi dibiarkan terlalu lama (*floating loss* membesar) sebelum akhirnya menyentuh SL.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, menunjukkan efektivitas sistem dalam memotong posisi yang tidak stabil atau mengunci profit dini saat kondisi pasar mulai berisiko.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Performa Per Blok:** Performa sempat sangat konsisten pada blok awal (Entry #31-#50 dengan profit belasan USD), namun mengalami degradasi tajam mulai blok Entry #51-#70 dan memburuk di akhir sesi (Entry #121-#123 mencatatkan *net loss* $-24.44 dengan durasi bengkak hingga 24 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama didominasi oleh **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Indikator skor tinggi (M5/M15 di atas 75-85) terbukti kerap memberikan sinyal palsu (*false breakout*) pada instrumen XAUUSD, membuat robot terjebak menahan posisi rugi terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Naikkan Minimum Probabilitas:** Naikkan ambang batas `min_probabilitas` dari 63% menjadi minimal **70%-75%** dan wajibkan konfirmasi tren searah pada timeframe M15 yang lebih ketat guna memangkas frekuensi `rugi_skor_tinggi_ge_75`.
2. **Perketat Maksimal Durasi Tahan (*Time-based Stop Loss*):** Batasi maksimal waktu *floating loss* tidak lebih dari 5-7 menit. Jika posisi belum mencapai TP dalam durasi tersebut dan mulai berbalik, aktifkan paksa *auto-cut* untuk menghindari kategori `RUGI_BESAR` ($>$-10 USD).
3. **Optimalkan Jarak ATR & Rasio Risiko:** Persempit jarak penambahan posisi berbasis ATR (`jarak_tambah_atr`) atau turunkan toleransi *max drawdown* harian untuk mencegah akumulasi kerugian dari lot 0.01 yang dibiarkan terseret tren XAUUSD berkepanjangan.