# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-19 05:56:43 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis yang ringkas, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup tinggi di angka **62.6%** (77 Win / 46 Loss), net profit keseluruhan masih membukukan kerugian sebesar **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun terjadi erosi yang sangat masif sebesar **$79.9** atau setara dengan **1458.03%** dari puncak. Rem tangan 30% aktif menandakan volatilitas merusak akumulasi profit.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (sebagian besar akibat terkena `SL_HIT` dengan nominal minus yang besar, misal -$14.54), jauh mengalahkan jumlah `RUGI_KECIL` (8 kejadian). Sebaliknya, sistem mencatat 24 `CUT_UNTUNG_TIDAK_STABIL`, menunjukkan mekanisme cut profit belum efektif meredam besarnya nominal *stop loss*.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
* **Ke TP:** Rata-rata durasi tercatat **13.19 menit**, menunjukkan target profit cukup realistis untuk rentang waktu scalping M5+M15.
* **Ke SL:** Rata-rata durasi **9.38 menit**, menandakan posisi yang salah arah cenderung cepat tereksekusi oleh Stop Loss, meski pada beberapa trade akhir durasi tahan sempat membengkak hingga >35 menit (`RUGI_BESAR`).
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, menunjukkan sistem cukup responsif memotong posisi di luar skenario utama.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Kinerja Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal Entry #31-#50 net positif), namun mengalami degradasi parah pada blok-blok akhir, khususnya Entry #121-#123 yang mencetak kerugian besar dalam durasi panjang.
* **Pola Kesalahan:** Memori kesalahan mendeteksi dominasi **`rugi_skor_tinggi_ge_75` (37 kejadian)**. Ironisnya, mayoritas trade rugi besar justru terjadi saat skor M5 dan M15 tinggi (skor 80-100), mengindikasikan bahwa indikator penskoran saat ini terjebak dalam *false breakout* atau sinyal palsu di instrumen XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Konfirmasi Tren M15:** Naikkan `min_probabilitas` dari 63% menjadi minimal **70%-75%** dan pastikan validasi `wajib_kompak_m15` lebih ketat untuk menghindari jebakan skor tinggi palsu (`rugi_skor_tinggi_ge_75`).
2. **Pangkas Batas Maksimum Durasi & SL (*Time-based Stop*):** Batasi maksimal holding time (misal cut otomatis jika posisi tidak bergerak dalam 10-15 menit) guna mencegah pembengkakan rugi seperti pada trade akhir (#122 dan #123 yang mencapai 35+ menit).
3. **Optimalkan Rasio Risk-to-Reward (R:R):** Sesuaikan jarak Stop Loss agar lebih ketat atau seimbang dengan target `cut_profit_min_pct` (10%-15%), mengingat saat ini satu kali `SL_HIT` berukuran besar mampu melahap 2-3 kali lipat hasil dari `CUT_UNTUNG_TIDAK_STABIL`.