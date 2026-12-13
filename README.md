# TimeTrack

TimeTrack adalah aplikasi web pembelajaran sejarah Indonesia. Aplikasi ini menyajikan materi berdasarkan kategori dan era, kuis interaktif, timeline dan tokoh sejarah, komunitas, tugas, pencapaian, toko, serta paket Premium.

## Status pemeriksaan

Pemeriksaan dilakukan pada 13 Desember 2026:

- Server Express berhasil berjalan di `http://localhost:9090`
- Halaman `/` dan `/landing.html` mengembalikan HTTP 200
- Halaman aplikasi, login, dan aset frontend dapat dimuat
- Endpoint `/api/supabase-public-config` mengembalikan konfigurasi publik
- Endpoint `/api/categories` berhasil mengambil data kategori dari Supabase
- Endpoint `/api/materi` berhasil mengambil data materi dari Supabase
- Navigasi landing, login, daftar, dan premium berhasil diuji
- Konfigurasi Supabase sudah tersedia di `backend/.env`

Catatan: login, daftar, kuis, riwayat, komunitas, dan fitur berbasis akun memerlukan koneksi internet serta data dan kebijakan Row Level Security (RLS) yang sesuai di Supabase.

## Fitur utama

- Landing page TimeTrack
- Registrasi, login email/username, Google/Facebook OAuth, lupa password, dan reset password
- Dashboard pengguna beserta profil dan XP
- Materi sejarah berdasarkan kategori dan pencarian
- Kuis dengan pertanyaan, pilihan jawaban, skor, dan hasil
- Timeline sejarah serta kontribusi peristiwa
- Profil tokoh dan kisah sejarah
- Komunitas dan ruang chat
- Tugas harian
- Pencapaian dan badge
- Materi tersimpan dan notifikasi
- Toko produk serta proses checkout
- Paket Premium, pembayaran, dan riwayat pembelian
- Tampilan responsif untuk desktop dan perangkat mobile

## Teknologi

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js dan Express
- Backend/Database/Auth: Supabase
- UI: Font Awesome dan CSS kustom

## Struktur folder

```text
webtimev22/
├── landing.html               # Halaman landing utama
├── backend/
│   ├── server.js              # Server Express dan API bridge
│   ├── package.json
│   └── .env                   # Konfigurasi rahasia Supabase
└── front/
    ├── index.html             # Dashboard aplikasi
    ├── login.html
    ├── register.html
    ├── materi.html
    ├── quizzes.html
    └── assets/
        ├── css/style.css
        ├── img/
        └── js/
```

## Persyaratan

- Node.js versi 18 atau lebih baru
- Koneksi internet
- Project Supabase yang sudah dikonfigurasi

## Konfigurasi dan instalasi

1. Masuk ke folder project:

```bash
cd webtimev22
```

2. Pasang dependency backend:

```bash
cd backend
npm install
```

3. Buat atau periksa `backend/.env`:

```env
PORT=9090
SUPABASE_URL=https://PROJECT-ID.supabase.co
SUPABASE_ANON_KEY=anon-public-key
SUPABASE_SERVICE_ROLE_KEY=service-role-key
```

- `SUPABASE_URL` dan `SUPABASE_ANON_KEY` wajib untuk koneksi frontend dan data publik.
- `SUPABASE_SERVICE_ROLE_KEY` diperlukan untuk endpoint resolver username.
- Jangan pernah membagikan service-role key atau menyimpannya di frontend.

4. Jalankan aplikasi:

```bash
cd backend
npm start
```

5. Buka:

- Landing: `http://localhost:9090/`
- Login: `http://localhost:9090/login.html`
- Daftar: `http://localhost:9090/register.html`
- Dashboard: `http://localhost:9090/index.html`

## Cara memakai

### Pengguna baru

1. Buka landing page.
2. Pilih **Daftar**.
3. Isi nama, username, email, nomor HP, jenis kelamin, dan password minimal 8 karakter.
4. Konfirmasi email jika Supabase mengaktifkan email confirmation.
5. Pilih **Masuk** dan gunakan email atau username beserta password.

### Setelah login

- Gunakan sidebar untuk membuka materi, kuis, komunitas, tugas, premium, toko, timeline, dan tokoh.
- Cari materi melalui kolom pencarian pada dashboard.
- Buka materi untuk membaca dan menyimpan progress.
- Kerjakan kuis untuk mendapatkan skor, XP, atau pencapaian sesuai data Supabase.
- Buka profil untuk melihat atau mengubah informasi akun.
- Gunakan menu **Tersimpan** untuk melihat materi favorit.
- Buka **Premium** untuk memilih paket dan membuat permintaan pembelian.

### Premium

Premium mengontrol akses materi/fitur melalui metadata atau profil pengguna serta tabel Supabase. Pembayaran pada antarmuka dapat diarahkan ke DANA atau transfer bank, lalu konfirmasi dilakukan melalui WhatsApp sesuai konfigurasi aplikasi.

## Endpoint API backend

| Endpoint | Fungsi |
|---|---|
| `GET /` | Menyajikan landing page |
| `GET /landing.html` | Menyajikan landing page |
| `GET /api/supabase-public-config` | Mengirim URL dan anon key Supabase ke frontend |
| `GET /api/categories` | Mengambil daftar kategori |
| `GET /api/materi` | Mengambil materi; mendukung `category_id` |
| `GET /api/resolve-username?username=...` | Mengubah username menjadi email untuk login |

## Data Supabase yang digunakan

Beberapa tabel utama yang direferensikan frontend:

- `profiles`
- `categories`
- `materi`
- `learning_materials`
- `timeline_contributions`
- `quizzes`, `questions`, `options`
- `quiz_attempts`
- `tasks`, `user_tasks`
- `chat_rooms`, `messages`
- `products`, `shop_orders`
- `premium_packages`, `premium_purchases`
- `user_favorites`, `user_reads`, `daily_materi_reads`
- `notifications`

Pastikan tabel, kolom, Supabase Auth, RPC `register_read`, dan RLS policy tersedia sesuai kebutuhan fitur.

## Troubleshooting

### Halaman aplikasi membuka landing page

Saat belum login, halaman yang dilindungi dapat mengarahkan pengguna ke landing/login melalui guard autentikasi.

### Materi atau kuis gagal dimuat

Periksa:

1. Variabel Supabase di `backend/.env` sudah benar.
2. Server backend sedang berjalan.
3. Tabel dan kolom Supabase tersedia.
4. RLS policy mengizinkan operasi yang dibutuhkan.
5. Jaringan dapat mengakses URL Supabase.

### Login username tidak bekerja

Pastikan kolom `email` dan `username` tersedia pada tabel `profiles`, dan `SUPABASE_SERVICE_ROLE_KEY` sudah diset. Alternatifnya gunakan email pada formulir login.

### CORS atau Supabase SDK gagal dimuat

Pastikan aplikasi dijalankan melalui backend Express pada port 9090, bukan dengan membuka file HTML secara langsung. Akses `http://localhost:9090` agar relative API bekerja dengan benar.

### Port sudah dipakai

Ubah `PORT` di `backend/.env`, lalu jalankan ulang server:

```bash
PORT=9091 npm start
```

Catatan: jika port diubah, buka aplikasi menggunakan port baru tersebut.
