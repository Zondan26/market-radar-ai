# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-04 14:28:04 WIB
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
Meskipun *win rate* mencapai **62.6%**, sistem mencatat **Net Profit negatif (-$74.42)**. Hal ini disebabkan oleh ketimpangan risiko: jumlah **RUGI_BESAR (38)** jauh melampaui **UNTUNG_BESAR (28)**. Puncak profit hanya menyentuh **$5.48**, namun mengalami erosi ekstrem sebesar **1458.03%**. Strategi *auto-cut* profit 10%-15% berhasil mengamankan cuan kecil, namun tidak berdaya melawan hantaman *Stop Loss* (SL) yang nilainya jauh lebih besar daripada rata-rata kemenangan.

**2. Evaluasi Durasi Tahan**
Terdapat anomali pada durasi: rata-rata **ke SL (9.38 menit)** lebih cepat dibandingkan **ke TP (13.19 menit)**. Ini mengindikasikan bahwa saat market melawan arus, harga bergerak sangat agresif menyentuh SL. Sementara itu, *auto-cut* tanpa TP/SL bekerja sangat cepat (**2.9 menit**), yang menunjukkan fungsi pengaman "unstable" sudah bekerja, namun frekuensi SL yang terkena lebih dulu tetap menjadi beban utama akun.

**3. Evaluasi Blok Entry dan Error Memory**
*   **Performa Blok:** Sistem sempat menunjukkan performa impresif pada Blok #101-#110 (Win 100%, Net +$35.42), namun langsung hancur di Blok #111-#123 (Net -$32.22).
*   **Pola Kesalahan:** Ditemukan **37 pola rugi pada skor tinggi (>=75)**. Ini adalah *blind spot* fatal; sistem merasa sangat percaya diri (skor M5/M15 tinggi) namun justru masuk di ujung tren atau saat *reversal* tajam. Kesalahan ini berulang karena sistem tidak mendeteksi pelemahan momentum meskipun skor teknikal masih terlihat "bagus".

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Filter Skor & Volatilitas:** Naikkan `min_probabilitas` menjadi **75%** dan naikkan `jarak_tambah_atr` ke **0.45** untuk menghindari entri saat market sedang "overextended" atau terlalu volatil.
2.  **Rasio Risk/Reward Dinamis:** Turunkan nilai SL absolut atau implementasikan **Trailing Stop** yang aktif setelah profit mencapai 5%, guna mencegah posisi yang sudah untung berbalik menjadi *RUGI_BESAR*.
3.  **Mekanisme Cooling Down:** Ubah `balance_drop_pause_pct` menjadi lebih ketat, yakni **5%** (dari sebelumnya 10%). Jika saldo turun 5% dari puncak, sistem wajib berhenti total selama 2 jam untuk menghindari *streak rugi* di kondisi market yang tidak sesuai algoritma.