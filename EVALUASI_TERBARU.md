# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-13 22:16:02 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, lot 0.01, M5+M15) secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan net profit negatif **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **+$5.48**, namun mengalami erosi masif sebesar **1,458.03%** (-$79.9) akibat akumulasi kerugian besar.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) dibandingkan `RUGI_KECIL` (8 trade). Ini menunjukkan bahwa ketika sistem terkena Stop Loss (SL) atau `PROFIT_CUT_10_15_PCT` gagal menahan volatilitas, besar kerugian per transaksi (rata-rata >$11) jauh menggerus hasil dari transaksi yang menang.

### 2. Evaluasi Durasi Tahan (TP, SL, & Auto-Cut)
* **Ke TP (13.19 menit):** Durasi rata-rata menuju Take Profit relatif wajar untuk timeframe M5+M15, menunjukkan sistem mampu mengunci target jika tren mendukung.
* **Ke SL (9.38 menit):** Durasi menuju Stop Loss tergolong cepat. Ini mengindikasikan bahwa posisi sering kali langsung melawan arah setelah dibuka atau menghadapi lonjakan volatilitas mendadak (terutama pada XAUUSD).
* **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi yang sangat singkat ini menunjukkan mekanisme *auto-cut* berfungsi aktif dengan cepat memangkas posisi yang stagnan atau mendeteksi ketidakstabilan pasar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja terlihat fluktuatif. Blok awal hingga tengah sempat stabil (misal: Entry #41-#50 net +$16.02 dan #101-#110 net +$35.42), namun memburuk drastis pada blok akhir seperti Entry #121-#123 (net -$24.44 dengan durasi membengkak hingga 24 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor teknikal tinggi (>75) namun tetap berujung rugi besar karena posisi dibiarkan terlalu lama bertahan ketika market berbalik arah.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Konfirmasi M15:** Naikkan batas `min_probabilitas` dari 63% menjadi **70%–75%** guna menyaring sinyal palsu pada skor tinggi, serta pastikan `wajib_kompak_m15` benar-benar memvalidasi tren mayor sebelum entry.
2. **Perpendek Batas Waktu Hold (Time-based Exit):** Tambahkan aturan batas waktu maksimal (misalnya cut otomatis jika posisi berstatus minus setelah **5–7 menit**) untuk mencegah durasi loss membengkak >10 menit yang menjadi sumber utama kerugian besar.
3. **Optimalkan Rasio Risk-to-Reward (RRR):** Perketat jarak Stop Loss atau sesuaikan `jarak_tambah_atr` dan parameter *cut profit* agar nilai kerugian tunggal (*loss per trade*) tidak lebih besar dari rata-rata *win* yang dihasilkan.