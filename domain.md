# Model operasional

```mermaid
erDiagram
    WAREHOUSE ||--o{ VEHICLE : menaungi
    WAREHOUSE ||--o{ STOCK : menyimpan
    PRODUCT ||--o{ STOCK : tersedia
    WAREHOUSE ||--o{ ORDERS : memenuhi
    CUSTOMER ||--o{ ORDERS : memesan
    ORDERS ||--|{ ORDER_ITEM : berisi
    PRODUCT ||--o{ ORDER_ITEM : dipesan
    VEHICLE ||--o{ SHIPMENT : mengangkut
    SHIPMENT o|--o{ ORDERS : mengantar
```

| Entitas | Identitas, atribut, dan aturan |
| --- | --- |
| Gudang (WAREHOUSE) | ID, nama, latitude dan longitude dalam derajat. Titik awal dan akhir rute kendaraan. |
| Produk (PRODUCT) | ID, SKU unik, nama, berat satuan (kg), volume satuan (m3). |
| Kendaraan (VEHICLE) | ID, pelat unik, gudang asal, kapasitas muatan (kg) dan volume (m3). |
| Pelanggan (CUSTOMER) | ID, nama, koordinat tujuan. |
| Stok (STOCK) | Pasangan gudang dan produk unik, jumlah unit tersedia bilangan bulat nonnegatif. |
| Pesanan (ORDERS) | ID, satu pelanggan, satu gudang pemenuh, waktu dibuat, status, pengiriman opsional. |
| Baris pesanan (ORDER_ITEM) | Pasangan pesanan dan produk unik, jumlah unit positif. Total berat dan volume adalah jumlah hasil kali kuantitas dan ukuran satuan. |
| Pengiriman (SHIPMENT) | ID, satu kendaraan, status perjalanan, jarak rute (km). Setiap pesanan di perjalanan berasal dari gudang kendaraan. |

Satu pengiriman dapat membawa beberapa pesanan. Dispatcher mengalokasikan seluruh isi pesanan ke satu pengiriman. Simpan waktu sebagai timestamp dengan zona waktu dan tampilkan waktu lokal Jawa Timur (Asia/Jakarta).
