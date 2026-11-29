# Skenario Demo & Bukti untuk Laporan

Demo gagal–pulih: **Dimas Dwi** (membuat PR bug & PR fix), **Favian** (screenshot Jenkins), **Uray** (merge).

## A. Uji Gagal–Pulih (Quality Gate) 📸

Tujuan: membuktikan pipeline **berhenti di stage Test** ketika aturan bisnis rusak, aplikasi lama
**tetap berjalan**, lalu pipeline **hijau lagi** setelah diperbaiki.

1. Catat versi yang sedang berjalan:
   ```bash
   curl http://localhost:8000/health
   # {"status":"ok","database":"up","version":"<N>-<commit>"}
   ```
2. Buat branch `demo/bug-batas-tiket`, ubah `tiketin/config.py`:
   ```python
   MAX_TICKETS_PER_ACCOUNT = 5      # bug: seharusnya 4
   ```
   Commit, push, buka PR, merge ke `main`.
3. Jenkins otomatis build → **merah di stage Test**. Di console log terlihat:
   ```
   FAILED tests/test_business_rules.py::test_satu_akun_maksimal_4_tiket_per_event
   ```
   Stage Build Image, Push, Deploy, dst. tidak dijalankan.
   - 📸 Stage View build merah
   - 📸 Potongan console log test yang gagal
4. Jalankan lagi `curl http://localhost:8000/health` → `version` **masih versi lama** (aplikasi lama tetap jalan). 📸
5. Buat branch `fix/batas-tiket`, kembalikan ke `MAX_TICKETS_PER_ACCOUNT = 4`, PR, merge.
6. Build berikutnya **hijau semua stage**. 📸 Stage View yang memperlihatkan build merah lalu hijau.

## B. Tantangan DevOps: Concurrency Check 📸

Setiap build hijau sudah membuktikannya. Ambil dari console log stage *Concurrency Check*:

```
[concurrency] event uji #7 dibuat, kuota 20
[concurrency] 50 akun pembeli siap
[concurrency] 50 request paralel selesai dalam 0.9 detik
[concurrency] status HTTP: {201: 20, 409: 30}
[concurrency] berhasil (201) = 20, ditolak (409) = 30, sold di database = 20
[concurrency] OK - tiket terjual tepat 20, tidak terjadi overselling
```

**Bukti tambahan (opsional, nilai plus):** tunjukkan bahwa stage ini benar-benar menangkap masalah.
Di branch percobaan, hapus ` FOR UPDATE` pada query pertama di fungsi `purchase_tickets`
(`tiketin/services.py`), lalu merge. Hasil yang diharapkan:

- Test `test_pembelian_bersamaan_tidak_overselling` mungkin tetap lolos karena test memakai SQLite,
  yang selalu mengunci seluruh database saat menulis.
- Di PostgreSQL produksi, stage **Concurrency Check merah**: sebagian request mendapat HTTP 500,
  karena constraint `CHECK (sold <= quota)` menolak penjualan lebih. Data tetap aman, tetapi pengguna
  mendapat error, bukan pesan "Tiket habis".

Kembalikan perubahannya lewat PR berikutnya. Bukti ini menjelaskan mengapa row lock diperlukan.

## C. Checklist Screenshot Laporan

Setiap screenshot harus memperlihatkan **username Jenkins/Docker Hub** dan **nama repository** kelompok.

- [ ] Webhook GitHub → Recent Deliveries centang hijau
- [ ] Jenkins Credentials (nilai tersembunyi)
- [ ] Konfigurasi job (trigger webhook + Pipeline script from SCM)
- [ ] Stage View 7 stage hijau
- [ ] Console log `docker push` dua tag
- [ ] Docker Hub tab Tags (nomor build + latest)
- [ ] `docker compose ps` — app & db healthy
- [ ] Aplikasi di browser (`http://localhost:8000`)
- [ ] Respons `/health`
- [ ] Build merah di Test lalu hijau (bagian A)
- [ ] Console log Concurrency Check (bagian B)
- [ ] GitHub → Insights → Contributors (commit setiap anggota) dan daftar PR yang di-merge
