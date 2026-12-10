# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-10 15:56:30 WIB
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
* **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup baik di angka **62.6%** (77 WIN dari 123 trade), net PnL masih bernilai negatif **-$74.42**. Hal ini disebabkan oleh dominasi **Rugi Besar (38 trade)** yang menggerus hasil dari 28 Untung Besar dan 25 Untung Kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun terjadi erosi yang masif sebesar **$79.9** atau setara dengan **1458.03%** dari puncak akibat akumulasi kerugian besar di akhir sesi.
* **Auto-Cut vs SL:** Mekanisme *Auto-Cut* (terutama kategori *Cut Untung Tidak Stabil* sebanyak 24 kali) efektif mengamankan profit kecil secara cepat, namun perbandingan risiko tidak seimbang karena *Stop Loss* (SL) menghasilkan kerugian nominal yang jauh lebih besar daripada rata-rata profit yang dipangkas.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang sukses mencapai target memerlukan waktu tahan yang wajar untuk ukuran timeframe M5/M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini relatif cepat, mengindikasikan volatilitas tinggi pada XAUUSD yang langsung menabrak batas risiko ketika arah market berbalik.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat singkat yaitu **2.9 menit**. Ini menunjukkan respons sistem yang agresif untuk keluar pasar secara dini guna menghindari fluktuasi liar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #101-#110 sukses 100% net +$35.42), namun memburuk drastis pada blok akhir, terutama **Entry #121-#123** yang mencatat net **-$24.44** dengan durasi bengkak hingga 24.14 menit.
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan terbanyak terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Artinya, sistem kerap masuk pada sinyal dengan skor keyakinan tinggi (>75) namun tetap berujung rugi besar ketika durasi tahan melebihi 10 menit.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Skor (>80):** Karena kategori `rugi_skor_tinggi_ge_75` mendominasi kesalahan (37x), tingkatkan `min_probabilitas` dari 63 menjadi minimal **70-75** dan pastikan validasi tren M15 lebih ketat untuk menghindari jebakan *false breakout*.
2. **Implementasikan Time-Based Stop (Max Holding Time):** Batasi durasi tahan maksimum (misal: *hard cut* otomatis jika posisi belum TP/SL dalam waktu **8-10 menit**) untuk memotong potensi kerugian lama (>10 menit) yang terbukti menjadi penyebab utama kerugian besar.
3. **Optimalkan Rasio Risk-to-Reward (R:R):** Turunkan toleransi *Stop Loss* atau sesuaikan jarak ATR (`jarak_tambah_atr`) agar besaran kerugian per trade (*SL Hit*) tidak lebih besar daripada potensi profit dari *Auto-Cut*, sehingga *win rate* 62.6% dapat menghasilkan net profit yang positif.