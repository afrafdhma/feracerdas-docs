# FeraCerdas Docs

Dokumentasi teknis terpadu untuk platform logistik **FeraCerdas** — mencakup arsitektur layanan, API operasional, skema PostgreSQL, optimasi rute Rust, analitik Python, keamanan, dashboard web, serta panduan deployment dan pengujian.

Unified technical documentation for the **FeraCerdas** logistics platform — covering service architecture, operational API, PostgreSQL schema, Rust route optimization, Python analytics, security, web dashboard, deployment, and testing.

---

## Arsitektur / Architecture

```mermaid
flowchart LR
    Web["Web Dashboard<br/>(HTML / ES Modules / Leaflet)"] --> API["Go API<br/>:8080"]
    API --> DB[("PostgreSQL 16<br/>001..003_up.sql")]
    API --> OPT["Rust Optimizer<br/>:8081 (/optimize)"]
    API --> ANA["Python Analytics<br/>:8082 (/kpi)"]
    ANA --> DB
```

---

## Peta Dokumentasi / Documentation Index

### 1. Mulai Cepat & Operasional / Getting Started & Operations
| Dokumen | Ringkasan |
| --- | --- |
| [compose.md](compose.md) | Menjalankan seluruh stack dengan Docker Compose dari clone bersih |
| [e2e.md](e2e.md) | Alur uji end-to-end otomatis (`order → optimize → dispatch → delivered → analytics KPI`) |
| [domain.md](domain.md) | Model operasional dan relasi entitas inti (gudang, pelanggan, kendaraan, pesanan, pengiriman) |
| [data.md](data.md) | Generator data contoh sintetis Jawa Timur (`analytics/generate_orders.py`) |

### 2. Backend API, Stok & Keamanan / API, Inventory & Security
| Dokumen | Ringkasan |
| --- | --- |
| [api.md](api.md) | Konfigurasi dan menjalankan API Go (`DATABASE_URL`, `PG*`, `go run .`) |
| [auth.md](auth.md) | Manajemen akun, peran (`admin`, `dispatcher`, `kurir`), login, dan token sesi Bearer 8 jam |
| [orders.md](orders.md) | Siklus hidup pesanan & pengiriman (`planned → dispatched → delivered`) secara transaksional |
| [stock.md](stock.md) | Penerimaan stok gudang dan pengurangan/penguncian atomik saat pemesanan |
| [security.md](security.md) | Audit keamanan aplikasi, temuan, dan langkah mitigasi |

### 3. Database PostgreSQL
| Dokumen | Ringkasan |
| --- | --- |
| [database.md](database.md) | Menjalankan PostgreSQL lokal dan menerapkan migrasi `001`–`003` |

### 4. Optimasi Rute (Rust) / Route Optimization
| Dokumen | Ringkasan |
| --- | --- |
| [optimizer.md](optimizer.md) | Integrasi HTTP antara API Go dan layanan optimizer Rust (`/optimize`) |
| [distance.md](distance.md) | Perhitungan matriks jarak simetris menggunakan rumus Haversine |
| [routing.md](routing.md) | Heuristik rute awal dengan batasan kapasitas berat (`kg`) dan volume (`m³`) |
| [windows.md](windows.md) | Jendela layanan (*time windows*), perbaikan 2-opt, dan *relocate* |
| [benchmark.md](benchmark.md) | Benchmark performa optimizer (Rust release, distribusi koordinat deterministik) |

### 5. Analitik & KPI (Python) / Analytics & Forecasting
| Dokumen | Ringkasan |
| --- | --- |
| [eda.md](eda.md) | Analisis distribusi durasi pengiriman, boxplot SVG, dan Pareto SKU |
| [forecast.md](forecast.md) | Evaluasi peramalan permintaan (`naive`, `moving7`, `holt`) |
| [inventory.md](inventory.md) | Rumus kebijakan persediaan per produk (*safety stock*, *reorder point*, EOQ) |
| [delay.md](delay.md) | Model estimasi risiko keterlambatan berbasis smoothing Laplace |
| [kpi.md](kpi.md) | Perhitungan KPI dashboard 7 hari (`Asia/Jakarta`): ketepatan waktu, utilisasi, biaya/km |

### 6. Web Dashboard & Peta / Frontend & Map
| Dokumen | Ringkasan |
| --- | --- |
| [web.md](web.md) | Menjalankan dan menggunakan dashboard web berbasis ES Modules |
| [map.md](map.md) | Peta perencanaan rute berbasis Leaflet & OpenStreetMap |

---

## Ringkasan Cepat / Quick Start

```bash
# Docker Compose
export POSTGRES_PASSWORD="ganti-dengan-password-kuat"
docker compose up -d --build --wait
docker compose exec -e KC_PASSWORD="password-minimal-12-karakter" api /api create-user admin admin
```

Akses dashboard di `http://localhost:8080`. Untuk panduan lengkap (termasuk mode lokal tanpa Docker), lihat repositori utama [feracerdas](https://github.com/afrafdhma/feracerdas).

---

## Ekosistem Repositori / Related Repositories

| Repositori | Deskripsi |
| --- | --- |
| [afrafdhma/feracerdas](https://github.com/afrafdhma/feracerdas) | Monorepo lengkap FeraCerdas (Compose, Makefile, GitHub Actions CI) |
| [afrafdhma/feracerdas-api](https://github.com/afrafdhma/feracerdas-api) | Layanan API Go (auth/RBAC, CRUD master, pesanan, stok, proxy optimizer & analitik) |
| [afrafdhma/feracerdas-optimizer](https://github.com/afrafdhma/feracerdas-optimizer) | Layanan optimasi rute Rust (VRP berkapasitas & jendela waktu, 2-opt & relocate) |
| [afrafdhma/feracerdas-analytics](https://github.com/afrafdhma/feracerdas-analytics) | Layanan analitik Python (EDA, Holt forecasting, inventory, delay, KPI API) |
| [afrafdhma/feracerdas-db](https://github.com/afrafdhma/feracerdas-db) | Skema & migrasi PostgreSQL, smoke test Compose, dan uji end-to-end |
| [afrafdhma/feracerdas-web](https://github.com/afrafdhma/feracerdas-web) | Dashboard web (HTML/CSS/ES Modules + Leaflet) |
| [afrafdhma/feracerdas-docs](https://github.com/afrafdhma/feracerdas-docs) | Dokumentasi teknis (repositori ini) |

---

## Keterbatasan & Catatan / Notes
- Optimizer memakai kecepatan tetap dan waktu layanan nol (belum memakai API lalu lintas waktu nyata).
- Evaluasi model peramalan dan keterlambatan menggunakan data sintetis (`seed 42`, tahun `2025`).
- Tile peta OpenStreetMap di dashboard memerlukan koneksi internet; pustaka Leaflet disertakan lokal.
