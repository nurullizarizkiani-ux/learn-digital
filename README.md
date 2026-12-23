# Learn Digital

LMS pelatihan TIK gratis dengan dua peran:
- `student` — siswa
- `teacher_admin` — guru sekaligus admin, satu dashboard pengelola

## Jalankan demo
1. Ekstrak ZIP.
2. Buka `index.html` di Chrome.
3. Pilih Masuk sebagai Siswa atau Guru/Admin.
4. Tekan tombol demo di halaman login untuk mencoba dashboard.

Mode demo memakai data contoh dan tidak menyimpan akun, progres, nilai, atau sertifikat ke server.

## Aktifkan akun sungguhan dengan Supabase
1. Buat project di https://supabase.com.
2. Buka SQL Editor, jalankan seluruh isi `supabase/schema.sql`.
3. Salin Project URL dan anon/public key dari Project Settings → API.
4. Isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` pada `config.js`. Anon key memang untuk frontend; jangan pernah masukkan service_role key.
5. Daftarkan akun Guru/Admin dari halaman daftar. Setelah itu, dari SQL Editor, cari UUID akun di Authentication → Users lalu jalankan:
   `update public.profiles set role='teacher_admin' where id='UUID_AKUN_PENGELOLA';`
6. Daftarkan akun siswa biasa melalui halaman daftar. Semua pendaftaran baru otomatis menjadi siswa.
7. Untuk hosting, unggah folder proyek ke layanan hosting static seperti Netlify, Vercel, atau GitHub Pages. Jika menggunakan GitHub Pages, pastikan konfigurasi Supabase sudah benar.

## Aktifkan AI Tutor
1. Instal Supabase CLI dan hubungkan folder ini ke project Supabase.
2. Deploy Edge Function `ai-tutor` dari folder `supabase/functions/ai-tutor`.
3. Atur secrets di project Supabase:
   - `OPENAI_API_KEY` = API key milik pengelola
   - `OPENAI_MODEL` = model yang tersedia pada akun API (opsional)
4. Jangan pernah menaruh API key AI di `config.js`, HTML, atau JavaScript browser.

Contoh perintah (di terminal dengan Supabase CLI):
```bash
supabase login
supabase link --project-ref PROJECT_REF
supabase secrets set OPENAI_API_KEY=YOUR_SECRET_KEY
supabase functions deploy ai-tutor
```

## Catatan sebelum dipublikasikan
Ini adalah fondasi aplikasi/MVP, bukan LMS produksi yang sudah selesai diuji. UI demo berjalan tanpa backend. Supabase mengaktifkan autentikasi dan struktur data dasar. Fitur pengelolaan kursus, progres, ujian otomatis, penerbitan sertifikat, moderasi konten, audit log, dan pengujian keamanan masih perlu diselesaikan dan diuji sebelum digunakan publik. Guru/Admin harus dipromosikan secara manual oleh pemilik project; pemilihan role pada halaman login tidak memberikan hak akses.
