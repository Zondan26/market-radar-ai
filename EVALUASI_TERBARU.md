# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-01 05:58:31 WIB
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

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* tergolong cukup baik di angka **62.6%** (77 WIN vs 46 LOSS), sistem mencatatkan net profit negatif **-$74.42**. Hal ini menunjukkan adanya masalah asimetri risiko di mana besarnya *loss* menggerus akumulasi *profit*.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%** dari puncaknya. Fitur *rem tangan 30%* aktif karena penurunan saldo melampaui batas aman.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) akibat terseret *Stop Loss* (SL) dengan nominal minus yang besar per trade (mencapai -$14.54). Sebaliknya, *auto-cut* pada profit (terutama kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 trade) sering memotong keuntungan terlalu dini sebelum mencapai TP maksimal, sehingga tidak mampu menutup kerugian besar dari SL.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP:** Rata-rata durasi ke Take Profit adalah **13.19 menit**, mencerminkan bahwa target profit optimal membutuhkan waktu lebih lama di pasar.
* **Ke SL:** Rata-rata durasi terkena Stop Loss adalah **9.38 menit**, menunjukkan bahwa posisi yang salah arah cenderung dibiarkan cukup lama hingga batas risiko maksimal tersentuh.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat singkat yaitu **2.9 menit**, yang menunjukkan agresivitas sistem dalam menutup posisi tidak stabil guna menghindari volatilitas ekstrem (terutama pada XAUUSD).

### 3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)
* **Performa Blok:** Performa sempat sangat stabil di blok awal hingga tengah (misal: Entry #101-#110 untung $35.42), namun mengalami degradasi parah pada blok-blok akhir (misal: Entry #61-#70 rugi -$26.55 dan Entry #121-#123 rugi -$24.44 dengan durasi tahan membengkak hingga 24+ menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada `rugi_skor_tinggi_ge_75` (tercatat 37 kejadian). Ini mengindikasikan bahwa *signal score* tinggi (skor 75-100) tidak menjamin akurasi, dan sistem kerap terjebak mempertahankan posisi rugi melebihi 10 menit (`rugi_tahan_lama_ge_10_menit` sebanyak 10 kejadian).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Batas Stop Loss (SL Max Cap):** Turunkan toleransi risiko per trade (pangkas besaran SL) untuk mencegah kerugian tunggal mencapai >$14 yang merusak akumulasi profit kecil.
2. **Optimasi Cut Profit & Trailing:** Perlebar rentang *cut profit* dari 10%-15% menjadi 15%-20% atau aktifkan *trailing stop* berbasis ATR agar *winner trade* memiliki ruang tumbuh lebih panjang untuk mengimbangi besarnya *loss*.
3. **Validasi Ulang Skor Sinyal M5+M15:** Karena dominasi `rugi_skor_tinggi_ge_75`, naikkan ambang batas probabilitas minimum (`min_probabilitas`) atau wajibkan konfirmasi tren tambahan pada M15 untuk menyaring sinyal palsu ber-skor tinggi.