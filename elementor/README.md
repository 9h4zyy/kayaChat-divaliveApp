# Panduan Pemasangan WordPress Elementor - Kaya Chat

Folder ini berisi file yang sudah dipersiapkan khusus untuk **WordPress Elementor** (HTML Element Widget & Site Custom CSS) sesuai spesifikasi di `AGENTS.md`.

---

## 📁 Struktur File dalam Folder `elementor/`

| Nama File | Fungsi | Lokasi Pemasangan di WordPress |
| :--- | :--- | :--- |
| `site-custom-css.css` | Seluruh styling CSS sitewide, Google Fonts, variabel tema, responsive, dan animasi | **Elementor > Site Settings > Custom CSS** *(atau Tampilan > Sesuaikan > CSS Tambahan)* |
| `header-elementor.html` | Struktur Navigasi rounded glass + Internal JavaScript mobile menu | **Templates > Theme Builder > Header** *(Widget HTML Code)* |
| `page-elementor.html` | Konten lengkap landing page (9 section) + Modal overview gambar + Internal JavaScript tabs & accordion | **Pages > Tambah Baru > Edit with Elementor** *(Widget HTML Code)* |
| `footer-elementor.html` | Struktur Footer, SVG social icons resmi (termasuk Threads & WhatsApp), dan smooth scroll Back-to-Top | **Templates > Theme Builder > Footer** *(Widget HTML Code)* |
| `bio-elementor.html` | Halaman Link-in-Bio mobile-first (slug: `/bio`) + 6 tombol CTA eksternal resmi + Social Icons bar | **Pages > Tambah Baru (slug: bio) > Edit with Elementor** *(Widget HTML Code, Template: Elementor Canvas)* |

---

## 🚀 Langkah Pemasangan Cepat

### 1. Pasang CSS Global (Wajib Pertama Kali)
1. Buka dashboard WordPress Anda.
2. Masuk ke **Tampilan (Appearance)** > **Sesuaikan (Customize)** > **CSS Tambahan (Additional CSS)**, **ATAU** buka editor Elementor mana pun, klik ikon burger kiri atas > **Site Settings (Pengaturan Situs)** > **Custom CSS**.
3. Buka file `elementor/site-custom-css.css`, salin seluruh isinya (`Ctrl + A` lalu `Ctrl + C`), kemudian tempel (*paste*) ke area Custom CSS.
4. Klik **Publish (Terbitkan)** / **Update**.

> **Catatan:** Font Google (*Outfit* & *Plus Jakarta Sans*) sudah di-import otomatis di baris pertama CSS menggunakan `@import`.

---

### 2. Pasang Header (Elementor Theme Builder)
1. Buka **Templates** > **Theme Builder** > **Header** > Klik **Add New**.
2. Buat section baru 1 kolom dengan lebar *Full Width*.
3. Tarik widget **HTML** (HTML Code) ke dalam kolom tersebut.
4. Buka file `elementor/header-elementor.html`, salin seluruh isinya, dan tempelkan ke dalam widget HTML.
5. Klik **Publish**, lalu atur kondisi tampilan (*Display Conditions*) ke: **Entire Site**.

---

### 3. Pasang Halaman Landing Utama (Page)
1. Buka **Pages (Laman)** > **Tambah Baru (Add New)**.
2. Beri judul halaman (misal: *Home*).
3. Di panel kanan, ubah **Template Laman** menjadi:
   - **Elementor Canvas** jika Header dan Footer sudah dimasukkan ke Theme Builder secara global, **ATAU**
   - **Elementor Full Width** sesuai kebutuhan theme aktif Anda.
4. Klik **Edit with Elementor**.
5. Tambahkan Section 1 Kolom Full Width (*Content Width: Full Width*, *Columns Gap: No Gap*).
6. Masukkan widget **HTML** (HTML Code).
7. Buka file `elementor/page-elementor.html`, salin seluruh isinya, dan tempelkan ke dalam widget HTML.
8. Klik **Publish (Terbitkan)**.

---

### 4. Pasang Footer (Elementor Theme Builder)
1. Buka **Templates** > **Theme Builder** > **Footer** > Klik **Add New**.
2. Buat section baru 1 kolom dengan lebar *Full Width*.
3. Tarik widget **HTML** (HTML Code) ke dalam kolom.
4. Buka file `elementor/footer-elementor.html`, salin seluruh isinya, dan tempelkan ke dalam widget HTML.
5. Klik **Publish**, lalu atur kondisi tampilan (*Display Conditions*) ke: **Entire Site**.

---

### 5. Pasang Halaman Bio Link (slug: /bio)
1. Buka **Pages (Laman)** > **Tambah Baru (Add New)**.
2. Beri judul halaman: **Bio** (pastikan slug URL menjadi `/bio`).
3. Di panel pengaturan laman Elementor (ikon roda gigi kiri bawah), atur **Page Layout / Template** ke: **Elementor Canvas** *(agar Header & Footer situs tidak muncul, murni tampilan link bio bersih)*.
4. Tambahkan Section 1 Kolom Full Width (*No Gap*).
5. Masukkan widget **HTML** (HTML Code).
6. Buka file `elementor/bio-elementor.html`, salin seluruh isinya, dan tempelkan ke dalam widget HTML.
7. Klik **Publish (Terbitkan)**.

---

## ✨ Fitur & Konfigurasi Khusus
- **Gambar & Fallback Otomatis**: Semua URL gambar mengarah ke path media WordPress (`http://kayachatapp.com/wp-content/uploads/2026/11/...`) dengan fallback otomatis ke folder `asset/` bila offline/testing.
- **Pop-up Overview Gambar**: Setiap gambar tutorial dapat diklik untuk membuka modal zoom resolusi penuh di tab yang sama tanpa membuka tab baru (sesuai *AGENTS.md*).
- **Semua JavaScript Internal**: Tidak ada file `.js` terpisah; seluruh logika interaktif (tabs, sub-tabs, accordion, modal, menu mobile) berada langsung di dalam tag `<script>` masing-masing file HTML.
- **Copywriting 100% Presisi**: Copywriting sesuai ketentuan SEO tanpa ada kata yang ditambah atau dikurangi.

