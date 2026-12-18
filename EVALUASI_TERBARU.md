# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-19 02:22:35 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data yang tersedia:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*Win Rate*) cukup baik di angka **62.6%** (77 WIN vs 46 LOSS), net PnL tercatat negatif sebesar **-$74.42**. 
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di **$5.48**, namun mengalami erosi yang luar biasa besar hingga **1,458.03%** (-$79.9), yang memicu aktifnya fitur pengaman (*rem tangan 30%*).
* **Perbandingan Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (berasal dari kena *Stop Loss* bernilai minus besar, misal entry #122 & #123 sebesar -$14+). Di sisi lain, profit tergerus karena sistem terlalu sering melakukan `CUT_UNTUNG_TIDAK_STABIL` (24 kejadian) sebelum mencapai TP optimal, sementara SL gagal membendung risiko kerugian per transaksi dengan efektif.

### 2. Evaluasi Durasi Tahan ke TP, SL, dan Auto-Cut
* **Ke TP (13.19 menit):** Durasi rata-rata menuju Take Profit tergolong wajar untuk timeframe M5+M15, menunjukkan sistem butuh waktu sabar untuk mencapai target.
* **Ke SL (9.38 menit):** Durasi menuju Stop Loss relatif cepat (~9.3 menit), tetapi pada beberapa trade akhir (seperti entry #122 & #123) durasi tahan rugi membengkak hingga >35 menit sebelum akhirnya kena SL, mengindikasikan indikasi *holding losers* yang merusak akun.
* **Auto-Cut Tanpa TP/SL (2.9 menit):** Durasi auto-cut sangat cepat (~2.9 menit), menunjukkan respons algoritma cukup sigap memangkas posisi di awal, namun belum dibarengi penguncian profit minimum yang stabil.

### 3. Evaluasi Blok 10 Entry dan Pola Kesalahan (`error_memory`)
* **Performa Per Blok:** Blok awal hingga tengah sempat mencetak hasil positif (misal Entry #101-#110 profit $35.42), namun performa merosot drastis pada blok-blok akhir (Entry #121-#123 rugi -$24.44 dengan durasi bengkak).
* **Pola Kesalahan Utama:** Berdasarkan `error_memory`, masalah terbesar adalah `rugi_skor_tinggi_ge_75` (terjadi 37 kali) di mana entry dengan skor keyakinan tinggi (80-100) tetap berujung rugi besar, serta `rugi_tahan_lama_ge_10_menit` (10 kali) di mana sistem membiarkan posisi floating loss terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Konfirmasi M15:** Naikkan `min_probabilitas` dari 63 menjadi minimal **70-75**, serta pastikan `wajib_kompak_m15` benar-benar memfilter arah tren secara mutlak untuk menekan angka `rugi_skor_tinggi_ge_75`.
2. **Implementasikan *Trailing Stop* Ketat / *Hard Time-Stop*:** Batasi maksimal durasi *holding* posisi (misalnya cut otomatis jika durasi >15 menit tanpa kejelasan arah) untuk mencegah kasus seperti entry #122 & #123 yang menahan rugi hingga 35+ menit.
3. **Optimasi Rasio *Risk-to-Reward* (RRR) & Lebarkan Jarak Cut Profit:** Karena erosi profit dari puncak sangat tinggi, sesuaikan rentang `cut_profit_min_pct` dan `cut_profit_max_pct` atau aktifkan penguncian profit *trailing* (misal: jika profit sudah capai $5, kunci di minimal $2) agar tidak habis tergerus menjadi minus.