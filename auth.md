# Akun dan peran

Gunakan Go 1.24+. Pasang db/002_up.sql setelah 001_up.sql. Dari api/, jalankan `go run . create-user NAMA PERAN` dengan kata sandi 12–72 byte pada KC_PASSWORD di lingkungan proses. Login dengan POST /api/login berisi username dan password. Sertakan token balasan dalam header Authorization dengan skema Bearer. Sesi berlaku delapan jam.

Admin mengelola data master dan operasi. Dispatcher membaca master, memasukkan pesanan, dan mengatur pengiriman. Kurir melihat daftar pengiriman dan memperbarui status perjalanan. Peran kurir saat ini berlaku untuk seluruh perjalanan.
