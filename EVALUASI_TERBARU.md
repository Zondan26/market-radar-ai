# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-30 07:34:21 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-flash-lite-latest) | models=[models/gemini-2.5-flash, models/gemini-2.5-pro, models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it].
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
Berikut adalah analisis singkat, padat, dan tuntas terhadap sistem riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* cukup tinggi di angka 62.6% (77 win dari 123 trade), sistem mencatatkan net profit negatif **-$74.42**. Hal ini disebabkan oleh dominasi **Rugi Besar (38 trade)** yang ukurannya jauh menggerus akumulasi profit kecil.
* **Peak Profit & Erosi:** Puncak profit (*peak*) tercatat sangat rendah di **$5.48**, namun mengalami erosi masif sebesar **$79.9 (-1458.03%)**. 
* **Auto-Cut vs SL:** Fitur auto-cut/basket profit berhasil mengamankan banyak *win*, tetapi ketika pasar berbalik, sistem gagal memotong kerugian lebih awal, membiarkan posisi menyentuh *Stop Loss (SL)* dengan nilai rugi per trade yang besar (rata-rata diatas -$11 hingga -$14).

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata **13.19 menit**, menunjukkan durasi yang wajar untuk target profit scalping M5+M15.
* **Ke SL (Stop Loss):** Rata-rata **9.38 menit**, lebih cepat dibanding ke TP, mengindikasikan volatilitas XAUUSD sering menembus arah posisi dalam waktu singkat.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata sangat cepat yaitu **2.9 menit**, menunjukkan respons sistem yang agresif saat kondisi *unstable* atau terkena pemicu ADX/profit cut parsial.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat impresif dengan profit bersih, namun mengalami degradasi parah pada blok akhir (#61-#70 dan #121-#123) di mana *net PnL* terjun bebas ke zona merah (misal: Blok #121-#123 mencatat -$24.44 dengan durasi tahan membengkak hingga 24+ menit).
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan terbesar adalah **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Ini membuktikan bahwa skor sinyal tinggi (skor 75-100) tidak menjamin kevalidan arah pada XAUUSD, dan membiarkan posisi terbuka >10 menit berisiko tinggi memicu *Loss* besar.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batas Waktu Tahan (*Max Holding Time*):** Batasi maksimal durasi posisi terbuka hingga **7-8 menit** saja. Jika belum mencapai TP/Cut Profit dalam waktu tersebut, wajibkan sistem melakukan *forced close* untuk menghindari jebakan durasi panjang (>10 menit) yang terbukti mencatatkan rugi besar.
2. **Koreksi Rasio Risiko/Reward (*Risk-to-Reward Ratio*):** Ukuran SL saat ini terlalu lebar dibandingkan potensi *cut profit* 10%-15%. Perkecil jarak SL atau perketat *Trailing Stop* berbasis ATR agar kerugian per trade tidak melebihi besaran *win* rata-rata.
3. **Re-kalibrasi Bobot Skor Sinyal:** Karena kategori `rugi_skor_tinggi_ge_75` mendominasi (37 error), naikkan ambang batas (*min_probabilitas*) dari 63% menjadi minimal **70%-75%** dan wajibkan konfirmasi tren searah yang lebih kuat pada timeframe M15 guna menyaring sinyal palsu pada instrumen XAUUSD.