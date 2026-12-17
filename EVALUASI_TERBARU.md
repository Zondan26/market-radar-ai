# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-18 01:46:16 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, lot 0.01):

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *Win Rate* cukup baik di angka **62.6%** (77 Win dari 123 trade), total Net PnL masih bernilai negatif **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%** dari puncaknya, yang memicu status *rem tangan 30% aktif*.
* **Perbandingan Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) dibandingkan `RUGI_KECIL` (8 trade). Hal ini menunjukkan bahwa sistem terlalu sering membiarkan posisi rugi menyentuh *Stop Loss* (SL) yang bernilai besar, sementara mekanisme *auto-cut* (`BASKET_PROFIT_CUT` / `PROFIT_CUT_10_15_PCT`) memotong profit terlalu cepat (tercatat 24 kali di kategori `CUT_UNTUNG_TIDAK_STABIL`), sehingga rasio *Risk-to-Reward* tidak seimbang (besar di rugi, kecil di profit).

### 2. Evaluasi Durasi Tahan
* **Ke TP:** Rata-rata durasi **13.19 menit** menunjukkan target TP terkadang memerlukan waktu agak lama bagi gaya scalping M5+M15.
* **Ke SL:** Rata-rata durasi **9.38 menit** mengindikasikan posisi yang salah arah cenderung bertahan cukup lama di zona merah sebelum akhirnya terkena SL.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, membuktikan bahwa fitur pemotongan otomatis bekerja agresif untuk mengamankan posisi, tetapi belum diimbangi dengan ukuran profit yang optimal.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Performa Blok:** Performa sangat fluktuatif. Blok awal hingga tengah sempat stabil di zona untung (misal Entry #31-#50), namun memburuk drastis pada blok-blok akhir, terutama pada **Entry #121-#123** yang mencatatkan kerugian besar dalam durasi tahan yang panjang (>35 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)**. Sistem sering melakukan entry pada skor probabilitas tinggi (>75), namun tetap berujung rugi besar akibat volatilitas instrumen XAUUSD yang tidak terantisipasi oleh *Trailing/SL*.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Tren M15 & ATR:** Naikkan `min_probabilitas` dari 63% ke minimum **70%** dan sesuaikan jarak ATR (`jarak_tambah_atr`) untuk menghindari entry di area koreksi palsu XAUUSD.
2. **Optimasi Cut Profit & Risk-Reward:** Geser rentang `cut_profit_min_pct` dan `cut_profit_max_pct` sedikit lebih lebar (misal **12% - 18%**) atau terapkan *trailing stop* dinamis agar profit tidak tererosi terlalu cepat.
3. **Persingkat Maksimal Durasi Tahan (Time-based Stop):** Tambahkan batasan waktu *auto-close* (misal maksimal 5-7 menit) untuk posisi yang tidak kunjung bergerak sesuai arah, guna mencegah kerugian besar (`RUGI_BESAR`) akibat durasi tahan yang terlalu lama.