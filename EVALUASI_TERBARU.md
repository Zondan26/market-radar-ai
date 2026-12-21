# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-22 01:01:39 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-3.1-flash-lite) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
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
Berikut adalah analisis evaluasi riset scalping otomatis Anda:

### 1. Evaluasi Profit vs Rugi
*   **Kinerja:** Win rate 62.6% tidak cukup untuk menutupi *Rugi Besar* (38x) yang mendominasi. Net PnL negatif (-$74.42) menunjukkan sistem mengalami *bleeding* akibat SL yang jauh lebih besar daripada profit rata-rata.
*   **Erosi Profit:** Erosi mencapai **1458.03%** dari puncak profit ($5.48). Ini indikator fatal: sistem gagal mengunci profit dan membiarkan posisi yang sudah untung berbalik menjadi rugi besar.
*   **Auto-cut vs SL:** Auto-cut (10-15%) sering memotong profit terlalu dini saat tren kuat, sementara SL tidak mampu menahan kerugian saat market berbalik arah secara tajam.

### 2. Evaluasi Durasi
*   **TP (13.19 mnt) vs SL (9.38 mnt):** Durasi SL yang lebih cepat dari TP menunjukkan sistem sering terkena *stop-out* sebelum mencapai target profit.
*   **Auto-cut (2.9 mnt):** Durasi ini terlalu singkat. Sistem sering melakukan *exit* prematur pada posisi yang sebenarnya berpotensi memberikan profit lebih besar, namun di sisi lain, durasi ini tidak membantu saat market sedang *sideways* yang berujung pada SL.

### 3. Evaluasi Blok 10 Entry & Error Memory
*   **Pola Kesalahan:** *Error_memory* mencatat 37x *rugi_skor_tinggi_ge_75*. Artinya, sistem tetap melakukan entry saat kondisi market (skor M5/M15) terlihat "bagus", namun justru di situlah terjadi *fakeout* atau *reversal* mendadak.
*   **Blok Entry:** Terlihat degradasi performa yang drastis pada blok terakhir (#121-#123) dengan durasi tahan posisi membengkak hingga 24 menit (indikasi *holding loss* atau *revenge trading*). Blok #101-#110 adalah performa puncak, namun gagal dipertahankan karena ketidakstabilan sistem saat volatilitas meningkat.

### 4. Saran Penyetelan Parameter
1.  **Revisi Rasio Risk/Reward:** Ubah logika *cut profit* dari persentase statis (10-15%) menjadi berbasis *Trailing Stop* (misal: aktifkan setelah profit 10%, trail setiap 5%). Ini akan mencegah erosi 1458% dengan mengunci profit saat harga berbalik.
2.  **Filter Volatilitas (ATR):** Tambahkan filter *ATR Multiplier* pada entry. Jika ATR > 0.40 (volatilitas terlalu tinggi), sistem harus berhenti trading. Data menunjukkan kerugian besar terjadi saat market bergerak liar (XAUUSD).
3.  **Hard Stop pada Streak Rugi:** Tambahkan parameter `max_consecutive_loss = 3`. Jika terjadi 3x loss berturut-turut, sistem wajib *pause* selama 2 jam (bukan 1 jam) untuk menghindari *over-trading* dan *emotional bias* pada algoritma saat market sedang tidak sesuai dengan model.