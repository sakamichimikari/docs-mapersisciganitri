# 11 — Progress Log

> Catatan progres proyek, supaya pekerjaan bisa dilanjutkan dari **device lain** atau oleh **kontributor lain** tanpa konteks percakapan sebelumnya.
> Perubahan kode yang lebih rinci dicatat di [14-CHANGELOG.md](14-CHANGELOG.md). Cara menjalankan: [12-HOW-TO-RUN.md](12-HOW-TO-RUN.md). Deploy produksi: [13-DEPLOY.md](13-DEPLOY.md).

## Status saat ini

| Item | Status |
|------|--------|
| Fase aktif | Fase 5 selesai untuk lokal. Tersisa Fase 4 (go-live) yang menunggu hosting/domain, ikuti [13-DEPLOY](13-DEPLOY.md) |
| Terakhir diperbarui | 14 Nov 2026 |
| Blocker | Tidak ada untuk development lokal. Data 🔴 dari sekolah baru dibutuhkan untuk Fase 2 & deploy ([10-DATA-REQUEST-SEKOLAH](10-DATA-REQUEST-SEKOLAH.md)) |
| Langkah berikutnya | Tutup temuan audit (Gelombang 2–3, [laporan](security-reports/REPORT-2026-11-14.md)), backup off-site Google Drive, reset password, lalu go-live ([13-DEPLOY](13-DEPLOY.md)) |

### Progres per fase ([07-ROADMAP](07-ROADMAP.md))
| Fase | Status |
|------|--------|
| 0. Diskusi & desain | 🟡 Dokumen selesai. Menunggu data sekolah, mockup, daftar domain & Brevo |
| 1. Fondasi | ✅ Selesai untuk lokal (langkah 3–7). Hanya **deploy** (langkah 8) yang ditunda |
| 2. Website publik + CMS | ✅ Selesai untuk lokal (14 Nov 2026). Menunggu data asli sekolah (logo, warna, foto, kepsek) |
| 3. Akademik inti | ✅ Selesai untuk lokal (14 Nov 2026), 143 test lulus |
| 4. Go-live v1 | 🟡 Kode siap produksi (header keamanan, proxy Cloudflare, skrip deploy). Panduan langkah demi langkah: [13-DEPLOY](13-DEPLOY.md). Eksekusi menunggu hosting/domain |
| 5. v1.1 | ✅ Selesai untuk lokal (14 Nov 2026), 165 test lulus |

## Langkah berikutnya (urut)
1. [ ] ⏸ *Ditunda (keputusan user 14 Nov 2026: fokus lokal dulu).* Kirim `10-DATA-REQUEST-SEKOLAH.md` ke kepala sekolah/operator.
2. [ ] ⏸ *Ditunda.* Daftar domain `.sch.id` (PANDI) + akun Brevo, lalu verifikasi domain pengirim (SPF/DKIM/DMARC).
3. [x] **Spike MFA Filament v4** + MFA dasar di kedua panel (14 Nov 2026). Hasil: provider bawaan dipakai; lihat log dan 05 §1a.
4. [x] `User` implement `FilamentUser::canAccessPanel()` (admin vs ortu) (14 Nov 2026).
5. [x] RBAC: spatie/laravel-permission + Filament Shield, seed role bawaan (01 §2) (14 Nov 2026).
6. [x] Lapisan auth kustom (05 §1a) (selesai 14 Nov 2026):
   - [x] 6a. OTP email wajib (tidak bisa dimatikan) + TOTP wajib Super Admin (14 Nov 2026)
   - [x] 6b. Batas 5 percobaan per kode, jeda kirim ulang 60 dtk / 5 per jam, kunci akun & IP setelah 10 gagal (14 Nov 2026)
   - [x] 6c. Ingat perangkat (guru 7 hari, ortu 30 hari, Super Admin tidak) + halaman "Perangkat & sesi" (14 Nov 2026)
   - [x] 6d. Sudo mode (konfirmasi ulang 10 menit untuk aksi sensitif) (14 Nov 2026)
7. [x] Audit log + backup terenkripsi lokal (14 Nov 2026). Disk Google Drive menyusul saat deploy.
8. [ ] ⏸ *Ditunda (fokus lokal).* Deploy perdana ke shared hosting. Ikuti [13-DEPLOY](13-DEPLOY.md).

### Fase 2: Website publik + CMS
- [x] 2a. Model & migrasi konten + resource CMS di panel admin + izin per role
- [x] 2b. Website publik (Blade + Tailwind): beranda, profil, guru, berita, agenda, pengumuman, SPMB, kontak, kebijakan privasi
- [x] 2c. SEO (meta/OG, sitemap, robots), data contoh, test (96 test lulus)
- [ ] Galeri, prestasi, ekskul, unduhan dokumen (P1 → Fase 5)

### Fase 3: Akademik inti (dikerjakan 14 Nov 2026)
- [x] 3a. Data induk (tahun ajaran, semester, mapel, kelas, penugasan mengajar), siswa & wali (NIK terenkripsi + blind index, ULID), pembatasan data per guru/ortu
- [x] 3b. Import Excel Dapodik (pratinjau → konfirmasi)
- [x] 3c. Absensi harian + rekap
- [x] 3d. Input nilai + rilis ke ortu
- [x] 3e. Portal ortu: undangan, aktivasi, lihat anak/absensi/nilai
- [x] 3f. Pengajuan perubahan data ortu → verifikasi wali kelas → persetujuan operator
- [x] Tampilan HP rasa aplikasi (tab bar, SPA, PWA tanpa cache, beranda ubin) — arahan user 14 Nov 2026

### Fase 5: v1.1 (dikerjakan 14 Nov 2026)
- [x] 5a. Rekap & ekspor Excel absensi (per bulan) dan nilai (per semester, halaman baru Rekap nilai); konfirmasi identitas + audit; aman dari formula injection
- [x] 5b. Wizard kenaikan kelas & kelulusan + pencabutan otomatis akses ortu alumni (365 hari)
- [x] 5c. Galeri, prestasi, ekstrakurikuler, unduhan dokumen (publik + CMS)

## Perlu review user
Keputusan yang diambil sendiri selama pengerjaan otonom (14 Nov 2026). Mohon dicek; semuanya mudah diubah.
- **Warna sementara**: merah `#B3261E` + biru tua `#1F2A44` (mengikuti merah-putih seragam SD). Ganti dengan warna resmi sekolah bila ada (cukup ubah token di `resources/css/app.css` dan `Color::hex()` di panel provider).
- **Font**: Lexend (dirancang untuk kemudahan membaca), dibundel lokal. Bisa diganti.
- **Logo sementara**: lencana merah bertuliskan "110" sampai logo asli diunggah di Profil sekolah.
- **Gaya website**: versi awal memakai motif "kertas buku tulis"; sudah diganti ke gaya **formal** atas arahan user (03 §3a).
- **Kategori berita**: Kegiatan, Prestasi, Akademik, Pengumuman, SPMB (keputusan #14).
- **Konten contoh** bertanda "(Contoh)" hanya ada di lokal. Kebijakan privasi berupa **draf** yang perlu disetujui kepala sekolah (06 §4).
- **Alamat portal SPMB resmi belum diketahui**: konten contoh memakai alamat palsu `example.org`. Isi dari pengumuman Disdik Kota Bandung.
- **Koordinat peta** (-6.8908, 107.5619) berasal dari satu sumber agregator; cek di Google Maps.
- **Tag berita** tidak dibuat (cukup kategori) untuk menyederhanakan CMS.
- **Gambar**: diperkecil di browser saat unggah (maks lebar 1600–2000 px); konversi WebP otomatis di server belum dibuat.
- **Operator = Super Admin**: dokumen menyebut "operator" yang menyetujui perubahan data & mengelola data akademik; tidak dibuat role terpisah, memakai Super Admin (bisa ditambah role "operator" nanti lewat menu Role).
- **Guru wali kelas & guru mapel hanya bisa MELIHAT data siswa** (tidak mengubah); perubahan data lewat operator atau pengajuan ortu.
- **Format ekspor Dapodik belum diverifikasi** dengan file asli: importer mengenali kolom dari judulnya; bila tidak cocok, pakai templat dari halaman Impor. Mohon coba dengan file ekspor Dapodik asli.
- **Undangan ortu**: kode 8 karakter dicetak dan dibagikan wali kelas + tautan email; batas 200 email/hari. Wali tanpa email belum bisa diundang.
- **Ikon aplikasi (PWA)** sementara: lingkaran merah "110"; ganti dengan logo sekolah (`public/icons/`).
- **Tampilan HP panel admin belum terverifikasi visual di browser** (screenshot Chrome gagal karena tab tidak aktif). Mohon cek di HP: Chrome → "Tambahkan ke layar utama".
- **Tampilan HP**: dicek lewat screenshot Chrome headless; pengecekan di Chrome asli pada ukuran HP belum bisa (jendela tidak bisa diperkecil oleh ekstensi). Mohon dicek manual di HP.
- **Rekap nilai** = rata-rata semua penilaian semester itu, skala 0–100, **termasuk yang belum dirilis** ke ortu (untuk guru/kepsek). Guru mapel hanya melihat mapelnya.
- **Ekspor Excel rekap** wajib konfirmasi identitas (password + kode) seperti ekspor data siswa lain, karena berisi nama & NISN.
- **Kenaikan kelas** hanya Super Admin (izin `Promote:Student`). Rombel tahun baru disalin dengan nama sama (4A → 5A), wali kelas & guru pengajar **tidak** disalin (diatur ulang tiap tahun). Status lulus tidak bisa dibatalkan dari wizard.
- **Akses ortu alumni** dicabut otomatis 365 hari setelah anak lulus/pindah (05 §5: ±1 tahun); bila tidak ada anak aktif lagi, role ortu dicabut sehingga akun tidak bisa masuk portal.
- **Menu website**: Prestasi, Ekstrakurikuler, dan Galeri digabung di menu **Kesiswaan** (dropdown) agar menu utama tidak penuh; **Unduhan** ada di footer.
- **Nama siswa di Prestasi** boleh ditulis hanya bila orang tua setuju (ada pengingat di form). Galeri juga mengingatkan izin foto anak.
- **Dokumen unduhan** hanya PDF/Word/Excel/PowerPoint (format baru, tanpa makro), maks. 10 MB.

## Log

Format entri: tanggal · siapa/device · apa yang dikerjakan · keputusan · catatan. Entri terbaru di atas.

### 9 Des 2026 · sakamichimikari + Claude Code: perbaikan tab Guru pengajar
- Tab Guru pengajar (Ubah Kelas) error karena closure `fn ($q)`; diperbaiki jadi `fn ($query)`. Catatan: pilihan guru di Kelas berasal dari **akun pengguna** berperan guru, bukan dari daftar Guru dan Staf (website).

### 8 Des 2026 · sakamichimikari + Claude Code: ganti identitas ke MA Persis Ciganitri, info ijazah
- Folder, repo, tautan, domain contoh, akun demo (`@mapersis.test`), dan nama teknis `sdn110` diganti ke MA Persis Ciganitri. Repo pindah ke akun `sakamichimikari` (`app-mapersisciganitri`, `docs-mapersisciganitri`, privat).
- Beranda: baris "Program: Asrama & Non-Asrama" di kotak Visi dihapus (keputusan user). Diganti baris **Ijazah: Kemenag & Kepesantrenan (PP Persis)** yang selalu tampil, juga setelah jumlah siswa/guru/rombel diisi.
- Beranda: bagian Program Pendidikan + Ekstrakurikuler dipindahkan dari web SPMB (di SPMB dihapus beserta tautan menunya).
- Foto unggahan tidak tampil karena `public/storage` berupa folder kosong, bukan link; diperbaiki dengan `php artisan storage:link` (lokal).
- Belum: tabel profil sekolah di `00-INDEX.md` dan A2 `10-DATA-REQUEST-SEKOLAH.md` masih data SDN 110; menunggu data resmi MA Persis Ciganitri.

### 14 Nov 2026 (25) · mughny18 + Claude Code: saklar OTP login (default mati)
- **Keputusan user:** satu saklar global OTP email saat login, berlaku untuk semua akun termasuk Super Admin, default mati, hanya Super Admin yang bisa mengubah; peringatan di preflight + beranda (07 #11a, risiko 08 §11).
- Kode: `App\Auth\LoginOtp` + tabel `settings`, halaman Sistem → Pengaturan keamanan (sudo), `php artisan app:login-otp`, notifikasi `LoginOtpChanged`, konfirmasi identitas password-saja saat mati, `ProductionPreflight::warnings()`, banner beranda. Test `LoginOtpToggleTest` (20 test); test lama berjalan dengan OTP menyala.
- **Security gate PENUH** (review independen subagen): 0 CRITICAL/HIGH; 2 MEDIUM + 4 LOW diperbaiki (gagal tertutup, cabut sesi saat dinyalakan, aksi berarah tetap, test, label audit). Laporan [REPORT-2026-11-14-saklar-otp](security-reports/REPORT-2026-11-14-saklar-otp.md). Belum dicek: uji browser, pemindai trivy/semgrep/gitleaks.
- Dokumen: 05, 06, 07, 08 §11, 13-DEPLOY (§14 uji nyalakan OTP, §15 wajib menyala sebelum data asli, §17 pemulihan via phpMyAdmin), 15-PANDUAN-OPERATOR.html (bagian baru "Menyalakan atau mematikan kode verifikasi"), security-gate FITUR-BARU/RUNBOOK.
- **Lokal:** jalankan `php artisan migrate` setelah pull (tabel `settings`).

### 14 Nov 2026 (24) · mughny18 + Claude Code: rekomendasi hosting
- Rekomendasi (belum dibeli): **DomaiNesia Nimbus Go, server Jakarta**, ± Rp32.000/bulan (siklus 24 bulan ± Rp768 rb di muka), total ± Rp400–450 rb/tahun dengan domain. Garansi uang kembali 30 hari dipakai sebagai masa uji coba (data fiktif, `APP_ENV=production`). Wajib tanya CS dulu: PHP 8.3, Composer via SSH, cron tiap 1 menit. Rincian + penyedia yang dicoret (Rumahweb: cron min. 1 jam; Hostinger: hPanel + 48 bulan; crazyhost: cron 15 menit; Netlify/Vercel: tanpa PHP) di 02-STACK §2a; 13-DEPLOY §2 merujuk ke sana.

### 14 Nov 2026 (23) · mughny18 + Claude Code: aturan menambah fitur baru
- Dokumen baru [16-ATURAN-FITUR-BARU](16-ATURAN-FITUR-BARU.md): alur usul → rancang → kerjakan → uji → security gate → dokumentasi → commit & push, batasan proyek, tabel pola kode yang wajib dipakai ulang, test minimal, dokumen yang harus diperbarui, format commit (tanpa Co-Authored-By, baris `Security gate:`), definisi selesai, template usulan fitur. Bagian keamanan merujuk ke `security-gate/FITUR-BARU.md`.
- Catatan hosting uji: Netlify/Vercel tidak bisa (tanpa PHP/MySQL/cron). Kandidat server uji sebelum hosting berbayar: Helipod (saldo gratis), GoogieHost, Traxio (30 hari), Laravel Cloud (kredit $5), Oracle Cloud Free (VPS). Belum dipilih; hanya data demo di server uji.

### 14 Nov 2026 (22) · mughny18 + Claude Code (session security): perbaikan temuan uji browser
- App `159231c` (293 test lulus): CSP `worker-src blob:` + `img-src` tanpa `https:`, avatar inisial lokal, EXIF lampiran KK dibuang, section 2FA kosong disembunyikan, tombol hapus kelas dimatikan bila pasti ditolak. Rincian: 14-CHANGELOG (Keamanan, tindak lanjut uji browser) dan laporan §9.
- **Uji ulang `CSP_MODE=enforce` di browser (lokal, app `159231c`): BERSIH.** 0 pelanggaran di halaman publik, panel admin, dan portal ortu; unggah FilePond asli (galeri 3 foto, lampiran editor berita, lampiran pengajuan ortu), penampil foto, carousel, menu HP, dropdown, Livewire update, dan avatar lokal semuanya berfungsi; EXIF/GPS hilang di semua unggahan. Tidak bisa diuji lokal: Turnstile (key kosong) dan hosting nyata.
- **Keputusan user (14 Nov 2026): default tetap `report-only`** sampai pernah dicoba di hosting. Saat deploy percobaan: set `CSP_MODE=enforce`, kirim form kontak di domain asli (Turnstile harus tampil dan jalan), dan buka panel + unggah foto; bila ada yang terblokir, kembalikan ke `report-only` dan laporkan direktif + sumbernya. Setelah terbukti, ubah default di `.env.example`/`config/security.php` ke enforce. Risiko diterima: `script-src` masih `'unsafe-inline' 'unsafe-eval'`.

### 14 Nov 2026 (21) · mughny18 + Claude Code: uji browser keamanan (Claude in Chrome, lokal)
- Checklist A–J dari session security dijalankan di 127.0.0.1 dengan akun demo. **Lulus:** halaman publik tanpa cookie, login OTP (Super Admin hanya email + notifikasi login), "Ingat saya" tidak bisa dipaksa, pesan login & lupa password identik untuk email terdaftar/tidak, reset password sekali pakai, hak akses guru/ortu (404 di luar kelas/anak), alur pengajuan 3 orang berbeda, unduh lampiran minta konfirmasi identitas, foto galeri dikecilkan + EXIF/GPS hilang, hapus kelas berabsensi ditolak, 0 error JS.
- **Temuan dikirim ke session security:** CSP tanpa `worker-src blob:` (bila `CSP_MODE=enforce`, unggah foto rusak; jangan enforce dulu), lampiran pengajuan ortu masih menyimpan EXIF/GPS, avatar panel dimuat dari ui-avatars.com (nama terkirim ke pihak ketiga), section 2FA kosong di profil Super Admin.
- **Diperbaiki di sini (app ef91657):** pesan validasi, reset password, dan email reset sekarang berbahasa Indonesia; teks "Perangkat & sesi" (escape ganda + penjelasan Super Admin).
- Catatan lingkungan: jendela Chrome otomasi berjalan sekitar 1 fps sehingga klik/unggah FilePond tertahan; sebagian langkah dijalankan lewat Livewire di sesi browser yang sama, hasil dicek ke DB/log. Belum diuji di browser: kunci per akun, OTP salah 5x, keluar dari perangkat lain, wali kelas yang juga ortu (tercakup test otomatis).

### 14 Nov 2026 (20) · mughny18 + Claude Code: panduan operator jadi HTML
- Permintaan user: panduan untuk operator tidak dalam bentuk .md, tetapi HTML yang ramah untuk orang tua/awam teknologi. `15-PANDUAN-OPERATOR.md` diganti [15-PANDUAN-OPERATOR.html](15-PANDUAN-OPERATOR.html): satu file mandiri (bisa dibuka tanpa internet), pintu masuk "Saya ingin…" per peran, langkah bernomor besar, jalur menu tampil seperti tombol, kotak penting/larangan, tanya-jawab masalah yang bisa dibuka-tutup, arti istilah, kotak kontak untuk diisi setelah dicetak, tombol perbesar huruf (A/A+/A++), pencarian, tombol cetak.
- Dicek di Chrome (desktop + bingkai 390 px): tanpa geser samping; pencarian dan ukuran huruf berfungsi (bug: jawaban yang tidak cocok ikut terbuka saat mengetik, sudah diperbaiki).
- Isi dikoreksi terhadap kode: password minimal **10** karakter (sebelumnya tertulis 12), keluar otomatis setelah 30 menit tidak dipakai / 12 jam, pemisahan pemohon-pemeriksa-penyetuju sudah aktif.
- Perubahan isi panduan berikutnya dilakukan langsung di file HTML.

### 14 Nov 2026 (19) · mughny18 + Claude Code: sinkron setelah Gelombang 3
- Tarik app `72a679f` (Gelombang 3 session security): 288 test lulus di tree utama.
- `scripts/deploy.sh`: `app:preflight` dijalankan sebelum situs dimatikan dan sebelum dibuka kembali. 13-DEPLOY §7/§10/§17 (`LOG_STACK=daily`, langkah preflight, troubleshooting) dan 05 §5 (penghapusan file siswa, penyapu lampiran yatim, backup Google Drive) disesuaikan.
- **Diterima/ditunda oleh session security (perlu diketahui user):** SEC-34 (NIK duplikat belum dicegah unik), SEC-35 (masa berlaku URL foto siswa privat), SEC-38 (email notifikasi backup kosong; kini ditangkap preflight), SEC-46 (deteksi perangkat baru hanya dari browser), SEC-50 (URL media sosial/SPMB menerima skema selain https). Rincian: [laporan](security-reports/REPORT-2026-11-14.md) §9.


### 14 Nov 2026 (18) · mughny18 + Claude Code (session security): Gelombang 3
**Dikerjakan** (app `72a679f` di `main`; 288 test lulus): SEC-11, 12, 13, 16, 23, 27, 28, 30, 31, 32, 33, 40, 45. Rincian: 14-CHANGELOG bagian Keamanan Gelombang 3; status per temuan: laporan §9.
**Catatan untuk session/kontributor lain**
- Tambahkan `php artisan app:preflight` ke `scripts/deploy.sh` (setelah `.env` terisi) dan ke daftar periksa 13-DEPLOY: perintah itu gagal bila konfigurasi produksi tidak aman. Dijadwalkan juga harian (log critical bila gagal).
- Semua unggahan gambar kini lewat `ImageSanitizer` (lihat `App\Filament\Support\Fields`). Field upload baru: pakai `Fields::image()`; unggahan non-gambar (dokumen PDF/Office) tidak terpengaruh.
- Penghapusan siswa kini menghapus foto + lampiran KK-nya; jangan menambah jalur hapus siswa yang melewati event model (mis. `DB::table('students')->delete()`).
**Belum**: SEC-34 (cek duplikat NIK), SEC-35 (URL foto privat ±1 jam), SEC-38, 46, 50; uji di browser (CSP report-only → enforce, login OTP semua peran, email reset); review sejawat ASVS L2.

### 14 Nov 2026 (17) · mughny18 + Claude Code: sinkron setelah Gelombang 2
- Tarik app `2780958` (Gelombang 2a–2c session security): 266 test lulus di tree utama.
- Dokumen disesuaikan: panduan operator (lupa password, OTP Super Admin 3 menit, email terkunci, §10 kosong), 13-DEPLOY (`CSP_MODE`, uji lupa password & CSP), 04 (halaman lupa password), `app/CLAUDE.md` (Super Admin OTP email, `visibleToStaff/visibleToGuardian`, `strictAuthorization`, CSP).
- Aksi "Atur password baru" di menu Pengguna dipertahankan sebagai cadangan operator (disepakati session security).


### 14 Nov 2026 (16) · mughny18 + Claude Code (session security): Gelombang 2 + Super Admin OTP email
**Dikerjakan** (kode di `main` repo app: `2a22422`, `ad67a3a`, `2780958`; 266 test lulus): SEC-06, 10, 14, 17, 18, 19, 20, 42/43, 44, 48, reset password, dan perubahan login Super Admin sesuai keputusan user (rincian per SEC-ID di 14-CHANGELOG bagian Keamanan Gelombang 2).
**Catatan untuk session/kontributor lain**
- Kerja session security memakai git worktree terpisah `F:\Projects\website\app-sec` (branch `sec/wave2`) supaya tidak bentrok dengan tree utama; dorongan ke `main` lewat `git push origin sec/wave2:main` setelah rebase dan suite hijau.
- `Student::visibleTo()` sudah **dihapus**: pakai `visibleToStaff()` / `visibleToGuardian()`.
- `SudoMode::guard($action, $afterConfirmed)`: pemeriksaan tambahan (mis. "tolak hapus bila ada data") lewat closure kedua, bukan `->before()` (akan tertimpa).
- Model baru yang tampil sebagai Filament resource WAJIB punya policy lengkap (mode strict): extend `ContentPolicy` atau tulis semua kemampuan.
- CSP masih **report-only**: sebelum go-live uji di browser (konsol bebas pelanggaran) lalu `CSP_MODE=enforce`.
- Syarat operasional baru: email Super Admin = akun sekolah dengan 2FA aktif di penyedia email, minimal 2 akun Super Admin (08 §10).
**Berikutnya**: sisa temuan Gelombang 3 (lihat laporan §9), uji runtime di browser, review sejawat ASVS L2.

### 14 Nov 2026 (15) · mughny18 + Claude Code: keputusan login Super Admin
- **Keputusan user:** Super Admin masuk dengan **OTP email saja**, tanpa aplikasi authenticator (pilihan "boleh aplikasi lain" dan "hapus authenticator untuk semua" ditolak).
- Risiko: siapa pun yang menguasai email operator menguasai seluruh sistem. Kompensasi yang diusulkan: email pemberitahuan tiap login Super Admin, tanpa "ingat perangkat", sudo mode tetap, email Super Admin wajib milik sekolah dengan 2FA aktif (13-DEPLOY §10, panduan §1).
- Kode: dikerjakan session security (wilayah auth). Dokumen 04/13/15 sudah disesuaikan; 05/06/08 oleh session security. `app/CLAUDE.md` diperbarui setelah kode masuk.


### 14 Nov 2026 (14) · mughny18 (Windows, XAMPP) + Claude Code: backup Google Drive + nonaktifkan akun
**Dikerjakan**
- Backup off-site ke Google Drive sekolah (app `5c3d68f`): uploader ringan tanpa paket Google besar, izin hanya `drive.file`, halaman Status backup, email peringatan. Langkah pemasangan di [13-DEPLOY](13-DEPLOY.md) §11.
- Menu Pengguna: Nonaktifkan / Aktifkan lagi (app `14ceabe`), memakai `User::suspend()` dari Gelombang 2a session security (`2a22422`).
- Suite 234 lulus.

**Keputusan diambil sendiri (perlu review user)**
- Tidak memakai paket `masbug/flysystem-google-drive-ext` karena membawa `google/apiclient` (puluhan ribu file) yang berat untuk shared hosting; diganti klien REST kecil yang diuji dengan Google dipalsukan. **Belum diuji dengan akun Google sungguhan**; uji saat deploy (13-DEPLOY §11 B).
- Status backup hanya tampilan; tombol "jalankan backup sekarang" sengaja tidak dibuat karena bisa melewati batas waktu PHP di shared hosting.


### 14 Nov 2026 (13) · mughny18 (Windows, XAMPP) + Claude Code: temuan audit di kode sendiri + menu Pengguna
**Dikerjakan**
- Keputusan user untuk Gelombang 2 ("gas" / "Ya, semuanya"): RevokePortal hanya Super Admin; SEC-06 ganti email lewat operator + OTP ke email lama; SEC-18 pisah scope staf/ortu; SEC-19, SEC-42, SEC-48 setuju; SEC-10 CSP bertahap. Dikerjakan session security di worktree `app-sec` (branch `sec/wave2`).
- Pembagian kerja: session ini memperbaiki temuan di kode Fase 4–5 (SEC-21, 22, 24, 29, 36, 47, 49, 51), membuat menu Pengguna, dan backup off-site. Session security: Gelombang 2 + SEC-44 (status akun) + reset password + hardening auth/izin.
- Commit app `20cbe41` (8 temuan) dan `fd85457` (menu Pengguna). Suite 211 lulus.
- [15-PANDUAN-OPERATOR](15-PANDUAN-OPERATOR.html) dibuat dan diperbarui untuk menu Pengguna.

**Catatan**
- Dua session memakai repo app yang sama; session security pindah ke worktree `F:\Projects\website\app-sec`. Commit selalu dengan path eksplisit (jangan `git add -A`).
- Celah fitur yang ditemukan saat menulis panduan: menu Pengguna (sudah dibuat), reset password (session security), status backup + salinan Google Drive (berikutnya).


### 14 Nov 2026 (12) · mughny18 (Windows, XAMPP) + Claude Code: audit keamanan + perbaikan Gelombang 1
**Dikerjakan**
- Audit keamanan menyeluruh (4 bidang paralel + verifikasi ulang): laporan lengkap di [security-reports/REPORT-2026-11-14.md](security-reports/REPORT-2026-11-14.md). Verdict: **BLOCKED untuk go-live** (1 CRITICAL, 7 HIGH, 23 MEDIUM, 20 LOW).
- Perbaikan **Gelombang 1** di app (daftar rinci per SEC-ID ada di [14-CHANGELOG.md](14-CHANGELOG.md) bagian Keamanan): SEC-01 (TOTP juga di panel ortu), 02 (URL slide aman), 03 (trusted proxy Cloudflare tanpa `env()`), 04–05 (tanpa "Ingat saya", rotasi `remember_token`), 07 (izin `RevokePortal:Guardian`), 08 (backup tanpa password ditolak), 09 (header di kedua panel), 15 (history Livewire tidak terekspos), 25 (Turnstile fail-closed), 26 (prune pesan kontak), 37, 39.
- Test baru `HardeningWave1Test` (30), suite 195 lulus. Perubahan **belum di-commit** di repo app.
**Keputusan / catatan untuk session lain**
- `TRUSTED_PROXIES` di `.env` dan [13-DEPLOY](13-DEPLOY.md) §7 sudah tidak berpengaruh: koreksi dokumennya (tidak saya ubah).
- Izin `RevokePortal:Guardian` belum ada di seeder/Shield; default hanya Super Admin. Mau diberikan ke operator? Itu keputusan user.
- 04/05: SEC-01 menambah TOTP di panel ortu, jadi orang tua juga bisa mengaktifkan TOTP dari profil (opsional). Sesuaikan 04 bila perlu.
**Berikutnya**
- Gelombang 2 (perlu keputusan user): SEC-06 ganti email, SEC-10 CSP, SEC-18 scope staf-vs-ortu, SEC-19 strict authorization, SEC-42 pemisahan verifikasi/persetujuan, SEC-48 halaman publik tanpa sesi. Lalu Gelombang 3 (hardening, CI, rotasi kunci, off-site backup).

### 14 Nov 2026 (11) · mughny18 (Windows, XAMPP) + Claude Code: Fase 5 (v1.1)
**Dikerjakan**
- 5a: `Recaps` + `SpreadsheetExport`; tombol **Unduh Excel** di Rekap absensi dan halaman baru **Rekap nilai**. Celah yang dicegah: method ekspor dibuat `protected` agar tidak bisa dipanggil langsung dari browser tanpa konfirmasi identitas (ada test-nya).
- 5b: halaman **Kenaikan kelas** (pilih tahun asal, nama tahun tujuan, tandai siswa tidak naik, jalankan). Aman diulang. Jadwal bulanan mencabut akses ortu alumni.
- 5c: Galeri (penampil foto dengan tombol Sebelumnya/Berikutnya/Tutup), Prestasi (saring tingkat), Ekstrakurikuler, Unduhan (nama file rapi, hitungan unduhan). File lama otomatis dihapus saat diganti/dihapus.
- Dicek di Chrome: /prestasi, /ekstrakurikuler, dropdown Kesiswaan tampil formal dan rapi.
- 19 test baru, total 165 test lulus.

**Belum dicek visual**: halaman Kenaikan kelas & Rekap nilai di panel admin (butuh login + OTP), galeri dengan foto asli.

### 14 Nov 2026 (10) · mughny18 (Windows, XAMPP) + Claude Code: persiapan Fase 4 + rapikan dokumentasi
**Dikerjakan**
- Header keamanan untuk semua halaman (X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, HSTS di produksi) dan `Cache-Control: no-store, private` untuk `/admin`, `/ortu`, `/livewire` (06 §5, 08 C7).
- `TRUSTED_PROXIES=cloudflare`: hanya IP Cloudflare yang dipercaya, supaya kunci per IP tidak mengenai semua orang sekaligus (08 C6). Daftar IP di `bootstrap/cloudflare-ips.php`.
- `scripts/deploy.sh` (repo app) untuk pembaruan rutin di server.
- [13-DEPLOY.md](13-DEPLOY.md): panduan langkah demi langkah dari beli hosting sampai live.
- **Keputusan user:** semua file markdown (cara menjalankan, changelog, deploy) dipindah dari repo app ke repo docs: [12-HOW-TO-RUN](12-HOW-TO-RUN.md), [13-DEPLOY](13-DEPLOY.md), [14-CHANGELOG](14-CHANGELOG.md). Repo app hanya menyimpan `README.md` singkat dan `CLAUDE.md`.
- 3 test baru, total 146 test lulus.

**Catatan**
- Daftar IP Cloudflare perlu dicek ulang di cloudflare.com/ips saat deploy.
- Backup ke Google Drive belum ada di kode (13-DEPLOY §11).

### 14 Nov 2026 (9) · mughny18 (Windows, XAMPP) + Claude Code: Fase 3 akademik inti + tampilan HP
**Dikerjakan**
- 3a data induk akademik + siswa/wali (NIK terenkripsi, blind index, ULID) + pembatasan data per guru/ortu.
- 3b impor Excel Dapodik/templat dengan pratinjau. 3c absensi harian (HP) + rekap. 3d input nilai + rilis. 3e undangan, aktivasi, portal ortu. 3f pengajuan perubahan data + ekspor Dapodik.
- Arahan user di tengah pengerjaan: panel di HP harus terasa seperti aplikasi → tab bar bawah per role, SPA, PWA (tanpa cache), beranda ubin aksi cepat, CSS mobile.
- 143 test lulus.

**Bug yang ditemukan & diperbaiki**
- `SudoMode::guard` hanya memeriksa saat aksi dijalankan; isi modal "Tampilkan NIK" bisa tampil tanpa konfirmasi. Kini juga diperiksa saat modal dibuka.
- Closure Filament dengan parameter `$q` menerima Builder kosong (500) — termasuk filter Agenda dari Fase 2. Semua diganti `$query`.
- Cast `date` menyimpan `Y-m-d 00:00:00` sehingga absensi tak terbaca di SQLite; kini disimpan `Y-m-d`.
- Verifikasi pengajuan semula bisa dilakukan guru yang sekadar mengajar di kelas anak; kini hanya wali kelas anak tersebut.

### 14 Nov 2026 (8) · mughny18 (Windows, XAMPP) + Claude Code: Fase 2, website publik + CMS
**Dikerjakan**
- 10 tabel konten (profil sekolah, kategori, berita, agenda, pengumuman, gambar beranda, halaman, guru & staf, info SPMB, pesan kontak) + model dengan slug otomatis, HTML dibersihkan HTMLPurifier, dan audit log (isi pesan kontak tersamar).
- CMS Filament (grup **Website** dan **Kotak masuk**) dengan label Bahasa Indonesia, aturan upload gambar seragam, izin per role (Admin Konten kelola; Kepala Sekolah lihat + ubah profil).
- Website publik formal: Beranda, Profil, Guru & Staf, Berita, Agenda, Pengumuman, SPMB, Kontak (form anti-spam), halaman statis, sitemap, robots. Font Lexend lokal; panel memakai warna merah sekolah yang sama.
- Dicek di Chrome asli (desktop): beranda, SPMB, kontak, guru, agenda, login admin + OTP, daftar berita, form berita, profil sekolah. Perbaikan dari pengecekan: hero kosong tanpa foto, kotak kosong berita tanpa foto, ringkasan tanpa spasi, label kepsek ganda.
- **Arahan user di tengah pengerjaan:** website publik harus **formal**, maka motif buku tulis dan teks santai diganti.
- Seeder profil sekolah (data Dapodik) + konten contoh lokal. 96 test lulus.

### 14 Nov 2026 (7) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 7, audit log + backup
**Dikerjakan**
- **Audit log** append-only (`audit_logs`; model menolak ubah/hapus; dipangkas > 2 tahun). Trait `Auditable` untuk model data sekolah: field sensitif hanya dicatat namanya (08 C1). Event yang dicatat: login/logout/gagal/terkunci, role & izin, perangkat diingat/dilupakan, konfirmasi identitas, create/update/delete model. Menu **Riwayat aktivitas** (hanya baca) untuk Super Admin & Kepala Sekolah.
- Email **login dari perangkat baru** (berdasarkan user agent dalam 180 hari; tidak untuk login pertama).
- **Backup** spatie/laravel-backup: zip AES-256 (database + `storage/app`, tanpa `.env`), harian, retensi 30 hari, email hanya bila gagal. Diverifikasi: semua isi terenkripsi, tidak bisa dibaca tanpa password. SQLite lokal ikut sebagai file (Windows tidak punya `sqlite3`); MySQL produksi via mysqldump. Panduan pemulihan di `HOW-TO-RUN.md` §9.
- Scheduler `routes/console.php`: queue worker per menit, backup, pemangkasan audit log.
- 8 test baru, total 60 test lulus.

**Status Fase 1:** selesai untuk lokal. Deploy (langkah 8) ditunda.

### 14 Nov 2026 (6) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 6d, sudo mode
**Dikerjakan**
- `App\Auth\SudoMode` + halaman **Konfirmasi identitas** (`/{panel}/konfirmasi-identitas`): password + kode (TOTP bila dipakai, selain itu OTP email yang otomatis dikirim), berlaku 10 menit, maks 5 percobaan per 10 menit, lalu kembali ke halaman asal (URL kembali dibatasi ke panel yang sama untuk mencegah open redirect).
- Berlaku juga untuk Super Admin (sengaja tidak lewat Policy, karena Gate::before Shield melewati semua Policy untuk Super Admin, 08 C4).
- Dipasang pada Role: membuka halaman buat/ubah role, menyimpan setelah 10 menit habis, dan tombol hapus (satuan & massal). Resource Role dari Shield dipublikasikan ke `app/Filament/Resources/Roles`.
- Alat pakai ulang untuk Fase 2–3: trait `RequiresSudoMode` (halaman) dan `SudoMode::guard()` (tombol). Cara pakai dicatat di `CLAUDE.md` app.
- 8 test baru, total 52 test lulus.

**Status langkah 6:** selesai (6a–6d).

### 14 Nov 2026 (5) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 6c, ingat perangkat
**Dikerjakan**
- Centang "Ingat perangkat ini selama N hari" di layar kode verifikasi. Guru/staf 7 hari, ortu 30 hari, Super Admin tidak bisa. Durasi dihitung dari role **saat ini**, jadi user yang dinaikkan jadi Super Admin langsung kehilangan perangkat tepercayanya.
- Token acak di cookie HttpOnly (terenkripsi Laravel); database `trusted_devices` hanya menyimpan hash SHA-256 + sebagian IP (`36.71.12.x`). Ganti password mencabut semua perangkat.
- Halaman **Perangkat & sesi** di menu akun kedua panel: sesi aktif (dari tabel `sessions`) dan perangkat yang diingat, dengan tombol Keluarkan/Lupakan dan "Keluar dari semua perangkat lain". Teks memakai bahasa sehari-hari; waktu dalam Bahasa Indonesia ("2 jam yang lalu").
- Tema panel bersama `resources/css/filament/sekolah/theme.css` (Tailwind v4), dasar branding sekolah nanti.
- 9 test baru, total 44 test lulus (termasuk percobaan manipulasi: centang dikirim di langkah password, cookie milik user lain, ID perangkat user lain).

**Belum**
- Notifikasi email saat login dari perangkat baru (08 §4.3): menunggu audit log (langkah 7) supaya tidak terlalu sering mengirim email.

### 14 Nov 2026 (4) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 6a–6b, aturan login
**Dikerjakan**
- `SchoolEmailAuthentication` (subclass provider email Filament): kode hangus setelah 5 kali salah, jeda kirim ulang 60 dtk, maks 5 kode/jam, tidak ada tombol nonaktifkan OTP email.
- Halaman login kustom `App\Filament\Auth\Login` + `LoginLockout`: 10 kegagalan berturut-turut (password/OTP/TOTP/kode pemulihan) → akun dikunci 15 menit (`users.locked_until`) + email ke pemilik; 10 kegagalan per IP → IP diblokir 15 menit.
- `EnsureSuperAdminHasAppAuthentication`: Super Admin tanpa TOTP hanya bisa membuka Profil/logout. Setelah TOTP aktif, OTP email tidak ditawarkan lagi untuk Super Admin (tidak bisa "turun" ke faktor lebih lemah).
- 9 test baru, total 35 test lulus. `HOW-TO-RUN` diperbarui (alur Super Admin demo, cara membuka kunci di lokal).

**Catatan desain**
- Status "terkunci" ditampilkan sebelum password dicek. Ini bisa menunjukkan bahwa suatu email terkunci, tapi hanya setelah ada 10 kegagalan pada email itu (penyerangnya sudah tahu). Diterima demi pesan yang jelas bagi guru/ortu.
- Penguncian akun bisa disalahgunakan untuk mengunci akun orang lain (10 password salah). Mitigasinya: kunci hanya 15 menit, ada blokir per IP, dan pemilik akun mendapat email.

### 14 Nov 2026 (3) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 4–5, akses panel + RBAC
**Dikerjakan**
- spatie/laravel-permission 6.25 + Filament Shield 4.3 (menu Role `/admin/shield/roles`).
- Role bawaan di `app/Support/Roles.php`: `super_admin`, `kepala_sekolah`, `admin_konten`, `wali_kelas`, `guru_mapel`, `ortu`. `RoleSeeder` idempoten (aman di produksi).
- `User::canAccessPanel()`: staf → `/admin`, ortu → `/ortu`, guru yang juga ortu → keduanya, tanpa role → ditolak.
- Akun demo per role (`php artisan db:seed`, hanya lokal/testing, password `password`); daftar di `HOW-TO-RUN.md` §2.
- Locale aplikasi `id`, `APP_NAME` = nama sekolah.
- **Temuan & perbaikan:** notifikasi OTP bawaan Filament ternyata **masuk queue** (bertentangan dengan 05 §1). Diganti `App\Notifications\Auth\EmailOtpCode`: dikirim langsung, berbahasa Indonesia, tanpa tautan login.
- **Arahan UI dari user:** UI harus ramah dan tidak terlihat "buatan AI". Aturannya dicatat di 03 §3a dan `CLAUDE.md` app; mockup beranda + 1 layar panel ditunjukkan ke user sebelum layar lain dibuat.
- 16 test baru, total 26 test lulus.

**Keputusan teknis**
- Super Admin diberi semua izin lewat `Gate::before` (config Shield `define_via_gate`). Sudo mode tetap berlaku nanti (05 §4).
- Role `panel_user` bawaan Shield dimatikan: akses panel hanya dari role eksplisit.
- Format permission mengikuti Shield (`ViewAny:Role`). Permission per resource dibuat saat resource pertama ada.

### 14 Nov 2026 (2) · mughny18 (Windows, XAMPP) + Claude Code: Fase 1 langkah 3, spike MFA
**Dikerjakan**
- Membaca kode MFA Filament v4.16.3 (`vendor/filament/filament/src/Auth/MultiFactor`).
- Memasang MFA dasar: panel `admin` = TOTP + kode pemulihan + OTP email; panel `ortu` = OTP email. Masa berlaku OTP 5 menit. Halaman profil (`->profile()`) diaktifkan di kedua panel untuk mengelola MFA.
- Migrasi kolom MFA di `users`; `has_email_authentication` default **true** (semua user wajib OTP email).
- 8 test baru di `tests/Feature/Auth/MultiFactorAuthenticationTest.php`, total 10 test lulus.

**Hasil spike / keputusan**
- **Provider bawaan dipakai**, tidak perlu provider email kustom: OTP 6 digit, disimpan hash bcrypt, sekali pakai, terikat session; secret TOTP terenkripsi.
- Tetap dibangun kustom (langkah 6): batas 5 percobaan per kode + lockout (bawaan hanya 5/menit), jeda kirim ulang 60 dtk + 5/jam (bawaan 2/menit), MFA wajib per role, **memblokir user mematikan OTP email dari profil**, ingat perangkat, sudo mode.

**Catatan**
- Test memakai **PHPUnit** (bawaan Laravel). Dokumen menyebut Pest; migrasi ke Pest belum diputuskan (opsional).
- Belum ada user yang bisa masuk di produksi sampai `canAccessPanel()` dibuat (langkah 4).

### 14 Nov 2026 · mughny18 (Windows, XAMPP) + Claude Code
**Dokumen**
- Membuat dokumen 00–10: PRD, stack, desain, spesifikasi FE/BE, security, threat model (bersama session security), roadmap, open questions, dan permintaan data ke sekolah.
- Data sekolah dari Dapodik Kota Bandung: alamat Jl. Gunung Batu No. 30A, Sukaraja, Cicendo 40175; telp (022) 6613553; akreditasi A; 446 siswa, 23 guru, 17 rombel (00-INDEX).

**Keputusan** (detail di 07 & 09)
- Stack **Laravel 12 + Filament v4 + Blade/Tailwind**, shared hosting cPanel, MySQL. Go + Nuxt dan Inertia + Vue ditolak (02 §1a).
- OTP via email saja (Brevo 300/hari, pengirim domain `.sch.id`); TOTP wajib Super Admin.
- Penilaian cukup input nilai, dilihat ortu setelah dirilis.
- Semua default lain di 09 disetujui user.
- **Dua repo**: `docs-mapersisciganitri` dan `app-mapersisciganitri` (FE+BE satu repo).

**Aplikasi**
- `app-mapersisciganitri`: Laravel 12.72 + Filament v4.16, panel `/admin` dan `/ortu` (keduanya dengan login), `.gitignore` anti data pribadi, README.
- Ditambah `CHANGELOG.md`, `HOW-TO-RUN.md` (diuji dari clone bersih: setup sukses, `/`, `/admin/login`, `/ortu/login` HTTP 200), dan `CLAUDE.md` untuk AI. Temuan: `composer run dev` gagal di Windows (Pail butuh `pcntl`).

**Catatan device**
- PHP lokal 8.2 (XAMPP). Ekstensi `intl`, `zip`, `gd`, `sqlite3` diaktifkan di `C:\xampp\php\php.ini` (cadangan: `php.ini.bak-20261114`). Target hosting PHP 8.3.

---

## Melanjutkan di device lain

```bash
# Clone keduanya berdampingan
git clone https://github.com/sakamichimikari/docs-mapersisciganitri.git docs
git clone https://github.com/sakamichimikari/app-mapersisciganitri.git app

cd app
composer install
cp .env.example .env && php artisan key:generate
touch database/database.sqlite && php artisan migrate
npm install && npm run build
php artisan make:filament-user   # user admin lokal
php artisan serve
```
Panduan lengkap dan troubleshooting: [12-HOW-TO-RUN.md](12-HOW-TO-RUN.md). Cara tersingkat setelah clone: `composer run setup`. Di Windows `composer run dev` tidak jalan (lihat §3 di sana).

Kebutuhan: PHP ≥ 8.2 (disarankan 8.3) dengan ekstensi `intl`, `zip`, `gd`, `pdo_sqlite`, `mbstring`, `openssl`, `fileinfo`, `bcmath`; Composer 2; Node 20+.

**Yang tidak ada di repo dan harus didapat terpisah** (jangan dikirim lewat chat/WA): `.env` produksi, `APP_KEY` + kunci blind index produksi, kredensial cPanel/Brevo/Cloudflare, password backup, ekspor Dapodik.

## Aturan update log (untuk semua kontributor)
1. **Setiap selesai sesi kerja**, tambah satu entri di bagian **Log** (paling atas), lalu perbarui tabel **Status saat ini** dan **Langkah berikutnya**.
2. Perubahan kode → catat juga di [14-CHANGELOG.md](14-CHANGELOG.md) (bagian `[Unreleased]`).
3. Keputusan baru → catat di [07-ROADMAP](07-ROADMAP.md) (sumber kebenaran keputusan), lalu cukup dirujuk dari log.
4. Jangan menulis data pribadi siswa/ortu, password, atau kunci di log.
5. Commit pesan singkat: `docs: progress <tanggal> <ringkas>`.
