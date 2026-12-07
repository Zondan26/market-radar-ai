# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-07 17:05:49 WIB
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
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka **62.6%** (77 win / 46 loss), total net profit masih mencatatkan kerugian sebesar **-$74.42**. Hal ini disebabkan oleh ketidakseimbangan ukuran risiko/imbalan, di mana jumlah `RUGI_BESAR` (38 trade) mendominasi dan menggerus akumulasi profit.
* **Puncak & Erosi Profit:** *Peak profit* tercatat di **$5.48**, namun mengalami erosi ekstrem sebesar **$79.9** atau setara dengan **1458.03%** dari puncak akibat lonjakan kerugian di trade-trade akhir.
* **Auto-Cut vs SL:** Fitur auto-cut/profit cut efektif mengamankan profit kecil secara cepat, namun ketika tren berbalik, sistem gagal memotong kerugian lebih awal sehingga terseret hingga terkena *Stop Loss* (`SL_HIT`) dengan nilai rugi yang jauh lebih besar daripada rata-rata profit yang dihasilkan.

### 2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)
* **Ke TP (Rata-rata 13.19 menit):** Durasi menuju *Take Profit* relatif ideal untuk scalping rentang M5-M15, memberikan waktu cukup bagi harga untuk mencapai target.
* **Ke SL (Rata-rata 9.38 menit):** Durasi terkena *Stop Loss* cenderung terlalu cepat untuk ukuran scalping, mengindikasikan bahwa penempatan jarak SL awal terlalu ketat terhadap volatilitas XAUUSD/EURUSD atau entry terlambat merespons pergerakan pasar.
* **Auto-Cut Tanpa TP/SL (Rata-rata 2.9 menit):** Durasi yang sangat singkat ini menunjukkan sistem bekerja agresif memangkas posisi demi mengamankan margin atau menghindari volatilitas ekstrem.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah (seperti Entry #31-#50) sempat mencetak profit konsisten, namun performa merosot tajam pada blok akhir (Entry #51 hingga #123), terutama pada blok penutup (Entry #121-#123) yang mencatat durasi tahan bengkak hingga 24+ menit dengan kerugian mendalam.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama didominasi oleh `rugi_skor_tinggi_ge_75` (tercatat 37 kali). Indikator memberi skor tinggi (sinyal valid), namun realisasi harga di pasar tetap berbalik arah menabrak SL, menunjukkan indikator penunjang kurang adaptif terhadap dinamika volatilitas tinggi XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Tambah Konfirmasi M15:** Naikkan batas `min_probabilitas` dari 63% menjadi minimal 70%-75% dan pastikan parameter `wajib_kompak_m15` benar-benar menyaring entry palsu guna menekan angka `rugi_skor_tinggi_ge_75`.
2. **Implementasikan Trailing Stop / Time-based Stop Loss:** Batasi durasi tahan maksimal posisi rugi. Jika dalam waktu < 10 menit posisi tidak bergerak sesuai arah (mengingat durasi rugi lama tercatat pada entry terakhir), sistem harus memaksa *cut loss* otomatis guna menghindari kerugian besar (`RUGI_BESAR`).
3. **Optimasi Rasio *Risk-to-Reward* (RRR):** Sesuaikan jarak *Stop Loss* dan *Take Profit* agar nilai rugi maksimal per trade tidak lebih besar dari potensi profit cut (10%-15%), sehingga *win rate* 62.6% dapat menghasilkan net profit yang positif.