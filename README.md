# Tugas 1 & 2 Pemrograman Web Service — REST API Wilayah (City & District)

- **Nama:** Fahrezi Febrian Ahmad
- **NIM:** 24010110107
- **Kelas:** B

## Perhitungan Nomor Provinsi
- **Rumus:** `(dua digit terakhir NIM mod 38) + 1`
- **Perhitungan:** `(07 mod 38) + 1 = 7 + 1 = 8`
- **Provinsi:** Lampung (Nomor 8, Kode Kemendagri: `18`, Kode Seeder: `LPG`)

## Daftar Endpoint API

### City (`/api/cities`)
| Method | Endpoint | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/api/cities` | Menampilkan daftar kota/kabupaten (paginasi 10, urut `code`) |
| `GET` | `/api/provinces/{province}/cities` | Menampilkan daftar kota/kabupaten berdasarkan provinsi |
| `GET` | `/api/cities/{city}` | Menampilkan detail kota/kabupaten beserta data provinsi |
| `POST` | `/api/cities` | Menambahkan data kota/kabupaten baru |
| `PUT` | `/api/cities/{city}` | Memperbarui seluruh field data kota/kabupaten |
| `PATCH` | `/api/cities/{city}` | Memperbarui sebagian field data kota/kabupaten |
| `DELETE` | `/api/cities/{city}` | Menghapus kota/kabupaten (soft delete, 409 jika masih punya district) |

### District (`/api/districts`)
| Method | Endpoint | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/api/districts` | Menampilkan daftar kecamatan (paginasi 10, urut `code`) |
| `GET` | `/api/cities/{city}/districts` | Menampilkan daftar kecamatan berdasarkan kota/kabupaten |
| `GET` | `/api/districts/{district}` | Menampilkan detail kecamatan beserta data kota/kabupaten |
| `POST` | `/api/districts` | Menambahkan data kecamatan baru |
| `PUT` | `/api/districts/{district}` | Memperbarui seluruh field data kecamatan |
| `PATCH` | `/api/districts/{district}` | Memperbarui sebagian field data kecamatan |
| `DELETE` | `/api/districts/{district}` | Menghapus kecamatan (soft delete) |

---

## Tugas 3: JWT dan Hak Akses

### Tabel Hak Akses
| Endpoint | Tanpa token | user | operator | admin |
| :--- | :---: | :---: | :---: | :---: |
| GET provinces, cities, districts | 401 | 200 | 200 | 200 |
| POST, PUT, PATCH, DELETE `/api/provinces` | 401 | 403 | 403 | ✓ |
| POST, PUT, PATCH, DELETE `/api/cities` dan `/api/districts` | 401 | 403 | ✓ | ✓ |
| POST `/api/cities/{id}/restore` dan `/api/districts/{id}/restore` | 401 | 403 | 403 | ✓ |

### Contoh Restore Berhasil (200)
`POST /api/cities/{id}/restore` dengan token admin:

```json
{
    "data": {
        "id": 5,
        "province_id": 4,
        "code": "K3015",
        "name": "Kota Uji",
        "created_at": "2026-12-25T12:40:24.000000Z",
        "updated_at": "2026-12-25T12:40:25.000000Z"
    }
}
```

### Contoh Restore Ditolak (409)
`POST /api/cities/{id}/restore` saat provinsinya sudah dihapus:

```json
{
    "message": "Province is deleted."
}
```