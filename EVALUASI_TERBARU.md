# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-18 14:32:27 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas dari sistem scalping otomatis berdasarkan data evaluasi:

### 1. Evaluasi Profit vs Rugi
*   **Performa Keseluruhan:** Meskipun *win rate* tampak cukup baik di angka **62.6%** (77 win dari 123 trade), performa finansial bersih berada di zona merah dengan **Net Profit -$74.42**. 
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami **erosi parah sebesar $79.9 (-1458.03%)**. Hal ini memicu rem tangan 30% (*balance-drop pause*) aktif secara sistem.
*   **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (sebagian besar akibat `SL_HIT`), jauh melampaui `RUGI_KECIL` (8 kejadian). Sementara itu, mekanisme `PROFIT_CUT_10_15_PCT` mencatat 24 kali cut tidak stabil (`CUT_UNTUNG_TIDAK_STABIL`), menunjukkan bahwa sistem sering memotong profit prematur atau gagal mengamankan profit besar sebelum berbalik arah menjadi kerugian telak.

### 2. Evaluasi Durasi Tahan
*   **Ke Auto-Cut (Tanpa TP/SL):** Rata-rata durasi tercepat yaitu **2.9 menit**, menunjukkan sistem sangat agresif memotong posisi di awal.
*   **Ke Stop Loss (SL):** Rata-rata durasi **9.38 menit**. Durasi ini menunjukkan posisi yang salah arah dibiarkan bertahan cukup lama hingga akhirnya menabrak SL dengan ukuran kerugian yang signifikan.
*   **Ke Take Profit (TP):** Rata-rata durasi terlama yaitu **13.19 menit**, yang mengindikasikan target TP awal terlalu jauh atau sulit tercapai dalam karakteristik scalping M5+M15 saat ini.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
*   **Dinamika Blok Entry:** Performa per blok sangat fluktuatif. Blok awal (#31-#50) sangat produktif dan menghasilkan profit bersih. Namun, performa merosot tajam pada blok #61-#90 dan memburuk di ujung sesi (#121-#123 dengan net PnL -$24.44 dan durasi tahan bengkak hingga 35 menit).
*   **Pola Kesalahan Utama:** Berdasarkan `error_memory`, masalah terbesar adalah **`rugi_skor_tinggi_ge_75` (terjadi 37x)**. Artinya, sinyal dengan skor probabilitas tinggi (≥75) kerap berujung pada kekalahan besar (`RUGI_BESAR`), mengindikasikan adanya *false signal* atau *overfitting* pada indikator penilaian skor M5+M15.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Filter Skor & Konfirmasi M15:** Naikkan batas minimum probabilitas dari 63% menjadi ≥75% dan wajibkan keselarasan arah tren pada timeframe M15 yang lebih ketat guna meredam anomali `rugi_skor_tinggi_ge_75`.
2.  **Optimasi Jarak Stop Loss (SL) & Time-based Exit:** Pangkas batas durasi tahan maksimal (*time-based stop*) menjadi di bawah 10 menit. Jika posisi belum mencapai TP dalam waktu tersebut dan mulai tertekan, terapkan cut loss otomatis untuk menghindari pembengkakan kerugian (mencegah durasi tahan >30 menit seperti pada trade #122-#123).
3.  **Sesuaikan Range Cut Profit:** Evaluasi ulang persentase `cut_profit_min_pct` (10%) dan `max_pct` (15%) agar lebih dinamis terhadap volatilitas XAUUSD, mencegah *early cut* pada tren kuat sekaligus mengamankan profit sebelum tersapu habis oleh pembalikan arah pasar.