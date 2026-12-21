# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-21 08:43:08 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* cukup tinggi di angka 62.6% (77 win dari 123 trade), total Net PnL masih bernilai negatif **$-74.42**. 
* **Puncak & Erosi Profit:** *Peak profit* tercatat sebesar **$5.48**, namun mengalami erosi yang sangat ekstrem sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini mengindikasikan bahwa keuntungan kecil yang terkumpul tergerus habis oleh kerugian besar.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (dibanding `RUGI_KECIL` yang hanya 8 kali). Ini menunjukkan bahwa mekanisme *Stop Loss* (SL) sering terkena dalam nominal yang besar, sementara fitur *auto-cut* profit (10%-15%) cenderung menghasilkan keluar masuk posisi yang tidak stabil (`CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 kali) tanpa mengamankan akumulasi profit bersih yang positif.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu yang relatif lama untuk tercapai di tengah volatilitas M5+M15.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, yang berarti posisi rugi cenderung dibiarkan cukup lama sebelum akhirnya mengenai batas *Stop Loss*.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**, menunjukkan sistem sering melakukan intervensi cepat pada kondisi tertentu, namun belum efektif menahan kejatuhan nilai akibat besarnya ukuran *drawdown* per trade.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan
* **Blok 10 Entry:** Performa per 10 entry sangat fluktuatif. Sempat mendulang hasil positif di awal (contoh: Entry #31-#50 dan #101-#110), namun hancur pada blok-blok berikutnya seperti Entry #61-#70 ($-26.55) dan trade akhir #121-#123 ($-24.44 dengan durasi bengkak hingga 24+ menit).
* **Pola Kesalahan (`error_memory`):** Dominasi kesalahan terbesar tercatat pada `rugi_skor_tinggi_ge_75` (37 kali) dan `rugi_tahan_lama_ge_10_menit` (10 kali). Ini membuktikan bahwa skor sinyal tinggi (di atas 75) tidak menjamin akurasi jika posisi ditahan terlalu lama (>10 menit) pada instrumen volatil seperti XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Waktu Tahan (Max Holding Time):** Batasi durasi *floating loss* maksimal 5-7 menit untuk mencegah durasi menembus >10 menit yang terbukti memicu `RUGI_BESAR`.
2. **Optimasi Risk-to-Reward Ratio (RRR) & SL:** Turunkan jarak *Stop Loss* atau perketat *trailing stop* lebih awal agar nominal rugi per trade tidak lebih besar daripada rata-rata profit (kategori `RUGI_BESAR` 38x harus ditekan).
3. **Naikkan Ambang Sinyal & Validasi M15:** Karena skor tinggi masih sering meleset, naikkan `min_probabilitas` dari 63% ke minimal 70%-75% dan wajibkan konfirmasi tren searah pada timeframe M15 yang lebih ketat sebelum *entry* di XAUUSD.