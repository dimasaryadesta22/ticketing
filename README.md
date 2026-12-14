# Tiketin — Tiket Event Berkuota

Platform penjualan tiket konser kampus dan seminar dengan kuota terbatas.
Tugas Besar 1 Komputasi Awan 2026–2027 · **Kelompok 5 · Studi Kasus K02**.

Setiap push/merge ke `main` otomatis melewati pipeline Jenkins:
**Checkout → Test → Build Image → Push Image → Deploy → Smoke Test → Concurrency Check**.

## Anggota & Peran

| Nama | NIM | Peran |
|---|---|---|
| Uray Faiz Muhajir | 102062430003 | Tech Lead / Backend |
| Favian Fauzan Jungjungan | 102062400150 | DevOps Engineer |
| Dimas Dwi Karunia Ramadhan | 102062400059 | Container Engineer |
| Fransiskus Xaverius Dimas Arya Desta | 102062400154 | QA Engineer & Tech Writer |

Image Docker Hub: [`viannnzn1221/tiketin`](https://hub.docker.com/r/viannnzn1221/tiketin) (tag nomor build + `latest`).

## Stack

| Bagian | Teknologi |
|---|---|
| Backend | Python 3.12, Flask 3, Gunicorn |
| Database | PostgreSQL 16 (produksi), SQLite (khusus test) |
| Test | pytest (16 test) |
| Container | Docker multi-stage, Docker Compose |
| CI/CD | Jenkins (Pipeline from SCM), GitHub webhook via Ngrok, Docker Hub |

Python dipilih karena didukung Azure App Service (dipakai lagi di Tugas Besar 2).

## Fitur

- **CRUD event** (nama, tanggal, harga, kuota) — khusus admin.
- **Pembelian tiket** 1–4 tiket per transaksi, setiap tiket mendapat **kode unik** (`TKT-XXXXXXXX`).
- **Daftar tiket pembeli** (`/api/tickets/me`).
- **Pembatalan tiket sebelum H-1**.
- Registrasi & login (token Bearer), halaman web sederhana di `/`.
- `GET /health` → status aplikasi + koneksi database.

## Aturan Bisnis (divalidasi di server & diuji)

| Aturan | Implementasi | Test |
|---|---|---|
| Tiket terjual tidak boleh melebihi kuota, termasuk saat pembelian bersamaan | Transaksi + `SELECT ... FOR UPDATE` pada baris event; constraint `CHECK (sold <= quota)` sebagai pengaman terakhir | `test_tiket_terjual_tidak_boleh_melebihi_kuota`, `test_pembelian_bersamaan_tidak_overselling` |
| Satu akun maksimal 4 tiket per event | Hitung tiket aktif milik akun di dalam transaksi yang sama | `test_satu_akun_maksimal_4_tiket_per_event` |
| Pembatalan mengembalikan kuota | Status tiket → `CANCELLED`, `sold` dikurangi 1 | `test_pembatalan_mengembalikan_kuota` |
| Pembatalan hanya sebelum H-1 | Ditolak jika hari ini ≥ (tanggal event − 1 hari), jadi paling lambat H-2 | `test_pembatalan_hanya_sebelum_h_minus_1` |

## Arsitektur

```mermaid
flowchart LR
    dev[Developer] -->|push / merge PR| gh[GitHub]
    gh -->|webhook /github-webhook/| ngrok[Ngrok] --> jenkins[Jenkins]
    jenkins -->|docker push :N & :latest| hub[(Docker Hub)]
    jenkins -->|docker compose pull & up -d| host
    subgraph host [Server / Laptop Jenkins]
        subgraph frontend [network frontend]
            app[app: Flask + Gunicorn :8000]
        end
        subgraph backend [network backend - internal]
            app --- db[(db: PostgreSQL 16<br/>volume db-data)]
        end
    end
    hub -.->|image| app
    user[Pengguna] -->|http://host:8000| app
```

Detail stage pipeline ada di [`docs/SETUP_JENKINS.md`](docs/SETUP_JENKINS.md); diagram gambar ada di folder `docs/`.

## Menjalankan di Lokal

**Tanpa Docker (development):**

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python -m pytest                     # jalankan semua test
python manage.py migrate && python manage.py seed   # SQLite lokal: tiketin-dev.db
python wsgi.py                       # buka http://localhost:8000
```

**Dengan Docker Compose (seperti produksi):**

```bash
cp .env.example .env                 # lalu isi nilainya
docker build -t <DOCKERHUB_USER>/tiketin:latest .   # atau: docker pull viannnzn1221/tiketin:latest
docker compose up -d
docker compose ps                    # app & db harus "healthy"
curl http://localhost:8000/health
```

Akun hasil seeder: admin (`ADMIN_EMAIL` / `ADMIN_PASSWORD` di `.env`) dan pembeli demo `pembeli@tiketin.local` / `pembeli123`.

## API

| Method | Endpoint | Akses | Keterangan |
|---|---|---|---|
| GET | `/health` | publik | `{"status","database","version"}`, 200 atau 503 |
| POST | `/api/auth/register` | publik | `{name, email, password}` |
| POST | `/api/auth/login` | publik | `{email, password}` → `{token}` |
| GET | `/api/auth/me` | login | data akun |
| GET | `/api/events` | publik | daftar event + sisa kuota |
| GET | `/api/events/{id}` | publik | detail event |
| POST | `/api/events` | admin | `{name, event_date, price, quota}` |
| PUT | `/api/events/{id}` | admin | ubah sebagian field |
| DELETE | `/api/events/{id}` | admin | ditolak jika sudah ada tiket terjual |
| POST | `/api/events/{id}/tickets` | login | beli tiket `{quantity: 1..4}` |
| GET | `/api/tickets/me` | login | daftar tiket milik pembeli |
| GET | `/api/tickets/{kode}` | login | detail tiket |
| POST | `/api/tickets/{kode}/cancel` | login | batalkan tiket (sebelum H-1) |

Header login: `Authorization: Bearer <token>`. Error dikirim sebagai `{"error": {"code", "message"}}`;
pelanggaran aturan bisnis memakai HTTP 409 (`SOLD_OUT`, `QUOTA_EXCEEDED`, `LIMIT_PER_ACCOUNT`, `CANCEL_DEADLINE_PASSED`, ...).

## Test Otomatis

| File | Isi |
|---|---|
| `tests/test_health.py` | `/health` 200 + database up; 503 jika database mati |
| `tests/test_auth.py` | register/login/me, email ganda, password salah, endpoint wajib login |
| `tests/test_events.py` | CRUD event admin, non-admin ditolak, validasi input, kuota < terjual ditolak |
| `tests/test_business_rules.py` | kuota, 50 pembelian paralel, maks. 4 tiket/akun, kode unik, pembatalan & H-1, tiket orang lain |

Test dijalankan di dalam container (`docker build --target test`), jadi mesin Jenkins tidak perlu Python.

## Tantangan DevOps K02 — Concurrency Check

Stage setelah Smoke Test menjalankan `scripts/concurrency_check.py` di dalam container app:
membuat event berkuota **20**, mendaftarkan 50 akun, lalu mengirim **50 permintaan pembelian serentak**.
Pipeline **gagal** jika tiket terjual ≠ 20 (overselling) atau ada respons selain 201/409.

## Struktur Folder

```
├── Jenkinsfile              # pipeline 7 stage
├── Dockerfile               # multi-stage: deps → test → runtime
├── compose.yaml             # app + db, network backend internal
├── .env.example             # contoh variabel rahasia
├── manage.py                # python manage.py migrate | seed
├── wsgi.py                  # entry point gunicorn
├── tiketin/                 # kode aplikasi
│   ├── services.py          # aturan bisnis
│   ├── db.py                # koneksi, transaksi, migrasi
│   ├── routes/              # endpoint HTTP
│   ├── migrations/          # file SQL migrasi
│   └── static/index.html    # halaman web
├── scripts/                 # smoke_test.py, concurrency_check.py
├── tests/                   # pytest
└── docs/                    # panduan setup, skenario demo, diagram
```


## Tubes 2: Cek Kesiapan Azure for Students
| Item | Hasil |
|---|---|
| Pemilik langganan | Dimas Dwi Karunia Ramadhan (Cloud Lead) |
| Region diizinkan | indonesiacentral, centralindia, malaysiawest, eastasia, indiasouthcentral |
| Region terpilih | Indonesia Central |
| Sisa kredit | $71 (per 14 Desember 2026) |
| Uji resource | storage account stk02tiketinuji dibuat lalu dihapus |
| Resource group | rg-k02-tiketin (kelompok=K02, matakuliah=komputasi-awan) |
| Contributor | Uray, Dimas Arya, Favian |
| Budget | $10/bulan, alert 50% dan 90% 
