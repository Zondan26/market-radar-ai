# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-24 21:32:29 WIB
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
Berikut adalah evaluasi singkat, padat, dan tuntas dari sistem scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Net profit tercatat negatif `-US$74.42` dari 123 trade meskipun *win rate* secara umum cukup baik di angka 62.6% (77 win, 46 loss). Dominasi `RUGI_BESAR` (38 trade) menggerus hasil dari `UNTUNG_BESAR` (28 trade).
* **Puncak & Erosi Profit:** *Peak profit* tercatat sangat rendah di `US$5.48`, namun mengalami erosi masif sebesar `1,458.03%` (`US$79.9`). Rem tangan 30% aktif akibat penurunan saldo yang tajam.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* (tercatat via kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 kali) efektif mengamankan profit kecil secara cepat. Namun, ketika posisi berbalik arah, *Stop Loss* (SL) gagal membatasi risiko secara efektif, berujung pada kerugian nominal yang jauh lebih besar daripada rata-rata profit yang berhasil dikumpulkan.

### 2. Evaluasi Durasi Tahan
* **Ke Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu `2.9 menit`, menunjukkan respons sistem yang agresif mengunci profit/mencegah kerugian dini.
* **Ke SL:** Rata-rata durasi `9.38 menit`, menunjukkan posisi rugi dibiarkan terlalu lama (*floating loss* membesar) sebelum akhirnya tersambar SL yang lebar.
* **Ke TP:** Rata-rata durasi paling lama yaitu `13.19 menit`, mengindikasikan target profit penuh (`TP_HIT`) sulit tercapai secara organik di tengah volatilitas XAUUSD/EURUSD yang cepat berubah.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal (#31-#50) sangat produktif, namun performa merosot drastis mulai blok #51 hingga #123 (banyak blok berstatus `RUGI`, ditutup dengan blok terakhir #121-#123 senilai `-US$24.44`).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Sistem kerap masuk posisi dengan skor validasi tinggi (skor 75–100) namun gagal beradaptasi saat tren berbalik di timeframe M5/M15.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Jarak Stop Loss (SL):** Pangkas batas maksimal durasi tahan rugi dengan memperketat jarak SL atau menurunkan ambang batas *trailing stop* agar kerugian per transaksi tidak mendominasi profit (*risk-to-reward ratio* diperbaiki).
2. **Ketat pada *Smart Early TP* / *Cut Profit*:** Pertahankan atau perketat rentang *cut profit* (`10%-10%`) karena sebagian besar profit optimal dicapai secara artifisial oleh fitur cut, bukan menunggu `TP_HIT` yang durasinya terlalu panjang.
3. **Naikkan Filter Probabilitas M15:** Ubah `min_probabilitas` dari 63% menjadi minimal 70%-75% dan wajibkan konfirmasi tren searah yang lebih ketat pada M15 guna menekan angka `rugi_skor_tinggi_ge_75`.