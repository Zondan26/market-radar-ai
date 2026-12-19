# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-20 03:43:48 WIB
- **Koneksi Gemini API:** `TERSAMBUNG` — Berhasil terhubung ke Gemini API (models/gemini-flash-latest) | models=[models/gemini-2.5-flash-preview-tts, models/gemini-2.5-pro-preview-tts, models/gemma-4-26b-a4b-it, models/gemma-4-31b-it, models/gemini-flash-latest, models/gemini-flash-lite-latest].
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
Berikut adalah ringkasan analisis evaluasi riset scalping otomatis berdasarkan data yang disajikan:

### 1. Evaluasi Profit vs Rugi
* **Kinerja Asimetris:** Meskipun *Win Rate* tinggi (**62.6%**, 77 menang / 46 rugi), hasil akhir membukukan rugi bersih **-$74.42**. Ini terjadi karena ketimpangan rasio *Risk-to-Reward* (RR); frekuensi **RUGI_BESAR (38 kali)** menenggelamkan **UNTUNG_BESAR (28 kali)** dan **UNTUNG_KECIL (25 kali)**.
* **Puncak Profit & Erosi:** Puncak profit sangat rendah (**$5.48**), mengalami erosi ekstrem sebesar **$79.90 (1458.03%)**, yang secara otomatis memicu status *rem tangan 30%*.
* **Auto-Cut vs SL:** Fitur auto-cut profit (`PROFIT_CUT_10_15_PCT`, basket, ADX) memotong kemenangan terlalu dini dengan rentang hasil rata-rata **+$1.00 s.d. +$6.00** per posisi. Sebaliknya, posisi yang terkena *full Stop Loss (SL)* menderita kerugian masif **-$11.44 s.d. -$14.54** per entri (lot 0.01). Rasio keuntungan vs risiko berada di kisaran ~1:3 terbalik.

### 2. Evaluasi Durasi Tahan (Holding Duration)
* **Ke TP:** Rata-rata **13.19 menit** (sesuai horizon scalping M5-M15).
* **Ke Auto-Cut:** Sangat cepat, rata-rata **2.9 menit** (bahkan beberapa trade hanya 10–90 detik). Sistem terlalu agresif mengunci profit remah.
* **Ke SL:** Rata-rata **9.38 menit**, namun data historis terbaru (#122–#123) menunjukkan anomali tahan rugi ekstrem hingga **>35 menit** (2.100+ detik). Posisi rugi dibiarkan mengambang jauh lebih lama daripada eksekusi cut-profit, memperbesar nilai kerugian.

### 3. Evaluasi Blok 10 Entry & Error Memory
* **Dinamika Blok:** Performa sangat berfluktuasi. Blok #101–#110 mencatatkan hasil sempurna (10 win / 0 loss, **+$35.42**), namun langsung terhapus total oleh Blok #111–#120 (**-$7.78**) dan Blok #121–#123 (**-$24.44**