# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-12 16:51:35 WIB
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
Berikut adalah laporan evaluasi hasil riset scalping otomatis:

---

### 1. Evaluasi Profit vs. Rugi
* **Kinerja Finansial:** Meskipun *win rate* tergolong tinggi di angka **62.6%** (77 Menang / 46 Kalah dari 123 *trade*), hasil akhir berujung rugi bersih **$-74.42**. Rasio *Risk-to-Reward* (RR) sangat timpang.
* **Puncak Profit & Erosi:** Puncak profit akun hanya mencapai **$5.48**, sebelum mengalami erosi ekstrem sebesar **$79.90 (1458.03%)**, yang secara otomatis memicu status `rem_tangan_30pct_aktif`.
* **Auto-Cut vs. SL:** Mekanisme *auto-cut* (`PROFIT_CUT_10_15_PCT`, `BASKET_PROFIT_CUT`, dan ADX) sukses memotong profit secara prematur dengan rata-rata hasil kecil ($0.30 – $5.00). Sebaliknya, *Stop Loss* (SL) dibiarkan menghantam batas maksimal dengan kerugian per transaksi mencapai **$-11.44 hingga $-14.54** (kategori RUGI_BESAR mencapai 38 kali vs RUGI_KECIL hanya 8 kali). 

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Durasi TP:** Rata-rata **13.19 menit**.
* **Durasi Auto-Cut:** Sangat cepat, rata-rata **2.90 menit** (bahkan banyak keluar dalam <1 menit). Sistem terlalu agresif mengamankan keuntungan receh.
* **Durasi SL:** Rata-rata **9.38 menit**, namun pada fase anomali pasar (Blok #121–#123), posisi rugi ditahan hingga **35 menit** sebelum menyentuh SL.
* **Kesimpulan Durasi:** Terjadi ketidakseimbangan psikologis/logika algoritma: *menahan posisi rugi jauh lebih lama daripada membiarkan posisi profit berkembang*.

### 3. Evaluasi Blok 10 Entry & Memori Kesalahan (`error_memory`)
* **Dinamika Blok:** Kemenangan bersifat beruntun namun rentan (misal Blok #101–#110 mencetak profit penuh **+$35.42** tanpa loss). Namun, keuntungan tersebut langsung terhapus seketika hanya dalam 2 blok berikutnya (Blok #111–#123 menyumbang total minus **$-32.22** hanya dari 6 transaksi rugi).
* **Pola Kesalahan:**
  * **`rugi_skor_tinggi_ge_75` (37 kali):** Mayoritas kekalahan fatal terjadi pada saat sinyal bernilai keyakinan tinggi (skor 80–100 pada M5/M15). Ini mengindikasikan algoritma mengalami *indicator lag* (membeli/menjual di pucuk pembalikan tren).
  * **`rugi_tahan_lama_ge_10_menit` (10 kali):** Sistem membiarkan posisi melawan arus tren tanpa mitigasi dini.

---

### 4. Rekomendasi Penyetelan Parameter Konkret

1. **Kompensasi Jarak SL Dinamis / Hard SL Maksimal:**
   * Batasi nilai kerugian moneter absolut per trade maksimal **$-4.00 s.d. $-5.0