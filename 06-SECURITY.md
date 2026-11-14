# 06 — Security & Privasi

Sistem ini menyimpan **data pribadi anak** (NIK, tanggal lahir, alamat, data orang tua). Di Indonesia ini diatur oleh **UU No. 27/2022 tentang Pelindungan Data Pribadi (UU PDP)**. Data anak termasuk *data pribadi yang bersifat spesifik* dan wajib mendapat perlindungan lebih.

## 1. Autentikasi
- **Password**: minimal 10 karakter, dicek terhadap daftar password bocor (`Password::uncompromised()`), hash memakai **Argon2id/bcrypt**. Tidak ada aturan "wajib ganti tiap 90 hari".
- **Sesi**: sesi Laravel (driver database) dengan cookie `HttpOnly`, `Secure`, `SameSite=Lax`, plus CSRF token bawaan. Panel `admin` dan `ortu` memakai guard terpisah. Session ID dibuat ulang setelah login/OTP. Idle timeout 30 menit (admin) / 2 jam (ortu); absolute timeout 12 jam.
- **Akun ortu dan guru dibuat lewat undangan**, tidak ada registrasi publik. Token undangan sekali pakai, berlaku 7 hari, dan disimpan dalam bentuk hash.
- **Satu email = satu akun.** Dua wali tidak boleh berbagi email. Aktivasi wajib memakai kode undangan dari sekolah **dan** OTP ke email tersebut. Ganti email butuh OTP ke email lama + persetujuan operator.

## 2. 2FA — OTP via email
Dasarnya **MFA bawaan Filament v4** (email code + app authenticator). Aturan di tabel bawah adalah target. Hasil cek dokumentasi Filament v4 (14 Nov 2026):

| Kebutuhan | Status di Filament v4 |
|-----------|-----------------------|
| TOTP + kode pemulihan | **Bawaan** (`AppAuthentication::make()->recoverable()`) |
| OTP email, masa berlaku | **Bawaan**, default 4 menit, bisa diatur (`codeExpiryMinutes()`) |
| MFA wajib hanya untuk role tertentu | **Tidak ada**; hanya `isRequired` untuk seluruh panel → **bangun sendiri** |
| Jeda kirim ulang, lockout akun, notifikasi | Tidak disebut → **bangun sendiri** |
| Batas percobaan | Ada pembatas, tapi angka/konfigurasinya tidak disebut → **cek kode, atur sendiri bila perlu** |
| OTP disimpan sebagai hash | Tidak disebut untuk provider bawaan → **cek kode sumber; jika tidak di-hash, buat provider kustom** |
| "Ingat perangkat" | Tidak disebut → **bangun sendiri** (`trusted_devices`) |
| Sudo mode (konfirmasi ulang 10 menit) | Tidak ada → **bangun sendiri** (tantangan MFA di luar halaman login tersedia sebagai bahan dasar, tapi tidak otorisasi aksinya) |

Cache driver harus `database` atau `file` (bukan `array`), karena Filament menyimpan state tantangan di cache default.
Bagian "tidak disebut" berarti tidak ada di halaman dokumentasi; **verifikasi di kode saat spike Fase 1** sebelum diputuskan bangun sendiri atau tidak.

> **Hasil spike (14 Nov 2026, Filament v4.16.3):** OTP email **disimpan sebagai hash bcrypt**, 6 digit, sekali pakai, dan terikat ke session, jadi provider bawaan dipakai. **Tidak ada** batas percobaan per kode (hanya 5 percobaan/menit per user) dan kirim ulang bawaan 2/menit, sehingga keduanya tetap dibangun sendiri sesuai tabel di bawah. Detail di 05 §1a.

| Aturan | Nilai usulan |
|--------|--------------|
| Panjang kode | 6 digit, dari CSPRNG (`random_int`) |
| Masa berlaku | 5 menit |
| Penyimpanan | Hash (HMAC-SHA256 dengan app key), bukan plaintext |
| Percobaan | Maks 5 kali per kode; setelah itu kode hangus |
| Kirim ulang | Jeda 60 detik, maks 5 kali per jam per akun |
| Lockout | 10 kegagalan login/OTP berturut-turut → akun dikunci 15 menit + email pemberitahuan |
| Sekali pakai | Kode ditandai `consumed_at` dan semua kode lama dibatalkan saat kode baru dikirim |
| Perangkat tepercaya | Cookie token acak (hash di DB): **guru 7 hari, ortu 30 hari, Super Admin tidak ada**. Tidak dicentang secara default dan bisa dicabut dari halaman "Sesi saya" |
| Pesan error | Isi dan **waktu respons** seragam untuk login, lupa password, dan undangan, supaya tidak membocorkan email mana yang terdaftar |

**Catatan (diubah 14 Nov 2026):** OTP email hanya sekuat keamanan akun email user. Keputusan user: **Super Admin TIDAK memakai authenticator; OTP email saja**, sama seperti guru (membalik keputusan S1 yang tadinya mewajibkan TOTP). Konsekuensinya, **email operator adalah kunci seluruh sistem**: siapa pun yang menguasai email itu dan mengetahui passwordnya menguasai semua data anak. Kompensasi yang wajib ada (sudah dikode, lihat 05 §1a): (1) email pemberitahuan **setiap** Super Admin berhasil masuk; (2) OTP Super Admin berlaku 3 menit; (3) tanpa "ingat perangkat" untuk Super Admin; (4) sudo mode (konfirmasi ulang password + OTP) untuk aksi sensitif tetap berlaku; (5) kuota OTP dilindungi (email penguncian maks 1/hari/akun). **Syarat operasional:** akun email operator/Super Admin harus akun sekolah (bukan pribadi) dengan password unik dan **verifikasi 2 langkah aktif di penyedia email itu sendiri**; minimal 2 akun Super Admin berbeda supaya ada cadangan. TOTP tetap tersedia opsional untuk guru/ortu.

**Saklar OTP login (keputusan user 14 Nov 2026):** OTP email saat login bisa dinyalakan/dimatikan untuk **semua akun sekaligus** (termasuk Super Admin) oleh Super Admin di Sistem > Pengaturan keamanan (dengan konfirmasi identitas), atau dari server dengan `php artisan app:login-otp on|off`. **Default mati.** Selama mati, akun masuk hanya dengan password dan konfirmasi identitas hanya meminta password; `app:preflight` dan beranda Super Admin memberi peringatan, setiap perubahan dicatat audit dan diberitahukan ke semua Super Admin. Saat dinyalakan, semua sesi lain dicabut (harus masuk ulang dengan kode). **Wajib dinyalakan sebelum data siswa asli dimasukkan.** Risiko dan kompensasi: 08 §11.

Reset password juga memakai link/OTP email (berlaku 30 menit) dan mencabut semua sesi lain setelah berhasil.

## 3. Otorisasi
- RBAC (spatie/laravel-permission) ditambah **Policy per data** (lihat 05-SPEC-BE §4).
- Prinsip *least privilege*: role bawaan hanya diberi permission minimum.
- Aksi sensitif (ubah role, hapus siswa, ekspor data siswa) membutuhkan **konfirmasi ulang password/OTP** (sudo mode, berlaku 10 menit; hanya password bila saklar OTP login mati dan user tidak memakai TOTP).
- Setiap endpoint diuji dengan test otorisasi, termasuk skenario ortu A mencoba membuka anak ortu B (IDOR).

## 4. Perlindungan data
| Data | Perlakuan |
|------|-----------|
| NIK siswa/ortu, No. KK | Enkripsi kolom (Laravel `encrypted` cast), ditampilkan tersamar `3273********0001` |
| Foto/lampiran KK | Disimpan di `storage/app/private` (**di luar** `public_html`) dan diakses lewat rute ber-otorisasi / signed URL (kedaluwarsa 5 menit) |
| Profil guru publik | Hanya nama, jabatan, mapel, dan foto (dengan persetujuan); tanpa NIP/NUPTK/HP pribadi |
| Foto siswa di website | Hanya jika ada **persetujuan tertulis ortu** (disimpan sebagai flag `photo_consent` + dokumen) |
| Log | Tidak mencatat password, OTP, maupun NIK |
| Backup | Zip terenkripsi (spatie/laravel-backup) ke Google Drive akun sekolah, retensi 30 hari, dan uji restore tiap 3 bulan. Password backup disimpan terpisah oleh kepsek + operator |
| Ekspor Excel | Hanya untuk permission tertentu dan tercatat di audit log. Sel teks yang diawali `=`, `+`, `-`, `@` diberi awalan `'` (mencegah formula injection) |
| Pesan form kontak | Dirender sebagai teks biasa (tanpa HTML), retensi 1 tahun |

Kewajiban UU PDP yang perlu disiapkan bersama pihak sekolah:
- Kebijakan privasi di website dan dasar pemrosesan (kewajiban hukum + persetujuan ortu).
- Hak subjek data: ortu bisa melihat dan mengajukan koreksi (fitur ubah data sudah mendukung ini).
- Prosedur insiden: notifikasi tertulis maksimal **3×24 jam** ke subjek data jika terjadi kebocoran.
- Penanggung jawab data: **Kepala Sekolah**, dengan cadangan **Operator Sekolah**.
- Backup terenkripsi disimpan di Google Drive (server di luar negeri); hal ini disebutkan di kebijakan privasi.

## 5. Keamanan aplikasi web
- HTTPS saja dengan HSTS, plus header CSP, `X-Frame-Options: DENY`, `Referrer-Policy`, dan `Permissions-Policy`.
- Konten HTML dari editor disanitasi di server (HTMLPurifier) untuk mencegah XSS lewat berita.
- Upload: whitelist MIME dan ekstensi, cek magic bytes, gambar di-re-encode (menghapus EXIF/GPS), batas ukuran, dan nama file acak. Tidak ada eksekusi file di folder upload.
- Laravel *trusted proxies* diset ke range IP Cloudflare supaya IP asli pengunjung terbaca. Lockout dihitung **per akun dan per IP**.
- Rate limit untuk login, OTP, form kontak, dan endpoint publik. Form kontak diberi **Cloudflare Turnstile**.
- Query memakai ORM/parameter binding, dan mass-assignment dikontrol lewat Form Request.
- Dependensi diperiksa dengan `composer audit`, `npm audit`, dan Dependabot/Renovate.
- Secret disimpan di `.env` server (tidak di repo dan di luar `public_html`), dan `APP_DEBUG=false` di produksi.
- Shared hosting: document root diarahkan ke folder `public/` Laravel (bukan root proyek), sehingga `.env`, `storage/`, dan `vendor/` tidak bisa diakses dari web. Akun cPanel memakai 2FA dan password kuat.
- Cloudflare WAF + bot fight mode.
- **Email sistem (OTP, undangan, reset, notifikasi) WAJIB dikirim dari domain `.sch.id`** (alamat `From` dan domain yang diautentikasi di Brevo, dengan SPF/DKIM/DMARC). **Dilarang** memakai alamat gmail sekolah (`…@gmail.com`) sebagai pengirim: DMARC gmail tidak akan lolos lewat SMTP pihak ketiga, email ditolak atau masuk spam, dan itu membuka peluang spoofing. Alamat gmail hanya dipakai sebagai **kontak publik** di website (`school_profile`) dan sebagai `Reply-To` bila perlu.
- **Kuota email adalah risiko ketersediaan login.** Paket gratis Brevo 300 email/hari untuk seluruh akun, bukan per domain (dikonfirmasi di halaman resmi Brevo, 14 Nov 2026; ±9.000/bulan). Brevo bisa meninjau akun baru sebelum pengiriman pertama, jadi daftar dan verifikasi domain **jauh sebelum** go-live. Branding Brevo pada email paket gratis belum terverifikasi: cek di dashboard. Melebihi 300/hari butuh paket berbayar (± US$9/bulan untuk 5.000 email, tarif dicek ulang). Aturan: (a) kuota OTP **dicadangkan** (mis. 100/hari) dan tidak boleh dipakai undangan; (b) undangan massal dikirim **bertahap per kelas** lewat queue dengan batas harian (usulan 200/hari; ±450 wali butuh sekitar 3 hari); (c) alert ke operator dan developer saat pemakaian ≥ 80% kuota harian; (d) OTP tetap dikirim sinkron dan tidak ikut antrean undangan; (e) email notifikasi non-kritis (mis. login perangkat baru) diturunkan prioritasnya atau digabung bila kuota menipis.

## 6. Audit & monitoring
- Audit log mencatat login berhasil/gagal, perubahan role/permission, CRUD data siswa/nilai/absensi, persetujuan perubahan data, dan ekspor.
- Email notifikasi ke user saat ada login dari perangkat baru.
- Error tracking (Sentry, free tier) dengan PII scrubbing.

## 7. Checklist sebelum go-live
- [ ] Self-assessment OWASP ASVS L2 + review sejawat, minimal untuk auth, IDOR, dan upload (pentest pihak luar bila ada anggaran)
- [ ] SPF, DKIM, DMARC aktif untuk domain `.sch.id` pengirim email; semua email sistem memakai `From` `.sch.id`, bukan gmail
- [ ] Kuota Brevo dicek ulang; pengiriman undangan bertahap dan alert kuota 80% sudah diuji
- [ ] Uji restore backup, termasuk dengan `APP_KEY` + kunci blind index dari cadangan terpisah (lihat 08 §4.2)
- [ ] Kebijakan privasi disetujui kepala sekolah
- [ ] Semua akun default dihapus dan Super Admin memakai email sekolah, bukan email pribadi developer
