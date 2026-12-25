# Integrasi optimizer

Jalankan `cargo run --release --bin kirimcerdas-optimizer` dari optimizer/. API meneruskan POST /api/optimize ke OPTIMIZER_URL (default http://127.0.0.1:8081/optimize) dengan timeout 5 detik. Kegagalan koneksi menghasilkan 503. Contoh body:

```json
{"depot":[-7.25,112.75],"vehicles":[[500,4]],"speed":40,"stops":[{"point":[-7.30,112.73],"load":[10,0.3],"window":[0,480]}]}
```

Balasan memuat routes (indeks tujuan per kendaraan), distance_km per kendaraan, dan unassigned. Batas HTTP 200 tujuan dan 200 kendaraan.
