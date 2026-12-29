# Website Portofolio Pribadi — Mochamad Hardy

Repository ini berisi source code **website portofolio pribadi** milik **Mochamad Hardy** (Fullstack Web Developer), yang dibangun menggunakan HTML5, CSS3, dan Vanilla JavaScript dengan fokus pada tampilan modern, responsif di semua ukuran layar, serta performa tinggi.

🌐 **Live Website:** [https://mochamadhardy.github.io/portofolio/](https://mochamadhardy.github.io/portofolio/)

---

## 👨‍💻 Tentang Website Ini

Website ini digunakan sebagai profil profesional dan etalase karya (*showcase*) proyek-proyek web yang telah saya kerjakan, baik proyek klien (*production*) maupun proyek mandiri (*personal project*).

### Proyek yang Ditampilkan
1. **Garuda Tactical (GARTAC) — Production E-Commerce** *(Live Client Project)*
   - Platform e-commerce apparel taktis berbasis Python Flask & MySQL dengan integrasi Midtrans, RajaOngkir API, dan sistem Loyalty Points & Tier Membership.
2. **Multi-Branch Inventory & POS (Point of Sale)** *(Personal Project)*
   - Sistem manajemen pergudangan & POS multi-cabang menggunakan Laravel, Vue.js 3, dan MySQL.
3. **DySlowkan Coffee & Beverage — Full-Stack Web App & Admin Panel** *(Personal Project)*
   - Aplikasi pemesanan kedai kopi full-stack (Customer Storefront & Admin Panel) menggunakan Vue 3, Tailwind CSS v4, Pinia, Laravel 13, Sanctum, dan MySQL.

---

## ✨ Fitur Utama Website

- **Responsive Design**: Tampilan rapi dan proporsional di perangkat Desktop, Tablet, maupun Mobile.
- **Dark & Light Mode**: Pergantian tema gelap dan terang yang tersimpan otomatis di `localStorage`.
- **Interactive UI**: Efek 3D tilt & cursor spotlight, dynamic typewriter, animated counter, serta scroll progress bar.
- **Filter Proyek & Keahlian**: Penyaringan kategori proyek dan tech stack secara instan.
- **Project Preview Lightbox**: Modal pratinjau screenshot proyek resolusi penuh.
- **Kontak Terintegrasi WhatsApp**: Formulir pesan dengan *live preview* gelembung chat WhatsApp dan tombol salin email cepat.
- **Optimasi Performa**: Gambar berformat WebP dengan fallback PNG/JPEG, aset CSS/JS ter-minifikasi, serta pemuatan font dan analytics yang non-blocking.

---

## 📁 Struktur Direktori

```text
portofolio/
├── index.html               # Halaman utama portofolio
├── README.md                # Informasi & dokumentasi repository
└── assets/
    ├── style.css            # Stylesheet utama
    ├── style.min.css        # Stylesheet terkompresi (produksi)
    ├── main.js              # Script interaktivitas utama
    ├── main.min.js          # Script terkompresi (produksi)
    └── images/              # Aset foto & screenshot proyek (WebP + PNG/JPEG)
        ├── dys.webp / dys.jpeg
        ├── dyslowkan.webp / dyslowkan.png
        ├── garuda-tac.webp / garuda-tac.png
        └── pos-inventory.webp / pos-inventory.png
```

---

## 🛠️ Menjalankan Secara Lokal

Buka file `index.html` langsung di browser, atau jalankan server lokal:

```bash
# Menggunakan Python
python -m http.server 8000

# Atau menggunakan Node.js
npx serve .
```

Lalu buka `http://localhost:8000` di browser.
