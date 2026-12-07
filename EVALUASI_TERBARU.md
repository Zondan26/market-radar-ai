# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-08 06:55:18 WIB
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
*   **Performa Keseluruhan:** Win rate cukup baik di angka **62.6%** (77 WIN / 46 LOSS), namun net profit berakhir negatif **-$74.42**. Hal ini menunjukkan adanya masalah *asimetri risk-to-reward*, di mana besarnya nilai kerugian saat SL jauh menggerus akumulasi kemenangan kecil.
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi masif sebesar **-$79.9** atau setara dengan **1,458.03%**. 
*   **Auto-Cut vs SL:** Fitur auto-cut/basket profit cut efektif mengamankan profit kecil secara cepat. Namun, ketika pasar berbalik arah, *Stop Loss (SL)* sering kali tereksekusi pada nominal kerugian yang besar (kategori `RUGI_BESAR` mencapai 38 kejadian), yang gagal diimbangi oleh besarnya profit per trade.

### 2. Evaluasi Durasi Tahan
*   **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang sukses mencapai target memerlukan waktu konfirmasi tren yang moderat.
*   **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menunjukkan posisi rugi cenderung dibiarkan cukup lama sebelum akhirnya mengenai batas risiko.
*   **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, membuktikan mekanisme cut otomatis bekerja agresif untuk memangkas posisi di awal demi menghindari volatilitas liar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat mencetak hasil positif (contoh: Entry #101-#110 net profit +$35.42), namun performa merosot tajam pada blok-blok akhir akibat rentetan SL besar (contoh: Entry #121-#123 mencatat net -$24.44 dengan durasi tahan membengkak hingga >35 menit).
*   **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem kerap masuk pada sinyal dengan skor teknikal tinggi (>75) namun tetap berujung rugi besar karena durasi holding yang terlalu lama saat arah market berbalik.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Batas Waktu Hold (Time-based Stop Loss):** Tambahkan aturan *强制 cut* (forced cut) maksimal pada durasi 5-7 menit jika posisi belum menyentuh TP untuk memangkas kasus `rugi_tahan_lama_ge_10_menit`.
2.  **Perbesar Min Probabilitas (`min_probabilitas`):** Naikkan ambang batas syarat entry dari 63% menjadi minimal **70% - 75%** guna meredam frekuensi `rugi_skor_tinggi` dan menyaring kualitas sinyal XAUUSD/EURUSD yang lebih valid.
3.  **Sesuaikan Jarak ATR & Rasio Risiko (`jarak_tambah_atr` & `cut_profit_min_pct`):** Turunkan jarak tambah ATR dari 0.35 ke rentang 0.20-0.25 untuk entry yang lebih presisi, serta sesuaikan *Risk-to-Reward Ratio* agar besaran SL tidak lebih besar daripada target *cut profit* 10%-15%.