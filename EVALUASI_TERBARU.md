# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-01 18:23:30 WIB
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
**ANALISIS EVALUASI RISET SCALPING OTOMATIS (XAUUSD & EURUSD)**

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Win rate cukup baik di 62.6% (77 WIN / 46 LOSS), namun net profit berakhir negatif **-$74.42**. Ini menunjukkan masalah asimetri risiko: profit kecil tidak mampu menutupi kerugian besar.
*   **Puncak & Erosi Profit:** Peak profit tercatat sebesar **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**. 
*   **Auto-Cut vs SL:** Mekanisme auto-cut (rata-rata durasi 2.9 menit) berhasil mengamankan profit cepat, namun ketika tren berbalik, sistem gagal memotong kerugian lebih awal, berujung pada 38 kasus `RUGI_BESAR` akibat terkena SL yang memakan porsi profit akumulatif sebelumnya.

**2. Evaluasi Durasi Tahan**
*   **Ke TP:** Rata-rata 13.19 menit.
*   **Ke SL:** Rata-rata 9.38 menit (cukup cepat, namun nominal kerugian terlalu besar per transaksi).
*   **Auto-Cut:** Rata-rata 2.9 menit. Durasi singkat ini ideal untuk scalping, tetapi pada entry akhir (#121-#123) durasi membengkak hingga 24.14 menit, menunjukkan kegagalan keluar pasar saat volatilitas berubah.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat tidak stabil. Blok awal (#31-#50) sangat profitable (Net +$18 & +$16), namun mengalami degradasi parah pada blok-blok berikutnya, khususnya #61-#70 (-$26.55) dan ditutup sangat buruk pada #121-#123 (-$24.44).
*   **Error Memory:** Dominasi pola kesalahan terbesar ada pada `rugi_skor_tinggi_ge_75` (37 kejadian). Artinya, skor sinyal tinggi (di atas 75) tidak menjamin validitas di market XAUUSD, sering terjebak *fake breakout* pada timeframe M5/M15.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Filter Skor & Konfirmasi M15:** Naikkan `min_probabilitas` dari 63% menjadi ≥75% dan wajibkan filter tren M15 yang lebih ketat untuk menekan 37 kasus `rugi_skor_tinggi_ge_75`.
2.  **Terapkan Time-based Stop (Max Holding Time):** Batasi maksimal durasi tahan posisi scalping di 5–7 menit. Jika belum mencapai TP/Auto-Cut dalam waktu tersebut, wajibkan sistem *forced close* untuk mencegah bengkaknya durasi rugi (>10 menit).
3.  **Perketat Asimetri Risk-Reward (Stop Loss Dinamis):** Turunkan toleransi `max_rugi_saldo_persen` atau perkecil jarak SL berbasis ATR (misal dari 0.35 ke 0.25) agar nominal `RUGI_BESAR` tidak menggerus profit dari 9-10 kali transaksi *win*.