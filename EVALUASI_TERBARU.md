# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-20 15:53:32 WIB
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
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong baik di angka **62.6%** (77 WIN dari 123 trade), sistem mencatatkan net profit negatif sebesar **$-74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat tipis di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan sistem gagal mengamankan profit kecil dan membiarkan penarikan (drawdown) menggerus margin secara ekstrem.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* tanpa TP/SL mendominasi efisiensi waktu keluar (rata-rata 2.9 menit), namun ketika posisi terseret ke *Stop Loss* (SL), besar kerugian (*Rugi Besar* = 38 trade) jauh lebih mendominasi dibandingkan akumulasi profit, mencerminkan *risk-to-reward ratio* yang tidak sehat.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target TP konvensional membutuhkan waktu lebih lama dan rentan terseret volatilitas balik.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menunjukkan posisi yang salah arah cenderung dibiarkan terlalu lama sebelum akhirnya menyentuh batas risiko maksimal.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**. Durasi singkat ini ideal untuk scalping, namun belum diimbangi dengan proteksi profit yang konsisten.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja per 10 entry sangat tidak stabil. Blok awal (#31-#50) sempat mencetak profit konsisten ($18.58 & $16.02), tetapi mengalami degradasi parah pada blok tengah hingga akhir, terutama pada blok #61-#70 ($-26.55) dan entry penutup #121-#123 ($-24.44 dengan durasi membengkak hingga 35 menit).
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan terbanyak terkonsentrasi pada kategori **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_rugi_tahan_lama_ge_10_menit` (10x)**. Ini mengindikasikan bahwa skor sinyal tinggi (skor ≥75) tidak menjamin validitas arah tren di timeframe M5/M15, dan sistem sering melanggar prinsip dasar scalping cepat dengan menahan posisi terlalu lama (>10 menit).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Turunkan Batas Maksimal Hold:** Naikkan `min_probabilitas` dari 63% menjadi **70%-75%** guna menyaring *false signal* pada skor tinggi, serta tambahkan aturan *hard-cut time* otomatis maksimal 5 menit untuk mencegah posisi "nyangkut" lebih dari 10 menit.
2. **Optimasi Jarak ATR dan Rasio Risk-to-Reward:** Perketat `jarak_tambah_atr` dan percepat aktivasi *Smart Early TP* (`min_rasio_early_tp` diturunkan ke 0.3 atau 0.4) agar sistem lebih agresif mengunci profit kecil sebelum mengalami erosi masif.
3. **Perketat Jeda Penurunan Saldo:** Turunkan ambang batas `balance_drop_pause_pct` dari 10% menjadi **5%** dengan durasi jeda (*pause*) lebih lama, guna memutus siklus *loss streak* secara dini ketika kondisi market XAUUSD/EURUSD sedang berisiko tinggi.