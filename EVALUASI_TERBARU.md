# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-29 10:49:40 WIB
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
*   **Performa Net:** Sistem mengalami kerugian bersih **-$74.42** meskipun memiliki *Win Rate* cukup tinggi (**62.6%**). Ini menunjukkan masalah serius pada *Risk-to-Reward Ratio*.
*   **Erosi Profit:** Puncak profit hanya menyentuh **$5.48**, namun terjadi erosi sebesar **1458.03%** ($79.9). Sistem kehilangan seluruh keuntungan dan modal tambahan dalam waktu singkat.
*   **Auto-cut vs SL:** Mekanisme *auto-cut* (10-15%) berhasil mengamankan 24 trade untung, namun **38 RUGI_BESAR** (mayoritas via `SL_HIT`) menghancurkan akun. Nilai rata-rata SL (misal: -$14) jauh lebih besar daripada rata-rata TP (misal: $4-$6), sehingga satu kerugian menghapus tiga kemenangan.

### 2. Evaluasi Durasi Tahan
*   **Kecepatan SL:** Rata-rata durasi ke SL (**9.38 menit**) lebih cepat daripada ke TP (**13.19 menit**). Ini mengindikasikan harga bergerak agresif melawan posisi segera setelah entry dilakukan.
*   **Auto-cut Efisiensi:** Durasi *auto-cut* tanpa TP/SL sangat singkat (**2.9 menit**). Hal ini baik untuk efisiensi modal, namun pada blok terakhir (Entry #121-#123), durasi tahan membengkak hingga **24-35 menit** yang berakhir dengan `SL_HIT` fatal.

### 3. Evaluasi Blok Entry & Pola Kesalahan
*   **Analisis Blok:** Sistem sempat sangat perform di Blok #31-#50 dan #101-#110 (Win Rate 90-100%). Namun, kehancuran terjadi di Blok #111-#123 di mana kerugian beruntun dengan nominal besar muncul.
*   **Pola Error (error_memory):** 
    *   **Signal Trap:** Terdapat **37 trade rugi** yang memiliki skor tinggi (>=75). Artinya, sinyal teknikal yang dianggap "sangat kuat" oleh bot justru menjadi jebakan (*bull/bear trap*).
    *   **Holding Error:** 10 trade rugi ditahan lebih dari 10 menit, melanggar prinsip scalping cepat dan memperbesar risiko terkena SL penuh.

### 4. Saran Penyetelan Parameter Konkret
1.  **Perketat Rasio SL:** Kurangi jarak `Stop Loss` agar maksimal kerugian per trade tidak melebihi 1.5x dari rata-rata `cut_profit`. Jika target profit $5, SL tidak boleh lebih dari $7.5.
2.  **Filter Volatilitas (ATR):** Naikkan `min_probabilitas` ke **75%** dan gunakan filter ATR yang lebih ketat pada M15 untuk menghindari entry saat market sedang *sideways* jenuh yang sering memicu sinyal palsu ber-skor tinggi.
3.  **Time-Based Exit:** Tambahkan parameter `max_holding_time_minutes: 15`. Jika dalam 15 menit trade tidak menyentuh TP atau *auto-cut* profit, tutup posisi secara paksa untuk menghindari *holding* rugi yang lama seperti pada entry terakhir.