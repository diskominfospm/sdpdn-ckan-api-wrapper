# SDPDN CKAN API Wrapper

Wrapper **read-only** atas CKAN datastore → format SDPDN untuk SPLP.
Database menggunakan **SQLite** (file lokal ringan, tanpa server database eksternal).

## Setup Lokal
```bash
npm install
cp .env.example .env          # DATABASE_URL="file:../data/sdpdn.db"
npx prisma db push            # otomatis membuat database SQLite dan tabel
npm run seed                  # opsional: data contoh (verifikasi kode urusan!)
npm run dev                   # http://localhost:3000/docs
```

## Jalankan dengan Docker (Persistent Data)
Data SQLite tersimpan otomatis di folder `./data` pada host server (tidak akan hilang saat container di-restart/rebuild):
```bash
docker compose up -d --build
docker compose logs -f
```

## Endpoint
| Endpoint | Auth | Keterangan |
| --- | --- | --- |
| `GET /api/v1/datalist?page=` | `Authorization: Bearer <JWT SPLP>` | Katalog |
| `GET /api/v1/datalist/detail?id=&page=` | Bearer JWT | Wrapping `datastore_search` → SDPDN |
| `/api/admin/mappings` (CRUD) | `x-api-key` | Kelola mapping (lihat Swagger `/docs`) |

## Field mapping
- **MANDATORY**: `ckan_resource_id`, `nama_data`, `tahun`, `kode_urusan`, `nama_urusan`, `kode_bidang_urusan`, `nama_bidang_urusan`
- **OPTIONAL**: semua lainnya (kosong → fallback tayang, lihat `src/domain/dataset-fields.ts`)

## Aturan CKAN
Hanya `GET` ke `/api/3/action/datastore_search` dan `/api/3/action/package_show`; dijaga interceptor di `src/services/ckan.service.ts`.
