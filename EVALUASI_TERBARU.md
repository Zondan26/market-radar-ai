# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-28 09:32:25 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) secara singkat, padat, dan tuntas:

**1. Evaluasi Profit vs Rugi**
* Performa keseluruhan mengalami kerugian bersih ($Nett Loss$) sebesar -$74.42 meskipun *win rate* secara statistik masih di angka 62.6% (77 win, 46 loss). 
* Puncak profit (*peak profit*) tercatat tipis di $5.48, namun mengalami erosi yang sangat masif sebesar 1,458.03% (-$79.9) akibat dominannya kategori kerugian besar (*RUGI_BESAR* sebanyak 38 trade). 
* Perbandingan *auto-cut* vs SL menunjukkan ketidakseimbangan rasio *risk-to-reward*: profit yang diamankan lewat *auto-cut* terlalu kecil untuk menutupi hantaman *Stop Loss* (SL) yang mendominasi kerugian nominal.

**2. Evaluasi Durasi Tahan**
* **Ke TP:** Rata-rata 13.19 menit, menunjukkan target profit wajar untuk timeframe M5+M15.
* **Ke SL:** Rata-rata 9.38 menit, mengindikasikan posisi yang salah arah cenderung terseret cukup lama sebelum akhirnya terkena SL.
* **Auto-cut (tanpa TP/SL):** Rata-rata sangat cepat di 2.9 menit, mencerminkan respons sistem yang agresif memangkas posisi demi menghindari volatilitas liar.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
* Performa per blok entry sangat fluktuatif; blok awal (#31-#50) sangat produktif, namun mengalami degradasi performa parah pada blok akhir (#61 hingga #123), terutama blok terakhir yang mencatat durasi tahan hingga 24.14 menit dengan hasil negatif besar.
* Berdasarkan `error_memory`, pola kesalahan terbesar didominasi oleh `rugi_skor_tinggi_ge_75` (37x) dan `rugi_tahan_lama_ge_10_menit` (10x). Ini membuktikan bahwa skor sinyal tinggi (80-100) tidak menjamin keamanan jika tren berbalik melawan posisi *SELL*.

**4. Saran Penyetelan Parameter Konkret**
1. **Perketat Filter Volatilitas & Batas Durasi (`Max Holding Time`):** Turunkan batas waktu tahan maksimum posisi (misalnya cut otomatis jika posisi tidak bergerak ke arah profit dalam waktu >7 menit) untuk memotong potensi kerugian durasi panjang seperti yang terjadi pada entry #122 dan #123.
2. **Revisi Algoritma Skor Sinyal (`min_probabilitas`):** Tingkatkan ambang batas probabilitas minimum di atas 65% dan wajibkan konfirmasi tren searah yang lebih kuat pada M15 untuk meredam anomali `rugi_skor_tinggi_ge_75`.
3. **Optimasi Rasio *Risk-to-Reward* pada Cut Profit:** Lebarkan rentang *cut profit* dinamis atau sesuaikan jarak SL agar besaran nilai nominal saat terkena SL tidak jauh lebih besar dibanding saat mengamankan profit *auto-cut*.