# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-25 21:25:49 WIB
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
Berikut adalah analisis evaluasi riset scalping otomatis berdasarkan data:

**1. Evaluasi Profit vs Rugi**
*   **Performa:** Dari 123 *trade*, tingkat kemenangan (*win rate*) cukup baik di angka 62.6% (77 WIN / 46 LOSS). Namun, secara finansial menghasilkan *net profit* negatif sebesar **-$74.42**.
*   **Peak & Erosi:** Puncak profit (*peak profit*) tercatat sangat rendah di $5.48 dengan tingkat erosi yang masif sebesar **1,458.03%** ($79.9), memicu aktifnya rem tangan 30%.
*   **Auto-Cut vs SL:** Kategori kerugian didominasi oleh **RUGI_BESAR (38 trade)** akibat tersangkut *Stop Loss* (SL) dengan nominal besar per trade (-$11 s/d -$14), jauh menggerus akumulasi profit kecil dari *auto-cut*.

**2. Evaluasi Durasi Tahan**
*   Rata-rata durasi menuju TP adalah **13.19 menit** dan SL **9.38 menit**, sedangkan *auto-cut* tanpa TP/SL jauh lebih cepat di **2.9 menit**. 
*   *Trade* yang kalah di akhir sesi (seperti entry #122 dan #123) menunjukkan durasi tahan yang berbahaya (>35 menit), mengindikasikan sistem gagal memotong kerugian lebih awal saat arah tren berubah.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal (#31-#50) sangat profitabel, namun performa merosot tajam pada blok akhir (#61 hingga #123), terutama blok penutup (#121-#123) yang mencatat rugi besar dan durasi panjang.
*   **Error Memory:** Dominasi kesalahan tercatat pada kategori `rugi_skor_tinggi_ge_75` (37 kejadian). Ironisnya, sistem sering masuk posisi dengan skor tinggi (skor M5/M15 80-100) namun tetap berujung pada SL besar karena volatilitas XAUUSD.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Risk-to-Reward (R:R) & Maksimal SL:** Batasi besaran kerugian per *trade* (maksimal setara dengan target *auto-cut* profit 10-15%) agar 1 kali kena SL tidak menghapus 3-4 kali profit *auto-cut*.
2.  **Kurangi Durasi Maksimal Hold (*Time-based Stop*):** Tambahkan aturan *auto-cut* berbasis waktu (misal: jika posisi tidak bergerak ke target dalam 7-10 menit, wajib tutup) untuk mencegah kasus *holding* >35 menit yang berujung `RUGI_BESAR`.
3.  **Evaluasi Ulang Filter Skor Tinggi:** Karena mayoritas rugi terjadi pada skor $\ge 75$, tingkatkan ambang batas probabilitas minimum (`min_probabilitas`) dari 63% menjadi >70% dan pastikan konfirmasi arah tren M15 lebih ketat pada XAUUSD.