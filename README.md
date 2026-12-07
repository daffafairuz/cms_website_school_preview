# Preview Frontend — Portal Web SMK Negeri 1 Cikarang Barat

Versi **statis murni (HTML + CSS + Alpine.js)** tanpa Laravel/PHP yang disalin langsung dari tampilan frontend `cms_website_school` untuk keperluan demo dan presentasi ke klien.

## Cara Membuka Preview

1. **Buka langsung di browser:** Klik dua kali file `index.html` menggunakan Chrome, Edge, atau Firefox (seluruh asset CSS, font `Plus Jakarta Sans`, Alpine.js, dan gambar placeholder SVG sudah tersimpan lokal).
2. **Atau jalankan server statis lokal (opsional):**
   - VS Code Live Server, atau
   - `npx serve .`, atau
   - Upload langsung folder ini ke Netlify / Vercel / GitHub Pages.

## Daftar Halaman yang Tersedia

- `index.html` — Beranda (Hero Slider, 4 Kartu Akses Cepat, Sambutan Kepala Sekolah, Statistik Sekolah, Program Keahlian, Berita & Info BKK, Prestasi, Galeri, Mitra Industri)
- `profil.html` — Profil Sekolah (Identitas, Sambutan Lengkap, Visi & Misi, Fasilitas & Lab)
- `jurusan.html` — Daftar 6 Program Keahlian (TP, TKR, TEI, TKJ, RPL, DPIB)
- `jurusan/*.html` — Halaman Detail masing-masing dari 6 Program Keahlian (Kurikulum, Prospek Karier, Prestasi, Galeri Lab, Berita Terkait)
- `berita.html` — Portal Berita, Pengumuman & Artikel (Filter Tipe, Pencarian, Filter Tag aktif)
- `berita/*.html` — 9 Halaman Detail Berita, Pengumuman & Artikel Edukasi (Share & Salin Tautan)
- `bkk.html` — Bursa Kerja Khusus (BKK) & 12 Mitra Industri (Filter Tipe Kerja, Pencarian, Accordion Persyaratan)
- `prestasi.html` — Showcase Prestasi Siswa (Filter Tingkat Kejuaraan & Filter Jurusan)
- `galeri.html` — Galeri Foto & Fasilitas (Filter Kategori, Filter Jurusan, dan Lightbox Modal dengan navigasi keyboard)
