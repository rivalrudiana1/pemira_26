# Sistem E-Voting Pemira

## 1. Judul Proyek & Ringkasan
**Sistem E-Voting Pemilihan Raya (Pemira)**
Proyek ini adalah sebuah sistem pemungutan suara *online* (e-voting) yang dirancang untuk mempermudah proses Pemilihan Raya Mahasiswa (Pemira). Melalui platform ini, mahasiswa dapat melakukan proses verifikasi yang transparan, memilih calon perwakilan dari berbagai program studi secara akurat, serta memantau perkembangan perolehan suara melalui representasi grafik yang selalu diperbarui.

## 2. Teknologi yang Digunakan (Tech Stack)
- **Frontend**: Blade Template Engine, Tailwind CSS, Laravel Livewire v3 (*Real-time reactivity*)
- **Backend**: PHP 8.2+, Laravel v11.9
- **Panel Administrasi**: Filament v3.2 (Membangun Panel CMS yang handal)
- **Database**: MySQL atau SQLite

## 3. Fitur Utama & Logika Bisnis
- **Otentikasi Pemilih / Mahasiswa**: Pelajar memverifikasi identitas melalui proses Login sebelum diizinkan memilih berdasarkan NPM.
- **Pemungutan Suara Terkontrol Berdasarkan Segmen**: Daftar calon (*Paslon*) difilter menurut jenis jabatan / Prodi untuk memastikan hak pilih yang relevan (`/menuvote/{prodi}`, `/vote/{jenis_pemilihan}`).
- **Keamanan Pendaftaran Suara**: Penyimpanan data pemilihan individu (melalui logika `VoteController`) untuk mencegah pemilihan ganda.
- **Dashboard Hasil *Real-Time* (Live Chart)**: Menggunakan teknologi Laravel Livewire (`PresmaLiveChart`) untuk menampilkan grafik peringkat hasil perolehan suara secara langsung di `/hasilvote`.

## 4. Struktur Direktori Proyek
- `app/Http/Controllers/`: Memproses interaksi web dasar seperti autentikasi (*AuthController*), seleksi kandidat (*MenuVoteController*, *PaslonController*), dan input suara (*VoteController*).
- `app/Livewire/`: Berisi modul-modul interaktif *Livewire* seperti pengontrolan tampilan Live Chart perolehan suara.
- `routes/web.php`: File pengaturan untuk mengelola rute portal publik dan halaman *voting*.
- `composer.json`: Konfigurasi *dependencies* seperti `filament/filament` untuk kontrol manajemen *backend* (admin).

## 5. Panduan Instalasi & Cara Menjalankan Proyek
Untuk menjalankan dan menguji sistem di server pengembangan:

1. **Persiapan *Dependencies* & *Package***:
   ```bash
   composer install
   npm install
   ```
2. **File *Environment* (.env)**:
   Salin `env.example` ke `.env` dan konfigurasikan sistem database Anda (Contoh: isikan kredensial MySQL).
   ```bash
   cp .env.example .env
   ```
3. **Penyelarasan Database (Migration)**:
   ```bash
   php artisan key:generate
   php artisan migrate
   ```
4. **Build Aset Tambahan & Server**:
   Siapkan Filament (jika diperlukan) dan jalankan:
   ```bash
   npm run dev
   php artisan serve
   ```

## 6. Endpoint API / Skema Database
Beberapa rute (*routes*) interaksi khusus bagi pengguna e-voting:
- `GET /login`, `POST /login` : Sistem Otentikasi NPM/Mahasiswa
- `GET /menuvote/{prodi}` : Menuju ke profil pemungutan suara kategori prodi
- `GET /vote/{jenis_pemilihan}` : Tampilan calon (*paslon*) untuk suatu jabatan
- `POST /vote/{npm}` : Mengunci dan mengirim (Submit) pilihan suara yang dicatat ke database.
- `GET /hasilvote` : Halaman interaktif siaran grafik hasil perolehan suara secara langsung.
