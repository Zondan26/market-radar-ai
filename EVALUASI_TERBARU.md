# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-21 05:37:43 WIB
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
Berikut analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) berdasarkan data 123 *trade*:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Walaupun *win rate* cukup baik di angka **62.6%** (77 *win*, 46 *loss*), *net profit* tercatat negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominasi kategori rugi besar (38 *trade*) yang menggerus hasil dari 28 *untung besar* dan 25 *untung kecil*.
* **Puncak Profit & Erosi:** *Peak profit* tercatat sangat rendah di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau **1458.03%** dari puncaknya. Sistem telah memicu *rem tangan 30%* (`rem_tangan_30pct_aktif: true`).
* **Auto-Cut vs SL:** Mekanisme *auto-cut* (seperti `PROFIT_CUT_10_15_PCT`) efektif mengamankan profit kecil secara cepat, namun *Stop Loss (SL)* tidak seimbang secara rasio *risk-to-reward*, di mana 1 kali *SL hit* berukuran besar mampu menghapus akumulasi 2–3 kali profit *auto-cut*.

### 2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)
* **Ke TP:** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang dibiarkan mencapai target penuh membutuhkan waktu lebih lama dan rentan terhadap pembalikan arah pasar (terutama pada instrumen volatil seperti XAUUSD).
* **Ke SL:** Rata-rata durasi **9.38 menit**. Durasi ini mengindikasikan bahwa posisi yang menuju SL tertahan cukup lama sebelum akhirnya menyerah, mencerminkan sifat *holding losers* yang merugikan.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat, yakni **2.9 menit** (bahkan banyak yang < 1 menit). Ini membuktikan bahwa strategi *scalping* berbasis durasi pendek bekerja sangat baik untuk mengunci profit mikro sebelum terseret volatilitas.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #31-#50 dan #101-#110), namun hancur pada blok akhir seperti Entry #61-#70 (-$26.55) dan Entry #121-#123 (-$24.44 dengan durasi bengkak >24 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem sering masuk pada sinyal berskor tinggi (75-100), namun ketika pasar berbalik, posisi dibiarkan terlalu lama ( >10 menit) hingga terkena *SL* berukuran besar.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batas Waktu Tahan (*Max Holding Time*):** Batasi durasi *floating loss* maksimal 5 menit untuk *scalping*. Jika posisi belum menyentuh TP dalam 5-7 menit, wajibkan sistem melakukan *time-based cut* untuk menghindari kategori `rugi_tahan_lama` dan *SL* besar.
2. **Optimalkan Rasio Risiko (*Risk-to-Reward Ratio*):** Turunkan jarak *Stop Loss* atau perketat *Trailing Stop* secara agresif. Mengingat rata-rata *SL* memakan belasan dolar per *trade* (sementara *auto-cut profit* relatif kecil), jarak SL harus dipangkas agar kerugian per transaksi tidak lebih besar dari potensi *auto-cut 10-15%*.
3. **Kenaikan Standar Sinyal M15:** Tingkatkan `min_probabilitas` dari 63% menjadi minimal 70%-75% dan pastikan filter `wajib_kompak_m15` lebih ketat untuk menekan frekuensi `rugi_skor_tinggi_ge_75` yang menyumbang 37 kasus kerugian.