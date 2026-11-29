# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-11-29 16:39:35 WIB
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
**1. Evaluasi Profit vs Rugi**
*   **Performa Keseluruhan:** Meskipun *win rate* tinggi (62.6% dari 123 *trade*), sistem mencatatkan *net profit* negatif sebesar **$-74.42**. 
*   **Puncak & Erosi Profit:** *Peak profit* tercatat di **$5.48**, namun mengalami erosi masif sebesar **$79.9** atau setara dengan **1458.03%**. Hal ini mengindikasikan bahwa profit kecil yang terkumpul habis tersapu oleh sedikit *trade* rugi besar.
*   **Auto-Cut vs SL:** Kategori `RUGI_BESAR` mendominasi (38 *trade*), jauh melampaui `RUGI_KECIL` (8 *trade*). *Stop Loss* (SL) gagal membatasi risiko secara efektif, sementara sistem *auto-cut* tidak stabil pada beberapa posisi profit (24 *trade* terdeteksi di kategori ini).

**2. Evaluasi Durasi Tahan (TP, SL, Auto-Cut)**
*   **Ke TP:** Rata-rata durasi **13.19 menit**, menunjukkan posisi yang menuju target membutuhkan waktu lebih panjang.
*   **Ke SL:** Rata-rata durasi **9.38 menit**, menandakan posisi rugi dibiarkan terlalu lama di pasar alih-alih dipotong cepat (*let losses run*).
*   **Auto-Cut:** Rata-rata durasi sangat cepat di **2.9 menit**, yang menunjukkan eksekusi sistem cukup responsif pada kondisi tertentu, namun belum konsisten mencegah pelebaran kerugian.

**3. Evaluasi Blok 10 Entry & Pola Kesalahan**
*   **Blok Entry:** Performa sangat fluktuatif. Blok awal hingga tengah sempat stabil (misal: Entry #101-#110 profit $35.42), namun hancur pada blok-blok akhir seperti #61-#70 ($-26.55) dan #121-#123 ($-24.44 dengan durasi membengkak hingga 35 menit).
*   **Pola Kesalahan (*Error Memory*):** Didominasi oleh `rugi_skor_tinggi_ge_75` (37 kejadian) dan `rugi_tahan_lama_ge_10_menit` (10 kejadian). Ini membuktikan bahwa skor sinyal tinggi (M5/M15) tidak menjamin keamanan jika volatilitas XAUUSD berbalik arah dan posisi dibiarkan tanpa proteksi ketat.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat *Stop Loss* Waktu & Pips:** Turunkan batas maksimal durasi tahan rugi (*timeout cut*). Jika posisi tidak bergerak sesuai arah dalam 5–7 menit, paksa sistem untuk *cut loss* otomatis guna menghindari kategori `RUGI_BESAR`.
2.  **Ketat pada *Trailing Stop* / *Smart Early TP*:** Ubah parameter `cut_profit_min_pct` menjadi lebih agresif (misal: kunci profit lebih cepat di kisaran 5-8%) mengingat karakteristik XAUUSD yang cepat berbalik arah dari *peak profit*.
3.  **Naikkan Ambang Batas Sinyal (*Min Probabilitas*):** Karena pola `rugi_skor_tinggi_ge_75` mendominasi, naikkan syarat `min_probabilitas` dari 63% menjadi ≥70% dan pastikan filter ATR lebih sensitif untuk menyaring *noise* pada timeframe M5.