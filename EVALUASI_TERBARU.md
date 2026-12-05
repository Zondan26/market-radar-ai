# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-06 04:40:53 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas terhadap evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominasi kategori `RUGI_BESAR` (38 trade) yang menggerus hasil dari 28 `UNTUNG_BESAR` dan 25 `UNTUNG_KECIL`.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**, yang memicu aktifnya fitur pengaman (`rem_tangan_30pct_aktif`).
* **Auto-Cut vs SL:** Mekanisme *auto-cut* (`BASKET_PROFIT_CUT` / `PROFIT_CUT_10_15_PCT`) efektif mengamankan profit kecil secara cepat, namun ketika tren berbalik, sistem gagal memotong kerugian lebih awal sehingga terseret hingga mengenai *Stop Loss* (`SL_HIT`) dengan nominal rugi per trade yang jauh lebih besar daripada rata-rata profit.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP (Rata-rata 13.19 menit):** Durasi menuju *Take Profit* relatif wajar untuk timeframe M5+M15, tetapi durasi ini terlalu lama bagi gaya *scalping* agresif, meningkatkan risiko pembalikan arah di tengah jalan.
* **Ke SL (Rata-rata 9.38 menit):** Waktu tahan posisi rugi hampir 10 menit menunjukkan indikasi "mengharap harga berbalik" (*hope trading*), di mana posisi rugi dibiarkan terlalu lama alih-alih di-*cut* secara dini.
* **Auto-Cut Tanpa TP/SL (Rata-rata 2.9 menit):** Ini adalah durasi paling ideal dalam sistem scalping. Eksekusi cepat di bawah 3 menit terbukti efektif mengamankan margin ketika volatilitas tidak menentu.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja antar blok sangat fluktuatif. Blok awal hingga tengah sempat stabil (misal: Entry #31-#50 dan #101-#110 sangat dominan profit), namun memburuk drastis pada blok akhir (Entry #61-#70 dan #121-#123) akibat besarnya kerugian per posisi. Blok terakhir (#121-#123) bahkan mencatat durasi rata-rata terpanjang (24.14 menit) dengan *net PnL* yang sangat buruk (-$24.44).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Ini membuktikan bahwa skor sinyal tinggi (di atas 75) tidak menjamin kevalidan jika kondisi makro/order flow berubah, dan menahan posisi lebih dari 10 menit adalah blunder fatal dalam sistem ini.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batas Maksimal Durasi Tahan (*Max Holding Time*):** Tambahkan aturan *hard stop* berbasis waktu maksimal 5 menit untuk semua posisi. Jika dalam 5 menit posisi belum mencapai TP atau *auto-cut*, wajibkan sistem menutup posisi secara paksa guna menghindari kerugian besar akibat durasi >10 menit.
2. **Koreksi Rasio Risiko/Imbal Hasil (*Risk-to-Reward Ratio*):** Ukuran *Stop Loss* saat ini terbukti jauh lebih besar daripada potensi profit cut 10-15%. Turunkan batasan SL atau percepat aktivasi *Trailing Stop* / *Break Even Stop* begitu profit menyentuh angka kecil ($1-$2) untuk menghentikan dominasi kategori `RUGI_BESAR`.
3. **Validasi Ulang Skor Sinyal M5+M15:** Karena ada 37 kasus rugi pada skor $\ge 75$, tingkatkan syarat filter tambahan (misalnya wajib konfirmasi indikator momentum seperti RSI/MACD atau filter spread) sebelum mengeksekusi sinyal dengan skor tinggi agar tidak terjebak *fake breakout*.