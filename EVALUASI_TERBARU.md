# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-02 02:34:44 WIB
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
* **Performa Keseluruhan:** Meskipun win rate cukup baik di angka **62.6%** (77 win / 46 loss), net profit akhir justru minus **-$74.42**. Hal ini disebabkan oleh dominasi kategori `RUGI_BESAR` (38 trade) yang menggerus hasil dari 28 `UNTUNG_BESAR`.
* **Puncak Profit & Erosi:** Peak profit tercatat sebesar **$5.48**, namun mengalami erosi yang sangat masif sebesar **$79.9** atau setara dengan **1,458.03%**. Hal ini memicu sistem pengaman `rem_tangan_30pct_aktif`.
* **Auto-Cut vs SL:** Mekanisme *Auto-Cut* (terutama kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24x) berhasil mengamankan profit kecil secara cepat, namun *Stop Loss* (SL) gagal membendung kerugian mendalam. Besarnya nilai kerugian per SL jauh melampaui rata-rata profit cut, membuat rasio *Risk-to-Reward* tidak seimbang.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP (13.19 menit) & Auto-Cut (2.9 menit):** Durasi menuju TP tergolong wajar untuk scalping M5+M15, sementara auto-cut bekerja sangat cepat (rata-rata di bawah 3 menit) untuk mengamankan posisi.
* **Ke SL (9.38 menit):** Durasi tahan saat terkena SL terlalu lama (mendekati 10 menit). Berdasarkan *error_memory*, terdapat 10 kasus "rugi tahan lama $\ge$ 10 menit" (terburuk mencapai 35+ menit pada trade #122-#123), yang mengindikasikan sistem terlambat memotong kerugian (*delayed cut loss*).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #101-#110 menghasilkan +$35.42), namun performa anjlok drastis pada blok akhir (#121-#123) dengan net PnL -$24.44 dan durasi membengkak hingga 24+ menit.
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan tertinggi adalah `rugi_skor_tinggi_ge_75` sebanyak **37 kali**. Ini menunjukkan bahwa *signal score* yang tinggi (skor 75-100) tidak menjamin ke akuratan arah tren, sering kali berbalik arah secara agresif (terutama pada instrumen XAUUSD).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Hentikan Hold Lama:** Naikkan `min_probabilitas` dari 63% menjadi minimal **75%** dan wajibkan konfirmasi tren searah pada M15 yang lebih ketat. Terapkan *hard time-stop* maksimal 5 menit; jika posisi belum bergerak sesuai target dalam 5 menit, paksa sistem untuk menutup posisi guna menghindari kasus *rugi tahan lama*.
2. **Ketat Batas Cut Loss (Risk Management):** Turunkan toleransi `max_sl_harian` atau perkecil jarak *Stop Loss* berbasis ATR (misalnya memperketat `jarak_tambah_atr` di bawah 0.35) agar ukuran kerugian (`RUGI_BESAR`) tidak lebih besar daripada hasil *cut profit* (10%-15%).
3. **Optimasi Jeda & Rem Darurat:** Pertahankan dan perketat aturan `balance_drop_pause_pct` (jeda 1 jam saat saldo turun $\ge$ 10%). Tambahkan aturan pembatasan *max consecutive losses* (maksimal 3 kali rugi beruntun) untuk memaksa bot istirahat saat volatilitas XAUUSD sedang tidak stabil.