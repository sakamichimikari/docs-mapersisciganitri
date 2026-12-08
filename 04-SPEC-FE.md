# 04 — Spesifikasi Frontend

> Mengikuti [02-STACK](02-STACK.md) v0.2: **Blade + Tailwind** untuk website publik dan **Filament v4** untuk semua panel. Tidak ada SPA terpisah.

## 1. Pembagian antarmuka

| Area | URL | Teknologi | Pengguna |
|------|-----|-----------|----------|
| Website publik | `/` | Blade + Tailwind + Alpine.js | Semua orang |
| Panel admin & guru | `/admin` | Filament panel `admin` | Super Admin, Kepsek, Admin Konten, Guru |
| Portal orang tua | `/ortu` | Filament panel `ortu` (terpisah, menu sederhana) | Orang tua/wali |

Dua panel Filament terpisah supaya ortu tidak pernah melihat menu admin, dan setiap panel punya pengaturan sesi serta MFA sendiri.

## 2. Website publik (Blade)
```
resources/views/
  layouts/public.blade.php     # header, footer, meta SEO
  components/public/           # <x-hero>, <x-carousel>, <x-news-card>, <x-event-card>, <x-stat>, <x-staff-card>
  pages/{home,profil,guru,berita,agenda,pengumuman,spmb,kontak,...}.blade.php
```
- Controller ringan (`app/Http/Controllers/Public/*`) mengambil data dari model, dengan cache query 10 menit yang di-*bust* saat konten diubah dari panel.
- CTA SPMB di beranda tampil sebagai tombol bila ada info SPMB aktif. Jika tidak ada, tampilkan keterangan bahwa SPMB tahun ajaran berikutnya belum dibuka; tahun dihitung dari tahun ajaran aktif dan pesan generik tanpa tahun dipakai bila belum ada tahun aktif.
- **Carousel** memakai Alpine.js: aksesibel, bisa dijeda, dan menghormati `prefers-reduced-motion`.
- Gambar memakai `<picture>` WebP dengan `srcset` (thumb/md/lg) dan `loading="lazy"`, kecuali hero.
- Form kontak dibuat dengan komponen Livewire + Cloudflare Turnstile.
- SEO: meta & Open Graph per halaman (gambar OG untuk dibagikan ke WhatsApp), `sitemap.xml` (spatie/laravel-sitemap), `robots.txt` yang memblokir `/admin` dan `/ortu`, serta JSON-LD `School`.
- Budget: JS publik < 50 KB gzip, Lighthouse ≥ 90 di mobile.

## 3. Panel admin & guru (Filament)
- **Resources** (CRUD standar): Berita, Kategori, Agenda, Pengumuman, Slider, Halaman, Guru/Staf (profil publik), Galeri, Info SPMB, Pesan Kontak, Pengguna, Role, Tahun Ajaran, Kelas, Mapel, Siswa, Wali, Pengajuan Perubahan Data, Audit Log.
- **Halaman pengaturan** (singleton): Profil Sekolah.
- **Halaman kustom (Livewire)**:
  - **Absensi harian**: kelas wali + tanggal hari ini sudah terpilih, semua siswa default "Hadir", tombol besar H/S/I/A (tap target ≥ 44 px), dan satu tombol Simpan. Dioptimalkan untuk HP.
  - **Input nilai**: pilih kelas → mapel → penilaian. Tampil sebagai tabel siswa × nilai yang bisa diedit inline, plus tombol "Rilis ke orang tua".
  - **Tinjau perubahan data**: diff lama → baru per field, dengan tombol Setujui/Tolak (wajib alasan).
  - **Undangan Ortu** (operator): pilih kelas lalu "Antrikan undangan". Tabel status per kelas: jumlah wali, belum diundang / dalam antrean / terkirim / gagal / sudah aktivasi / kedaluwarsa. Tampilkan perkiraan tanggal selesai berdasarkan batas harian (06 §5, 05 §5). Aksi: kirim ulang (yang gagal/kedaluwarsa), batalkan antrean, dan ekspor daftar wali yang belum aktivasi untuk ditindaklanjuti wali kelas. Email wali yang kosong/tidak valid ditandai sebelum diantrikan.
- **Widget dashboard "Kuota email hari ini"** (Super Admin/operator): terpakai vs batas harian, porsi yang dicadangkan untuk OTP, dan peringatan saat ≥ 80%.
- **Halaman auth & keamanan akun** (kustom, sebagian di atas komponen MFA Filament; logika di 05 §1a):
  - **Halaman login**: `/admin/login` berjudul "Admin, Guru/Staff", `/ortu/login` berjudul "Orang Tua"; keduanya memakai logo sekolah dari Profil Sekolah dan memiliki tombol kembali ke beranda publik. Logout mengarah ke beranda; user yang sudah login tetapi tidak berhak mengakses panel lain juga diarahkan ke beranda, bukan halaman 403.
  - **Tantangan MFA**: input kode 6 digit, tombol "Kirim ulang" dengan hitung mundur 60 detik, dan centang "Ingat perangkat ini" (tidak dicentang secara default; disembunyikan untuk Super Admin) berisi peringatan "jangan di komputer bersama". Saat akun terkunci, tampilkan pesan dengan waktu buka kunci tanpa membocorkan apakah email terdaftar.
  - **Super Admin memakai OTP email** (keputusan user 14 Nov 2026, mengganti "setup TOTP wajib"): tidak ada aplikasi authenticator untuk Super Admin. Kompensasi: email pemberitahuan setiap Super Admin berhasil masuk, tanpa "ingat perangkat", sudo mode tetap.
  - **Akun saya → Keamanan**: ganti password, status MFA, kelola TOTP & kode pemulihan (opsional, tidak untuk Super Admin), ganti email (OTP ke email lama + menunggu persetujuan operator).
  - **Akun saya → Sesi saya**: daftar sesi aktif dan perangkat tepercaya (perangkat/browser, IP kasar, terakhir aktif, kedaluwarsa), tombol "Cabut" per item, dan "Keluar dari semua perangkat lain".
  - **Modal konfirmasi ulang (sudo mode)**: muncul sebelum aksi sensitif (ubah role/permission, hapus siswa, ekspor data siswa, lihat NIK utuh). Meminta password + kode MFA dan berlaku 10 menit. Dipakai sebagai aksi Filament yang bisa digunakan ulang.
- Menu dan aksi otomatis tersembunyi sesuai permission (Filament Shield + Policy). Penegakan aksesnya tetap di Policy backend.
- Editor berita memakai RichEditor bawaan Filament, dengan HTML yang disanitasi saat disimpan.
- Upload gambar dibatasi ukurannya, disertai editor crop bawaan Filament.
- Widget dashboard: jumlah siswa, absensi hari ini, pengajuan menunggu, dan pesan baru.

## 4. Portal orang tua (Filament panel `ortu`)
- Dashboard: kartu tiap anak (foto, kelas, ringkasan absensi bulan ini).
- Detail anak: tab **Profil**, **Absensi** (kalender/list), dan **Nilai** (hanya yang sudah dirilis guru).
- **Ajukan Perubahan Data**: form dengan nilai saat ini terisi, hanya untuk field dalam allowlist, dengan lampiran KK opsional. Statusnya bisa dipantau.
- **Lupa password**: `/admin/password-reset/request` dan `/ortu/password-reset/request` (jawaban seragam apa pun emailnya, tautan 30 menit).
- Halaman aktivasi akun dari link undangan: kode undangan + OTP ke email, lalu buat password.
- Tantangan MFA, **Akun saya → Keamanan**, dan **Sesi saya** sama seperti panel admin (tanpa setup TOTP wajib; "ingat perangkat" 30 hari). Aplikasi authenticator (TOTP) juga tersedia di panel ortu sebagai **opsional** bagi orang tua; staf yang punya TOTP tetap ditantang TOTP saat masuk lewat `/ortu` (SEC-01).
- Tampilan disederhanakan: navigasi atas, font besar, dan bahasa sederhana.

## 5. Tema & bahasa
- Tema Filament disesuaikan dengan warna sekolah (`->colors([...])`) dan logo sekolah.
- Locale `id`, termasuk terjemahan bawaan Filament dan pesan validasi Laravel.
- Tailwind config publik dan tema Filament memakai token warna yang sama (lihat 03-DESIGN §4).

## 6. Pengujian
- Pest + `livewire/livewire` testing untuk halaman absensi, input nilai, dan form perubahan data.
- Test akses panel: ortu tidak bisa membuka `/admin`, guru tidak bisa membuka `/ortu` (kecuali punya role ortu juga).
- Test UI keamanan: Super Admin selalu ditantang OTP email (tidak ada setup TOTP); tombol kirim ulang terkunci 60 detik; centang "ingat perangkat" tidak muncul untuk Super Admin; aksi sensitif tanpa konfirmasi ulang ditolak; mencabut perangkat dari "Sesi saya" memaksa MFA lagi di perangkat itu.
- Cek aksesibilitas halaman publik (Lighthouse/axe) sebelum rilis.
