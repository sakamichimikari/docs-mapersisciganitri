# 10 — Permintaan Data ke Sekolah

> Untuk dikirim ke Kepala Sekolah / Operator SDN 110 Pasirkaliki Komarabudi. Dibuat 14 Nov 2026.
> Data yang **sudah ditemukan** dari Dapodik/internet ada di [00-INDEX](00-INDEX.md#profil-sekolah-hasil-cek-internet-14-nov-2026); sekolah cukup **mengonfirmasi** bagian itu.

Tanda: 🔴 = dibutuhkan sebelum mulai (Fase 0–1) · 🟡 = dibutuhkan sebelum website publik (Fase 2) · 🟢 = sebelum go-live (Fase 3–4)

## A. Identitas & legal
| # | Data | Format | Prioritas |
|---|------|--------|-----------|
| A1 | Nama kepala sekolah (+ NIP bila mau ditampilkan) dan foto resmi | Teks + JPG/PNG | 🔴 |
| A2 | Konfirmasi alamat, telepon, email: Jl. Gunung Batu No. 30A, Sukaraja, Cicendo 40175 · (022) 6613553 · sdn110komarabudipasirkaliki@gmail.com | Ya/koreksi | 🔴 |
| A3 | SK akreditasi **terbaru** (nomor, tanggal, nilai) | Scan PDF | 🟡 |
| A4 | Surat keterangan sekolah untuk pendaftaran domain `.sch.id` di PANDI (kop sekolah, tanda tangan kepsek) + scan NPSN/izin operasional, dan **nama domain yang diinginkan** | PDF | 🔴 |
| A5 | Surat penunjukan penanggung jawab data pribadi (Kepsek) dan cadangannya (Operator) | PDF | 🟢 |
| A6 | Persetujuan kebijakan privasi website (draf disiapkan developer) | Tanda tangan | 🟢 |

## B. Identitas visual
| # | Data | Format | Prioritas |
|---|------|--------|-----------|
| B1 | Logo sekolah | **Vektor (SVG/AI/PDF/CDR)**; jika tidak ada, PNG resolusi tinggi (≥ 1000 px) latar transparan | 🔴 |
| B2 | Warna identitas (logo/seragam/cat gedung) | Kode warna atau foto contoh | 🔴 |
| B3 | Foto gedung, halaman, ruang kelas, dan kegiatan (10–30 foto) | JPG asli (bukan dari WhatsApp yang terkompres) | 🟡 |
| B4 | **Izin foto siswa**: daftar siswa yang ortunya mengizinkan wajah anaknya tampil di website | Formulir persetujuan ortu (template disiapkan developer) | 🟡 |

## C. Konten website
| # | Data | Prioritas |
|---|------|-----------|
| C1 | Sejarah singkat, visi, misi, tujuan | 🟡 |
| C2 | Sambutan kepala sekolah (± 150–300 kata) | 🟡 |
| C3 | Struktur organisasi | 🟡 |
| C4 | Daftar guru & tendik untuk profil publik: nama, jabatan, mapel, foto, **dan persetujuan masing-masing** untuk ditampilkan | 🟡 |
| C5 | Sarana prasarana, ekstrakurikuler, prestasi (bila ada) | 🟡 |
| C6 | URL Instagram, Facebook, YouTube resmi sekolah | 🟡 |
| C7 | Info SPMB tahun ajaran berikutnya: jadwal, jalur, syarat, kuota, link portal SPMB Kota Bandung | 🟡 |
| C8 | Kalender akademik dan agenda terdekat | 🟡 |

## D. Operasional sistem
| # | Data | Prioritas |
|---|------|-----------|
| D1 | Siapa **operator** pengelola sistem (nama + email pribadi aktif) dan siapa calon **Super Admin** (sebaiknya kepsek + operator, bukan developer) | 🔴 |
| D2 | **Akun Google milik sekolah** untuk menyimpan backup (bukan akun pribadi guru) | 🔴 |
| D3 | Siapa yang membayar & memegang akun hosting/domain (agar tidak hilang saat pergantian operator) | 🔴 |
| D4 | Ekspor data siswa dari Dapodik (xlsx) untuk import awal. Diserahkan **langsung oleh operator** saat setup, bukan lewat email/WA | 🟢 |
| D5 | Daftar guru + email aktif masing-masing + kelas yang diwalikan + mapel yang diajar | 🟢 |
| D6 | **Email aktif orang tua/wali** per siswa. Dapodik umumnya tidak menyimpan email ortu, jadi perlu dikumpulkan lewat wali kelas. Aturan (lihat [08 §5a](08-SECURITY-THREAT-MODEL.md), C19): <br>• formulir dibuat dengan **akun Google sekolah**, dilarang lewat grup WhatsApp; <br>• satu email per wali, dua wali tidak boleh berbagi; <br>• formulir/kertas **dihapus maks. 30 hari** setelah diinput ke sistem; <br>• wali tanpa email → akses portal **ditunda**, tidak dibuatkan email oleh sekolah dan tidak memakai email guru/operator | 🟢 |

## Catatan pengiriman
- File berisi data pribadi (D4–D6, B4) **jangan dikirim lewat grup WhatsApp**. Serahkan langsung atau lewat folder Google Drive sekolah yang aksesnya dibatasi.
- Data yang belum ada boleh menyusul. Website bisa dibangun dengan placeholder, dan semua data bisa diubah lewat panel admin.
