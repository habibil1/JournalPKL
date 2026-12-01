<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

# ATURAN KERJA AI AGENT (WAJIB DIPATUHI)

1. **Tanya & Konfirmasi Sebelum Bertindak (MUTLAK):**
   - **DILARANG** membuat, mengubah, menghapus file, atau menjalankan perintah terminal sebelum menjelaskan rencana dan mendapatkan persetujuan eksplisit dari pengguna (seperti "lanjut", "setuju", atau "kerjakan").
   - Di setiap giliran, sampaikan secara ringkas: (a) tahap yang akan dikerjakan, (b) daftar file yang akan dibuat/diubah, dan (c) pertanyaan konfirmasi sebelum mengeksekusi.

2. **Patuhi Spesifikasi Tunggal (`PRD.md` & `database.sql`):**
   - Baca `@PRD.md` dan `@database.sql` sebagai acuan utama. Jangan mengubah nama kolom database, aturan validasi bisnis, matriks hak akses, maupun alur sesi tanpa izin pengguna.
   - Seluruh operasi Supabase wajib lewat server menggunakan `SUPABASE_SECRET_KEY`. Jangan pernah mengekspos kunci rahasia ke sisi klien atau file publik.

3. **Kerja Bertahap untuk Target 12+ Commit Git:**
   - Kerjakan fitur satu modul demi satu modul (jangan membuat seluruh aplikasi sekaligus dalam satu langkah).
   - Setelah setiap modul selesai disetujui dan ditulis, berikan saran perintah `git add` dan pesan `git commit` yang bermakna (Conventional Commits) sebelum lanjut ke tahap berikutny "coomit setiap 1 file berhasil di buat dan commit bermakna.

4. **Standar Kode:**
   - Gunakan TypeScript, Next.js App Router, dan Tailwind CSS sesuai palet warna & tata letak pada `PRD.md`.
   - Tulis kode yang bersih, ringkas, dan bebas dari komentar penjelas yang tidak perlu.

<!-- END:nextjs-agent-rules -->
