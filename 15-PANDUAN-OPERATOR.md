# Buku Panduan Operator

Panduan untuk **operator sekolah** (pemegang akun Super Admin) dan **guru** yang memakai panel website SDN 110 Pasirkaliki Komarabudi. Ditulis dengan bahasa sehari-hari, tanpa istilah teknis. Untuk urusan server dan pemasangan, lihat [13-DEPLOY](13-DEPLOY.md).

> Alamat panel staf: `https://<alamat-website>/admin` · Portal orang tua: `https://<alamat-website>/ortu`
> Di HP, buka alamat panel di Chrome lalu pilih **⋮ → Tambahkan ke layar utama**. Panel akan tampil seperti aplikasi.

**Isi**
1. [Masuk dan menjaga keamanan akun](#1-masuk-dan-menjaga-keamanan-akun)
2. [Mengelola website](#2-mengelola-website)
3. [Awal tahun ajaran](#3-awal-tahun-ajaran)
4. [Akun orang tua](#4-akun-orang-tua)
5. [Pengajuan perubahan data dari orang tua](#5-pengajuan-perubahan-data-dari-orang-tua)
6. [Absensi dan nilai (untuk guru)](#6-absensi-dan-nilai-untuk-guru)
7. [Akhir tahun: kenaikan kelas dan kelulusan](#7-akhir-tahun-kenaikan-kelas-dan-kelulusan)
8. [Riwayat aktivitas, akun pengguna, dan backup](#8-riwayat-aktivitas-akun-pengguna-dan-backup)
9. [Bila ada masalah](#9-bila-ada-masalah)
10. [Yang belum tersedia di panel](#10-yang-belum-tersedia-di-panel)

---

## 1. Masuk dan menjaga keamanan akun

### Masuk
1. Buka `/admin`, isi email dan password.
2. Masukkan **kode verifikasi**:
   - Kode 6 angka dikirim ke email, berlaku 5 menit. Tidak masuk? Tunggu 60 detik lalu tekan *Kirim ulang* (maks. 5 kali per jam). Periksa juga folder Spam.
   - **Operator (Super Admin)** juga memakai kode dari email, dengan masa berlaku lebih singkat (3 menit). Karena itu **email operator adalah kunci seluruh sistem**: pakai email milik sekolah, aktifkan verifikasi 2 langkah di akun email tersebut, dan jangan pernah membagikan password email. Setiap kali Super Admin masuk, email pemberitahuan dikirim; bila Anda menerima pemberitahuan padahal tidak sedang masuk, segera ganti password dan lapor (§9).

### "Ingat perangkat ini"
Centang saat masuk di komputer/HP pribadi agar tidak diminta kode setiap hari: guru 7 hari, orang tua 30 hari. **Super Admin selalu diminta kode.** Jangan dicentang di komputer umum atau warnet.

### Perangkat & sesi
Menu akun (pojok kanan atas, atau tab **Akun** di HP) → **Perangkat & sesi**. Di sini terlihat di mana saja akun Anda sedang masuk. Bila ada perangkat yang tidak dikenal: tekan **Keluarkan**, lalu ganti password.

### Konfirmasi identitas
Untuk tindakan penting (mengubah role, melihat NIK lengkap, mengunduh data siswa ke Excel, kenaikan kelas, dan sejenisnya) panel meminta **password + kode sekali lagi**. Setelah itu Anda bebas melanjutkan selama 10 menit. Ini disengaja; jangan minta dimatikan.

### Aturan penting
- Satu orang satu akun. **Jangan pinjamkan akun**, termasuk ke sesama guru.
- 10 kali salah password/kode berturut-turut → akun terkunci 15 menit dan pemilik akun dikirimi email.
- Password minimal 12 karakter. Kalimat pendek yang mudah diingat lebih aman daripada kata acak yang pendek.

---

## 2. Mengelola website

Semua ada di grup menu **Website**. Setiap isian punya contoh di dalam kotaknya. Perubahan langsung tampil setelah disimpan, kecuali yang tombol **Tampilkan di website** dimatikan.

| Menu | Untuk apa | Catatan |
|------|-----------|---------|
| **Profil sekolah** | Nama, logo, alamat, kontak, jam layanan, media sosial, kepala sekolah, sambutan, visi-misi, sejarah | Isi ini dulu sebelum yang lain |
| **Gambar beranda** | Foto besar bergeser di halaman depan | Foto mendatar (16:9). Tombol pada gambar hanya boleh mengarah ke halaman website sendiri atau alamat `https://` |
| **Berita** + **Kategori berita** | Artikel kegiatan dan informasi | Bisa dijadwalkan terbit di tanggal tertentu |
| **Agenda** | Jadwal kegiatan (ujian, libur, rapat orang tua) | Agenda yang sudah lewat otomatis pindah ke "Agenda yang Telah Berlalu" |
| **Pengumuman** | Informasi singkat; yang ditandai *penting* tampil sebagai pita kuning di atas semua halaman | Atur tanggal berakhir supaya pita hilang sendiri |
| **Guru & staf** | Profil publik pendidik dan tenaga kependidikan | Foto hanya tampil bila yang bersangkutan setuju |
| **Info SPMB** | Jadwal, jalur, persyaratan, tanya-jawab pendaftaran | Tautan ke portal resmi Disdik **wajib** dicek ulang tiap tahun |
| **Prestasi** | Kejuaraan siswa/guru/sekolah | Tulis nama siswa **hanya bila orang tuanya setuju** |
| **Ekstrakurikuler** | Kegiatan, jadwal, pembina | Urutan bisa diatur dengan menggeser baris di daftar |
| **Galeri** | Album foto kegiatan | Maks. 60 foto per album; foto pertama jadi sampul. **Unggah foto anak hanya bila ada izin orang tua** |
| **Unduhan** | Dokumen untuk umum: kalender pendidikan, formulir, tata tertib | Hanya PDF/Word/Excel/PowerPoint, maks. 10 MB. **Jangan unggah file berisi data pribadi siswa atau orang tua**, karena siapa saja bisa mengunduhnya |
| **Halaman lain** | Halaman bebas, mis. Fasilitas, **Kebijakan Privasi** | Kebijakan privasi harus versi yang disetujui kepala sekolah |
| **Pesan dari website** (grup *Kotak masuk*) | Pesan dari formulir Kontak | Balas lewat email/telepon pengirim, lalu ubah statusnya |

**Foto:** cukup unggah dari HP. Panel mengecilkan foto otomatis. Gunakan foto asli sekolah, bukan gambar dari internet.

**Hapus** konten yang sudah tidak dipakai (bukan sekadar disembunyikan) bila berisi foto anak: fotonya ikut terhapus dari server.

---

## 3. Awal tahun ajaran

Lakukan berurutan, biasanya pada minggu pertama Juli. Semua di grup menu **Akademik**.

1. **Tahun ajaran** → *Tambah*: isi nama (mis. `2027/2028`) dan tanggal. Tandai *aktif*. Semester 1 dan 2 dibuat otomatis.
   - Bila tahun ajaran dibuat lewat **Kenaikan kelas** (§7), langkah ini sudah otomatis.
2. **Mata pelajaran**: cukup sekali; tahun berikutnya tinggal dipakai lagi.
3. **Kelas**: buat rombel (1A, 1B, … 6B) untuk tahun aktif. Di setiap kelas:
   - pilih **Wali kelas**;
   - tab **Guru pengajar**: tambahkan guru mapel (mis. PJOK, Agama) untuk kelas itu.
4. **Impor data siswa**:
   1. Ekspor data peserta didik dari Dapodik ke Excel (`.xlsx`). Bila kolomnya tidak dikenali, tekan **Unduh templat** dan salin datanya ke templat.
   2. Unggah file → periksa **pratinjau** (baris bermasalah diberi tanda dan alasannya) → **Simpan**.
   3. File yang diunggah otomatis dihapus dari server. Hapus juga file ekspor di komputer Anda setelah selesai.
5. Periksa menu **Siswa**: data lengkap, kelas benar. NIK selalu tampil tersamar (`3273••••••••0001`). Melihat NIK lengkap hanya untuk yang berwenang, dan setiap kali dibuka tercatat.

> Siswa pindahan di tengah tahun: menu **Siswa** → *Tambah*, atau impor ulang (data yang sudah ada diperbarui, tidak dobel).

---

## 4. Akun orang tua

Orang tua tidak bisa mendaftar sendiri. Mereka **diundang** oleh sekolah.

1. Pastikan email orang tua sudah terisi di data wali siswa (menu **Siswa** → buka siswa → tab *Orang tua/wali*). Email dikumpulkan wali kelas dengan formulir tertulis.
2. Menu **Undangan orang tua** → pilih kelas → **Buat & unduh daftar kode**.
   - Setiap orang tua mendapat email berisi tautan aktivasi. Email dikirim bertahap, maks. 200 per hari; sisanya otomatis dilanjutkan esok hari.
   - File Excel berisi **kode undangan 8 huruf** per orang tua. Cetak, potong, dan berikan **langsung** ke orang tua yang bersangkutan (mis. saat rapat). Jangan kirim lewat grup WhatsApp.
3. Orang tua membuka tautan → memasukkan kode → memasukkan kode verifikasi dari email → membuat password. Undangan berlaku **7 hari**; bila lewat, tekan **Undang ulang**.
4. Wali tanpa email belum bisa diundang. Bantu buatkan email terlebih dahulu.

**Mencabut akses** (mis. hak asuh berubah, ada surat dari kepala sekolah): **Siswa** → buka siswa → tab *Orang tua/wali* → **Cabut akses portal**, isi alasannya. Hanya operator (Super Admin) yang bisa. Akses orang tua juga berakhir otomatis **1 tahun setelah anaknya lulus atau pindah**.

---

## 5. Pengajuan perubahan data dari orang tua

Orang tua bisa mengajukan perbaikan: alamat, RT/RW, kelurahan, kecamatan, nomor HP, pekerjaan, dan pendidikan orang tua. Data lain (nama, tanggal lahir, NIK) tidak bisa diajukan lewat portal; orang tua harus datang ke sekolah membawa dokumen.

Alurnya (grup menu **Kotak masuk → Pengajuan perubahan data**):
1. **Orang tua mengajukan** (boleh melampirkan foto KK).
2. **Wali kelas memverifikasi**: cocokkan dengan dokumen/keterangan orang tua → *Verifikasi* atau *Tolak* dengan alasan.
3. **Operator menyetujui** → data siswa langsung diperbarui.
4. Operator menekan **Ekspor untuk Dapodik** untuk mendapat daftar perubahan yang perlu diinput manual ke Dapodik. Setelah diinput, **hapus file ekspornya**.

Orang yang mengajukan, memverifikasi, dan menyetujui harus orang yang berbeda (pengecekan otomatisnya sedang ditambahkan). Lampiran KK otomatis dihapus 30 hari setelah pengajuan diputuskan.

---

## 6. Absensi dan nilai (untuk guru)

### Absensi harian (wali kelas)
Menu **Absensi harian** (di HP: tab *Absensi*).
1. Semua siswa otomatis berstatus **Hadir**. Ketuk nama siswa yang tidak hadir lalu pilih **Sakit**, **Izin**, atau **Alpa**; tambahkan keterangan bila perlu.
2. Tekan **Simpan**. Menyimpan ulang di hari yang sama hanya memperbarui, tidak membuat data dobel.
3. Salah isi? Guru bisa memperbaiki absensi sampai **3 hari ke belakang**. Lebih dari itu, minta operator.

### Input nilai (wali kelas dan guru mapel)
Menu **Input nilai**.
1. Pilih kelas dan mapel → **Buat penilaian** (mis. "Sumatif Bab 2", tanggal, nilai maksimal).
2. Isi nilai setiap siswa → **Simpan**.
3. Nilai **belum terlihat** oleh orang tua sampai Anda menekan **Rilis ke orang tua**. Periksa dulu sebelum merilis.

Wali kelas bisa mengisi semua mapel di kelasnya; guru mapel hanya mapel yang ia ajar.

### Rekap dan unduh Excel
- **Rekap absensi**: per kelas per bulan (jumlah H/S/I/A dan persentase kehadiran).
- **Rekap nilai**: rata-rata setiap mapel per siswa dalam satu semester, skala 0–100, termasuk nilai yang belum dirilis.
- Tombol **Unduh Excel** meminta konfirmasi identitas dan tercatat di riwayat aktivitas. File berisi nama dan NISN siswa: simpan di komputer sekolah, jangan disebar, hapus bila sudah tidak diperlukan.

---

## 7. Akhir tahun: kenaikan kelas dan kelulusan

Lakukan **setelah rapor kenaikan dibagikan** dan **sebelum** absensi tahun baru dimulai. Hanya operator (Super Admin).

1. Pastikan absensi dan nilai tahun berjalan sudah lengkap. Data lama **tidak dihapus**; tetap bisa dilihat.
2. Menu **Kenaikan kelas**:
   1. **Dari tahun ajaran**: tahun yang sedang berjalan. **Ke tahun ajaran**: terisi otomatis (mis. `2027/2028`); periksa.
   2. Buka setiap kelas dan centang **Tidak naik** untuk siswa yang tinggal kelas (sesuai keputusan rapat dewan guru).
   3. Periksa ringkasan "… naik kelas, … tidak naik, … lulus".
   4. Tekan **Jalankan kenaikan kelas** → konfirmasi identitas → **Ya, jalankan**.
3. Hasilnya:
   - siswa naik satu tingkat ke kelas dengan huruf yang sama (4A → 5A); yang tidak naik tetap di tingkatnya;
   - siswa kelas 6 berstatus **Lulus** (tidak bisa dibatalkan dari halaman ini, jadi periksa daftar dengan teliti);
   - rombel tahun baru dibuat (termasuk kelas 1 yang masih kosong), dan tahun baru menjadi aktif.
4. Lanjutkan dengan langkah **§3 nomor 3–4**: tetapkan wali kelas dan guru pengajar tahun baru, lalu impor siswa baru kelas 1.

Bila tidak sengaja menjalankan dua kali, tidak apa-apa: siswa yang sudah dipindahkan tidak akan dipindahkan lagi.

---

## 8. Riwayat aktivitas, akun pengguna, dan backup

### Akun guru dan staf (menu Pengguna)
Grup menu **Sistem → Pengguna** (hanya operator/Super Admin).
1. **Tambah pengguna**: isi nama, email pribadi yang aktif, centang perannya (Guru Wali Kelas, Guru Mapel, Admin Konten, Kepala Sekolah), dan password awal. Sampaikan password awal **langsung** kepada orangnya, lalu minta ia menggantinya di menu Profil setelah masuk.
2. Peran guru menentukan menu yang terlihat. Kelas yang bisa dilihat ditentukan di menu **Kelas** (wali kelas & guru pengajar).
3. Email tidak bisa diubah dari menu ini maupun dari profil (demi keamanan). Bila guru berganti email, hubungi pengelola teknis; pemilik akun menerima pemberitahuan di email lamanya.
4. Akun orang tua **tidak** dibuat di sini, tetapi lewat **Undangan orang tua** (§4).
5. Peran Anda sendiri tidak bisa diubah dari sini, supaya tidak terkunci di luar.
6. **Nonaktifkan** (⋮ di baris pengguna): untuk cuti panjang atau bila akun diduga dibobol. Pengguna langsung keluar dari semua perangkat dan tidak bisa masuk sampai **Aktifkan lagi**. Peran dan datanya tetap.
7. **Cabut akses**: untuk guru yang pindah/berhenti. Semua peran staf dicabut.


### Riwayat aktivitas
Grup menu **Sistem → Riwayat aktivitas**: siapa melakukan apa dan kapan (login, perubahan data, unduhan Excel, pembukaan NIK). Data pribadi seperti NIK hanya dicatat sebagai "(disembunyikan)". Riwayat tidak bisa diubah atau dihapus, dan otomatis dibersihkan setelah 2 tahun.

Periksa sesekali, terutama bila ada laporan janggal. Kepala sekolah juga bisa melihat menu ini.

### Backup
- Backup terenkripsi dibuat **otomatis setiap malam** dan disimpan 30 hari. Bila backup gagal, operator menerima email.
- Salinan backup juga dikirim otomatis ke **Google Drive akun sekolah** setiap malam (folder "Backup Website …"). Jangan hapus atau pindahkan folder itu.
- Periksa **Sistem → Status backup** seminggu sekali: semua baris harus "Baik". Bila ada "Perlu dicek" atau Anda menerima email "Backup Google Drive bermasalah", hubungi pengelola teknis.
- Untuk memulihkan dibutuhkan **password backup, `APP_KEY`, dan `BLIND_INDEX_KEY`** dari amplop rahasia sekolah. Tanpa ketiganya, backup tidak bisa dibuka. Cara pemulihan: [12-HOW-TO-RUN](12-HOW-TO-RUN.md) §9.

---

## 9. Bila ada masalah

| Masalah | Yang dilakukan |
|---------|----------------|
| Kode verifikasi email tidak datang | Tunggu 1 menit, cek folder Spam, tekan *Kirim ulang*. Bila banyak guru mengalami hal sama di hari yang sama, kemungkinan kuota email harian habis: hubungi pengelola teknis |
| Akun terkunci | Tunggu 15 menit lalu coba lagi dengan hati-hati. Operator bisa membuka lebih cepat lewat **Sistem → Pengguna** → ⋮ → **Buka kunci**, hanya bila yakin itu pemiliknya sendiri yang salah ketik. Bila Anda **tidak** sedang mencoba masuk tetapi menerima email "akun terkunci", segera ganti password dan lapor operator |
| Email operator tidak bisa dibuka / diduga dibobol | Segera pulihkan akun email lewat penyedia email (Gmail: "Lupa sandi"), ganti password email, lalu lapor ke pengelola teknis. Selama email belum aman, jangan masuk ke panel |
| Lupa password | Di halaman masuk, tekan **Lupa password?** → isi email → buka tautan di email (berlaku 30 menit) → buat password baru. Semua perangkat lain otomatis keluar. Bila email tidak bisa diakses: operator **Sistem → Pengguna** → ⋮ → **Atur password baru**, lalu sampaikan langsung |
| Guru pindah/berhenti | Hari itu juga: **Sistem → Pengguna** → ⋮ → **Cabut akses** (perannya dicabut dan ia langsung keluar dari semua perangkat; data absensi/nilai yang pernah ia isi tetap ada). Lalu ganti wali kelas dan guru pengajar di menu **Kelas** |
| Curiga akun dibobol, data bocor, atau website berubah sendiri | Jangan dihapus atau diperbaiki sendiri dulu. Catat waktu dan apa yang terlihat (screenshot), segera hubungi kepala sekolah dan pengelola teknis. Prosedur insiden: [08-SECURITY-THREAT-MODEL](08-SECURITY-THREAT-MODEL.md) §7 |
| Orang tua tidak bisa melihat anaknya | Periksa: email wali benar, undangan belum kedaluwarsa, akses tidak dicabut, siswa ada di kelas tahun aktif |

---

## 10. Yang belum tersedia di panel

Semua fitur yang direncanakan untuk go-live sudah tersedia (per 14 Nov 2026). Progres terkini: [11-PROGRESS](11-PROGRESS.md).
