# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-03 18:51:27 WIB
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
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong moderat di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **-$74.42**.
* **Puncak Profit & Erosi:** *Peak profit* tercatat sangat rendah di **$5.48**, dengan tingkat erosi dari puncak mencapai **1,458.03%** (-$79.9), yang memicu status rem tangan 30% aktif (`rem_tangan_30pct_aktif: true`).
* **Auto-Cut vs SL:** Dominasi kerugian disumbangkan oleh kategori **Rugi Besar (38 trade)**. Hal ini menunjukkan bahwa mekanisme *Stop Loss* (SL) terlalu sering tersapu dengan nominal kerugian yang jauh lebih besar dibandingkan perolehan profit kecil dari *auto-cut*.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP (13.19 menit):** Durasi rata-rata menuju *Take Profit* cukup optimal untuk timeframe M5+M15, memberikan cukup waktu bagi tren untuk bergerak.
* **Ke SL (9.38 menit):** Durasi menuju *Stop Loss* relatif cepat, mengindikasikan volatilitas tinggi pada instrumen XAUUSD atau penempatan SL yang terlalu ketat terhadap *noise* market.
* **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi yang sangat singkat ini menunjukkan sistem bekerja responsif dalam memotong posisi ketika kondisi pasar tidak stabil atau indikator teknikal berubah arah.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Performa Per Blok:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat stabil (contoh: Entry #101-#110 profit $35.42), namun mengalami degradasi parah pada blok-blok akhir (contoh: Entry #121-#123 rugi -$24.44 dengan durasi membengkak hingga 24+ menit).
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan terbesar tercatat pada kategori `rugi_skor_tinggi_ge_75` sebanyak **37 kejadian**. Artinya, sistem sering masuk posisi dengan skor keyakinan tinggi (≥75), namun tetap berujung rugi besar akibat pergerakan harga yang berbalik arah secara mendadak.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Skor Minimum:** Naikkan `min_probabilitas` dari 63% menjadi ≥75% guna meredam tingginya kasus `rugi_skor_tinggi_ge_75`.
2. **Optimalkan Rasio Risk-to-Reward (R:R):** Sesuaikan jarak *Stop Loss* atau percepat aktivasi *Smart Early TP* (`min_rasio_early_tp`) agar ukuran kerugian (`RUGI_BESAR`) tidak lebih besar dari rata-rata *cut profit* (10%-15%).
3. **Batasi Maksimal Durasi Tahan (*Time-based Stop*):** Tambahkan aturan *auto-cut* berdasarkan waktu (misalnya maksimal 10-15 menit) untuk mencegah posisi minus bertahan terlalu lama hingga menyentuh SL besar (seperti pada trade #122 dan #123 yang menahan posisi >35 menit).