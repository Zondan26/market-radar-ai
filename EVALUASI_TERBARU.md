# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-09 13:00:03 WIB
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
Meskipun *win rate* secara keseluruhan tergolong moderat (62,6% dari 123 *trade*), performa bersih membukukan kerugian sebesar -$74,42. Puncak profit (*peak profit*) tercatat sangat rendah di angka $5,48, namun mengalami erosi masif sebesar -$79,9 atau setara dengan 1458,03%. Hal ini mengindikasikan bahwa ketika sistem mendulang untung, sistem melakukan *cut* terlalu dini, sementara saat posisi berbalik arah, kerugian dibiarkan melebar hingga menembus *Stop Loss* (SL) besar, membuat rasio *risk-to-reward* sangat timpang.

**2. Evaluasi Durasi Tahan**
* Rata-rata durasi ke TP: 13,19 menit.
* Rata-rata durasi ke SL: 9,38 menit.
* Rata-rata durasi *auto-cut* (tanpa TP/SL): 2,9 menit.
Durasi *auto-cut* yang sangat cepat (2,9 menit) menunjukkan algoritma pengamanan bekerja responsif pada fase awal. Namun, durasi ke SL yang relatif cepat dengan nominal kerugian besar (misal entry #122 dan #123 mencapai >35 menit dengan loss -$14) menunjukkan adanya gejala *holding losers* atau kegagalan proteksi volatilitas mendadak pada instrumen XAUUSD.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal (#31-#50) sempat sangat produktif, namun memburuk drastis pada blok #61-#70 (-$26,55) dan memuncak pada kehancuran di blok akhir #121-#123 (-$24,44 dari 3 trade saja).
* **Pola Kesalahan (*error_memory*):** Dominasi kesalahan terbesar adalah `rugi_skor_tinggi_ge_75` (tercatat 37 kali) dan `rugi_tahan_lama_ge_10_menit` (10 kali). Ironisnya, posisi dengan skor teknikal tinggi (skor 80-100) justru berujung pada kerugian besar (`RUGI_BESAR` mencapai 38 kali), membuktikan bahwa indikator arah belum mampu menyaring volatilitas balik XAUUSD secara akurat.

**4. Saran Penyetelan Parameter Konkret**
1. **Perketat Filter Skor & Kurangi Jeda Tambahan:** Naikkan ambang batas minimal probabilitas dari 63% menjadi minimum 70-75%, serta perketat jarak *grid/tambah* ATR (misal dari 0.35 ke 0.50) untuk menghindari penambahan posisi saat pasar XAUUSD sedang *sideways* atau bervolatilitas tinggi.
2. **Implementasikan Trailing Stop Ketat / Pangkas Durasi Maksimal:** Karena pola rugi terbesar terjadi pada posisi yang ditahan >10 menit, pasang fungsi *hard timeout* atau *trailing stop* otomatis berbasis waktu (misal *强制 cut* otomatis jika posisi tidak menyentuh target dalam 8 menit) guna mencegah pembengkakan SL.
3. **Revisi Range *Cut Profit*:** Lebarkan rentang *cut profit* dinamis (ubah dari 10%-15% menjadi 15%-25%) agar rasio *reward* mampu menutup kerugian dari satu kali *hit SL* yang besar.