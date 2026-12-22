# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-22 07:53:54 WIB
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
Berikut analisis singkat, padat, dan tuntas berdasarkan data evaluasi sistem *scalping* otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *Win Rate* tergolong baik di angka **62.6%** (77 Win dari 123 Trade), net PnL masih bernilai negatif **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini mengindikasikan bahwa profit kecil yang terkumpul habis tergerus oleh *drawdown* yang dalam.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* profit belum efektif melindungi akumulasi saldo karena jumlah `RUGI_BESAR` (38 trade) mendominasi kerugian dibandingkan `RUGI_KECIL` (8 trade), menunjukkan bahwa saat posisi salah arah, sistem membiarkannya mengenai *Stop Loss* (SL) yang besar alih-alih dipangkas lebih awal.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke Auto-Cut (Tanpa TP/SL):** Rata-rata **2.9 menit** (paling cepat dan ideal untuk scalping).
* **Ke SL:** Rata-rata **9.38 menit** (cukup cepat, namun pada beberapa trade akhir melonjak hingga >35 menit seperti pada Entry #122 dan #123 yang berujung kerugian besar).
* **Ke TP:** Rata-rata **13.19 menit** (durasi paling lama, menunjukkan target TP terlalu ambisius untuk karakteristik volatilitas M5+M15 saat ini).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat tidak konsisten. Blok awal sempat dominan untung (misal: Entry #101-#110 net +$35.42), namun memburuk drastis pada blok akhir (#111-#123) akibat rentetan *SL hit* beruntun.
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem sering masuk posisi dengan skor validasi tinggi (75+) namun tetap berbalik arah dan dibiarkan terlalu lama di zona merah.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Trailing / Auto-Cut Rugi (*Stop Loss* Dinamis):** Aktifkan pemangkasan rugi otomatis (*cut loss*) sebelum menyentuh batas SL penuh apabila durasi floating minus melewati 5 menit, guna memotong dominasi `RUGI_BESAR`.
2. **Optimasi Target TP dan Durasi:** Turunkan ekspektasi waktu TP dengan memperketat rasio *Smart Early TP* (misal menaikkan `min_rasio_early_tp` atau mempersempit target *pip*) agar durasi tahan ke TP tidak melebihi 10 menit.
3. **Evaluasi Ulang Ambang Skor (Score M5/M15):** Karena kategori `rugi_skor_tinggi_ge_75` mendominasi, naikkan standar minimum probabilitas/skor dari 63% menjadi minimal 70-75% untuk menyaring sinyal palsu pada instrumen XAUUSD.