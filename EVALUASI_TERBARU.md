# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-23 03:55:27 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data yang tersedia:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* tampak cukup baik di angka **62.6%** (77 win dari 123 trade), sistem mengalami **net profit negatif sebesar -$74.42**. Hal ini disebabkan oleh dominannya kategori rugi besar (38 trade) dibanding untung besar (28 trade).
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat kecil di **$5.48**, namun mengalami erosi yang masif sebesar **$79.9** atau setara dengan **1,458.03%**. Hal ini menunjukkan ketidakmampuan sistem mempertahankan profit akumulatif.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* tanpa TP/SL sangat agresif menutup posisi dalam durasi singkat untuk mengamankan profit kecil. Namun, ketika posisi berbalik arah, *Stop Loss (SL)* sering kali terkena pada nominal kerugian yang jauh lebih besar daripada rata-rata profit yang berhasil dikunci, menciptakan rasio *Risk:Reward* yang timpang (*negative expectancy*).

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit memerlukan waktu yang relatif lama untuk tercapai secara alami di market M5/M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menunjukkan bahwa posisi yang salah arah cenderung dibiarkan cukup lama sebelum akhirnya mengenai batas risiko (*SL*).
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, membuktikan bahwa algoritma *cut* dini sangat reaktif dalam memotong posisi (baik mengamankan sisa profit maupun membatasi kerugian awal).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok Entry:** Kinerja antar blok sangat fluktuatif. Blok awal hingga tengah (seperti Entry #31-#50) sempat mencetak profit konsisten. Namun, pada blok-blok akhir (terutama Entry #61-#70, #81-#90, dan #121-#123), performa merosot tajam dan menghasilkan akumulasi kerugian yang signifikan (contoh: Entry #121-#123 net -$24.44).
* **Pola Kesalahan (`error_memory`):** Pola kesalahan paling dominan adalah **`rugi_skor_tinggi_ge_75` (37 kali)** dan **`rugi_tahan_lama_ge_10_menit` (10 kali)**. Artinya, sistem kerap masuk posisi dengan skor keyakinan tinggi (di atas 75), namun tetap berujung rugi karena durasi tahan yang terlalu lama saat tren berbalik melawan posisi *SELL*.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Turunkan Durasi Maksimal (Time-based Exit):** Batasi durasi hold maksimal di angka 5–7 menit untuk mencegah kerugian membengkak akibat posisi yang dibiarkan terlalu lama (>10 menit) saat melawan tren.
2. **Optimalkan Rasio Risk:Reward (Perketat SL):** Sesuaikan jarak *Stop Loss* agar tidak lebih besar dari potensi *Take Profit*. Mengingat *win rate* sudah di atas 60%, memperkecil nominal *SL* per trade akan langsung membalikkan net PnL menjadi positif.
3. **Naikkan Ambang Batas Probabilitas (*Min Probability*):** Mengingat error terbanyak berasal dari skor $\ge 75$, naikkan syarat minimum probabilitas entry di mode *CAUTIOUS* dari 63% menjadi minimal 70%–75% guna menyaring sinyal palsu pada instrumen XAUUSD.