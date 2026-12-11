# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-12 01:28:48 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-3-flash-preview) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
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
Berikut adalah analisis evaluasi riset scalping otomatis Anda:

### 1. Evaluasi Profit vs Rugi
*   **Performa Netral-Negatif:** Meskipun *win rate* mencapai **62.6%**, hasil akhir adalah **Net Profit -$74.42**. Ini menunjukkan masalah serius pada *Risk-to-Reward Ratio*.
*   **Erosi Profit Ekstrim:** Puncak profit hanya **$5.48**, namun terjadi erosi sebesar **$79.9 (1458.03%)**. Hal ini mengindikasikan sistem kehilangan seluruh keuntungan dan modal tergerus dalam waktu singkat setelah mencapai puncak.
*   **Auto-cut vs SL:** Strategi *Profit Cut 10-15%* berhasil mengamankan 24 trade, namun jumlah **Rugi Besar (38)** jauh melampaui **Untung Besar (28)**. SL yang terkena (SL Hit) memiliki nilai kerugian yang jauh lebih besar daripada rata-rata profit yang diambil.

### 2. Evaluasi Durasi Tahan
*   **Kecepatan SL:** Rata-rata durasi ke **SL (9.38 menit)** lebih cepat dibandingkan ke **TP (13.19 menit)**. Ini menandakan entri sering kali melawan momentum kuat atau berada di titik jenuh tren.
*   **Auto-cut Efisien:** Durasi *auto-cut* tanpa TP/SL sangat singkat (**2.9 menit**), yang membantu mengurangi paparan risiko pada kondisi pasar tidak stabil, namun tidak cukup untuk menutupi kerugian dari SL yang lebar.

### 3. Evaluasi Blok 10 Entry & Error Memory
*   **Ketidakkonsistenan Blok:** Sistem sempat perform sangat baik pada blok #31-#50 dan #101-#110 (Win rate tinggi). Namun, kehancuran terjadi pada blok #111-#123 dengan kerugian beruntun yang dalam.
*   **Pola Kesalahan (Error Memory):** Ditemukan **37 kasus rugi** pada skor tinggi (**>=75**). Ini adalah anomali kritis; sinyal yang dianggap "sangat kuat" oleh algoritma justru menjadi jebakan (*bull/bear trap*). 
*   **Holding Error:** Terdapat 10 posisi rugi yang ditahan lebih dari 10 menit, yang seharusnya sudah di-cut lebih awal untuk tipe scalping M5.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Filter Volatilitas:** Naikkan `min_probabilitas` menjadi **70%** dan gunakan filter ATR yang lebih ketat (misal: `jarak_tambah_atr` dinaikkan ke **0.45**) untuk menghindari entri saat market XAUUSD sedang bergerak liar tanpa arah (sideways lebar).
2.  **Rasio SL Dinamis:** Kurangi jarak SL manual atau implementasikan *Trailing Stop* yang aktif setelah profit mencapai 5%. Jangan biarkan trade dengan skor tinggi (80-100) berakhir dengan kerugian besar; jika skor turun di bawah 60 saat trade berjalan, lakukan *emergency exit*.
3.  **Optimalisasi Jeda (Pause):** Karena `rem_tangan_30pct_aktif` sudah terpicu, naikkan `pause_duration_seconds` menjadi **7200 (2 jam)** jika terjadi penurunan saldo >5% dalam satu blok 10 entry untuk memutus rantai *revenge trading* otomatis.