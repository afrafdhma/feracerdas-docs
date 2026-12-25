# API operasional

Setel DATABASE_URL ke DSN PostgreSQL yang sudah dimigrasi. API juga menerima parameter koneksi libpq seperti PGHOST dan PGDATABASE. Jalankan `go run .` dari api/.

Koleksi `/api/warehouses`, `/api/customers`, `/api/vehicles`, dan `/api/products` mendukung GET dan POST. Gunakan GET, PUT, DELETE pada alamat item yang diakhiri ID. POST dan PUT membutuhkan semua kolom data sesuai skema di db/001_up.sql, kecuali ID otomatis. Contoh gudang: `{"name":"Surabaya","latitude":-7.25,"longitude":112.75}`.

Tes integrasi membuat skema terpisah pada database uji yang dikonfigurasi melalui DATABASE_URL atau lingkungan libpq. Akun uji memerlukan hak membuat skema.
