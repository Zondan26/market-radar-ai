# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-17 20:54:32 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas dari data evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka **62.6%** (77 win / 46 loss), total net PnL berakhir negatif **-$74.42**. Ini menunjukkan masalah asimetri risiko-imbal hasil (*risk-reward ratio* yang buruk).
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat kecil di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau **1458.03%** dari puncak. 
* **Auto-Cut vs SL:** Mekanisme auto-cut profit (10%-15%) gagal mengamankan akumulasi karena tertelan oleh ukuran *loss* per transaksi yang jauh lebih besar. Dominasi kategori `RUGI_BESAR` (38 kejadian) membuktikan bahwa *Stop Loss* (SL) tunggal memberikan hantaman yang merusak saldo dibandingkan profit tipis dari auto-cut.

### 2. Evaluasi Durasi Tahan
* **Ke TP (13.19 menit):** Durasi rata-rata menuju *Take Profit* relatif wajar untuk timeframe M5+M15, tetapi jumlahnya kalah efisien dibanding kecepatan pasar berbalik arah.
* **Ke SL (9.38 menit):** Durasi tahan rugi tergolong terlalu lama untuk gaya *scalping*, membiarkan market menggerus margin sebelum akhirnya terkena SL besar.
* **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi tercepat ini menunjukkan efektivitas sistem keluar cepat saat kondisi tidak stabil, namun belum mampu menutupi kerugian dari posisi yang terlanjur minus besar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Dinamika Blok:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #101-#110 untung $35.42), namun performa anjlok drastis pada blok akhir (#121-#123 dengan net -$24.44 dan durasi membengkak hingga 24+ menit).
* **Pola Kesalahan:** Memori kesalahan mendeteksi dominasi `rugi_skor_tinggi_ge_75` (37x). Ironisnya, posisi dengan skor sinyal tinggi (skor 80–100) justru kerap berujung pada kerugian besar (`RUGI_BESAR`), mengindikasikan indikator penjenjang skor rentan terhadap *fake breakout* atau jebakan tren di XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Risk-Reward Ratio (Persempit SL):** Karena rata-rata `RUGI_BESAR` merusak akumulasi profit, potong jarak *Stop Loss* atau terapkan *Trailing Stop* berbasis ATR yang lebih agresif (turunkan jarak ATR dari 0.35 ke rentang 0.20-0.25) guna membatasi kerugian per transaksi agar tidak lebih besar dari potensi auto-cut profit.
2. **Revisi Validasi Skor Tinggi:** Lakukan filtrasi ulang pada indikator M5+M15. Jangan hanya mengandalkan skor $\ge 75$ jika sering memicu *false signal*. Tambahkan konfirmasi volume atau filter spread ketat khusus instrumen XAUUSD untuk memangkas entri di zona bahaya.
3. **Pangkas Batas Maksimal Durasi Tahan (*Time-based Stop*):** Mengingat tren rugi sering terjadi pada durasi $>10$ menit (terlihat pada blok akhir hingga 35 menit), tambahkan aturan *Auto-Close* paksa jika posisi tidak bergerak ke arah profit dalam waktu maksimal 7-8 menit.