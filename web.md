# Dashboard

Jalankan API dari folder api/ dengan database dan akun yang sudah dibuat. Buka http://localhost:8080 dan masuk dengan akun tersebut. API menyajikan aset dari ../web atau WEB_DIR. Dashboard menggunakan login dan token sesi API pada origin yang sama. Token disimpan di sessionStorage untuk tab aktif.
Halaman Pesanan, Stok dan Pengiriman mengambil data API saat dibuka. Filter mencocokkan ID atau teks pada kolom yang terlihat. Tombol Coba lagi tersedia bila permintaan gagal.
