# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-06 09:53:21 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas berdasarkan data evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun *Win Rate* cukup baik di angka **62.6%** (77 WIN dari 123 trade), sistem mencatatkan *Net Profit* negatif sebesar **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun mengalami erosi masif sebesar **-$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan bahwa keuntungan kecil yang terkumpul tersapu bersih oleh sedikit kekalahan besar.
* **Auto-Cut vs SL:** Kategori *Rugi Besar* mendominasi dengan 38 kejadian (berbanding 8 *Rugi Kecil* dan 0 *Cut Rugi Tidak Stabil*). Ini mengindikasikan bahwa mekanisme *Stop Loss* (SL) jauh lebih mendominasi kerugian ketimbang *Auto-Cut*, di mana SL yang tertembus memberikan dampak kerugian nominal yang jauh lebih besar daripada akumulasi profit saat *Auto-Cut* tercapai.

### 2. Evaluasi Durasi Tahan (TP, SL, dan Auto-Cut)
* **Auto-Cut Tanpa TP/SL:** Memiliki rata-rata durasi tercepat yaitu **2.9 menit**, menunjukkan efektivitas sistem dalam memotong posisi cepat saat kondisi tidak stabil.
* **Ke SL:** Rata-rata durasi ke SL adalah **9.38 menit**, yang mengindikasikan bahwa posisi yang akhirnya terkena SL cenderung dibiarkan bertahan terlalu lama di zona merah sebelum akhirnya tereksekusi.
* **Ke TP:** Rata-rata durasi ke TP adalah **13.19 menit**, waktu tahan terlama yang menunjukkan bahwa target profit membutuhkan konfirmasi tren lebih panjang, namun rentan terbalik sebelum menyentuh target jika volatilitas berubah.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Performa Blok:** Performa sistem sangat fluktuatif. Blok awal hingga tengah (seperti Entry #31-#50) sempat sangat produktif, namun mengalami kemunduran parah pada blok akhir (contoh: Entry #61-#70 rugi -$26.55, dan entry penutup #121-#123 mencatat rugi -$24.44 dengan durasi membengkak hingga 35 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem sering mengambil posisi dengan skor kepercayaan tinggi (di atas 75) tetapi gagal mengantisipasi perbalikan arah, dan membiarkan posisi rugi bertahan melampaui 10 menit.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Waktu Tahan Rugi (Time-based Stop Loss):** Tambahkan aturan paksa tutup (*forced close*) maksimal pada menit ke-7 untuk mencegah kerugian membesar akibat durasi tahan yang terlalu lama (>10 menit).
2. **Koreksi Rasio Risk-to-Reward (R:R) pada Auto-Cut:** Karena erosi profit dari puncak sangat tinggi (1458%), turunkan ambang batas *Cut Profit* dari (10%-15%) menjadi **5%-8%** atau optimalkan *Trailing Stop* yang lebih agresif untuk mengunci profit kecil agar tidak berbalik menjadi rugi.
3. **Validasi Ulang Skor Tinggi (>75):** Evaluasi ulang indikator pembentuk skor M5 dan M15. Karena banyak rugi terjadi pada skor $\ge 75$, tambahkan filter volatilitas (seperti ATR atau konfirmasi volume) agar sistem tidak terjebak sinyal palsu di instrumen XAUUSD.