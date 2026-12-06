# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-06 18:12:06 WIB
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
* **Kinerja Keseluruhan:** Walaupun tingkat kemenangan (*win rate*) tergolong moderat di angka **62.6%** (77 WIN / 46 LOSS), sistem mencatatkan kerugian bersih (**Net Profit -$74.42**). 
* **Puncak & Erosi Profit:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi ekstrem sebesar **1,458.03%** (-$79.9) akibat akumulasi kerugian besar.
* **Auto-Cut vs SL:** Mayoritas profit diamankan melalui *auto-cut* tidak stabil (24 kali) dan TP, namun besarnya nominal *loss* pada 38 kategori `RUGI_BESAR` (terkena *Stop Loss*) jauh menggerus hasil kemenangan kecil. Ini menunjukkan rasio Risiko:Imbalan (*Risk-to-Reward Ratio*) timpang, di mana satu kali SL menghapus 3-4 kali profit bersih kemenangan kecil.

### 2. Evaluasi Durasi Tahan Trade
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi tercepat yaitu **2.9 menit**, menunjukkan sistem sangat responsif dalam memotong posisi saat volatilitas atau kondisi tidak stabil terdeteksi.
* **Ke SL:** Rata-rata durasi tahan ke SL adalah **9.38 menit**. Durasi ini cukup cepat untuk ukuran scalping, tetapi besaran pips/poin pada XAUUSD membuat nilai nominal ruginya tetap besar.
* **Ke TP:** Rata-rata durasi tahan ke TP mencapai **13.19 menit**, waktu terlama dibanding skema exit lainnya, yang mengindikasikan posisi sering tertahan terlalu lama di zona fluktuatif sebelum akhirnya mencapai target atau berbalik arah menjadi rugi.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Kinerja Per Blok:** Performa sistem sangat fluktuatif. Sempat mendulang hasil positif konsisten di blok awal hingga Blok #41-#50 dan puncaknya di Blok #101-#110 (10 WIN / 0 LOSS / +$35.42). Namun, performa merosot tajam pada blok-blok akhir (terutama Blok #61-#70, #81-#90, dan #121-#123) dengan total net PnL negatif yang signifikan.
* **Pola Kesalahan:** Berdasarkan memori kesalahan, masalah terbesar didominasi oleh `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Ironisnya, posisi dengan skor sinyal tinggi (M5/M15 di atas 75-80) justru kerap berujung pada kerugian besar (`SL_HIT`) ketika ditahan melebihi 10 menit (seperti terlihat pada entry #114, #115, #122, dan #123).

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Stop Loss (SL) & Batas Waktu Tahan (*Time-based Stop*):** Mengingat durasi tahan >10 menit sering berujung rugi besar, terapkan aturan *auto-close* otomatis atau perkecil jarak SL pada XAUUSD agar tidak membiarkan posisi minus terlalu dalam (membatasi `RUGI_BESAR`).
2. **Revisi Target *Cut Profit* & Rasio Risiko:** Lebarkan rentang *cut profit* atau optimalkan *Smart Early TP* agar margin profit tidak tergerus biaya spread/swap, serta pastikan potensi *reward* minimal sebanding dengan risiko SL yang dipasang (perbaikan *Risk:Reward Ratio*).
3. **Kenaikan Standar Probabilitas (Min Probabilitas):** Tingkatkan `min_probabilitas` dari 63% menjadi >70% terutama saat market XAUUSD bervolatilitas tinggi, untuk meredam frekuensi `rugi_skor_tinggi_ge_75` dan menyaring sinyal palsu pada timeframe M5+M15.