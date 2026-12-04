# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-05 06:24:31 WIB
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
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 win dari 123 trade), total net profit masih negatif (`-$74.42`). Hal ini disebabkan oleh dominasi **Rugi Besar (38 trade)** yang menggerus hasil dari 28 Untung Besar dan 25 Untung Kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar `$5.48`, namun mengalami erosi masif sebesar `$79.9` atau setara dengan **1,458.03%**. 
* **Auto-Cut vs SL:** Mekanisme *auto-cut* tanpa TP/SL terbukti efektif mengamankan profit kecil secara cepat (rata-rata 2.9 menit), namun ketika posisi gagal dan terkena *Stop Loss* (SL), besaran kerugian per trade jauh lebih besar dibandingkan profit rata-rata yang dihasilkan, sehingga merusak rasio *risk-to-reward*.

### 2. Evaluasi Durasi Tahan Trade
* **Ke TP (Take Profit):** Rata-rata durasi `13.19 menit`, menunjukkan beberapa posisi memerlukan waktu agak lama untuk mencapai target penuh, namun masih dalam batas wajar scalping M5-M15.
* **Ke SL (Stop Loss):** Rata-rata durasi `9.38 menit`. Durasi ini mengindikasikan bahwa sistem terlalu lama menahan posisi yang salah sebelum akhirnya terkena SL, alih-alih melakukan cut loss dini.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat (`2.9 menit`), yang menunjukkan efektivitas fitur potong profit/rugi instan berdasarkan kondisi pasar dinamis.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Performa Per Blok:** Performa sistem sangat fluktuatif. Blok awal (seperti #31-#50 dan #101-#110) sangat impresif dengan profit bersih tinggi. Namun, memasuki blok akhir (#61 hingga #123), performa merosot tajam dengan dominasi blok rugi dan durasi tahan yang semakin molor (mencapai rata-rata 24.14 menit pada entry #121-#123).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor teknikal tinggi (≥75) namun tetap berujung rugi besar karena volatilitas XAUUSD yang agresif.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Naikkan Minimum Probabilitas:** Naikkan `min_probabilitas` dari 63 menjadi minimal 70 atau 75, serta pastikan konfirmasi M15 lebih ketat untuk menghindari jebakan sinyal palsu ber-skor tinggi (`score_m5/m15` ≥80 yang berujung SL).
2. **Implementasikan *Time-based Stop Loss* (Max Holding Time):** Batasi durasi tahan maksimum posisi rugi (misal: maks 5-7 menit). Jika dalam waktu tersebut posisi belum bergerak sesuai arah, lakukan *forced cut loss* otomatis untuk mencegah durasi tahan molor >10 menit yang menjadi sumber kerugian besar.
3. **Optimalkan Rasio Risk-to-Reward (Perketat Jarak SL / Lebarkan TP):** Sesuaikan jarak SL atau turunkan ambang batas *cut profit* dinamis agar nilai kerugian per SL tidak lebih besar dari 1.5x lipat rata-rata profit yang diamankan.