# Audit keamanan aplikasi

| Area | Temuan dan tindakan |
| --- | --- |
| Login | Tambahkan batas 10 percobaan per menit per IP koneksi, HTTP 429 dan Retry-After. Penyimpanan dibatasi dan bucket kedaluwarsa disapu. Header penerusan IP dari klien tidak dipercaya. Pesan kredensial salah dibuat seragam. |
| Origin | Dashboard dan API menggunakan origin bersama. Tolak header Origin dengan host berbeda. Header CORS lintas origin tidak diterbitkan. |
| SQL | Nilai bisnis menjadi parameter PostgreSQL. Nama tabel dan kolom untuk CRUD berasal dari daftar tetap di kode. |
| Input | Batasi body JSON 64 KiB, tolak kolom asing pada objek bertipe, gunakan aturan koordinat, kuantitas, panjang teks, serta constraint database. |
| Rahasia | bcrypt menyimpan hash kata sandi. Database hanya menyimpan digest token acak. Token login dikirim dengan Cache-Control: no-store. Cache uji dan .env diabaikan Git. |
| Deployment | Atur timeout header, baca, tulis dan idle pada API. Jalankan HTTPS di reverse proxy. Pembatasan login berlaku per proses, kurir memiliki akses perjalanan bersama, dan sesi kedaluwarsa setelah delapan jam. |

Rujukan pembatasan percobaan masuk: [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
