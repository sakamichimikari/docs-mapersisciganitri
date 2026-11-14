# Laporan Security Gate: <fitur / rilis> (<YYYY-MM-DD>)

> Salin ke `../security-reports/REPORT-<YYYY-MM-DD>.md` dan isi. Jangan menimpa laporan lama. Nomor temuan melanjutkan dari laporan terakhir (`SEC-nn`).

## Verdict: **PASS | PASS dengan catatan | BLOCKED**
| Tingkat | Jumlah |
|---|---|
| CRITICAL | 0 |
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |

Alasan verdict (satu kalimat): …

## Cakupan dan metode
- Mode: RINGAN | PENUH · Rentang: `<commit awal>..<commit akhir>` · Versi: Laravel x.y, Filament x.y, Livewire x.y
- Dijalankan: `php artisan test` (…lulus), `composer audit` (…), `npm audit` (…), invarian (…), review bidang A/B/C/D (…), uji browser (ya/tidak)
- **TIDAK dicakup / BELUM DICEK** (jujur): pemindai (trivy/semgrep/gitleaks) …, runtime/pentest …, host/produksi …

## Temuan
| ID | Temuan | Lokasi | Skenario serangan | Perbaikan | Cek |
|---|---|---|---|---|---|
| SEC-nn | … | `file:baris` | peran X melakukan Y terhadap data Z | … | ✔ diverifikasi / ◐ dari agen |

(satu tabel per tingkat; ✔ = saya baca ulang buktinya atau buktikan dengan test, ◐ = dilaporkan agen saja)

## Yang diperiksa dan benar
- …

## Perlu verifikasi runtime
- …

## Status perbaikan
- **Diperbaiki + diuji** (commit/test): …
- **Menunggu keputusan user:** … (pilihan, dampak, rekomendasi)
- **Diterima / ditunda** (alasan + penanggung jawab): …

## Dicatat di
`14-CHANGELOG.md` · `11-PROGRESS.md` (log nn) · pesan commit: `Security gate: …`
