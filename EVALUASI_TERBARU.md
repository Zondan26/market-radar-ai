# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-27 20:45:26 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD, Lot 0.01) secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Netto:** Walaupun tingkat kemenangan (*win rate*) cukup tinggi di angka **62.6%** (77 win / 46 loss), total bersih (*net profit*) masih mengalami kerugian sebesar **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit tertinggi tercatat di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1,458.03%** dari puncaknya. Angka ini menunjukkan bahwa keuntungan kecil yang dikumpulkan tergerus habis oleh kekalahan besar.
* **Auto-Cut vs SL:** Mekanisme auto-cut (*PROFIT_CUT_10_15_PCT*) berhasil mengamankan profit tidak stabil sebanyak 24 kali. Namun, ketika pasar berbalik arah, sistem terlalu mengandalkan *Stop Loss* (tercatat 38 kategori RUGI_BESAR) di mana besaran rugi per posisi jauh melampaui rata-rata profit yang berhasil di-*cut*.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan TP tercapai secara wajar dalam kerangka waktu scalping M5+M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, yang mengindikasikan bahwa posisi yang salah arah cenderung dibiarkan bertahan terlalu lama sebelum akhirnya terkena SL (terutama pada entry akhir yang mencapai >35 menit).
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, membuktikan bahwa fitur pemotongan otomatis efektif merespons volatilitas jangka pendek.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #31-#50 dan #101-#110), namun memburuk drastis pada blok akhir (Entry #61-#70 dan #121-#123) dengan kerugian mendalam akibat durasi tahan yang melar.
* **Pola Kesalahan:** Memori kesalahan mencatat dominasi **`rugi_skor_tinggi_ge_75` sebanyak 37 kali** dan **`rugi_tahan_lama_ge_10_menit` sebanyak 10 kali**. Hal ini menunjukkan anomali di mana sistem tetap membuka posisi atau mempertahankan posisi dengan skor teknikal tinggi (M5/M15) namun berujung pada kekalahan besar akibat pergerakan XAUUSD yang agresif.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Maksimal Durasi Tahan (*Time-based Stop*):** Batasi waktu pegang posisi (*max holding time*) maksimal 5-7 menit untuk mencegah posisi rugi berlarut-larut hingga >30 menit (seperti pada trade #122 & #123).
2. **Asimetri Risiko (*Risk-Reward Ratio*):** Turunkan ambang batas *Stop Loss* atau sesuaikan ukuran jarak ATR (`jarak_tambah_atr`) agar besar kerugian per *trade* tidak lebih besar daripada target *cut profit* (10%-15%).
3. **Koreksi Filter Skor Tinggi:** Evaluasi ulang indikator pada skor $\ge 75$ (terutama di XAUUSD), karena tingginya skor saat ini belum menjamin akurasi dan justru menyumbang kerugian terbesar (*rugi_skor_tinggi_ge_75*).