# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-25 03:23:32 WIB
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
Berikut adalah analisis singkat, padat, dan tuntas terhadap evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Walaupun tingkat kemenangan (*win rate*) cukup baik di angka **62.6%** (77 win / 46 loss), sistem mencatatkan **Net Profit negatif sebesar -$74.42**. 
* **Puncak Profit & Erosi:** *Peak profit* tercatat di angka **$5.48**, namun mengalami erosi yang sangat masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan ketidakmampuan sistem mengamankan keuntungan kecil sebelum berbalik arah menjadi kerugian besar.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) dibandingkan `RUGI_KECIL` (8 trade). *Stop Loss (SL)* sering terkena pada nominal kerugian yang dalam (mencapai -$14.54 per posisi), menunjukkan bahwa mekanisme *auto-cut* pada sisi profit terlalu longgar, sementara SL terlalu lebar atau terlambat dieksekusi.

### 2. Evaluasi Durasi Tahan
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi tercepat adalah **2.9 menit**, yang menunjukkan sistem mampu merespons kondisi pasar dengan cepat pada kondisi tertentu.
* **Durasi ke SL:** Rata-rata durasi *hit* SL adalah **9.38 menit**. Durasi ini mengindikasikan posisi sempat bertahan cukup lama sebelum akhirnya berbalik arah menabrak SL.
* **Durasi ke TP:** Rata-rata durasi mencapai TP adalah **13.19 menit**, waktu yang relatif lama untuk ukuran scalping M5, yang meningkatkan risiko eksposur terhadap volatilitas mendadak (terutama pada XAUUSD).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sempat mencetak profit konsisten, namun mengalami degradasi parah pada blok-blok berikutnya (misal: Blok #61-#70 rugi -$26.55 dan Blok #121-#123 rugi -$24.44 dengan durasi membengkak hingga 24+ menit).
* **Pola Kesalahan:** Berdasarkan *error memory*, masalah terbesar terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Sistem sering masuk pada skor probabilitas tinggi (80-100) namun gagal mengantisipasi pembalikan tren, lalu terjebak menahan posisi terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Jarak Stop Loss (SL) & Time-Based Exit:** Pangkas batas maksimal durasi tahan posisi (misalnya maksimal 5 menit untuk M5). Jika posisi belum mencapai TP dalam waktu tersebut, wajibkan *auto-cut* untuk menghindari kerugian besar (`RUGI_BESAR`).
2. **Revisi Target Cut Profit:** Turunkan rentang `cut_profit_min_pct` dan `max_pct` agar sistem lebih agresif mengunci profit kecil sebelum mengalami erosi masif dari puncak (mencegah kasus erosi 1400%+ terulang).
3. **Filter Ulang Skor Tinggi:** Evaluasi ulang bobot indikator untuk skor $\ge 75$. Tingkatkan konfirmasi multi-timeframe (wajibkan keselarasan arah M5 dan M15 secara lebih ketat) guna meredam frekuensi salah arah pada entri berprobabilitas tinggi semu.