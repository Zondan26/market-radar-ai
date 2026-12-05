# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-05 11:34:18 WIB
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

### 1. Evaluasi Profit vs Rugi
*   **Performa Negatif:** Meskipun *win rate* mencapai **62.6%** (77 win dari 123 trade), hasil akhir adalah **Net Profit -$74.42**. Ini menunjukkan masalah serius pada *Risk-to-Reward Ratio*.
*   **Erosi Profit:** Puncak profit (*peak*) hanya menyentuh **$5.48**, namun terjadi erosi sebesar **1458.03%** hingga saldo minus. Rem tangan 30% aktif, namun tidak mampu menahan laju kerugian karena besarnya nilai tiap kekalahan.
*   **Auto-cut vs SL:** Strategi *Cut Profit 10%-15%* berhasil mengamankan 24 trade, namun kategori **RUGI_BESAR (38 trade)** jauh lebih dominan daripada **UNTUNG_BESAR (28 trade)**. Nilai SL (rata-rata -$11 s/d -$14) jauh lebih besar dibanding rata-rata TP ($4 s/d $6), sehingga satu kekalahan menghapus keuntungan dari 3-4 kemenangan.

### 2. Evaluasi Durasi Tahan
*   **Kecepatan SL:** Rata-rata durasi ke **SL (9.38 menit)** lebih cepat dibandingkan ke **TP (13.19 menit)**. Ini mengindikasikan harga bergerak melawan posisi dengan agresif segera setelah entry.
*   **Auto-cut Efisien:** Durasi *auto-cut* tanpa TP/SL sangat singkat (**2.9 menit**). Hal ini menunjukkan fitur *unstable cut* bekerja dengan baik untuk keluar dari market yang tidak menentu, namun tidak cukup untuk menutupi kerugian dari SL yang terkena telak.

### 3. Evaluasi Blok Entry & Error Memory
*   **Anomali Blok:** Terjadi volatilitas performa yang ekstrem. Blok **#101-#110** mencatat *win rate* **100%** (Net +$35.42), namun langsung hancur di blok **#111-#123** dengan kerugian beruntun (Net -$32.22).
*   **Pola Kesalahan (Error Memory):** Terdapat **37 pola rugi** pada skor tinggi (>=75). Ini adalah *false signal* yang kritikal; sistem merasa sangat percaya diri (skor tinggi) pada kondisi market yang justru sedang berbalik arah (reversal).
*   **Holding Time:** Pada blok terakhir (#121-#123), durasi tahan membengkak hingga **24.14 menit**, yang berakhir pada *SL Hit* massal. Ini menunjukkan kegagalan sistem dalam mendeteksi perubahan tren di M5/M15 secara cepat.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Rasio SL:** Ubah parameter SL agar maksimal 1.5x dari rata-rata *Cut Profit*. Jika target profit adalah $5, maka SL tidak boleh lebih dari **$7.5** (saat ini mencapai $14).
2.  **Filter Skor & ATR:** Karena 37 kekalahan terjadi pada skor >=75, naikkan `min_probabilitas` menjadi **70%** dan tambahkan filter volatilitas. Jangan entry jika ATR di M15 terlalu rendah (sideways) atau terlalu tinggi (news/spike).
3.  **Optimasi Pause Balance:** Turunkan `balance_drop_pause_pct` dari 10% menjadi **5%**. Mengingat erosi profit yang sangat cepat, jeda 1 jam harus dipicu lebih awal untuk mencegah *streak loss* yang menghabiskan saldo dalam satu sesi volatilitas tinggi.