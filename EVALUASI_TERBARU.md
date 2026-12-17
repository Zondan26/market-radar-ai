# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-18 05:37:38 WIB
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
* **Kinerja Keseluruhan:** Walaupun *win rate* cukup baik di angka 62.6% (77 win dari 123 trade), performa bersih secara finansial mengalami kerugian bersih sebesar **-$74.42**. Ini terjadi karena dominasi kategori rugi besar (38 trade) yang menggerus profit dari 28 untung besar dan 25 untung kecil.
* **Puncak Profit & Erosi:** Puncak profit (*peak profit*) tercatat sebesar **$5.48**, namun mengalami erosi yang masif sebesar **$79.9** atau setara dengan **1458.03%**. Angka ini menunjukkan bahwa sistem gagal mengunci profit kecil dan membiarkan posisi profit tergerus balik menjadi minus atau terkena SL.
* **Auto-Cut vs SL:** Fitur auto-cut/profit cut (10-15%) efektif mengamankan profit saat kondisi stabil, namun ketika tren berbalik, sistem gagal melakukan cut rugi dini (tercatat 0 pada kategori *CUT_RUGI_TIDAK_STABIL*), sehingga kerugian diserahkan penuh pada SL yang berukuran besar.

### 2. Evaluasi Durasi Tahan
* **Ke TP (Take Profit):** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang sehat dan sesuai target scalping M5+M15 tercapai dalam tempo wajar.
* **Ke SL (Stop Loss):** Rata-rata durasi **9.38 menit**. Durasi ini relatif cepat, menandakan volatilitas XAUUSD sering menembus level invalidasi sebelum sempat berbalik arah.
* **Auto-Cut Tanpa TP/SL:** Rata-rata durasi sangat cepat yaitu **2.9 menit**. Ini menunjukkan mekanisme pemotongan dini bekerja agresif, tetapi belum diimbangi dengan manajemen risiko pada sisi *downside* (pemotongan rugi).

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Blok Entry:** Kinerja per 10 entry sangat fluktuatif. Blok awal hingga tengah sempat konsisten untung (misal Entry #31-#50 dan #101-#110), namun merosot tajam pada blok akhir (Entry #111-#123) dengan dominasi hasil rugi yang dalam (misal Entry #121-#123 mencetak rugi -$24.44 dengan durasi membengkak hingga 24+ menit).
* **Pola Kesalahan:** Berdasarkan `error_memory`, masalah utama terkonsentrasi pada **`rugi_skor_tinggi_ge_75` (37 kejadian)** dan **`rugi_tahan_lama_ge_10_menit` (10 kejadian)**. Sinyal dengan skor tinggi (63-100) ternyata masih rentan mengalami false breakout di XAUUSD jika volatilitas spike, diperparah dengan kecenderungan menahan posisi kalah terlalu lama.

### 4. Saran Penyetelan Parameter Konkret
1. **Perketat Filter Skor & Wajib Kompak M15:** Naikkan `min_probabilitas` dari 63 menjadi **70–75**, serta pastikan `wajib_kompak_m15` benar-benar menyaring entry saat tren XAUUSD/EURUSD sideways untuk mengurangi frekuensi `rugi_skor_tinggi`.
2. **Aktifkan Cut Rugi Dini (Stop-Loss Otomatis Berbasis Waktu/Erosi):** Mengingat kategori `CUT_RUGI_TIDAK_STABIL` bernilai 0, perlu diaktifkan parameter cut rugi otomatis jika posisi floating minus dalam durasi >5 menit atau mencapai persentase tertentu, guna memotong dominasi 38 *rugi besar*.
3. **Persempit Jarak ATR & Batasi Maksimal Durasi Tahan:** Sesuaikan `jarak_tambah_atr` dan tetapkan batas waktu maksimal (*max holding time*) sekitar 8-10 menit untuk mencegah kasus seperti entry #122 & #123 yang tertahan hingga 35 menit dan berujung kerugian besar.