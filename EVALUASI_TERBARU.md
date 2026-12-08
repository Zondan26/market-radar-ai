# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-09 04:28:50 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong cukup baik di angka **62.6%** (77 WIN dari 123 trade), sistem mencatatkan **Net Profit negatif sebesar -$74.42**. 
* **Puncak & Erosi Profit:** Puncak profit (*peak profit*) tercatat di angka **$5.48**, namun mengalami erosi yang sangat ekstrem sebesar **1,458.03%** ($79.9). Hal ini memicu aktivasi fitur pengaman *rem tangan 30%*.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi kerugian dengan 38 kejadian (disusul 46 total *loss*), yang menunjukkan bahwa ketika sistem terkena *Stop Loss* (SL), besar kerugian per trade jauh menggerus akumulasi profit kecil dari skema *auto-cut* (seperti `PROFIT_CUT_10_15_PCT` dan `ADX_HIGH_30PCT`).

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi bertahan hingga kena TP adalah **13.19 menit**.
* **Ke SL (Stop Loss):** Rata-rata durasi bertahan hingga kena SL adalah **9.38 menit**. Durasi rugi yang relatif cepat ini menunjukkan volatilitas XAUUSD yang tinggi pada timeframe M5/M15.
* **Auto-Cut Tanpa TP/SL:** Memiliki durasi tercepat yaitu **2.9 menit**, menunjukkan efektivitas sistem dalam memotong posisi lebih awal ketika kondisi tidak stabil, meskipun belum mampu menutupi beban *SL-hit* yang besar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat mencatatkan hasil positif (misal: Entry #101-#110 untung $35.42), namun memburuk drastis pada blok-blok akhir akibat durasi tahan yang melar (seperti Entry #121-#123 dengan durasi rata-rata 24.14 menit menghasilkan -$24.44).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Ini mengindikasikan bahwa skor sinyal tinggi (skor 75+) tidak menjamin akurasi jika dibarengi dengan durasi *holding time* yang terlalu panjang di luar karakter scalping murni.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Durasi Maksimal (*Time-Based Stop*):** Batasi waktu tahan posisi (maksimal 5 menit). Jika posisi belum mencapai TP dalam 5 menit, paksa sistem melakukan *auto-cut* untuk menghindari lonjakan durasi (seperti kasus 35+ menit) yang berujung pada `RUGI_BESAR`.
2. **Optimalkan Rasio Risk-to-Reward (R:R):** Lebarkan atau sesuaikan jarak *auto-cut profit* (misal dinaikkan di atas 15% atau sesuaikan *Trailing Stop* yang lebih ketat) dan perketat *Stop Loss* agar besar kerugian per trade tidak lebih besar daripada rata-rata kemenangan.
3. **Naikkan Ambang Batas Skor M15:** Karena skor tinggi (≥75) masih sering berujung rugi, tingkatkan `min_probabilitas` dari 63 menjadi minimal 70 atau 75, serta pastikan konfirmasi `wajib_kompak_m15` benar-benar disaring pada kondisi tren yang lebih bersih untuk meredam error *skor tinggi*.