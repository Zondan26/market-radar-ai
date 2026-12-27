# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-28 01:39:15 WIB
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
* **Kinerja Keseluruhan:** Walaupun tingkat kemenangan (*win rate*) tergolong moderat di **62.6%** (77 win / 46 loss), net PnL masih bernilai negatif **-$74.42**. Hal ini disebabkan oleh asimetri risiko di mana ukuran kerugian (*loss*) jauh lebih besar daripada keuntungan (*win*).
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%** dari puncak akibat akumulasi posisi rugi besar.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* (terutama melalui fungsi `PROFIT_CUT_10_15_PCT` dan fitur proteksi lainnya) berhasil mengamankan profit parsial (kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 kali). Namun, ketika sistem gagal melakukan cut lebih awal, *Stop Loss* (`SL_HIT`) memicu kerugian nominal yang besar (mendominasi kategori `RUGI_BESAR` sebanyak 38 kali), menghapus seluruh akumulasi profit sebelumnya.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**. Durasi ini relatif wajar untuk kerangka waktu M5+M15, menunjukkan sistem butuh waktu konfirmasi tren yang cukup sebelum mencapai target.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi yang cepat ini mengindikasikan bahwa volatilitas XAUUSD sering bergerak melawan posisi dengan agresif sebelum sempat masuk zona aman.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat, yakni **2.9 menit**. Durasi singkat ini menunjukkan efektivitas fitur pemotongan dini saat pasar mulai menunjukkan ketidakstabilan atau sentimen berbalik arah.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal hingga tengah (seperti Entry #31-#50) sempat mencetak profit konsisten, namun mengalami degradasi performa parah pada blok-blok akhir (misalnya Entry #121-#123 dengan net PnL -$24.44 dan durasi membengkak hingga 24.14 menit). 
* **Pola Kesalahan:** Berdasarkan *error_memory*, masalah utama adalah **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Indikator skor tinggi (M5/M15 di atas 75) terbukti masih rentan terhadap false breakout pada instrumen XAUUSD, dan posisi yang ditahan lebih dari 10 menit berisiko tinggi terkena *SL_HIT*.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Konfirmasi M15:** Naikkan syarat minimum probabilitas dari 63% menjadi minimal **72%-75%** dan pastikan validasi arah tren di M15 lebih ketat untuk mengurangi frekuensi sinyal palsu ber-skor tinggi (`rugi_skor_tinggi_ge_75`).
2. **Pangkas Maksimal Durasi Tahan (*Time-based Stop*):** Implementasikan aturan batas waktu paksa tutup posisi (*time stop*) maksimal di **7-8 menit** jika posisi belum mencapai TP. Hal ini untuk memutus rantai kerugian besar akibat posisi yang dibiarkan menggantung hingga >10 menit.
3. **Optimasi Jarak SL & Rasio Risk-Reward:** Karena rata-rata durasi ke SL sangat cepat (<10 menit) dengan nominal kerugian yang dalam, perkecil jarak *Stop Loss* (pindahkan *hard SL* lebih ketat) atau sesuaikan *multiplier* ATR (turunkan dari 0.35) guna melindungi saldo dari erosi drastis saat volatilitas XAUUSD melonjak.