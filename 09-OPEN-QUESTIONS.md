# 09 — Open Questions (handoff ke session lain)

> Dibuat: 14 Nov 2026 · Status: **dijawab 14 Nov 2026**, menunggu review session pembuat.
> Sumber: [07-ROADMAP](07-ROADMAP.md) (#1–16) dan [08-SECURITY-THREAT-MODEL](08-SECURITY-THREAT-MODEL.md) (S1–S8, C1–C18).
> Jawaban: user memutuskan #2, #3, #6, #11 secara eksplisit, lalu **"setuju semua default"** untuk sisanya. Hanya #1 (data sekolah) yang masih terbuka karena tidak punya default.

## Cara pakai
- Dokumen ini ditulis supaya session lain bisa lanjut **tanpa konteks percakapan sebelumnya**. Baca dulu `00-INDEX.md` dan `08-SECURITY-THREAT-MODEL.md`.
- Kolom **Jawaban** berisi keputusan user. Bagian "Diterapkan di" menunjukkan dokumen yang sudah diperbarui.
- Item bertanda 🔴 memblokir pekerjaan Fase 1 (fondasi).

## A. Blocker Fase 0–1
| ID | Pertanyaan | Jawaban | Diterapkan di |
|----|-----------|---------|---------------|
| #2 | Stack? Siapa yang merawat? | ✅ Dirawat **operator sekolah** → **Laravel 12 monolit + Filament v4 + Blade/Tailwind**, MySQL. Go + Nuxt dan Inertia + Vue dipertimbangkan lalu ditolak | 02 (§1a alasan), 04, 05 |
| #3 | Hosting? Anggaran? | ✅ **Termurah & berkelanjutan** → shared hosting cPanel Indonesia + Cloudflare Free (± Rp300–700 rb/tahun) | 02, 08 §4.1 |
| S1 | TOTP + kode cadangan Super Admin di P0? | ✅ Ya (bawaan Filament v4) | 06 §2, 07 |
| S2 | Penanggung jawab data pribadi | ✅ **Kepala sekolah**, cadangan **operator sekolah** | 06 §4 |
| #1 🔴 | Data sekolah: alamat, telepon, email, akreditasi, kepsek, logo, warna | 🟡 **Sebagian ditemukan online (14 Nov 2026):** alamat Jl. Gunung Batu No. 30A, Sukaraja, Cicendo 40175; telp (022) 6613553; email gmail; akreditasi A; 446 siswa, 23 guru, 17 rombel (Dapodik Kota Bandung). **Masih perlu dari sekolah:** nama kepala sekolah, logo, warna, foto, URL media sosial, konfirmasi email & SK akreditasi terbaru | 00 (tabel profil + sumber) |
| #4 | Domain `.sch.id`? | ✅ **Daftar baru** `.sch.id` lewat PANDI (nama pasti mengikuti #1). Domain yang sama dipakai untuk email pengirim OTP + SPF/DKIM/DMARC | 02, 08 C18 |

## B. Produk & alur
| ID | Pertanyaan | Jawaban | Diterapkan di |
|----|-----------|---------|---------------|
| #5 | SPMB | ✅ **Info + link** ke portal SPMB resmi; tidak menyimpan data calon siswa | 01 §3.4 |
| #6 | Penilaian | ✅ **Cukup input nilai**, bisa dilihat ortu. Tanpa rapor. P0 | 01, 03, 04, 05 |
| #7 | Persetujuan perubahan data ortu | ✅ **Wali kelas memverifikasi → operator menyetujui** | 03 §2, 05 |
| #8 | Kapan ortu melihat nilai | ✅ **Setelah guru menekan "Rilis"** | 03, 05 |
| #9 | Batas koreksi absensi oleh guru | ✅ **H+3**, setelah itu hanya admin | 03 §2 |
| #10 | Absensi guru | ✅ **Belum** (P2) | 01 |
| #14 | Kategori berita & konten lama | ✅ Default usulan: kategori **Kegiatan, Prestasi, Akademik, Pengumuman, SPMB** (bisa diubah admin). Migrasi konten lama **tidak** di v1; operator bisa memasukkan manual | 01, 07 |
| #15 | Bahasa | ✅ **Indonesia saja** | 01 |

## C. Keamanan & privasi
| ID | Pertanyaan | Jawaban | Diterapkan di |
|----|-----------|---------|---------------|
| #11 | Kanal OTP | ✅ **Email saja**, tanpa WhatsApp | 01, 06 |
| S4 | Dua ortu berbagi satu email? | ✅ **Tidak**: satu email satu akun; wali kedua memakai email sendiri | 06 §1 |
| S3 | Durasi "ingat perangkat" | ✅ **Guru 7 hari, ortu 30 hari, Super Admin tidak ada**; tidak dicentang secara default | 03, 06 §2 |
| S5 | Pencabutan akses wali | ✅ **Operator**, atas permintaan tertulis kepala sekolah; tercatat di audit log | 05 §2 |
| #13 | Retensi audit log & data alumni | ✅ Audit log **2 tahun**; data siswa lulus/pindah **diarsipkan** | 05 §5 |
| S6 | Retensi NIK/KK siswa lulus/pindah | ✅ **Hapus NIK/KK setelah diarsipkan**. Catatan: masa wajib simpan tetap dicek ke Disdik/sekolah sebelum job penghapusan diaktifkan | 05 §5, 08 §5 |
| S7 | Pentest | ✅ **Self-assessment OWASP ASVS L2 + review sejawat**; pihak luar bila ada anggaran | 06 §7 |
| S8 | Lokasi data & backup | ✅ Hosting di Indonesia; backup terenkripsi di Google Drive **diterima**, disebutkan di kebijakan privasi | 02, 06 |
| #16 | Developer on-call setelah go-live | ✅ **Kontrak perawatan ringan** (update ± tiap 3 bulan) | 02 §3, 07 |

## D. Perbaikan dokumen dari temuan 08 §1.1
- [x] **C1/C2**: audit log hanya mencatat nama field sensitif; `change_requests.payload` encrypted json (05 §2).
- [x] **C3**: TOTP Super Admin P0 (06 §2).
- [x] **C4**: Super Admin tetap terkena konfirmasi ulang untuk aksi sensitif (05 §4).
- [x] **C5**: `nik_bidx` (05 §2).
- [x] **C6**: trusted proxies Cloudflare + lockout per akun dan per IP (06 §5).
- [x] **C7/C8**: `no-store` untuk `/admin`, `/ortu`, `/livewire`; draf offline/PWA di luar scope (08).
- [x] **C9**: "ingat perangkat" guru 7 hari, default tidak dicentang (06 §2).
- [x] **C10**: satu email satu akun, aktivasi = kode undangan + OTP email (06 §1).
- [x] **C11**: pencabutan akses wali + nonaktif otomatis setelah lulus/pindah (05 §2, §5).
- [x] **C12**: allowlist field (04 §4); tetap divalidasi server.
- [x] **C13**: ekspor aman dari formula injection (06 §4).
- [x] **C14**: import xlsx maks 5 MB lewat queue (05 §6).
- [x] **C15**: pesan kontak dirender sebagai teks, retensi 1 tahun (05 §5, 06 §5).
- [x] **C16**: `media.visibility` (05 §2).
- [x] **C17**: respons dan waktu respons seragam untuk login/lupa password/undangan (06 §2).
- [x] **C18**: SPF/DKIM/DMARC di domain `.sch.id` (02, 06 §5).

## D2. Tambahan setelah review (14 Nov 2026)
Berasal dari data Dapodik (446 siswa, 23 guru) dan disepakati antara session docs dan session security. Tidak mengubah keputusan user:
- [x] **Kuota email**: Brevo gratis ±300/hari (**angka dicek ulang saat mendaftar**). Undangan ortu dikirim bertahap (usulan 200/hari per kelas), sisa kuota dicadangkan untuk OTP, alert saat ≥ 80% kuota (06 §5, 05 §5, 08 C18). UI status undangan per kelas + widget kuota (04 §3).
- [x] **Pengirim email**: OTP/undangan/reset wajib dari domain `.sch.id` (SPF/DKIM/DMARC). Gmail sekolah hanya untuk kontak publik/`Reply-To` (06 §5, 08 C18).
- [x] **Lapisan auth kustom** di atas MFA Filament: MFA wajib per role, jeda kirim ulang/lockout, ingat perangkat, sudo mode, spike di awal Fase 1 (06 §2, 05 §1a, 04 §3, 07 Fase 1).

## E. Untuk session reviewer
Mohon cek ulang:
1. Apakah setiap jawaban di atas sudah tercermin dengan benar di dokumen pada kolom "Diterapkan di".
2. Apakah ada bentrok baru antara 06 (kontrol yang dipilih) dan 08 (review) setelah perubahan stack ke Laravel + Filament + shared hosting.
3. Default #14 (kategori berita) adalah usulan session ini; user menyetujuinya lewat "setuju semua default".

## F. Catatan untuk session penerima
- Jangan mengarang data sekolah; semua field profil harus berasal dari operator sekolah atau Dapodik.
- `06-SECURITY.md` adalah kontrol yang **dipilih**; `08` adalah review dan tambahan. Jika bentrok, tanyakan ke user, jangan pilih sendiri.
- Perubahan pada keputusan harus dicerminkan ke `07-ROADMAP.md` agar tidak ada dua sumber kebenaran.
