# Pesanan dan pengiriman

POST /api/orders menerima warehouse_id, customer_id dan items berisi product_id dan units. POST /api/shipments menerima vehicle_id dan order_ids dari gudang kendaraan. Pembuatan perjalanan mengalokasikan pesanan. PATCH /api/shipments/{id} menerima status dispatched lalu delivered. Transisi di luar urutan mendapat HTTP 409. Pembaruan status perjalanan dan seluruh pesanannya terjadi dalam satu transaksi. GET /api/orders, /api/shipments dan /api/stock mengembalikan daftar JSON.
