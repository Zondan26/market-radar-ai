# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-11 09:16:35 WIB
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
Berikut adalah laporan analisis evaluasi performa sistem scalping otomatis:

---

### 1. Evaluasi Profit vs Rugi
* **Anomali Kinerja:** Meskipun *win rate* mencapai **62.6%** (77 menang vs 46 kalah), hasil akhir justru membukukan **Net Loss -$74.42**. Terjadi ketimpangan *Risk-to-Reward Ratio* (RRR) yang sangat buruk.
* **Puncak Profit & Erosi:** Puncak performa (*peak profit*) hanya mencapai **$5.48** sebelum mengalami erosi ekstrem sebesar **-$79.90 (-1458.03%)**, yang secara otomatis memicu pengaktifan rem tangan drawdown (*rem_tangan_30pct_aktif*).
* **Auto-Cut vs Stop Loss (SL):** 
  * Eksekusi *Auto-Cut* (termasuk *Profit Cut 10-15%*, *Basket Cut*, dan *ADX Cut*) berhasil mengamankan profit rata-rata kecil berkisar **+$0.33 s.d. +$6.00** (beberapa tembus +$11.60).
  * Namun, proteksi rugi gagal menahan laju kerugian: tercatat **38 RUGI_BESAR** berbanding hanya 8 RUGI_KECIL. Setiap kali terkena `SL_HIT`, akun terpukul rata-rata **-$11.44 s.d. -$14.54** (setara 2–3x lipat rata-rata profit), menghapus akumulasi keuntungan secara masif.

---

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Ke TP:** Rata-rata **13.19 menit** (sesuai horizon M15).
* **Auto-Cut (Tanpa TP/SL):** Rata-rata sangat cepat, **2.90 menit**. Mayoritas *winning trade* keluar dalam rentang 10 detik s.d. 3 menit. Ini membuktikan logika *scalping momentum* bekerja sangat efisien saat pasar searah.
* **Ke SL:** Rata-rata **9.38 menit**, namun pada kasus ekstrem (Entry #122–#123) posisi tertahan hingga **>35 menit** sebelum terkena SL penuh. Durasi tahan posisi merugi yang dibiarkan terlalu lama terbukti menjadi penyebab utama pembengkakan kerugian.

---

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Dinamika Blok:** Terlihat pola siklus tajam (*boom-and-bust*). Blok awal (#31–#50) dan blok tengah (#101–#110) sangat konsisten profit (total +$69.02). Namun, saat terjadi pembalikan tren pada blok #51–#70 dan #111–#123, sistem mengalami kerugian beruntun (*streak loss*) yang memotong seluruh profit sebelumnya.
* **Pola Kesalahan Dominan:**
  1. `rugi_skor_tinggi_ge_75` (**37 kasus**): Ini adalah anomali paling berbahaya. Sinyal dengan konfluensi tinggi (skor 80–100 pada M5 & M15) justru menyumbang mayoritas kerugian besar. Hal ini mengindikasikan indikator pembentuk skor