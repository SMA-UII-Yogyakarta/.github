# Contributing — SMA UII Yogyakarta

Terima kasih tertarik berkontribusi! Berikut panduan singkatnya.

## Alur Kerja

```
main ← develop ← feature/nama-fitur
```

1. Clone repositori
2. Buat branch dari `develop`: `git checkout -b feature/nama-fitur`
3. Lakukan perubahan
4. Commit pakai **[Conventional Commits](https://www.conventionalcommits.org/)**:
   - `feat:` fitur baru
   - `fix:` perbaikan bug
   - `docs:` perubahan dokumentasi
   - `chore:` maintenance (dependensi, CI)
5. Push & buat Pull Request ke `develop`
6. PR harus di-review & disetujui minimal 1 orang sebelum di-*squash merge*

## Standar Kode

- **PHP**: PSR-12 (Laravel Pint)
- **Commit**: Conventional Commits
- **Test**: Pastikan semua test hijau sebelum push

## Setup Lokal

Baca [dokumentasi lingkungan development](https://github.com/SMA-UII-Yogyakarta/aksesekolah/blob/main/docs/02-lingkungan-development.md).

## Kode Etik

Proyek ini mengikuti [Code of Conduct](CODE_OF_CONDUCT.md) yang berlaku untuk semua kontributor.
