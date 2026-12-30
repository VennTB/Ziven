# ARCHITECTURE — CatatTugas

Rancangan teknis awal. Masih berupa poin-poin dan dapat berubah saat pengembangan dimulai.

## 1. Gambaran umum

- Aplikasi web satu halaman (single-page) yang berjalan di browser.
- Versi awal tanpa server: data disimpan di browser pengguna.
- Fokus pada kesederhanaan agar mudah dipelajari dan dikembangkan.

## 2. Komponen utama

- **Antarmuka (UI):** daftar tugas, formulir tambah/ubah tugas, filter kategori.
- **Logika aplikasi:** tambah, ubah, hapus, tandai selesai, urutkan, dan saring tugas.
- **Penyimpanan:** `localStorage` browser untuk versi awal.

## 3. Model data: Tugas

- `id` — penanda unik.
- `judul` — teks singkat, wajib diisi.
- `deskripsi` — teks tambahan, opsional.
- `tenggat` — tanggal, opsional.
- `prioritas` — rendah / sedang / tinggi.
- `kategori` — misalnya Kuliah, Kerja, Pribadi.
- `selesai` — benar/salah.
- `dibuatPada` — waktu tugas dibuat.

## 4. Alur utama

1. Pengguna membuka aplikasi → daftar tugas dimuat dari penyimpanan.
2. Pengguna menambah tugas → tugas disimpan → daftar diperbarui.
3. Pengguna menandai selesai → status berubah → tugas pindah ke bagian selesai.
4. Pengguna memfilter kategori → daftar menampilkan tugas yang sesuai.

## 5. Pengembangan lanjutan (belum dikerjakan)

- Backend dan database agar data tersinkron antarperangkat.
- Login pengguna.
- Pengingat sebelum tenggat.
