# Uji End-to-End (E2E)

`db/test_e2e.py` menjalankan seluruh alur KirimCerdas secara otomatis di database sementara yang terisolasi:

1. Membuat database PostgreSQL sementara dan menerapkan `001_up.sql`, `002_up.sql`, serta `003_up.sql`.
2. Membuat akun admin melalui CLI `<api-bin> create-user admin admin`.
3. Menjalankan layanan Rust optimizer (`127.0.0.1:8081`), layanan analitik Python (`127.0.0.1:8082`), dan API Go (`127.0.0.1:8080`).
4. Melalui HTTP: login, buat data master (gudang, pelanggan, produk, kendaraan), terima stok, buat pesanan, cek `/api/planning`, panggil `/api/optimize`, buat pengiriman, ubah status ke `dispatched` lalu `delivered`.
5. Memastikan `/api/analytics` menampilkan `delivered = 1`, `on_time = 100.0`, `utilization = 10.0`, dan `cost_per_km > 0`.
6. Menghentikan seluruh proses dan menghapus database sementara.

Jalankan setelah `make build` dengan PostgreSQL aktif (`DATABASE_URL` atau variabel `PG*` terpasang):

```bash
python db/test_e2e.py
```
