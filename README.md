# Portofolio Web v.1 - Muhamad Farhan

Website portofolio pribadi untuk menampilkan profil, pengalaman, sertifikasi, dan proyek Muhamad Farhan.

- **Situs:** <https://kentcy.github.io/portofolio/>
- **Repository:** <https://github.com/Kentcy/portofolio>

## Halaman dan Fitur

### Landing page — `index.html`

- Desain minimalis dengan dukungan dark mode dan navigasi responsif.
- Bagian Projects menampilkan tiga proyek unggulan:
  - **Wedding Invitation Website** — badge *Front-End Project*.
  - **Company Profile Website** — badge *Front-End Project*.
  - **Personal Finance Dashboard** — badge *UI/UX Design*.
- Thumbnail proyek dapat dibuka dalam modal preview gambar.
- Bagian kontak **Mari Terhubung** menyediakan tautan email `farhangentong6@gmail.com` dan tombol **Salin**. Setelah berhasil menyalin email, tombol menampilkan notifikasi **Disalin!**.

### Halaman profil — `about.html`

- Memuat profil akademik, keterampilan, pencapaian, serta pengalaman organisasi dan volunteer.
- Daftar pencapaian dan pengalaman memiliki kontrol **Lihat Selengkapnya** untuk menampilkan item tambahan.
- Kartu sertifikasi dan kompetisi menggunakan modal/lightbox hybrid untuk melihat gambar maupun dokumen PDF.
- Menyediakan pemutar musik latar dan galeri foto pendidikan.

### Showcase proyek — `projects.html`

Menampilkan delapan proyek dalam tiga kategori:

- **Front-End Project:** Wedding Invitation Website, Company Profile Website, dan Kalkulator JavaScript.
- **Python / BI & Backend RBAC:**
  - Predictive BI Churn System.
  - RBAC Sales Intelligence App.
  - Keduanya memiliki tautan Live Demo di Streamlit dan GitHub Repo.
- **UI/UX Design (Figma):**
  - Personal Finance Dashboard.
  - UI Perpustakaan.
  - UI/UX Competition Design.
  - Setiap proyek memiliki satu tombol **Lihat di Figma** dan thumbnail yang membuka modal preview gambar non-fullscreen.

### Fitur global

- Animasi scroll-in dan scroll-out berulang berbasis `IntersectionObserver`.
- Tombol **Back to Top** yang tersembunyi di posisi paling atas, muncul setelah halaman di-scroll, dan menggunakan transisi fade/slide serta scroll halus.
- Footer kontak tersedia di seluruh halaman.
- Preferensi dark mode disimpan menggunakan `localStorage`.

## Teknologi dan Library

- **HTML5** untuk struktur halaman.
- **Tailwind CSS Play CDN** dan **Custom CSS** (`css/custom.css`) untuk styling.
- **Vanilla JavaScript** (`js/main.js`) untuk navigasi tema, interaksi, modal, animasi, dan fitur salin email.
- **Browser Web APIs**, termasuk `localStorage`, `IntersectionObserver`, Clipboard API, dan elemen audio.
- **GitHub Pages** untuk hosting situs statis.
- Tidak ada dependensi library JavaScript eksternal lain yang dimuat oleh halaman.

## Struktur Repository

```text
portofolio/
├── README.md
├── index.html
├── about.html
├── projects.html
├── googlecc6fd721d8f07d6b.html
├── css/
│   └── custom.css
├── js/
│   └── main.js
└── assets/
    ├── audio/
    │   ├── .gitkeep
    │   └── about-music.mp3
    ├── cv/
    │   └── CV_Muhamad_Farhan.pdf
    ├── foto_projek/
    │   ├── financeprojek.jpg
    │   ├── perpusui.jpg
    │   ├── predictive-bi-churn-system.jpg
    │   ├── project-company-profile.jpg
    │   ├── project-kalkulator.jpg
    │   ├── projectwedding.jpg
    │   ├── rbac-sales-intelligence-app.jpg
    │   └── uilomba.jpg
    ├── img/
    │   ├── .gitkeep
    │   ├── about-preview.jpg
    │   ├── edu-1.jpg
    │   ├── edu-2.jpg
    │   ├── edu-3.jpg
    │   ├── Organisasi1.jpg
    │   ├── Organisasi2.jpg
    │   ├── profile.jpg
    │   ├── volunteer1.jpg
    │   ├── volunteer2.jpg
    │   └── volunteer3.jpg
    ├── sertif_keahlian/
    │   ├── basic_ai.pdf
    │   ├── dasar_pemogramanweb.pdf
    │   ├── frontend.pdf
    │   ├── lombaui.jpg
    │   ├── sertifikat js.pdf
    │   └── visual_data.pdf
    └── sertif_volunteer&organisasi/
        ├── e-sertifikat pob 2025-44.pdf
        ├── gatnas_sertif.pdf
        ├── Jawa Barat_Muhammad Farhan.pdf
        ├── junkjournal_ttj.png
        ├── pkmubsi.pdf
        └── Tebet Ecopark, Jakarta Selatan_M.Farhan.pdf
```

`googlecc6fd721d8f07d6b.html` digunakan untuk verifikasi Google Search Console. Gambar proyek berada di `assets/foto_projek/`, sedangkan gambar profil, pendidikan, organisasi, dan volunteer berada di `assets/img/`.

## Menjalankan Secara Lokal

1. Clone repository:

   ```bash
   git clone https://github.com/Kentcy/portofolio.git
   ```

2. Buka folder repository di Visual Studio Code.
3. Pasang ekstensi **Live Server** jika belum tersedia.
4. Klik kanan `index.html`, lalu pilih **Open with Live Server**.

Tailwind CSS dimuat melalui CDN, jadi koneksi internet diperlukan saat menjalankan situs.

## Deployment

Situs di-deploy melalui GitHub Pages dari branch `main` di root repository. Nama file dan path aset bersifat *case-sensitive*; kapitalisasi serta ejaan pada referensi harus sama persis dengan nama file.
