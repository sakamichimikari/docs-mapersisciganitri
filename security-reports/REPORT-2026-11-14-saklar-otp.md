# Laporan Security Gate: saklar OTP login global (2026-11-14)

> Putaran kedua hari ini; laporan sebelumnya: [REPORT-2026-11-14.md](REPORT-2026-11-14.md). Nomor temuan melanjutkan dari SEC-51.

## Verdict: **PASS dengan catatan**
| Tingkat | Jumlah | Status |
|---|---|---|
| CRITICAL | 0 | |
| HIGH | 0 | |
| MEDIUM | 2 | diperbaiki + diuji |
| LOW | 4 | diperbaiki + diuji |

Alasan verdict: tidak ditemukan temuan CRITICAL/HIGH pada cakupan ini; MEDIUM/LOW sudah diperbaiki dengan test; catatan: pemindai trivy/semgrep/gitleaks belum dijalankan, tanpa uji browser, dan **risiko yang diterima user** (OTP default mati, 08 §11) tetap berlaku sampai OTP dinyalakan.

## Cakupan dan metode
- Mode: **PENUH** (menyentuh login/OTP/sesi, sudo mode, konfigurasi, migrasi) · Rentang: perubahan belum di-commit di atas app `edf9960` · Laravel 12, Filament 4, Livewire 3.
- Fitur: satu saklar global OTP email saat login untuk semua akun di kedua panel termasuk Super Admin, default mati, hanya Super Admin (halaman Sistem > Pengaturan keamanan, sudo) atau `php artisan app:login-otp on|off`. Keputusan user: 07 #11a; risiko: 08 §11.
- Dijalankan:
  - `php artisan test`: 306 lulus sebelum perbaikan review; 313 lulus setelah perbaikan review.
  - `composer audit --locked`: tidak ada advisory. `npm audit`: tidak dijalankan (lockfile tidak berubah).
  - `pint --test`: lulus. Invarian RUNBOOK Langkah 2 pada file yang berubah: bersih (`forceFill` di `User.php` sudah ada sebelumnya, di luar diff).
  - Review independen satu subagen (bidang A auth & sesi, B otorisasi, D konfigurasi/data) pada diff ini.
  - Bukti mutasi: test perbaikan SEC-52 dan SEC-53 gagal saat perbaikannya dicabut sementara, lulus setelah dikembalikan.
- **TIDAK dicakup / BELUM DICEK:** trivy, semgrep, gitleaks (tidak terpasang); uji browser (Claude in Chrome) halaman Pengaturan keamanan dan login tanpa OTP; hosting/produksi; perilaku saat email benar-benar gagal terkirim.

## Temuan

### MEDIUM
| ID | Temuan | Lokasi | Skenario | Perbaikan | Cek |
|---|---|---|---|---|---|
| SEC-52 | Gangguan baca tabel `settings` membuat OTP diam-diam mati | `app/Auth/LoginOtp.php` `enabled()` | Setelah OTP dinyalakan, error DB (hak akses, lock, restore tanpa tabel) jatuh ke default `false` → penyerang dengan password saja bisa masuk tanpa tanda | Default hanya bila tabel benar-benar belum ada (`Schema::hasTable`); error lain gagal tertutup (OTP dianggap menyala) + `report()` | ✔ test `missing_table_falls_back_to_default_but_other_errors_fail_closed` (mutasi terbukti) |
| SEC-53 | Sesi yang dibuat saat OTP mati tetap hidup setelah OTP dinyalakan | `LoginOtp::set()` | Penyerang yang masuk dengan password curian saat OTP mati tetap memegang sesi sampai 12 jam walau OTP dinyalakan sebagai respons insiden | Menyalakan OTP mencabut semua sesi di tabel `sessions` kecuali sesi Super Admin yang menyalakan; jumlahnya dicatat di audit | ✔ test `turning_on_signs_out_every_other_session` (mutasi terbukti) |

### LOW
| ID | Temuan | Lokasi | Skenario | Perbaikan | Cek |
|---|---|---|---|---|---|
| SEC-54 | Arah saklar dihitung saat aksi dijalankan | `SecuritySettings` | Super Admin A membuka "Nyalakan?", B menyalakan lebih dulu, konfirmasi A justru mematikan | Dua aksi berarah tetap (`enableOtp`/`disableOtp`); bila nilai sudah sama, tidak ada perubahan | ✔ test `confirming_turn_on_never_turns_it_off…` |
| SEC-55 | Menyalakan OTP tidak membuktikan email terkirim | `SecuritySettings` | SMTP salah → semua akun tidak bisa masuk; pemulihan hanya lewat SSH | Diterima: modal mewajibkan uji "Lupa password" dulu; pemulihan lewat `app:login-otp off` **atau phpMyAdmin** didokumentasikan (13-DEPLOY §17). Kode bukti-email saat menyalakan: usulan G3 | ◐ |
| SEC-56 | Celah test (assertion longgar, arah mati tanpa sudo, non-Super Admin via Livewire, baris DB vs default, TOTP saat mati) | `LoginOtpToggleTest` | Regresi bisa lolos | Assertion `MethodNotFoundException`; 6 test tambahan | ✔ |
| SEC-57 | Label audit belum ada | `AuditLog::actionLabels()` | Riwayat aktivitas menampilkan kunci mentah | Label "OTP login dinyalakan/dimatikan" | ✔ |

### INFO (ditangani)
- Komentar usang "hasEmailAuthentication selalu true" (`OrtuPanelProvider`) dan docblock TOTP Super Admin yang salah tempat (`User`) diperbarui.
- `LoginOtpChanged` kini dikirim langsung (bukan antrean), seperti OTP.
- Tombol "Kirim ulang kode" di konfirmasi identitas hanya tampil bila kode email memang dipakai.
- Satu query per pemanggilan `enabled()` (tanpa cache, sengaja agar tidak basi): diterima.

## Yang diperiksa dan benar
- Halaman dicek lewat role `super_admin` (bukan izin Shield), dicek ulang tiap request Livewire; non-Super Admin 403 juga untuk aksi. Method pengubah `protected`. Sudo dicek saat aksi dibuka dan dijalankan.
- Kedua panel memakai provider dan `User::hasEmailAuthentication()` yang sama; tidak ada pengecualian per panel/role (SEC-01 saat menyala tetap terjaga). Panel tidak memakai `requiresMultiFactorAuthentication`, jadi OTP mati tidak memicu halaman setup MFA.
- Perangkat tepercaya hanya dibuat setelah menjawab tantangan MFA, jadi saat OTP mati tidak ada perangkat yang "lolos" setelah dinyalakan.
- Lockout akun/IP, rate limit login, dan rate limit konfirmasi identitas tetap berlaku; TOTP pilihan user tetap diminta saat login dan konfirmasi identitas.
- Konfirmasi identitas gagal tertutup bila provider email tidak terdaftar (status diambil dari saklar).
- Hak DB produksi: akun aplikasi diberi hak **per database** di cPanel (13-DEPLOY §4), jadi tabel baru `settings` ikut terbaca.
- Test lama (SEC-01, MFA, sudo) tetap menguji kondisi OTP menyala lewat `tests/TestCase.php`.

## Perlu verifikasi runtime
- Uji browser: halaman Pengaturan keamanan (modal, konfirmasi identitas password saja), login tanpa OTP, banner beranda, lalu nyalakan → sesi lain keluar → login meminta kode.
- Di hosting: `app:preflight` mencetak PERINGATAN tanpa menghentikan `deploy.sh`.

## Status perbaikan
- **Diperbaiki + diuji:** SEC-52, 53, 54, 56, 57, INFO.
- **Diterima / ditunda:** SEC-55 (G3: minta kode email saat menyalakan; penanggung jawab: developer, sebelum go-live bila diminta user). Risiko OTP default mati: keputusan user (08 §11), **wajib dinyalakan sebelum data siswa asli masuk** (13-DEPLOY §15).

## Dicatat di
`14-CHANGELOG.md` · `11-PROGRESS.md` (log 25) · pesan commit app `3e435a0`: `Security gate: PENUH, 313 test lulus, …`
