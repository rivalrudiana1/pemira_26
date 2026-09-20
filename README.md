# Sistem E-Voting Pemira

## 1. Tajuk Projek & Ringkasan
**Sistem E-Voting Pemilihan Raya (Pemira)**
Projek ini adalah sebuah sistem pengundian atas talian (e-voting) yang direka bagi memudah cara proses Pemilihan Raya Mahasiswa (Pemira). Melalui platform ini, mahasiswa dapat melakukan proses verifikasi yang telus, memilih calon wakil dari pelbagai program pengajian secara tepat, serta melihat perkembangan undian menerusi perwakilan graf yang sentiasa dikemas kini.

## 2. Teknologi yang Digunakan (Tech Stack)
- **Frontend**: Blade Templating, Tailwind CSS, Laravel Livewire v3 (Real-time reactivity)
- **Backend**: PHP 8.2+, Laravel v11.9
- **Panel Pentadbiran**: Filament v3.2 (Membina Panel CMS yang berkuasa)
- **Pangkalan Data**: MySQL atau SQLite

## 3. Ciri-Ciri Utama & Logik Perniagaan
- **Pengesahan Pengundi / Mahasiswa**: Pelajar mengesahkan identiti menerusi proses Log Masuk sebelum diizinkan mengundi berdasarkan NPM.
- **Pengundian Terkawal Mengikut Segmen**: Senarai calon ditapis mengikut jenis jawatan / Prodi bagi memelihara hak mengundi yang relevan (`/menuvote/{prodi}`, `/vote/{jenis_pemilihan}`).
- **Keselamatan Pendaftaran Undi**: Penyimpanan data pemilihan individu (melalui logik `VoteController`) bagi mencegah undian berganda.
- **Papan Pemuka Keputusan Langsung (Live Chart)**: Menggunakan teknologi Laravel Livewire (`PresmaLiveChart`) bagi mempamerkan graf pemeringkatan hasil kutipan suara (voting tally) secara "real-time" di `/hasilvote`.

## 4. Struktur Direktori Projek
- `app/Http/Controllers/`: Pemproses interaksi web asas seperti pendaftaran (*AuthController*), pilihan (*MenuVoteController*, *PaslonController*), dan kemasukan undi (*VoteController*).
- `app/Livewire/`: Mengandungi modul-modul interaktif *Livewire* seperti pengawalan pemaparan Live Chart pengundian.
- `routes/web.php`: Fail tetapan bagi mengurus laluan pautan portal awam dan mengundi.
- `composer.json`: Konfigurasi dependensi seperti `filament/filament` bagi kawalan belakang (backend administration).

## 5. Panduan Pemasangan & Cara Menjalankan Projek
Untuk menjalankan dan menguji sistem di komputer pelayan persendirian:

1. **Persediaan Vendor & Pakej**:
   ```bash
   composer install
   npm install
   ```
2. **Fail Persekitaran (.env)**:
   Salin `env.example` ke `.env` dan konfigurasikan sistem pangkalan data anda (Contoh: isikan kelayakan MySQL).
   ```bash
   cp .env.example .env
   ```
3. **Penyelarasan Pangkalan Data**:
   ```bash
   php artisan key:generate
   php artisan migrate
   ```
4. **Pembangunan Aset Tambahan & Server**:
   Sediakan Filament (jika diperlukan) dan jalankan:
   ```bash
   npm run dev
   php artisan serve
   ```

## 6. Endpoint API / Skema Pangkalan Data
Antara rute interaksi khusus bagi pengguna e-voting:
- `GET /login`, `POST /login` : Sistem Pengesahan NPM/Pelajar
- `GET /menuvote/{prodi}` : Menuju ke profil pengundian kategori prodi
- `GET /vote/{jenis_pemilihan}` : Paparan calon bagi suatu jawatan
- `POST /vote/{npm}` : Mengunci/menghantar (Submit) undian yang direkodkan ke DB.
- `GET /hasilvote` : Halaman interaktif siaran graf hasil kutipan keputusan langsung.
