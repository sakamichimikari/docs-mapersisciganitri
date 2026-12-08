# Changelog

Semua perubahan penting pada aplikasi (repo [app-mapersisciganitri](https://github.com/sakamichimikari/app-mapersisciganitri)) dicatat di sini.
Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/), versi mengikuti [Semantic Versioning](https://semver.org/lang/id/).

Progres proyek secara keseluruhan (fase, blocker, langkah berikutnya, cara lanjut di device lain) ada di [11-PROGRESS.md](11-PROGRESS.md).

**Cara mengisi:** tambahkan poin di `[Unreleased]` pada setiap PR/commit yang mengubah perilaku, dikelompokkan sebagai Ditambahkan / Diubah / Diperbaiki / Dihapus / Keamanan. Saat rilis/deploy, ganti `[Unreleased]` menjadi nomor versi + tanggal, lalu buat `[Unreleased]` baru yang kosong.

## [Unreleased]

### Diperbaiki (9 Des 2026)
- Tab **Guru pengajar** di halaman Ubah Kelas error ("Terjadi error ketika memuat halaman") begitu kelas punya pengajar. Penyebab: closure `modifyQueryUsing` memakai parameter `$q` (Filament menyuntikkan parameter berdasarkan nama, jadi nilainya null); diganti `$query`. Test baru di `AcademicTest`.

### Ditambahkan (8 Des 2026): Program Pendidikan di beranda
- Bagian **Program Pendidikan** (Tahfidz Al-Qur'an, Kepesantrenan, Bahasa Arab & Inggris, Dakwah & Kepemimpinan) di bawah "Mengapa MA Persis Ciganitri?", dipindahkan dari web SPMB. Di bawahnya daftar **Ekstrakurikuler** dari CMS (hanya yang dipublikasikan).

### Diubah (8 Des 2026): identitas MA Persis Ciganitri
- Beranda: kotak Visi tidak lagi menampilkan "Program: Asrama & Non-Asrama"; kini selalu menampilkan **Ijazah: Kemenag & Kepesantrenan (PP Persis)**.
- Akun demo seeder kini `@mapersis.test`; nama backup `mapersis-backup`; cookie perangkat tepercaya `mapersis_device_` (perangkat yang sudah diingat perlu OTP sekali lagi).

### Ditambahkan (14 Nov 2026): saklar OTP login
- Menu **Sistem → Pengaturan keamanan** (hanya Super Admin): menyalakan/mematikan kode verifikasi (OTP) email saat login untuk **semua akun di kedua panel, termasuk Super Admin**. **Default mati** (keputusan user, 07 #11a). Mengubahnya wajib konfirmasi identitas.
- Perintah `php artisan app:login-otp [on|off]` untuk melihat/mengubah saklar dari server (pemulihan bila email tidak terkirim).
- Tabel baru `settings` (migrasi `2026_11_14_150000_create_settings_table`).

### Diubah
- Konfirmasi identitas (sudo mode) hanya meminta **password** selama OTP mati dan user tidak memakai TOTP.
- `app:preflight` kini punya **peringatan** yang tidak menggagalkan deploy; selama OTP mati di produksi ia mencetak PERINGATAN dan mencatat log. Beranda Super Admin menampilkan banner merah selama OTP mati.

### Keamanan (saklar OTP; laporan [REPORT-2026-11-14-saklar-otp](security-reports/REPORT-2026-11-14-saklar-otp.md))
- Risiko diterima user: selama OTP mati, data anak hanya dijaga password (08 §11). **Nyalakan sebelum data siswa asli dimasukkan** (13-DEPLOY §15).
- Setiap perubahan saklar dicatat audit ("OTP login dinyalakan/dimatikan") dan diemailkan langsung ke semua Super Admin.
- SEC-52: gangguan baca pengaturan → OTP dianggap menyala (gagal tertutup). SEC-53: menyalakan OTP mengeluarkan semua sesi lain. SEC-54: aksi berarah tetap (konfirmasi "nyalakan" tidak pernah mematikan).

### Diubah (14 Nov 2026)
- Halaman login `/admin` dan `/ortu` menampilkan judul sesuai pengguna serta logo sekolah dari Profil Sekolah.
- Jika tidak ada info SPMB aktif, CTA beranda diganti keterangan bahwa SPMB tahun ajaran berikutnya belum dibuka; tahun diambil dari tahun ajaran aktif, atau pesan umum tanpa tahun bila belum diatur.

### Keamanan (tindak lanjut uji browser 14 Nov 2026; app `159231c`)
- **CSP**: ditambah `worker-src 'self' blob:` (FilePond memakai Web Worker dari blob:; tanpa ini unggah foto rusak bila `CSP_MODE=enforce`), dan `img-src` tidak lagi mengizinkan `https:` umum (hanya `'self' data: blob:`; gambar eksternal di isi berita akan terblokir).
- **Avatar** panel admin dan ortu kini inisial lokal (`App\Filament\Support\InitialsAvatarProvider`, SVG data-URI); tidak ada lagi permintaan ke ui-avatars.com (nama pengguna tidak terkirim ke pihak ketiga).
- **SEC-23 (lanjutan)**: foto lampiran pengajuan ortu (foto KK) juga digambar ulang di server (EXIF/GPS hilang, lebar maks. 2000 px); PDF disimpan apa adanya.
- **Profil**: section "Autentikasi dua faktor" disembunyikan bila tidak ada yang bisa diatur (Super Admin). **Hapus kelas**: tombol dimatikan dengan tooltip bila kelas sudah punya absensi/nilai.

### Keamanan (audit 14 Nov 2026, Gelombang 3; kode di `main` repo app `72a679f`; tes `HardeningWave3Test`)
- **SEC-11** `EnforceSessionTimeouts` di kedua panel: idle 30 menit (admin) / 2 jam (ortu) dan batas mutlak 12 jam sejak login (`auth.login_at`/`auth.last_seen` di sesi).
- **SEC-12/13** `LoginLockout`, OTP email, dan OTP aktivasi memakai penghitung atomik (`Cache::increment`) yang dihitung sebelum kode diperiksa; email tidak terdaftar ikut "terkunci" setelah 10 kegagalan dengan pesan yang sama (tidak membocorkan akun terdaftar).
- **SEC-16** unduh lampiran pengajuan (foto KK): hanya verifikator pengajuan itu atau pemegang `Approve:ChangeRequest`, wajib konfirmasi identitas, dicatat audit `change_request.attachment_downloaded`.
- **SEC-23** `App\Support\ImageSanitizer`: semua gambar unggahan (field gambar CMS + lampiran editor) digambar ulang di server → EXIF/GPS, komentar, dan data tersisip hilang; dikecilkan ke lebar target; orientasi EXIF dipertahankan; gambar > 16 megapiksel atau bukan gambar ditolak sebelum didekode. Unggahan banyak foto (galeri) diproses satu per satu, jadi memori tetap kecil.
- **SEC-27/31** foto siswa dan lampiran pengajuan dihapus saat siswa dihapus; `PrivateFileSweeper` membuang file `pengajuan/` yatim (> 24 jam); undangan kedaluwarsa > 30 hari (selain yang sudah diterima) dihapus lewat `model:prune`.
- **SEC-28/33** `php artisan app:preflight` (jadwal harian 06:00, exit 1 bila ada masalah): APP_DEBUG, APP_KEY, SESSION_SECURE_COOKIE, mailer log/array, From bukan `.sch.id`, BLIND_INDEX_KEY < 32 byte, password backup kosong, email peringatan backup, Turnstile, CSP off, driver sesi. `SensitiveData::blindIndex()` menolak kunci pendek di produksi.
- **SEC-30** `.env.example`: `LOG_STACK=daily`, `LOG_DAILY_DAYS=14`; juga `CSP_MODE=report-only`.
- **SEC-32** `Student::$auditSensitive` ditambah tanggal/tempat lahir, agama, NISN, NIS, kelurahan, kecamatan, foto.
- **SEC-40/45** lampiran pengajuan wajib berawalan `pengajuan/` (+ `preventFilePathTampering`); `ActivateAccount::sendOtp()` hanya setelah kode undangan benar, maks 5 kode/jam, 15 kegagalan OTP/hari per undangan.
- **Tindakan untuk operator/deploy:** jalankan `php artisan app:preflight` setelah mengisi `.env` produksi dan sebelum go-live (usulan: tambahkan ke `scripts/deploy.sh`).

### Keamanan (audit 14 Nov 2026, Gelombang 2; rujukan ID: [security-reports/REPORT-2026-11-14.md](security-reports/REPORT-2026-11-14.md))
Kode di `main` repo app (commit `2a22422`, `ad67a3a`, `2780958`); test baru `HardeningWave2Test`, `PasswordResetTest`.
- **Super Admin OTP email saja** (keputusan user): `User::hasEmailAuthentication()` selalu true; `SchoolAppAuthentication` tidak menawarkan TOTP ke Super Admin (TOTP tetap opsional untuk guru/ortu); middleware `EnsureSuperAdminHasAppAuthentication` dihapus. Kompensasi: email `SuperAdminLoggedIn` tiap login berhasil, OTP Super Admin 3 menit, tanpa "ingat perangkat", sudo mode tetap, email penguncian maks 1/24 jam/akun (SEC-14). Sudo mode untuk Super Admin kini memakai OTP email (secret TOTP lama diabaikan). Menutup SEC-01 secara permanen: tiap akun punya OTP email di kedua panel. Detail risiko: 08 §10.
- **SEC-44** kolom `users.status` (`active`/`suspended`) + `User::isActive()/suspend()/activate()`; `canAccessPanel()` menolak akun nonaktif; suspend mencabut perangkat tepercaya, sesi database, dan memutar `remember_token`. `status` tidak mass-assignable.
- **SEC-18** `Student::visibleTo()` dihapus → `visibleToStaff()` (panel admin) dan `visibleToGuardian()` (portal ortu; Super Admin pun hanya melihat anaknya sendiri di sana).
- **SEC-42/43** `ChangeRequests`: verifikasi hanya wali kelas kelas anak itu (cabang `ViewAll` dihapus) dan bukan pemohon; penyetuju ≠ pemohon ≠ verifikator; transaksi + `lockForUpdate`; wali yang aksesnya dicabut ditolak.
- **SEC-20** `RolePolicy`: role bawaan (termasuk `super_admin`) hanya bisa diubah/dihapus Super Admin.
- **SEC-06** profil (`App\Filament\Account\EditProfile`): email dikunci dan diabaikan di server; setiap perubahan email memberi tahu alamat lama (`EmailAddressChanged`, alamat baru tersamar) dan mencabut perangkat tepercaya. Ganti email hanya lewat operator (Menu Pengguna).
- **SEC-17** hapus kelas/tahun ajaran: sudo mode + ditolak bila sudah ada absensi/nilai (`Classroom::hasRecords()`, `AcademicYear::hasRecords()`). `SudoMode::guard()` kini menerima closure kedua `$afterConfirmed` (karena `before()` Filament hanya menyimpan satu callback).
- **SEC-19** `GuardianPolicy`, `TeachingAssignmentPolicy`, `ContentPolicy` dilengkapi (`reorder`, `replicate`, `restore*`, `forceDelete*`) + `->strictAuthorization()` di panel admin. Perilaku role bawaan: wali kelas/guru mapel tidak lagi bisa menambah/menghapus pengajar kelas atau mengubah data wali tanpa izin `Update:Classroom`/`Update:Student`.
- **SEC-48** `StatelessPublicPages`: halaman publik (kecuali `/kontak`) tanpa sesi database dan tanpa `Set-Cookie` (sesi dialihkan ke driver `array`, cookie dibuang).
- **SEC-10** CSP bertahap: header `Content-Security-Policy-Report-Only` di semua halaman; `CSP_MODE=report-only|enforce|off` (`config/security.php`). **Belum enforce**: uji dulu di browser (Alpine/Filament/Turnstile), lalu set `CSP_MODE=enforce` di `.env`.
- **Reset password** di kedua panel (`App\Filament\Auth\RequestPasswordReset`): jawaban SELALU sama dan waktu respons diratakan (Timebox), tanpa bocoran akun; akun nonaktif/tanpa akses panel tidak diberi tautan; tautan berlaku 30 menit (`auth.passwords.users.expire`) dan sekali pakai; setelah password berubah: perangkat tepercaya dicabut, `remember_token` diputar, email `PasswordChanged` ke pemilik.
- Aksi "Atur password baru" di menu Pengguna (session lain) boleh dipertahankan sebagai cadangan operator; alur utama kini lupa password.

### Diubah (keputusan user 14 Nov 2026)
- Buku panduan operator kini berupa halaman HTML ramah awam (`15-PANDUAN-OPERATOR.html`), menggantikan versi .md.
- **Super Admin tidak memakai aplikasi authenticator (Google Authenticator dll.), cukup OTP email.** Mengganti keputusan 06 §2 "TOTP wajib Super Admin". Perubahan kode dikerjakan session security (beserta kompensasi risikonya); dokumen 04, 13, 15 sudah disesuaikan.

### Ditambahkan (14 Nov 2026, setelah audit)
- **Backup off-site ke Google Drive sekolah** (sisa SEC-08, docs 06 §4): `App\Backup\GoogleDriveClient` (REST ringan, tanpa google/apiclient; scope `drive.file`; unggah resumable per 8 MB) + `App\Backup\OffsiteBackup` (kirim zip terbaru 02:15, hapus salinan Drive > 30 hari, status di file, email peringatan bila > 26 jam). Perintah `backup:google-auth` dan `backup:offsite`. Halaman **Sistem → Status backup**. Langkah pemasangan: [13-DEPLOY](13-DEPLOY.md) §11.
- Menu Pengguna: aksi **Nonaktifkan / Aktifkan lagi** (status akun SEC-44 dari Gelombang 2a).
- **Menu Pengguna** (`UserResource`, grup Sistem, hanya Super Admin): tambah akun guru/staf beserta peran, ubah peran (konfirmasi identitas; peran ortu tidak tersentuh; peran sendiri tidak bisa diubah; email terkunci, SEC-06), aksi **Buka kunci**, **Atur password baru** (sementara sampai reset password ada), **Cabut akses** (cabut peran staf + putus semua sesi/perangkat). Semua tercatat di audit. `UserPolicy`: tidak ada hapus akun.

### Keamanan (temuan audit di kode konten & ekspor, 14 Nov 2026)
- **SEC-21**: ekstensi nama unduhan dokumen dari file yang disimpan (ditebak server dari isi), daftar putih `pdf|docx|xlsx|pptx`; unggahan dengan ekstensi lain ditolak.
- **SEC-22**: semua ekspor Excel (undangan ortu, ekspor Dapodik) lewat `SpreadsheetExport`; impor siswa membuang awalan formula (`= @`, dan `+ -` yang bukan angka/telepon).
- **SEC-24**: `DeletesPublicFiles` di semua model konten (berita, agenda, slide, guru, profil sekolah, halaman, SPMB, + Fase 5c) termasuk lampiran gambar editor. Hanya menghapus file di folder milik kolom itu, sehingga path milik konten lain yang disisipkan tidak ikut terhapus.
- **SEC-29**: `scripts/deploy.sh` menghapus cache config sebelum migrasi, mewajibkan `MIGRATE_DB_USERNAME/PASSWORD`, dan tetap di mode pemeliharaan bila ada langkah yang gagal.
- **SEC-36**: `Options -Indexes` tanpa syarat; `storage/app/public/.htaccess` (tanpa eksekusi skrip, `nosniff`, CSP sandbox, akses langsung `/storage/dokumen/` ditutup sehingga dokumen draf tidak bisa diunduh).
- **SEC-47**: throttle halaman publik 120/menit, unduhan 20/menit, sitemap 30/menit (di controller); kata kunci pencarian maks. 100 karakter dengan wildcard di-escape; hitungan unduhan sekali per IP per dokumen per hari.
- **SEC-49**: `?cari[]=` / `?tingkat[]=` tidak lagi menyebabkan error 500.
- **SEC-51**: unduhan dokumen `Cache-Control: no-store`.
- Test baru `ContentHardeningTest` (8) dan `UserManagementTest` (8); suite 211 lulus.

### Keamanan (audit 14 Nov 2026, Gelombang 1; rujukan ID: [security-reports/REPORT-2026-11-14.md](security-reports/REPORT-2026-11-14.md))
- **SEC-01 (CRITICAL)**: panel `ortu` sekarang punya provider TOTP (`AppAuthentication` + kode pemulihan) dan middleware `EnsureSuperAdminHasAppAuthentication`. Sebelumnya Super Admin ber-TOTP yang juga ber-role `ortu` bisa login lewat `/ortu/login` hanya dengan password, lalu sesinya berlaku di `/admin` (guard dan sesi dipakai bersama). Test lama `test_only_admin_panel_offers_app_authentication…` yang mengunci desain rentan itu diganti `test_both_panels_offer_app_authentication…`.
- **SEC-02 (HIGH)**: URL tombol slide beranda hanya boleh `/path` atau `https://…` (`App\Support\SafeUrl`): validasi form + mutator model `Slide::ctaUrl` + sanitasi saat render di `carousel.blade.php`. Menutup stored XSS `javascript:` dan open redirect `//host`.
- **SEC-03 (HIGH)**: `trustProxies` (hanya rentang Cloudflare, header `X-Forwarded-For` dan `X-Forwarded-Proto`) dipasang **tanpa syarat** di `bootstrap/app.php`. Sebelumnya bergantung `env('TRUSTED_PROXIES')` yang selalu null karena `.env` belum dimuat. Env `TRUSTED_PROXIES` tidak dipakai lagi (boleh dihapus dari `.env` produksi dan 13-DEPLOY §7). `X-Forwarded-Host/Prefix/Port` sengaja tidak dipercaya.
- **SEC-04 (HIGH)**: checkbox "Ingat saya" bawaan Laravel diganti field tersembunyi yang tidak di-dehydrate (`Login::getRememberFormComponent`), jadi tidak ada lagi cookie recaller 400 hari yang melewati MFA dan kebijakan perangkat tepercaya.
- **SEC-05 (HIGH)**: "Keluarkan sesi" dan "Keluar dari semua perangkat lain" juga merotasi `remember_token`.
- **SEC-07 (HIGH)**: aksi "Cabut akses portal" dan "Lepas" wali di relation manager sekarang butuh izin `RevokePortal:Guardian` (default hanya Super Admin lewat `Gate::before`, pola sama dengan `Promote:Student`). Sebelumnya guru mapel mana pun yang bisa melihat siswa bisa mencabut akses ortu. Memenuhi sebagian SEC-41.
- **SEC-08**: `backup:run` ditolak di produksi bila `BACKUP_ARCHIVE_PASSWORD` kosong (listener `CommandStarting` di `AppServiceProvider`). Off-site backup (Google Drive) tetap belum ada.
- **SEC-09**: `SecurityHeaders` dipasang di middleware kedua panel Filament (route panel tidak lewat grup `web`), jadi `/admin` dan `/ortu` ikut mendapat `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, dan HSTS.
- **SEC-15**: `RequestDataChange::history()/student()/guardian()` diberi `#[Unexposed]` (tidak bisa dipanggil dari browser lewat `$wire`), dan `ChangeRequest` punya `$hidden = ['payload','attachment']`.
- **SEC-25**: Turnstile fail-closed di produksi bila secret kosong; token kosong ditolak tanpa memanggil Cloudflare; verifikasi gagal dihitung terpisah (`ContactForm::MAX_FAILED_VERIFICATIONS = 10` per 10 menit per IP).
- **SEC-26**: `model:prune` sekarang mencakup `ContactMessage` (retensi 1 tahun yang dijanjikan di kebijakan privasi).
- **SEC-37**: `DB::prohibitDestructiveCommands()` di produksi.
- **SEC-39**: `DemoAcademicSeeder` dan `DemoContentSeeder` menolak jalan di luar `local`/`testing` (403).
- Test baru: `tests/Feature/Auth/HardeningWave1Test.php` (30 test; test SEC-15 sudah dibuktikan gagal bila perbaikannya dilepas). Total suite: 195 lulus.
- **Belum dikerjakan**: Gelombang 2 (butuh keputusan, mis. SEC-06 alur ganti email, SEC-10 CSP) dan Gelombang 3 (hardening). Lihat laporan.

### Ditambahkan
- **Fase 5a**: rekap nilai per kelas per semester (halaman Rekap nilai) + unduh Excel rekap absensi & nilai (konfirmasi identitas, audit `attendance.exported`/`score.exported`, aman dari formula injection). `App\Academic\Recaps`, `App\Support\SpreadsheetExport`.
- **Fase 5b**: wizard Kenaikan kelas (`App\Academic\Promotion`, halaman `PromoteStudents`, izin `Promote:Student`); jadwal bulanan `cabut-akses-ortu-alumni`.
- **Fase 5c**: Galeri, Prestasi, Ekstrakurikuler, Unduhan dokumen (model, migrasi, resource CMS, halaman publik, sitemap, menu Kesiswaan). Trait `DeletesPublicFiles`.
- **Persiapan produksi (Fase 4)**: middleware `SecurityHeaders` (header keamanan + `no-store` untuk `/admin`, `/ortu`, `/livewire`), `TRUSTED_PROXIES=cloudflare` (percayai hanya IP Cloudflare, `bootstrap/cloudflare-ips.php`), `scripts/deploy.sh`, panduan [13-DEPLOY.md](13-DEPLOY.md). Test `SecurityHeadersTest`.

### Diubah
- Dokumentasi (`HOW-TO-RUN`, `CHANGELOG`, panduan deploy) dipindah dari repo app ke repo docs sebagai `12-HOW-TO-RUN.md`, `14-CHANGELOG.md`, `13-DEPLOY.md`.

### Ditambahkan (sebelumnya)
- Kerangka **Laravel 12.72** + **Filament v4.16** (14 Nov 2026).
- Panel Filament `admin` (`/admin`) dan `ortu` (`/ortu`), keduanya dengan halaman login.
- `README.md`: setup lokal, perintah umum, aturan data.
- `CHANGELOG.md` (file ini).
- `HOW-TO-RUN.md`: cara menjalankan lokal, diuji dari clone bersih (Windows + XAMPP). Mencatat bahwa `composer run dev` tidak jalan di Windows karena Pail butuh `pcntl`.
- `CLAUDE.md`: panduan untuk AI (rujukan ke HOW-TO-RUN, repo docs, arsitektur, batasan shared hosting & data pribadi).

- **MFA (Fase 1 langkah 3)**: panel `admin` memakai TOTP + kode pemulihan + OTP email; panel `ortu` memakai OTP email. Masa berlaku OTP 5 menit. Halaman profil aktif di kedua panel.
- Migrasi kolom MFA di `users` (`has_email_authentication` default true, `app_authentication_secret`, `app_authentication_recovery_codes`).
- `tests/Feature/Auth/MultiFactorAuthenticationTest.php`: mengunci perilaku MFA bawaan yang diandalkan (hash OTP, sekali pakai, kedaluwarsa, throttle, enkripsi TOTP).

- **RBAC (Fase 1 langkah 4–5)**: spatie/laravel-permission 6.25 + Filament Shield 4.3 (menu Role di `/admin/shield/roles`). Role bawaan di `app/Support/Roles.php`: `super_admin`, `kepala_sekolah`, `admin_konten`, `wali_kelas`, `guru_mapel`, `ortu`. `RoleSeeder` idempoten.
- `User::canAccessPanel()`: staf → `/admin`, ortu → `/ortu`, tanpa role → ditolak.
- Akun demo per role di `DatabaseSeeder` (hanya `local`/`testing`).
- `tests/Feature/Auth/PanelAccessTest.php`: matriks role × panel, akses HTTP, Super Admin via Gate, menu Role hanya untuk Super Admin.

- `App\Notifications\Auth\EmailOtpCode`: email OTP berbahasa Indonesia tanpa tautan login, **dikirim langsung** (bukan queue).

- **Lapisan auth kustom, bagian 6a–6b** (docs 05 §1a):
  - `SchoolEmailAuthentication`: kode OTP hangus setelah 5 kali salah, jeda kirim ulang 60 detik, maks 5 kode per jam, dan tombol aktif/nonaktif OTP email di profil dihilangkan.
  - Halaman login kustom (`App\Filament\Auth\Login`) + `LoginLockout`: 10 kegagalan berturut-turut (password/OTP/TOTP) mengunci akun 15 menit dan mengirim email `AccountLocked`; 10 kegagalan dari satu IP memblokir IP 15 menit. Kolom baru `users.locked_until`.
  - `EnsureSuperAdminHasAppAuthentication`: Super Admin tanpa TOTP diarahkan ke Profil sampai memasangnya; setelah TOTP aktif, Super Admin tidak bisa lagi memakai OTP email.
  - `tests/Feature/Auth/LoginSecurityTest.php` + test tambahan, total 35 test.

- **Ingat perangkat (6c)**: centang "Ingat perangkat ini selama N hari" di layar kode verifikasi (guru/staf 7 hari, ortu 30 hari, tidak tersedia untuk Super Admin). Di perangkat yang diingat, login cukup dengan password. Tabel `trusted_devices` (hanya hash token). Ganti password mencabut semua perangkat.
- Halaman **Perangkat & sesi** (menu akun, kedua panel): daftar sesi aktif dan perangkat yang diingat, dengan tombol Keluarkan/Lupakan dan "Keluar dari semua perangkat lain".
- Tema panel bersama `resources/css/filament/sekolah/theme.css` (dasar untuk warna/font sekolah nanti).
- `tests/Feature/Auth/TrustedDevicesTest.php`, total 44 test.

- **Sudo mode (6d)**: halaman **Konfirmasi identitas** (password + kode dari aplikasi authenticator, atau kode email), berlaku 10 menit, maks 5 percobaan per 10 menit, kembali ke halaman asal (hanya di panel yang sama). Berlaku juga untuk Super Admin. Dipasang pada membuat/mengubah role (halaman) dan menghapus role (tombol). Trait `RequiresSudoMode` + `SudoMode::guard()` siap dipakai di fitur berikutnya.
- Resource Role dari Shield dipublikasikan ke `app/Filament/Resources/Roles`.
- `tests/Feature/Auth/SudoModeTest.php`, total 52 test.

- **Audit log (7a)**: tabel `audit_logs` yang tidak bisa diubah/dihapus dari aplikasi, dipangkas setelah 2 tahun. Trait `Auditable` (field sensitif hanya dicatat namanya). Mencatat login/logout/gagal/terkunci, role & izin, perangkat diingat/dilupakan, konfirmasi identitas. Menu **Riwayat aktivitas** (hanya baca) untuk Super Admin & Kepala Sekolah.
- Email **"Ada yang masuk dari perangkat baru"** (tidak dikirim saat login pertama).
- **Backup (7b)**: spatie/laravel-backup 9, zip terenkripsi AES-256 (database + `storage/app`, tanpa `.env`), harian 01:30, retensi 30 hari, email hanya bila gagal. Disk lokal `backups`. Panduan pemulihan di `HOW-TO-RUN.md` §9.
- Scheduler `routes/console.php`: queue worker tiap menit (cocok untuk cron shared hosting), backup, pemangkasan audit log, pembersihan token reset.
- Izin bawaan per role di `Roles::defaultPermissions()` (diterapkan `RoleSeeder`).

- **Website publik (Fase 2)**, gaya formal/institusional: Beranda (info kontak/foto beranda, data siswa/guru/rombel, pengumuman, agenda, berita terbaru, sambutan kepala sekolah), Profil, Guru & Staf, Berita (kategori + pencarian), Agenda, Pengumuman, SPMB (info + tautan portal resmi), Kontak, halaman statis, `sitemap.xml`, `robots.txt` (blok `/admin`, `/ortu`). Pita pengumuman penting, carousel aksesibel (bisa dijeda, hormati "kurangi gerakan"), meta SEO/Open Graph, font Lexend dibundel lokal.
- **Form kontak** (Livewire `ContactForm`): honeypot, jebakan waktu 3 detik, batas 3 pesan/10 menit per IP, Cloudflare Turnstile opsional (`TURNSTILE_*`).
- **CMS (Fase 2)** di panel admin, grup menu **Website**: Profil sekolah, Berita + Kategori, Agenda, Pengumuman, Gambar beranda, Info SPMB, Guru & Staf, Halaman lain, dan grup **Kotak masuk**: Pesan dari website (badge jumlah pesan baru, otomatis "dibaca" saat dibuka).
- Aturan upload gambar seragam (`Fields::image`): JPG/PNG/WebP saja, maks 4 MB, diperkecil di browser (EXIF terbuang). HTML editor dibersihkan HTMLPurifier saat disimpan (`SanitizesHtml`). Slug otomatis (`HasSlug`).
- Izin bawaan: Admin Konten mengelola semua konten; Kepala Sekolah melihat semua konten & mengubah profil sekolah.
- Seeder: `SchoolProfileSeeder` (data Dapodik, aman di produksi), `DemoContentSeeder` (konten contoh, lokal saja).
- Panel memakai warna merah sekolah dan font Lexend lokal; widget info Filament dihapus.
- Test: `PublicSiteTest`, `CmsTest`, total 96 test.

- **Akademik (Fase 3)**:
  - 3a Data induk: tahun ajaran (+semester), mapel, kelas/rombel, penugasan mengajar, siswa & wali (NIK/KK terenkripsi + blind index `BLIND_INDEX_KEY`, URL ULID). Pembatasan data: wali kelas → kelasnya, guru mapel → kelas yang diajar, ortu → anaknya, selain itu 404. Lihat NIK utuh: izin khusus + konfirmasi identitas + audit.
  - 3b Impor siswa dari Excel Dapodik/templat dengan pratinjau (maks 5 MB/2000 baris, file privat dihapus).
  - 3c Absensi harian untuk HP (default Hadir, koreksi guru maks H+3) + rekap bulanan.
  - 3d Input nilai per penilaian + rilis ke orang tua.
  - 3e Undangan portal ortu (kode dicetak + tautan email, maks 200 email/hari), aktivasi (kode → OTP → password), portal ortu (anak saya, kehadiran, nilai yang dirilis).
  - 3f Pengajuan perubahan data ortu → verifikasi wali kelas → persetujuan operator; ekspor untuk Dapodik.
- **Tampilan HP rasa aplikasi**: tab bar bawah per role, mode SPA, PWA bisa dipasang (tanpa cache), beranda staf berisi ubin aksi cepat.
- Test akademik, impor, absensi, nilai, portal ortu, pengajuan: total 143 test.

### Diperbaiki (Fase 3)
- `SudoMode::guard` kini memeriksa juga saat modal dibuka (isi modal sensitif sebelumnya bisa tampil tanpa konfirmasi).
- Parameter closure Filament harus bernama `$query` (filter Agenda & tabel Siswa sebelumnya error 500).
- Kolom tanggal absensi disimpan `Y-m-d` (cast `date` membuat data tak terbaca di SQLite).

### Diubah
- Locale aplikasi `id` (Faker `id_ID`) dan `APP_NAME="SDN 110 Pasirkaliki Komarabudi"` di `.env.example`.

### Diperbaiki
- OTP email bawaan Filament dikirim lewat queue (`ShouldQueue`), sehingga di shared hosting bisa telat sampai 1 menit dan di lokal tidak muncul sampai worker jalan. Kedua panel sekarang memakai `EmailOtpCode` (sinkron).

### Keamanan
- Super Admin mendapat semua izin lewat `Gate::before` (`define_via_gate`). Role `panel_user` bawaan Shield dimatikan, supaya akses panel hanya dari role eksplisit.
- Secret TOTP dan kode pemulihan disimpan terenkripsi (cast dari Filament) dan disembunyikan dari serialisasi.
- `.gitignore` memblokir file yang berpotensi berisi data pribadi: `*.sql`, `*.sql.gz`, `*.zip`, `*.xlsx`, `*.xls`, `*.csv`, `/backups`, `.env.*` (kecuali `.env.example`).

### Belum dikerjakan (Fase 1)
- Permission per resource (dibuat dengan `shield:generate` saat resource pertama ada) dan pembagian izin per role.
- Deploy ke hosting dan disk backup Google Drive (ditunda: fokus lokal).
