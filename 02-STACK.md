# 02 — Stack Teknologi

> **Status: DIPUTUSKAN (v0.2, 14 Nov 2026)**
> Kriteria dari sekolah: **dirawat oleh operator sekolah**, biaya hosting **termurah dan berkelanjutan**.

## 1. Keputusan: Laravel monolit + Filament, di shared hosting

| Lapisan | Teknologi | Alasan |
|---------|-----------|--------|
| Bahasa & framework | **PHP 8.3 + Laravel 12** | Bisa berjalan di shared hosting murah; developer Laravel mudah dicari di Indonesia |
| Website publik | **Blade + Tailwind CSS** (+ Alpine.js untuk carousel/menu) | HTML dirender server, cepat, SEO bagus, tanpa Node di server |
| Panel admin, guru & ortu | **Filament v4** (Livewire) | CRUD, tabel, form, upload, filter, dan ekspor sudah jadi. Operator memakai UI yang konsisten dan rapi, dan developer menulis kode jauh lebih sedikit (lebih sedikit kode = lebih sedikit bug & celah) |
| 2FA | **MFA bawaan Filament v4**: kode via email untuk semua user + aplikasi authenticator (TOTP) dengan kode pemulihan untuk Super Admin | Dasar MFA sudah jadi. Lapisan berikut tetap dibangun sendiri: MFA wajib per role, jeda kirim ulang/lockout, ingat perangkat, sudo mode (06 §2, 05 §1a) |
| Role & permission | **spatie/laravel-permission** + **Filament Shield** | Super Admin mencentang permission per role dari UI |
| Database | **MySQL 8 / MariaDB 10.6+** | Tersedia di semua shared hosting |
| Queue & jadwal | Driver queue **database** + **cron cPanel** (`schedule:run` tiap menit) | Tidak butuh Redis maupun proses yang terus berjalan |
| Cache & sesi | Driver **database/file** | Idem |
| Gambar | Intervention Image (GD) → WebP | GD tersedia di shared hosting |
| Ekspor | Ekspor bawaan Filament (xlsx/csv) | — |
| Backup | **spatie/laravel-backup** → DB + file terenkripsi (zip ber-password) ke **Google Drive akun sekolah** | Gratis, dan operator bisa melihat file backupnya |
| Email (OTP, undangan) | SMTP **Brevo**, paket gratis **300 email/hari per akun** (±9.000/bulan; dicek di situs resmi Brevo, 14 Nov 2026), dengan domain `.sch.id` + SPF/DKIM/DMARC | Cukup untuk OTP harian, terutama karena ada "perangkat tepercaya". Undangan awal ortu dikirim bertahap (06 §5). **Daftar akun Brevo + verifikasi domain sejak Fase 0**, karena akun baru bisa ditinjau dulu sebelum boleh mengirim. Jika kuota kurang: paket berbayar ± US$9/bulan (5.000 email, tanpa batas harian). Belum dicek: apakah paket gratis menambahkan branding Brevo di email. Alternatif: SMTP bawaan hosting (risiko masuk spam lebih tinggi) |
| CDN/WAF | **Cloudflare Free** | Gratis: SSL, cache aset, proteksi bot, Turnstile untuk form |

**Yang sengaja tidak dipakai:** Nuxt/Node di server, Redis, Docker di produksi, dan VPS. Semuanya butuh keahlian sysadmin yang tidak realistis untuk operator sekolah.

## 1a. Kenapa bukan Go + Vue/Nuxt? (catatan keputusan)
Opsi Go (backend) + Nuxt (frontend) sempat dipilih lalu **dibatalkan (14 Nov 2026)**. Pertimbangannya:

| Aspek | Laravel + Filament | Go + Nuxt |
|-------|--------------------|-----------|
| Hosting | Shared hosting ± Rp300–600 rb/tahun | Wajib VPS ± Rp1,2–2,4 jt/tahun, ditambah orang yang mengurus server |
| Panel admin, RBAC, 2FA, upload, ekspor | Sudah jadi (Filament, Shield, spatie) | Dibangun sendiri, 2–3× lebih lama dan lebih rawan celah |
| Developer pengganti | Banyak di Indonesia, relatif murah | Lebih sedikit, lebih mahal |
| Performa | Cukup untuk ratusan pengguna | Jauh lebih tinggi, tapi tidak dibutuhkan |

**Kekurangan Laravel yang diterima dan cara mengantisipasinya:**
- **Update versi lebih sering** (Laravel/Filament rilis mayor tiap tahun). Diantisipasi dengan kontrak developer ringan untuk update ± tiap 3 bulan.
- **Tipe data lebih longgar.** Diantisipasi dengan Larastan + test Pest.
- **Banyak "magic" dan bergantung pada paket pihak ketiga.** Diantisipasi dengan struktur `Actions/` + `Policies/` yang tegas dan hanya memakai paket populer yang aktif dirawat.
- **RAM per request lebih besar.** Diantisipasi dengan tidak memilih paket hosting paling kecil.

Frontend panel memakai **Filament**, bukan Inertia + Vue, karena lebih cepat dikerjakan dan lebih mudah dirawat (dipilih 14 Nov 2026).

## 2. Hosting

| Item | Pilihan | Perkiraan biaya |
|------|---------|-----------------|
| Shared hosting Indonesia (cPanel) dengan **PHP 8.3, akses SSH/Terminal, Composer, cron tiap 1 menit, MySQL, ≥ 2 GB storage, SSL** | **Rekomendasi: DomaiNesia Nimbus Go** (lihat §2a); cadangan Jagoan Hosting | ± Rp400–450 rb/tahun |
| Domain `.sch.id` | Lewat registrar PANDI dengan surat keterangan sekolah dan NPSN | ± Rp0–60 rb/tahun |
| Cloudflare, Brevo, Google Drive | Paket gratis | Rp0 |
| **Total** | | **± Rp300–700 rb/tahun** |

> Harga di atas perkiraan; cek ulang saat membeli. **Wajib ada SSH/Terminal** di paket hosting untuk menjalankan `php artisan migrate`. Server di Indonesia lebih baik untuk kepatuhan UU PDP.

### 2a. Rekomendasi penyedia (dicek di situs penyedia, 14 Nov 2026; belum dibeli)

**Pilihan: DomaiNesia, paket Nimbus Go (server Jakarta).** Paket ini juga dipakai sebagai **server uji**: garansi uang kembali 30 hari menggantikan hosting coba-coba gratis. Uji dulu dengan data demo; bila tidak cocok, minta refund.

| | |
|---|---|
| Harga | Rp32.000/bulan (promo dari Rp65.000; perpanjangan tertulis Rp32.000). Tautan order memakai siklus 24 bulan → bayar di muka ± Rp768.000 (± Rp384.000/tahun). Tabel perbandingan di situsnya mencantumkan angka berbeda, jadi cek di halaman order (termasuk PPN) |
| Yang tertulis di situs | SSH (fitur "Advanced", tidak ada di paket termurah Nimbus One), cron jobs, database tanpa batas, 15 GB SSD NVMe, server Jakarta atau Singapura (pilih **Jakarta**), garansi uang kembali 30 hari |
| **Tanyakan ke CS sebelum bayar** | (1) PHP **8.3** tersedia? (2) **Composer** bisa dipakai lewat SSH? (3) cron bisa **tiap 1 menit**? Ketiganya harus "ya" |

**Perkiraan total per tahun:** hosting ± Rp384 rb + domain `.sch.id` (puluhan ribu) + Cloudflare/Brevo/Google Drive (gratis) = **± Rp400–450 rb/tahun**.

**Penyedia yang dicek dan tidak dipilih:**

| Penyedia | Alasan |
|---|---|
| Rumahweb | Interval cron minimal 1 jam (paket termurah) sampai 5 menit (paket termahal); aplikasi butuh tiap 1 menit |
| Jagoan Hosting | Rp25.000/bulan + PPN 11%, garansi 30 hari, server Indonesia, tapi SSH tidak tercantum. **Cadangan** bila CS memastikan SSH + Composer ada |
| Hostinger | Panel hPanel (bukan cPanel), SSH tidak tercantum di paket murah, harus bayar 48 bulan di muka |
| IDCloudHost | Daftar harga tidak terbaca saat dicek; produknya cloud hosting |
| crazyhost.net | Cron minimal 15 menit, SSH hanya di paket "Advance", ketentuan menyebut tidak ada backup, lokasi server dan identitas perusahaan tidak jelas |
| Netlify / Vercel | Tidak bisa: tanpa PHP, MySQL, penyimpanan permanen, dan cron |
| Helipod / Laravel Cloud | Bisa untuk coba-coba, tapi bukan cPanel (`deploy.sh`/`.htaccess` tidak teruji). Helipod: database gratis hanya PostgreSQL, MySQL belum jelas. Laravel Cloud: 31 hari gratis + kredit $5, wajib data pembayaran, lalu $5/bulan + pemakaian |

Harga dan fitur bisa berubah; sumber: domainesia.com/hosting, rumahweb.com/hosting-murah, jagoanhosting.com/hosting-cpanel, hostinger.com/id/hosting-murah, crazyhost.net, helipod.io, laravel.com/cloud/pricing.

**Kapan perlu naik ke VPS?** Jika situs mulai lambat (CPU/RAM shared hosting habis) atau butuh fitur real-time. Aplikasi yang sama bisa dipindah tanpa menulis ulang kode.

## 3. Pembagian tugas perawatan

| Siapa | Tugas |
|-------|-------|
| **Operator sekolah** (lewat panel, tanpa coding) | Konten website, akun guru/ortu, role, tahun ajaran & kelas, import data siswa, mengecek status backup |
| **Developer** (on-call/kontrak) | Update versi Laravel/Filament/paket keamanan (± tiap 3 bulan), perbaikan bug, fitur baru |
| **Otomatis** | Backup harian, hapus OTP kedaluwarsa, terbitkan berita terjadwal, kirim email |

Disiapkan juga **Buku Panduan Operator** (PDF/halaman di panel): cara menambah berita, membuat kelas tahun ajaran baru, mengundang ortu, kenaikan kelas, dan memulihkan dari backup.

## 4. Tooling pengembangan
- **Dua repo GitHub privat** (dibuat 14 Nov 2026 di akun `mughny18`; dipindahkan ke organisasi milik sekolah bila sudah ada): `docs-sdn110pasirkaliki` (dokumen ini) dan `app-sdn110pasirkaliki` (aplikasi Laravel). FE dan BE ada di satu repo aplikasi, karena Blade/Filament/Livewire tidak bisa dipisah dari backend. Deploy: build aset lokal/CI (`npm run build`), lalu upload ke hosting via Git cPanel atau rsync/SFTP, kemudian `composer install --no-dev && php artisan migrate --force`. Langkahnya didokumentasikan sebagai satu skrip.
- Dev lokal: Laravel Herd / Laragon (Windows) + Mailpit untuk menangkap email OTP.
- Kualitas: Laravel Pint, Larastan, **Pest** (termasuk test otorisasi).
- Node **hanya** dipakai saat development/build (Vite + Tailwind), tidak di server.
