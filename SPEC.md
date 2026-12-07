# SPEC.md: Spesifikasi fitur Tiketin

## Tujuan

Tiketin dipakai untuk menjual tiket konser kampus dan seminar yang kuotanya terbatas. Tiket tidak boleh terjual melebihi kuota, termasuk saat banyak orang membeli bersamaan.

## Peran pengguna

| Peran | Bisa |
|---|---|
| Tamu | lihat daftar event, register, login |
| Pembeli | beli tiket, lihat tiket sendiri, batalkan tiket |
| Admin | semua hak pembeli, plus tambah, ubah, dan hapus event |

## Aturan bisnis (wajib, semuanya punya test)

1. Tiket terjual tidak boleh melebihi kuota. Dijaga dengan `SELECT ... FOR UPDATE` dan constraint `CHECK (sold <= quota)`.
2. Satu akun maksimal 4 tiket aktif per event. Satu transaksi boleh 1–4 tiket.
3. Pembatalan mengembalikan kuota: status tiket jadi `CANCELLED` dan `sold` dikurangi 1.
4. Pembatalan ditolak kalau hari ini ≥ tanggal event − 1 hari, jadi paling lambat H-2. Zona waktu Asia/Jakarta.
5. Event yang sudah lewat tidak bisa dibeli.
6. Kuota event tidak boleh diubah jadi lebih kecil dari jumlah tiket yang sudah terjual.
7. Event yang sudah punya tiket hanya bisa dihapus kalau ada `?force=true`.

## Kontrak API

Autentikasi memakai header `Authorization: Bearer <token>`. Token berlaku 7 hari.

| Method | Path | Akses | Body / catatan | Sukses |
|---|---|---|---|---|
| GET | `/health` | publik | status app + koneksi DB, versi `APP_VERSION` | 200 |
| POST | `/api/auth/register` | publik | `{name, email, password}` | 201 `{user, token}` |
| POST | `/api/auth/login` | publik | `{email, password}` | 200 `{user, token}` |
| GET | `/api/auth/me` | login | — | 200 `{user}` |
| GET | `/api/events` | publik | — | 200 `{events}` |
| GET | `/api/events/<id>` | publik | — | 200 `{event}` |
| POST | `/api/events` | admin | `{name, event_date: YYYY-MM-DD, price, quota}` | 201 `{event}` |
| PUT | `/api/events/<id>` | admin | field sebagian | 200 `{event}` |
| DELETE | `/api/events/<id>` | admin | `?force=true` kalau sudah ada tiket | 200 |
| POST | `/api/events/<id>/tickets` | login | `{quantity: 1–4}` | 201 `{tickets}` |
| GET | `/api/tickets/me` | login | — | 200 `{tickets}` |
| GET | `/api/tickets/<code>` | pemilik/admin | kode `TKT-XXXXXXXX` | 200 `{ticket}` |
| POST | `/api/tickets/<code>/cancel` | pemilik | — | 200 `{ticket}` |

Format error selalu `{"error": {"code": "...", "message": "..."}}`.

| HTTP | code | Kapan |
|---|---|---|
| 401 | `UNAUTHORIZED` / `TOKEN_EXPIRED` | tidak login, token palsu, atau token kedaluwarsa |
| 403 | `FORBIDDEN` | bukan admin tapi mengelola event |
| 422 | `VALIDATION_ERROR` | body bukan JSON, field kosong, tanggal salah format atau sudah lewat, angka negatif |
| 404 | `NOT_FOUND` | event, tiket, atau endpoint tidak ada |
| 409 | `SOLD_OUT` | kuota habis |
| 409 | `QUOTA_EXCEEDED` | jumlah yang dibeli melebihi sisa kuota |
| 409 | `LIMIT_PER_ACCOUNT` | total tiket akun di event itu bakal lebih dari 4 |
| 409 | `EVENT_PASSED` | event sudah lewat |
| 409 | `ALREADY_CANCELLED` | tiket sudah dibatalkan |
| 409 | `CANCEL_DEADLINE_PASSED` | sudah H-1 atau lewat |
| 409 | `QUOTA_BELOW_SOLD` | kuota baru < sold |
| 409 | `EVENT_HAS_TICKETS` | hapus event yang punya tiket tanpa force |

## Edge cases yang harus tetap lolos

- 50 pembelian paralel ke event berkuota kecil: total terjual tetap ≤ kuota (`scripts/concurrency_check.py`).
- Pembeli yang sudah punya 3 tiket membeli 2 lagi: ditolak `LIMIT_PER_ACCOUNT` dan tidak ada tiket yang dibuat sebagian.
- Tiket yang sudah dibatalkan tidak dihitung ke batas 4 tiket.
- Token kedaluwarsa atau palsu: 401.
- Pembeli membuka tiket milik orang lain: 404, bukan 403, supaya keberadaan tiket tidak bocor.

## Fitur yang sedang dikerjakan: Tubes 2 (deploy Azure)

Kode aplikasi tidak berubah. Yang berubah hanya cara deploy-nya.

| Bagian | Target | Selesai kalau |
|---|---|---|
| Governance | RG `rg-k02-tiketin`, tag `kelompok` dan `matakuliah=komputasi-awan`, IAM Contributor, budget $10 dengan alert 50% dan 90% | screenshot RG, IAM, dan budget ada |
| IaaS | VM Ubuntu `vm-k02-tiketin`, SSH key ed25519, NSG 22/80/443, Compose pull image dari Docker Hub | `/health` bisa diakses via IP publik, data tetap ada setelah VM restart |
| PaaS | App Service F1 (Publish: Code) + GitHub Actions + PostgreSQL Flexible Server B1MS | `/health` di `*.azurewebsites.net` OK, migrasi dan seed jalan |
| Challenge K02 | Alert Azure Monitor: CPU VM > 70% dan HTTP 5xx di Web App, Action Group email | email alert masuk saat skrip load dijalankan |

Catatan PaaS:
- `DATABASE_URL` harus diakhiri `?sslmode=require`.
- Startup command menjalankan migrate, lalu seed, lalu gunicorn.
- Semua nilai rahasia disimpan di App settings, bukan di repo.

## Di luar cakupan

Pembayaran online, email tiket, QR code, dan aplikasi mobile.
