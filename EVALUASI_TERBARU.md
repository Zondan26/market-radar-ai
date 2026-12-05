# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-05 20:56:21 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *Win Rate* cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *Net Profit* negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominasi kategori `RUGI_BESAR` sebanyak **38 trade** yang menggerus hasil kemenangan kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%**. 
* **Auto-Cut vs SL:** Mekanisme auto-cut profit (10%-15%) dan cut tidak stabil berfungsi aktif, tetapi gagal menahan kerugian saat *Stop Loss* (SL) tersangkut. Rata-rata nominal rugi besar dari SL jauh melampaui rata-rata profit yang diamankan, menunjukkan rasio *Risk-to-Reward* (RRR) yang terbalik.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**. Durasi ini menunjukkan posisi TP tercapai dalam waktu wajar untuk timeframe M5+M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi yang relatif cepat ini mengindikasikan volatilitas tinggi pada XAUUSD, di mana harga bergerak melawan posisi secara agresif sebelum sempat diamankan.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat, yakni **2.9 menit**. Ini menunjukkan sistem cukup responsif memotong posisi ketika kondisi pasar mulai tidak stabil.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat mencatat hasil positif (contoh: Entry #101-#110 untung $35.42), namun memburuk drastis pada blok akhir (Entry #121-#123 rugi -$24.44 dengan durasi bengkak hingga 24+ menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)**. Sistem sering masuk posisi dengan skor keyakinan tinggi (65–100), namun tetap berujung pada kerugian besar, mengindikasikan indikator penskoran kurang akurat membaca momentum pembalikan arah pasar.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Jarak Stop Loss (SL) & Aktifkan Trailing Stop:** Turunkan batas maksimal rugi per trade dengan memperketat SL atau menerapkan *trailing stop* berbasis ATR yang lebih ketat guna menghindari kategori `RUGI_BESAR` (>-$14).
2. **Revisi Minimum Probabilitas & Skor:** Naikkan `min_probabilitas` dari 63% menjadi **70%-75%** untuk menyaring sinyal palsu, mengingat mayoritas kerugian besar terjadi pada trade dengan skor M5/M15 yang tinggi (≥75).
3. **Batasi Maksimal Durasi Tahan (Time-based Stop):** Tambahkan aturan *auto-cut* berdasarkan waktu (misal: paksa tutup posisi jika dalam waktu 10 menit tidak bergerak ke arah TP) untuk mencegah kasus seperti Entry #122 dan #123 yang tertahan hingga 35 menit dan berujung rugi besar.