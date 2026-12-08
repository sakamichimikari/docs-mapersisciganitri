# Security Gate: runbook lengkap (untuk Claude Code)

> **Cara pakai (cukup satu kalimat ke Claude Code mana pun di proyek ini):**
> *"Baca `docs/security-gate/RUNBOOK.md` lalu jalankan security gate untuk `<branch / rentang commit / seluruh app>`."*
> Tidak perlu pindah session: satu session bisa menjalankan semuanya (otomatis, review kode, laporan, perbaikan, uji ulang). Dokumen ini adalah versi proyek ini dari `/security-gate` di hub Semesta, yang tidak bisa dipakai di luar hub.

Konteks: aplikasi menyimpan **data pribadi anak** (NIK/KK, nilai, absensi; UU PDP). Standarnya **ketat**: lebih baik melaporkan "belum dicek" daripada mengklaim aman. Acuan kontrol: [06-SECURITY](../06-SECURITY.md) (yang dipilih), [08-SECURITY-THREAT-MODEL](../08-SECURITY-THREAT-MODEL.md) (risiko + uji), laporan terakhir di [security-reports/](../security-reports/).

## 0. Kapan gate wajib dijalankan
- Sebelum **go-live** dan sebelum setiap rilis ke produksi.
- Sebelum push/merge perubahan yang menyentuh: login/OTP/sesi/reset password, role/permission/policy, data siswa/wali/pengajuan, upload/unduhan/ekspor/impor, konfigurasi (`.env`, `config/`, `bootstrap/app.php`, `deploy.sh`), header/CSP, atau dependensi (`composer.lock`, `package-lock.json`).
- Setelah update Laravel/Filament/Livewire (periksa perilaku bawaan yang diandalkan kode).
- Setelah ada laporan insiden atau temuan baru.
Perubahan murni teks/CSS/dokumen: cukup Langkah 1 + 2.

## 1. Aturan main (jangan dilanggar)
1. **Jangan mengarang hasil.** Alat yang tidak terpasang = "BELUM DICEK", bukan lulus. Test yang tidak dijalankan = "tidak dijalankan".
2. **Jangan membaca atau mencetak isi `.env`, `*.sql`, backup, atau data siswa asli.** Cek hanya nama kunci/tipe. Temuan rahasia dilaporkan sebagai `file:baris` + jenisnya (tersamar).
3. **Hanya lokal** (`localhost`/`127.0.0.1`, akun demo seeder). Jangan menyentuh staging/produksi, jangan memakai kredensial nyata, jangan memicu dialog `alert/confirm` browser.
4. **Jangan commit/push kecuali user memintanya.** Commit dengan path eksplisit (bukan `git add -A`), pesan singkat Bahasa Indonesia, tanpa baris Co-Authored-By.
5. **Bekerja di worktree terpisah** bila ada session lain yang mengedit `app/` (`git worktree add ../app-sec -b sec/<topik>`; `composer install`; salin `.env`). Kembalikan ke `main` lewat rebase + suite hijau.
6. **Perbaikan yang mengubah perilaku atau desain → tanya user dulu.** Perbaikan kecil dan jelas (validasi, header, `authorize`, hapus data bocor) boleh langsung, dengan test.
7. Setiap perbaikan **wajib punya test yang gagal bila perbaikan dilepas** (buktikan sekali dengan mencabut perbaikannya sementara).
8. Catat hasil di `14-CHANGELOG.md` (bagian Keamanan), `11-PROGRESS.md` (log), dan laporan. Jangan menaruh `.md` baru di repo app.

## 2. Langkah gate

### Langkah 1 — Otomatis (selalu)
Jalankan dari folder `app/` (atau worktree):
```bash
composer audit --locked                 # CVE dependensi PHP
npm audit --omit=dev                    # CVE dependensi JS
vendor/bin/pint --test                  # gaya kode (bukan keamanan, tapi gagal = jangan lanjut)
php artisan test                        # seluruh suite; catat jumlah lulus/gagal
php artisan app:preflight               # hanya bermakna dengan APP_ENV=production; lokal akan "dilewati"
git log -p --all -S"APP_KEY=base64" --oneline          # kunci pernah ter-commit?
git log --all --name-only --pretty=format: | sort -u | grep -iE '\.env($|\.)|\.sql|\.xlsx|\.csv|backup|\.pem|\.key'   # berkas sensitif di riwayat
git ls-files | grep -iE '\.env|\.sqlite|storage/app/'  # yang ter-track (hanya .env.example dan .gitignore yang wajar)
```
Pemindai tambahan (pasang bila belum ada; **BELUM DICEK** bila tidak ada): `trivy fs --scanners vuln,secret,misconfig .`, `semgrep --config p/php --config p/owasp-top-ten app resources routes`, `gitleaks detect --redact`. Gagal/high/critical = temuan.

### Langkah 2 — Pemeriksaan invarian (cepat, selalu)
Semua ini harus **kosong/benar**; jika tidak, itu temuan (konteks di tabel):
```bash
rg -n "whereRaw|selectRaw|orderByRaw|DB::raw|DB::unprepared" app            # SQL mentah
rg -n "\{!!" resources/views                                                # HTML tidak di-escape (hanya konten yang lolos SanitizesHtml)
rg -n "Student::visibleTo\(" app tests                                       # sudah dihapus: pakai visibleToStaff/visibleToGuardian
rg -n "env\(" app routes bootstrap | rg -v "config/"                        # env() di luar config tidak bekerja saat config ter-cache
rg -n "->(unguard|forceFill)\(" app                                          # mass-assignment ke model sensitif
rg -n "saveQuietly|insert\(|DB::table\('(students|guardians|change_requests)'" app   # jalur tulis yang melewati event model (audit, sanitasi)
rg -n "Storage::(disk\('public'\))?->(put|putFile)" app                      # unggahan di luar Fields/ImageSanitizer
rg -n "setHeader|Set-Cookie|response\(\)->cookie" app                        # cookie baru di halaman publik
```
Pemeriksaan struktural (baca kode, bukan grep):
- **Resource/Page Filament baru:** punya policy lengkap (extend `ContentPolicy` atau semua kemampuan; panel admin `strictAuthorization`), `getEloquentQuery()` dimulai dari `Student::visibleToStaff` / `Classroom::visibleTo`.
- **Method publik Livewire** yang melakukan aksi sensitif harus `protected` atau `#[Unexposed]`, dan dibungkus `SudoMode::guard()` bila: ubah role/izin, hapus siswa/kelas/tahun, ekspor data siswa, buka NIK utuh, unduh lampiran KK, cabut akses wali. Pemeriksaan tambahan di `SudoMode::guard($action, $afterConfirmed)` (bukan `->before()`).
- **Model baru berisi data anak:** `use Auditable` + field pribadi di `$auditSensitive`; `$hidden` untuk kolom terenkripsi; tidak ada kolom pribadi polos tanpa alasan.
- **Upload gambar:** hanya lewat `Fields::image()` / `Fields::richText()` (`ImageSanitizer`); file privat di disk `local`; model dengan unggahan memakai `DeletesPublicFiles` atau hook `deleting`.
- **Rute publik baru:** controller `SiteController` (throttle, tanpa sesi) atau tambahkan ke `StatelessPublicPages`; `/kontak` satu-satunya yang boleh punya sesi.
- **Halaman auth baru:** jawaban seragam (tanpa bocoran akun), penghitung atomik (`Cache::increment`/`RateLimiter`), tidak ada tautan di email OTP.

### Langkah 3 — Triage risiko file (dari `git diff --name-only <base>`)
| Risiko | Pemicu |
|---|---|
| **TINGGI** | `app/Auth/**`, `app/Filament/Auth/**`, `app/Http/Middleware/**`, `Policies/**`, `Models/{User,Student,Guardian,ChangeRequest}.php`, `Academic/ChangeRequests.php`, `Support/{SensitiveData,ImageSanitizer,SafeUrl}.php`, `Providers/Filament/*`, `bootstrap/app.php`, `config/{session,auth,backup,filesystems,mail}.php`, `routes/*`, migrasi, `scripts/deploy.sh`, `.env.example`, `composer.lock` |
| SEDANG | Resource/Page Filament, `Academic/*`, `Livewire/*`, controller publik, notifikasi, view yang merender data pengguna |
| RENDAH | test, dokumen, CSS, teks UI |
Refactor tanpa bukti aman = TINGGI. Ukuran diff tidak menurunkan risiko.

### Langkah 4 — Review kode (4 bidang)
Satu bidang per agen **paralel** (disarankan) atau berurutan oleh satu session. Pakai subagen `security-engineer` bila ada; bila tidak, `general-purpose`. Agen hanya **membaca** (Read/Grep, Bash read-only), tidak mengubah file, tidak membaca `.env`.

| Bidang | Cakupan file | Yang dicari |
|---|---|---|
| **A. Auth & sesi** | `app/Auth/**`, `Filament/Auth/**`, `Filament/Account/**`, `Http/Middleware/**`, `Models/User.php`, `Providers/Filament/*`, `bootstrap/app.php`, `config/{session,auth}.php`, notifikasi auth | OTP (CSPRNG, hash, kedaluwarsa, sekali pakai, percobaan atomik), lockout + pesan seragam/waktu respons, perangkat tepercaya, sudo mode (bisa dilewati lewat Livewire?), timeout sesi, cookie, trusted proxy/IP, header/CSP, reset password, jalur login tanpa faktor kedua (kedua panel berbagi guard/sesi), ganti email/password |
| **B. Otorisasi & scope data** | `Policies/**`, `Models/{Student,Classroom,Guardian,ChangeRequest,Assessment,Attendance,TeachingAssignment}.php`, `Filament/Resources/**`, `Filament/Pages/**`, `Filament/Ortu/**`, `Academic/**` | IDOR (ortu A → anak B, wali kelas → kelas lain), semua query lewat `visibleToStaff`/`visibleToGuardian`, relation manager/aksi tanpa `authorize`, role escalation, pemisahan pemohon/verifikator/penyetuju, method publik Livewire, bulk/cascade delete, policy lengkap |
| **C. Input, output, berkas** | `routes/web.php`, `Http/Controllers/Public/**`, `Livewire/ContactForm.php`, `Models/Concerns/**`, `Filament/Support/Fields.php`, `Support/{ImageSanitizer,SafeUrl,SpreadsheetExport}.php`, impor/ekspor, `resources/views/**`, `public/**` | XSS (sanitasi di semua jalur tulis, `{!! !!}`, skema URL), upload (MIME+magic bytes, ukuran, EXIF, polyglot, SVG), unduhan (IDOR, ekstensi, path traversal), formula injection, form kontak/Turnstile/rate limit, SQL, impor xlsx, service worker |
| **D. Data, rahasia, konfigurasi** | `Support/SensitiveData.php`, `Audit/**`, `Models/**` (`$hidden`, `$casts`), `database/migrations/**`, `database/seeders/**`, `config/**`, `.env.example`, `.gitignore`, `scripts/deploy.sh`, `routes/console.php`, `composer.json`, riwayat git | NIK/KK/OTP/token di log/audit/payload, enkripsi + blind index + kunci, backup (enkripsi, `.env`/`APP_KEY` tidak ikut), default produksi yang tidak aman (`app:preflight`), retensi (job terjadwal benar-benar ada), seeder demo di produksi, deploy (hak akses, least-privilege DB), rantai pasok |

**Templat prompt agen** (ganti `<…>`):
```
Security audit (READ-ONLY; jangan mengubah/membuat file; jangan membaca atau mencetak isi .env atau data siswa) untuk aplikasi Laravel 12 + Filament v4 di <path> yang menyimpan data pribadi anak (NIK/KK). Audit SANGAT ketat.
Baca dulu: CLAUDE.md di repo app, docs/06-SECURITY.md, docs/08-SECURITY-THREAT-MODEL.md (§1.1, §6), dan laporan terakhir docs/security-reports/ (jangan melaporkan ulang yang sudah diperbaiki, kecuali regresi).
BIDANG: <A/B/C/D> — file: <cakupan dari tabel>. Cek: <kolom "Yang dicari">.
RUANG LINGKUP DIFF: <rentang commit atau 'seluruh app'>.
Bandingkan kode dengan janji dokumen dan daftarkan setiap tempat kode LEBIH LEMAH dari dokumen.
FORMAT jawaban (Bahasa Indonesia, ringkas): temuan urut tingkat keparahan (CRITICAL/HIGH/MEDIUM/LOW/INFO). Tiap temuan: ID (<bidang>-n), file:baris, apa yang salah, skenario serangan konkret (peran apa melakukan apa terhadap data siapa), confidence 1-10, saran perbaikan 1-2 baris. Hanya yang kamu VERIFIKASI dengan membaca kodenya; yang tidak pasti masuk 'PERLU VERIFIKASI'. Tutup dengan daftar singkat yang diperiksa dan benar. Jangan bertele-tele.
```

### Langkah 5 — Verifikasi ulang temuan (hindari laporan palsu)
Untuk setiap temuan **CRITICAL/HIGH** (dan MEDIUM yang diragukan): baca ulang bukti di kode atau source vendor, atau buktikan dengan test/percobaan lokal. Tandai di laporan: ✔ = diverifikasi sendiri, ◐ = dari agen saja. Singkirkan: temuan teoretis tanpa jalur serangan nyata, DoS volumetrik umum, kerentanan di dependensi yang tidak dipakai, saran gaya. Ambang confidence ≥ 8 untuk masuk tabel utama.

### Langkah 6 — Laporan
Tulis `docs/security-reports/REPORT-<YYYY-MM-DD>.md` (satu file per putaran; jangan menimpa yang lama):
1. **Verdict** `PASS` / `BLOCKED` + hitungan per tingkat (aturan di Langkah 8).
2. **Cakupan & metode** (bidang, rentang commit, versi Laravel/Filament/Livewire) dan **yang TIDAK dicakup** (alat tidak terpasang, test tidak dijalankan, tanpa runtime/pentest).
3. Tabel temuan per tingkat: `ID | temuan | lokasi | skenario | perbaikan | cek (✔/◐)`.
4. Yang diperiksa dan benar (ringkas), perlu-verifikasi runtime.
5. Rencana perbaikan bergelombang: **G1** = blokir rilis, kecil dan jelas; **G2** = butuh keputusan user; **G3** = hardening.
Gunakan ID unik berlanjut dari laporan terakhir (`SEC-nn`).

### Langkah 7 — Perbaikan dan uji ulang
1. Perbaiki **G1** (tanpa bertanya), tiap temuan + test regresi. Tanyakan **G2** ke user (ringkas: pilihan, dampak, rekomendasi), lalu kerjakan.
2. Setelah perbaikan: `php artisan test` penuh, `vendor/bin/pint --dirty`, lalu **review ulang temuan yang sama** (maks. 2 putaran). Perbaikan yang belum dicek ulang tidak dianggap beres.
3. Perbarui laporan (bagian status), `14-CHANGELOG.md`, `11-PROGRESS.md`.
4. Commit dan push **hanya bila user meminta**; rebase di atas `origin/main` dan jalankan suite lagi sebelum push.

### Langkah 8 — Verdict
- **BLOCKED** bila ada CRITICAL/HIGH yang belum diperbaiki, atau suite gagal, atau `composer audit`/`npm audit` melaporkan kerentanan high/critical yang dibawa perubahan ini, atau ada rahasia di riwayat git, atau pemeriksaan invarian (Langkah 2) gagal tanpa pengecualian tertulis.
- **PASS** hanya bila semua di atas bersih dan "yang tidak dicakup" tertulis jujur. Pemindai yang belum terpasang menghasilkan **"PASS dengan catatan: pemindai X belum dijalankan"**, bukan PASS polos.
- MEDIUM boleh ditunda dengan alasan dan penanggung jawab di laporan; LOW dicatat.

### Langkah 9 — Uji browser (opsional, sebelum go-live dan setelah perubahan auth/CSP/upload)
Pakai Claude in Chrome (tool `mcp__claude-in-chrome__*`), **hanya lokal**, `migrate:fresh --seed` (menghapus DB lokal: **minta persetujuan user dulu**), `php artisan serve` + `npm run build`, akun demo `@mapersis.test` (password `password`; OTP email terbaca di `storage/logs/laravel.log`). Daftar periksa:
- **A. CSP:** header ada di semua halaman; pasang listener `securitypolicyviolation` + performance API (konsol sering tidak menangkap laporan CSP); ulangi dengan `CSP_MODE=enforce` di `.env` lokal (jangan di-commit).
- **B. Cookie:** halaman publik tanpa `Set-Cookie` (kecuali `/kontak`).
- **C. Login OTP** semua peran (Super Admin hanya OTP email), salah 5× hangus, 10 gagal terkunci, email tak dikenal pesan sama, tanpa "Ingat saya".
- **D. Lupa password:** jawaban identik terdaftar/tidak, sekali pakai, sesi lama keluar.
- **E. Profil/sesi:** email terkunci, "Perangkat & sesi".
- **F. Otorisasi:** guru hanya kelasnya (404 lainnya), tanpa tombol cabut akses/atur pengajar, ortu hanya anaknya, wali kelas yang juga ortu.
- **G. Pengajuan data:** tiga orang berbeda; unduh lampiran minta konfirmasi identitas.
- **H. Upload:** galeri 3 foto, lampiran editor, lampiran ortu: EXIF/GPS hilang, ≤ lebar target, file palsu ditolak (bukan 500).
- **I. Hapus kelas** berabsensi ditolak. **J. Konsol** tanpa error JS.
Catatan: jendela otomasi Chrome bisa ±1 fps; langkah yang macet boleh dijalankan lewat `$wire` Livewire di sesi yang sama, **sebutkan mana yang begitu**. Kembalikan `.env`, hapus data uji.

## 3. Daftar periksa regresi (jangan sampai kembali)
Temuan yang sudah ditutup dan dikunci test (`tests/Feature/Auth/HardeningWave{1,2,3}Test.php`, `PasswordResetTest`); bila salah satu test ini dihapus/diubah tanpa alasan = temuan:
SEC-01 setiap akun punya faktor kedua di kedua panel **saat saklar OTP menyala** (test lama berjalan dengan saklar menyala lewat `tests/TestCase.php`; perilaku saat mati dikunci `LoginOtpToggleTest`) · SEC-02 URL berskema berbahaya · SEC-03 trusted proxy tanpa `env()` · SEC-04/05 tanpa "Ingat saya" + rotasi token · SEC-07 aksi cabut akses butuh izin · SEC-09 header di panel · SEC-10/CSP · SEC-11 timeout sesi · SEC-12/13 penghitung atomik + email tak dikenal terkunci · SEC-15 method Livewire tidak terekspos · SEC-16 unduh KK sudo+audit · SEC-17 hapus kelas · SEC-18/19/20 scope, policy, role bawaan · SEC-23 gambar dibersihkan · SEC-25 Turnstile fail-closed · SEC-27/31 file yatim + prune · SEC-28/33 preflight + kunci kuat · SEC-42/43 pemisahan peran pengajuan · SEC-44 status akun · SEC-48 halaman publik tanpa sesi · reset password seragam.

## 4. Risiko diterima (jangan dilaporkan ulang sebagai temuan baru kecuali berubah)
`script-src 'unsafe-inline' 'unsafe-eval'` (kebutuhan Alpine/Livewire; CSP tidak melindungi dari XSS inline) · Super Admin hanya OTP email (08 §10, dengan kompensasi + syarat operasional) · saklar OTP login global, default mati (08 §11; temuan hanya bila implementasinya lebih lemah dari 08 §11, atau OTP masih mati saat data asli sudah masuk) · URL foto siswa privat berlaku sampai akhir jam (SEC-35) · SEC-34, 38, 46, 50 (lihat laporan terakhir §9).

## 5. Sebelum go-live (tambahan di luar kode)
Self-assessment OWASP ASVS L2 + **review sejawat**; pentest pihak luar bila anggaran ada (S7) · uji restore backup + `APP_KEY`/`BLIND_INDEX_KEY` dicadangkan terpisah · email Super Admin = akun sekolah dengan 2FA di penyedia email, minimal dua akun Super Admin · SPF/DKIM/DMARC `.sch.id` aktif · `app:preflight` lulus di server · CSP: uji `enforce` di hosting (Turnstile + unggah foto) sebelum mengubah default · kebijakan privasi disetujui kepala sekolah.

## 6. Setelah selesai
Beri tahu user dengan ringkas: verdict, jumlah temuan per tingkat, yang diperbaiki (dengan commit bila sudah), yang menunggu keputusan, dan **yang belum terbukti**. Jangan menyatakan "aman"; nyatakan "tidak ditemukan temuan pada cakupan ini".
