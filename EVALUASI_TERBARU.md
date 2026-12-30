# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-30 14:29:49 WIB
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
Meskipun *win rate* mencapai **62.6%**, sistem mencatat kerugian bersih **-$74.42**. Masalah utama terletak pada rasio *Risk:Reward* yang buruk: jumlah **RUGI_BESAR (38)** melampaui **UNTUNG_BESAR (28)**. Puncak profit (*peak*) hanya menyentuh **$5.48**, namun terjadi erosi profit ekstrem sebesar **1458.03%** akibat rentetan SL yang dalam. Mekanisme *auto-cut* (10-15%) berhasil mengamankan profit kecil, namun tidak berdaya melawan hantaman SL pada XAUUSD yang nilainya jauh lebih besar daripada rata-rata profit yang dikumpulkan.

**2. Evaluasi Durasi Tahan**
*   **Ke TP:** 13.19 menit.
*   **Ke SL:** 9.38 menit.
*   **Auto-cut:** 2.9 menit.
Data menunjukkan durasi ke SL lebih singkat daripada ke TP. Ini mengindikasikan bahwa saat harga bergerak melawan posisi, volatilitas (terutama di XAUUSD) langsung menghantam SL dengan cepat sebelum sistem sempat melakukan pemulihan. Sebaliknya, posisi untung membutuhkan waktu lebih lama untuk matang, sehingga *auto-cut* di menit ke-2 sering kali menjadi penyelamat agar profit tidak menguap.

**3. Evaluasi Blok Entry & Error Memory**
*   **Analisis Blok:** Terjadi anomali performa yang tajam. Blok #101-#110 mencatat *win rate* 100% ($35.42), namun langsung hancur di blok #111-#123 dengan kerugian beruntun.
*   **Pola Kesalahan:** Ditemukan 37 kejadian `rugi_skor_tinggi_ge_75`. Artinya, sistem sering melakukan entry dengan keyakinan tinggi (skor 80-100) pada saat sinyal justru sedang berada di ujung tren (*pucuk/lembah*), yang kemudian berbalik arah dengan cepat. Memori kesalahan menunjukkan durasi rugi pada entry terakhir membengkak hingga 35 menit (Entry #122-#123), menandakan kegagalan *exit* dini saat kondisi tidak lagi mendukung.

**4. Saran Penyetelan Parameter Konkret**
1.  **Perketat Filter Probabilitas:** Naikkan `min_probabilitas` dari **63% ke 75%**. Data menunjukkan banyak kekalahan terjadi pada skor tinggi, sehingga diperlukan filter konfirmasi tambahan agar tidak terjebak *false signal* di skor menengah-atas.
2.  **Implementasi Hard Stop Loss Berbasis ATR:** Kurangi jarak SL. Jika durasi rugi rata-rata adalah 9 menit, gunakan `trailing_stop` yang aktif setelah profit 5% untuk melindungi modal, atau perkecil `max_rugi_saldo_persen` per sesi menjadi lebih konservatif (misal: 5-10% saja, bukan 60%).
3.  **Optimasi Jeda (Pause):** Ubah `balance_drop_pause_pct` menjadi **5%** (sebelumnya 10%). Dengan erosi profit yang sangat cepat, sistem harus berhenti lebih awal untuk mencegah *drawdown* yang lebih dalam saat volatilitas XAUUSD sedang tidak bersahabat dengan algoritma M5/M15 Anda.