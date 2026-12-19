# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-20 06:39:20 WIB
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
**Analisis Evaluasi Riset Scalping Otomatis (XAUUSD & EURUSD)**

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Meskipun *win rate* cukup tinggi di angka 62.6% (77 WIN dari 123 trade), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominannya kategori `RUGI_BESAR` (38 trade) yang menggerus hasil dari `UNTUNG_BESAR` (28 trade) dan `UNTUNG_KECIL` (25 trade).
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%** akibat akumulasi loss di sesi akhir, sehingga memicu rem tangan 30% (`rem_tangan_30pct_aktif: true`).
*   **Auto-Cut vs SL:** Mekanisme *auto-cut* efektif mengamankan profit kecil secara cepat, namun perbandingan *risk-to-reward* rusak karena besarnya nominal *Stop Loss* (SL Hit) jauh melampaui rata-rata profit bersih per trade, menyebabkan kerugian mendalam saat tren berbalik.

**2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)**
*   **Ke TP (13.19 menit):** Durasi rata-rata menuju Take Profit cukup ideal untuk kerangka waktu M5+M15, mencerminkan kemampuan menangkap momentum jangka pendek.
*   **Ke SL (9.38 menit):** Durasi bertahan saat terkena *Stop Loss* terlalu lama (mendekati 10 menit), menunjukkan indikasi *holding losers* atau kurang responsifnya sistem dalam memotong kerugian lebih dini.
*   **Auto-Cut Tanpa TP/SL (2.9 menit):** Sangat efisien dan sesuai dengan karakter scalping cepat, menjaga eksposur risiko tetap minimum pada kondisi pasar tertentu.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat stabil di zona hijau (misal: Entry #31-#50 dan #101-#110), namun mengalami degradasi parah pada blok akhir (Entry #51 hingga #123), terutama pada blok penutup (Entry #121-#123) yang mencatatkan durasi ekstrem hingga 24+ menit dan *net PnL* sangat negatif.
*   **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** di mana entry dengan skor probabilitas tinggi (>75) tetap berujung rugi, serta **`rugi_tahan_lama_ge_10_menit` (10 kejadian)** yang memperbesar besar kerugian per posisi.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Time-Based Stop Loss:** Batasi durasi *holding time* maksimal 5-7 menit untuk semua posisi. Jika posisi belum mencapai TP dalam waktu tersebut, wajibkan sistem melakukan *forced close* guna mencegah masuk ke kategori `rugi_tahan_lama_ge_10_menit`.
2.  **Koreksi Risk-to-Reward Ratio (RRR):** Turunkan jarak *Stop Loss* atau perketat filter *min_probabilitas* (naikkan dari 63% menjadi >70%) untuk menyaring sinyal palsu pada skor tinggi (`rugi_skor_tinggi_ge_75`), serta sesuaikan *cut_profit_min_pct* agar pengamanan profit lebih agresif sebelum terjadi erosi.