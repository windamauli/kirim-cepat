# Decision Brief: On-Time Delivery Kirim Cepat

**Periode data:** 1 Juni – 30 Agustus 2026 (13 minggu, WIB)

## 1. Decision

- **Decision Owner:** Head of Operations
- **Decision:** Apakah penurunan on-time di satu kota perlu ditindak, atau cukup dipantau?
- **Options & decision rule:**
  - (a) Cukup dipantau, jika hanya naik-turun biasa atau turunnya cuma sebentar
  - (b) Ganti courier partner, jika turun berminggu-minggu dan hanya di 1 courier partner
  - (c) Tambah armada, jika turun berminggu-minggu dan di hampir semua courier partner

## 2. Metric & Definitions

- **Target metric:** On-time rate = order on-time / semua order yang punya delivery scan, dihitung per kota, courier partner, dan minggu
- **On time:** paket sampai sebelum atau tepat pada jam yang dijanjikan (`actual_time <= promised_time`)
- **Order without delivery scan (`actual_time` kosong):** tidak dihitung di on-time rate, tapi jumlahnya dilaporkan terpisah
- **Order week:** ditentukan dari `promised_time`, dengan 1 minggu dihitung dari hari Senin-Minggu

## 3. Cost of Error

- **False alarm:** (bertindak padahal hanya naik-turun biasa) keluar biaya yang sebenarnya tidak perlu
- **Miss:** (hanya dipantau padahal on-time memang turun) pelanggan terus menerima paket terlambat, dengan risiko komplain dan pindah ke layanan lain
- **Yang lebih berisiko:** miss, karena kerugiannya bertambah setiap minggu selama masalah dibiarkan

## 4. Result

- **Bukan naik-turun biasa:** on-time Antar Jaya di Surabaya keluar dari batas normal (sekitar 68–85%) selama 6 minggu berturut-turut, sejak minggu ke-8 (20 Juli)
- **Penurunannya besar:** on-time turun dari 76.7% ke 36.7%, atau 40 poin persentase (95% CI: turun 36.7 sampai 43.4 poin), dan pengiriman rata-rata 31 menit lebih lambat (95% CI: 29 sampai 34 menit). Dari sekitar 217 order per minggu, yang terlambat bertambah sekitar 87 order
- **Hanya di Antar Jaya Surabaya:** Kilat Express dan Mitra Kirim di Surabaya stabil, dan on-time Antar Jaya di kota lain setara dengan courier partner lainnya
- **Bandung cukup dipantau:** on-time turun ke 34% di minggu ke-5, lalu langsung normal lagi

## 5. Recommendation: opsi (b), bertahap

Alihkan sekitar setengah order Antar Jaya di Surabaya (sekitar 108 order per minggu) ke Kilat Express dan Mitra Kirim, setelah kapasitas keduanya dipastikan cukup. Sambil berjalan, tanyakan ke Antar Jaya apa yang berubah sejak minggu ke-8.

**Setelah 4 minggu, cek ulang:** jika on-time Antar Jaya selama 4 minggu itu masih di bawah 68%, alihkan semua ordernya. Jika sudah 68% atau lebih, pengalihan dihentikan. Selama itu, tahan pengalihan jika on-time mingguan Kilat Express di Surabaya turun di bawah 69% atau Mitra Kirim di bawah 64% (titik terendah mereka selama 13 minggu ini).

## 6. Limitations

- Data ini tidak menunjukkan penyebab penurunannya
- 367 dari 27327 order (1.3%) tanpa delivery scan. Di Antar Jaya Surabaya, porsinya naik dari 1.2% ke 4.7%, jadi on-time-nya bisa lebih rendah dari 36.7%