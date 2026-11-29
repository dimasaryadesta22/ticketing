# Panduan Setup Pipeline (untuk DevOps Engineer: Favian)

Panduan ini membawa pipeline dari nol sampai satu `git push` memicu build hijau.
Kerjakan berurutan. Bagian yang menghasilkan screenshot untuk laporan diberi tanda 📸.

## 0. Gambaran Pipeline

| # | Stage | Perintah utama | Gagal jika |
|---|---|---|---|
| 1 | Checkout | `checkout scm` | repo tidak bisa diambil |
| 2 | Test | `docker build --target test` (menjalankan pytest) | ada test gagal |
| 3 | Build Image | `docker build --target runtime -t user/tiketin:N -t user/tiketin:latest` | Dockerfile error |
| 4 | Push Image | `docker login` (credential `dockerhub-credentials`) + `docker push` 2 tag | login/push gagal |
| 5 | Deploy | salin `.env` dari credential `tiketin-env`, `docker compose pull app && up -d` | compose error |
| 6 | Smoke Test | `docker compose exec -T app python scripts/smoke_test.py` | `/health` bukan 200 |
| 7 | Concurrency Check | `docker compose exec -T app python scripts/concurrency_check.py` | terjual ≠ 20 |

Smoke Test dan Concurrency Check dijalankan **di dalam container app** yang baru di-deploy, memanggil
`http://localhost:8000`. Cara ini tetap berfungsi baik Jenkins dipasang langsung di Windows/Linux
maupun di dalam container Docker (di mana `localhost` milik Jenkins berbeda dengan milik host).

## 1. Persiapan GitHub (pemilik repo: Dimas Arya Desta)

1. Repo `dimasaryadesta22/ticketing` → **Settings → Collaborators** → undang 3 anggota lain + akun dosen.
   Uray (Tech Lead) perlu akses *Write* agar bisa me-review dan merge PR.
2. **Settings → Branches → Add branch protection rule** (atau *Rulesets*) untuk `main`:
   centang **Require a pull request before merging**. Mulai sekarang `main` hanya berubah lewat PR.

## 2. Persiapan Docker Hub

1. Login ke hub.docker.com dengan akun kelompok.
2. **Account Settings → Personal access tokens → Generate new token**, izin **Read & Write**.
   Simpan token-nya (hanya muncul sekali). Repository `tiketin` akan dibuat otomatis saat push pertama.
3. Baris `DOCKERHUB_USER = ...` di **`Jenkinsfile`** berisi username Docker Hub kelompok (`viannnzn1221`).

## 3. Menjalankan Jenkins

Ikuti Modul 2 (Opsi A atau B). Yang wajib ada di mesin Jenkins: **Docker + Docker Compose v2** dan **Git**.

- **Jenkins di Windows (service):** buka `services.msc` → *Jenkins* → *Log On* → pilih akun Windows kalian
  (bukan *Local System*), lalu restart service. Tanpa ini Jenkins sering tidak bisa memakai Docker Desktop.
  Pastikan Docker Desktop menyala sebelum build.
- **Jenkins di container Docker:** container Jenkins harus punya Docker CLI + plugin compose dan
  me-mount `/var/run/docker.sock` **hanya di mesin sendiri**. Jangan pernah membuka Docker socket ke publik.

Plugin yang dibutuhkan (umumnya sudah ada di *suggested plugins*): **Git, GitHub, Pipeline,
Pipeline: Stage View, Credentials Binding**.

## 4. Akun Jenkins untuk Dosen

1. **Manage Jenkins → Users → Create User**, contoh username `dosen-cc`, password kuat.
2. **Manage Jenkins → Security → Authorization**: pilih *Logged-in users can do anything*,
   **hapus centang** *Allow anonymous read access* (dashboard tidak boleh terbuka tanpa login).
3. Catat username & password untuk dicantumkan di laporan.

## 5. Jenkins Credentials 📸

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

| ID (harus persis) | Kind | Isi |
|---|---|---|
| `dockerhub-credentials` | Username with password | Username Docker Hub + **Personal Access Token** (bukan password akun) |
| `tiketin-env` | Secret file | Upload file `.env` (salin dari `.env.example`, isi nilai asli) |
| `github-credentials` | Username with password | Hanya jika repo private: username GitHub + GitHub PAT |

📸 Screenshot halaman daftar credentials (nilai rahasia tampil tersembunyi).

> Isi `DOCKERHUB_USER` di file `.env` sama dengan di `Jenkinsfile`. Gunakan huruf/angka untuk password database.

## 6. Membuat Job 📸

1. **New Item** → nama `tiketin-pipeline` → **Pipeline** → OK.
2. **Triggers**: centang **GitHub hook trigger for GITScm polling**.
3. **Pipeline**:
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**, Repository URL: `https://github.com/dimasaryadesta22/ticketing.git`
   - Credentials: `github-credentials` (hanya jika private)
   - Branch Specifier: `*/main`
   - Script Path: `Jenkinsfile`
4. Save → **Build Now** sekali untuk memastikan job jalan (setelah ini build dipicu webhook).

📸 Screenshot konfigurasi job (trigger + Pipeline from SCM).

## 7. Ngrok + Webhook GitHub 📸

1. Daftar di ngrok.com, lalu `ngrok config add-authtoken <TOKEN>`.
2. Disarankan memakai **static domain gratis** (dashboard ngrok → *Domains*) agar URL tidak berubah:
   ```bash
   ngrok http --url=nama-kelompok.ngrok-free.app 8080
   # ngrok versi lama: ngrok http --domain=nama-kelompok.ngrok-free.app 8080
   ```
   Tanpa static domain: `ngrok http 8080` (URL berubah setiap ngrok dinyalakan ulang → webhook harus diubah lagi).
3. Jenkins: **Manage Jenkins → System → Jenkins URL** = URL ngrok tersebut.
4. GitHub repo → **Settings → Webhooks → Add webhook**:
   - Payload URL: `https://nama-kelompok.ngrok-free.app/github-webhook/` (garis miring di akhir wajib)
   - Content type: `application/json`
   - Event: *Just the push event* → Add webhook.
5. Cek tab **Recent Deliveries**: harus ada centang hijau (HTTP 200). 📸

## 8. Build Pertama Lewat Webhook 📸

1. Buat perubahan kecil di branch, buka PR, merge ke `main`.
2. Jenkins otomatis menjalankan build (tertulis *Started by GitHub push*).
3. Screenshot untuk laporan:
   - 📸 **Stage View** dengan semua stage hijau
   - 📸 **Console log** bagian `docker push` (tag `N` dan `latest`)
   - 📸 **Docker Hub** → repository `tiketin` → tab *Tags* (nomor build + `latest`)
   - 📸 Terminal `docker compose ps` (app & db **healthy**)
   - 📸 Browser `http://localhost:8000` dan `http://localhost:8000/health`

## 9. Masalah yang Sering Terjadi

| Gejala | Penyebab & solusi |
|---|---|
| `docker: command not found` / `permission denied ... docker.sock` | Jenkins tidak punya akses Docker. Windows: ubah *Log On* service. Linux: `sudo usermod -aG docker jenkins` lalu restart Jenkins. |
| `required variable DOCKERHUB_USER is missing` | Credential `tiketin-env` belum dibuat/ID salah. |
| `denied: requested access to the resource is denied` saat push | `DOCKERHUB_USER` di Jenkinsfile tidak sama dengan akun pada `dockerhub-credentials`. |
| Webhook merah 404/502 | Ngrok mati, URL berubah, atau lupa `/github-webhook/` di akhir. |
| Build tidak terpicu padahal webhook hijau | Trigger *GitHub hook trigger for GITScm polling* belum dicentang, atau sudah dicentang tapi job belum pernah di-*Build Now* sekali. |
| `entrypoint.sh: not found` saat container start | File ber-CRLF. Sudah ditangani `.gitattributes` + `sed` di Dockerfile; pastikan kedua file ikut di-commit. |
| Port 8000 sudah dipakai | Ubah `APP_PORT` di `.env` (credential `tiketin-env`). |

## 10. Selama Masa Penilaian

- Nyalakan Jenkins + ngrok hanya saat dibutuhkan (demo/penilaian), lalu matikan kembali.
- Pastikan akun dosen bisa login lewat URL ngrok sebelum mengumpulkan laporan.
