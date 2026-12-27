# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-28 05:43:27 WIB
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
* **Kinerja Keseluruhan:** Total 123 trade dengan Win Rate 62.6% (77 win, 46 loss), namun membukukan Net Profit negatif sebesar **-$74.42**. Hal ini menunjukkan asimetri risiko di mana besarnya kerugian per posisi (*Rugi Besar* 38 trade) menggerus akumulasi kemenangan kecil.
* **Puncak Profit & Erosi:** Puncak profit tercatat di **$5.48**, namun mengalami erosi ekstrem sebesar **1,458.03%** (-$79.9), memicu aktifnya fitur pengaman (*rem tangan* 30%).
* **Auto-Cut vs SL:** Mekanisme *auto-cut* efektif mengamankan profit cepat (tercatat 24 kasus cut profit tidak stabil), tetapi ketika pasar berbalik, sistem gagal memangkas kerugian lebih awal, sehingga terseret hingga terkena *Stop Loss* (SL) dengan nominal rugi yang besar.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang cukup panjang untuk tercapai pada kondisi tertentu.
* **Ke SL (Stop Loss):** Rata-rata **9.38 menit**. Durasi ini relatif cepat untuk ukuran *loss*, mengindikasikan volatilitas XAUUSD yang tinggi sering menembus batas toleransi risiko sebelum tren berbalik.
* **Auto-Cut Tanpa TP/SL:** Rata-rata sangat cepat yaitu **2.9 menit**, membuktikan fungsi *scalping* kilat berjalan baik pada kondisi pasar yang stabil, namun kurang responsif saat volatilitas melonjak.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Performa Per Blok:** Blok awal (misal #31-#50 dan #101-#110) sangat produktif dan menghasilkan profit bersih. Namun, performa memburuk tajam pada blok akhir (seperti #61-#70 dan #121-#123) akibat peningkatan durasi tahan dan lonjakan *loss*.
* **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar adalah **`rugi_skor_tinggi_ge_75` (37 kejadian)**. Ini mengindikasikan bahwa entry dengan skor probabilitas tinggi (>75) tidak menjamin keamanan jika kondisi *market breadth* atau arah M15 melenceng, diperparah dengan kecenderungan menahan posisi rugi terlalu lama (>10 menit pada beberapa trade akhir).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Konfirmasi M15:** Naikkan batas minimum probabilitas (`min_probabilitas`) dari 63% menjadi **70%-75%** dan pastikan validasi `wajib_kompak_m15` lebih ketat untuk menghindari sinyal palsu pada skor tinggi.
2. **Perpendek Batas Maksimal Durasi Tahan (*Time-based Stop*):** Implementasikan *auto-cut* berbasis waktu (misalnya maksimal 5-7 menit untuk scalping M5). Jika posisi belum mencapai target dalam durasi tersebut, paksa sistem untuk menutup posisi guna menghindari jebakan *holding losers*.
3. **Perketat Jarak ATR & Evaluasi Cut-Loss Dinamis:** Sesuaikan jarak tambah ATR (saat ini 0.35) atau perketat persentase *trailing stop* / *cut loss* harian agar besaran *Rugi Besar* tidak mendominasi dan menghapus hasil dari 62% win rate yang sudah dicapai.