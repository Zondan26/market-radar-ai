# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-24 13:55:04 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis (XAUUSD & EURUSD) yang singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
*   **Performa Netto:** Meskipun *win rate* secara keseluruhan cukup baik di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan net profit negatif **-$74.42**.
*   **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan kegagalan sistem dalam mempertahankan akumulasi profit.
*   **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (berbanding 8 `RUGI_KECIL`). Ketika posisi salah arah, mekanisme *Stop Loss* (SL) gagal membatasi kerugian secara optimal, sementara *auto-cut* tanpa TP/SL memiliki durasi sangat cepat (rata-rata 2.9 menit) tetapi tidak mampu membendung dampak dari besarnya nominal kerugian saat SL tersentuh.

### 2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)
*   **Ke TP (13.19 menit):** Durasi tahan menuju Take Profit tergolong cukup lama untuk ukuran scalping M5+M15, memperbesar risiko pembalikan arah pasar (*reversal*).
*   **Ke SL (9.38 menit):** Durasi tahan saat terkena SL terlalu panjang, mengindikasikan bahwa posisi rugi dibiarkan mengambang terlalu lama sebelum akhirnya tereksekusi oleh SL.
*   **Auto-cut Tanpa TP/SL (2.9 menit):** Durasi ini sangat ideal secara waktu untuk scalping, namun efektivitasnya perlu ditingkatkan agar tidak terlambat merespons volatilitas tajam.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
*   **Blok Entry:** Performa sangat tidak konsisten. Blok awal sempat produktif (contoh: Entry #101-#110 untung $35.42), namun memburuk drastis pada blok akhir, terutama pada **Entry #121-#123** yang mencatatkan durasi rata-rata melar hingga 24.14 menit dan menghasilkan kerugian besar.
*   **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Artinya, sistem sering salah mengambil posisi pada sinyal dengan skor keyakinan tinggi (>75) dan terjebak menahan posisi rugi terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Batas Waktu Tahan (Max Holding Time):** Batasi durasi *floating loss* maksimal 5 menit untuk mencegah kerugian membesar (menghindari durasi SL > 10 menit yang sering terjadi pada trade #117, #122, dan #123).
2.  **Optimalkan Cut Profit & Trailing Stop:** Turunkan rentang `cut_profit_min_pct` atau perketat *trailing stop* berbasis persentase untuk mengunci *peak profit* ($5.48) agar tidak mengalami erosi hingga >1400%.
3.  **Evaluasi Ulang Filter Skor M5+M15:** Naikkan standar `min_probabilitas` di atas 63 (misal ke 70-75) dan perketat syarat `wajib_kompak_m15` untuk meredam tingginya error pada kategori `rugi_skor_tinggi_ge_75`.