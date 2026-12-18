# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-18 08:52:25 WIB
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
*   **Performa Netral-Negatif:** Meskipun *win rate* cukup tinggi (62.6%), sistem mencatat kerugian bersih **-$74.42**.
*   **Erosi Profit Ekstrim:** Puncak profit hanya mencapai **$5.48**, namun terjadi erosi sebesar **1458.03% ($79.9)**. Ini menunjukkan sistem tidak mampu mempertahankan keuntungan dan mengalami *drawdown* dalam yang menghabiskan modal.
*   **Auto-cut vs SL:** Fitur *auto-cut* (10-15%) berhasil mengamankan 24 trade, namun jumlah **Rugi Besar (38)** jauh melampaui **Untung Besar (28)**. Nilai rata-rata SL (sekitar -$11 s/d -$14) jauh lebih besar daripada rata-rata TP/Auto-cut ($4 s/d $8), menyebabkan *Risk-to-Reward Ratio* yang buruk.

**2. Evaluasi Durasi Tahan**
*   **Kecepatan SL:** Rata-rata durasi ke **SL (9.38 menit)** lebih cepat dibandingkan ke **TP (13.19 menit)**. Hal ini mengindikasikan entri sering melawan arus volatilitas tinggi (khususnya XAUUSD).
*   **Efisiensi Auto-cut:** Durasi *auto-cut* sangat singkat (**2.9 menit**). Ini efektif untuk gaya scalping, namun seringkali memotong posisi yang sebenarnya masih memiliki potensi jika melihat durasi TP yang lebih lama.

**3. Evaluasi Blok Entry & Pola Kesalahan**
*   **Inkonsistensi Blok:** Sistem sempat sangat perform pada Blok #101-#110 (Win 100%, +$35.42), namun langsung hancur di Blok #111-#123 (Net -$32.22) karena rentetan SL beruntun.
*   **Pola Error (High Score Trap):** Ditemukan 37 kejadian **rugi pada skor tinggi (>=75)**. Ini berarti sinyal teknikal yang terlihat "sempurna" justru menjadi jebakan (*fakeout*).
*   **Holding Error:** Terdapat 10 posisi rugi yang ditahan lebih dari 10 menit, yang seharusnya sudah ditutup lebih awal untuk membatasi erosi.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Rasio SL:** Kurangi jarak SL atau gunakan *Trailing Stop* yang lebih agresif. Jangan biarkan satu SL menghapus profit dari 3-4 kali *win*. Targetkan maksimal SL setara dengan 1.5x rata-rata *auto-cut profit*.
2.  **Filter Volatilitas (ATR):** Tingkatkan `jarak_tambah_atr` menjadi **0.45 - 0.50** untuk XAUUSD guna menghindari *noise* pasar saat skor teknikal tinggi namun harga bergerak liar.
3.  **Optimasi Jeda (Pause):** Ubah `balance_drop_pause_pct` menjadi **5%** (dari sebelumnya 10%). Dengan erosi mencapai 1458%, sistem harus berhenti lebih cepat saat mendeteksi anomali pasar agar modal tidak terkuras habis dalam satu sesi.