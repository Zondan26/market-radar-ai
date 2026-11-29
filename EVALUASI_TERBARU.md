# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-29 08:46:01 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 WIN dari 123 trade), sistem mencatatkan net PnL negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominannya kategori rugi besar (38 trade) yang menggerus hasil kemenangan.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, dengan tingkat erosi yang masif mencapai **1,458.03%** ($79.9). Ini menunjukkan bahwa sistem gagal mengunci profit kecil secara konsisten dan membiarkan posisi rugi berkembang tak terkendali.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* (`BASKET_PROFIT_CUT` / `PROFIT_CUT_10_15_PCT`) bekerja cepat memotong profit (24 trade tercatat laba tidak stabil), namun tidak diimbangi dengan proteksi *Stop Loss* (SL) yang ketat. Akibatnya, saat SL tersenggol, besaran kerugian per trade jauh lebih besar daripada rata-rata profit yang berhasil diamankan.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang sukses mencapai target membutuhkan waktu moderat untuk bergerak sesuai arah tren M5+M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini relatif cepat, mengindikasikan volatilitas XAUUSD sering kali langsung menembus batas toleransi risiko sesaat setelah entry, atau penempatan SL yang terlalu ketat terhadap struktur market.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat singkat yaitu **2.9 menit**, membuktikan bahwa sistem sangat responsif melakukan eksekusi dini berdasarkan kondisi *indicator/momentum* sebelum menyentuh target akhir.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal dan beberapa blok tengah sempat mendulang profit (misal Entry #101-#110 sukses 100% *win* +$35.42), namun performa memburuk drastis pada blok akhir (Entry #121-#123 mencetak net -$24.44 dengan durasi bengkak hingga 35 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Sistem sering salah mengartikan skor probabilitas tinggi (>75) pada XAUUSD, di mana sinyal valid justru berbalik arah menjadi *fake breakout* dan ditahan terlalu lama oleh bot.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Jarak SL & Batas Waktu Hold (Max Holding Time):** Pangkas batas maksimal durasi tahan posisi rugi. Jika trade melewati 10 menit tanpa kejelasan arah (mengingat rata-rata durasi SL di 9.38 menit), paksa sistem untuk melakukan * forced cut* guna mencegah kerugian besar per posisi (menghindari LOSS >$14).
2. **Revisi Minimum Probabilitas & Konfirmasi M15:** Naikkan `min_probabilitas` dari 63% ke level yang lebih selektif (misal 75%-80%) dan perketat filter `wajib_kompak_m15` untuk meredam dominasi `rugi_skor_tinggi_ge_75`.
3. **Optimasi Rasio *Risk-to-Reward* (RRR):** Sesuaikan parameter *Smart Early TP* dan rentang *Cut Profit* (10%-15%) agar perolehan profit per trade *win* secara matematis mampu menutup risiko dari 1 kali hit SL, guna menghentikan siklus *net profit* negatif meskipun *win rate* di atas 60%.