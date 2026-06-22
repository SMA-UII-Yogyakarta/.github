<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/94/Logo_UII.svg" alt="SMA UII Yogyakarta" width="80" />
  <h1>🏫 SMA UII Yogyakarta · Organisasi GitHub</h1>
  <p><em>Pusat ekosistem digital — repositori, dokumentasi, dan infrastruktur teknologi SMA UII Yogyakarta</em></p>
  <p align="center">
    <a href="https://github.com/SMA-UII-Yogyakarta"><img src="https://img.shields.io/badge/organization-SMA_UII_Yogyakarta-2d572c?style=flat-square&logo=github" /></a>
    <a href="https://github.com/SMA-UII-Yogyakarta/aksesekolah"><img src="https://img.shields.io/badge/project-SMART_Absen-6C5CE7?style=flat-square" /></a>
    <img src="https://img.shields.io/badge/license-MIT-d63031?style=flat-square" />
  </p>
</div>

---

## 📋 Tentang Repositori Ini

Repositori `.github` adalah repositori **khusus profil** milik organisasi GitHub **SMA UII Yogyakarta**. File [`profile/README.md`](profile/README.md) akan tampil secara otomatis di halaman utama organisasi.

Repositori ini juga menjadi pusat pengaturan bersama (*shared configuration*) yang berlaku di seluruh repositori dalam organisasi, seperti:

- **Issue & Pull Request Templates** — standarisasi pelaporan bug dan fitur
- **Code of Conduct** — pedoman kontribusi yang inklusif
- **Security Policy** — prosedur pelaporan kerentanan keamanan
- **Funding & Support** — informasi donasi dan dukungan
- **Workflows defaults** — CI/CD default actions untuk semua repositori

> Dibuat dan dikelola oleh **PT Koneksi Jaringan Indonesia** sebagai mitra resmi pengembangan teknologi SMA UII Yogyakarta.

---

## 🗂️ Struktur Repositori

```
.github/
├── README.md           ← Halaman depan repositori ini (yang sedang kamu baca)
├── profile/
│   └── README.md       ← Tampil di halaman utama organisasi GitHub
├── ISSUE_TEMPLATE/     ← Template issue (bug report & feature request) [planned]
├── PULL_REQUEST_TEMPLATE.md  ← Template pull request [planned]
├── CODE_OF_CONDUCT.md  ← Pedoman kontribusi [planned]
└── SECURITY.md         ← Prosedur keamanan [planned]
```

---

## 🚀 Ekosistem Digital SMA UII

### SMART Absen

**Sistem Presensi Digital** — proyek perdana dan unggulan organisasi ini.

| Komponen | Repositori | Teknologi |
|---|---|---|
| **Backend API** | [`core`](https://github.com/SMA-UII-Yogyakarta/core) | Laravel 13 · PHP 8.5 · MySQL 8.0 |
| **Monorepo Entrypoint** | [`aksesekolah`](https://github.com/SMA-UII-Yogyakarta/aksesekolah) | Git submodules · dokumentasi lengkap |
| **Frontend Web** | `webapp` *(planned)* | React / Vue · Tailwind CSS |
| **Mobile App** | `flutter` *(planned)* | Flutter · Android + iOS |
| **Internal Packages** | `packages/*` *(planned)* | PHP library / Utilities internal |

### Roadmap

- **Fase 1** ✅ — Analisis kebutuhan, arsitektur, ERD, dokumentasi, setup monorepo & backend
- **Fase 2** 🔄 — Implementasi SSO login, core presensi, dashboard
- **Fase 3** 📅 — Manajemen izin, monitoring, laporan, deployment produksi
- **Fase 4** 📅 — Frontend web & mobile apps

---

## 🛠️ Teknologi & Standar

| Area | Standar |
|---|---|
| **Framework Backend** | Laravel 13 |
| **Database** | MySQL 8.0 + Redis |
| **Coding Style** | PSR-12 (Laravel Pint) |
| **Version Control** | Git · GitHub Flow · Conventional Commits |
| **CI/CD** | GitHub Actions *(planned)* |
| **Deployment** | VPS Ubuntu + Nginx *(planned)* |
| **Object Storage** | S3-compatible (Wasabi / MinIO) |

---

## 📄 Lisensi & Atribusi

Seluruh source code dalam organisasi ini dikembangkan oleh **PT Koneksi Jaringan Indonesia** (*Software House — Agency Koneksi Digital*) sebagai mitra resmi pengembangan teknologi informasi **SMA UII Yogyakarta**.

```
© 2025–2026 PT Koneksi Jaringan Indonesia.

Hak cipta dilindungi undang-undang. 
Source code ini disediakan untuk keperluan operasional SMA UII Yogyakarta.
DILARANG memperjualbelikan, mendistribusikan ulang, atau menggunakan di luar 
lingkungan SMA UII Yogyakarta tanpa izin tertulis dari PT Koneksi Jaringan Indonesia 
dan SMA UII Yogyakarta.

Kredit tetap milik PT Koneksi Jaringan Indonesia untuk menjaga otentisitas dan 
mencegah perjualbelian ilegal pihak ketiga di luar kesepakatan.
```

---

## 🤝 Kontak & Informasi

| | |
|---|---|
| **SMA UII Yogyakarta** | Jl. Taman Siswa No.158, Wirogunan, Mergangsan, Kota Yogyakarta, DIY 55151 — Telp: (0274) 489693 |
| **PT Koneksi Jaringan Indonesia** | Mitra resmi pengembangan & pengelolaan teknologi |
| **Support Teknis** | Hubungi tim IT Support SMA UII melalui PT Koneksi Jaringan Indonesia |

---

<div align="center">
  <p>
    <a href="https://github.com/SMA-UII-Yogyakarta/.github">📘 Repositori ini</a> ·
    <a href="https://github.com/SMA-UII-Yogyakarta/aksesekolah">📚 Monorepo SMART Absen</a> ·
    <a href="https://github.com/SMA-UII-Yogyakarta/core">⚡ Backend API</a>
  </p>
  <p>
    <a href="https://www.instagram.com/smauiiofficial/">📸 Instagram</a> ·
    <a href="https://www.youtube.com/channel/UCaLhqaoGXpLHK-KlTwiS8aw">▶️ YouTube</a> ·
    <a href="https://www.tiktok.com/@smauiiofficial">🎵 TikTok</a>
  </p>
  <p><sub>🏫 SMA UII Yogyakarta — Smart School, Bright Future</sub></p>
</div>
