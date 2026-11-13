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

## 4. Design tokens (draft)
```
--color-primary-*   (skala 50–950 dari warna sekolah)
--color-accent      (CTA SPMB)
--radius: 12px  --radius-sm: 8px
--space: skala 4px
Breakpoint: sm 640 / md 768 / lg 1024 / xl 1280
```

## 5. Komponen publik kunci
Hero (gambar + judul + CTA), Carousel slider (auto-play bisa dijeda, aksesibel), Kartu berita, Kartu agenda (tanggal besar), Statistik counter, Grid guru, Banner pengumuman penting, Footer (alamat, kontak, sosmed, peta mini).

## 6. Deliverable desain yang diusulkan
1. Moodboard + 2 alternatif arah visual
2. Wireframe beranda, detail berita, absensi mobile, input nilai, dan form ubah data ortu
3. Mockup high-fidelity (bisa di Figma)
