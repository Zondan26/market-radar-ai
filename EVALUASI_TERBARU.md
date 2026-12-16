# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-17 02:13:22 WIB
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
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka **62.6%** (77 WIN dari 123 trade), performa finansial secara keseluruhan mengalami kerugian bersih (**Net Profit: -$74.42**). 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi yang sangat ekstrem sebesar **1,458.03%** (-$79.9) akibat akumulasi kerugian besar.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* profit (terutama kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 kali) gagal menyelamatkan performa karena besarnya nominal *Stop Loss* (`RUGI_BESAR` sebanyak 38 kali) jauh menggerus hasil kemenangan kecil yang dikumpulkan.

### 2. Evaluasi Durasi Tahan
* **Ke TP & Auto-Cut:** Rata-rata durasi menuju TP adalah **13.19 menit**, sedangkan *auto-cut* tanpa TP/SL jauh lebih cepat di angka **2.9 menit**. Hal ini menunjukkan sistem cukup responsif memotong posisi saat kondisi tidak stabil.
* **Ke SL:** Rata-rata durasi menuju SL adalah **9.38 menit**. Pada beberapa entry akhir (seperti entry #122 dan #123), durasi tahan membengkak hingga >35 menit, mengindikasikan adanya kelambatan sistem dalam mengeksekusi cut loss pada tren yang melawan posisi (tahan posisi terlalu lama).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat mencatat profit konsisten (misal: Entry #101-#110 untung $35.42), namun hancur pada blok-blok akhir akibat lonjakan rugi besar (misal: Entry #61-#70 rugi -$26.55 dan Entry #121-#123 rugi -$24.44).
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan terbesar berada pada kategori **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Sistem sering salah menilai kekuatan sinyal (skor tinggi tetap terkena SL) dan terlambat memotong kerugian tatkala durasi melampaui 10 menit.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Wajib Kompak M15:** Naikkan batas minimal probabilitas dari 63% menjadi **70%-75%** guna meredam anomali pada trade berskor tinggi (`rugi_skor_tinggi_ge_75`).
2. **Terapkan Time-Based Stop Loss (Maksimal 10 Menit):** Batasi durasi *holding time* maksimal 10 menit untuk instrumen XAUUSD jika posisi belum menyentuh TP, guna memotong potensi kerugian besar akibat tren berbalik arah.
3. **Persempit Lebar Stop Loss / Perketat Auto-Cut Rugi:** Imbangi *Risk-to-Reward Ratio* dengan memperketat batas toleransi kerugian per trade, mengingat dominasi `RUGI_BESAR` (38x) menjadi penyebab utama erosi saldo meskipun *win rate* di atas 60%.