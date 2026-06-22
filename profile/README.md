<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/94/Logo_UII.svg" alt="SMA UII Yogyakarta" width="120" />
  <h1>🏫 SMA UII Yogyakarta</h1>
  <p><strong>SMART School · Digital Transformation · Integrity & Excellence</strong></p>
</div>

---

## Tentang Kami

**SMA UII Yogyakarta** adalah sekolah menengah atas swasta unggulan di Yogyakarta yang berkomitmen mencetak generasi berprestasi dengan fondasi nilai-nilai Islam. Organisasi GitHub ini adalah pusat **ekosistem digital** sekolah — tempat dikembangkannya sistem informasi, aplikasi, dan infrastruktur teknologi yang mendukung operasional akademik dan non-akademik secara modern, terintegrasi, dan profesional.

## Proyek Unggulan

| Proyek | Deskripsi | Status |
|---|---|---|
| [SMART Absen](https://github.com/SMA-UII-Yogyakarta/aksesekolah) | Sistem presensi digital berbasis web dengan geolokasi, swafoto kamera, SSO, dan manajemen izin digital terintegrasi. | 🟢 Aktif |
| *(more coming soon)* | | |

## Tata Kelola Repositori

Repositori dikelola dalam struktur **monorepo** dengan git submodules:

```
SMA-UII-Yogyakarta/
├── .github/            → Profil & pengaturan organisasi GitHub
├── aksesekolah/        → Monorepo entrypoint SMART Absen
│   ├── apps/backend/   → Backend Laravel (core.git)
│   ├── apps/frontend/  → Frontend web (webapp.git) [planned]
│   ├── apps/mobile/    → Aplikasi Flutter (flutter.git) [planned]
│   ├── brief/          → Dokumen perencanaan awal & analisis
│   └── docs/           → Dokumentasi teknis lengkap
├── core/               → Backend API Laravel 13 (submodule)
├── webapp/             → Frontend React/Vue (submodule) [planned]
└── flutter/            → Mobile Android/iOS (submodule) [planned]
```

***

<div align="center">
  <h3>Dikembangkan oleh</h3>
  <table>
    <tr>
      <td align="center">
        <strong>PT Koneksi Jaringan Indonesia</strong><br />
        <em>Software House — Agency Koneksi Digital</em><br />
        <sub>Mitra resmi pengembangan teknologi informasi SMA UII Yogyakarta</sub>
      </td>
    </tr>
  </table>
  <p>
    <em>Source code © 2025–2026 PT Koneksi Jaringan Indonesia.<br />
    Hak cipta dilindungi undang-undang. Dilarang memperjualbelikan atau mendistribusikan ulang tanpa izin tertulis dari PT Koneksi Jaringan Indonesia dan SMA UII Yogyakarta.</em>
  </p>
  <p>
    <sub>Kredit tetap milik PT Koneksi Jaringan Indonesia untuk menjaga otentisitas dan mencegah perjualbelian ilegal oleh pihak ketiga di luar kesepakatan.</sub>
  </p>
  <hr />
  <p>
    <strong>SMA UII Yogyakarta</strong><br />
    Jl. Taman Siswa No.158, Wirogunan, Mergangsan, Kota Yogyakarta, DIY 55151<br />
    Telp: (0274) 489693<br />
    <a href="https://www.instagram.com/smauiiofficial/">📸 Instagram</a> ·
    <a href="https://www.youtube.com/channel/UCaLhqaoGXpLHK-KlTwiS8aw">▶️ YouTube</a> ·
    <a href="https://www.tiktok.com/@smauiiofficial">🎵 TikTok</a>
  </p>
</div>
