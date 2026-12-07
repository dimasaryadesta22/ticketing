# DESIGN.md: Aturan tampilan Tiketin

Semua perubahan di `tiketin/static/` wajib mengikuti file ini.

## Arah

Kesannya seperti panggung saat lampu sorot menyala: gelap, hangat, dan fokus ke acara. Foto acara jadi pusat perhatian, sedangkan UI tetap tenang. Hanya ada satu warna aksen, yaitu kuning amber dari lampu sorot.

## Warna

Semua warna ditulis dengan `light-dark(terang, gelap)`, jadi otomatis ikut mode.

| Token | Terang | Gelap | Untuk |
|---|---|---|---|
| `--bg` | `#f7f5f2` | `#0e0d0c` | latar halaman |
| `--surface` | `#ffffff` | `#181614` | kartu, dialog, tabel |
| `--surface-2` | `#efece7` | `#221f1c` | input, sel kepala tabel |
| `--line` | `#e2ddd5` | `#2e2a26` | garis dan border |
| `--ink` | `#1c1917` | `#f5f2ee` | teks utama |
| `--muted` | `#6b6560` | `#a8a29e` | teks kedua, label |
| `--accent` | `#b45309` | `#f5b041` | tombol utama, sisa kuota, fokus |
| `--on-accent` | `#ffffff` | `#1c1206` | teks di atas aksen |
| `--ok` | `#15803d` | `#4ade80` | status Aktif |
| `--bad` | `#b91c1c` | `#f87171` | Hapus, Dibatalkan, error |

Hero selalu gelap di kedua mode, karena fotonya memang gelap. Teks di hero selalu `#fff`.

## Tipografi

- Font: `system-ui` (Segoe UI, SF, Roboto). Tidak ada font dari CDN, supaya halaman tetap jalan tanpa internet.
- Judul hero `clamp(2rem, 5vw, 3.75rem)`, berat 800, `letter-spacing: -0.02em`, line-height 1.05.
- Judul section 1.375rem/700. Judul kartu 1.0625rem/700, maksimal 2 baris.
- Teks biasa 1rem/1.5. Teks kecil 0.8125rem.
- Kode tiket memakai `ui-monospace`, berat 700, `letter-spacing: 0.06em`.
- Angka (harga, kuota) memakai `font-variant-numeric: tabular-nums`.

## Bentuk dan jarak

- Radius: kartu dan dialog 14px, tombol dan input 10px, badge 999px.
- Skala jarak: 4, 8, 12, 16, 24, 32, 48, 64 px.
- Lebar konten maksimal 1200px, padding samping `clamp(16px, 4vw, 40px)`.
- Bayangan cuma ada di dialog dan kartu saat hover.

## Komponen

- **Tombol utama:** isi `--accent`, teks `--on-accent`, tinggi 44px.
- **Tombol kedua:** transparan, border `--line`, teks `--ink`.
- **Tombol bahaya:** transparan, border dan teks `--bad`.
- **Kartu event:** foto 16:9 di atas, lalu judul, tanggal dan harga, bar kuota, dan badge "Sisa N" / "Habis" di pojok foto.
- **Tiket:** bentuk tiket sobek (potongan setengah lingkaran dan garis putus-putus), foto event di sisi kiri.
- **Dialog:** `<dialog>` native dengan `showModal()`. Konfirmasi hapus dan batal juga memakai dialog, tidak memakai `confirm()`.
- **Toast:** pojok bawah tengah, `role="status"`.

## Gambar

| File | Dipakai untuk |
|---|---|
| `img/hero.webp` | latar hero |
| `img/konser.webp` | event yang namanya mengandung konser, musik, festival, atau tidak cocok dengan kategori lain |
| `img/seminar.webp` | event yang namanya mengandung seminar, talkshow, atau kuliah umum |
| `img/workshop.webp` | event yang namanya mengandung workshop, pelatihan, kelas, atau bootcamp |

Semua foto dari Pexels (lisensi bebas pakai), format WebP. Hero lebar 1920px, kartu lebar 960px. Foto memakai `alt=""` karena hanya dekorasi, karena nama event sudah tertulis sebagai teks.

## Boleh

- Satu warna aksen untuk satu hal penting per layar (tombol beli, sisa kuota).
- Teks singkat dan langsung: "Beli tiket", "Sisa 12", "Batal paling lambat H-2".
- Ikuti mode sistem secara default. Tombol mode hanya untuk menimpa.

## Jangan

- Jangan pakai gradasi ungu-biru, efek kaca (glassmorphism), atau emoji di tombol.
- Jangan pakai teks miring di judul.
- Jangan pakai `confirm()`, `alert()`, atau `innerHTML` untuk data dari server.
- Jangan pakai lebih dari satu warna aksen.
- Jangan pakai kata kosong seperti "pengalaman tak terlupakan" atau "seamless".
- Jangan memuat library atau font dari CDN.
