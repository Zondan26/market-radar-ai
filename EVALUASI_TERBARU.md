# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-21 15:07:20 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas berdasarkan data evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup baik di angka **62.6%** (77 Win dari 123 Trade), sistem mencatatkan net profit negatif sebesar **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun terjadi erosi ekstrem sebesar **$79.9** atau setara dengan **1,458.03%** dari puncak.
* **Auto-Cut vs SL:** Kategori rugi didominasi oleh **Rugi Besar (38 trade)** akibat terseret *Stop Loss* (SL) yang lebar atau terlambat dipangkas. Sebaliknya, mekanisme *auto-cut profit* (10%-15%) sering memotong posisi terlalu dini atau tidak stabil (*cut_untung_tidak_stabil* sebanyak 24 kali), sehingga keuntungan kecil tidak mampu menutupi kerugian besar sekali kena SL.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang sukses mencapai target membutuhkan waktu moderat untuk bergerak sesuai tren.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini relatif cepat, yang mengindikasikan volatilitas XAUUSD sering berbalik arah dengan agresif sebelum sempat mengaktifkan target profit.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat singkat yaitu **2.9 menit**, membuktikan sistem bekerja cepat merespons kondisi pasar tetapi sering gagal memaksimalkan potensi keuntungan.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Performa Blok:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #31-#50 dan #101-#110), namun memburuk drastis pada blok akhir seperti Entry #61-#70 (-$26.55) dan Entry #121-#123 (-$24.44).
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan terbanyak terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Ini menunjukkan bahwa skor sinyal tinggi (skor 75+) tidak menjamin keamanan jika volatilitas XAUUSD sedang tinggi, dan menahan posisi lebih dari 10 menit berisiko tinggi memicu *Stop Loss*.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Konfirmasi M15:** Naikkan batas `min_probabilitas` dari 63% menjadi **70%-75%** guna meredam entri palsu ber-skor tinggi (`rugi_skor_tinggi_ge_75`).
2. **Batasi Waktu Tahan Maksimal (*Time-Based Stop*):** Implementasikan aturan *auto-cut* paksa jika posisi berumur lebih dari **7-8 menit** dan berada dalam kondisi minus tipis, untuk menghindari durasi tahan lama yang berujung pada kerugian besar.
3. **Perbaiki Rasio Risk-to-Reward (R:R):** Sesuaikan jarak SL agar lebih ketat atau optimalkan *trailing stop* yang lebih agresif, mengingat rugi besar saat ini menggerus seluruh akumulasi *win rate* yang sudah baik.