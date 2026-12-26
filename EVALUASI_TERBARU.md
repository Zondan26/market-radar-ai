# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-26 10:53:38 WIB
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
* **Kinerja Keseluruhan:** Meskipun Win Rate cukup tinggi di angka **62.6%** (77 Win vs 46 Loss), net profit keseluruhan masih bernilai negatif **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat di **$5.48**, namun mengalami erosi parah sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini menunjukkan sistem gagal mengamankan profit kumulatif secara konsisten.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian (berbanding 38 cut untung tidak stabil). Besarnya nominal kerugian saat *Stop Loss (SL) hit* jauh menggerus hasil dari posisi menang, memperlihatkan ketidakseimbangan rasio *Risk-to-Reward*.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi profit membutuhkan waktu lebih lama untuk mencapai target secara alami.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**, menandakan posisi rugi sering kali dibiarkan berlama-lama hingga batas SL tercapai.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat, yakni **2.9 menit**. Ini efektif memotong posisi lebih awal namun belum diimbangi dengan proteksi *trailing stop* yang memadai pada volatilitas tinggi.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja sangat fluktuatif. Blok awal (#31-#50) dan blok tertentu (#101-#110) sangat produktif dan menghasilkan profit bersih. Namun, pada blok-blok akhir (#61-#90 dan #111-#123), performa merosot tajam menjadi negatif akibat peningkatan durasi tahan dan lonjakan loss.
* **Pola Kesalahan:** Berdasarkan *error_memory*, kesalahan terbesar terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37x)** dan **`rugi_tahan_lama_ge_10_menit` (10x)**. Ini mengindikasikan bahwa sinyal dengan skor tinggi (>75) tidak menjamin keakuratan di kondisi market tertentu, dan membiarkan posisi >10 menit berisiko tinggi memicu kerugian besar.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Sinyal & Batasi Durasi (Time-based Stop):** Naikkan ambang batas minimal probabilitas dari 63% menjadi **68-70%** dan terapkan *max holding time* otomatis (misal: cut otomatis jika posisi tidak ke mana-mana dalam waktu **7-8 menit**) untuk menghindari jebakan durasi lama.
2. **Optimalkan Rasio Risk-to-Reward (Perketat SL):** Pangkas jarak SL atau perkecil persentase *max_rugi_saldo_persen* serta sesuaikan ATR (turunkan dari 0.35) agar nominal kerugian per trade (`RUGI_BESAR`) tidak lebih besar daripada rata-rata *cut profit* 10%-15%.
3. **Agresifkan *Trailing Profit* / Aktifkan Rem Tangan Lebih Cepat:** Karena erosi profit dari puncak mencapai >1400%, turunkan ambang aktivasi *balance_drop_pause_pct* atau perketat *smart_early_tp* agar profit kecil segera terkunci sebelum berbalik menjadi rugi.