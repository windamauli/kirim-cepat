# Decision Brief: On-Time Delivery Kirim Cepat
 
**Periode data:** 1 Juni – 30 Agustus 2026 (13 minggu, WIB)

## 1. Decision
 
- **Decision Owner:** Head of Operations 
- **Decision:** Apakah penurunan on-time di satu kota perlu ditindak (ganti mitra kurir atau tambah armada), atau cukup dipantau?
- **Options & decision rule:**
  - (a) Cukup dipantau, jika hanya naik-turun biasa atau turunnya cuma sebentar
  - (b) Ganti courier partner di kota itu, jika on-time memang turun selama berminggu-minggu dan hanya di 1 courier partner
  - (c) Tambah armada di kota itu, jika on-time memang turun selama berminggu-minggu dan di hampir semua courier partner

## 2. Metric & Definitions

- **Target metric:** On-time rate = order on-time / semua order yang punya delivery scan, dihitung per kota, courier partner, dan minggu
- **On time:** paket sampai sebelum atau tepat pada jam yang dijanjikan (`actual_time <= promised_time`)
- **Order without delivery scan (`actual_time` kosong):** tidak dihitung di on-time rate, tapi jumlahnya dilaporkan terpisah 
- **Weekly:** Senin–Minggu, berdasarkan `promised_time`
- **Metric pendukung:** selisih dari janji dalam menit (`actual_time - promised_time`), jika nilainya positif berarti terlambat

## 3. Cost of Error

- **False alarm:** (bertindak padahal hanya naik-turun biasa) keluar biaya untuk ganti kurir atau tambah armada yang sebenarnya tidak perlu
- **Miss:** (hanya dipantau padahal on-time memang turun) pelanggan terus menerima paket terlambat, dengan risiko komplain dan pindah ke layanan lain
- **Yang lebih berisiko:** miss, karena kerugiannya bertambah setiap minggu selama masalah dibiarkan