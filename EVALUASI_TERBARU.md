# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-10 03:18:59 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) yang singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
*   **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup tinggi di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan **Net Profit negatif sebesar -$74.42**. Hal ini disebabkan oleh dominasi **Rugi Besar (38 trade)** yang menggerus hasil dari 28 Untung Besar dan 25 Untung Kecil.
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun terjadi erosi ekstrem sebesar **$79.9 (-1458.03%)**. 
*   **Auto-Cut vs SL:** Mekanisme *auto-cut* (terutama kategori *CUT_UNTUNG_TIDAK_STABIL* sebanyak 24 kali) gagal menahan kejatuhan saldo karena saat posisi rugi, sistem membiarkan trade terkena **Stop Loss (SL) murni** dengan nominal kerugian per trade yang jauh lebih besar ($11 hingga $14) daripada rata-rata profit bersih per trade kemenangan.

### 2. Evaluasi Durasi Tahan (TP, SL, & Auto-Cut)
*   **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang cukup lama dan rentan terkena pembalikan arah pasar sebelum mencapai target penuh.
*   **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menandakan bahwa posisi yang salah arah cenderung dibiarkan terlalu lama (hampir 10 menit) sebelum akhirnya memicu SL.
*   **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat, yakni **2.9 menit**, yang menunjukkan efektivitas pemangkasan posisi dini pada kondisi tertentu, meski belum mampu memotong kerugian besar secara proaktif.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
*   **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat dominan profit, namun mengalami degradasi parah pada blok tengah hingga akhir (contoh: blok #61-#70 rugi -$26.55 dan blok #121-#123 rugi -$24.44 dengan durasi bengkak hingga 24 menit).
*   **Pola Kesalahan (*error_memory*):** Masalah terbesar terdeteksi pada kategori **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Sistem sering masuk posisi dengan skor keyakinan tinggi (M5/M15 di atas 75), namun ketika tren berbalik, posisi ditahan terlalu lama hingga terkena SL maksimal.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Cut Loss Berbasis Waktu (*Time-based Stop*):** Aktifkan *auto-cut* rugi jika posisi tidak bergerak ke arah profit dalam durasi maksimal **5 menit** (mengingat rata-rata rugi terjadi di atas 9 menit) untuk menghindari kerugian besar per transaksi (>-$10).
2.  **Validasi Ulang Indikator Skor Tinggi:** Evaluasi ulang formula skor M5 dan M15. Skor $\ge 75$ saat ini terbukti masih sering menghasilkan *false signal* pada XAUUSD; naikkan ambang batas (*min_probabilitas*) dari 63% menjadi minimal **70%–75%** untuk menyaring noise pasar.
3.  **Persempit Range *Cut Profit*:** Sesuaikan target *cut profit* menjadi lebih agresif di kisaran **5%–10%** (turun dari 10%-15%) guna mengamankan profit kecil lebih cepat sebelum tergerus oleh volatilitas emas (XAUUSD).