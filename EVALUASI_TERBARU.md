# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-27 03:35:07 WIB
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
* **Kinerja Keseluruhan:** Meskipun *win rate* tergolong baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **$-74.42**. Hal ini disebabkan oleh dominannya kategori `RUGI_BESAR` (38 trade) yang menggerus hasil dari 28 `UNTUNG_BESAR`.
* **Puncak Profit & Erosi:** *Peak profit* tercatat di angka **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%** dari puncaknya, memicu aktifnya rem tangan 30%.
* **Auto-Cut vs SL:** Perbandingan menunjukkan bahwa mekanisme *auto-cut* (seperti `PROFIT_CUT_10_15_PCT` dan *basket cut*) berhasil mengamankan profit kecil secara cepat, namun ketika posisi terseret melawan tren, *Stop Loss* (SL) gagal membatasi risiko secara efektif, menghasilkan kerugian nominal yang jauh lebih besar daripada rata-rata profit yang dikumpulkan.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP:** Rata-rata durasi ke Take Profit adalah **13.19 menit**, menunjukkan target profit memerlukan waktu yang wajar untuk tercapai pada timeframe M5+M15.
* **Ke SL:** Rata-rata durasi terkena Stop Loss adalah **9.38 menit**, yang mengindikasikan bahwa posisi yang salah arah sering kali ditahan terlalu lama sebelum akhirnya tertutup oleh SL.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**. Ini menunjukkan respons sistem yang sangat baik dalam memotong posisi berdasarkan kondisi pasar tertentu (seperti volatilitas tinggi atau *trailing*), meskipun belum cukup untuk mencegah kerugian dari *trade* yang terlanjur melompat jauh.

### 3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja per 10 entry sangat fluktuatif. Blok awal hingga tengah sempat stabil (misal: Entry #101-#110 sangat baik dengan +$35.42), namun performa merosot drastis pada blok akhir, terutama pada **Entry #121-#123** (net $-24.44 dengan durasi bengkak hingga 24 menit).
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan terbanyak terkonsentrasi pada kategori `rugi_skor_tinggi_ge_75` sebanyak **37 kali**. Ini anomali krusial: *trade* dengan skor probabilitas tinggi (>75) ternyata tetap sering berujung rugi besar, menandakan indikator skor saat ini belum sepenuhnya akurat menyaring volatilitas XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Wajib Kompak M15:** Naikkan syarat `min_probabilitas` dari 63% menjadi minimal **70%–75%** dan pastikan validasi tren M15 lebih ketat untuk meredam frekuensi `rugi_skor_tinggi_ge_75`.
2. **Perketat Jarak Stop Loss (Risk-Reward Adjustment):** Karena rata-rata `RUGI_BESAR` mendominasi dan durasi ke SL mencapai ~9 menit, pangkas jarak *Stop Loss* atau terapkan *hard SL* berbasis persentase modal yang lebih ketat agar besar kerugian per trade tidak melebihi rata-rata profit.
3. **Optimasi Batas Jeda (Cooldown) Saat *Drawdown*:** Pertimbangkan untuk mempercepat atau memperlama durasi `pause_duration_seconds` (saat ini 1 jam) jika terdeteksi streak rugi beruntun pada blok penutupan, guna menghindari mental trading sistem yang memaksakan recovery di pasar XAUUSD yang sedang trending kuat.