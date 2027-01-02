# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2027-01-02 07:59:49 WIB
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
Berikut adalah ringkasan evaluasi riset scalping otomatis berdasarkan data trading yang disajikan:

---

### 1. Evaluasi Profit vs Rugi
* **Kinerja & Asimetri Risiko:** Meskipun *win rate* tinggi di angka **62.6%** (77 menang vs 46 rugi), sistem membukukan kerugian bersih sebesar **-$74.42 USD**. Hal ini disebabkan oleh *risk-to-reward ratio* (RRR) yang sangat timpang: rata-rata kerugian (*Rugi Besar* = 38 kali, berkisar antara -$11 hingga -$14.5) jauh lebih besar daripada rata-rata keuntungan (*Untung Kecil* dan *Cut Untung* rata-rata berkisar $0.3 hingga $6).
* **Puncak Profit & Erosi:** Puncak profit berada di level rendah (**$5.48 USD**), namun mengalami erosi masif sebesar **$79.90 USD (1.458,03%)**, yang secara otomatis memicu status **rem tangan 30% aktif**.
* **Perbandingan Auto-Cut vs SL:** Fitur proteksi bekerja berat sebelah. Auto-cut aktif untuk mengamankan keuntungan secara prematur (`CUT_UNTUNG_TIDAK_STABIL` = 24 kali, `CUT_RUGI_TIDAK_STABIL` = 0). Di sisi sebaliknya, posisi rugi dibiarkan menyentuh *Stop Loss* penuh (`SL_HIT`) tanpa adanya mekanisme *auto-cut loss* dini.

---

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Auto-Cut (2.90 menit):** Sangat agresif keluar dari pasar saat floating profit (beberapa trade hanya ditahan 10–90 detik via ADX cut atau cut 10-15%).
* **Target TP (13.19 menit):** Membutuhkan waktu lebih lama untuk mencapai TP murni, namun sering diinterupsi oleh *basket/early cut*.
* **Target SL (9.38 menit rata-rata):** Posisi rugi ditahan rata-rata lebih dari 3 kali durasi auto-cut. Pada trade-trade akhir (Entry #122 & #123), durasi tahan rugi membengkak hingga **35+ menit** sebelum akhirnya terbentur hard SL. Hal ini membuktikan sistem menahan posisi rugi terlalu lama dibandingkan posisi untung.

---

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (*Error Memory*)
* **Performa Blok:** Performa sangat berfluktuasi. Periode emas terjadi pada Entry #101–#110 (100% win, net +$35.42) dengan durasi cepat (2.4 menit). Namun, langsung runtuh pada blok #111–#120 (-$7.78) dan #121–#123 (-$24.44) akibat serangkaian SL beruntun pada XAUUSD (SELL).
* **Pola Kesalahan Dominan:** 
  1. **`rugi_skor_tinggi_ge_75` (37 kejadian dari total 46 rugi):** Mayoritas kekalahan terjadi saat konfirmasi teknikal M5/M15 bernilai sangat tinggi (skor 80–100). Ini mengindikasikan adanya indikator *lagging* atau bias eksekusi (seperti *counter-trend trap* saat pasar sedang ekspansi kuat melawan posisi SELL).
  2. **`rugi_tahan_lama_ge_10_menit` (10 kejadian):** Penundaan cut loss pada posisi yang sudah kehilangan momentum.

---

### 4. 2–3 Saran Penyetelan Parameter Konkret
1. **Perketat Jarak Hard SL atau Terapkan *Time-based / Dynamic Cut Loss*:**
   * Batasi SL maksimal menjadi **1.5x ATR M5** atau maksimal kerugian **-$6.00 s.d -$7.