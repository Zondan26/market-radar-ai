# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-04 23:16:41 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-3.1-flash-lite-preview) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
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
Berikut adalah analisis evaluasi riset scalping otomatis Anda:

### 1. Evaluasi Profit vs Rugi
*   **Kinerja:** Win rate 62.6% tidak mampu menutupi kerugian karena besarnya *Rugi Besar* (38x) dibandingkan *Untung Besar* (28x).
*   **Erosi Profit:** Terjadi anomali erosi sebesar 1458.03% dari *peak profit* $5.48. Ini menunjukkan sistem gagal mengunci profit dan membiarkan *drawdown* menggerus modal secara agresif.
*   **Auto-cut vs SL:** Sistem terlalu sering terkena *SL* pada posisi yang sudah "terlanjur" rugi besar. *Auto-cut* belum efektif menahan kerugian sebelum menyentuh SL, terbukti dari tidak adanya *CUT_RUGI_TIDAK_STABIL* (semua rugi dibiarkan sampai SL).

### 2. Evaluasi Durasi
*   **TP vs SL:** Rata-rata durasi ke TP (13.19 menit) lebih lama daripada ke SL (9.38 menit). Ini adalah indikasi klasik *asimetri negatif*: sistem menahan posisi rugi lebih lama dengan harapan balik arah, namun memotong posisi untung terlalu cepat.
*   **Auto-cut:** Durasi *auto-cut* (2.9 menit) sangat singkat, menunjukkan sistem sering melakukan *panic exit* pada kondisi pasar yang tidak stabil, namun gagal melakukan hal serupa saat posisi mulai merugi secara konsisten.

### 3. Evaluasi Blok 10 Entry & Error Memory
*   **Pola Kesalahan:** *Error_memory* mencatat 37x *rugi_skor_tinggi_ge_75*. Artinya, sistem tetap melakukan entry saat indikator teknikal (skor) tinggi, namun pasar justru berbalik arah (false breakout).
*   **Tren Performa:** Blok #101-#110 menunjukkan performa terbaik (100% win), namun diikuti penurunan drastis pada blok #121-#123. Terjadi degradasi performa saat durasi tahan posisi meningkat drastis (rata-rata 24.14 menit), menandakan sistem tidak cocok untuk *holding* jangka menengah.

### 4. Saran Penyetelan Parameter
1.  **Implementasi Hard Stop-Loss Berbasis Waktu:** Tambahkan parameter *Time-Based Exit*. Jika posisi tidak mencapai TP dalam 15 menit, lakukan *close* paksa (apapun kondisinya) untuk menghindari kerugian besar yang sering terjadi di atas 15 menit.
2.  **Revisi Rasio Risk/Reward:** Ubah logika *cut profit* dari persentase (10-15%) menjadi berbasis *ATR Multiplier*. Saat ini, *cut profit* terlalu dini pada tren yang kuat, sehingga potensi *profit* maksimal tidak tercapai.
3.  **Filter Volatilitas (Filter Skor):** Karena pola *rugi_skor_tinggi_ge_75* dominan, naikkan ambang batas *entry* dari 75 menjadi 85 untuk XAUUSD. Kurangi frekuensi entry untuk memprioritaskan kualitas sinyal di atas kuantitas.