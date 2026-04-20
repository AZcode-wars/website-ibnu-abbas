# Task List — Website Profil & PPDB Center Pondok Pesantren

> [!IMPORTANT]
> Setiap task akan **menunggu konfirmasi atau koreksi** dari user sebelum dikerjakan.

---

## Task 1: Migrasi ke Bootstrap 5.3 CDN ✅
- [x] Tambahkan Bootstrap 5.3 CSS CDN ke `<head>` di `index.html`
- [x] Tambahkan Bootstrap 5.3 JS Bundle CDN sebelum `</body>` di `index.html`
- [x] Tambahkan Bootstrap 5.3 CSS & JS CDN ke `profil.html`
- [x] Tambahkan Bootstrap 5.3 CSS & JS CDN ke `ppdb.html`
- [x] Sesuaikan class HTML yang konflik dengan Bootstrap (`.card` → `.feature-card`)
- [x] Test: buka ketiga halaman, pastikan tidak ada layout yang rusak

---

## Task 2: Penyesuaian Palet Warna & Tipografi ✅
- [x] Ubah Google Fonts import → `Lora` (Serif) + `Inter` (Sans-serif)
- [x] Update CSS variables di `global.css`:
  - `--primary` → `#1E2F5B` *(koreksi user: Navy Blue)*
  - `--secondary` → `#C9A646` *(koreksi user: Gold)*
  - `--background` → `#FFFFFF` *(koreksi user)*
  - `--background-alt` → `#F5F7FA` *(koreksi user)*
  - `--text-main` → `#374151`
- [x] Update font-family di heading rules → `'Lora', serif`
- [x] Update font-family di body → `'Inter', sans-serif`
- [x] Sesuaikan gradient hero di `home.css` dengan warna baru (`rgba(30,47,91)`)
- [x] Sesuaikan warna hardcoded di `pages.css` (focus ring rgba)
- [x] Test: visual check warna dan font di semua halaman

---

## Task 3: Penyempurnaan Homepage ✅
- [x] Cek hamburger menu — sudah ada (JS di `main-v2.js`, CSS di `global.css`)
- [x] Testing mobile nav — responsive nav styles sudah implement
- [x] Hero CTA: tombol utama pakai warna **Gold** (`btn-gold`, `#C9A646`)
- [x] Tambah section **Tentang Kami** (di atas #keunggulan) — deskripsi pondok + stats (500+ santri, 50+ pengajar, 15+ tahun)
- [x] Perkaya section **Keunggulan** — 6 feature cards (Tahfidz, IT, Bahasa, Adab, Akademik, Leadership) + link "Lihat Program Jenjang"
- [x] Tambah section **Kontak Kami** (di bawah #keunggulan) — info kontak + form, terhubung dengan nav-link `#kontak`
- [x] Update IntersectionObserver di `main-v2.js` untuk semua elemen baru
- [x] Test: semua section tampil, nav "Kontak Kami" scroll ke section yang benar

---

## Task 4: Halaman Profil Lengkap
### 4a. Sejarah & Visi Misi (F01)
- [ ] Tambahkan section narasi sejarah pondok di `profil.html`
- [ ] Gunakan Bootstrap Grid untuk layout sejarah
- [ ] Styling section sejarah di `pages.css`

### 4b. Direktori Pengajar (F02)
- [ ] Buat file `assets/js/profil.js` dengan array data pengajar
- [ ] Render Bootstrap Cards dari data array via JS DOM manipulation
- [ ] Tambahkan section pengajar di `profil.html`
- [ ] Styling staff cards di `pages.css`
- [ ] Link `profil.js` di `profil.html`

### 4c. Galeri Fasilitas (F03)
- [ ] Tambahkan section galeri foto di `profil.html`
- [ ] Implementasi Bootstrap Carousel untuk slideshow
- [ ] Implementasi responsive grid untuk thumbnail foto
- [ ] Tambahkan data galeri di `profil.js`
- [ ] Styling galeri di `pages.css`
- [ ] Test: cek galeri responsive dan carousel berfungsi

---

## Task 5: Dashboard PPDB Lengkap
### 5a. Kuota Real-time + Badge (F04)
- [ ] Migrasi progress bar ke Bootstrap Progress component
- [ ] Tambahkan Bootstrap Badge untuk penanda sisa kursi
- [ ] Update logic di `ppdb.js` untuk manipulasi Badge

### 5b. Statistik Jenjang (F05)
- [ ] Tambahkan section statistik jenjang di `ppdb.html`
- [ ] Buat data array jenjang (MTs, MA, dll) di `ppdb.js`
- [ ] Render multiple Bootstrap Progress Bars via JS
- [ ] Styling section statistik di `pages.css`

### 5c. Panduan Daftar — Accordion (F06)
- [ ] Tambahkan section accordion di `ppdb.html` menggunakan Bootstrap Accordion
- [ ] Isi konten: syarat pendaftaran, prosedur, biaya, jadwal
- [ ] Styling accordion custom (Deep Green + Gold) di `pages.css`
- [ ] Test: accordion expand/collapse, semua progress bars render

---

## Task 6: WhatsApp CTA & Floating Chat
### 6a. WhatsApp CTA (F07)
- [ ] Ubah link tombol "Daftar Sekarang" di navbar → WhatsApp link + pre-filled message
- [ ] Update form submit di `ppdb.js` → redirect ke WhatsApp dengan data form

### 6b. Floating Chat Button (F08)
- [ ] Tambahkan HTML floating WhatsApp button di `index.html`
- [ ] Tambahkan HTML floating WhatsApp button di `profil.html`
- [ ] Tambahkan HTML floating WhatsApp button di `ppdb.html`
- [ ] Tambahkan CSS floating button di `global.css` (`position: fixed`, animasi bounce)
- [ ] Test: floating button tampil di semua halaman, klik mengarah ke WhatsApp

---

## Task 7: Responsivitas Mobile-First
- [ ] Review & perbaiki media queries di `global.css` (navbar, footer, container)
- [ ] Perbaiki responsive hero section di `home.css` (font, buttons, spacing)
- [ ] Perbaiki responsive semua section di `pages.css`:
  - Info grid profil
  - Staff cards grid
  - Galeri grid
  - Form layout
  - Quota card
  - Accordion
- [ ] Pastikan spacing antar section cukup (scannable, `py-5` equivalent)
- [ ] Test: resize browser ke mobile (375px), tablet (768px), desktop (1200px)

---

## Task 8: Polish, Animasi & Final QA
- [ ] Tambahkan micro-animations (fade-in, slide-up on scroll) untuk elemen baru
- [ ] Verifikasi visual hierarchy: CTA Warm Gold menonjol vs Deep Green
- [ ] Perbaiki intersection observer di `main.js` untuk semua elemen baru
- [ ] Tambahkan smooth scroll behavior
- [ ] **Final QA di browser**:
  - [ ] Alur: Homepage → Profil → PPDB → WhatsApp
  - [ ] Test semua link navigasi
  - [ ] Test form & floating chat
  - [ ] Test responsive di 3 viewport
- [ ] Buat walkthrough summary
