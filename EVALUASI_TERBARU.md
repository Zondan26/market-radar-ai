# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-23 13:47:14 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-3-flash-preview) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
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

**1. Evaluasi Profit vs Rugi**
*   **Performa Netral-Negatif:** Meskipun *win rate* mencapai **62.6%** (77 win vs 46 loss), hasil akhir adalah **Net Profit -$74.42**. Ini menunjukkan adanya masalah fatal pada *Risk-to-Reward Ratio*.
*   **Erosi Profit:** Puncak profit sangat rendah (**$5.48**) dengan erosi mencapai **1458.03%**. Sistem kehilangan seluruh keuntungan dan masuk ke zona rugi dalam jumlah besar.
*   **Auto-cut vs SL:** Strategi *auto-cut* (10-15%) sering aktif, namun nilai profitnya (rata-rata $4-$8) tidak mampu menutupi hantaman **SL Hit** yang mencapai **-$11 hingga -$14** per posisi (terlihat pada entry #114-#123). Kategori **RUGI_BESAR (38)** jauh melampaui **UNTUNG_BESAR (28)**.

**2. Evaluasi Durasi Tahan**
*   **Ketimpangan Durasi:** Rata-rata durasi ke **TP (13.19 menit)** lebih lama dibandingkan ke **SL (9.38 menit)**. Dalam scalping, ini berbahaya karena market berbalik melawan posisi lebih cepat daripada menjangkau target profit.
*   **Efisiensi Auto-cut:** Durasi *auto-cut* tanpa TP/SL sangat singkat (**2.9 menit**). Ini menunjukkan fitur *basket profit* atau *unstable cut* bekerja cepat, namun sering kali memotong posisi terlalu dini sebelum mencapai potensi profit maksimal yang dibutuhkan untuk menutup kerugian SL.

**3. Evaluasi Blok 10 Entry & Error Memory**
*   **Anomali Blok:** Sistem sempat sangat perform pada Blok #101-#110 (Win 100%, Net +$35.42), namun hancur seketika di Blok #111-#123 (Net -$32.22). Keuntungan dari 10 trade sukses habis hanya oleh 4-6 trade rugi.
*   **Pola Kesalahan (Error Memory):** Terdeteksi **37 kejadian rugi** pada skor tinggi (>=75). Ini adalah indikasi *False Precision*; algoritma merasa sinyal sangat kuat (skor 80-100) padahal market sedang dalam kondisi pembalikan tajam atau volatilitas tinggi yang tidak sesuai dengan logika indikator saat ini.
*   **Holding Error:** Terdapat 10 posisi rugi yang ditahan >10 menit, yang berkontribusi pada kategori RUGI_BESAR.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Stop Loss (SL):** Ubah parameter SL agar maksimal kerugian per posisi tidak melebihi **$6.00 - $7.00** (asumsi lot 0.01). Saat ini SL terlalu lebar (~$14), sehingga satu kali rugi menghapus tiga kali profit.
2.  **Filter Volatilitas & Skor:** Tingkatkan `min_probabilitas` dari 63 ke **75** dan tambahkan filter ATR yang lebih ketat. Karena banyak rugi terjadi pada skor >=75, sistem membutuhkan konfirmasi tambahan (seperti volume atau korelasi M5/M15 yang lebih sinkron) sebelum entry.
3.  **Optimasi Early TP:** Aktifkan `smart_early_tp` dengan rasio lebih agresif atau turunkan `cut_profit_max_pct` menjadi **12%** untuk mengamankan profit lebih cepat saat volatilitas XAUUSD meningkat, guna menjaga konsistensi *equity curve*.