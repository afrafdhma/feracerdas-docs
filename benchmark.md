# Benchmark optimizer

Windows x64, Rust release. Satu eksekusi per ukuran. Waktu mencakup matriks jarak, heuristik awal, dan perbaikan. Kapasitas 25 titik per kendaraan, distribusi koordinat deterministik. Ulangi dengan `cargo run --release --example benchmark` dari optimizer/.

| Titik | Durasi (ms) | Awal (km) | Akhir (km) |
|---:|---:|---:|---:|
| 50 | 0.449 | 480.551 | 441.488 |
| 200 | 1.523 | 1302.697 | 1243.554 |
| 1000 | 27.927 | 4610.748 | 4582.428 |
