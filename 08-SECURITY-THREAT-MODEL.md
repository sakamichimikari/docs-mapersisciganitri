# 08 — Threat Model, Celah Dokumen & Hardening

> Pelengkap [06-SECURITY](06-SECURITY.md). Dokumen 06 berisi **kontrol yang dipilih**; dokumen ini berisi **hasil review silang semua dokumen (01–07)**, model ancaman, kontrol tambahan yang belum ada, dan skenario uji keamanan.
> Status: **DRAFT v0.2** · Dibuat: 14 Nov 2026 · Semua keputusan S1–S8 sudah diambil (lihat §9).
> **v0.2:** disesuaikan dengan keputusan stack (Laravel + Filament di shared hosting, tanpa Nuxt/Redis/VPS/REST API). C3 dan S1 sempat diputuskan "TOTP Super Admin P0", lalu **dibalik oleh user pada 14 Nov 2026: Super Admin memakai OTP email saja** (lihat C3, S1, dan §10).

## 1. Hasil review silang dokumen

### 1.1 Ketidakkonsistenan yang harus diperbaiki sebelum coding
| # | Temuan | Lokasi | Dampak | Usulan |
|---|--------|--------|--------|--------|
| C1 | `audit_logs.before/after` (jsonb) menyimpan nilai lama/baru, padahal 06 §4 melarang NIK masuk log. Perubahan data siswa/wali otomatis membocorkan NIK ke audit log. | 05 §2 vs 06 §4 | Kebocoran NIK lewat tabel yang bisa dibaca banyak admin | Audit hanya mencatat **nama field yang berubah** untuk field sensitif (`nik`, `kk`, alamat), atau nilai tersamar. Daftar field sensitif dibuat sebagai konstanta. |
| C2 | Sama untuk `change_requests.payload {old,new}` yang berisi NIK/alamat dalam jsonb **tidak terenkripsi**. | 05 §2 | Data sensitif tersimpan plaintext | Enkripsi payload (`encrypted:array` cast) atau enkripsi per field sensitif. |
| C3 | TOTP untuk Super Admin dijadwalkan **P1 (setelah go-live)**, padahal Super Admin punya akses ke seluruh data anak dan hanya dilindungi OTP email. | 06 §2, 07 fase 4–6, keputusan #12 | Satu email admin yang diambil alih = seluruh data bocor | ~~Naikkan TOTP + kode cadangan untuk Super Admin ke P0~~ **Dibalik 14 Nov 2026 (keputusan user): Super Admin OTP email saja + kompensasi (lihat §10).** |
| C4 | `Gate::before` → Super Admin allow semua, sementara 06 §3 mewajibkan *least privilege* dan sudo mode. | 05 §4 vs 06 §3 | Super Admin tidak terikat sudo mode | Sudo mode tetap berlaku untuk Super Admin pada aksi sensitif. `Gate::before` jangan melewati pengecekan sudo. |
| C5 | NIK **terenkripsi** tidak bisa dicari/unique. Import Dapodik upsert via NISN, tapi cek duplikat NIK/pencarian ortu belum punya jalur. | 05 §2, §6 | Duplikasi data atau orang tergoda menyimpan NIK plaintext | Tambah kolom **blind index** (`nik_bidx` = HMAC-SHA256 dengan kunci terpisah dari APP_KEY) untuk pencarian persis. |
| C6 | Rate limit & lockout berbasis IP, tetapi lalu lintas lewat Cloudflare → Laravel hanya melihat IP Cloudflare. | 06 §2, §5 | Rate limit salah sasaran: satu penyerang memblokir semua orang, atau sebaliknya | Konfigurasi *trusted proxies* ke range Cloudflare dan pakai `CF-Connecting-IP`. Lockout dihitung **per akun + per IP**, bukan salah satunya. |
| C7 | Cloudflare CDN di depan dan cache query halaman publik. Salah konfigurasi bisa meng-cache halaman panel atau respons yang memuat cookie. | 04 §2, 02 | Data ortu satu terbayang ke ortu lain (cache poisoning/leak) | `/admin/*`, `/ortu/*`, `/livewire/*` wajib `Cache-Control: private, no-store`. Cloudflare: **bypass cache** untuk path itu dan **jangan** pakai "Cache Everything". Respons publik yang di-cache tidak boleh mengandung `Set-Cookie`. |
| C8 | (v0.2) Draf absensi offline dan PWA dihapus dari ruang lingkup. Jika nanti ditambahkan, data anak bisa tertinggal di perangkat bersama. | 04 | Data anak tertinggal di HP/komputer bersama setelah logout | Jika ditambahkan: draf hanya `student_id` + status, dihapus saat logout/sesi habis, dan service worker tidak meng-cache halaman panel. |
| C9 | "Perangkat tepercaya 30 hari" untuk guru. Guru memakai komputer lab/bersama sekolah. | 03 §2, 06 §2 | Orang lain membuka data siswa tanpa OTP | Default **tidak dicentang**; durasi guru 7 hari; tampilkan peringatan "jangan di perangkat bersama". |
| C10 | Keputusan #11: ortu tanpa email aktif / satu email dipakai berdua. OTP via email berarti **siapa pun yang memegang email itu memegang akun**. | 07 #11 | Pengambilalihan akun ortu | Satu email = satu akun. Aktivasi undangan wajib memverifikasi kepemilikan email (OTP) **dan** kode undangan dari sekolah. Ganti email butuh OTP ke email lama + persetujuan operator. |
| C11 | Ortu bisa melihat anak lewat `guardian_student.can_access_portal`, tapi belum ada alur **pencabutan** (perceraian, wali berganti, siswa pindah/lulus). | 05 §2 | Mantan wali tetap bisa melihat data anak | Operator bisa mencabut akses; akses otomatis berakhir saat siswa berstatus `pindah/lulus` setelah masa tenggang. Pencabutan masuk audit log. |
| C12 | Alur ubah data ortu: `payload jsonb {field: …}` menerima field apa saja dari klien. | 05 §2, 03 §2 | Mass-assignment: ortu mengubah `status`, `nisn`, `classroom` | **Allowlist field** yang boleh diajukan (alamat, no HP, pekerjaan ortu, dll.) di Form Request, tolak selain itu. |
| C13 | Hanya dikatakan ekspor dibatasi permission; tidak ada penanganan **formula injection** di Excel. | 06 §4, 05 §5 | Sel berawalan `=`, `+`, `-`, `@` dieksekusi di Excel guru/operator | Saat ekspor, prefiks sel teks yang diawali karakter itu dengan `'`. |
| C14 | Import xlsx Dapodik tidak punya batas/validasi file. | 05 §6 | XXE, zip bomb, file raksasa menghabiskan memori worker | Batas ukuran (mis. 5 MB) dan jumlah baris, validasi MIME + magic bytes, parsing lewat queue dengan batas memori & timeout, pratinjau sebelum commit (sudah ada). |
| C15 | Form kontak menyimpan pesan + IP dan ditampilkan di kotak masuk admin. | 05 §2 | XSS tersimpan ke admin, PII penginput | Render sebagai teks (tanpa HTML), tautan dibuat `rel="noopener noreferrer nofollow"`, retensi pesan (mis. 1 tahun). |
| C16 | Media library: belum jelas mana yang publik dan mana privat. Foto siswa tanpa persetujuan tidak boleh bisa diakses lewat URL publik. | 05 §2, 06 §4 | Foto anak tanpa izin terindeks mesin pencari | `media.visibility` (public/private). Foto siswa default **private**; hanya bisa di-publish bila `photo_consent` aktif. Whitelist upload **tidak** menyertakan SVG (atau SVG disanitasi). |
| C17 | 404 sebagai respons IDOR bagus, tetapi pesan error login/undangan/reset berbeda bisa membocorkan akun. | 05 §4, 06 §2 | Enumerasi akun | Respons dan **waktu respons** seragam untuk `login`, `forgot`, `invitations/{token}`. |
| C18 | Email OTP bergantung pada SMTP dan **kuota harian** (Brevo gratis ±300/hari; undangan awal ±450 wali bisa menghabiskannya); jika SMTP mati atau kuota habis, tidak ada yang bisa login. Pengirim juga tidak boleh gmail sekolah (DMARC gagal → email ditolak/spam, mudah di-spoof). Domain pengirim tanpa SPF/DKIM/DMARC masuk spam dan mudah di-spoof (phishing "OTP palsu"). | 02, 06 | Keterlambatan login; phishing atas nama sekolah | Setel SPF, DKIM, DMARC (`p=quarantine` lalu `reject`) untuk domain pengirim. Pengirim wajib domain `.sch.id` (06 §5). Cadangkan kuota OTP, kirim undangan bertahap dengan batas harian, dan beri alert di ≥ 80% kuota (06 §5, 05 §5). OTP dikirim sinkron (05 §1), bukan lewat queue; kegagalan kirim dicatat dan dipantau (log/Sentry), dan operator tahu cara menghubungi developer bila SMTP bermasalah. |

### 1.2 Hal yang sudah baik (tidak perlu diubah)
Argon2id/bcrypt + cek password bocor; cookie `HttpOnly/Secure/SameSite`; OTP di-hash, sekali pakai, ada batas percobaan; token undangan di-hash; NIK terenkripsi + tersamar; signed URL untuk lampiran KK; HTMLPurifier; re-encode gambar (hapus EXIF); policy per data + 404; audit log; staff dipisah dari users; Dapodik tetap sumber resmi; SPMB opsi A (tanpa data calon siswa).

## 2. Aset & aktor

| Aset | Sensitivitas | Catatan |
|------|--------------|---------|
| NIK, KK, alamat, data ortu & anak | **Sangat tinggi** (data spesifik anak, UU PDP) | Enkripsi + minimisasi |
| Nilai, absensi, catatan | Tinggi | Akses per kelas/anak |
| Akun admin/guru (kredensial, sesi) | Tinggi | Pintu ke semua data |
| Konten publik (berita, profil) | Rendah-menengah | Risiko defacement & reputasi |
| Kotak pesan kontak | Menengah | PII penginput |
| Backup | Sangat tinggi | Berisi seluruh data |

| Aktor ancaman | Motif / kemampuan |
|---------------|-------------------|
| Penyerang internet (bot, scanner) | Brute force, scanning kerentanan, spam, defacement |
| Phisher | Mencuri OTP / password guru dan ortu |
| Ortu jahat/iseng | Mengintip anak orang lain (IDOR), menyelundupkan perubahan data |
| Guru/staf nakal atau ceroboh | Ekspor massal, lihat kelas lain, akun dipinjamkan |
| Mantan pengembang / vendor | Akses server atau repo yang tidak dicabut |
| Pencuri/penyusup perangkat | HP/komputer guru hilang atau dipakai bersama |

## 3. Model ancaman (ringkas, STRIDE)

| Ancaman | Skenario | Kontrol | Status |
|---------|----------|---------|--------|
| **S**poofing | Brute force / credential stuffing login | Rate limit + lockout + OTP + cek password bocor | Ada (06); perbaiki C6 |
| S | Pengambilalihan akun via email ortu | Satu email satu akun, verifikasi OTP saat aktivasi | **Baru (C10)** |
| S | Email OTP palsu (phishing) | SPF/DKIM/DMARC, teks email jelas, tidak memuat link login | **Baru (C18)** |
| **T**ampering | Ortu mengubah field terlarang | Allowlist field + approval | **Baru (C12)** |
| T | Guru mengubah absensi lama | Batas koreksi H+3, audit log | Ada |
| T | Deface berita lewat akun Admin Konten | Draft→terbit (opsional persetujuan Kepsek), audit log, sanitasi HTML | Ada |
| **R**epudiation | "Bukan saya yang ubah nilai" | Audit log tak bisa diedit dari aplikasi (append-only, user DB terpisah) | Perlu ditegaskan |
| **I**nformation disclosure | IDOR anak/kelas lain | Policy + 404 + test IDOR | Ada |
| I | NIK bocor lewat log/audit/payload | Redaksi field sensitif | **Baru (C1, C2)** |
| I | Cache CDN membocorkan respons privat | `no-store` + bypass cache | **Baru (C7)** |
| I | Backup/ekspor tercecer | Enkripsi backup, ekspor terbatas + tercatat, formula-safe | Ada + C13 |
| I | Foto siswa tanpa izin tampil publik | `media.visibility` + `photo_consent` | **Baru (C16)** |
| **D**oS | Banjir form kontak / OTP (biaya email, antrean) | Turnstile, rate limit, kuota OTP/jam | Ada |
| D | Import xlsx berukuran/berstruktur jahat | Batas ukuran, timeout, parsing di queue | **Baru (C14)** |
| **E**levation | Role/permission salah konfigurasi | Seed role minimum, test otorisasi per endpoint, sudo mode | Ada + C4 |
| E | Upload file eksekusi | Whitelist, magic bytes, re-encode, tanpa eksekusi di folder upload | Ada |

## 4. Kontrol tambahan (belum ada di 06)

### 4.1 Hosting & infrastruktur (shared hosting cPanel)
OS, firewall, dan patch server diurus penyedia hosting. Bagian yang menjadi tanggung jawab sekolah/developer:
- Akun cPanel memakai **2FA** dan password kuat, dan hanya dipegang operator + developer. Akses SSH dengan key jika hosting mendukung.
- Document root = folder `public/` Laravel. `.env`, `storage/`, dan `vendor/` di luar web root (lihat 06 §5).
- MySQL tidak dibuka untuk remote access (default cPanel: hanya `localhost`).
- Jika memungkinkan, origin menolak trafik di luar **range IP Cloudflare** (lewat `.htaccess`/fitur hosting) supaya WAF tidak bisa dilewati.
- Pilih hosting yang menyediakan isolasi akun (CloudLinux/CageFS) dan versi PHP yang masih didukung keamanannya.
- User database aplikasi **tanpa** hak `DROP/TRUNCATE` bila cPanel mengizinkan pengaturan hak per user. Migrasi dijalankan dengan user terpisah.
- Pemisahan lingkungan: dev/staging **tidak** memakai data siswa asli (pakai data sintetis/anonim).

### 4.2 Manajemen kunci & rahasia
- `APP_KEY` (enkripsi kolom) dan kunci blind index **dipisah**, disimpan di luar repo, dan dicatat prosedur rotasinya. (Kunci OTP dikelola MFA bawaan Filament, jadi tidak diatur sendiri kecuali implementasi nanti menunjukkan sebaliknya.) Rotasi `APP_KEY` tanpa re-enkripsi akan membuat NIK tidak terbaca → tuliskan skrip re-enkripsi sebelum go-live.
- **`APP_KEY` dan kunci blind index wajib dicadangkan di luar server dan di luar zip backup database/storage** (mis. dipegang kepsek + operator, terpisah dari password backup). Backup yang bisa dipulihkan tanpa kunci ini akan menghasilkan NIK yang tidak bisa didekripsi. Uji restore tiap 3 bulan harus mencakup pemulihan dengan kunci ini, dan `.env` jangan ikut ke zip backup.
- Kunci backup terpisah dari server utama; minimal 2 orang sekolah/pengelola tahu cara memulihkannya (bus factor).
- Rotasi: kredensial SMTP, token Cloudflare, dan DB password setiap pergantian developer/vendor.

### 4.3 Aplikasi
- **CSP** harus kompatibel dengan Livewire/Alpine (Filament butuh `unsafe-eval` untuk Alpine standar; pertimbangkan build Alpine CSP atau CSP lebih ketat khusus halaman publik). `frame-src` hanya untuk embed peta/video yang disetujui; pakai embed yang meminimalkan tracking (mis. `youtube-nocookie.com`).
- Header `Cache-Control: no-store` untuk semua respons autentikasi dan unduhan lampiran.
- Setelah logout/sesi habis: sesi di-invalidate dan token di-regenerate (bawaan Laravel).
- Notifikasi email untuk: login perangkat baru, ganti password, ganti email, pencabutan/penambahan perangkat tepercaya, penguncian akun.
- Halaman "Sesi saya" menampilkan perangkat + IP kasar + waktu terakhir, tombol "keluar dari semua".
- `security.txt` (`/.well-known/security.txt`) dengan kontak pelaporan kerentanan.

### 4.4 Rantai pasok & proses
- Lockfile wajib di-commit, `npm ci`/`composer install --no-dev` di produksi, Dependabot/Renovate, `composer audit` + `npm audit` di CI (gagal bila ada kerentanan *high/critical*).
- Secret scanning di CI (mis. gitleaks) dan pre-commit hook.
- Branch `main` terlindungi, review wajib, 2FA wajib untuk semua kolaborator repo.
- Offboarding developer: cabut akses repo, server, Cloudflare, SMTP, dan Sentry **di hari yang sama**.

## 5. Retensi & hak subjek data (default disetujui 14 Nov 2026)
| Data | Usulan retensi |
|------|----------------|
| Audit log | 2 tahun (sesuai keputusan #13), lalu diarsipkan/dihapus |
| Kotak pesan kontak | 1 tahun |
| `otp_codes`, token undangan kedaluwarsa | Hapus harian oleh scheduler |
| Akun ortu | Nonaktif otomatis ±1 tahun setelah semua anaknya lulus/pindah |
| Data siswa lulus/pindah | Diarsipkan; field sensitif (NIK, KK) dihapus/dianonimkan setelah masa wajib simpan **[tanya pihak sekolah/Disdik]** |
| Lampiran KK | Hapus setelah perubahan data disetujui/ditolak (+ masa tenggang pendek) |
| Formulir pengumpulan email ortu (kertas / Google Form / spreadsheet) | Hapus **segera setelah** email dimasukkan ke sistem dan diverifikasi (maks. 30 hari); lihat §5a |
| Backup | 30 hari (06); pastikan data yang dihapus ikut hilang saat backup kedaluwarsa |

### 5a. Pengumpulan email ortu (C19, sebelum Fase 3)
Dapodik umumnya tidak menyimpan email ortu, padahal aktivasi dan OTP bergantung padanya. Formulir pengumpulannya sendiri memuat data pribadi (nama anak + email ortu), jadi:
- Dikumpulkan lewat **wali kelas** (kertas atau Google Form milik **akun Google sekolah**, bukan akun pribadi guru). Aturan: satu email per wali, tidak ada email bersama.
- **Dilarang** mengirim daftar lewat grup WhatsApp. Spreadsheet hanya dibagikan ke wali kelas terkait dan operator, akses dibatasi per orang (bukan "siapa saja yang punya tautan").
- Email dimasukkan operator ke sistem, lalu **kertas dihancurkan** dan Form/spreadsheet **dihapus** (maks. 30 hari); catat tanggal penghapusan di log operator.
- Email diverifikasi lewat aktivasi (kode undangan + OTP); email yang gagal diaktivasi ditinjau ulang oleh wali kelas, tidak diganti dengan tebakan.
- **Wali tanpa email:** akses portal **ditunda**. Sekolah **tidak** membuatkan email atas nama wali, dan **tidak** memakai email guru/operator sebagai pengganti (itu mengalihkan akses data anak ke orang lain). Info anak tetap lewat jalur biasa (wali kelas).
- Validasi di sistem: format email, tidak duplikat antar wali (S4), dan domain sekali pakai (disposable) ditolak.

Hak subjek data: sediakan prosedur tertulis untuk permintaan akses/koreksi/penghapusan dari ortu (jalur resmi lewat sekolah, SLA internal, dicatat). Verifikasi detail kewajiban terhadap regulasi yang berlaku (UU PDP dan aturan turunannya, termasuk pelindungan anak di sistem elektronik) bersama pihak sekolah/konsultan hukum sebelum go-live; dokumen ini bukan nasihat hukum.

## 6. Skenario uji keamanan (masuk CI / checklist QA)

**Otorisasi (otomatis, Pest):**
- Matriks `role × endpoint × kepemilikan`: ortu A → anak ortu B (404), wali kelas 4A → kelas 4B (404), guru mapel → mapel yang tidak diajar, Admin Konten → `/admin/students` (403), user `suspended` → semua endpoint (401/403).
- ID bertipe berurutan tidak boleh bocor (pakai UUID/ULID untuk resource yang diekspos, atau pastikan policy menutup celah).
- Setiap rute `/admin/*` dan `/ortu/*` harus gagal tanpa autentikasi (test yang mengenumerasi seluruh rute terdaftar). Ortu tidak bisa masuk panel `admin`, staf tanpa role ortu tidak bisa masuk panel `ortu`.
- Aksi Livewire (mis. `release`, `approve`, simpan nilai) dipanggil langsung dengan payload yang dimanipulasi tetap ditolak Policy.

**Auth/OTP:**
- OTP salah 5× → kode hangus; kode lama invalid setelah kirim ulang; OTP kedaluwarsa; replay OTP yang sudah dipakai.
- Respons dan waktu `login`/`forgot` sama untuk email terdaftar vs tidak.
- Session fixation: session ID berubah setelah login dan setelah OTP.
- Reset password mencabut semua sesi dan perangkat tepercaya.

**Input & berkas:**
- XSS: berita, pesan kontak, nama siswa, `alt` media (payload `<script>`, `onerror`, `javascript:`).
- Upload: `.php` berganti nama `.jpg`, polyglot, SVG berskrip, gambar raksasa (pixel flood), nama file `../../`.
- Import xlsx: file besar, banyak sheet, XXE, sel berformula; ekspor: sel `=cmd|...`.
- Change request: field di luar allowlist ditolak (422).

**Data:**
- Cek `grep` pada log/Sentry: tidak ada NIK, OTP, password, atau token.
- Tampilan siswa di panel: NIK selalu tersamar kecuali permission khusus + sudo mode.
- Header cache pada `/admin/*`, `/ortu/*`, `/livewire/*` = `no-store`; respons publik tanpa `Set-Cookie`.
- Pindai: `testssl.sh`/SSL Labs (A), `securityheaders.com` (A), ZAP baseline scan di staging.

## 7. Prosedur insiden (kerangka)
1. **Deteksi & triase** (alert Sentry/uptime, laporan user): tentukan apakah data pribadi terdampak.
2. **Contain**: cabut sesi massal (`php artisan` perintah revoke), rotasi kunci/kredensial yang terdampak, matikan fitur yang bocor, mode pemeliharaan bila perlu.
3. **Investigasi**: periksa audit log, log server, Cloudflare; amankan bukti sebelum menimpa log.
4. **Notifikasi**: jika data pribadi bocor → beri tahu subjek data (ortu) secara tertulis maksimal **3×24 jam** dan lapor ke pihak berwenang sesuai ketentuan; penanggung jawab data sekolah memimpin komunikasi.
5. **Pemulihan & pelajaran**: pulihkan dari backup bersih bila perlu, tulis post-mortem singkat, tambahkan test regresi.

Siapkan lembar kontak darurat (penanggung jawab data, developer, hosting, Cloudflare) **sebelum** go-live.

## 8. Pemetaan ke roadmap

| Fase (07) | Pekerjaan keamanan yang ditambahkan |
|-----------|--------------------------------------|
| 0. Diskusi | ✅ Keputusan S1–S8 diambil 14 Nov 2026; daftarkan domain `.sch.id` untuk email pengirim |
| 1. Fondasi | **Spike dulu:** baca kode MFA Filament v4 (hash OTP, batas percobaan, jumlah digit, titik pasang kustomisasi). Lalu bangun sendiri: MFA wajib per role (TOTP hanya Super Admin, C3), jeda kirim ulang + lockout per akun & IP (06 §2, C6), perangkat tepercaya, sudo mode (C4). Juga: C1, C2, C5, C17, C18; hardening server (§4.1); manajemen kunci (§4.2); CI audit + secret scan (§4.4); test matriks otorisasi dari hari pertama |
| 2. Website publik + CMS | C7, C15, C16; CSP; Turnstile; `security.txt`; header cache |
| 3. Akademik inti | C9, C10, C11, C12, C14; retensi lampiran KK; audit pada ekspor |
| 4. Go-live | Self-assessment ASVS L2 + review sejawat (S7), uji restore termasuk pemulihan dengan `APP_KEY` cadangan, ZAP/SSL scan, lembar kontak insiden, kebijakan privasi disetujui, hapus akun default |
| 5+ | C13 (saat ekspor dibuat), passkey (opsional) |

## 9. Keputusan terbuka (tambahan untuk 07)
> **14 Nov 2026:** semua default di tabel ini (S1–S8) disetujui user. Lihat [09-OPEN-QUESTIONS](09-OPEN-QUESTIONS.md#c-keamanan--privasi).
| # | Pertanyaan | Usulan default |
|---|-----------|----------------|
| S1 | TOTP Super Admin dipindah ke P0 (sebelum go-live)? | ~~Ya~~ **DIBALIK 14 Nov 2026: Tidak. Super Admin memakai OTP email saja** (keputusan user, dikonfirmasi langsung); lihat §10 untuk risiko dan kompensasi |
| S2 | Siapa penanggung jawab data pribadi di sekolah, dan siapa cadangannya? | Kepala sekolah + operator |
| S3 | Durasi perangkat tepercaya untuk guru/ortu | Guru 7 hari, ortu 30 hari, Super Admin tidak ada |
| S4 | Boleh dua ortu berbagi satu email? | Tidak; satu email satu akun, wali kedua pakai email sendiri |
| S5 | Pencabutan akses wali (cerai, wali berganti): siapa yang berwenang? | Operator atas permintaan tertulis kepsek |
| S6 | Retensi NIK/KK siswa lulus/pindah | Tanya Disdik/sekolah; default hapus NIK setelah diarsipkan |
| S7 | Pentest oleh pihak luar sebelum go-live, atau self-assessment ASVS L2? | Self-assessment + review sejawat; pihak luar bila anggaran ada |
| S8 | Lokasi data & backup: hosting di Indonesia; backup di Google Drive (server di luar negeri) dapat diterima? | Hosting Indonesia; backup Drive terenkripsi diterima dengan catatan di kebijakan privasi |

## 10. Super Admin hanya OTP email (keputusan user 14 Nov 2026)

**Keputusan:** Super Admin tidak memakai Google Authenticator atau aplikasi authenticator lain; faktor kedua adalah OTP email, sama seperti guru. Opsi lain yang ditolak user: "boleh aplikasi lain" dan "hapus authenticator di semua panel" (TOTP tetap opsional untuk guru/ortu).

**Risiko yang diterima:** akun Super Admin memegang akses ke seluruh data anak, dan kini hanya dijaga password + akses ke kotak email. Siapa pun yang menguasai email operator (phishing, email pribadi tanpa 2FA, password email dipakai ulang) dan mengetahui password aplikasi bisa masuk. Phishing real-time yang meneruskan OTP email juga lebih mudah daripada terhadap TOTP.

**Kompensasi yang SUDAH dikode dan diuji** (`tests/Feature/Auth/HardeningWave2Test.php`, `HardeningWave1Test.php`):
| Kompensasi | Rincian |
|------------|---------|
| Tidak ada akun tanpa faktor kedua | Berlaku **selama saklar OTP menyala** (lihat §11). `hasEmailAuthentication()` mengikuti satu saklar global, tanpa pengecualian per akun/role/panel; test matriks akun × panel memastikan OTP email aktif di `/admin` dan `/ortu` saat saklar menyala (menutup SEC-01) |
| Pemberitahuan tiap login | Email `SuperAdminLoggedIn` setiap Super Admin berhasil masuk (perangkat, jaringan kasar, penanda perangkat baru) |
| OTP lebih pendek | Berlaku 3 menit untuk Super Admin (akun lain 5 menit) |
| Tanpa "ingat perangkat" | Super Admin selalu ditantang OTP |
| Sudo mode | Aksi sensitif tetap butuh password + OTP email baru (10 menit), juga untuk Super Admin |
| Ganti email diawasi | Email profil terkunci (SEC-06); setiap perubahan email memberi tahu alamat lama dan mencabut perangkat tepercaya |
| Kuota OTP | Email penguncian akun maks 1 per akun per 24 jam (SEC-14), supaya serangan penguncian tidak menghabiskan kuota SMTP |
| Secret TOTP lama | Diabaikan untuk login dan konfirmasi identitas |

**Syarat operasional (di luar kode, wajib sebelum go-live):**
1. Email Super Admin = akun email **sekolah** (bukan pribadi), password unik, dan **verifikasi 2 langkah aktif di penyedia email itu** (Google/hosting). Ini kontrol utama yang menggantikan authenticator.
2. Minimal **dua** akun Super Admin berbeda (cadangan bila satu email terkunci), masing-masing dengan email berbeda.
3. Batasi jumlah Super Admin (idealnya 2); pekerjaan harian memakai akun staf biasa/operator dengan izin terbatas.
4. Periksa notifikasi "Akun Super Admin dipakai masuk": email yang tidak dikenali = insiden (lihat §7).

**Risiko sisa:** phishing yang meneruskan OTP email secara real-time dan pengambilalihan kotak email tetap mungkin. Bila sekolah nanti menginginkan perlindungan lebih kuat, opsi yang tersedia adalah mengaktifkan kembali TOTP khusus Super Admin (perubahan kecil pada `SchoolAppAuthentication` dan satu middleware) atau memakai passkey.

## 11. Saklar OTP login global, default mati (keputusan user 14 Nov 2026)

**Keputusan:** satu saklar untuk OTP email saat login, berlaku untuk **semua** akun di kedua panel termasuk Super Admin, **default mati**. Hanya Super Admin yang bisa mengubah (halaman Sistem > Pengaturan keamanan, wajib konfirmasi identitas) atau pengelola server (`php artisan app:login-otp on|off`). Detail: 07 #11a.

**Risiko yang diterima selama saklar mati:** semua akun, termasuk Super Admin yang memegang seluruh data anak, hanya dijaga **password**. Password yang bocor, ditebak, atau dipakai ulang di situs lain langsung membuka data. Konfirmasi identitas (sudo mode) juga turun menjadi password saja. Kompensasi §10 yang bergantung pada OTP (OTP 3 menit, sudo dengan OTP) tidak berlaku.

**Kontrol yang tetap jalan saat mati:** penguncian akun/IP setelah 10 kegagalan, password minimal 10 karakter + cek password bocor, email pemberitahuan setiap Super Admin masuk, sudo mode (password), batas waktu sesi, audit log, TOTP bagi guru/ortu yang memasangnya sendiri.

**Kompensasi khusus saklar:**

| Kompensasi | Implementasi |
|---|---|
| Tidak bisa terlupa | `app:preflight` mencetak PERINGATAN (dan mencatat log) setiap kali dijalankan di produksi selama OTP mati; beranda Super Admin menampilkan banner merah |
| Perubahan terlacak | Setiap perubahan dicatat audit (`security.login_otp_enabled/disabled`, `via` panel/cli) dan diberitahukan lewat email ke **semua** Super Admin |
| Hanya Super Admin | Halaman dicek lewat role `super_admin` (bukan izin yang bisa diberikan ke role lain); method yang mengubah saklar `protected` (tidak bisa dipanggil dari browser); aksi dibungkus sudo mode |
| Tidak ada akun "turun" sendirian | Tidak ada pengecualian per akun/role/panel (pelajaran SEC-01) |
| Sesi lama tidak terbawa | Menyalakan OTP mencabut semua sesi lain (yang dibuat hanya dengan password); jumlahnya dicatat di audit (SEC-53) |
| Gagal tertutup | Bila pengaturan gagal dibaca (selain tabel belum ada saat deploy pertama), OTP dianggap **menyala** dan error dilaporkan (SEC-52) |
| Pemulihan | Bila OTP dinyalakan tetapi email tidak terkirim: `php artisan app:login-otp off` dari SSH, atau phpMyAdmin (13-DEPLOY §17) |

**Syarat operasional:** OTP **dinyalakan sebelum data siswa asli dimasukkan** (13-DEPLOY §15). Sebelum menyalakan, pastikan email terkirim (uji "Lupa password" ke akun sendiri).
