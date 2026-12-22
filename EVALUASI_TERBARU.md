# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-22 22:10:43 WIB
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
*   **Performa Netral-Negatif:** Meskipun *win rate* mencapai 62.6% (77 win / 46 loss), hasil akhir adalah **Net Profit -$74.42**. Ini menunjukkan anomali pada *Risk-to-Reward Ratio*.
*   **Erosi Profit:** Puncak profit (*Peak*) hanya menyentuh **$5.48**, namun terjadi erosi masif sebesar **1458.03%**. Sistem kehilangan seluruh keuntungan dan masuk ke zona rugi dalam waktu singkat.
*   **Auto-cut vs SL:** Fitur *Profit Cut 10-15%* berhasil mengamankan profit kecil ($4 - $11), namun **SL Hit** jauh lebih besar (rata-rata -$14). Sistem memotong keuntungan terlalu dini sementara membiarkan kerugian menghantam batas SL maksimal.

**2. Evaluasi Durasi Tahan**
*   **Kecepatan SL:** Rata-rata durasi ke SL (**9.38 menit**) lebih cepat dibandingkan ke TP (**13.19 menit**). Ini mengindikasikan volatilitas XAUUSD seringkali melawan posisi segera setelah *entry*.
*   **Auto-cut Efisien:** Durasi *auto-cut* tanpa TP/SL sangat singkat (**2.9 menit**). Hal ini membantu mengurangi paparan risiko pada kondisi tidak stabil, namun jika terlalu sering, sistem tidak memberi ruang bagi harga untuk mencapai target TP yang lebih besar.

**3. Evaluasi Blok 10 Entry & Error Memory**
*   **Analisis Blok:** Terjadi fluktuasi ekstrem. Blok #101-#110 mencatat kemenangan 100% (+$35.42), namun langsung hancur di blok terakhir #121-#123 (-$24.44 hanya dari 3 trade). Ini adalah pola *revenge market* atau pembalikan tren tajam.
*   **Pola Kesalahan (Error Memory):** Ditemukan **37 kasus rugi** pada skor tinggi (>=75). Ini adalah "Signal Overconfidence"; sistem merasa sinyal sangat kuat (skor 80-100), namun gagal total. 
*   **Rugi Tahan Lama:** Terdapat 10 trade rugi yang ditahan >10 menit, yang mayoritas berakhir menjadi `RUGI_BESAR`.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat SL Dinamis:** Ubah SL agar tidak statis. Gunakan `Trailing Stop` yang aktif setelah profit mencapai 5% untuk mencegah trade yang sudah untung berbalik menjadi `RUGI_BESAR`.
2.  **Naikkan Ambang Filter:** Karena 37 kekalahan terjadi pada skor >=75, naikkan `min_probabilitas` menjadi **70% atau 75%** dan wajibkan `wajib_kompak_m15` untuk memfilter *noise* pada M5.
3.  **Evaluasi Rasio Cut-Profit:** Jika *Profit Cut* dibatasi di 10-15%, maka SL maksimal secara nominal tidak boleh lebih dari 1.5x rata-rata *Profit Cut*. Turunkan `max_rugi_saldo_persen` atau perketat jarak SL berdasarkan ATR yang lebih rendah (misal: ATR 0.25) untuk menyeimbangkan *Risk-to-Reward*.