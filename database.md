# Database PostgreSQL

Atur POSTGRES_PASSWORD di lingkungan lokal. Jalankan `docker compose up -d --wait db`. Untuk memasang skema di database aplikasi, jalankan dari Bash:

```sh
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U kirimcerdas -d kirimcerdas < db/001_up.sql
```

Migrasi turun `db/001_down.sql` menghapus seluruh tabel aplikasi beserta datanya. Uji otomatis `python db/test_migrations.py` membuat skema sementara, memasang migrasi, memeriksa delapan tabel, membalik migrasi, dan memeriksa skema kosong. Untuk menggunakan server PostgreSQL lokal, setel PGDATABASE serta opsi koneksi libpq yang sesuai dan pasang driver dengan `python -m pip install "psycopg[binary]>=3.2,<4"`.
