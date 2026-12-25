# Stok gudang

Admin menerima barang dengan POST /api/stock berisi warehouse_id, product_id serta units positif. Saat pesanan dibuat, API mengurangi stok hanya jika saldo mencukupi dan mengunci baris selama transaksi. API mengurutkan produk berdasarkan ID sebelum memperbarui stok agar penguncian konsisten. Kekurangan satu item membatalkan seluruh pesanan dengan HTTP 409.
