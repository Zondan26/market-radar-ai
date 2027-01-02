# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-02 14:36:56 WIB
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

**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominannya kategori `RUGI_BESAR` (38 trade) yang menggerus hasil dari 28 `UNTUNG_BESAR` dan 25 `UNTUNG_KECIL`.
*   **Puncak & Erosi Profit:** *Peak profit* tercatat sebesar **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan kegagalan sistem dalam mengamankan profit mengapung, di mana lonjakan profit seketika berbalik arah menjadi kerugian mendalam akibat *Stop Loss* (SL) yang terlalu lebar dibandingkan target profit.
*   **Auto-Cut vs SL:** Fitur auto-cut/profit cut (10%-15%) efektif mengamankan profit kecil secara instan (tercatat 24 trade `CUT_UNTUNG_TIDAK_STABIL`), namun ketika pasar berbalik, mekanisme SL gagal membatasi risiko secara memadai, menghasilkan kerugian nominal yang jauh lebih besar daripada rata-rata kemenangan.

**2. Evaluasi Durasi Tahan**
*   **Ke TP (13.19 menit):** Durasi rata-rata menuju *Take Profit* relatif lama untuk gaya scalping, mencerminkan posisi sering terseret fluktuasi sebelum akhirnya menyentuh target.
*   **Ke SL (9.38 menit):** Durasi menuju *Stop Loss* cukup cepat (~9.3 menit), tetapi pada trade akhir (seperti entry #122 & #123), durasi membengkak hingga >35 menit sebelum terkena SL, menunjukkan indikasi *holding losers* (menahan posisi rugi terlalu lama).
*   **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi yang sangat singkat ini menunjukkan efektivitas pemotongan cepat pada kondisi pasar yang tidak stabil atau saat pemicu *early TP* aktif.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat dominan profit, namun mengalami tren penurunan tajam dan konsisten merugi dari blok #51 hingga #123 (kecuali sedikit pemulihan di #91-#100 dan #101-#110). Blok terakhir (#121-#123) sangat buruk dengan net PnL -$24.44 dan durasi bengkak.
*   **Pola Kesalahan (*Error Memory*):** Dominasi kesalahan terbesar adalah `rugi_skor_tinggi_ge_75` (tercatat 37x) dan `rugi_tahan_lama_ge_10_menit` (10x). Artinya, sistem sering masuk pada skor probabilitas tinggi yang terlihat valid secara teknikal, namun berbalik arah secara agresif (terutama pada instrumen XAUUSD) tanpa proteksi *trailing stop* yang ketat.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Manajemen Risiko (Rasio Risk/Reward):** Turunkan batas maksimal *Stop Loss* atau terapkan *Trailing Stop* berbasis ATR yang lebih agresif (misal: aktif saat profit mencapai 50% dari target) untuk mencegah erosi profit 1458% dan menekan kategori `RUGI_BESAR`.
2.  **Batasi Waktu Tahan Maksimal (*Max Holding Time*):** Tambahkan parameter batas waktu keras (*hard time-stop*) maksimal 5-7 menit untuk scalping M5+M15. Jika posisi belum mencapai TP dalam durasi tersebut, wajibkan sistem melakukan *auto-cut* untuk menghindari bengkaknya durasi >30 menit seperti pada entry akhir.
3.  **Evaluasi Filter Sinyal XAUUSD:** Karena mayoritas kerugian besar terjadi pada instrumen emas dengan skor tinggi (skor >=75), naikkan ambang batas minimum probabilitas (*min_probabilitas*) khusus untuk XAUUSD atau perketat validasi tren multi-timeframe (M5 + M15 wajib searah mutlak).