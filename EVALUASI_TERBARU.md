# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-29 03:39:57 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis secara singkat, padat, dan tuntas:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup baik di angka **62.6%** (77 WIN dari 123 trade), sistem mencatatkan net profit negatif **-$74.42**. Hal ini disebabkan oleh dominasi kategori `RUGI_BESAR` sebanyak **38 trade**, yang menggerus hasil dari 28 `UNTUNG_BESAR` dan 25 `UNTUNG_KECIL`.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi yang masif sebesar **$79.9** atau setara dengan **1,458.03%**. 
* **Auto-Cut vs SL:** Fitur auto-cut/basket profit berhasil mengamankan profit parsial, tetapi tidak mampu menahan beban dari `SL_HIT` yang nominal ruginya per transaksi jauh lebih besar (mencapai -$14+ per trade) dibandingkan rata-rata profit kemenangan.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang dibiarkan mencapai target membutuhkan waktu lebih lama di market.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini mengindikasikan sistem terlalu lama membiarkan posisi yang salah (minus) alih-alih memotongnya lebih awal.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**, yang menunjukkan efektivitas fitur keluar cepat saat kondisi tidak stabil.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat stabil (misal: Entry #31-#50 untung), namun memburuk drastis pada blok-blok akhir seperti Entry #61-#70 (-$26.55) dan Entry #121-#123 (-$24.44 dengan durasi bengkak hingga 35 menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Skor sinyal tinggi (M5/M15 di atas 75-80) ternyata masih terjebak pembalikan arah (*fakeout*), diperparah oleh durasi tahan yang terlalu lama saat floating minus.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Trailing Stop / Time-based Stop Loss:** Batasi maksimal durasi tahan posisi rugi (misal: *hard cut* otomatis jika posisi tidak bergerak ke arah TP dalam waktu >5 menit) untuk mencegah kerugian besar (`RUGI_BESAR`).
2. **Revisi Logika Skor Sinyal Tinggi:** Lakukan filter tambahan pada kondisi market (seperti indikator volatilitas ATR atau konfirmasi volume) sebelum mengeksekusi sinyal dengan skor $\ge 75$ guna menekan angka `rugi_skor_tinggi`.
3. **Optimasi Rasio Risk-to-Reward (RR):** Lebarkan target TP atau persempit jarak SL agar nilai nominal `SL_HIT` tidak jauh lebih besar daripada hasil `UNTUNG_BESAR`, mengingat win rate 62.6% seharusnya bisa menghasilkan net profit positif jika besaran loss terkontrol.