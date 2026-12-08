# 03 — Design (UX/UI)

## 1. Sitemap

### Publik
```
/                         Beranda
/profil                   Sejarah, visi-misi, struktur organisasi
/profil/sarana            Sarana & prasarana
/guru                     Daftar guru & tendik
/guru/[slug]              Detail guru
/berita                   List berita (filter kategori, cari)
/berita/[slug]            Detail berita
/agenda                   Kalender & list agenda
/agenda/[slug]
/pengumuman
/spmb                     Info SPMB (jadwal, jalur, syarat, FAQ, link resmi)
/galeri                   (P1)
/prestasi, /ekskul        (P1)
/kontak                   Alamat, peta, form pesan
/kebijakan-privasi
```

### Panel admin & guru — Filament `/admin` (menu muncul sesuai permission)
```
/admin/login  → verifikasi MFA (kode email / authenticator)  → lupa password
/admin                    Dashboard sesuai role
  Konten:    Berita, Kategori, Agenda, Pengumuman, Slider, Halaman, Guru/Staf, Galeri, SPMB, Profil Sekolah
  Akademik:  Tahun Ajaran, Kelas, Mapel, Siswa, Wali
  Kegiatan:  Absensi Harian, Input Nilai
  Layanan:   Pengajuan Perubahan Data, Undangan Ortu, Pesan Kontak
  Sistem:    Pengguna, Role & Permission, Audit Log
  Akun saya: profil, ganti password, MFA
```

### Portal orang tua — Filament `/ortu`
```
/ortu/login, /ortu/aktivasi/{token}
/ortu                     Dashboard (kartu tiap anak)
/ortu/anak/{ulid}         Tab Profil · Absensi · Nilai
/ortu/anak/{ulid}/ubah-data
```

## 2. Alur utama

**Login + 2FA**
1. User mengisi email + password.
2. Jika valid, server mengirim OTP 6 digit ke email dan menampilkan halaman verifikasi.
3. User memasukkan OTP. Opsi "Ingat perangkat ini" (tidak dicentang secara default) berlaku 7 hari untuk guru dan 30 hari untuk ortu, dan **tidak tersedia** untuk Super Admin.
4. Setelah OTP valid, user masuk ke dashboard.
5. Judul `/admin/login` adalah **Admin, Guru/Staff** dan `/ortu/login` adalah **Orang Tua**. Kedua halaman memakai logo yang tersimpan di Profil Sekolah.

**Absensi harian (wali kelas, HP)**
1. Buka Portal → Absensi. Kelas wali dan tanggal hari ini sudah terpilih otomatis.
2. Semua siswa default "Hadir". Guru cukup mengetuk siswa yang S/I/A dan bisa menambah keterangan.
3. Tekan Simpan. Guru masih bisa mengoreksi sampai **H+3**; setelah itu hanya admin.

**Input nilai (guru)**
1. Buka Input Nilai, pilih kelas dan mapel (hanya yang diajar), lalu buat penilaian baru (judul, tanggal, nilai maks).
2. Isi tabel nilai (siswa × nilai 0–100), bisa disimpan bertahap.
3. Tekan **Rilis ke orang tua**. Setelah itu nilai tampil di portal ortu, dan perubahan berikutnya tercatat di audit log.

**Perubahan data oleh ortu**
1. Ortu membuka form dengan nilai saat ini terisi dan mengubah field yang perlu diubah (bisa melampirkan foto KK).
2. Status pengajuan menjadi "Menunggu".
3. **Wali kelas memverifikasi** diff (lama → baru) lalu meneruskan atau menolak dengan alasan. Setelah itu **operator menyetujui** atau menolak.
4. Jika disetujui, data diperbarui dan riwayat tercatat. Operator juga mendapat daftar "perlu diinput ke Dapodik".

## 3. Arah visual (usulan) — menunggu logo & warna sekolah (#1)
- **Kesan:** ramah anak, cerah, tapi tetap resmi dan rapi. Hindari tampilan template generik.
- **Warna:** primer mengikuti identitas sekolah (logo/seragam), misalnya merah putih atau hijau. Mohon kirim **logo resmi** dan warna yang dipakai sekolah.
- **Tipografi:** satu font sans yang mudah dibaca, misalnya *Plus Jakarta Sans* atau *Nunito* untuk judul dan *Inter* untuk teks.
- **Foto:** foto asli kegiatan sekolah, bukan stock photo. Wajah siswa hanya dipakai jika ada izin.
- **Panel admin & ortu:** tema Filament yang disesuaikan dengan warna dan logo sekolah. Portal ortu memakai navigasi atas dan font besar.
- **Mode gelap:** bawaan Filament untuk panel; website publik terang saja.

## 3a. Prinsip UI: formal & tidak terasa "buatan AI" (arahan user, 14 Nov 2026) ⚠️ WAJIB

> **Website publik harus se-formal mungkin** ("jangan dibuat aneh-aneh"): tampil seperti situs resmi sekolah/instansi pemerintah. Latar bersih, tanpa motif dekoratif atau elemen miring, bahasa baku, judul bagian Title Case ("Berita Terbaru", "Agenda Sekolah", "Informasi Kontak"). Identitas hanya dari warna, logo, dan foto asli sekolah. Arahan ini mengalahkan butir "hangat/santai" di bawah untuk website publik; panel admin & portal ortu tetap ramah dan mudah dipakai.
>
> Riwayat: versi awal website memakai motif "kertas buku tulis" dan kartu miring, lalu **diganti** ke gaya formal atas permintaan user.
UI harus **ramah, tidak kaku, dan tidak terlihat seperti buatan AI**. Berlaku untuk website publik, panel admin/guru, portal ortu, dan semua teks (label, pesan error, email).

**Lakukan:**
- Pakai identitas sekolah sendiri: logo, warna seragam/logo, **foto asli** gedung dan kegiatan. Tampilan harus terasa "ini MA Persis Ciganitri", bukan template.
- Bahasa Indonesia yang wajar dan hangat, seperti guru bicara ke wali murid: sapaan "Bapak/Ibu", kalimat pendek, tanpa jargon ("Simpan absensi", bukan "Submit data kehadiran").
- Hierarki jelas: satu hal penting per layar. Tombol utama besar dan mudah dijangkau jempol di HP.
- Pesan kosong/error yang membantu: "Belum ada pengumuman minggu ini", bukan "No records found".
- Detail kecil yang manusiawi: tanggal dalam format Indonesia (Senin, 17 November 2026), nama hari/kelas yang dikenal sekolah ("Kelas 4A"), ilustrasi/ikon yang sederhana dan konsisten.
- Panel Filament: atur warna, logo, font, dan label menu berbahasa Indonesia; kelompokkan menu sesuai cara kerja sekolah (lihat sitemap §1), bukan sesuai nama tabel database.

**Hindari (ciri khas UI "AI"):**
- Gradasi ungu/biru/indigo, efek kaca (glassmorphism), glow neon, latar blob abstrak.
- Hero generik ("Selamat datang di masa depan pendidikan…"), deretan 3 kartu fitur identik dengan ikon, dan statistik bombastis.
- Emoji di judul/tombol, ilustrasi orang 3D/stok generik, foto stok anak berseragam asing.
- Semua elemen terlalu membulat dan bayangan tebal; animasi berlebihan.
- Teks yang terlalu formal/kaku hasil terjemahan ("Silakan melakukan proses autentikasi").

**Cara kerja:** sebelum membuat UI, developer/AI memuat skill desain frontend dan meninjau hasilnya terhadap daftar di atas. Mockup beranda + 1 layar panel ditunjukkan ke user dulu sebelum layar lain dibuat.

## 4. Design tokens (draft)
```
--color-primary-*   (skala 50–950 dari warna sekolah)
--color-accent      (CTA SPMB)
--radius: 12px  --radius-sm: 8px
--space: skala 4px
Breakpoint: sm 640 / md 768 / lg 1024 / xl 1280
```

## 5. Komponen publik kunci
Hero (gambar + judul + CTA), Carousel slider (auto-play bisa dijeda, aksesibel, gambar utuh agar poster vertikal tidak terpotong), Kartu berita, Kartu agenda (tanggal besar), Statistik sekolah berbentuk kartu, Grid guru, Banner pengumuman penting, Footer (alamat, kontak, sosmed, peta mini).

Susunan beranda: slideshow foto sekolah yang dikelola melalui **Website → Gambar Beranda**, pengantar sekolah, statistik, kegiatan dan prestasi, pengumuman dan agenda, berita, dokumentasi foto, sambutan kepala sekolah, serta lokasi dan layanan. Bagian dokumentasi menggunakan album yang sudah dipublikasikan; bila belum ada foto, tampilkan keterangan yang jujur, bukan foto stok. Referensi situs lain hanya menjadi inspirasi umum untuk urutan informasi, bukan untuk menyalin teks, foto, warna, atau identitas visual.

CTA SPMB di beranda hanya berupa tombol saat info SPMB aktif. Jika belum aktif, tampilkan keterangan bahwa SPMB tahun ajaran berikutnya belum dibuka; tahunnya dihitung dari tahun ajaran aktif. Jika belum ada tahun ajaran aktif, gunakan keterangan umum tanpa menebak tahun.

## 6. Deliverable desain yang diusulkan
1. Moodboard + 2 alternatif arah visual
2. Wireframe beranda, detail berita, absensi mobile, input nilai, dan form ubah data ortu
3. Mockup high-fidelity (bisa di Figma)
