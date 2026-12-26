# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-26 23:43:48 WIB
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

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Sistem mencatatkan win rate yang cukup baik di angka 62.6% (77 win dari 123 trade). Namun, secara finansial mengalami kerugian bersih (net profit) sebesar **-$74.42**.
*   **Puncak Profit & Erosi:** Peak profit tercatat sebesar $5.48, namun terjadi erosi yang masif sebesar **1458.03%** ($79.9), yang menunjukkan bahwa keuntungan kecil yang terkumpul habis tersapu oleh sedikit trade rugi berukuran besar.
*   **Auto-Cut vs SL:** Mekanisme *auto-cut* (terutama kategori *CUT_UNTUNG_TIDAK_STABIL* sebanyak 24 kali) efektif mengamankan profit kecil secara cepat. Sebaliknya, *Stop Loss (SL)* gagal membendung kerugian mendalam, dibuktikan dengan tingginya kategori *RUGI_BESAR* (38 trade) yang mendominasi kerugian akun.

**2. Evaluasi Durasi Tahan**
*   **Ke TP (Take Profit):** Rata-rata durasi 13.19 menit, menunjukkan target profit memerlukan waktu yang wajar dalam timeframe scalping M5+M15.
*   **Ke SL (Stop Loss):** Rata-rata durasi 9.38 menit. Durasi ini mengindikasikan bahwa posisi yang salah arah sering kali dibiarkan terlalu lama (bahkan hingga >35 menit pada entry akhir) sebelum akhirnya mengenai SL atau tergerus habis.
*   **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu 2.9 menit, menunjukkan sistem responsif dalam memotong posisi ketika kondisi pasar mulai tidak stabil.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat dominan profit, namun mulai mengalami degradasi parah pada blok tengah hingga akhir (contoh: Entry #61-#70 rugi -$26.55 dan Entry #121-#123 rugi -$24.44 dengan durasi membengkak hingga 24 menit).
*   **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar berada pada kategori `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Ini membuktikan bahwa sistem sering masuk pada sinyal dengan skor tinggi yang pada akhirnya berbalik arah, namun posisi tetap ditahan terlalu lama.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Durasi Maksimal Tahan Posisi (*Max Holding Time*):** Batasi durasi hold posisi maksimal 5-7 menit untuk scalping M5. Jika posisi belum mencapai TP dalam waktu tersebut dan menunjukkan indikasi berbalik arah, terapkan *forced auto-cut* untuk mencegah masuk ke kategori `RUGI_BESAR`.
2.  **Optimalkan Rasio Risk-to-Reward (SL lebih ketat):** Turunkan jarak *Stop Loss* atau perketat trailing stop, mengingat ukuran `RUGI_BESAR` ($11 - $14 per trade) jauh lebih besar dibanding rata-rata `UNTUNG_KECIL` / `UNTUNG_BESAR`, sehingga merusak struktur ekuitas.
3.  **Evaluasi Ulang Filter Skor Tinggi:** Karena pola kesalahan terbanyak berasal dari `rugi_skor_tinggi_ge_75`, tingkatkan syarat konfluensi indikator (misalnya wajib konfirmasi volume atau volatilitas ATR yang lebih ketat) sebelum mengeksekusi sinyal dengan skor di atas 75.