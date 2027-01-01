# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-01 10:32:20 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas berdasarkan data riset scalping otomatis yang diberikan:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) tergolong baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan *net profit* negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominasi kerugian besar.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1,458.03%** akibat akumulasi kekalahan.
* **Perbandingan Auto-Cut vs SL:** Fitur *auto-cut* profit (kategori `CUT_UNTUNG_TIDAK_STABIL` sebanyak 24 kali) berhasil mengamankan profit kecil secara cepat, namun besarnya kerugian dari 38 `RUGI_BESAR` (mayoritas terseret *Stop Loss* / SL) jauh menggerus hasil positif dari posisi menang. *Risk-to-reward ratio* tidak seimbang karena nilai SL jauh lebih besar daripada hasil profit per transaksi.

### 2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)
* **Ke TP:** Rata-rata durasi menuju Target Profit adalah **13.19 menit**, menunjukkan posisi yang dibiarkan mencapai target membutuhkan waktu relatif lebih lama di timeframe M5/M15.
* **Ke SL:** Rata-rata durasi terkena Stop Loss adalah **9.38 menit**, dengan beberapa entry terakhir (seperti Entry #122 dan #123) bahkan tertahan hingga >35 menit sebelum akhirnya terkena SL besar.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat, yakni **2.9 menit**, yang menunjukkan efektivitas sistem dalam memangkas posisi secara dini untuk menghindari volatilitas berlebih pada XAUUSD/EURUSD.

### 3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)
* **Performa Per Blok:** Blok awal (Entry #31–#50) menunjukkan performa stabil dan untung. Namun, performa mulai merosot drastis pada blok tengah hingga akhir (terutama Entry #61–#70 dengan net PnL -$26.55 dan Entry #121–#123 dengan net PnL -$24.44 serta durasi tahan yang membengkak).
* **Pola Kesalahan Utama:** Berdasarkan `error_memory`, masalah terbesar adalah `rugi_skor_tinggi_ge_75` (terjadi **37 kali**) dan `rugi_tahan_lama_ge_10_menit` (**10 kali**). Artinya, sistem kerap terjebak mempertahankan posisi meskipun skor probabilitas tinggi, yang berujung pada kekalahan besar saat tren berbalik melawan arah posisi (terutama instrumen XAUUSD).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Jarak Stop Loss & Terapkan *Time-based Stop*:** Turunkan batas maksimal kerugian per trade dengan memperketat SL atau menambahkan aturan *time-stop* otomatis (misal: *auto-cut* jika posisi tidak bergerak dalam 10 menit) untuk mencegah durasi tahan yang terlalu lama (seperti kasus 35+ menit).
2. **Koreksi Rasio Risiko (*Risk-to-Reward Ratio*) & Naikkan Min-Prob:** Karena kategori `RUGI_BESAR` (38x) mendominasi kerugian, sesuaikan parameter `cut_profit_min_pct` dan tingkatkan `min_probabilitas` (di atas 63%) khusus untuk XAUUSD guna menyaring sinyal palsu pada skor $\ge 75$.
3. **Optimalkan Jeda Penurunan Saldo:** Pertahankan atau perketat durasi jeda (*pause duration*) saat terjadi penurunan saldo drastis agar algoritma tidak membalas kekalahan secara agresif (*revenge trading*) pada kondisi market yang sedang *chop* atau trending kuat.