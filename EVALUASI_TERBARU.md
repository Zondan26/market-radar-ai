# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-24 07:34:59 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas berdasarkan data evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka 62,6% (77 win / 46 loss), total net profit masih negatif sebesar **$-74,42**.
* **Puncak & Erosi Profit:** *Peak profit* tercatat di angka **$5,48**, namun terjadi erosi yang masif sebesar **1458,03% ($79,9)**. Ini menunjukkan sistem gagal mengamankan profit akumulatif secara efektif sebelum tergerus oleh *drawdown*.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) dibandingkan `RUGI_KECIL` (8 trade). Hal ini menunjukkan bahwa sistem terlalu sering membiarkan posisi rugi menyentuh *Stop Loss* (SL) yang berukuran besar, sementara *auto-cut* profit bekerja terlalu cepat pada persentase kecil, sehingga rasio *Risk:Reward* menjadi tidak seimbang (profit kecil terpangkas cepat, rugi dibiarkan besar).

### 2. Durasi Tahan ke TP, SL, dan Auto-Cut
* **Ke TP (Rata-rata 13,19 menit):** Durasi yang wajar untuk scalping M5+M15, menunjukkan target profit tercapai ketika tren mendukung dalam tempo sedang.
* **Ke SL (Rata-rata 9,38 menit):** Durasi penahanan rugi relatif cepat, tetapi ukuran kerugian finansialnya terlalu dalam untuk durasi yang singkat tersebut (indikasi volatilitas XAUUSD yang tinggi atau penempatan SL yang terlalu longgar).
* **Auto-Cut Tanpa TP/SL (Rata-rata 2,9 menit):** Eksekusi *auto-cut* berjalan sangat cepat (di bawah 3 menit), yang efektif untuk memangkas posisi tidak stabil, namun sering mendahului potensi pembalikan arah harga (menyebabkan *CUT_UNTUNG_TIDAK_STABIL* sebanyak 24 kali).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat produktif dengan profit konsisten, namun mengalami degradasi parah mulai blok #61-#70 hingga akhir (#121-#123) di mana kerugian mendominasi blok akibat durasi tahan yang melar hingga 24+ menit.
* **Pola Kesalahan:** Memori kesalahan mencatat 37 kasus `rugi_skor_tinggi_ge_75` dan 10 kasus `rugi_tahan_lama_ge_10_menit`. Artinya, skor sinyal tinggi (di atas 75) tidak menjamin akurasi jika arah pasar (terutama XAUUSD) berbalik secara tiba-tiba, dan menahan posisi lebih dari 10 menit berkolerasi tinggi dengan hasil negatif.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batasan Waktu Tahan (*Max Holding Time*):** Batasi maksimal durasi open posisi scalping hingga 8–10 menit saja. Jika lewat dari waktu tersebut dan belum mencapai TP, wajibkan sistem melakukan *time-based exit* untuk menghindari lonjakan `RUGI_BESAR` (seperti pada trade #122 dan #123 yang bertahan >35 menit).
2. **Revisi Lebar *Stop Loss* dan Lebarkan Target *Cut Profit*:** Sesuaikan jarak SL agar tidak menghasilkan kerugian finansial yang timpang dibanding *average win*, serta naikkan ambang batas *cut profit* dinamis (misal di atas 15%) agar profit tidak tergerus terlalu dini oleh aturan `PROFIT_CUT_10_15_PCT`.
3. **Peningkatan Filter Sinyal (Akurasi M15):** Karena skor tinggi (≥75) masih sering menghasilkan rugi, perketat syarat `wajib_kompak_m15` dan naikkan `min_probabilitas` dari 63% menjadi minimal 70% khususnya pada instrumen volatil seperti XAUUSD untuk meredam frekuensi `RUGI_BESAR`.