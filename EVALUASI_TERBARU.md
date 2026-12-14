# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-15 06:56:49 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, lot 0.01) secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *Win Rate* (WR) cukup baik di angka **62.6%** (77 Win vs 46 Loss), net PnL masih tercatat negatif sebesar **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami erosi parah sebesar **-$79.9** atau setara dengan **1458.03%** dari puncaknya. Fitur rem tangan 30% aktif menandakan profit tergerus akibat volatilitas tajam.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* tanpa TP/SL terbukti efektif mengamankan profit kecil secara cepat (rata-rata durasi 2.9 menit). Sebaliknya, *Stop Loss* (SL) gagal membendung kerugian nominal; tercatat ada **38 kasus "Rugi Besar"** karena besarnya jarak SL yang tidak sebanding dengan target profit scalping.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP (13.19 menit):** Durasi tercapai cukup lambat untuk ukuran scalping M5, mengindikasikan target TP terlalu jauh atau sering tertahan di area konsolidasi.
* **Ke SL (9.38 menit):** Durasi tahan posisi rugi terlalu lama sebelum akhirnya terkena SL (bahkan mencapai >35 menit pada entry akhir). Ini menunjukkan sistem kurang agresif memotong kerugian lebih awal.
* **Auto-Cut Tanpa TP/SL (2.9 menit):** Ini adalah durasi ideal scalping, menunjukkan bahwa sistem bekerja paling optimal saat keluar pasar secara mandiri sebelum harga berbalik arah.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat profitabel, namun mengalami degradasi parah mulai blok #51 hingga #123 (banyak mencatatkan hasil "RUGI"). Blok terakhir (#121-#123) hancur dengan durasi rata-rata bengkak hingga 24.14 menit.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama didominasi oleh kategori **`rugi_skor_tinggi_ge_75` (37 kasus)** dan **`rugi_tahan_lama_ge_10_menit` (10 kasus)**. Ini berarti sinyal dengan skor tinggi (>75) masih sering terjebak dalam *fake breakout* dan sistem gagal melakukan cut-loss cepat ketika durasi melebihi 10 menit.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Sinyal & Naikkan Skor Minimum:** Tingkatkan `min_probabilitas` dari 63 menjadi **70-75**, serta wajibkan konfirmasi tren searah pada TF M15 guna meredam 37 kasus *rugi_skor_tinggi*.
2. **Implementasikan *Time-Based Stop Loss* (Max Holding Time):** Batasi maksimal durasi tahan posisi rugi (misal: maks 5-7 menit). Jika dalam waktu tersebut posisi belum menyentuh TP/Auto-Cut dan berada di zona merah, paksa sistem untuk menutup posisi guna mencegah kategori "Rugi Besar".
3. **Optimalkan Jarak SL dan Lebarkan Auto-Cut Profit:** Turunkan rasio risiko SL (perketat SL) atau perkecil rentang *cut profit* (misal di kisaran 5-10%) agar perolehan profit bersih tidak habis tergerus oleh sekali atau dua kali hantaman *SL Hit* yang besar.