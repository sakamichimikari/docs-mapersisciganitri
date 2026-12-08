# Website MA Persis Ciganitri — Dokumen Perencanaan

> Status: **DRAFT v0.2 — keputusan utama sudah diambil, menunggu data sekolah (#1)** · Dibuat: 14 Nov 2026

**Keputusan utama (v0.2):** Laravel 12 + Filament v4 di shared hosting (dirawat operator sekolah, biaya termurah), OTP via email, dan penilaian cukup input nilai yang bisa dilihat orang tua. Detail ada di [07-ROADMAP](07-ROADMAP.md#keputusan-14-nov-2026).

Semua pertanyaan terbuka sudah diputuskan (14 Nov 2026), **kecuali data profil sekolah** di bawah dan arah visual (03 §3) yang menunggu logo/warna sekolah.

| # | Dokumen | Isi |
|---|---------|-----|
| 01 | [PRD](01-PRD.md) | Tujuan, persona, ruang lingkup fitur, prioritas MVP |
| 02 | [STACK](02-STACK.md) | Pilihan teknologi, hosting, perbandingan opsi |
| 03 | [DESIGN](03-DESIGN.md) | Sitemap, alur pengguna, design system, wireframe |
| 04 | [SPEC FE](04-SPEC-FE.md) | Struktur frontend, routing, state, komponen |
| 05 | [SPEC BE](05-SPEC-BE.md) | Arsitektur, model data, API, job/queue |
| 06 | [SECURITY](06-SECURITY.md) | Auth, 2FA OTP email, RBAC, perlindungan data anak (UU PDP) |
| 07 | [ROADMAP](07-ROADMAP.md) | Fase pengerjaan, milestone, keputusan terbuka |
| 08 | [THREAT MODEL](08-SECURITY-THREAT-MODEL.md) | Review silang celah dokumen, model ancaman, hardening, skenario uji, prosedur insiden |
| 09 | [OPEN QUESTIONS](09-OPEN-QUESTIONS.md) | Daftar pertanyaan + jawaban, untuk handoff antar sesi |
| 10 | [DATA REQUEST](10-DATA-REQUEST-SEKOLAH.md) | Daftar data yang perlu diminta ke sekolah, siap dikirim |
| 11 | [PROGRESS](11-PROGRESS.md) | **Status & log progres**, langkah berikutnya, cara lanjut di device lain. Baca ini dulu saat melanjutkan pekerjaan |
| 12 | [HOW TO RUN](12-HOW-TO-RUN.md) | Cara menjalankan aplikasi di lokal, akun demo, test, pemulihan backup, masalah umum |
| 13 | [DEPLOY](13-DEPLOY.md) | Langkah demi langkah dari beli hosting sampai live di produksi (Fase 4) |
| 14 | [CHANGELOG](14-CHANGELOG.md) | Catatan perubahan kode aplikasi |
| 15 | [PANDUAN OPERATOR](15-PANDUAN-OPERATOR.html) | Buku panduan pemakaian panel untuk operator dan guru, berupa halaman HTML yang ramah untuk awam teknologi (buka di browser, bisa dicetak) |
| 16 | [ATURAN FITUR BARU](16-ATURAN-FITUR-BARU.md) | **Alur wajib menambah fitur:** usul & persetujuan, batasan proyek, pola kode yang dipakai ulang, test, security gate, dokumentasi, aturan commit, definisi selesai, template usulan fitur |
| — | [security-gate/](security-gate/README.md) | **Folder khusus keamanan (tanpa nomor): setiap fitur baru WAJIB melewati gate ini.** `FITUR-BARU.md` (mode, checklist per jenis fitur, definisi selesai), `RUNBOOK.md` (langkah lengkap untuk Claude Code), `TEMPLATE-LAPORAN.md`. Laporan audit: [security-reports/](security-reports/) |

## Profil sekolah (hasil cek internet, 14 Nov 2026)

> ⚠️ **Belum diperbarui:** tabel di bawah masih berisi data **SDN 110 Pasirkaliki Komarabudi** (proyek sebelumnya). Ganti dengan data resmi MA Persis Ciganitri (NSM/NPSN, alamat, telepon, email, akreditasi, dst.) sebelum dipakai.

Sumber: **[S]** = [Dapodik Kota Bandung (simdik)](https://simdik.bandung.go.id/npsn/20245736), data semester 2026/2027 Gasal · **[Z]** = [zekolah.id](https://data-sekolah.zekolah.id/sekolah/sdn-110-pasirkaliki-komarabudi-kota-bandung-59580) (dari Data Referensi Kemdikbud, diperbarui 1 Sep 2024) · **[A]** = [sekolahanak.com](https://sekolahanak.com/sekolah/sdn-110-pasirkaliki-komarabudi/)

| Field | Nilai | Sumber | Keyakinan |
|-------|-------|--------|-----------|
| Nama resmi | SDN 110 Pasirkaliki Komarabudi Kota Bandung | S, Z | ✅ Tinggi |
| NPSN | 20245736 | S, Z | ✅ Tinggi |
| Status | Negeri (Pemerintah Daerah) | Z, A | ✅ Tinggi |
| Alamat | **Jl. Gunung Batu No. 30A, Kel. Sukaraja, Kec. Cicendo, Kota Bandung, Jawa Barat 40175** | S (jalan + kec.), Z (lengkap), A | ✅ Tinggi. RT/RW tidak ada di sumber mana pun |
| Koordinat | -6.89080, 107.56190 | Z | 🟡 Satu sumber, cek di Google Maps |
| Telepon | (022) 6613553 | S, Z, A | ✅ Tinggi |
| Email | sdn110komarabudipasirkaliki@gmail.com | A (Z sama) | 🟡 Konfirmasi masih aktif |
| Akreditasi | **A** | S, Z, A | ✅ Tinggi untuk nilai A. SK yang ditemukan: 02.00/272/BAP-SM/SK/X/2016 (19 Okt 2016) [Z]. Ada indikasi re-akreditasi 2023 (nilai 93), tapi **belum terverifikasi** |
| Berdiri | 1962 (SK pendirian 17 Maret 1962) | Z | 🟡 Satu sumber. [A] menyebut "beroperasi 25 Januari 2017", kemungkinan tanggal lain (mis. penggabungan/SK operasional) |
| Siswa / rombel | 446 siswa (L 240, P 206), 17 rombel (kelas 1–5 tiga rombel, kelas 6 dua), 12 ruang kelas | S | ✅ Data Dapodik terkini |
| Guru / tendik | 23 guru (PNS 11, PPPK 6, honorer 6), 3 tendik | S | ✅ Data Dapodik terkini |
| Media sosial | Ada Instagram, Facebook, YouTube (URL belum dicatat) | A | 🟡 |
| Kepala sekolah | **Belum terverifikasi.** Hasil pencarian menyebut nama yang berbeda-beda; tidak ada yang tercantum di halaman resmi yang terbaca | — | ❌ Tanya sekolah |
| Logo, warna identitas, foto sekolah | **Tidak tersedia online** | — | ❌ Minta ke sekolah |

**Catatan:**
- Jangan pakai "Jl. HOS Cokroaminoto No. 110" (alamat SDN 013 Pasirkaliki) atau "Jl. Cipta Graha No. 26" (satu situs agregator, bertentangan dengan data resmi).
- Data sarpras di Dapodik ("listrik/internet tidak ada", "5 hari") bertentangan dengan sumber lain dan kemungkinan belum diisi operator. Jangan ditampilkan di website sebelum dikonfirmasi.
- Statistik siswa/guru/rombel di beranda sebaiknya diisi admin (atau dari data internal), bukan di-hardcode dari angka ini.

**Tindakan:** sekolah cukup mengonfirmasi data 🟡 dan melengkapi data ❌. Daftar lengkap yang siap dikirim ke sekolah ada di [10-DATA-REQUEST-SEKOLAH](10-DATA-REQUEST-SEKOLAH.md). Semua data masuk ke tabel `school_profile` dan bisa diubah admin.
