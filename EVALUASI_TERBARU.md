# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-25 13:44:16 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data yang diberikan:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* tampak cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan net profit negatif sebesar **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami erosi yang masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan bahwa profit kecil yang terkumpul tersapu bersih oleh satu atau beberapa kekalahan besar.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 kejadian) dengan dampak kerugian per trade yang signifikan, jauh melampaui rata-rata profit kemenangan. Mekanisme `auto-cut tanpa tp/sl` bekerja sangat cepat (rata-rata 2.9 menit) pada beberapa kondisi, tetapi sistem masih terlalu sering membiarkan posisi menyentuh `SL_HIT` dengan durasi dan kerugian yang dalam.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu konfirmasi tren yang cukup panjang pada timeframe M5/M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Sebagian besar kerugian besar terjadi ketika posisi ditahan terlalu lama (beberapa bahkan >30 menit seperti entry #122 dan #123), melanggar esensi scalping cepat.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, yang efektif memangkas potensi kerugian lebih awal jika volatilitas tidak sesuai.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal (seperti #31-#50) sempat mencetak profit konsisten, namun mengalami degradasi parah pada blok-blok berikutnya (contohnya #61-#70 rugi -$26.55 dan #121-#123 rugi -$24.44 dengan durasi membengkak).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terbanyak adalah **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Ini mengindikasikan bahwa meskipun skor sinyal awal tinggi (≥75), validitas arah harga sering berbalik di tengah jalan dan sistem gagal melakukan *exit* lebih dini.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batas Waktu Hold (Time-based Stop):** Tambahkan aturan *强制 cut* (paksa tutup) otomatis jika posisi masih berstatus floating loss setelah **5-7 menit**, guna mencegah durasi tahan >10 menit yang menjadi sumber `RUGI_BESAR`.
2. **Revisi Ambang Cut Profit & Trailing Stop:** Sesuaikan rentang `cut_profit_min_pct` (10%) dan `max_pct` (15%) dengan mengaktifkan *trailing stop* yang lebih agresif saat profit menyentuh >$3 agar *peak profit* tidak tererosi habis.
3. **Naikkan Filter Skor & Konfirmasi M15:** Mengingat tingginya kasus `rugi_skor_tinggi_ge_75`, naikkan ambang batas `min_probabilitas` dari 63% menjadi minimal **70%–75%** dan perketat filter tren pada M15 untuk menghindari sinyal palsu (*fake breakout*) pada XAUUSD.