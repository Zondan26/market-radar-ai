# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-19 08:51:00 WIB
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
**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Total 123 trade dengan Win Rate 62.6% (77 Win, 46 Loss), namun menghasilkan net profit negatif sebesar **-$74.42 USD**.
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka **$5.48 USD**, dengan tingkat erosi yang sangat masif mencapai **1,458.03%** (-$79.9 USD dari puncak).
*   **Auto-Cut vs SL:** Sistem terlalu sering mencatat *Rugi Besar* (38 trade) akibat terseret *Stop Loss* (SL) yang nilainya jauh menggerus akumulasi kemenangan kecil. Meskipun ada fitur auto-cut profit (10-15%), ketidakstabilan sistem exit membuat profit lenyap dan berubah menjadi kerugian besar saat volatilitas XAUUSD melonjak.

**2. Evaluasi Durasi Tahan Trade**
*   **Ke TP:** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang cukup lama untuk tercapai.
*   **Ke SL:** Rata-rata durasi **9.38 menit**, menandakan posisi yang salah arah cenderung dibiarkan bertahan hampir 10 menit sebelum akhirnya terkena SL.
*   **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, menunjukkan mekanisme cut cepat aktif pada kondisi tertentu, namun belum efektif membendung kerugian dari trade yang berbalik arah.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sempat konsisten untung, namun performa merosot tajam pada blok #61-#70 (-$26.55) dan memburuk secara signifikan pada trade-trade akhir (#121-#123 dengan durasi bengkak hingga 24+ menit dan net PnL negatif).
*   **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar berada pada kategori `rugi_skor_tinggi_ge_75` (tercatat 37 kali) dan `rugi_tahan_lama_ge_10_menit` (10 kali). Ini mengindikasikan bahwa sistem sering masuk pada sinyal dengan skor tinggi yang terlihat meyakinkan di M5/M15, namun gagal mengantisipasi pembalikan tren (*fakeout*) sehingga posisi ditahan terlalu lama dan berujung rugi besar.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Filter Sinyal & Skor Minimum:** Naikkan `min_probabilitas` dari 63% menjadi minimal 70% atau 75% guna meredam tingginya frekuensi kesalahan pada `rugi_skor_tinggi_ge_75`.
2.  **Perpendek Batas Waktu Tahan (*Max Holding Time* / *Time-based Stop*):** Implementasikan aturan penutupan otomatis jika posisi dalam keadaan rugi melewati 5-7 menit, mengingat rata-rata durasi ke SL adalah 9.38 menit dan trade penahan lama selalu berujung kerugian besar.
3.  **Optimalkan Cut Profit & Trailing Stop:** Persempit rentang *cut profit* atau aktifkan *trailing stop* yang lebih agresif saat profit menyentuh kisaran $3 - $5 USD untuk mengamankan *peak profit* agar tidak mengalami erosi hingga >1,400%.