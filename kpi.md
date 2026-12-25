# KPI dashboard

Pasang db/003_up.sql dan jalankan server.py dengan psycopg dan koneksi database yang sama. Halaman Analitik menampilkan tujuh hari Asia/Jakarta. Persen tepat waktu menggunakan perjalanan selesai yang memiliki due_at. Utilisasi berbobot membandingkan total kg pesanan dengan total kapasitas kendaraan. Biaya/km membagi total biaya tercatat dengan total jarak terkait. Forecast Holt memakai permintaan unit pada hari sebelumnya. Nilai kosong tampil sebagai garis pendek. POST /api/shipments menerima due_at (RFC3339), distance_km, cost_idr opsional.
