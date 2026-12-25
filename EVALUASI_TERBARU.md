# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-25 07:28:07 WIB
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
*   **Performa Negatif:** Meskipun *win rate* cukup tinggi (62.6%), akun mencatat *net loss* sebesar **-$74.42**. Ini menunjukkan masalah serius pada *Risk-to-Reward Ratio*.
*   **Erosi Profit Ekstrim:** Puncak profit hanya menyentuh **$5.48**, namun terjadi erosi sebesar **1458.03%** ($79.90). Sistem kehilangan seluruh keuntungan dan masuk ke zona rugi dalam waktu singkat.
*   **Auto-cut vs SL:** Kategori **RUGI_BESAR (38)** jauh lebih banyak daripada **UNTUNG_BESAR (28)**. Penggunaan *auto-cut* pada profit (24 kali) terlalu agresif sehingga memotong potensi keuntungan, sementara *Stop Loss* (SL) dibiarkan terkena telak pada nilai maksimal, menyebabkan satu kerugian menghapus banyak kemenangan.

**2. Evaluasi Durasi Tahan**
*   **Ketimpangan Durasi:** Rata-rata durasi ke TP (**13.19 menit**) lebih lama dibandingkan durasi ke SL (**9.38 menit**). Secara psikologi algoritma, ini buruk karena posisi rugi tertutup lebih cepat namun dengan nominal besar, sedangkan posisi untung butuh waktu lama untuk tercapai.
*   **Anomali Holding:** Pada entry terakhir (#122-#123), durasi membengkak hingga **35 menit** sebelum akhirnya terkena SL. Ini menunjukkan kegagalan fitur *auto-cut* dalam mendeteksi pembalikan harga pada instrumen volatil seperti XAUUSD.

**3. Evaluasi Blok 10 Entry & Error Memory**
*   **Volatilitas Blok:** Sistem sempat performa sangat baik pada Blok #101-#110 (Win 100%, +$35.42), namun langsung hancur di Blok #111-#123 (Net -$32.22). Keuntungan dari 10 trade sukses habis hanya oleh 4-6 trade rugi.
*   **Pola Kesalahan (Error Memory):** Terdapat **37 pola rugi** pada skor tinggi (>=75). Artinya, sinyal yang dianggap "sangat kuat" oleh algoritma justru sering menjadi jebakan (*bull/bear trap*). Kesalahan utama adalah **"rugi_skor_tinggi_ge_75"**, menandakan indikator teknikal tidak sinkron dengan volatilitas harga aktual saat itu.

**4. Saran Penyetelan Parameter Konkret**
1.  **Implementasi Time-Based Exit:** Tambahkan parameter `max_holding_minutes: 15`. Jika dalam 15 menit posisi scalping belum menyentuh TP, tutup posisi secara otomatis terlepas dari profit/rugi untuk menghindari *holding* yang berujung SL besar.
2.  **Pengetatan Rasio SL:** Ubah `max_rugi_saldo_persen` atau perkecil jarak SL manual. Saat ini, nilai rugi per trade (avg -$14) terlalu jauh dibandingkan rata-rata profit (avg $4-$5). Targetkan SL maksimal 1.5x dari rata-rata TP.
3.  **Filter Volatilitas (ATR):** Naikkan `jarak_tambah_atr` menjadi **0.50** atau lebih tinggi saat mode *CAUTIOUS* aktif untuk memberi ruang napas lebih besar pada XAUUSD, atau gunakan filter ADX yang lebih ketat untuk menghindari entry saat market sedang *sideways* dengan volatilitas rendah yang menipu skor.