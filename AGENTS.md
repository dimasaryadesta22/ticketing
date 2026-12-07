# AGENTS.md: Aturan untuk AI coding agent

Baca file ini sebelum mengubah kode. Detail fitur ada di `SPEC.md`, peta kode ada di `ARCHITECTURE.md`, aturan tampilan ada di `DESIGN.md`.

## Proyek

Tiketin adalah platform tiket event berkuota (Kelompok 5, studi kasus K02, Komputasi Awan Telkom University Surabaya).
- Tubes 1: CI/CD Jenkins ke Docker Hub (`viannnzn1221/tiketin`). Sudah selesai.
- Tubes 2: deploy ke Azure, IaaS (VM + Docker Compose) dan PaaS (App Service + PostgreSQL Flexible Server). Sedang berjalan.

## Tech stack (jangan diganti)

| Bagian | Pakai | Jangan |
|---|---|---|
| Bahasa | Python 3.12 | versi lain |
| Web | Flask 3 + Blueprint, Gunicorn | FastAPI, Django |
| Database | PostgreSQL 16 (produksi), SQLite (khusus test) | MySQL, ORM (SQLAlchemy dll.) |
| Driver | `psycopg[binary]` v3 | psycopg2 |
| Test | pytest | unittest |
| Container | Docker multi-stage, Compose | — |

Dependensi baru hanya boleh ditambah kalau benar-benar perlu. Versinya harus di-pin di `requirements.txt`.

## Gaya kode

- SQL ditulis manual lewat `tiketin/db.py`, dengan placeholder `?`. Placeholder diubah otomatis ke `%s` untuk PostgreSQL. Jangan format string untuk nilai dari user.
- Logika bisnis ada di `tiketin/services.py`. Route di `tiketin/routes/` hanya mengurus request dan response.
- Error dikirim dengan raise `ValidationError` (422), `NotFound` (404), atau `BusinessRuleError(code, message)` (409) dari `tiketin/errors.py`. Format respons error selalu `{"error": {"code", "message"}}`.
- Pesan error dan komentar ditulis dalam bahasa Indonesia, singkat. Komentar menjelaskan alasan, bukan mengulang isi kode.
- Konfigurasi dibaca dari environment variable lewat `tiketin/config.py`. Tidak ada nilai rahasia yang di-hardcode.
- Perubahan skema dibuat sebagai file migrasi baru `tiketin/migrations/00N_nama.sql`. File migrasi lama tidak boleh diedit.

## Pantangan

- Jangan commit `.env`, password, atau connection string asli.
- Jangan melonggarkan aturan bisnis (kuota, maks. 4 tiket per akun, batas batal H-1) tanpa test baru.
- Jangan hapus `SELECT ... FOR UPDATE` atau constraint `CHECK (sold <= quota)`. Keduanya mencegah overselling.
- Jangan buka port database ke publik. Di Compose, `db` hanya ada di network `backend` yang internal.
- Jangan ubah nama image Docker Hub atau urutan stage `Jenkinsfile` tanpa persetujuan Cloud Lead.
- Di Azure: semua resource dibuat di `rg-k02-tiketin`, pakai tier gratis atau paling murah (VM B1s/B2ats v2, App Service F1, PostgreSQL B1MS), dan VM di-stop (deallocate) setelah dipakai.
- Jangan menulis klaim di README atau laporan yang tidak didukung bukti (screenshot, log, atau test).

## Sebelum selesai

```bash
python -m pytest            # semua test harus hijau
```
Kalau Compose atau Dockerfile berubah, jalankan juga `docker compose up -d`, lalu `curl localhost:8000/health`.
