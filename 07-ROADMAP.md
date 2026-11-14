# 07 — Roadmap & Keputusan

## Fase (estimasi kasar, 1 developer full-stack, memakai Filament)
| Fase | Isi | Perkiraan |
|------|-----|-----------|
| 0. Diskusi & desain | Data sekolah (#1, lihat [10-DATA-REQUEST-SEKOLAH](10-DATA-REQUEST-SEKOLAH.md)), logo, mockup halaman publik, daftar domain `.sch.id`, **daftar Brevo + verifikasi domain pengirim** | 1–2 minggu |
| 1. Fondasi | Repo, Laravel + Filament, 2 panel, **spike MFA Filament**, login + MFA (email untuk semua, TOTP untuk Super Admin), lockout/rate limit, perangkat tepercaya, sudo mode (ketiganya bangun sendiri, lihat 06 §2), RBAC/Shield, audit log, backup, deploy perdana ke hosting | **2–3 minggu** (naik dari 1–2; perkiraan kasar, dikonfirmasi setelah spike) |
| 2. Website publik + CMS | Semua fitur publik P0 + resource CMS-nya, media, SEO | 2–3 minggu |
| 3. Akademik inti | Master data, import siswa Dapodik, undangan ortu, absensi, input nilai + rilis, perubahan data + persetujuan, portal ortu | 3 minggu |
| 4. Go-live v1 | Hardening + self-assessment ASVS L2, pelatihan operator & guru, buku panduan operator, kebijakan privasi | 1 minggu |
| 5. v1.1 | Rekap/ekspor absensi & nilai, kenaikan kelas, galeri, prestasi, ekskul | 2–3 minggu |
| 6. Lanjutan (P2) | Notifikasi email ortu, absensi guru, dwibahasa | — |

## Keputusan (14 Nov 2026)
User memutuskan #2, #3, #6, #11 secara eksplisit, lalu menyetujui **semua default** untuk sisanya. Detail jawaban ada di [09-OPEN-QUESTIONS](09-OPEN-QUESTIONS.md).

| # | Topik | Keputusan |
|---|-------|-----------|
| 2 | Stack | **Laravel 12 monolit + Filament v4 + Blade/Tailwind**, MySQL; dirawat operator sekolah. Go + Nuxt dan Inertia + Vue ditolak (02 §1a) |
| 3 | Hosting | **Shared hosting cPanel Indonesia** + Cloudflare Free |
| 4 | Domain | Daftar `.sch.id` baru; juga dipakai untuk email pengirim |
| 5 | SPMB | Info + link ke portal resmi |
| 6 | Penilaian | Cukup input nilai, dilihat ortu; tanpa rapor |
| 7 | Perubahan data ortu | Wali kelas memverifikasi → operator menyetujui |
| 8 | Nilai ke ortu | Tampil setelah guru menekan "Rilis" |
| 9 | Koreksi absensi | H+3 oleh guru, setelah itu hanya admin |
| 10 | Absensi guru | Belum (P2) |
| 11 | Kanal OTP | Email saja |
| 11a | Saklar OTP login (**14 Nov 2026**) | **Satu saklar global** untuk semua akun di kedua panel, **termasuk Super Admin**; **default MATI**; hanya Super Admin yang bisa mengubah (Sistem > Pengaturan keamanan, dengan konfirmasi identitas) atau pengelola server lewat `php artisan app:login-otp on/off`. Selama mati: peringatan di `app:preflight` (tidak menggagalkan deploy) dan di beranda Super Admin. Opsi yang ditolak user: saklar per kelompok/per pengguna, Super Admin tetap wajib OTP, default mati tanpa peringatan. Risiko: 08 §11 |
| 12 / S1 | TOTP Super Admin | Wajib sejak go-live |
| 13 | Retensi | Audit log 2 tahun; alumni diarsipkan |
| 14 | Kategori berita | Kegiatan, Prestasi, Akademik, Pengumuman, SPMB; tanpa migrasi konten lama di v1 |
| 15 | Bahasa | Indonesia saja |
| 16 | Perawatan | Kontrak developer ringan, update ± tiap 3 bulan |
| 17 | Judul/logo login dan CTA SPMB | Login admin/guru berjudul **Admin, Guru/Staff**, login orang tua **Orang Tua**; kedua panel memakai logo di Profil Sekolah. Jika SPMB tidak aktif, beranda menampilkan pesan tahun ajaran berikutnya belum dibuka (berdasarkan tahun ajaran aktif; tanpa tahun bila belum ada tahun aktif) sebagai pengganti tombol |
| S2 | Penanggung jawab data | Kepala sekolah, cadangan operator |
| S3 | Ingat perangkat | Guru 7 hari, ortu 30 hari, Super Admin tidak ada |
| S4 | Email bersama | Tidak; satu email satu akun |
| S5 | Cabut akses wali | Operator atas permintaan tertulis kepsek |
| S6 | NIK/KK alumni | Dihapus setelah diarsipkan (masa wajib simpan dicek ke Disdik dulu) |
| S7 | Pentest | Self-assessment ASVS L2 + review sejawat |
| S8 | Lokasi data | Hosting Indonesia; backup terenkripsi di Google Drive diterima |

## Masih terbuka
| # | Pertanyaan | Catatan |
|---|-----------|---------|
| 1 🔴 | Data sekolah: alamat, telepon, email, akreditasi, nama kepsek, logo, warna | Dari operator sekolah / Dapodik. Dibutuhkan sebelum desain final & daftar domain |
