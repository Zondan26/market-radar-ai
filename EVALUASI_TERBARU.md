# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-20 00:46:08 WIB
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

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup tinggi di angka 62.6% (77 win dari 123 trade), performa bersih secara finansial mengalami kerugian sebesar **-$74.42**.
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat pada $5.48, namun mengalami erosi yang sangat masif sebesar **1,458.03%** (-$79.9), yang memicu aktifnya fitur pengaman "rem tangan 30%".
*   **Auto-Cut vs SL:** Mekanisme *auto-cut* profit (10-15%) berhasil mengamankan banyak posisi kecil hingga menengah, namun dominasi kerugian besar (*RUGI_BESAR* sebanyak 38 trade) yang terkena *Stop Loss* (SL) menggerus seluruh akumulasi keuntungan. Besarnya nominal SL jauh mendominasi dibandingkan rata-rata profit per trade.

**2. Evaluasi Durasi Tahan**
*   **Ke TP:** Rata-rata durasi posisi menuju *Take Profit* adalah **13.19 menit**, menunjukkan posisi yang membutuhkan waktu sedikit lebih lama untuk matang.
*   **Ke SL:** Rata-rata durasi posisi sebelum kena *Stop Loss* adalah **9.38 menit**. Durasi ini mengindikasikan bahwa posisi yang salah arah cenderung dibiarkan terlalu lama sebelum terpotong oleh sistem proteksi.
*   **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat di angka **2.9 menit**, membuktikan bahwa sistem *auto-cut* bekerja cukup responsif dalam memangkas posisi yang tidak stabil.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok 10 Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat mencatatkan hasil positif (misal: Entry #31-#50), namun mengalami degradasi parah pada blok-blok selanjutnya (terutama Entry #61-#70 dan #121-#123) di mana rentetan *loss* mendominasi dan menghasilkan *drawdown* yang dalam.
*   **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar adalah kategori `rugi_skor_tinggi_ge_75` (tercatat 37 kali) dan `rugi_tahan_lama_ge_10_menit` (10 kali). Ini menunjukkan kelemahan di mana sinyal dengan skor tinggi (di atas 75) masih rentan berbalik arah, dan posisi rugi yang ditahan lebih dari 10 menit berujung pada kerugian maksimal (SL).

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat & Percepat Cut Loss (Time-based & Price-based SL):** Turunkan batas maksimal durasi tahan rugi dari 10 menit menjadi maksimal 5 menit untuk mencegah kerugian besar (*RUGI_BESAR*). Jika posisi tidak kunjung bergerak sesuai arah dalam waktu singkat, lakukan *force cut*.
2.  **Validasi Ulang Skor Tinggi (>75):** Karena kategori `rugi_skor_tinggi_ge_75` mendominasi kesalahan, tingkatkan syarat konfirmasi (misalnya memperketat filter M15 atau menaikkan `min_probabilitas` dari 63 ke 68-70) untuk menyaring sinyal palsu pada instrumen XAUUSD.
3.  **Optimasi Jarak ATR & Rasio Risiko:** Lebarkan sedikit jarak *Stop Loss* berbasis ATR atau perketat *Trailing Stop* lebih awal saat profit mulai terbentuk agar erosi profit tidak mencapai >1000% dari *peak profit*.