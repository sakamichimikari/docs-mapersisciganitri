# 11 — Progress Log

> Catatan progres proyek, supaya pekerjaan bisa dilanjutkan dari **device lain** atau oleh **kontributor lain** tanpa konteks percakapan sebelumnya.
> Perubahan kode yang lebih rinci dicatat di `CHANGELOG.md` repo [app-sdn110pasirkaliki](https://github.com/mughny18/app-sdn110pasirkaliki).

## Status saat ini

| Item | Status |
|------|--------|
| Fase aktif | **Fase 0 → 1** (dokumen selesai, kerangka aplikasi sudah ada, Fase 1 belum dimulai) |
| Terakhir diperbarui | 14 Nov 2026 |
| Blocker | Data 🔴 dari sekolah: nama kepsek, logo, warna, surat domain `.sch.id`, operator/Super Admin, akun Google sekolah, pemegang akun hosting (lihat [10-DATA-REQUEST-SEKOLAH](10-DATA-REQUEST-SEKOLAH.md)) |
| Langkah berikutnya | Fase 1, mulai dari **spike MFA Filament** (05 §1a) |

### Progres per fase ([07-ROADMAP](07-ROADMAP.md))
| Fase | Status |
|------|--------|
| 0. Diskusi & desain | 🟡 Dokumen selesai. Menunggu data sekolah, mockup, daftar domain & Brevo |
| 1. Fondasi | 🟡 Kerangka Laravel + Filament + 2 panel sudah ada. Auth/MFA, RBAC, audit log, backup **belum** |
| 2. Website publik + CMS | ⬜ Belum |
| 3. Akademik inti | ⬜ Belum |
| 4. Go-live v1 | ⬜ Belum |
| 5. v1.1 | ⬜ Belum |

## Langkah berikutnya (urut)
1. [ ] Kirim `10-DATA-REQUEST-SEKOLAH.md` ke kepala sekolah/operator.
2. [ ] Daftar domain `.sch.id` (PANDI) + akun Brevo, lalu verifikasi domain pengirim (SPF/DKIM/DMARC).
3. [ ] **Spike MFA Filament v4**: baca kode MFA email (hash OTP? batas percobaan? digit?), set `codeExpiryMinutes(5)`, lalu putuskan provider bawaan atau kustom. Hasil dicatat di log ini + 05 §1a.
4. [ ] `User` implement `FilamentUser::canAccessPanel()` (admin vs ortu).
5. [ ] RBAC: spatie/laravel-permission + Filament Shield, seed role bawaan (01 §2).
6. [ ] Lapisan auth kustom: MFA wajib Super Admin, jeda kirim ulang + lockout, ingat perangkat, sudo mode (05 §1a).
7. [ ] Audit log + backup (spatie/laravel-backup → Google Drive).
8. [ ] Deploy perdana ke shared hosting.

## Log

Format entri: tanggal · siapa/device · apa yang dikerjakan · keputusan · catatan. Entri terbaru di atas.

### 14 Nov 2026 · mughny18 (Windows, XAMPP) + Claude Code
**Dokumen**
- Membuat dokumen 00–10: PRD, stack, desain, spesifikasi FE/BE, security, threat model (bersama session security), roadmap, open questions, dan permintaan data ke sekolah.
- Data sekolah dari Dapodik Kota Bandung: alamat Jl. Gunung Batu No. 30A, Sukaraja, Cicendo 40175; telp (022) 6613553; akreditasi A; 446 siswa, 23 guru, 17 rombel (00-INDEX).

**Keputusan** (detail di 07 & 09)
- Stack **Laravel 12 + Filament v4 + Blade/Tailwind**, shared hosting cPanel, MySQL. Go + Nuxt dan Inertia + Vue ditolak (02 §1a).
- OTP via email saja (Brevo 300/hari, pengirim domain `.sch.id`); TOTP wajib Super Admin.
- Penilaian cukup input nilai, dilihat ortu setelah dirilis.
- Semua default lain di 09 disetujui user.
- **Dua repo**: `docs-sdn110pasirkaliki` dan `app-sdn110pasirkaliki` (FE+BE satu repo).

**Aplikasi**
- `app-sdn110pasirkaliki`: Laravel 12.72 + Filament v4.16, panel `/admin` dan `/ortu` (keduanya dengan login), `.gitignore` anti data pribadi, README.
- Ditambah `CHANGELOG.md`, `HOW-TO-RUN.md` (diuji dari clone bersih: setup sukses, `/`, `/admin/login`, `/ortu/login` HTTP 200), dan `CLAUDE.md` untuk AI. Temuan: `composer run dev` gagal di Windows (Pail butuh `pcntl`).

**Catatan device**
- PHP lokal 8.2 (XAMPP). Ekstensi `intl`, `zip`, `gd`, `sqlite3` diaktifkan di `C:\xampp\php\php.ini` (cadangan: `php.ini.bak-20261114`). Target hosting PHP 8.3.

---

## Melanjutkan di device lain

```bash
# Clone keduanya berdampingan
git clone https://github.com/mughny18/docs-sdn110pasirkaliki.git docs
git clone https://github.com/mughny18/app-sdn110pasirkaliki.git app

cd app
composer install
cp .env.example .env && php artisan key:generate
touch database/database.sqlite && php artisan migrate
npm install && npm run build
php artisan make:filament-user   # user admin lokal
php artisan serve
```
Panduan lengkap dan troubleshooting: `HOW-TO-RUN.md` di repo app. Cara tersingkat setelah clone: `composer run setup`. Di Windows `composer run dev` tidak jalan (lihat §3 di sana).

Kebutuhan: PHP ≥ 8.2 (disarankan 8.3) dengan ekstensi `intl`, `zip`, `gd`, `pdo_sqlite`, `mbstring`, `openssl`, `fileinfo`, `bcmath`; Composer 2; Node 20+.

**Yang tidak ada di repo dan harus didapat terpisah** (jangan dikirim lewat chat/WA): `.env` produksi, `APP_KEY` + kunci blind index produksi, kredensial cPanel/Brevo/Cloudflare, password backup, ekspor Dapodik.

## Aturan update log (untuk semua kontributor)
1. **Setiap selesai sesi kerja**, tambah satu entri di bagian **Log** (paling atas), lalu perbarui tabel **Status saat ini** dan **Langkah berikutnya**.
2. Perubahan kode → catat juga di `CHANGELOG.md` repo app (bagian `[Unreleased]`).
3. Keputusan baru → catat di [07-ROADMAP](07-ROADMAP.md) (sumber kebenaran keputusan), lalu cukup dirujuk dari log.
4. Jangan menulis data pribadi siswa/ortu, password, atau kunci di log.
5. Commit pesan singkat: `docs: progress <tanggal> <ringkas>`.
