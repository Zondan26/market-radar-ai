# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-21 02:06:06 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) yang singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan **Net Profit negatif sebesar -$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami erosi yang luar biasa parah sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan bahwa keuntungan kecil yang terkumpul terhapus seketika oleh besarnya nominal kerugian saat posisi *loss*.
* **Perbandingan Auto-Cut vs SL:** Kategori *Rugi Besar* mendominasi dengan 38 kejadian (berbanding 8 *Rugi Kecil*). Mekanisme *Auto-Cut* (rata-rata durasi 2.9 menit) efektif memotong profit dengan cepat, namun sistem gagal membatasi kerugian secara dini, sehingga pasrah terseret hingga *Stop Loss* (SL) tersentuh dengan nominal minus yang besar.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**. Durasi ini menunjukkan posisi yang dibiarkan mencapai target normal memerlukan waktu lebih lama, meningkatkan risiko pembalikan arah pasar.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi tahan yang hampir 10 menit untuk posisi rugi mengindikasikan adanya gejala *holding losers* (menahan posisi rugi terlalu lama).
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**. Ini menunjukkan bahwa mekanisme pemotongan otomatis bekerja agresif pada durasi singkat, namun belum sepenuhnya selaras dengan besaran risiko finansial.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat tidak stabil. Blok awal hingga tengah sempat konsisten untung (misal: Entry #101-#110 profit $35.42), namun memburuk drastis pada blok-blok akhir seperti Entry #121-#123 yang mencatatkan rugi -$24.44 dengan durasi membengkak hingga 24+ menit.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor keyakinan tinggi (di atas 75), namun gagal mengantisipasi pergerakan volatil XAUUSD sehingga berujung pada penahanan posisi rugi yang terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Validasi Tren M15:** Naikkan ambang batas `min_probabilitas` dari 63% menjadi **70%-75%** dan pastikan `wajib_kompak_m15` benar-benar memfilter arah tren secara ketat untuk menekan frekuensi *Rugi Besar*.
2. **Implementasikan *Trailing Stop* / *Hard Time-Stop* Lebih Cepat:** Batasi maksimal durasi tahan posisi rugi. Jika dalam **5 menit** posisi belum bergerak sesuai arah (mengingat rata-rata *auto-cut* ideal di bawah 3 menit), paksa sistem untuk menutup posisi guna menghindari terseret ke *Stop Loss* yang dalam.
3. **Optimalkan Rasio Risiko-Imbal Hasil (Risk-Reward Ratio):** Sesuaikan parameter *Cut Profit* dan *Stop Loss* agar besar kerugian per transaksi tidak melampaui 1x sampa 1.5x dari rata-rata profit bersih *Auto-Cut*, guna menghentikan siklus erosi profit yang ekstrem.