# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-13 08:41:34 WIB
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
* **Kinerja Keseluruhan:** Meskipun *Win Rate* cukup tinggi di angka 62.6% (77 Win dari 123 Trade), sistem mencatatkan Net Profit negatif sebesar **-$74.42**.
* **Puncak & Erosi Profit:** Puncak profit (*peak profit*) tercatat sebesar $5.48, namun mengalami erosi yang sangat ekstrem sebesar **1,458.03%** (-$79.9), yang mengindikasikan ketidakmampuan sistem mengunci profit secara optimal.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 trade) dibandingkan `RUGI_KECIL` (8 trade). Ini menunjukkan bahwa mekanisme *Stop Loss* (SL) jauh lebih sering menjebol ekuitas dengan nominal besar alih-alih diredam lebih awal oleh auto-cut atau *Trailing Stop*.

### 2. Evaluasi Durasi Tahan
* **Ke TP vs SL vs Auto-Cut:** Rata-rata durasi tahan menuju TP adalah **13.19 menit**, ke SL **9.38 menit**, dan auto-cut tanpa TP/SL sangat cepat di angka **2.9 menit**.
* **Analisis Anomali:** Durasi tahan yang mencapai belasan hingga 35 menit pada trade terakhir (`Entry #122` & `#123` hingga ~35 menit) menunjukkan sistem melanggar filosofi scalping murni saat pasar berbalik arah, berujung pada kerugian besar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal: Entry #101-#110 profit $35.42), namun memburuk drastis pada blok akhir (`Entry #111-#120` rugi -$7.78 dan `Entry #121-#123` rugi -$24.44).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada `rugi_skor_tinggi_ge_75` (terjadi 37 kali) dan `rugi_tahan_lama_ge_10_menit` (10 kali). Sistem sering masuk dengan skor keyakinan tinggi (M5/M15 > 75), namun gagal mengantisipasi pembalikan tren (reversal) ketika posisi ditahan terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Tren M15 (`wajib_kompak_m15` & `min_probabilitas`):** Naikkan ambang batas probabilitas minimum dari 63% menjadi ≥75% untuk mengurangi frekuensi sinyal palsu pada instrumen volatil seperti XAUUSD.
2. **Implementasi Waktu Maksimal Tahan (*Max Holding Time*):** Batasi durasi scalping maksimal di kisaran 5–7 menit saja. Jika posisi belum mencapai TP dalam waktu tersebut, wajibkan sistem melakukan *auto-cut* untuk mencegah terjebak dalam `rugi_tahan_lama` yang memicu SL besar.
3. **Optimasi Jarak ATR & Cut Profit:** Perkecil `jarak_tambah_atr` dan fungsikan *Trailing Stop* yang lebih agresif saat profit menyentuh kisaran 5%–10% untuk mengamankan *peak profit* agar tidak tererosi kembali ke zona merah.