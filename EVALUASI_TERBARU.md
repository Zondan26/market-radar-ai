# Laporan Evaluasi Riset Scalping Otomatis
- **Diperbarui:** 2026-12-16 15:44:38 WIB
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
Berikut adalah evaluasi ringkas, padat, dan menyeluruh atas data performa scalping otomatis:

---

### 1. Evaluasi Profit vs Rugi
* **Kinerja Finansial:** Meskipun *win rate* tinggi di angka **62.6%** (77 menang vs 46 kalah), hasil akhir mengalami kerugian bersih (**Net PnL: -$74.42**).
* **Puncak & Erosi Profit:** Puncak profit akun berada di **+$5.48**, namun terjadi *drawdown/erosi* ekstrem sebesar **-$79.90 (1.458,03%)**, yang memicu aktifnya rem tangan perlindungan saldo.
* **Auto-Cut vs SL:** Masalah utama terletak pada **asimetri *Risk-to-Reward*** yang timpang. Fitur *auto-cut* (basket profit, profit cut 10-15%, cut tidak stabil) mengamankan keuntungan kecil hingga menengah (rata-rata +$0.3 s/d +$6, jarang menembus >+$10). Sebaliknya, posisi rugi dibiarkan menghantam SL penuh (**RUGI_BESAR: 38 trade**, rata-rata -$11 s/d -$14.5). Akibatnya, satu kali kena SL menghapus hasil dari 2–4 transaksi profit.

---

### 2. Evaluasi Durasi Tahan (Holding Time)
* **Auto-Cut (2.90 Menit):** Sangat efektif dan responsif untuk mengunci floating profit cepat saat terjadi momentum awal.
* **Ke TP (13.19 Menit):** Waktu tempuh wajar untuk target scalping pada *timeframe* M5/M15.
* **Ke SL (9.38 Menit):** Secara rata-rata tampak cepat, namun terdapat anomali fatal pada entry-entry akhir (contoh: Entry #122 dan #123 yang ditahan lebih dari **35 menit**). Membiarkan posisi rugi mengambang (*floating loss*) terlalu lama dalam scalping terbukti berujung pada eksekusi SL maksimal.

---

### 3. Evaluasi Blok 10 Entry & Pola Kesalahan (`error_memory`)
* **Dinamika Blok:** Sistem memiliki fase *clustering* yang sangat tajam. Blok #31–#50 dan #101–#110 mencatat performa sempurna/hampir sempurna (profit konsisten, durasi rata-rata ~2 menit). Namun, begitu pasar berbalik melawan arah (seperti blok #61–#70 dan #111–#123), sistem memaksakan entry SELL searah secara beruntun dan menelan rentetan kerugian besar.
* **Pola Kesalahan:**
  * **`rugi_skor_tinggi_ge_75` (37 kali):** Ini anomali paling kritis. Mayoritas kerugian besar justru berasal dari sinyal berskor tinggi (M5=80–100, M15=80–100). Ini mengindikasikan adanya *false signal* pada kondisi pasar jenuh/reversal di mana indikator mendeteksi momentum kuat, padahal harga sudah di ujung tren.
  * **`rugi_tahan_lama_ge_10_menit` (10 kali):** Kerugian berlipat karena sistem tidak memiliki mekanisme *cut loss* berbasis waktu.

---

### 4. Rekomendasi Penyetelan Parameter Konkret
1. **Perketat Jarak / Nilai SL Maksimal:** Batasi SL menjadi maksimal **$4.00 – $6.00** per posisi (lot 0.01) atau gunakan stop dinamis berbasis 1.0–1.2 ATR. Nilai SL saat ini (-$11 s/d -$14) terlalu longgar untuk ukuran target profit $1–$5.
2. **Implementasikan *Time-Stop / Invalidation Cut*:** Terapkan pemotongan rugi otomatis jika posisi berada dalam kondisi floating minus lebih dari **7–10 menit**. Rata-rata transaksi sukses selesai di bawah 3 menit; menahan lebih lama terbukti memperbesar probabilitas SL.
3. **Filter Ulang Algoritma Skor Tinggi:** Evaluasi indikator penyusun skor $\ge 75$. Tambahkan filter *overbought/oversold* (misal RSI divergence atau batasan jarak MA) agar bot tidak melakukan *chasing market* (membuka entry searah berulang kali di harga yang sudah tidak ideal).