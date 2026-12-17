# Toko DDBMS E-Commerce

Aplikasi toko online dengan database terdistribusi: **3 shard PostgreSQL 16**, **API Express** sebagai query processor sekaligus koordinator **2PC (Two-Phase Commit)**, dan uji kegagalan node serta benchmark.

Tugas mata kuliah Distributed Database Management System (DDBMS).

| | |
| --- | --- |
| Nama | M Syahdan Razaqa Yuhanas |
| NIM | 2330511107 |
| Kelas | 7B |
| Dosen Pengampu | Asril Adi Sunarto, S.T., M.Kom. |
| Program Studi | Teknik Informatika, Universitas Muhammadiyah Sukabumi |

## Dokumen

- [Laporan (DOCX)](<LAPORAN DDBMS.docx>)
- [Presentasi (PPTX)](<PPT DDBMS.pptx>)
- [Video presentasi di YouTube](https://youtu.be/mqXrBzUKQhA)

## Fitur

Pendaftaran pelanggan, katalog produk, checkout memakai saldo, dan laporan penjualan.

## Arsitektur

| Komponen | Peran dalam DDBMS |
| --- | --- |
| Browser | Antarmuka pengguna |
| API Express | Global query processor dan transaction manager |
| Fungsi `shardOf` dan daftar koneksi | Global catalog sederhana |
| PostgreSQL per shard | Local DBMS |
| `coordinator.log` | Log keputusan koordinator |

Tiga shard berjalan lewat Docker Compose (`shard1`, `shard2`, `shard3`) pada port **5433, 5434, 5435**, dengan `max_prepared_transactions=50` agar mendukung `PREPARE TRANSACTION`. API berjalan di port **3000**.

## Fragmentasi dan alokasi data

| Tabel | Strategi | Kunci shard |
| --- | --- | --- |
| `customers` | Hash sharding | `md5(id) mod N` |
| `accounts` | Co-located | `customer_id` |
| `orders` | Co-located | ID pembeli |
| `products` | Replikasi penuh | tidak ada |

```js
const shardOf = id => parseInt(crypto.createHash('md5').update(String(id)).digest('hex').slice(0, 8), 16) % N;
```

## Jenis query

| Jenis | Endpoint | Cara kerja |
| --- | --- | --- |
| Satu shard | `GET /customers/:id` | Hash id menentukan satu shard |
| Scatter-gather | `GET /customers` | Query semua shard, gabung, urutkan, ambil 100 |
| Scatter-gather parsial | `GET /customers?partial=true` | Tetap menjawab dari shard yang hidup |
| Agregasi | `GET /total-balance` | `SUM` per shard (map), dijumlahkan di API (reduce) |
| Agregasi | `GET /sales` | JOIN lokal `orders` dan `products`, lalu digabung per produk |
| Replikasi | `GET /products`, `POST /products` | Dibaca dari replika, ditulis ke semua replika |
| Transaksi lintas shard | `POST /checkout` | 2PC: kurangi saldo pembeli, buat pesanan, tambah saldo penjual |

## Transaksi lintas shard (2PC)

1. **Fase 1 (prepare):** setiap shard menjalankan `BEGIN`, operasinya, lalu `PREPARE TRANSACTION`.
2. **Titik keputusan:** `COMMIT` dicatat di `coordinator.log`.
3. **Fase 2 (commit):** setiap shard menjalankan `COMMIT PREPARED`.

| Kegagalan | Penanganan |
| --- | --- |
| Saldo tidak cukup atau galat saat prepare | Rollback semua peserta |
| Koordinator mati sebelum keputusan | Recovery melakukan `ROLLBACK PREPARED` |
| Koordinator mati sesudah keputusan | Recovery melakukan `COMMIT PREPARED` |
| Shard gagal saat commit | Recovery mengulang tiap 5 detik |

> Catatan: simulasi koordinator crash (`CRASH=before` / `CRASH=after`) belum diuji. Penanganannya baru berupa rancangan dan kode.

## Kebutuhan

- Docker Desktop
- Node.js

## Cara menjalankan

```bash
npm install
docker compose up -d --wait
npm start
```

Buka http://localhost:3000

Untuk menghentikan shard: `docker compose down`

## Pengujian

- `npm run uji` : uji kegagalan node (`uji-gagal.js`). Skrip mengirim permintaan saat normal, menghentikan `shard2` dengan `docker compose stop`, mengulang permintaan, menyalakan `shard2` kembali, lalu mengulang lagi.
- `npm run bench` : benchmark autocannon (`bench.js`) untuk 1, 2, dan 3 shard dengan 20 koneksi selama 15 detik.

### Hasil uji kegagalan `shard2`

| Permintaan | Normal | shard2 mati | Pulih |
| --- | --- | --- | --- |
| `GET /customers/6` (shard1) | 200, 5 ms | 200, 19 ms | 200, 4 ms |
| `GET /customers/1` (shard2) | 200, 4 ms | 503, 7 ms | 200, 9 ms |
| `GET /customers` | 200, 8 ms | 503, 50 ms | 200, 7 ms |
| `GET /customers?partial=true` | 200, 6 ms | 200 parsial, 12 ms | 200, 7 ms |

Permintaan lain (`/products`, `/total-balance`, `POST /products`, `POST /checkout`) berhasil saat normal dan setelah pulih, tetapi hasil saat shard2 mati belum diuji. Lihat tabel lengkap dan analisis CAP/PACELC di laporan.

### Hasil benchmark (1 kali jalan, 3 shard vs 1 shard)

| Endpoint | Req/s 1 shard | Req/s 3 shard | Perubahan |
| --- | --- | --- | --- |
| `/customers/7` | 1352,6 | 1307,41 | -3,3% |
| `/customers` | 1218,27 | 804,47 | -34,0% |
| `/products` | 1671,4 | 1581,54 | -5,4% |

Pencarian per ID relatif stabil, sedangkan query ke semua shard makin lambat saat shard bertambah. Semua container berjalan di satu laptop dan pengujian baru dilakukan satu kali dengan data sedikit, jadi selisih kecil belum bisa disimpulkan.

## Keterbatasan

- Koordinator hanya satu (single point of failure).
- Setiap shard belum punya replika.
- Pengujian dilakukan di satu komputer.
- Simulasi koordinator crash belum diuji.
