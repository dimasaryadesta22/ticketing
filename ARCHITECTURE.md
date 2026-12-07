# ARCHITECTURE.md: Peta kode, alur data, dan database

## Peta folder

```
ticketing/
├── wsgi.py                  # entry Gunicorn: wsgi:app
├── manage.py                # python manage.py migrate | seed
├── tiketin/
│   ├── __init__.py          # create_app(): config, blueprint, error handler
│   ├── config.py            # semua setting dari environment variable
│   ├── db.py                # koneksi PostgreSQL/SQLite, transaksi, migrasi
│   ├── auth.py              # token Bearer, @login_required, @admin_required
│   ├── errors.py            # ApiError, ValidationError, NotFound, BusinessRuleError
│   ├── services.py          # SEMUA aturan bisnis (beli, batal, CRUD event)
│   ├── clock.py             # "hari ini" versi Asia/Jakarta (bisa di-mock di test)
│   ├── seed.py              # admin, pembeli demo, 3 event contoh
│   ├── migrations/          # 00N_*.sql, dijalankan berurutan sekali saja
│   ├── routes/              # health, auth, events, tickets (tipis, panggil services)
│   └── static/              # index.html (HTML + JS vanilla) dan img/*.webp (foto Pexels)
├── tests/                   # pytest, pakai SQLite sementara
├── scripts/
│   ├── smoke_test.py        # cek /health + alur dasar setelah deploy
│   └── concurrency_check.py # 50 pembelian paralel, cek tidak overselling
├── docker/entrypoint.sh     # migrate → seed → exec gunicorn
├── Dockerfile               # multi-stage, user non-root, HEALTHCHECK
├── compose.yaml             # app (image Docker Hub) + db postgres:16-alpine
├── Jenkinsfile              # 7 stage CI/CD (Tubes 1)
└── docs/                    # setup Jenkins, skenario demo, diagram
```

## Alur request

```
Browser / curl
   │  HTTP + Authorization: Bearer <token>
   ▼
Gunicorn (3 worker × 4 thread) → Flask app (create_app)
   ▼
routes/*.py    parsing JSON, cek login/admin
   ▼
services.py    validasi + aturan bisnis, di dalam transaksi
   ▼
db.py          SQL dengan placeholder ? → PostgreSQL (%s) / SQLite
   ▼
PostgreSQL 16
```

Error dari lapisan mana pun dikirim sebagai `ApiError`, lalu `errors.register_error_handlers` mengubahnya jadi JSON.

## Alur pembelian tiket (bagian paling kritis)

1. `BEGIN`
2. `SELECT * FROM events WHERE id=? FOR UPDATE`. Baris event dikunci, jadi pembeli lain antre.
3. Cek: event belum lewat, `sold + qty ≤ quota`, tiket aktif akun + qty ≤ 4.
4. `INSERT` tiket sebanyak qty (kode `TKT-XXXXXXXX`), lalu `UPDATE events SET sold = sold + qty`.
5. `COMMIT`. Kalau ada yang gagal, `ROLLBACK`, jadi tidak ada tiket yang dibuat sebagian.

Di SQLite (khusus test), langkah 2 diganti `BEGIN IMMEDIATE`, yang mengunci seluruh database.

## Database

```
users 1 ──< tickets >── 1 events
```

| Tabel | Kolom penting | Constraint |
|---|---|---|
| `users` | id, name, email, password_hash, is_admin | email UNIQUE |
| `events` | id, name, event_date, price, quota, sold | price ≥ 0, quota > 0, `sold ≤ quota` |
| `tickets` | id, code, event_id, user_id, status, purchased_at, cancelled_at | code UNIQUE, status ∈ {ACTIVE, CANCELLED}, FK ON DELETE CASCADE |

Index: `tickets(event_id, user_id, status)` untuk cek batas 4 tiket, dan `tickets(user_id)` untuk "tiket saya".

## Deployment

| Lingkungan | Cara jalan | DB |
|---|---|---|
| Lokal dev | `python manage.py migrate && flask run` | SQLite `tiketin-dev.db` |
| Tubes 1 | Jenkins → Docker Hub → `docker compose up -d` di laptop Jenkins | PostgreSQL container, volume `db-data` |
| Tubes 2 IaaS | VM Azure Ubuntu → `docker compose up -d` (image yang sama) | PostgreSQL container di VM |
| Tubes 2 PaaS | GitHub Actions → App Service F1 (kode Python, tanpa Docker) | Azure PostgreSQL Flexible Server, SSL wajib |

Network Compose:
- `frontend`: hanya app, port 8000.
- `backend` (internal): app dan db. Database tidak punya port publik.
