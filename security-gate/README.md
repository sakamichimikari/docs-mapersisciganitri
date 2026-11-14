# security-gate

Folder khusus untuk audit keamanan aplikasi. **Setiap fitur baru wajib melewati gate ini** sebelum dianggap selesai.

| File | Untuk apa |
|---|---|
| [FITUR-BARU.md](FITUR-BARU.md) | **Mulai di sini.** Mode RINGAN/PENUH, checklist per jenis fitur, cara mencatat hasil, definisi selesai |
| [RUNBOOK.md](RUNBOOK.md) | Langkah lengkap menjalankan gate (otomatis, invarian, review 4 bidang, verifikasi, laporan, perbaikan, verdict, uji browser) |
| [TEMPLATE-LAPORAN.md](TEMPLATE-LAPORAN.md) | Kerangka laporan untuk `../security-reports/REPORT-<tanggal>.md` |
| [../security-reports/](../security-reports/) | Laporan audit yang sudah ada (terbaru dan sebelumnya) |

Acuan kontrol: [06-SECURITY](../06-SECURITY.md) (kontrol yang dipilih) dan [08-SECURITY-THREAT-MODEL](../08-SECURITY-THREAT-MODEL.md) (risiko, kompensasi, skenario uji).

**Menjalankan di Claude Code:** skill `security-gate` (di `app/.claude/skills/security-gate/`) dipanggil otomatis saat fitur selesai dikerjakan, atau ketik:
> "Jalankan skill security-gate untuk `<fitur / branch / rentang commit>` (mode RINGAN atau PENUH)."

Satu session cukup; tidak perlu memindahkan pekerjaan ke session lain.
