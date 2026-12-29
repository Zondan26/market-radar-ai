# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-30 02:25:30 WIB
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
Berikut adalah evaluasi singkat, padat, dan tuntas dari sistem riset scalping otomatis:

**1. Evaluasi Profit vs Rugi**
*   **Performa Net:** Net profit berada di zona merah (`-$74.42`) dengan total 123 trade (Win Rate 62.6%, 77 Win, 46 Loss). 
*   **Puncak Profit & Erosi:** Peak profit tercatat di `$5.48`, namun mengalami erosi masif sebesar `1458.03%` (`-$79.9`). 
*   **Auto-Cut vs SL:** Fitur auto-cut (`PROFIT_CUT_10_15_PCT`) sering memicu cut profit tidak stabil (24 trade), tetapi gagal membendung kerugian besar saat tren berbalik. Dominasi 38 trade `RUGI_BESAR` menunjukkan bahwa *Stop Loss* (SL) memakan porsi kerugian yang lebih dalam dan merusak akumulasi profit kecil-menengah sebelumnya.

**2. Evaluasi Durasi Tahan**
*   **Ke TP:** Rata-rata durasi `13.19 menit`, menunjukkan TP cukup optimal ketika kondisi tren searah.
*   **Ke SL:** Rata-rata durasi `9.38 menit`, mengindikasikan posisi rugi dibiarkan terlalu lama bertahan di pasar (terutama terlihat pada entry akhir yang mencapai >35 menit), melanggar prinsip dasar scalping cepat.
*   **Auto-Cut:** Rata-rata durasi sangat cepat (`2.9 menit`), yang efektif memotong posisi bising namun belum mampu mengimbangi lebar jarak SL.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Sempat stabil di Entry #31-#50 (profit konsisten), namun performa terjun bebas mulai blok Entry #51 hingga #123, di mana mayoritas blok ditutup dengan *net loss* yang dalam (puncak terburuk di blok #61-#70 dan akhir sesi).
*   **Pola Kesalahan (`error_memory`):** Didominasi oleh kategori `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Artinya, sistem sering masuk pada sinyal dengan skor tinggi palsu dan gagal keluar lebih awal ketika volatilitas XAUUSD berbalik arah.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Durasi Maksimum (Time-based Stop):** Tambahkan aturan * hard time stop* maksimal 5 menit untuk scalping M5. Jika posisi belum menyentuh TP/SL dalam 5 menit, lakukan auto-close untuk menghindari jebakan tren reversal yang memperbesar durasi rugi.
2.  **Optimalkan Jarak Stop Loss (SL):** Persempit jarak SL atau tingkatkan sensitivitas *trailing stop* untuk XAUUSD guna mencegah kategori `RUGI_BESAR` menggerus saldo secara drastis.
3.  **Tingkatkan Filter Skor & Konfirmasi M15:** Naikkan `min_probabilitas` dari 63% menjadi minimal 70-75% dan pastikan validasi `wajib_kompak_m15` lebih ketat untuk memangkas entri "skor tinggi" palsu yang berujung kerugian besar.