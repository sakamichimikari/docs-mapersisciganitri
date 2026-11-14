# Panduan Deploy ke Produksi (Fase 4)

> Perintah `php artisan`, `composer`, `npm` dijalankan di folder repo **app** (`app-sdn110pasirkaliki`), bukan di repo docs ini.

Langkah demi langkah dari nol sampai website **SDN 110 Pasirkaliki Komarabudi** benar-benar live. Mengikuti keputusan di repo docs: shared hosting cPanel di Indonesia + Cloudflare + Brevo + backup ke Google Drive (`02-STACK.md`, `06-SECURITY.md`, `08-SECURITY-THREAT-MODEL.md`).

> Tanda: 👤 = dilakukan pihak sekolah / pemegang akun · 🛠 = dilakukan developer · ⚠️ = jangan dilewati.
> Perkiraan waktu: 1–2 hari kerja (paling lama menunggu domain `.sch.id` dan verifikasi Brevo).

---

## 0. Gambaran produksi

```
Pengunjung ──HTTPS──> Cloudflare (DNS, SSL, WAF, cache aset) ──> Shared hosting cPanel
                                                                   ├─ ~/app            (kode Laravel, di LUAR public_html)
                                                                   ├─ ~/app/public     ← document root domain
                                                                   ├─ MySQL/MariaDB
                                                                   └─ cron tiap menit: php artisan schedule:run
Email OTP/undangan ──SMTP──> Brevo (domain .sch.id terverifikasi SPF/DKIM/DMARC)
Backup harian (zip terenkripsi) ──> disk hosting + Google Drive akun sekolah
```

## 1. Siapkan akun & data (👤, sebelum mulai)

| # | Yang disiapkan | Catatan |
|---|----------------|---------|
| 1 | **Domain `.sch.id`** (mis. `sdn110pasirkaliki.sch.id`) | Daftar di registrar PANDI dengan surat keterangan sekolah + NPSN. Lihat docs `10-DATA-REQUEST-SEKOLAH.md` A4 |
| 2 | **Shared hosting cPanel Indonesia** | Syarat di §2 |
| 3 | **Akun Cloudflare** (gratis) | Pakai email sekolah, aktifkan 2FA |
| 4 | **Akun Brevo** (gratis, 300 email/hari) | Daftar jauh hari: akun baru bisa ditinjau dulu sebelum boleh mengirim |
| 5 | **Akun Google milik sekolah** | Untuk menyimpan backup (bukan akun pribadi guru) |
| 6 | **Tempat menyimpan rahasia** | Pengelola kata sandi atau amplop tertutup yang dipegang kepsek + operator: `APP_KEY`, `BLIND_INDEX_KEY`, password backup, password cPanel |
| 7 | **Data sekolah** | Logo, warna, nama kepsek, foto, dll. (docs `10`). Bisa diisi setelah live, lewat panel |

⚠️ Semua akun di atas atas nama/email **sekolah**, dengan 2FA aktif. Developer cukup diundang sebagai pengguna tambahan (docs 08 §4.4).

## 2. Pilih & beli hosting (👤 + 🛠)

**Rekomendasi: DomaiNesia paket Nimbus Go, server Jakarta** (± Rp32.000/bulan, garansi uang kembali 30 hari). Alasan, biaya, dan penyedia lain yang dicek ada di [02-STACK §2a](02-STACK.md#2a-rekomendasi-penyedia-dicek-di-situs-penyedia-14-nov-2026-belum-dibeli). Sebelum membayar, tanyakan ke CS: PHP 8.3, Composer lewat SSH, dan cron tiap 1 menit.

Manfaatkan masa garansi sebagai **uji coba**: deploy dengan konfigurasi produksi (`APP_ENV=production`), isi beberapa data **fiktif** lewat panel (seeder demo sengaja menolak jalan di luar `local`/`testing`), cek semua di §14, dan bila ada yang tidak jalan di hosting itu, minta refund sebelum 30 hari. Setelah lolos, kosongkan database (`migrate:fresh --force` lalu `db:seed --class=RoleSeeder --force`) dan hapus file unggahan uji di `storage/app` sebelum dipakai data asli.

Pastikan paket hosting memiliki:

- [ ] **PHP 8.3** (bisa dipilih di cPanel "Select PHP Version" / "MultiPHP Manager")
- [ ] Ekstensi PHP: `intl`, `zip`, `gd`, `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, `bcmath`, `curl`, `exif`
- [ ] **Akses SSH / Terminal** dan **Composer** (wajib untuk menjalankan perintah `php artisan`)
- [ ] **Cron job tiap 1 menit** (beberapa penyedia membatasi 5 menit, 15 menit, atau 1 jam: tidak cocok)
- [ ] MySQL 8 / MariaDB 10.6+
- [ ] Penyimpanan ≥ 2 GB, server di Indonesia
- [ ] Isolasi akun (CloudLinux/CageFS) dan **2FA** untuk login cPanel

Setelah membeli: aktifkan 2FA cPanel, ganti password default, catat IP server.

## 3. Domain → Cloudflare (👤 + 🛠)

1. Tambahkan domain di Cloudflare (paket Free). Cloudflare memberi 2 nameserver.
2. Di registrar `.sch.id`, ganti nameserver ke milik Cloudflare. Tunggu status **Active** (bisa sampai 24 jam).
3. Di Cloudflare → **DNS**:
   | Tipe | Nama | Isi | Proxy |
   |------|------|-----|-------|
   | A | `@` | IP server hosting | 🟠 Proxied |
   | CNAME | `www` | `@` | 🟠 Proxied |
   Catatan email Brevo (SPF/DKIM/DMARC) ditambahkan di §8.
4. **SSL/TLS → Overview**: pilih **Full (strict)**.
   - Di cPanel → **SSL/TLS Status**, jalankan AutoSSL untuk domain. Atau pakai **Origin Certificate** dari Cloudflare (SSL/TLS → Origin Server → Create Certificate), lalu pasang di cPanel → SSL/TLS → Manage SSL sites.
5. **SSL/TLS → Edge Certificates**: aktifkan **Always Use HTTPS** dan **Automatic HTTPS Rewrites**. Aktifkan **HSTS** setelah situs dipastikan normal (§12).

## 4. Database (🛠 di cPanel)

1. cPanel → **MySQL Databases** → buat database, mis. `akun_sdn110`.
2. Buat **dua user** (docs 08 §4.1):
   - `akun_app` → hak **SELECT, INSERT, UPDATE, DELETE, LOCK TABLES, CREATE TEMPORARY TABLES** saja (dipakai aplikasi sehari-hari).
   - `akun_migrate` → **ALL PRIVILEGES** (hanya dipakai saat migrasi/deploy).
3. Password panjang & acak; simpan di tempat rahasia (§1 no. 6).
4. Pastikan **Remote MySQL** kosong (database hanya bisa diakses dari server sendiri).

## 5. Atur PHP (🛠 di cPanel)

1. **Select PHP Version** → 8.3 → centang ekstensi di §2.
2. **Options / MultiPHP INI Editor**:
   ```ini
   memory_limit = 256M
   upload_max_filesize = 8M
   post_max_size = 10M
   max_execution_time = 60
   expose_php = Off
   display_errors = Off
   ```
3. Cek lewat SSH: `php -v` dan `php -m`. Bila perintah `php` di SSH bukan 8.3, cari path-nya (mis. `/opt/cpanel/ea-php83/root/usr/bin/php` atau `/usr/local/bin/ea-php83`) dan pakai itu di semua perintah & cron.

## 6. Ambil kode ke server (🛠 via SSH)

```bash
cd ~
git clone https://github.com/mughny18/app-sdn110pasirkaliki.git app
cd app
composer install --no-dev --optimize-autoloader --no-interaction
cp .env.example .env
chmod -R 775 storage bootstrap/cache
```
Repo privat: buat **Deploy key** read-only (GitHub → repo → Settings → Deploy keys) dari kunci SSH server (`ssh-keygen -t ed25519`, lalu tempel `~/.ssh/id_ed25519.pub`), lalu clone memakai alamat `git@github.com:...`.

⚠️ Kode berada di `~/app`, **bukan** di `public_html`. Hanya folder `~/app/public` yang boleh terlihat dari web.

## 7. Isi `.env` produksi (🛠)

Buka `~/app/.env` (`nano .env`) dan isi:

```ini
APP_NAME="SDN 110 Pasirkaliki Komarabudi"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://sdn110pasirkaliki.sch.id
APP_LOCALE=id
APP_FAKER_LOCALE=id_ID

LOG_LEVEL=warning
LOG_STACK=daily              # log harian, otomatis dibuang setelah 14 hari

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=akun_sdn110
DB_USERNAME=akun_app
DB_PASSWORD=...

SESSION_DRIVER=database
SESSION_SECURE_COOKIE=true
SESSION_ENCRYPT=true
CACHE_STORE=database
QUEUE_CONNECTION=database
FILESYSTEM_DISK=local

MAIL_MAILER=smtp
MAIL_HOST=smtp-relay.brevo.com
MAIL_PORT=587
MAIL_USERNAME=...            # login SMTP dari Brevo
MAIL_PASSWORD=...            # SMTP key dari Brevo
MAIL_FROM_ADDRESS=no-reply@sdn110pasirkaliki.sch.id
MAIL_FROM_NAME="${APP_NAME}"

BACKUP_NAME=sdn110-backup
BACKUP_ARCHIVE_PASSWORD=...  # acak & panjang, simpan juga di luar server
BACKUP_DISKS=backups

GOOGLE_DRIVE_CLIENT_ID=      # §11
GOOGLE_DRIVE_CLIENT_SECRET=
GOOGLE_DRIVE_REFRESH_TOKEN=
GOOGLE_DRIVE_FOLDER_ID=
BACKUP_NOTIFICATION_EMAIL=operator@...

CSP_MODE=report-only         # ganti ke enforce setelah uji browser (§14)
TURNSTILE_SITE_KEY=...       # §10
TURNSTILE_SECRET_KEY=...
```

Lalu buat kunci (sekali saja, **jangan** diulang setelah ada data):

```bash
php artisan key:generate
php -r "echo 'BLIND_INDEX_KEY='.base64_encode(random_bytes(32)).PHP_EOL;" >> .env
```

⚠️ **Salin `APP_KEY` dan `BLIND_INDEX_KEY` ke tempat rahasia sekarang juga.** Tanpa keduanya, NIK/KK dan secret TOTP tidak bisa dibaca lagi, termasuk dari backup. `.env` tidak ikut backup (docs 08 §4.2).

## 8. Email Brevo + SPF/DKIM/DMARC (👤 + 🛠)

1. Brevo → **Senders, Domains & Dedicated IPs → Domains → Add a domain**: `sdn110pasirkaliki.sch.id`.
2. Brevo menampilkan catatan DNS (kode verifikasi, **DKIM**, **SPF**, **DMARC**). Tambahkan **persis** di Cloudflare → DNS (tipe TXT/CNAME, **DNS only / awan abu-abu**). Contoh DMARC awal:
   ```
   _dmarc   TXT   v=DMARC1; p=quarantine; rua=mailto:operator@...
   ```
   Naikkan ke `p=reject` setelah 2–4 minggu tanpa masalah (docs 08 C18).
3. Tunggu sampai Brevo menyatakan domain **Authenticated**.
4. Brevo → **SMTP & API** → buat SMTP key → isi `MAIL_USERNAME`/`MAIL_PASSWORD` di `.env`.
5. Tambahkan pengirim `no-reply@sdn110pasirkaliki.sch.id`.

⚠️ Jangan mengirim dari alamat Gmail sekolah (docs 06 §5).

## 9. Aset tampilan (🛠 di komputer lokal)

Hosting tidak perlu Node.js. Build di komputer lokal lalu unggah:

```bash
# di komputer lokal, folder app
git pull
npm ci
npm run build
scp -r public/build USER@SERVER:~/app/public/
# atau unggah folder public/build lewat File Manager cPanel
```

Ikon aplikasi (PWA) ada di `public/icons/`. Ganti dengan logo sekolah bila sudah ada (192×192, 512×512, dan versi maskable 512×512).

## 10. Database, akun pertama, dan pengaturan awal (🛠 via SSH)

```bash
cd ~/app
DB_USERNAME=akun_migrate DB_PASSWORD='...' php artisan migrate --force
php artisan db:seed --class=RoleSeeder --force
php artisan db:seed --class=SchoolProfileSeeder --force
php artisan storage:link
php artisan optimize
php artisan filament:optimize
php artisan app:preflight      # harus "Preflight lulus"; bila tidak, perbaiki .env sesuai daftar yang muncul
```

`app:preflight` memeriksa konfigurasi produksi yang berbahaya bila salah: `APP_DEBUG` mati, cookie `Secure`, mailer bukan `log`, alamat pengirim, kunci terisi, password backup, email notifikasi backup, dan lain-lain. `scripts/deploy.sh` menjalankannya otomatis sebelum situs dimatikan dan sebelum dibuka kembali.

Buat **Super Admin pertama**, sebaiknya akun operator sekolah, bukan developer. Super Admin masuk dengan **OTP email** (tanpa aplikasi authenticator), jadi email itu menjadi kunci seluruh sistem: pakai email **milik sekolah** yang 2FA-nya aktif, jangan email pribadi yang dipakai bersama:

```bash
php artisan make:filament-user          # isi nama, email sekolah, password kuat
php artisan shield:super-admin          # pilih user tersebut
```

⚠️ **Jangan** menjalankan `php artisan db:seed` tanpa `--class`. Seeder default memang tidak membuat akun demo di produksi, tetapi tetap jalankan hanya seeder yang disebut di atas.

**Turnstile (anti-spam form kontak):** Cloudflare → Turnstile → Add site (domain sekolah, mode *Managed*) → salin Site Key & Secret ke `.env` → `php artisan optimize`.

## 11. Backup ke Google Drive (👤 + 🛠)

Backup harian terenkripsi dibuat di server (`storage/app/private/backups`, pukul 01.30). Pukul 02.15 aplikasi mengirim zip terbaru ke **Google Drive akun sekolah** dan menghapus salinan Drive yang lebih tua dari 30 hari. Bila salinan Drive lebih tua dari 26 jam, operator dikirimi email. Statusnya terlihat di panel: **Sistem → Status backup**.

Aplikasi hanya meminta izin `drive.file`: ia hanya bisa melihat file yang ia buat sendiri, bukan isi Drive sekolah lainnya.

**A. Buat kredensial (👤 dengan akun Google sekolah, sekali saja)**
1. Buka [console.cloud.google.com](https://console.cloud.google.com) dengan **akun Google sekolah** → buat project, mis. `website-sekolah`.
2. **APIs & Services → Library** → cari **Google Drive API** → *Enable*.
3. **APIs & Services → OAuth consent screen** (atau *Google Auth Platform*): tipe **External**, isi nama aplikasi dan email sekolah. Tambahkan scope `.../auth/drive.file`.
4. ⚠️ Ubah *Publishing status* ke **In production**. Bila tetap *Testing*, izin kedaluwarsa setiap 7 hari dan backup berhenti. Scope `drive.file` tidak memerlukan verifikasi Google.
5. **Credentials → Create credentials → OAuth client ID** → tipe **Desktop app**. Salin *Client ID* dan *Client secret*.

**B. Sambungkan di server (🛠 via SSH)**
```bash
cd ~/app
nano .env    # isi GOOGLE_DRIVE_CLIENT_ID= dan GOOGLE_DRIVE_CLIENT_SECRET=
php artisan optimize:clear
php artisan backup:google-auth
```
Perintah itu menampilkan alamat persetujuan Google. Buka di browser, **masuk dengan akun Google sekolah**, setujui. Browser lalu membuka halaman `127.0.0.1` yang gagal dimuat (normal): salin nilai `code=` dari alamat browser dan tempel ke terminal. Perintah membuat folder "Backup Website …" di Drive sekolah dan menampilkan dua baris untuk `.env`:
```ini
GOOGLE_DRIVE_REFRESH_TOKEN=...
GOOGLE_DRIVE_FOLDER_ID=...
```
Tempel ke `.env`, lalu:
```bash
php artisan optimize
php artisan backup:run && php artisan backup:offsite   # uji: zip baru muncul di folder Drive
```

⚠️ `GOOGLE_DRIVE_REFRESH_TOKEN` setara kunci folder backup: simpan hanya di `.env` (dan salinannya di tempat rahasia §1 no. 6). Bila bocor: Google Account sekolah → *Security → Third-party access* → cabut akses aplikasi, lalu ulangi langkah B.

> Zip di Drive tetap terenkripsi; tanpa `BACKUP_ARCHIVE_PASSWORD` isinya tidak bisa dibuka.

## 12. Jadwal otomatis (cron) (🛠 di cPanel)

cPanel → **Cron Jobs** → *Every minute* (`* * * * *`):

```bash
cd /home/USER/app && /usr/local/bin/php artisan schedule:run >> /dev/null 2>&1
```

Ganti `USER` dan path PHP sesuai §5. Satu baris ini menjalankan semua tugas: antrean email, kirim undangan ortu (maks 200/hari), backup harian, pembersihan data lama. Cek dengan `php artisan schedule:list`.

## 13. Document root & keamanan Cloudflare (🛠)

**Document root** harus mengarah ke `~/app/public`:
- cPanel → **Domains** → domain sekolah → *Document Root* = `app/public`, **atau**
- bila domain utama terkunci ke `public_html`:
  ```bash
  mv ~/public_html ~/public_html.bak && ln -s ~/app/public ~/public_html
  ```

Cek: `https://domain/.env` dan `https://domain/../composer.json` harus **404/403**, bukan isi file.

**Cloudflare:**
1. **Caching → Cache Rules** → *Create rule*: bila *URI Path* diawali `/admin`, `/ortu`, atau `/livewire` → **Bypass cache**. ⚠️ Jangan pernah membuat aturan "Cache Everything" (docs 08 C7).
2. **Security → WAF**: aktifkan *Managed rules* (gratis) dan **Bot Fight Mode**.
3. Setelah semua normal: **SSL/TLS → Edge Certificates → HSTS** aktif (max-age 6 bulan, tanpa preload dulu).
4. Opsional, bila hosting mendukung: batasi akses langsung ke server hanya dari IP Cloudflare (docs 08 §4.1). Uji dulu agar AutoSSL tidak terganggu.

## 14. Uji sebelum diumumkan (🛠 + 👤)

- [ ] Website publik tampil, gambar muncul, form kontak terkirim (cek menu Pesan)
- [ ] `/admin/login`: login Super Admin dengan password saja (OTP login default **mati**; `app:preflight` menampilkan PERINGATAN soal ini, itu wajar) → masuk; email pemberitahuan "Super Admin masuk" diterima
- [ ] **Nyalakan OTP**: uji "Lupa password" dulu (email harus sampai), lalu **Sistem → Pengaturan keamanan → Nyalakan OTP login**. Keluar, masuk lagi → OTP email masuk ke inbox (bukan spam). Bila email ternyata tidak sampai dan tidak ada yang bisa masuk: `php artisan app:login-otp off` lewat SSH, perbaiki email (§8), lalu nyalakan lagi
- [ ] Email undangan & kode OTP terkirim dari `no-reply@...`, lolos SPF/DKIM (lihat "Show original" di Gmail)
- [ ] `curl -I https://domain/admin/login` → ada `Cache-Control: no-store`, `X-Frame-Options: DENY`
- [ ] Coba login salah 10× dari HP lain → akun terkunci 15 menit + email pemberitahuan
- [ ] `php artisan backup:run` lalu `php artisan backup:offsite` → zip muncul di folder Google Drive sekolah; panel **Sistem → Status backup** semua "Baik"
- [ ] **Uji pemulihan** backup di komputer lain ([12-HOW-TO-RUN](12-HOW-TO-RUN.md) §9) dengan `APP_KEY` & `BLIND_INDEX_KEY` dari tempat rahasia
- [ ] [SSL Labs](https://www.ssllabs.com/ssltest/) nilai A, [securityheaders.com](https://securityheaders.com) minimal A
- [ ] Di HP: buka `/admin` → "Tambahkan ke layar utama" → tampil seperti aplikasi
- [ ] **Lupa password** di `/admin/login` dan `/ortu/login`: email tautan masuk, tautan berlaku 30 menit, setelah dipakai tidak bisa dipakai lagi
- [ ] **CSP**: dengan `CSP_MODE=report-only`, buka beranda, `/admin` (login, tabel, form, unggah foto, editor teks), dan `/ortu` di Chrome → DevTools → Console: tidak ada pesan "Content Security Policy". Bila bersih, ubah ke `CSP_MODE=enforce`, `php artisan optimize`, lalu ulangi pengecekan

## 15. Isi data & go-live (👤 operator + 🛠)

0. **Pastikan OTP login MENYALA** (Sistem → Pengaturan keamanan, atau `php artisan app:login-otp`) **sebelum** data siswa asli masuk. Tanpa OTP, data anak hanya dijaga password (docs 08 §11).
1. Panel → **Website → Profil sekolah**: logo, warna, alamat, kontak, kepsek, sambutan, visi-misi.
2. Hapus/ubah semua konten bertanda "(Contoh)" bila sempat dibuat. Di produksi seeder contoh tidak berjalan.
3. **Halaman lain → Kebijakan privasi**: isi versi yang **disetujui kepala sekolah** (docs 06 §7).
4. **Akademik**: buat tahun ajaran → kelas (1A–6B) → mapel → **Impor data siswa** dari ekspor Dapodik → tetapkan wali kelas & guru pengajar.
5. Buat akun guru & staf: Super Admin → **Sistem → Pengguna → Tambah pengguna** (pilih peran). Setiap akun memakai email pribadi yang aktif. `make:filament-user` hanya untuk Super Admin pertama.
6. Kumpulkan email orang tua lewat wali kelas (docs 08 §5a), isi di data wali, lalu **Undangan orang tua** per kelas → cetak daftar kode → bagikan.
7. Latih operator & guru (docs `11-PROGRESS.md`; buku panduan operator).
8. Umumkan alamat website.

Checklist keamanan terakhir (docs 06 §7, 08 §8): **OTP login menyala** (`app:preflight` tanpa peringatan) · Super Admin bukan email developer · 2FA cPanel/Cloudflare/Brevo/GitHub aktif · kontak darurat insiden siap · `APP_DEBUG=false`.

## 16. Pembaruan rutin (🛠)

Setiap ada versi baru (dan minimal tiap 3 bulan untuk pembaruan keamanan, docs 02 §3):

```bash
# lokal
git pull && npm ci && npm run build
scp -r public/build USER@SERVER:~/app/public/

# server
cd ~/app
MIGRATE_DB_USERNAME=akun_migrate MIGRATE_DB_PASSWORD='...' bash scripts/deploy.sh
```

Skrip `scripts/deploy.sh` menyalakan mode pemeliharaan, menarik kode, memasang dependensi, migrasi, optimasi, lalu membuka kembali situs.

**Rollback** bila ada masalah: `git log --oneline` → `git checkout <commit-sebelumnya>` → `composer install --no-dev` → `php artisan optimize`. Bila migrasi sudah mengubah tabel, pulihkan database dari backup terakhir.

## 17. Masalah umum

| Gejala | Penyebab & solusi |
|--------|-------------------|
| `deploy.sh` berhenti di "Periksa konfigurasi produksi" | `app:preflight` menemukan pengaturan `.env` yang tidak aman; daftar masalahnya tercetak. Perbaiki `.env`, `php artisan optimize`, lalu ulangi. Bila berhenti pada pemeriksaan **kedua**, situs masih mode pemeliharaan: perbaiki lalu `php artisan up` |
| Setelah OTP login dinyalakan tidak ada yang bisa masuk (kode tidak sampai) | Email belum berfungsi. Matikan sementara: `php artisan app:login-otp off` lewat SSH, **atau** tanpa SSH lewat cPanel → phpMyAdmin → tabel `settings` → baris `login_otp_enabled` → ubah `value` menjadi `false`. Perbaiki email (§8), uji "Lupa password", lalu nyalakan lagi dari panel |
| Halaman "500 Server Error" | `storage/logs/laravel.log`. Sering karena izin folder: `chmod -R 775 storage bootstrap/cache` |
| Tampilan tanpa gaya / "Vite manifest not found" | Folder `public/build` belum diunggah (§9) |
| Panel admin tanpa gaya | `php artisan filament:assets && php artisan optimize` |
| OTP tidak sampai / masuk spam | Cek status domain di Brevo, catatan SPF/DKIM/DMARC, dan kuota harian Brevo |
| Semua orang ikut terkunci bersamaan / IP di Riwayat aktivitas selalu IP Cloudflare | Daftar IP Cloudflare di `bootstrap/cloudflare-ips.php` sudah usang (cocokkan dengan cloudflare.com/ips lalu deploy ulang), atau domain tidak lewat proxy Cloudflare (awan oranye). Proxy Cloudflare dipercaya otomatis, tidak ada pengaturan `.env` (SEC-03) |
| Undangan tidak terkirim | Cron belum aktif (§12) atau kuota 200/hari sudah habis (dilanjutkan besok) |
| Perubahan `.env` tidak terbaca | `php artisan optimize:clear && php artisan optimize` |
| Gambar unggahan tidak tampil | `php artisan storage:link` |
| NIK tidak terbaca setelah pindah server | `APP_KEY`/`BLIND_INDEX_KEY` berbeda dari server lama. Pakai kunci lama dari tempat rahasia |
