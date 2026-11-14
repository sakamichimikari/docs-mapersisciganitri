# 05 — Spesifikasi Backend

> Mengikuti [02-STACK](02-STACK.md) v0.2: Laravel 12 monolit + Filament v4, MySQL/MariaDB, di shared hosting.

## 1. Arsitektur
```
[Browser] ──HTTPS──> [Cloudflare Free] ──> [Shared hosting cPanel]
                                             └── Laravel 12 (public_html → /public)
                                                  ├── /        Website publik (Blade)
                                                  ├── /admin   Filament panel admin & guru
                                                  ├── /ortu    Filament panel orang tua
                                                  ├── MySQL/MariaDB
                                                  ├── storage/app/public   (media publik)
                                                  ├── storage/app/private  (lampiran KK, foto siswa — di luar web root)
                                                  └── cron tiap menit: schedule:run
                                                        ├── queue:work --stop-when-empty (email, resize, import)
                                                        ├── backup harian → Google Drive
                                                        └── terbitkan konten terjadwal, hapus OTP/token kedaluwarsa
```
- Tidak ada REST API publik di v1, karena semua UI dirender server (Blade/Livewire). Ini memperkecil permukaan serangan.
- Email OTP dikirim **langsung (sinkron)**, bukan lewat queue, supaya user tidak menunggu sampai cron berikutnya (maks 1 menit). Email lain (undangan, notifikasi) lewat queue database.
- `CACHE_STORE=database` (atau `file`), **bukan** `array`. Filament menyimpan state tantangan MFA di cache default, dan `RateLimiter` untuk lockout juga memakai cache.

### 1a. Lapisan auth kustom di atas MFA Filament (hasil review 06 §2)
| Komponen | Implementasi |
|----------|--------------|
| **Spike awal Fase 1** ✅ **selesai 14 Nov 2026** (Filament v4.16.3, dikunci oleh `tests/Feature/Auth/MultiFactorAuthenticationTest.php`) | **Keputusan: pakai provider bawaan, tidak perlu provider email kustom.** Hasil baca kode: <br>• OTP email 6 digit dari `random_int`, disimpan sebagai **hash bcrypt** di cache, terikat ke user + session ID, sekali pakai, dan kode baru menimpa kode lama ✅ <br>• Masa berlaku diatur `codeExpiryMinutes(5)` ✅ <br>• Secret TOTP terenkripsi, kode pemulihan (8 buah) di-hash lalu dienkripsi, kode TOTP tidak bisa dipakai ulang ✅ <br>• **Kirim ulang bawaan: maks 2 per menit per user** → target 60 detik + 5/jam dibangun kustom <br>• **Tidak ada batas percobaan per kode.** Yang ada: tantangan MFA dibatasi 5 percobaan/menit per user, form login 5/menit per IP → "5 percobaan lalu kode hangus" + lockout 10 kali dibangun kustom <br>• `requiresMultiFactorAuthentication()` berlaku untuk seluruh panel dan dievaluasi saat registrasi route → MFA wajib per role tetap kustom (dikonfirmasi) <br>• User bisa **mematikan OTP email sendiri** dari halaman profil → harus disembunyikan/diblokir di lapisan kustom <br>• State OTP memakai cache default; driver `database` mendukung lock ✅ <br>• **Notifikasi OTP bawaan dikirim lewat queue** (`ShouldQueue`) → diganti `App\Notifications\Auth\EmailOtpCode` yang sinkron, sesuai §1 |
| MFA per role (**diubah 14 Nov 2026**) | **Keputusan user: Super Admin memakai OTP email saja, tanpa authenticator** (membalik S1/C3). `User::hasEmailAuthentication()` selalu `true`, jadi **setiap akun punya OTP email di kedua panel** (menutup SEC-01: dulu Super Admin ber-TOTP tidak mendapat OTP email dan `/ortu/login` selesai hanya dengan password). TOTP tetap opsional untuk guru/ortu lewat `SchoolAppAuthentication`, yang **tidak menawarkan TOTP ke Super Admin** (`isEnabled()` false, tanpa tombol di profil); secret TOTP lama Super Admin diabaikan (login maupun konfirmasi identitas). Middleware `EnsureSuperAdminHasAppAuthentication` dihapus. **Kompensasi risiko** (email operator = kunci seluruh sistem): email pemberitahuan **setiap** Super Admin berhasil masuk (`SuperAdminLoggedIn`, menggantikan peringatan perangkat baru); OTP Super Admin berlaku **3 menit** (akun lain 5); Super Admin tanpa "ingat perangkat"; sudo mode tetap; email penguncian akun dibatasi 1/24 jam per akun (SEC-14, melindungi kuota OTP) |
| Saklar OTP login (**14 Nov 2026**) | `App\Auth\LoginOtp` (tabel `settings`, kunci `login_otp_enabled`; bila belum pernah diatur → `config('security.login_otp_default')` = `false`). `User::hasEmailAuthentication()` = nilai saklar, jadi berlaku sama untuk semua akun di kedua panel. Diubah lewat halaman `App\Filament\Pages\SecuritySettings` (cek role `super_admin`, `SudoMode::guard`, method pengubah `protected`) atau `php artisan app:login-otp on|off` (pemulihan). Perubahan → audit `security.login_otp_enabled/disabled` + email `LoginOtpChanged` (langsung, bukan antrean) ke semua Super Admin; menyalakan mencabut semua sesi lain di tabel `sessions` (SEC-53). Gagal baca pengaturan (selain tabel belum ada) → OTP dianggap menyala (SEC-52). Halaman memakai dua aksi berarah tetap `enableOtp`/`disableOtp` (SEC-54). `ConfirmIdentity` meminta password saja bila saklar mati dan user tanpa TOTP. Saat mati: `ProductionPreflight::warnings()` (tidak menggagalkan) + banner di beranda Super Admin. Test: `LoginOtpToggleTest`; test lama berjalan dengan saklar menyala (`tests/TestCase.php`) |
| Jeda kirim ulang & lockout | `RateLimiter` dengan kunci `otp-resend:{user}` (60 detik, 5/jam) dan `auth-fail:{user}` + `auth-fail:{ip}` (10 gagal → `locked_until` = +15 menit, email pemberitahuan) |
| Ingat perangkat | Setelah MFA sukses dan dicentang: buat token acak → cookie `HttpOnly; Secure` + hash di `trusted_devices`. Saat login berikutnya, token valid dan belum dicabut → lewati tantangan MFA |
| Sudo mode | Trait/aksi `RequiresRecentConfirmation`: aksi sensitif (ubah role, hapus siswa, ekspor data siswa, buka NIK utuh) meminta password + kode MFA, lalu `session('auth.confirmed_at')` berlaku 10 menit. **Berlaku juga untuk Super Admin** (C4) |
| Notifikasi | Event → email: perangkat baru, akun terkunci, ganti password/email, perangkat tepercaya ditambah/dicabut |

Struktur kode:
```
app/
  Models/
  Policies/                 # otorisasi per data (kelas, anak)
  Actions/                  # use case: ApproveChangeRequest, RecordAttendance, ImportDapodik, ...
  Filament/Admin/{Resources,Pages,Widgets}
  Filament/Ortu/{Pages,Widgets}
  Http/Controllers/Public/
  Support/                  # SensitiveFields, Masking, BlindIndex
```

## 2. Model data (ringkas)

Semua resource yang muncul di URL panel memakai **ULID** sebagai route key supaya ID tidak bisa ditebak berurutan.

### Identitas & akses
- `settings` (key unique, value JSON, updated_by → users, timestamps): pengaturan sistem yang diubah dari panel; saat ini hanya `login_otp_enabled`
- `users` (name, email unique, password, status[active/suspended/invited], last_login_at, `locked_until`, kolom MFA milik Filament: secret TOTP terenkripsi, kode pemulihan terenkripsi, flag email-auth)
- `roles`, `permissions`, pivot spatie
- `trusted_devices` (user_id, token_hash, user_agent, ip_prefix, last_used_at, expires_at, revoked_at). **Dibangun sendiri**, karena Filament v4 tidak menyediakan "ingat perangkat" (06 §2). Durasi: guru 7 hari, ortu 30 hari, Super Admin tidak boleh membuat entri
- `auth_events` (user_id?, email_hash, ip, type[login_fail/otp_fail/otp_resend/lockout/new_device], created_at). Dipakai untuk lockout per akun dan per IP, notifikasi, dan audit. Penghitungan cepat lewat `RateLimiter` (cache driver database)
- `invitations` (email, role, guardian_id?, code_hash, expires_at, accepted_at)
- `audit_logs` (actor_id, action, subject_type/id, changes json, ip, user_agent, created_at). Field sensitif hanya dicatat **nama field**-nya, tanpa nilai (lihat 08 C1)

### Konten publik
- `school_profile` (singleton: nama, NPSN, alamat, kontak, akreditasi, sosmed, sambutan kepsek, statistik, logo, warna)
- `pages`, `posts`, `categories`, `tags`, `events`, `announcements`, `sliders`
- `staff` (user_id?, name, slug, position, subject, photo, bio, order, is_public)
- `spmb_info` (tahun, jadwal json, jalur json, syarat, kuota, faq json, link_resmi)
- `galleries`, `gallery_items`, `achievements` (P1)
- `contact_messages` (name, contact, message, status, ip, created_at)
- `media` (path, disk, visibility[public/private], mime, size, width, height, alt, variants json, uploaded_by)

### Akademik
- `academic_years` (contoh: "2026/2027", is_active), `semesters` (ganjil/genap)
- `classrooms` / rombel (academic_year_id, grade 1–6, name "4A", homeroom_teacher_id)
- `subjects`, `teaching_assignments` (teacher_id, classroom_id, subject_id)
- `students` (nisn unique, nis, nik **terenkripsi** + `nik_bidx`, name, gender, birth_place, birth_date, religion, alamat…, photo, photo_consent, status[aktif/lulus/pindah])
- `classroom_student` (enrollment per tahun ajaran)
- `guardians` (user_id?, name, relation, phone, email, job, nik **terenkripsi** + `nik_bidx`)
- `guardian_student` (can_access_portal, revoked_at, revoked_by, revoke_reason). Pencabutan dilakukan operator atas permintaan tertulis kepala sekolah dan tercatat di audit log
- `attendances` (student_id, classroom_id, date, status[H/S/I/A], note, recorded_by), unique(student_id, date)
- **Penilaian (cukup input nilai, tanpa rapor):**
  - `assessments` (classroom_id, subject_id, semester_id, title contoh "Sumatif Bab 2", type[formatif/sumatif/sas] opsional, date, max_score default 100, released_at, created_by)
  - `assessment_scores` (assessment_id, student_id, score decimal(5,2), note nullable), unique(assessment_id, student_id)
  - Ortu hanya melihat `assessments` yang `released_at` tidak null.
- `change_requests` (student_id, requested_by, payload **encrypted json** {field: {old,new}}, attachment (private), status[pending/verified/approved/rejected], reviewed_by, reviewed_at, reason)

## 3. Rute & aksi utama
| Area | Rute / aksi | Akses |
|------|-------------|-------|
| Publik | `GET /`, `/profil`, `/guru`, `/berita/{slug}`, `/agenda`, `/spmb`, `/kontak`; `POST /kontak` (Livewire) | Tanpa login; rate limit + Turnstile di form |
| Auth | Login, MFA, lupa password, dan aktivasi undangan (bawaan Filament + halaman aktivasi kustom) | — |
| Panel admin | Resource CRUD (lihat 04 §3) | Permission Shield, misalnya `view_any_post`, `publish_post` |
| Absensi | Halaman `RecordAttendance` | `attendance.record` + Policy: wali kelas tersebut |
| Nilai | Halaman `ScoreEntry`, aksi `release` | `assessment.manage` + Policy: guru yang mengajar mapel di kelas itu (atau wali kelas) |
| Persetujuan | Aksi `verify` (wali kelas) → `approve`/`reject` (operator) | `change_requests.review` |
| Panel ortu | Daftar anak, detail anak, ajukan perubahan | Role `ortu` + Policy kepemilikan (`guardian_student` aktif) |

## 4. Otorisasi berlapis
1. **Akses panel**: `User::canAccessPanel()`. Panel `admin` hanya untuk role staf, panel `ortu` hanya untuk role `ortu`.
2. **Permission** (RBAC via Shield).
3. **Policy/scope data**: query di-*scope* sejak awal (`Student::visibleTo($user)`), sehingga wali kelas hanya melihat kelasnya, guru mapel hanya kelas dan mapel yang diajar, dan ortu hanya anaknya. Data di luar scope menghasilkan **404**.
4. Super Admin mendapat akses penuh lewat `Gate::before`, **kecuali** aksi sensitif yang tetap meminta konfirmasi ulang password/MFA (sudo mode, §1a).

## 5. Job & jadwal (via cron cPanel)
Satu entri cron: `* * * * * cd ~/app && php artisan schedule:run >> /dev/null 2>&1`

| Tugas | Frekuensi |
|-------|-----------|
| `queue:work --stop-when-empty --max-time=50` | Tiap menit |
| Terbitkan berita/agenda terjadwal | Tiap menit |
| Hapus OTP, token undangan, sesi kedaluwarsa | Harian |
| Kirim undangan ortu bertahap: batas harian (usulan 200/hari, per kelas), sisa kuota Brevo dicadangkan untuk OTP; catat jumlah email terkirim per hari dan kirim alert saat ≥ 80% kuota (lihat 06 §5) | Harian |
| `backup:run` (DB + storage, zip terenkripsi), `backup:clean`, `backup:monitor` (email jika gagal) | Harian 01:00–03:00 |
| Pruning audit log > 2 tahun, pesan kontak > 1 tahun | Bulanan |
| Nonaktifkan akun ortu ± 1 tahun setelah semua anaknya lulus/pindah | Bulanan |
| Hapus lampiran KK dari pengajuan yang sudah selesai (+ masa tenggang 30 hari) | Harian |
| Saat siswa dihapus: foto siswa dan lampiran pengajuannya ikut dihapus (hook `Student::deleting`). Penyapu harian menghapus lampiran pengajuan yang tidak lagi dirujuk data mana pun (`PrivateFileSweeper`) | Saat hapus + harian 02:52 |
| File publik (foto berita/agenda/galeri/guru/prestasi/ekskul, dokumen unduhan, lampiran editor) dihapus saat kontennya dihapus atau diganti (`DeletesPublicFiles`, SEC-24) | Saat hapus/ubah |
| Salinan backup ke Google Drive sekolah (`backup:offsite`), hapus salinan Drive > 30 hari; email peringatan bila > 26 jam | Harian 02:15 / 03:05 |
| Hapus NIK/KK siswa yang sudah diarsipkan. **Baru diaktifkan setelah masa wajib simpan dikonfirmasi Disdik** | Bulanan |

## 6. Import data Dapodik
Upload xlsx hasil ekspor Dapodik (maks 5 MB) → diproses di queue → pratinjau (baru/berubah/konflik) → operator mengonfirmasi → upsert berdasarkan NISN. Disertai ekspor balik "perubahan yang disetujui" untuk diinput manual operator ke Dapodik.

## 7. Kenaikan kelas (P1)
Wizard akhir tahun: buat tahun ajaran baru → salin rombel → pindahkan siswa massal (naik/tinggal) → kelas 6 berstatus `lulus` → akses ortu siswa lulus dinonaktifkan setelah masa tenggang.
