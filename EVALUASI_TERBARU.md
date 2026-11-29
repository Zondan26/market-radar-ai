# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-30 01:24:44 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-flash-lite-latest) | models=[models/gemini-2.5-flash, models/gemini-2.5-pro, models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it].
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
Berikut analisis evaluasi riset scalping otomatis berdasarkan data yang tersedia secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* cukup tinggi di angka **62.6%** (77 WIN dari 123 trade), sistem mencatatkan **Net Profit negatif sebesar -$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat kecil di angka **$5.48**, dengan tingkat erosi yang masif mencapai **1,458.03%** ($79.9). Ini memicu aktifnya fitur pengaman "rem tangan 30%".
* **Auto-Cut vs SL:** Dominasi kerugian disumbang oleh kategori **RUGI_BESAR (38 trade)** akibat terseret *Stop Loss* (SL). Mekanisme *auto-cut* tidak stabil dalam mengunci profit kecil, terbukti dari banyaknya trade yang masuk kategori `CUT_UNTUNG_TIDAK_STABIL` (24 trade) di mana profit tergerus sebelum target tercapai atau terpotong prematur, sementara *loss* dibiarkan mengenai SL yang berukuran lebih besar dari rata-rata kemenangan.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Auto-cut (Tanpa TP/SL):** Rata-rata durasi tercepat yaitu **2.9 menit**, menunjukkan bahwa sistem cukup responsif pada scalping jangka pendek.
* **Ke SL:** Rata-rata durasi **9.38 menit**, menunjukkan posisi yang kalah cenderung bertahan cukup lama sebelum akhirnya mengenai batas risiko maksimal.
* **Ke TP:** Rata-rata durasi **13.19 menit**, merupakan durasi terlama. Durasi tahan ke TP yang lebih panjang dibanding SL mengindikasikan adanya indikasi *holding losers, cutting winners* secara tidak langsung, atau target TP yang terlalu ambisius untuk volatilitas M5+M15 saat ini.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sempat mencetak profit konsisten, namun performa merosot tajam pada blok-blok berikutnya (terutama #61-#70 dan #121-#123 dengan net PnL negatif besar dan durasi tahan membengkak hingga >24 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)**. Sistem sering melakukan entry pada skor sinyal yang tinggi (75+), namun tetap berakhir rugi karena kondisi market XAUUSD berbalik arah dengan cepat. Selain itu, terdapat masalah penahanan posisi rugi $\ge$ 10 menit (10 kejadian).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Naikkan Ambang Probabilitas:** Tingkatkan `min_probabilitas` dari 63% menjadi ≥ 70% untuk memfilter sinyal palsu pada skor tinggi (`rugi_skor_tinggi_ge_75`).
2. **Optimasi Risk-Reward Ratio (RRR) & Batas Cut Profit:** Persempit rentang `cut_profit_min_pct` dan `max_pct` serta optimalkan fitur *Trailing Stop* atau *Smart Early TP* agar profit kecil tidak habis tergerus erosi sebelum target 10%-15% tercapai.
3. **Terapkan Time-Based Stop (Auto-Cut Berbasis Waktu):** Batasi maksimal durasi holding posisi (misalnya cut otomatis jika posisi tidak bergerak ke arah profit dalam waktu > 10 menit) untuk mencegah bengkaknya kerugian akibat terseret SL (seperti pada entry #122 & #123).