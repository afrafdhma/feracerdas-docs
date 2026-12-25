# Menjalankan layanan

Dari clone bersih, sediakan Docker Engine untuk container Linux dan Docker Compose v2. Setel POSTGRES_PASSWORD, lalu jalankan `docker compose up -d --build --wait`. Pada volume database baru, PostgreSQL menjalankan ketiga migrasi naik dari direktori initdb. Untuk volume lama, pasang migrasi yang belum ada secara berurutan. API dan dashboard berada di localhost:8080. Optimizer dan analitik hanya tersedia di jaringan Compose.

Buat akun dengan KC_PASSWORD yang disetel di shell: `docker compose exec -e KC_PASSWORD api /api create-user admin admin`. Jalankan `docker compose down` untuk menghentikan layanan dan mempertahankan data.
