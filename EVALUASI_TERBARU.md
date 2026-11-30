# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-30 16:16:44 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data yang diberikan:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* tergolong baik di angka **62.6%** (77 win dari 123 trade), net profit akhir masih negatif di **$-74.42**. Hal ini disebabkan oleh dominasi **rugi besar (38 trade)** yang menggerus hasil kemenangan.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi yang sangat ekstrem sebesar **$79.9** atau **1,458.03%**. 
* **Auto-Cut vs SL:** Mekanisme *auto-cut* tanpa TP/SL terbukti efektif mengamankan profit kecil secara cepat (rata-rata durasi 2.9 menit). Namun, ketika posisi salah arah, sistem gagal memotong kerugian lebih awal, sehingga terseret hingga terkena *Stop Loss* (SL) dengan nominal kerugian yang jauh lebih besar dibandingkan rata-rata profit yang dikumpulkan.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu lebih lama untuk tercapai secara alami.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini mengindikasikan bahwa posisi rugi dibiarkan terlalu lama di pasar alih-alih dipotong secara dini saat sinyal mulai berbalik.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat, yakni **2.9 menit**, yang menjadi jangkar utama penyelamat modal dari fluktuasi liar instrumen XAUUSD.

### 3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja antar-blok sangat fluktuatif. Blok awal hingga tengah sempat mencatat performa gemilang (misal: Entry #31-#40 dan #101-#110 dengan win rate 90-100%). Namun, performa merosot tajam pada blok akhir (Entry #121-#123) dengan net PnL negatif besar dan durasi tahan bengkak hingga 24 menit lebih.
* **Pola Kesalahan:** Memori kesalahan mendeteksi pola dominan **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Ini membuktikan bahwa skor sinyal tinggi (M5/M15 di atas 75) tidak menjamin keakuratan jika kondisi volatilitas (seperti XAUUSD) berbalik arah dan posisi dibiarkan terlalu lama (*holding time* > 10 menit).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Waktu Henti Maksimal (*Max Holding Time*):** Batasi durasi buka posisi maksimal 5 menit untuk scalping M5. Jika posisi belum mencapai target dalam 5 menit dan mulai minus, aktifkan *auto-cut* darurat guna mencegah terseret hingga terkena SL besar.
2. **Kenaikan Standar Skor Sinyal (`min_probabilitas`):** Karena pola kesalahan terbanyak terjadi pada skor $\ge$ 75, tingkatkan ambang batas minimal probabilitas dari 63% menjadi **70% - 75%** dan pertajam filter kekompakan M15 untuk mengurangi frekuensi *false breakout*.
3. **Optimasi Rasio *Risk-to-Reward* (R:R):** Sesuaikan jarak SL agar lebih ketat atau turunkan ambang batas *cut profit* maksimal menjadi 8%-10% guna mengunci keuntungan lebih cepat sebelum tersapu oleh pembalikan tren mendadak.