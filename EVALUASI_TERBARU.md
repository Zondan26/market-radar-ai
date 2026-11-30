# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-01 05:47:17 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-flash-lite-latest) | models=[models/gemini-2.5-flash, models/gemini-2.5-pro, models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it].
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
**Analisis Evaluasi Riset Scalping Otomatis (XAUUSD & EURUSD)**

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Walaupun *win rate* tampak cukup baik di angka 62.6% (77 win dari 123 trade), performa finansial bersih (net profit) masih negatif sebesar **$-74.42**. 
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka $5.48, namun mengalami erosi yang sangat masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan bahwa keuntungan kecil yang terkumpul tergerus habis oleh kekalahan besar.
*   **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (dibandingkan `RUGI_KECIL` yang hanya 8 kali). Ini membuktikan bahwa sistem *Stop Loss* (SL) yang ada saat ini terlalu longgar atau lambat dibandingkan mekanisme *auto-cut*, sehingga sekali terkena SL, bebannya langsung merusak akumulasi profit.

**2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)**
*   **Ke TP:** Rata-rata durasi menuju Take Profit adalah **13.19 menit**, yang masih wajar untuk timeframe M5+M15.
*   **Ke SL:** Rata-rata durasi menuju Stop Loss adalah **9.38 menit**, namun pada trade akhir (seperti entry 122-123), durasi tahan sempat membengkak hingga >35 menit. Ini indikasi *holding loser* (menahan posisi rugi terlalu lama).
*   **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat di angka **2.9 menit**, yang menunjukkan sistem cukup responsif memotong posisi ketika kondisi pasar tidak stabil atau volatilitas berubah (misal aturan ADX/profit cut 10-15%).

**3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat stabil (contoh Entry #101-#110 untung $35.42), namun memburuk drastis pada blok-blok akhir seperti Entry #61-#70 (rugi $-26.55) dan Entry #121-#123 (rugi $-24.44 dengan durasi membengkak).
*   **Pola Kesalahan:** Memori kesalahan mencatat **37 kejadian rugi dengan skor tinggi ($\ge 75$)** dan **10 kejadian rugi dengan durasi $\ge 10$ menit**. Artinya, sistem kerap masuk berdasarkan skor indikator yang tinggi, namun gagal mengantisipasi pembalikan arah pasar yang tajam (khususnya pada instrumen volatil seperti XAUUSD).

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Maksimal Durasi Tahan Rugi (Time-based Stop Loss):** Tambahkan batasan waktu keras (*hard time-stop*) maksimal 7-8 menit untuk posisi yang tidak kunjung bergerak ke arah profit guna mencegah kerugian besar akibat menahan posisi terlalu lama.
2.  **Validasi Ulang Skor Sinyal ($\ge 75$):** Karena banyak kerugian terjadi pada skor tinggi, tambahkan filter tambahan seperti konfirmasi arah tren M15 yang lebih ketat atau filter volatilitas ATR sebelum eksekusi order SELL/BUY.
3.  **Turunkan Ambang Batas Cut Rugi (Risk-Reward Ratio):** Evaluasi ulang jarak *Stop Loss* agar lebih ketat atau percepat *auto-cut* kerugian saat floating minus mencapai persentase tertentu, guna menghentikan dominasi kategori `RUGI_BESAR` (38x).