# Jurnal PKL — Aplikasi Jurnal Harian Praktik Kerja Lapangan

Aplikasi web bagi murid Praktik Kerja Lapangan (PKL) untuk mencatat kegiatan harian menggunakan kode akses pribadi, serta memudahkan guru pembimbing memantau progres, menyetujui jurnal, atau meminta revisi beserta catatan.

## 1. Nama Aplikasi dan Alamat Vercel

- **Nama Aplikasi:** Jurnal PKL
- **Alamat Vercel:** https://jurnal-pkl-blond.vercel.app/

## 2. Cara Menjalankan di Laptop

### Persyaratan

- Node.js dan npm
- Proyek Supabase yang sudah dijalankan skrip `database.sql`

### Langkah Instalasi

1. Salin repositori dan masuk ke folder proyek:
   ```bash
   git clone https://github.com/habibil1/JournalPKL.git
   cd JournalPKL
   ```
2. Instal dependensi:
   ```bash
   npm install
   ```
3. Jalankan isi file `database.sql` di **SQL Editor** Supabase untuk membuat tabel `siswa`, tabel `jurnal`, aturan RLS, dan data contoh awal.
4. Buat file `.env.local` di akar proyek berisi variabel lingkungan berikut _(tanpa mengunggahnya ke Git)_:
   - `SUPABASE_URL` — URL proyek Supabase.
   - `SUPABASE_SECRET_KEY` — _secret key_ Supabase (`service_role`, khusus server).
   - `ADMIN_PASSWORD` — akuadminkaumember.
   - `SESSION_SECRET` — string acak rahasia untuk menandatangani cookie sesi (`HMAC-SHA256`).
5. Jalankan server pengembangan:
   ```bash
   npm run dev
   ```
   Buka `http://localhost:3000` di browser.

### Pemeriksaan Kode

```bash
npm run lint
npm run build
```

## 3. Daftar Halaman dan Fungsinya

| Halaman             | Fungsi                                                                                                                                                                                             |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`                 | Beranda aplikasi, ringkasan fitur, alur cara kerja, serta tautan masuk siswa (`/masuk`) dan admin (`/login`).                                                                                      |
| `/masuk`            | Halaman login siswa menggunakan kode akses pribadi (otomatis mengarahkan ke `/jurnal` bila sesi siswa aktif).                                                                                      |
| `/jurnal`           | Ruang siswa berisi 4 kartu metrik, banner catatan revisi, filter status & pencarian lewat URL, riwayat jurnal milik sendiri, dan tombol keluar.                                                    |
| `/jurnal/baru`      | Formulir pembuatan jurnal PKL baru (tanggal, durasi jam, kegiatan, kompetensi).                                                                                                                    |
| `/jurnal/[id]/ubah` | Formulir ubah jurnal milik sendiri; mengembalikan `404` untuk jurnal siswa lain dan terkunci bila status sudah `disetujui`.                                                                        |
| `/login`            | Halaman login admin/pembimbing menggunakan kata sandi admin (otomatis mengarahkan ke `/admin` bila sesi admin aktif).                                                                              |
| `/admin`            | Dashboard pembimbing berisi 4 kartu ringkasan, tabel rekap per siswa, daftar jurnal dengan filter siswa & status lewat URL, serta panel tinjau jurnal (`Setujui jurnal` / `Minta revisi`).         |
| `/admin/siswa`      | Kelola data siswa: lihat daftar & cari siswa, salin kode akses pribadi, tambah siswa baru (kode acak `PKL-XXXX` dibuat otomatis di server), dan hapus siswa (terkunci bila sudah memiliki jurnal). |

## 4. Aturan Bisnis dan Lapisan Penerapannya

| Aturan Bisnis                                                                            | Lapisan Server (Server Action)                                                                                 | Lapisan Basis Data (PostgreSQL)                                            |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Validasi tanggal (hari ini s.d. 7 hari ke belakang, zona `Asia/Jakarta`)                 | `validateJurnalInput` di `lib/validation.ts`                                                                   | `CHECK` constraint tanggal pada tabel `jurnal`                             |
| Maksimal 1 jurnal per hari per siswa                                                     | Penanganan error duplikat `23505` di `app/jurnal/actions.ts`                                                   | `UNIQUE (siswa_id, tanggal)` pada tabel `jurnal`                           |
| Panjang `kegiatan` (30–500), `kompetensi` (3–60), `durasi_jam` (bilangan bulat 1–10)     | `validateJurnalInput` di `lib/validation.ts`                                                                   | `CHECK` constraint pada kolom terkait                                      |
| Validasi data siswa (`nama` 3–40 huruf, `kelas`, `tempat_pkl`, `pembimbing` wajib diisi) | `validateSiswaInput` di `lib/validation.ts`                                                                    | `CHECK` constraint & `NOT NULL` pada tabel `siswa`                         |
| Isolasi kepemilikan & penguncian jurnal `disetujui`                                      | Pengecekan `siswa_id` sesi, `notFound()` untuk milik siswa lain, dan blokir edit jika `status === 'disetujui'` | -                                                                          |
| Reset status `revisi` menjadi `diajukan` & `catatan = null` saat disimpan siswa          | Logika update di `updateJurnal` (`app/jurnal/actions.ts`)                                                      | -                                                                          |
| Catatan revisi guru wajib minimal 5 karakter                                             | Validasi di `tinjauJurnal` (`app/admin/actions.ts`)                                                            | `CHECK` constraint `status <> 'revisi' OR char_length(trim(catatan)) >= 5` |
| Siswa yang sudah memiliki jurnal tidak dapat dihapus                                     | Pengecekan jumlah jurnal di `hapusSiswa` (`app/admin/siswa/actions.ts`)                                        | Foreign key `ON DELETE RESTRICT` pada `jurnal.siswa_id`                    |

## 5. Keamanan, Kunci, dan Row Level Security (RLS)

- **Kunci yang dipakai:** Seluruh operasi database dijalankan eksklusif di sisi server (`lib/supabase-admin.ts`) menggunakan `SUPABASE_SECRET_KEY`. Nilai `SUPABASE_SECRET_KEY`, `ADMIN_PASSWORD`, dan `SESSION_SECRET` hanya disimpan di `.env.local` / environment Vercel dan tidak pernah dikirim ke sisi klien maupun Git.
- **Sesi terpisah:** Sesi siswa (`pkl_student_session`) dan sesi admin (`pkl_admin_session`) disimpan dalam cookie `httpOnly` (`sameSite: "lax"`, `secure` di production) yang ditandatangani `HMAC-SHA256` menggunakan `SESSION_SECRET` serta diverifikasi dengan `crypto.timingSafeEqual`. Identitas siswa tidak pernah diambil dari parameter URL atau input form tersembunyi.
- **Row Level Security (RLS):** RLS aktif pada tabel `siswa` dan `jurnal`, dan seluruh hak akses peran publik (`anon` dan `authenticated`) dicabut (`REVOKE ALL`) tanpa policy apa pun, sehingga kunci publik tidak dapat membaca maupun menulis data pribadi.
- **Privasi kode siswa:** Kolom `kode` tidak pernah diambil pada halaman publik maupun sesi siswa; kode hanya dikelola oleh admin pada `/admin/siswa`.

## 6. Masalah yang Ditemukan, Penyebab, dan Perbaikannya

- **Gejala:** Saat menjalankan `next dev` dan membuka `/admin`, muncul error _Blocking Route_ (`Next.js encountered the unstable value Date.now() while prerendering`) pada `verifyToken` di `lib/session.ts`.
- **Penyebab:** Fitur _Cache Components_ di Next.js 16 melakukan pemeriksaan prerender terhadap Server Component sebelum mendeteksi penanda _request-time_ eksplisit, sehingga pemanggilan `Date.now()` saat validasi masa berlaku cookie ditolak pada fase prerender.
- **Perbaikan:** Menambahkan `await connection()` dari `next/server` pada `getStudentSession()` dan `getAdminSession()` di `lib/session.ts` serta `export const instant = false` pada rute dinamis agar pemeriksaan sesi dan waktu selalu dieksekusi pada _request time_.

## 7. Bagian yang Belum Selesai

- Pembatasan jumlah percobaan login (_rate limiting_) pada halaman masuk siswa (`/masuk`) dan masuk admin (`/login`) belum diterapkan.

## 8. Kode unik setiap siswa yang terdaftar

- Aditya Pratama : `PKL-X7N2A`
- Nadia Putri : `PKL-B4K8P`
- Bima Saputra : `PKL-M6R3T`
- Salsabila Rahma : `PKL-Q9L5D`
- Rafi Ramadhan : `PKL-H2W7F`
- Sugeng Racing Pratama : `PKL-LRDD`
- Pertalite Pertamax Bahlil : `PKL-5UMN`

