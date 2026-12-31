# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-31 16:40:12 WIB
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
Berikut adalah hasil analisis dan evaluasi riset scalping otomatis berdasarkan data yang disajikan:

---

### 1. Evaluasi Profit vs Rugi
* **Kinerja Asimetris (Risk-Reward Terbalik):** Meskipun *win rate* tinggi mencapai **62,6%** (77 menang vs 46 kalah), hasil akhir mengalami kerugian bersih **-$74,42**. Hal ini disebabkan oleh dominasi **RUGI_BESAR (38 kali)** dengan rata-rata nilai SL -$11,00 s.d. -$14,50 per trade, berbanding terbalik dengan rata-rata *take profit* atau *profit cut* yang hanya berkisar $0,30 s.d. $5,00.
* **Puncak dan Erosi Saldo:** Puncak profit (*peak*) yang sangat rendah (**+$5,48**) langsung terkuras habis dengan erosi mencapai **$79,90 (1.458,03%)**. Penurunan ekstrem ini secara tepat memicu sistem proteksi `rem_tangan_30pct_aktif: true`.
* **Auto-Cut vs SL:** Mekanisme *auto-cut* bekerja agresif dan efektif memangkas posisi untung secara dini (`PROFIT_CUT_10_15_PCT` & `ADX_HIGH_30PCT_PROFIT_CUT` sebanyak 24 kali), namun sistem sama sekali tidak memiliki proteksi cut rugi dinamis (`CUT_RUGI_TIDAK_STABIL: 0`). Seluruh posisi rugi dibiarkan menghantam *hard stop loss* (`SL_HIT`).

---

### 2. Evaluasi Durasi Tahan Posisi
* **Rata-rata Durasi:**
  * **Auto-Cut (Tanpa TP/SL):** **2,90 menit** — Menunjukkan eksekusi pengamanan profit berjalan sangat cepat dan sesuai kaidah scalping.
  * **Hit TP:** **13,19 menit** — Membutuhkan waktu lebih lama untuk mencapai target penuh.
  * **Hit SL:** **9,38 menit** — Posisi rugi ditahan rata-rata 3x lebih lama dibanding eksekusi auto-cut profit.
* **Anomali Durasi Akhir:** Terjadi fenomena *holding loss* ekstrem pada posisi akhir (Entry #122 & #123) dengan durasi tahan mencapai **~35,5 menit**. Ini menandakan bot terjebak pada posisi melawan tren/sideways panjang sebelum akhirnya terkena SL penuh.

---

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Performa Siklikal Per Blok:**
  * Performa konsisten hanya bertahan sesaat: Blok #31–#50 dan Blok #101–#110 sangat solid (Blok 101–110 mencatat *win rate* 100%, +$35,42).
  * Namun, setiap kali pasar berbalik (Blok #51–#70 dan #111–#123), kerugian langsung menghapus seluruh akumulasi profit akibat akumulasi *SL_HIT* beruntun (misal Entry #114, #115, #117, #118 berturut-turut).
* **Pola Kesalahan Dominan (`error_memory`):**
  * **`rugi_skor_tinggi_ge_75` (37 kali):** Sinyal berkategori prima (skor M5 & M15 bernilai 80–100) justru menjadi penyumbang rugi terbesar. Terjadi bias indikator (*false breakout* / *lagging indicator*) di mana skor tinggi memicu entry searah (mayoritas *SELL* beruntun di XAUUSD) tepat saat tren berbalik naik.
  * **`rugi_tahan_lama_ge_10_menit` (10