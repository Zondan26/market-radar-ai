# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-19 20:27:17 WIB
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
Berikut adalah analisis evaluasi sistem riset scalping otomatis berdasarkan data di atas:

### 1. Evaluasi Profit vs Rugi
* **Performa Keseluruhan:** Meskipun tingkat kemenangan (*win rate*) cukup tinggi di angka **62.6%** (77 WIN / 46 LOSS), net profit keseluruhan masih bernilai negatif **-$74.42**.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun terjadi erosi yang masif sebesar **$79.9** atau setara dengan **1458.03%** dari puncak, memicu rem tangan 30% aktif.
* **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi dengan 38 kejadian, jauh melampaui `RUGI_KECIL` (8 kejadian). Besarnya nominal saat terkena *Stop Loss* (SL Hit) menggerus akumulasi profit kecil dari *auto-cut*, menunjukkan bahwa *Risk-to-Reward Ratio* tidak seimbang di mana kerugian per trade jauh lebih besar daripada keuntungan per trade.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi mencapai **13.19 menit**, menunjukkan bahwa target profit membutuhkan waktu lebih lama untuk tercapai secara alami.
* **Ke SL (Stop Loss):** Rata-rata durasi ke SL adalah **9.38 menit**, yang mengindikasikan posisi rugi cenderung dibiarkan terlalu lama sebelum akhirnya terkena batasan risiko maksimal.
* **Auto-Cut (Tanpa TP/SL):** Rata-rata durasi sangat cepat yaitu **2.9 menit**. Ini menunjukkan efektivitas fitur potong profit/rugi cepat, namun belum mampu menyelamatkan akun dari trade berdurasi menengah yang berujung pada SL besar.

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Performa Per Blok:** Blok awal (misal Entry #31-#50 dan #101-#110) sangat produktif dan menghasilkan profit bersih. Namun, penurunan performa drastis terlihat pada blok-blok akhir (khususnya #61-#70 dan #121-#123) yang mencatatkan kerugian signifikan (misal blok terakhir net -$24.44).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada `rugi_skor_tinggi_ge_75` sebanyak 37 kali dan `rugi_tahan_lama_ge_10_menit` sebanyak 10 kali. Sistem kerap masuk pada sinyal dengan skor tinggi (di atas 75) namun tetap berujung rugi besar karena durasi holding yang terlalu lama pada kondisi volatilitas XAUUSD.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Rasio Risiko (Risk-to-Reward):** Turunkan batas maksimal kerugian (*SL*) atau perketat *Trailing Stop* agar nominal `RUGI_BESAR` tidak melebihi rata-rata `UNTUNG_BESAR`/`CUT_UNTUNG`.
2. **Batasan Durasi Maksimal (*Time-based Stop*):** Tambahkan aturan *auto-cut* paksa jika posisi terbuka melebihi 7–8 menit tanpa kejelasan arah, guna memutus pola `rugi_tahan_lama_ge_10_menit`.
3. **Optimasi Filter Skor Tinggi:** Evaluasi ulang indikator pembentuk `score_m5` dan `score_m15`. Sinyal dengan skor $\ge 75$ terbukti masih menyumbang loss besar, sehingga perlu penambahan konfirmasi volatilitas (misalnya filter ATR yang lebih ketat atau penyesuaian jarak *threshold*).