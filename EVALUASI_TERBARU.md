# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-31 04:34:15 WIB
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
Berikut analisis singkat, padat, dan tuntas berdasarkan data evaluasi riset scalping otomatis:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun *win rate* cukup baik di angka 62.6% (77 win vs 46 loss), *net profit* masih negatif sebesar **-$74.42**. Hal ini disebabkan oleh dominasi kategori rugi besar (38 trade) yang menggerus hasil kemenangan kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di angka **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* berhasil mengamankan profit tidak stabil (24 trade), namun gagal meredam dampak dari *Stop Loss* (SL). Ukuran kerugian saat SL tertembak jauh lebih besar dibandingkan rata-rata profit yang berhasil dikumpulkan, menunjukkan rasio Risk-to-Reward (R:R) yang tidak seimbang.

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP:** Rata-rata durasi mencapai TP adalah **13.19 menit**, menunjukkan bahwa target profit memerlukan waktu lebih lama untuk tercapai secara alami.
* **Ke SL:** Rata-rata durasi ke SL adalah **9.38 menit**, mengindikasikan posisi yang salah arah cenderung bertahan cukup lama sebelum akhirnya mengenai batasan risiko.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat, yakni **2.9 menit**. Ini membuktikan sistem *auto-cut* bekerja responsif dalam memotong posisi ketika kondisi pasar mulai berbalik atau tidak stabil.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat mencetak hasil positif (contoh: Entry #101-#110 profit $35.42), namun memburuk drastis pada blok-blok akhir (#111-#123) dengan kerugian beruntun yang dalam, ditandai durasi tahan yang melar hingga 24–35 menit pada trade terakhir.
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan dominan tercatat pada kategori **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Ini menunjukkan bahwa sistem sering masuk pada sinyal dengan skor teknikal tinggi (di atas 75), namun gagal mengantisipasi pembalikan arah tren yang tajam sehingga posisi ditahan terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Sinyal & Skor Minimum (`min_probabilitas`):** Naikkan ambang batas probabilitas/skor entry dari 63 menjadi minimal 70–75 untuk menyaring sinyal palsu, mengingat mayoritas kerugian besar justru berasal dari trade dengan skor tinggi (`ge_75`).
2. **Perpendek Batas Maksimal Durasi Tahan (`Max Holding Time`):** Terapkan fungsi *time-based stop* otomatis untuk menutup posisi yang berstatus *floating loss* atau tidak bergerak signifikan setelah 5–7 menit, guna mencegah durasi tahan melebihi 10 menit yang terbukti memicu rugi besar.
3. **Optimalkan Rasio Risk-to-Reward (R:R) & Cut Profit:** Evaluasi ulang jarak *Stop Loss* agar lebih ketat (diperkecil) atau tingkatkan sensitivitas *auto-cut* pada rentang profit 10%-15% agar profit tidak tererosi kembali menjadi minus.