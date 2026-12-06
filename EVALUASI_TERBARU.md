# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-07 02:25:52 WIB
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
*   **Performa Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 win dari 123 trade), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. 
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat tipis di **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan keuntungan kecil yang terkumpul habis tersapu oleh *drawdown* yang dalam.
*   **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (dibanding `RUGI_KECIL` yang hanya 8), menunjukkan bahwa mekanisme *Stop Loss* (SL) kerap menelan kerugian nominal yang jauh lebih besar daripada hasil *Auto-Cut* profit.

**2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)**
*   **Ke TP (13.19 menit) & Ke SL (9.38 menit):** Durasi menuju SL relatif cepat, mengindikasikan volatilitas XAUUSD sering kali menembus batas toleransi sebelum target tercapai.
*   **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi yang sangat singkat ini menunjukkan sistem bekerja cukup agresif memangkas posisi dalam hitungan menit, namun belum efektif membendung kerugian besar dari *trailing/holding* yang kebablasan.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan (Error Memory)**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) dan beberapa blok tengah sempat stabil mendulang profit (misal #101-#110 profit $35.42), namun hancur lebur di blok akhir seperti #61-#70 (-$26.55) dan #121-#123 (-$24.44).
*   **Pola Kesalahan:** Berdasarkan `error_memory`, masalah terbesar adalah `rugi_skor_tinggi_ge_75` sebanyak 37 kali. Ini membuktikan bahwa skor sinyal tinggi (di atas 75) tidak menjamin keamanan posisi, serta adanya kecenderungan menahan posisi rugi $\ge$ 10 menit.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Filter Skor M5/M15 & Pangkas SL:** Naikkan ambang batas minimal probabilitas (*min_probabilitas*) dari 63% ke 70-75% untuk menghindari jebakan "skor tinggi palsu", serta perpendek jarak *Stop Loss* (ATR) guna menekan frekuensi `RUGI_BESAR`.
2.  **Optimalkan Mekanisme Cut Profit:** Turunkan rentang *cut profit* (misal ke 5-8%) agar profit tidak sempat terkikis habis (mencegah erosi 1458%), mengingat sistem sering gagal mempertahankan puncak profit $5.48.
3.  **Terapkan Time-Based Stop:** Batasi maksimal durasi tahan posisi (*max holding time*) maksimal 5 menit untuk skema scalping M5, guna mencegah posisi minus berlarut-larut hingga >10-35 menit yang berujung pada *SL Hit* besar.