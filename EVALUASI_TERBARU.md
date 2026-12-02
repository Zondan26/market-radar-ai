# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-02 16:15:35 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data yang diberikan:

### 1. Evaluasi Profit vs Rugi
*   **Profitabilitas Semu:** Meskipun *win rate* mencapai **62.6%**, hasil akhir adalah **Net Loss -$74.42**. Ini menunjukkan anomali *Risk-to-Reward Ratio* yang sangat buruk.
*   **Erosi Profit Ekstrim:** Puncak profit hanya berada di **$5.48**, namun terjadi erosi sebesar **1458.03%**. Sistem gagal mempertahankan keuntungan kecil dan membiarkan kerugian membengkak.
*   **Auto-cut vs SL:** Mekanisme `PROFIT_CUT_10_15_PCT` berhasil mengamankan profit cepat (rata-rata $4-$8), namun dihancurkan oleh `SL_HIT` yang mencapai **-$14 per trade** (seperti pada entry #122-#123). Jumlah `RUGI_BESAR` (38) jauh melampaui `UNTUNG_BESAR` (28), menandakan SL terlalu lebar atau *exit* telat saat harga berbalik.

### 2. Evaluasi Durasi Tahan
*   **Kecepatan SL:** Rata-rata durasi ke SL (**9.38 menit**) lebih cepat dibandingkan ke TP (**13.19 menit**). Dalam scalping, ini indikasi bahwa harga bergerak melawan posisi dengan volatilitas tinggi segera setelah entry.
*   **Anomali Holding:** Pada blok terakhir (#121-#123), durasi tahan membengkak hingga **24-35 menit**. Hal ini menyimpang dari prinsip scalping M5/M15 dan menyebabkan kerugian maksimal karena sistem "menunggu" di area *loss* terlalu lama.
*   **Efektivitas Auto-cut:** Durasi `auto_cut` tanpa TP/SL yang sangat singkat (**2.9 menit**) adalah penyelamat utama, namun frekuensinya belum cukup untuk menutupi hantaman SL.

### 3. Evaluasi Blok 10 Entry & Error Memory
*   **Ketidakstabilan Performa:** Terjadi fluktuasi tajam; Blok #101-#110 mencatat *win rate* **100%** ($35.42), namun langsung hancur di blok berikutnya. Ini menandakan strategi sangat bergantung pada kondisi market tertentu (mungkin hanya bekerja saat *trending* kuat).
*   **Pola Kesalahan (Error Memory):** Muncul 37 kali pola `rugi_skor_tinggi_ge_75`. Ini adalah **kesalahan fatal**: sistem memberikan skor kepercayaan tinggi (>75) pada sinyal yang justru berakhir rugi besar. Artinya, indikator teknis yang digunakan mengalami *whipsaw* (sinyal palsu) pada kondisi market tersebut.
*   **Holding Rugi:** Terdapat 10 kasus di mana posisi rugi ditahan >10 menit, yang secara statistik selalu berakhir dengan `SL_HIT` besar.

### 4. Saran Penyetelan Parameter Konkret
1.  **Implementasikan Time-Based Exit:** Tambahkan parameter `max_holding_minutes: 15`. Jika dalam 15 menit posisi tidak menyentuh TP atau *auto-cut* profit, tutup posisi secara paksa untuk menghindari SL lebar akibat perubahan struktur market.
2.  **Perketat Filter Volatilitas (ADX/ATR):** Karena skor tinggi tetap rugi, naikkan `min_probabilitas` menjadi **70%** dan tambahkan filter `ADX_min: 25` untuk memastikan entry hanya dilakukan saat tren cukup kuat, guna menghindari *sideways* yang memicu sinyal palsu.
3.  **Rasio SL Dinamis:** Kurangi jarak SL manual agar tidak melebihi 2x dari rata-rata `cut_profit_max_pct`. Jika target profit adalah $5, maka SL maksimal harus dipatok di kisaran $7-$8, bukan dibiarkan menyentuh $14.