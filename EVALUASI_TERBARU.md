# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-19 14:14:24 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 WIN dari 123 trade), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. Ini terjadi karena dominasi kategori `RUGI_BESAR` (38 trade) yang ukurannya jauh menggerus profit dari `UNTUNG_BESAR` (28 trade) dan `UNTUNG_KECIL` (25 trade).
* **Puncak & Erosi Profit:** *Peak profit* tercatat sangat rendah di **$5.48**, dengan tingkat erosi dari puncak mencapai **1,458.03%** ($79.9). Angka ini menunjukkan bahwa sistem gagal mengamankan profit kumulatif sebelum akhirnya tersapu oleh kerugian besar.
* **Auto-Cut vs SL:** Fitur auto-cut/basket profit efektif mengamankan profit kecil secara cepat (rata-rata 2.9 menit), namun ketika tren berbalik, *Stop Loss* (SL) gagal membatasi risiko secara optimal, menghasilkan kerugian besar per posisi yang tidak sebanding dengan target profit harian.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata **13.19 menit**, menunjukkan bahwa TP murni membutuhkan waktu lebih lama dan rentan terhadap volatilitas balik XAUUSD/EURUSD.
* **Ke SL (Stop Loss):** Rata-rata **9.38 menit**. Durasi ini menunjukkan posisi rugi cenderung ditahan terlalu lama dalam harapan harga berbalik arah (*hope trading*), alih-alih keluar lebih cepat.
* **Auto-Cut Tanpa TP/SL:** Rata-rata **2.9 menit**. Durasi yang sangat singkat ini membuktikan mekanisme cut otomatis sangat responsif dalam memotong posisi sebelum terekspos risiko lebih dalam.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat stabil di zona untung (misal: Entry #101-#110 profit $35.42), namun memburuk drastis pada blok akhir (#121-#123) dengan *net PnL* -$24.44 akibat durasi tahan yang membengkak hingga 24+ menit.
* **Pola Kesalahan:** Dominasi terbesar tercatat pada `rugi_skor_tinggi_ge_75` (37x) dan `rugi_tahan_lama_ge_10_menit` (10x). Ini mengindikasikan bahwa skor sinyal tinggi (M5+M15) saat ini **belum akurat** menyaring arah tren XAUUSD, sehingga entry dengan skor tinggi tetap berujung pada kerugian besar saat durasi penahanan melewati 10 menit.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Wajib Kompak M15:** Naikkan `min_probabilitas` dari 63% menjadi **70%-75%** dan pastikan validasi arah M15 lebih ketat untuk meredam error pada kategori skor tinggi.
2. **Implementasikan *Time-Based Stop* (Max Holding Time):** Batasi maksimal durasi floating posisi (misal: *hard close* otomatis pada menit ke-8 jika tidak menyentuh TP) untuk memutus pola `rugi_tahan_lama` >10 menit yang menjadi sumber utama kerugian besar.
3. **Optimalkan Jarak ATR & Rasio *Risk-to-Reward*:** Perlebar `jarak_tambah_atr` atau perketat *Trailing Stop* berbasis volatilitas agar posisi *loss* terpangkas lebih dini sebelum mencapai batas *Stop Loss* terjauh.