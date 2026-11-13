# 01 — Product Requirements Document (PRD)

## 1. Latar belakang & tujuan
SDN 110 Pasirkaliki Komarabudi butuh:
1. **Website publik**: wajah resmi sekolah untuk masyarakat dan calon wali murid (profil, berita, agenda, info SPMB, kontak).
2. **Sistem internal** (portal guru & admin): mengelola konten website sekaligus data akademik (siswa, absensi, penilaian).
3. **Portal orang tua**: wali murid melihat perkembangan anak dan mengajukan pembaruan data anak.

**Ukuran keberhasilan (usulan):**
- Semua konten publik bisa diperbarui admin tanpa developer.
- Guru wali kelas mengisi absensi harian di HP dalam waktu ≤ 2 menit per kelas.
- ≥ 70% wali murid aktif login dalam satu semester sejak peluncuran portal.
- Tidak ada kebocoran data siswa (lihat [06-SECURITY](06-SECURITY.md)).

## 2. Persona & peran

| Peran | Siapa | Kebutuhan utama |
|-------|-------|-----------------|
| **Pengunjung** (tanpa login) | Masyarakat, calon wali murid, alumni | Info sekolah, SPMB, berita, kontak |
| **Super Admin** | Operator sekolah / IT | Semua akses, kelola user & role, pengaturan sistem, audit log |
| **Kepala Sekolah** | Kepsek | Melihat semua data akademik, menyetujui publikasi (opsional), laporan |
| **Admin Konten** | Guru/staf yang ditunjuk | Kelola berita, agenda, galeri, slider, halaman profil, SPMB |
| **Guru Wali Kelas** | Wali kelas 1–6 | Absensi kelasnya, data siswa kelasnya, nilai, catatan, menyetujui perubahan data dari ortu |
| **Guru Mapel** | Guru PJOK, PAI, Bahasa Sunda, dll. | Nilai mapelnya untuk kelas yang diajar |
| **Orang Tua / Wali** | Wali murid | Lihat absensi & nilai anak, pengumuman, ajukan perubahan data anak |

> Role bersifat **dinamis** (RBAC): Super Admin bisa membuat role baru dan mencentang permission. Tabel di atas adalah role bawaan (seed). Satu user boleh punya lebih dari satu role, misalnya Wali Kelas + Admin Konten.

## 3. Ruang lingkup fitur

Prioritas: **P0** = MVP wajib, **P1** = rilis kedua, **P2** = nanti/opsional.

### 3.1 Website publik (End User)
| Fitur | Prioritas | Catatan |
|-------|-----------|---------|
| Beranda: hero, carousel/slider, sambutan kepsek, statistik (jumlah siswa/guru/rombel), berita terbaru, agenda terdekat, CTA SPMB | P0 | |
| Profil sekolah: sejarah, visi-misi, struktur organisasi, sarana prasarana, akreditasi | P0 | Halaman statis yang dikelola lewat CMS |
| Profil guru & tenaga kependidikan | P0 | Foto, nama, jabatan, mapel. **Tanpa** NIP/NUPTK/kontak pribadi secara default |
| Berita / artikel (kategori, tag, pencarian) | P0 | Kategori awal: Kegiatan, Prestasi, Akademik, Pengumuman, SPMB. Konten lama tidak dimigrasi di v1 |
| Agenda / event (kalender & list) | P0 | |
| Info SPMB: jadwal, jalur, syarat, kuota, FAQ, link ke portal SPMB Kota Bandung | P0 | Info + link saja (lihat 3.4) |
| Pengumuman | P0 | Bisa ditandai "penting" → banner di beranda |
| Galeri foto/video | P1 | Foto siswa wajib punya izin ortu |
| Kontak: alamat, peta, telepon, WA, form pesan | P0 | Form pakai anti-spam |
| Prestasi | P1 | |
| Ekstrakurikuler | P1 | |
| Unduhan dokumen (kalender akademik, brosur) | P1 | |
| PPID / informasi publik | P2 | Kalau sekolah wajib menyediakannya |
| Dwibahasa (ID/EN/Sunda) | P2 | |

### 3.2 Portal admin & guru
| Modul | Prioritas | Catatan |
|-------|-----------|---------|
| Login + 2FA OTP email | P0 | Detail di 06-SECURITY |
| Manajemen user, role, permission | P0 | Super Admin |
| CMS: berita, agenda, pengumuman, slider, halaman, guru, galeri, SPMB, profil sekolah | P0 | Draft → Terbit, jadwal terbit |
| Media library (upload gambar, otomatis resize/WebP) | P0 | |
| Master data: tahun ajaran, semester, kelas/rombel, mapel | P0 | |
| Data siswa (profil, kelas, wali) | P0 | Import dari Excel ekspor Dapodik |
| Absensi siswa harian (H/S/I/A) per kelas | P0 | Mobile-first |
| Input nilai per penilaian (kelas × mapel × judul penilaian) dan rilis ke orang tua | P0 | **Diputuskan:** cukup input nilai, tanpa deskripsi capaian/cetak rapor (rapor tetap lewat e-Rapor resmi) |
| Rekap & ekspor (absensi bulanan, nilai) ke Excel/PDF | P1 | |
| Persetujuan perubahan data dari ortu | P0 | Wali kelas memverifikasi → operator menyetujui |
| Kenaikan kelas & kelulusan (pindah rombel massal) | P1 | |
| Absensi guru | P2 | Diputuskan: belum di v1 |
| Catatan perkembangan / jurnal wali kelas | P2 | |
| Kotak masuk pesan kontak | P0 | |
| Audit log | P0 | Siapa mengubah apa, kapan |
| Dashboard ringkasan | P1 | |

### 3.3 Portal orang tua
| Fitur | Prioritas | Catatan |
|-------|-----------|---------|
| Aktivasi akun lewat undangan (kode/link dari sekolah) | P0 | Tidak ada pendaftaran bebas |
| Login + OTP email | P0 | |
| Lihat profil anak (bisa lebih dari satu anak) | P0 | |
| Ajukan perubahan data anak/keluarga (alamat, no HP, pekerjaan ortu, dll.) | P0 | Berlaku setelah disetujui; riwayat tersimpan |
| Lihat absensi anak | P0 | |
| Lihat nilai anak (yang sudah dirilis guru) | P0 | |
| Pengumuman kelas / sekolah | P1 | |
| Notifikasi email (anak alpa, pengumuman) | P2 | Perhatikan kuota email gratis (lihat 02-STACK) |

> **Diputuskan:** semua komunikasi akun (OTP, undangan, reset) lewat **email**. WhatsApp tidak dipakai.

### 3.4 SPMB — Diputuskan: Opsi A (info + link)
Sejak 2025, PPDB diganti **SPMB** (Sistem Penerimaan Murid Baru). Untuk SD negeri di Kota Bandung, pendaftaran umumnya lewat **portal SPMB terpusat milik Disdik Kota**. Pilihan:
- **A (usulan):** Website hanya menampilkan informasi, jadwal, syarat, FAQ, dan link ke portal resmi. Sederhana dan tidak ada data calon siswa yang disimpan.
- **B:** Form pra-pendaftaran/minat di website sekolah (bukan pendaftaran resmi). Menambah beban keamanan data.
- **C:** Pendaftaran penuh di website sekolah. **Tidak disarankan** kalau sudah ada portal resmi dari dinas.

## 4. Di luar ruang lingkup (usulan)
- Menggantikan **Dapodik**. Dapodik tetap sumber data resmi; website hanya mengimpor data dan menyediakan ekspor perubahan untuk diinput manual oleh operator.
- Pembayaran / keuangan sekolah, e-learning/LMS, dan aplikasi mobile native (cukup web yang responsif).
- Cetak rapor / deskripsi capaian Kurikulum Merdeka (tetap memakai e-Rapor resmi).

## 5. Kebutuhan non-fungsional
- **Mobile-first**: guru dan ortu mayoritas memakai HP Android kelas menengah dengan koneksi seluler.
- **Performa**: halaman publik LCP < 2,5 detik di 4G dan Lighthouse ≥ 90.
- **SEO**: halaman publik dirender server (Blade), sitemap, meta OG untuk dibagikan ke WhatsApp.
- **Aksesibilitas**: WCAG 2.1 AA untuk halaman publik.
- **Biaya**: biaya hosting **termurah yang tetap berkelanjutan**, yaitu shared hosting ± Rp300–700 rb/tahun (lihat 02-STACK).
- **Kemudahan operasional**: **dirawat oleh operator sekolah** (non-programmer). Semua pengelolaan lewat panel, backup otomatis, dan tersedia buku panduan operator.
- **Bahasa UI**: Bahasa Indonesia.

## 6. Keputusan & pertanyaan terbuka
Lihat [07-ROADMAP §Keputusan](07-ROADMAP.md#keputusan-14-nov-2026) dan [§Masih terbuka](07-ROADMAP.md#masih-terbuka).
