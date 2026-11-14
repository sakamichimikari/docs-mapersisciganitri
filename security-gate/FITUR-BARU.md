# Security Gate untuk fitur baru (WAJIB sebelum fitur dianggap selesai)

> Setiap fitur atau perubahan kode **tidak boleh dinyatakan selesai, di-commit untuk MR, atau di-push** sebelum gate ini dijalankan dan hasilnya dicatat. Ini bagian dari "definisi selesai" proyek. Panduan lengkap langkah demi langkah: [RUNBOOK.md](RUNBOOK.md). Di Claude Code: skill `security-gate` (otomatis dipanggil, lihat `app/.claude/skills/security-gate/`).

## 1. Pilih mode

| Mode | Kapan | Isi |
|---|---|---|
| **RINGAN** | Setiap fitur/perubahan kode | Bagian 2 (tes + invarian) + checklist jenis fitur di Bagian 3 |
| **PENUH** | (a) menyentuh login/OTP/sesi/reset password, role/permission/policy, data siswa/wali/pengajuan, upload/unduh/ekspor/impor, konfigurasi (`.env`, `config/`, `bootstrap/app.php`, `deploy.sh`), header/CSP, dependensi (`composer.lock`/`package-lock.json`); (b) sebelum rilis atau go-live; (c) setelah update Laravel/Filament/Livewire | **Semua langkah** di [RUNBOOK.md](RUNBOOK.md), termasuk review 4 bidang dan laporan `security-reports/REPORT-<tanggal>.md` |

Ragu antara dua mode → **PENUH**. Perubahan murni teks/CSS/dokumen: cukup `php artisan test`.

## 2. Selalu (mode RINGAN dan PENUH)
Dari folder `app/` (atau worktree-nya):
```bash
php artisan test                    # seluruh suite harus hijau; catat jumlahnya
vendor/bin/pint --dirty             # gaya kode
composer audit --locked && npm audit --omit=dev    # bila composer.lock/package-lock.json berubah (selalu aman dijalankan)
```
Lalu jalankan **pemeriksaan invarian** (RUNBOOK Langkah 2) pada file yang berubah. Semuanya harus bersih.

## 3. Checklist per jenis fitur
Centang yang relevan. Tiap butir yang berlaku **harus punya test** (gagal bila perlindungannya dilepas).

**A. Halaman / Resource / Aksi Filament baru**
- [ ] Policy lengkap (extend `ContentPolicy` atau semua kemampuan); panel admin memakai `strictAuthorization`, jadi model tanpa policy = error.
- [ ] Query dimulai dari scope: `Student::visibleToStaff` / `visibleToGuardian`, `Classroom::visibleTo`; data di luar scope → 404.
- [ ] Aksi sensitif (hapus massal, ekspor, buka NIK utuh, unduh lampiran, ubah role/izin, cabut akses) dibungkus `SudoMode::guard()`; pemeriksaan tambahan lewat parameter kedua, bukan `->before()`.
- [ ] Aksi kustom di relation manager punya `->authorize()` (Filament mengizinkan aksi kustom secara bawaan).
- [ ] Method publik Livewire yang mengembalikan data/melakukan aksi: `protected` atau `#[Unexposed]`; ID dari browser divalidasi ulang di server (`#[Locked]` untuk properti ID).
- [ ] Izin baru dicatat di `Roles::defaultPermissions()` dan diputuskan siapa yang memegangnya (default: hanya Super Admin).

**B. Data pribadi baru (migrasi / kolom / model)**
- [ ] Kolom NIK/KK/identitas: `encrypted` cast + `$hidden`, dan (bila perlu dicari) blind index lewat `SensitiveData`.
- [ ] Model memakai `Auditable`; field pribadi di `$auditSensitive` (hanya nama field yang dicatat); tidak ada data pribadi di log.
- [ ] Migrasi punya `down()`, komentar tabel/kolom (enum = daftar nilai), `id` + `created_at`/`updated_at`.
- [ ] Retensi: kapan data dihapus? Jadwalkan di `routes/console.php` (`model:prune` / sweeper) dan tulis di 05 §5 + 08 §5. Foto/berkas ikut terhapus saat baris dihapus (hook `deleting` / `DeletesPublicFiles`).
- [ ] Tampilan: NIK/KK tersamar; nilai penuh hanya lewat `ViewNik:*` + sudo + audit.

**C. Upload / unduh / ekspor / impor**
- [ ] Gambar: `Fields::image()` / `Fields::richText()` (lewat `ImageSanitizer`; EXIF dibuang, batas piksel). Berkas privat di disk `local`, `->preventFilePathTampering()`.
- [ ] Non-gambar: whitelist MIME + ekstensi dari MIME server (bukan nama asli klien), nama acak, batas ukuran, tidak pernah di folder yang bisa mengeksekusi PHP.
- [ ] Unduhan: otorisasi per berkas (bukan sekadar bisa membuka record), `Cache-Control: no-store`, `nosniff`, dicatat audit bila memuat data pribadi.
- [ ] Ekspor: lewat `SpreadsheetExport` (sel berawalan `= + - @` dinetralkan) + sudo + audit. Impor: batas ukuran/baris, parsing di queue, NIK tidak masuk state Livewire publik.

**D. Form publik / rute publik / Livewire publik**
- [ ] Rute publik: controller `SiteController` (throttle) atau pola serupa; halaman publik **tanpa sesi/cookie** (`StatelessPublicPages`), kecuali halaman dengan form.
- [ ] Form: validasi server, anti-spam (honeypot + waktu + Turnstile **fail-closed** di produksi), rate limit per IP, teks dirender sebagai teks (tanpa HTML).
- [ ] HTML dari editor: model memakai `SanitizesHtml`; URL yang diketik admin lewat `SafeUrl` (hanya `/path` atau `https://`); tidak ada `{!! !!}` selain konten yang sudah lolos sanitasi.

**E. Login / sesi / akses akun**
- [ ] Faktor kedua (OTP email) hanya diatur oleh **satu saklar global** `App\Auth\LoginOtp` (keputusan user 14 Nov 2026, default mati): saat menyala, setiap akun di **kedua panel** wajib OTP (guard dan sesi dipakai bersama). Jangan menambah pengecualian per akun/role/panel atau jalur login yang melewati saklar (SEC-01).
- [ ] Jawaban seragam (isi + waktu) untuk akun terdaftar/tidak; penghitung percobaan **atomik** (`Cache::increment`/`RateLimiter`), dihitung sebelum kode diperiksa.
- [ ] Email OTP/notifikasi tanpa tautan login; email sistem dari domain `.sch.id`; kuota email dihitung (OTP dicadangkan).
- [ ] Perubahan email/password: notifikasi ke pemilik, perangkat tepercaya dicabut, `remember_token` diputar.

**F. Tugas terjadwal / queue / backup**
- [ ] Tidak butuh daemon/Node/Redis di produksi (shared hosting; cron `schedule:run`).
- [ ] Tugas retensi punya test (data lama hilang, data baru tetap); kegagalan tidak diam (log/notifikasi tanpa data pribadi).

**G. Dependensi baru**
- [ ] Paket populer dan masih dirawat; `composer audit`/`npm audit` bersih; lockfile ter-commit; tidak butuh akses jaringan saat runtime kecuali yang disetujui (mis. Turnstile, Google Drive). Catat di 02-STACK.

**H. Konfigurasi / `.env` baru**
- [ ] Default **aman** (fail-closed); variabel baru dicantumkan di `.env.example` dan di `ProductionPreflight` bila salah-isi berbahaya; **tidak ada `env()` di luar `config/`**.
- [ ] Header/CSP: sumber pihak ketiga baru dicantumkan eksplisit di `SecurityHeaders` (uji dulu di `report-only`, lalu enforce).

## 4. Mencatat hasil (wajib)
1. **Pesan commit/MR** memuat baris: `Security gate: RINGAN|PENUH, <n> test lulus, <catatan>` (mis. `Security gate: PENUH, 300 test lulus, laporan security-reports/REPORT-2026-12-01.md`).
2. `14-CHANGELOG.md` (bagian **Keamanan** bila ada perubahan perilaku keamanan) dan `11-PROGRESS.md` (log).
3. Mode PENUH: laporan baru di `security-reports/` dengan verdict **PASS / BLOCKED** (aturan di RUNBOOK Langkah 8). Alat yang tidak terpasang ditulis **"belum dicek"**; jangan menulis "aman", tulis "tidak ditemukan temuan pada cakupan ini".

## 5. Selesai hanya bila
- Suite hijau, invarian bersih, checklist Bagian 3 untuk jenis fitur ini tercentang (atau alasan tertulis kenapa tidak berlaku).
- Tidak ada temuan **CRITICAL/HIGH** terbuka. MEDIUM boleh ditunda hanya dengan alasan + penanggung jawab di laporan.
- Keputusan yang mengubah perilaku/desain sudah disetujui user (jangan diputuskan sendiri).
