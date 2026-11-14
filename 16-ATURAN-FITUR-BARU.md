# Aturan Menambah Fitur Baru

> Berlaku untuk semua yang mengubah kode aplikasi (developer maupun Claude Code). Urutannya: **usul → rancang → kerjakan → uji → security gate → dokumentasi → commit & push**. Fitur dianggap selesai hanya bila semua langkah di bawah terpenuhi (lihat §9).
>
> Bagian keamanan tidak diulang di sini; acuannya [security-gate/FITUR-BARU.md](security-gate/FITUR-BARU.md). Aturan teknis kode yang lebih rinci ada di `app/CLAUDE.md`.

## 1. Sebelum mulai

1. Tarik versi terbaru **kedua** repo:
   ```bash
   git -C app pull
   git -C docs pull
   ```
2. Baca [11-PROGRESS](11-PROGRESS.md) (status terkini) dan [07-ROADMAP](07-ROADMAP.md) (keputusan yang sudah diambil). **Jangan membuka ulang keputusan yang sudah tercatat** tanpa persetujuan pemilik proyek.
3. Cek apakah fitur ada di [01-PRD](01-PRD.md). Bila belum ada, atau fitur **mengubah perilaku, tampilan, alur, atau siapa yang boleh melihat data**, minta persetujuan pemilik proyek dulu, lalu catat keputusannya di 07-ROADMAP.
4. Bila fitur butuh data dari sekolah (logo, daftar ekskul, dokumen, dsb.), jangan mengarang isinya. Tambahkan permintaan ke [10-DATA-REQUEST-SEKOLAH](10-DATA-REQUEST-SEKOLAH.md) dan pakai data contoh yang jelas-jelas fiktif.

## 2. Batasan yang tidak boleh dilanggar

| Batasan | Artinya |
|---|---|
| **Produksi = shared hosting cPanel** | Hanya PHP + MySQL. Tidak ada Redis, worker yang jalan terus, atau Node.js di server. Pekerjaan latar lewat cron `schedule:run`. Jangan menambah paket yang butuh daemon. |
| **Data anak (UU PDP)** | NIK/KK terenkripsi, tidak pernah di log, ditampilkan tersamar. Data siswa hanya bisa dilihat sesuai cakupan (wali kelas, guru mapel, orang tua anaknya sendiri). |
| **Bahasa** | Semua teks antarmuka, pesan error, dan email dalam Bahasa Indonesia. Panel: bahasa sehari-hari yang mudah. Situs publik: bahasa baku. |
| **Tampilan situs publik formal** | Gaya resmi sekolah/instansi, latar putih bersih, judul Title Case, tanpa motif dekoratif, gradien ungu, emoji, atau kesan "dibuat AI". Detail: [03-DESIGN](03-DESIGN.md) §3a. |
| **Panel terasa seperti aplikasi di HP** | Tab bar bawah, daftar berbentuk kartu, tombol aksi menempel di bawah, kolom sekunder disembunyikan di layar kecil. |
| **Tidak ada data asli di repo** | Jangan commit `.env`, ekspor Dapodik, dump database, backup, atau data siswa asli. Test dan seeder memakai data sintetis. |

## 3. Rancang: pakai yang sudah ada

Sebelum menulis kode baru, cek apakah polanya sudah tersedia:

| Kebutuhan | Pakai |
|---|---|
| Halaman situs publik | `SiteController` + view di `resources/views/site/*`, komponen `<x-site.*>` |
| Konten CMS baru | Resource Filament di `app/Filament/Resources/*`, policy extend `ContentPolicy`, trait `HasSlug` + `SanitizesHtml` |
| Field gambar / editor | `App\Filament\Support\Fields` (`image()`, `richText()`, slug) |
| Model dengan file unggahan | Trait `DeletesPublicFiles` (`$publicFiles`) agar file ikut terhapus |
| Model berisi data sekolah | Trait `Auditable` + `$auditSensitive` untuk field pribadi |
| Query data siswa | `Student::visibleToStaff($user)` (panel admin) atau `Student::visibleToGuardian($user)` (panel ortu); kelas: `Classroom::visibleTo($user)` |
| Aksi sensitif (hapus massal, ekspor, lihat NIK utuh, ubah role) | `SudoMode::guard(...)`; method yang mengerjakan aksinya `protected` |
| Ekspor Excel | `App\Support\SpreadsheetExport` (aman dari formula injection) + sudo + audit |
| Izin (permission) baru | Daftarkan di `Roles::defaultPermissions()`; default hanya Super Admin |
| Tugas terjadwal | `routes/console.php` (dijalankan cron tiap menit) |
| Logika bisnis yang dipakai di banyak tempat | Kelas di `app/Academic/*` (atau `app/Actions`) |

Spesifikasi yang perlu diperbarui bila rancangan menambah sesuatu: rute/halaman → [04-SPEC-FE](04-SPEC-FE.md); tabel/model/job/retensi → [05-SPEC-BE](05-SPEC-BE.md).

## 4. Kerjakan

- **Migrasi**: punya `down()`, komentar tabel/kolom (kolom enum: tulis daftar nilainya), `id` + timestamps. Tentukan sejak awal **kapan data dihapus** (retensi).
- **Policy lengkap** untuk setiap resource. Panel admin memakai `strictAuthorization`, jadi resource tanpa policy akan error (sengaja, fail-closed).
- **Data di luar cakupan → 404**, bukan 403, agar keberadaan data tidak bocor.
- **Method publik Livewire bisa dipanggil dari browser.** Method yang mengembalikan data atau menjalankan aksi harus `protected` atau `#[Unexposed]`; properti ID diberi `#[Locked]` dan divalidasi ulang di server.
- **Konfigurasi baru**: baca lewat `config/*`, jangan `env()` di luar folder `config/`. Tambahkan ke `.env.example` dengan nilai default yang aman. Bila salah isi berbahaya, tambahkan pengecekan di `app:preflight`.
- **Tampilan**: setelah mengubah view/CSS panel atau situs, jalankan `npm run build` dan cek di browser sungguhan, termasuk lebar layar HP.
- **Dependensi baru**: hanya paket populer yang masih dirawat, tanpa kebutuhan daemon/Node di server. Catat alasannya di [02-STACK](02-STACK.md).

## 5. Uji

Dari folder `app/`:

```bash
php artisan test                 # seluruh suite harus hijau
php artisan test --filter=Nama   # test fitur yang sedang dikerjakan
vendor/bin/pint --dirty          # rapikan gaya kode
```

Test minimal untuk fitur baru:

- [ ] Jalur normal (fitur bekerja untuk peran yang berhak).
- [ ] **Peran yang tidak berhak ditolak** (mis. guru kelas lain, orang tua anak lain, tamu) → 403/404.
- [ ] Setiap perlindungan keamanan yang dipakai punya test yang **gagal bila perlindungannya dilepas** (sudo, cakupan data, validasi unggahan, throttle, dsb.).
- [ ] Tugas terjadwal/retensi: data lama terhapus, data baru tetap ada.

Fitur dengan tampilan: uji juga di browser lokal memakai akun demo dari seeder (lihat [12-HOW-TO-RUN](12-HOW-TO-RUN.md)). Jangan memakai akun atau data asli.

## 6. Security gate (wajib)

Ikuti [security-gate/FITUR-BARU.md](security-gate/FITUR-BARU.md):

- **RINGAN** untuk setiap perubahan kode: test + invarian + checklist per jenis fitur.
- **PENUH** bila menyentuh login/sesi/reset password, role/izin/policy, data siswa/wali/pengajuan, unggah/unduh/ekspor/impor, konfigurasi, header/CSP, dependensi, atau sebelum rilis. Hasilnya berupa laporan di [security-reports/](security-reports/).
- Ragu → **PENUH**. Perubahan murni teks/CSS/dokumen cukup `php artisan test`.
- Di Claude Code: jalankan skill `security-gate`. Untuk review independen mode PENUH, pakai subagent dengan acuan folder `security-gate/`.
- Jangan pernah menulis "aman". Tulis "tidak ditemukan temuan pada cakupan ini" dan sebutkan apa yang belum dicek.

## 7. Dokumentasi

Semua dokumen markdown ada di repo **docs**, bukan di repo app.

| Selalu | Bila relevan |
|---|---|
| [14-CHANGELOG](14-CHANGELOG.md) bagian `[Unreleased]`: Ditambahkan / Diubah / Diperbaiki / Dihapus / **Keamanan** | [04-SPEC-FE](04-SPEC-FE.md) / [05-SPEC-BE](05-SPEC-BE.md): rute, tabel, job, retensi baru |
| [11-PROGRESS](11-PROGRESS.md): entri log baru + tabel status/langkah berikutnya | [07-ROADMAP](07-ROADMAP.md): keputusan baru |
| | [13-DEPLOY](13-DEPLOY.md): variabel `.env`, cron, atau langkah server baru |
| | [12-HOW-TO-RUN](12-HOW-TO-RUN.md): cara menjalankan lokal berubah |
| | [15-PANDUAN-OPERATOR.html](15-PANDUAN-OPERATOR.html): menu atau langkah yang dipakai operator/guru berubah (bahasa awam, langkah bernomor) |
| | `app/CLAUDE.md`: pola atau aturan arsitektur baru |
| | [00-INDEX](00-INDEX.md): bila ada dokumen baru |

## 8. Commit & push

1. Commit **repo app dulu**, lalu repo docs (catatan di docs merujuk hash commit app).
2. Tambahkan file **dengan path eksplisit** (`git add path/ke/file`), jangan `git add -A` atau `git add .`, supaya file rahasia/sementara tidak ikut.
3. Periksa `git status` dan `git diff --staged` sebelum commit: tidak ada `.env`, dump, backup, ekspor Dapodik, atau data asli.
4. Format pesan commit:
   ```
   <Ringkasan singkat dalam Bahasa Indonesia>

   <Opsional: penjelasan apa dan kenapa>

   Security gate: RINGAN|PENUH, <n> test lulus, <catatan / laporan>
   ```
   - **Tanpa** baris `Co-Authored-By` atau atribusi lain.
   - Baris `Security gate:` wajib untuk setiap perubahan kode. Commit yang hanya mengubah docs tidak perlu.
5. Push hanya setelah §9 terpenuhi.

## 9. Definisi selesai

Fitur baru dianggap **selesai** bila semua ini tercentang:

- [ ] Fitur dan perubahan perilaku/desain sudah disetujui pemilik proyek.
- [ ] Seluruh test hijau, termasuk test baru untuk jalur normal dan penolakan akses.
- [ ] `pint` bersih; aset sudah di-build bila tampilan berubah, dan sudah dicek di browser (desktop + HP).
- [ ] Security gate dijalankan (mode sesuai §6), tidak ada temuan CRITICAL/HIGH terbuka.
- [ ] Dokumentasi diperbarui (§7), minimal 14-CHANGELOG dan 11-PROGRESS.
- [ ] Commit memuat baris `Security gate: …`, tanpa Co-Authored-By, tanpa file sensitif; kedua repo sudah di-push.

## 10. Template usulan fitur

Salin ke chat atau issue saat mengusulkan fitur baru:

```markdown
**Nama fitur:**
**Untuk siapa:** (pengunjung / orang tua / guru / wali kelas / operator / kepsek / Super Admin)
**Masalah yang diselesaikan:**
**Cara kerja singkat:**
**Data yang disimpan/ditampilkan:** (ada data pribadi siswa/ortu? siapa yang boleh melihat? kapan dihapus?)
**Ada unggah/unduh/ekspor?**
**Perlu data dari sekolah?**
**Prioritas:** (wajib sebelum go-live / bisa menyusul)
```
