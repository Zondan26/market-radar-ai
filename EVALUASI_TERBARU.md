# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-07 08:22:15 WIB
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
Berikut adalah evaluasi performa riset scalping otomatis berdasarkan data yang disajikan:

---

### 1. Evaluasi Profit vs Rugi
* **Kinerja Asimetris (RRR Rusak):** Kendati *win rate* tampak solid di angka **62.6%** (77 menang vs 46 kalah), hasil akhir justru membukukan kerugian bersih **-$74.42**. Hal ini disebabkan oleh ketimpangan tajam antara besaran profit dan loss (38 `RUGI_BESAR` vs 28 `UNTUNG_BESAR`).
* **Puncak Profit & Erosi:** Puncak profit akun (*peak*) hanya mencapai **+$5.48**, sebelum akhirnya mengalami erosi modal ekstrem sebesar **-$79.90 (1458.03%)**, yang secara otomatis mengaktifkan fitur rem tangan 30%.
* **Auto-Cut vs SL:** Sistem mengidap bias keluar prematur saat untung tetapi pasif saat rugi. Ada **24 trade `CUT_UNTUNG_TIDAK_STABIL`** (profit dipotong cepat di rentang +$4 hingga +$8), namun tercatat **0 trade `CUT_RUGI_TIDAK_STABIL`**. Posisi rugi dibiarkan menyentuh *hard SL* (rata-rata loss -$11 hingga -$14.5 per entri), sehingga satu kali loss menghapus akumulasi 2–3 trade profit.

---

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke Auto-Cut (2.90 menit):** Sangat agresif mengunci profit kecil/sedang begitu target basket atau ADX tercapai, membatasi potensi keuntungan posisi untuk berkembang menuju rasio *risk-to-reward* yang sehat.
* **Ke TP (13.19 menit) vs SL (9.38 menit):** Rata-rata durasi mencapai target TP lebih lama dibandingkan rata-rata terbentur SL. 
* **Anomali Durasi Rugi:** Data entri terakhir (#121–#123) menunjukkan lonjakan durasi hingga **35 menit** sebelum terkena SL. Tidak adanya mekanisme *time-stop* atau pemotongan kerugian lebih awal saat arah harga berbalik membuat posisi mengambang (*floating loss*) terlalu lama dan berakhir dengan kerugian maksimal.

---

###