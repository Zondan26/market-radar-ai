# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-27 07:15:35 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, lot 0.01) berdasarkan data yang tersedia:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong cukup baik di angka **62.6%** (77 win dari 123 trade), sistem mengalami **net profit negatif sebesar -$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka **$5.48**, namun terjadi erosi yang sangat ekstrem sebesar **$79.9** atau **1458.03%** dari puncak. Hal ini memicu rem tangan 30% (*balance drop pause*).
* **Auto-Cut vs SL:** Perbandingan menunjukkan bahwa jumlah `RUGI_BESAR` (38 trade) jauh mendominasi dibandingkan `RUGI_KECIL` (8 trade). Ketika posisi rugi, sistem cenderung membiarkannya terkena *Stop Loss* (SL) alih-alih memotong kerugian lebih awal, sementara *Auto-cut* (tanpa TP/SL) sangat cepat mengeksekusi dalam rata-rata 2.9 menit tetapi gagal menahan kerugian besar dari *SL_HIT*.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi profit membutuhkan waktu sedikit lebih lama untuk mencapai target optimalnya.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menandakan posisi yang berbalik arah cenderung dibiarkan bertahan cukup lama sebelum akhirnya mengenai batas risiko maksimal.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, yang efektif untuk menutup posisi secara cepat saat kondisi pasar mulai tidak stabil.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal (#31-#50) sangat produktif dengan total profit positif, namun mengalami degradasi parah pada blok-blok berikutnya (#61-#90 dan #121-#123), di mana blok terakhir (#121-#123) mencatat durasi tahan terlama (24.14 menit) dan kerugian signifikan.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama didominasi oleh **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor keyakinan tinggi (≥75), namun gagal mengantisipasi pembalikan tren tajam pada instrumen XAUUSD (khususnya arah *SELL* beruntun di entry akhir) sehingga terseret hingga durasi >10 menit dan terkena SL besar.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Cut Loss / Trailing Stop Berbasis Waktu:** Turunkan batas waktu toleransi rugi. Jika posisi belum membaik dalam 5 menit, terapkan *auto-cut* darurat untuk mencegah kerugian membengkak akibat `SL_HIT` yang besar (di atas -$10).
2. **Kenaikan Minimum Probabilitas (`min_probabilitas`):** Tingkatkan ambang batas sinyal dari 63% menjadi minimal **70%-75%** guna meredam frekuensi `rugi_skor_tinggi_ge_75` dan menyaring kualitas entry XAUUSD agar lebih selektif.
3. **Optimasi Jarak Tambah ATR (`jarak_tambah_atr`):** Perlebar sedikit jarak ATR dari 0.35 menjadi **0.50** pada instrumen XAUUSD untuk memberi ruang napas pada volatilitas pendek, atau terapkan pembatasan arah *SELL* berturut-turut saat pasar menunjukkan momentum *bullish* korektif.