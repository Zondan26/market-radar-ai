# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-17 07:58:43 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas terhadap evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Total 123 trade menghasilkan Win Rate 62.6% (77 win, 46 loss), namun Net PnL masih negatif di **-$74.42**. Hal ini disebabkan oleh dominannya kategori rugi besar (38 trade) yang menggerus profit dari 28 untung besar dan 25 untung kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak*) tercatat di **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%** dari puncak akibat rentetan *Stop Loss* yang dalam.
* **Auto-Cut vs SL:** Mekanisme auto-cut profit (10%-15%) dan penutupan dini (*basket profit cut*) efektif mengamankan profit kecil secara cepat. Sebaliknya, perbandingan dengan *Stop Loss* (SL) sangat timpang; besarnya nominal kerugian saat SL tertembus jauh melampaui rata-rata profit per trade, membuat sistem mengalami defisit bersih meski win rate di atas 60%.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu konfirmasi tren yang cukup stabil di timeframe M5/M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menandakan posisi yang salah arah cenderung terseret volatilitas (terutama XAUUSD) dalam waktu relatif cepat sebelum mencapai titik toleransi maksimal.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, membuktikan bahwa algoritma cut profit/loss dini bekerja agresif untuk memangkas eksposur risiko di awal durasi trade.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sempat mencetak profit konsisten, namun mengalami degradasi tajam pada blok-blok berikutnya (misal: #61-#70 rugi -$26.55, #81-#90 rugi -$17.79, hingga #121-#123 yang anjlok -$24.44 akibat durasi tahan yang melar hingga 24+ menit).
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan terbesar adalah kategori `rugi_skor_tinggi_ge_75` (tercatat 37 kali). Ironisnya, posisi dengan skor sinyal tinggi (skor 80–100) kerap berujung pada *Rugi Besar* saat terseret tren berlawanan, mengindikasikan indikator M5/M15 mengalami *false signal* saat volatilitas tinggi.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Rasio Risk-to-Reward (RRR) & Lebarkan TP:** Turunkan jarak *Stop Loss* atau perketat *Trailing Stop* otomatis agar kerugian per trade tidak melebihi perolehan profit rata-rata (kategori `RUGI_BESAR` harus ditekan).
2. **Validasi Ulang Skor Sinyal Tinggi:** Karena pola kesalahan terbanyak terjadi pada skor $\ge 75$, tambahkan filter konfirmasi volume atau indikator volatilitas (seperti ATR yang lebih ketat) sebelum mengeksekusi sinyal dengan skor tinggi pada XAUUSD.
3. **Batasi Maksimal Durasi Tahan (*Time-based Stop*):** Mengingat trade yang bertahan $>10$ menit cenderung berujung rugi besar (seperti entry #122 & #123 yang mencapai 35 menit), terapkan *hard stop* durasi maksimal 8-10 menit untuk menutup otomatis posisi yang "nyangkut" sebelum terkena SL penuh.