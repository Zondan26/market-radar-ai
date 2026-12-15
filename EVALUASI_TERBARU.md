# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-16 01:04:34 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas berdasarkan data evaluasi riset scalping otomatis XAUUSD & EURUSD:

**1. Evaluasi Profit vs Rugi**
*   **Performa:** Total 123 trade dengan Win Rate 62.6% (77 Win, 46 Loss), namun menghasilkan net profit negatif **-$74.42**. Hal ini menunjukkan *risk-to-reward ratio* yang timpang, di mana ukuran kerugian (*Rugi Besar* 38 trade) jauh menggerus akumulasi kemenangan kecil.
*   **Puncak Profit & Erosi:** Puncak profit tercatat di **$5.48**, namun mengalami erosi masif sebesar **1,458.03%** (-$79.9), memicu aktifnya rem tangan 30%.
*   **Auto-Cut vs SL:** Sinyal *auto-cut* (seperti `PROFIT_CUT_10_15_PCT` dan `ADX_HIGH`) efektif mengamankan profit cepat, namun ketika posisi berbalik arah, *Stop Loss (SL)* terseret terlalu dalam dengan nilai rugi yang signifikan (rata-rata di atas -$11 hingga -$14 per posisi kalah).

**2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)**
*   **Ke TP:** Rata-rata **13.19 menit**. Durasi ini relatif lama untuk gaya scalping M5, mengindikasikan posisi sering terombang-ambing sebelum mencapai target penuh.
*   **Ke SL:** Rata-rata **9.38 menit**. Durasi tahan rugi yang hampir 10 menit ini terlalu lama untuk ukuran scalping, membiarkan posisi minus berlarut-larut hingga mengenai batas SL maksimal.
*   **Auto-Cut Tanpa TP/SL:** Rata-rata sangat cepat, yakni **2.9 menit**. Ini menunjukkan mekanisme proteksi dini bekerja agresif untuk memotong posisi yang tidak stabil.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat dominan profit, namun mulai merosot tajam pada blok #61-#90 dan kembali memburuk di akhir (#121-#123 dengan net PnL negatif besar dan durasi membengkak hingga 24+ menit).
*   **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar berada pada kategori **rugi skor tinggi >= 75 (37x)** dan **rugi tahan lama >= 10 menit (10x)**. Sistem kerap masuk pada sinyal dengan skor tampak tinggi (80-100), namun gagal mengantisipasi pembalikan tren pasar (terutama pada instrumen volatil seperti XAUUSD).

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Batas Waktu Rugi (*Max Holding Time*):** Turunkan batas maksimal penahanan posisi rugi dari ~9 menit menjadi maksimal **3-5 menit**. Jika dalam waktu tersebut posisi tidak bergerak sesuai arah, wajib *cut loss* otomatis untuk menghindari kerugian besar (*Rugi Besar*).
2.  **Validasi Ulang Skor M5/M15 (Filter Volatilitas):** Mengingat dominasi rugi pada skor tinggi (>=75), naikkan ambang batas probabilitas minimum (`min_probabilitas`) dari 63% menjadi **70%-75%** dan optimalkan filter ATR untuk menghindari *fakeout* di timeframe M5/M15.
3.  **Perketat Rasio *Risk-to-Reward* pada Cut Profit:** Sesuaikan rentang *cut profit* dinamis atau percepat aktivasi *Smart Early TP* (misal menurunkan `min_rasio_early_tp` di bawah 0.5) agar profit kecil tidak berbalik menjadi kerugian akibat durasi *holding* yang terlalu panjang.